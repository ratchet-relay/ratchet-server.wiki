# W3b: segment writes on per-group writer threads

Up: [Benchmarks](Benchmarks)

- Change: [PR 301](https://github.com/ratchet-relay/ratchet-server/pull/301), measured on f2fccbb with the change applied.
- Before and after are the same binary: `rr_bench apply --writers=0` (the apply thread writes, as on main) against `--writers=4`.
- Date: 2026-12-16

## What could cost more
Each partition run is copied into a writer's slot ring and handed over with a release store, and the writer reports back through a second ring. Every push wakes the writer with a mutex and a condition variable broadcast. The apply thread keeps the roll decision, the sealed-file hand-off and the visible publication.

## Machine
Apple M5 Pro (18 cores), 48 GB, macOS 26.6.2, Apple clang 21.0.0, Release build (`-O3`). Load average about 1.0 to 1.6 during the runs. Files on the internal SSD.

## What is measured
`rr_bench apply` over a fixture of 1 GB of 1 KB values (1,048,576 messages, 10,486 transactions of 100), 8 partitions, 64 MB segments (40 syncs: the rolls and the final sync). One span is measured from the first entry to the end of the final sync, less the reads of the fixture log. With writers on, the time is the apply thread's: what it does, what it waits for, and the final drain and sync. CPU is process-wide, and CPU used during a log read is left out, writer CPU included, so CPU at writers 4 is an undercount.

Rounds run writers 0, 4, 4, 0. Each cell is elapsed ns per message, with CPU (user + sys) ns per message in brackets.

### Encryption on

| Round | writers 0 | writers 4 | writers 4 | writers 0 |
|---|---|---|---|---|
| 1 | 843 ns (680 CPU) | 367 ns (650 CPU) | 384 ns (676 CPU) | 777 ns (654 CPU) |
| 2 | 793 ns (667 CPU) | 373 ns (647 CPU) | 387 ns (657 CPU) | 781 ns (655 CPU) |
| 3 | 787 ns (655 CPU) | 357 ns (654 CPU) | 363 ns (645 CPU) | 777 ns (655 CPU) |

Mean ns per message: writers 0 793, writers 4 372
writers 0: (writes, write-bytes, syncs, allocs) = [(83903, 1124159476, 40, 203)]
writers 4: (writes, write-bytes, syncs, allocs) = [(83903, 1124159476, 40, 183), (83903, 1124159476, 40, 186), (83903, 1124159476, 40, 187), (83903, 1124159476, 40, 188), (83903, 1124159476, 40, 190), (83903, 1124159476, 40, 192)]

### Encryption off

| Round | writers 0 | writers 4 | writers 4 | writers 0 |
|---|---|---|---|---|
| 1 | 688 ns (546 CPU) | 548 ns (886 CPU) | 502 ns (850 CPU) | 679 ns (532 CPU) |
| 2 | 663 ns (542 CPU) | 479 ns (849 CPU) | 488 ns (859 CPU) | 668 ns (537 CPU) |
| 3 | 674 ns (532 CPU) | 518 ns (876 CPU) | 534 ns (884 CPU) | 665 ns (531 CPU) |

Mean ns per message: writers 0 673, writers 4 511
writers 0: (writes, write-bytes, syncs, allocs) = [(83903, 1122817284, 40, 187)]
writers 4: (writes, write-bytes, syncs, allocs) = [(83903, 1122817284, 40, 176), (83903, 1122817284, 40, 177), (83903, 1122817284, 40, 178), (83903, 1122817284, 40, 180), (83903, 1122817284, 40, 181), (83903, 1122817284, 40, 187)]

Writes, write bytes and syncs are the same in every run at both writer counts. Allocs vary at writers 4 because a writer's allocation during a log read (at a roll) is left out with the read.

## Whole run, start to finish
A second ABBA x3 set (same fixtures, made again) timed each \`rr_bench apply\` process from start to end: process start, the log reads, the apply and the final sync. The log reads (and their decryption) run on the bench's one thread at both writer counts, so this is a fair total, and it is what writer work done during the reads cannot hide from. Cells: whole-run ns per message, with that run's apply-thread ns per message in brackets.

### Encryption on

| Round | writers 0 | writers 4 | writers 4 | writers 0 |
|---|---|---|---|---|
| 1 | 1404 (820) | 977 (375) | 950 (351) | 1357 (796) |
| 2 | 1368 (807) | 984 (384) | 1041 (436) | 1351 (793) |
| 3 | 1341 (782) | 955 (359) | 965 (367) | 1359 (797) |

### Encryption off

| Round | writers 0 | writers 4 | writers 4 | writers 0 |
|---|---|---|---|---|
| 1 | 1050 (674) | 958 (571) | 907 (510) | 1050 (692) |
| 2 | 1020 (662) | 889 (496) | 909 (516) | 1032 (672) |
| 3 | 1027 (668) | 890 (501) | 876 (484) | 1031 (672) |

Means, whole run: encryption on 1363 to 979 ns (28 percent less), encryption off 1035 to 905 ns (13 percent less).

## Result
- Read the two numbers apart. The apply-thread time is what the Raft thread is freed from; the whole-run time is the end-to-end gain of this bench. The apply-thread time alone overstates the gain, because writer work done while the bench reads the log is not timed.
- The apply thread spends 53 percent less time per message with encryption on (793 to 372 ns), and 24 percent less with encryption off (673 to 511 ns). The encryption and the write calls move to the writers. The whole run gains 28 and 13 percent: the bench reads and decrypts the log on one thread, which caps it.
- CPU rises with writers on: with encryption off, about 535 to 865 ns of CPU per message, an undercount at writers 4. System CPU rises the most. Round 2, ns per message: encryption on, sys 283 at writers 0 and 430 at writers 4. Encryption off, sys 278 and 604. The likely causes are the broadcast on every push (about 84,000 runs) and parallel write calls. Not measured further here: wake only a sleeping writer is a candidate for W5, where writer counts are tuned. Correction (2026-12-18): [W5a](Bench-W5a-Wake-Only-A-Waiter) measured it, and the wakes are not the cause: system CPU grows only with writers running in parallel.

## Not measured here
- Linux, and the VM bench (planned for W5).
- The server path: in the server tests the writers run in manual mode (no threads), and the threaded server path is first measured at W5.

## Run it again
Build with `cmake -B build-bench -DRR_TEST_HOOKS=ON -DRR_BENCH=ON -DCMAKE_BUILD_TYPE=Release`, then:
```
rr_bench make-fixture --dir=<fixture> --data-size=1GB --message-size=1KB --partitions=8 --segment-size=64MB [--encryption=off]
rr_bench apply --fixture=<fixture> --dir=<empty work dir> --writers=0 --output=<record.json>
rr_bench apply --fixture=<fixture> --dir=<empty work dir> --writers=4 --output=<record.json>
```
Remove the work folder between runs.
