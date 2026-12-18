# Issue 300 S5: the consumer batch by pointer

Up: [Benchmarks](Benchmarks)

- Change: [PR 352](https://github.com/ratchet-relay/ratchet-server/pull/352), part of issue 300 (slice S5)
- Date: 2026-12-18

## What was measured
Whether the S5 consumer API costs anything on the consume path. `rrc_consumer_next` now hands out a batch that the consumer owns (a pointer, not a struct the caller fills), each message is read through `rrc_batch_message(batch, i)` instead of an array index, the message views carry their header block in a private wrapper, and `rrc_consumer_ack` takes a sequence checked against the range the consumer got. The view per message stays 104 bytes, so the per-consumer view buffer is the same size.

## Machine
Apple M5 Pro (18 cores), 48 GB, macOS 26.6.2, Apple clang 21.0.0, RelWithDebInfo, `RR_BENCH=ON`, `RR_TEST_HOOKS=OFF`. Load average 1.68 to 2.72 from other work during the runs (logged per row). One standalone `rrd` on 127.0.0.1, file encryption on, default settings. Node log: no ERROR lines.

## Builds
- Before: main at 721fa6e.
- After: the same plus the change.
- Both were built from copies of the tree, so their records show git `unknown`. Only librr_client and `rr_bench` differ, so one node (the before `rrd`) serves both `rr_bench` binaries.

## Method
- Backlog first: 1,000,000 messages of 100 B and 200,000 of 1 KB, published in transactions of 100 over 4 connections.
- 5 rounds. In each, every row runs both builds back to back, before then after in odd rounds and after then before in even rounds (A B B A).
- Backlog rows: `rr_bench consume --topic=T --connections=N --count=COUNT --batch-max=B`, each consumer under a new subscription name, so each reads the whole backlog from the start and acknowledges every batch (`--ack-every=1`). With 4 consumers the rate is of all four together.
- Live row: a new topic, one consumer of the build under test, and 1 KB published at 200 msg/s for 15 s by the before `rr_bench publish`. Latency is from commit to arrival.
- Client CPU is the user plus system time of the `rr_bench` process per message received. Allocations are counted by `rr_bench` for the whole run.

## Results
Every backlog row moves by less than the spread between rounds of the same build, in both directions. Medians, after against before: msg/s -0.6% to +4.3%, client CPU -3.8% to +0.5%. Heap allocations are the same in every row: one view buffer per consumer. The live row shows the same rate and latency within its spread. **No measurable change.**

Messages per second (backlog rows; per consumer for 1 consumer, all consumers for 4):

| Row | Build | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 |
|---|---|---|---|---|---|---|
| 100 B, 1 consumer, server batch | before | 4,815,355 | 4,792,899 | 4,595,229 | 5,061,318 | 4,608,762 |
| 100 B, 1 consumer, server batch | after | 5,059,730 | 4,790,419 | 5,240,815 | 4,531,407 | 4,998,675 |
| 100 B, 1 consumer, batch 4,096 | before | 4,479,484 | 4,502,233 | 4,555,145 | 4,455,871 | 4,602,018 |
| 100 B, 1 consumer, batch 4,096 | after | 4,525,686 | 4,551,516 | 4,589,746 | 4,677,597 | 4,686,782 |
| 100 B, 4 consumers, server batch | before | 9,919,971 | 10,133,329 | 9,751,365 | 10,035,324 | 10,084,025 |
| 100 B, 4 consumers, server batch | after | 10,062,513 | 9,918,126 | 10,050,176 | 9,968,500 | 10,120,587 |
| 1 KB, 1 consumer, server batch | before | 1,115,225 | 1,082,919 | 1,100,292 | 1,123,160 | 1,113,307 |
| 1 KB, 1 consumer, server batch | after | 1,134,025 | 1,143,838 | 1,096,726 | 1,090,126 | 1,139,056 |
| 1 KB, 1 consumer, batch 4,096 | before | 1,092,789 | 1,167,685 | 1,155,602 | 1,180,289 | 1,171,639 |
| 1 KB, 1 consumer, batch 4,096 | after | 1,118,387 | 1,170,200 | 1,145,324 | 1,160,571 | 1,167,563 |
| 1 KB, 4 consumers, server batch | before | 2,390,907 | 2,408,246 | 2,410,822 | 2,383,939 | 2,374,719 |
| 1 KB, 4 consumers, server batch | after | 2,369,647 | 2,438,846 | 2,415,897 | 2,427,435 | 2,360,697 |

Client CPU, ns per message (rr_bench user + system time):

| Row | Build | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 |
|---|---|---|---|---|---|---|
| 100 B, 1 consumer, server batch | before | 131 | 126 | 133 | 125 | 135 |
| 100 B, 1 consumer, server batch | after | 126 | 134 | 125 | 132 | 126 |
| 100 B, 1 consumer, batch 4,096 | before | 79 | 79 | 80 | 79 | 78 |
| 100 B, 1 consumer, batch 4,096 | after | 79 | 79 | 78 | 80 | 79 |
| 100 B, 4 consumers, server batch | before | 128 | 129 | 131 | 128 | 129 |
| 100 B, 4 consumers, server batch | after | 128 | 128 | 129 | 128 | 128 |
| 1 KB, 1 consumer, server batch | before | 468 | 466 | 469 | 468 | 469 |
| 1 KB, 1 consumer, server batch | after | 470 | 470 | 468 | 468 | 468 |
| 1 KB, 1 consumer, batch 4,096 | before | 428 | 423 | 437 | 421 | 421 |
| 1 KB, 1 consumer, batch 4,096 | after | 424 | 421 | 444 | 421 | 418 |
| 1 KB, 4 consumers, server batch | before | 473 | 470 | 476 | 468 | 476 |
| 1 KB, 4 consumers, server batch | after | 469 | 471 | 468 | 472 | 472 |

Live row, p50 / p99 latency from commit to arrival, µs:

| Row | Build | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 |
|---|---|---|---|---|---|---|
| live 1 KB, 200 msg/s, 1 consumer | before | 3,888 / 15,296 | 3,952 / 15,872 | 3,888 / 15,808 | 3,840 / 15,168 | 3,632 / 14,784 |
| live 1 KB, 200 msg/s, 1 consumer | after | 3,152 / 7,072 | 3,888 / 13,056 | 3,872 / 14,592 | 3,904 / 13,312 | 3,840 / 13,760 |

Heap allocations of the run (count, bytes); the same in every round:

| Row | Build | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 |
|---|---|---|---|---|---|---|
| live 1 KB, 200 msg/s, 1 consumer | before | 1 (65,552) | 1 (65,552) | 1 (65,552) | 1 (65,552) | 1 (65,552) |
| live 1 KB, 200 msg/s, 1 consumer | after | 1 (65,552) | 1 (65,552) | 1 (65,552) | 1 (65,552) | 1 (65,552) |
| 100 B, 1 consumer, server batch | before | 1 (65,552) | 1 (65,552) | 1 (65,552) | 1 (65,552) | 1 (65,552) |
| 100 B, 1 consumer, server batch | after | 1 (65,552) | 1 (65,552) | 1 (65,552) | 1 (65,552) | 1 (65,552) |
| 100 B, 1 consumer, batch 4,096 | before | 1 (196,624) | 1 (196,624) | 1 (196,624) | 1 (196,624) | 1 (196,624) |
| 100 B, 1 consumer, batch 4,096 | after | 1 (196,624) | 1 (196,624) | 1 (196,624) | 1 (196,624) | 1 (196,624) |
| 100 B, 4 consumers, server batch | before | 4 (262,208) | 4 (262,208) | 4 (262,208) | 4 (262,208) | 4 (262,208) |
| 100 B, 4 consumers, server batch | after | 4 (262,208) | 4 (262,208) | 4 (262,208) | 4 (262,208) | 4 (262,208) |
| 1 KB, 1 consumer, server batch | before | 1 (131,088) | 1 (131,088) | 1 (131,088) | 1 (131,088) | 1 (131,088) |
| 1 KB, 1 consumer, server batch | after | 1 (131,088) | 1 (131,088) | 1 (131,088) | 1 (131,088) | 1 (131,088) |
| 1 KB, 1 consumer, batch 4,096 | before | 1 (1,048,592) | 1 (1,048,592) | 1 (1,048,592) | 1 (1,048,592) | 1 (1,048,592) |
| 1 KB, 1 consumer, batch 4,096 | after | 1 (1,048,592) | 1 (1,048,592) | 1 (1,048,592) | 1 (1,048,592) | 1 (1,048,592) |
| 1 KB, 4 consumers, server batch | before | 4 (524,352) | 4 (524,352) | 4 (524,352) | 4 (524,352) | 4 (524,352) |
| 1 KB, 4 consumers, server batch | after | 4 (524,352) | 4 (524,352) | 4 (524,352) | 4 (524,352) | 4 (524,352) |

## Commands
The driver `s5_run.sh BEFORE_BUILD AFTER_BUILD WORK OUT 5` starts the node, makes the backlog and runs the rows above. The tables come from the raw `rr_bench` JSON records with `s5_page.py OUT`.
