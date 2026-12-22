# S2b3: skip a full store ring and read the gap from the log

Up: [Benchmarks](Benchmarks)

- Change: [PR 436](https://github.com/ratchet-relay/ratchet-server/pull/436). The Raft thread of a data group no longer waits when the ring to its store is full: the entry skips the ring and the store reads it from the log again.
- Before (A): `85e50d6`, main before the change. After (B): `db080cc`, the branch of PR 436.
- Date: 2026-12-21. Every number below is generated from the output of the runs.

## What could cost more
Each push to the store now tests whether the group is behind and reports whether the entry was kept, and the store tests each ring slot's index before it takes it. That is on every entry, behind or not: the hot rows below look for it. An entry that skipped the ring costs a read of the log (a CRC, and a decrypt with encryption) and a copy into one of two 4 MB buffers: the cold rows give a first number for that path.

## Machine
Apple M5 Pro, 18 cores, 48 GB, macOS 26.6.2, Apple clang 21.0.0. Build: `Release`, `RR_BENCH=ON`, `RR_TEST_HOOKS=OFF`. The machine was not idle: the 1-minute load average was 1.6 to 2.9 during the runs.

## How it was run
One fixture, made once with the build of B:

    rr_bench make-fixture --dir=FX --data-size=512MB --message-size=1KB --batch=10

524,288 messages of 1 KB in 52,429 transactions, 2 partitions, encrypted. Each run applies the whole fixture to an empty folder:

    rr_bench apply --fixture=FX --dir=WORK --writers=N --store=on|off
    rr_bench apply --fixture=FX --dir=WORK --writers=N --cold=on

`--cold=on` exists only in B: the store thread gets no entry through the ring and reads every one from the fixture's log. Builds alternate A B B A, three rounds; the cold rows run once after each round. The time is the bench's `elapsed` per message; CPU is user + system per message, of the whole process. Both leave out the bench's own reads of the log, and with them whatever the other threads did during those reads.

## Hot rows: every run
### writers 0, store off

| Run | Build | Elapsed µs/msg | CPU µs/msg | Allocations |
|---|---|---|---|---|
| 1 | A | 1.018 | 0.997 | 45 |
| 2 | B | 1.016 | 0.995 | 45 |
| 3 | B | 1.016 | 0.991 | 45 |
| 4 | A | 1.014 | 0.990 | 45 |
| 5 | A | 1.002 | 0.980 | 45 |
| 6 | B | 1.012 | 0.991 | 45 |
| 7 | B | 1.010 | 0.988 | 45 |
| 8 | A | 1.012 | 0.989 | 45 |
| 9 | A | 1.022 | 0.998 | 45 |
| 10 | B | 1.037 | 1.012 | 45 |
| 11 | B | 1.063 | 1.038 | 45 |
| 12 | A | 1.036 | 1.013 | 45 |

### writers 0, store on

| Run | Build | Elapsed µs/msg | CPU µs/msg | Allocations |
|---|---|---|---|---|
| 1 | A | 0.572 | 0.676 | 39 |
| 2 | B | 0.547 | 0.679 | 38 |
| 3 | B | 0.548 | 0.672 | 37 |
| 4 | A | 0.547 | 0.679 | 37 |
| 5 | A | 0.537 | 0.666 | 39 |
| 6 | B | 0.558 | 0.679 | 39 |
| 7 | B | 0.563 | 0.680 | 37 |
| 8 | A | 0.557 | 0.683 | 38 |
| 9 | A | 0.567 | 0.692 | 37 |
| 10 | B | 0.556 | 0.690 | 38 |
| 11 | B | 0.562 | 0.694 | 36 |
| 12 | A | 0.548 | 0.681 | 37 |

### writers 2, store on

| Run | Build | Elapsed µs/msg | CPU µs/msg | Allocations |
|---|---|---|---|---|
| 1 | A | 0.504 | 1.247 | 43 |
| 2 | B | 0.509 | 1.254 | 43 |
| 3 | B | 0.508 | 1.255 | 49 |
| 4 | A | 0.497 | 1.246 | 41 |
| 5 | A | 0.488 | 1.213 | 41 |
| 6 | B | 0.507 | 1.251 | 45 |
| 7 | B | 0.522 | 1.269 | 43 |
| 8 | A | 0.511 | 1.272 | 44 |
| 9 | A | 0.500 | 1.238 | 38 |
| 10 | B | 0.525 | 1.277 | 47 |
| 11 | B | 0.541 | 1.269 | 37 |
| 12 | A | 0.498 | 1.237 | 44 |

### writers 2, store on: a second set
The first set put B about 3% above A on this row, so it was run again alone, eight rounds of A B B A.

| Run | Build | Elapsed µs/msg | CPU µs/msg |
|---|---|---|---|
| 1 | A | 0.526 | 1.283 |
| 2 | B | 0.546 | 1.321 |
| 3 | B | 0.552 | 1.309 |
| 4 | A | 0.516 | 1.271 |
| 5 | A | 0.514 | 1.283 |
| 6 | B | 0.519 | 1.273 |
| 7 | B | 0.517 | 1.281 |
| 8 | A | 0.521 | 1.284 |
| 9 | A | 0.516 | 1.284 |
| 10 | B | 0.528 | 1.301 |
| 11 | B | 0.552 | 1.300 |
| 12 | A | 0.532 | 1.311 |
| 13 | A | 0.518 | 1.278 |
| 14 | B | 0.508 | 1.242 |
| 15 | B | 0.503 | 1.241 |
| 16 | A | 0.512 | 1.270 |
| 17 | A | 0.513 | 1.274 |
| 18 | B | 0.566 | 1.316 |
| 19 | B | 0.521 | 1.273 |
| 20 | A | 0.536 | 1.322 |
| 21 | A | 0.520 | 1.280 |
| 22 | B | 0.517 | 1.266 |
| 23 | B | 0.512 | 1.256 |
| 24 | A | 0.512 | 1.267 |
| 25 | A | 0.505 | 1.246 |
| 26 | B | 0.516 | 1.272 |
| 27 | B | 0.495 | 1.243 |
| 28 | A | 0.499 | 1.235 |
| 29 | A | 0.517 | 1.268 |
| 30 | B | 0.684 | 1.373 |
| 31 | B | 0.684 | 1.367 |
| 32 | A | 0.564 | 1.363 |

## Hot rows: medians

| Row | Runs each | A elapsed µs/msg (min-max) | B elapsed µs/msg (min-max) | A CPU µs/msg | B CPU µs/msg |
|---|---|---|---|---|---|
| writers 0, store off | 6 | 1.016 (1.002-1.036) | 1.016 (1.010-1.063) | 0.993 | 0.993 |
| writers 0, store on | 6 | 0.552 (0.537-0.572) | 0.557 (0.547-0.563) | 0.680 | 0.679 |
| writers 2, store on | 6 | 0.499 (0.488-0.511) | 0.516 (0.507-0.541) | 1.242 | 1.262 |
| writers 2, store on (second set) | 16 | 0.516 (0.499-0.564) | 0.520 (0.495-0.684) | 1.279 | 1.277 |

## Cold rows (B only): every run

| Row | Run | Elapsed µs/msg | CPU µs/msg | Allocations | Entries read from the log | Episodes |
|---|---|---|---|---|---|---|
| writers 0, cold on | 1 | 0.851 | 0.986 | 417 | 52,429 | 484 |
| writers 0, cold on | 2 | 0.854 | 0.980 | 464 | 52,429 | 496 |
| writers 0, cold on | 3 | 0.885 | 1.020 | 445 | 52,429 | 489 |
| writers 2, cold on | 1 | 0.378 | 0.993 | 192 | 52,429 | 15,624 |
| writers 2, cold on | 2 | 0.391 | 1.041 | 188 | 52,429 | 17,924 |
| writers 2, cold on | 3 | 0.408 | 1.078 | 176 | 52,429 | 18,357 |

An episode is one stretch in which the store read from the log; it ends when the store has stored every decided entry.

## Reading
- Hot rows: no change that these runs can show. Writers 0 is level in both rows. Writers 2 with the store thread was 3% slower in the first set of six runs and level in the second set of sixteen (medians within 1%), with the same CPU per message in both builds; the ranges overlap.
- Cold rows are NOT a cost per entry against the hot rows. The measured span leaves out the bench's own log reads, and in a cold run the store thread works through them. What the rows do show: every entry took the log path, and the run finished with the same bytes written.
- Allocations rise from about 40 to 180-460 per run in the cold rows: the store frees its two buffers each time it has caught up and allocates them again at the next episode. Whether to keep them is open.
- The three sizes of this change (64 MB of kept entries per group, 4 MB per buffer, two buffers) are guesses. These rows are the first numbers for them, on a laptop; no server run and no Linux run was made for this change.
