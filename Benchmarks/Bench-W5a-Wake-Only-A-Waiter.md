# W5a: wake a writer only when it waits (parked)

Up: [Benchmarks](Benchmarks)

- Change: not merged. Built on 150d77e and parked: it showed no measurable gain.
- Before: origin/main 150d77e. After: the same commit with the change applied.
- Date: 2026-12-18

## What was tried
On every push the apply thread took the writer's mutex and broadcast its condition variable, and
after every batch the writer did the same toward the apply thread and the server's Raft thread.
The change signaled only a thread that had raised a "waiting" flag (flag under the mutex, a
sequentially consistent fence on each side, a second look before the wait). The W3b page named
these wakes as the likely cause of the CPU rise with writers on.

## Machine
Apple M5 Pro (18 cores), 48 GB, macOS 26.6.2, Apple clang 21.0.0, Release build (`-O3`). Load
average about 1 to 3 during the runs. Files on the internal SSD.

## What is measured
`rr_bench apply` over a fixture of 1 GB of 1 KB values (1,048,576 messages, 10,486 transactions of
100), 8 partitions, 64 MB segments, writers 1, 2 and 4, encryption on and off. Rounds run before,
after, after, before, three times. Each run is also timed as a whole process (`/usr/bin/time`),
which counts all writer CPU, also during the log reads. Cells: CPU (user + sys) ns per message for
the whole process, system CPU in brackets. Writes, write bytes and syncs were the same in every run.

| Encryption | Writers | Before | After | Whole run ns/msg, before / after |
|---|---|---|---|---|
| off | 1 | 898 (380) | 898 (380) | 831 / 849 |
| off | 2 | 1238 (695) | 1241 (698) | 828 / 830 |
| off | 4 | 1804 (1238) | 1802 (1237) | 825 / 823 |
| on | 1 | 1289 (394) | 1286 (391) | 1014 / 1011 |
| on | 2 | 1616 (680) | 1610 (676) | 1008 / 1006 |
| on | 4 | 2220 (1224) | 2208 (1214) | 1016 / 1009 |

Means of six runs per side. Every round is in the records kept with the plan notes; the spread
between rounds is larger than any difference above.

## Where the CPU goes instead
One run per writer count, encryption off, the change applied, `/usr/bin/time -l`:

| Writers | Voluntary switches | Involuntary switches | sys s | real s |
|---|---|---|---|---|
| 0 | 172 | 90 | 0.38 | 1.06 |
| 1 | 182 | 229 | 0.39 | 0.85 |
| 2 | 230 | 6,891 | 0.74 | 0.87 |
| 4 | 294 | 21,551 | 1.30 | 0.86 |

## Result
- No measurable change at any writer count, with or without encryption. The change was parked.
- The writers almost never sleep (about 300 voluntary switches against about 84,000 runs), so few
  wakes reached a sleeping thread, and a lock and broadcast with nobody waiting is cheap.
- One writer adds no system CPU over none: the handoff itself is cheap. System CPU and involuntary
  switches grow only with two or more writers in parallel, while user CPU stays flat. The likely
  cause is kernel contention between parallel write calls on APFS; not measured yet.
- Real time is flat from one writer up: the bench reads the log on one thread, which caps it.
- This corrects the W3b page: the CPU rise with writers is not the wakes.

## Not measured here
- Linux. Whether system CPU grows with parallel writers on ext4 or xfs is measured in W5b.
- The server path: `rr_bench apply` does not reach the server's Raft-thread wake.

## Run it again
Build with `cmake -B build-bench -DRR_TEST_HOOKS=ON -DRR_BENCH=ON -DCMAKE_BUILD_TYPE=Release` at
both commits, then for each side, alternating:
```
rr_bench make-fixture --dir=<fixture> --data-size=1GB --message-size=1KB --partitions=8 --segment-size=64MB [--encryption=off]
/usr/bin/time -l rr_bench apply --fixture=<fixture> --dir=<empty work dir> --writers=<1|2|4> --output=<record.json>
```
Remove the work folder between runs.
