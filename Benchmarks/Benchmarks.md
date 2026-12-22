# Benchmarks

Before/after numbers for changes that touch a data path or a background job. One page per change, linked below, newest first.

Rules for a page:
- Give the machine, the OS, the compiler and the build type, and the load when the numbers were taken.
- Run before and after alternately (A B B A), at least three rounds, and show every round, not only an average.
- Label estimates as estimates. A number with no run behind it does not go in the table.
- Give the commands and the program, so anyone can run it again.

| Date | Change | What was measured | Before | After | Machine | Page |
|---|---|---|---|---|---|---|
| 2026-12-21 | S2b3: skip a full store ring, read the gap from the log (PR 436) | `rr_bench apply`, 1 KB, encrypted: elapsed µs per message, writers 0 store off / writers 0 store on / writers 2 store on; new `--cold=on` rows | 1.016 / 0.552 / 0.516 | 1.016 / 0.557 / 0.520: no change; cold on, writers 0 / 2: 0.854 / 0.391 (not comparable, see the page) | Mac M5 Pro | [S2b3](Bench-S2b3-Store-Skip) |
| 2026-12-21 | S3d: hold a topic attach until its dropped namesake is gone (PR 429) | `rr_bench replicate`, 3 nodes, 1 KB, inflight 1 / 16: msg/s, commit ms, allocations per message | 158 / 1,277 msg/s (medians) | 158 / 1,194 msg/s; inflight 16 bimodal on both sides, allocations equal: not resolvable, sync-bound | Mac M5 Pro | [S3d](Bench-S3d-Hold-Topic-Attach) |
| 2026-12-20 | S2a: store half of apply on its own thread (PR 403, PR 405) | publish msg/s, latency and node CPU µs per message, 8 groups, default and tuned config; `rr_bench apply` | default: 1 MB 640 msg/s, p99 1,081 ms at 640 msg/s; 1 KB p99.9 118 ms, 23.3 µs/msg | default: 1 MB 776 msg/s (disk), p99 9.4 ms; 1 KB p99.9 29 ms, 28.8 µs/msg; tuned: level (346k / 357k msg/s), one thread is the ceiling | GCP n2-standard-32 | [S2a](Bench-S2a-Store-Thread) |
| 2026-12-18 | W5a: wake a writer only when it waits (parked, not merged) | `rr_bench apply`, 1 KB, enc off / on, writers 1/2/4: process CPU ns per message | 898-1804 / 1289-2220 | 898-1802 / 1286-2208: no change; CPU rise is parallel writes, not wakes | Mac M5 Pro | [W5a](Bench-W5a-Wake-Only-A-Waiter) |
| 2026-12-18 | Issue 300 S5: consumer batch by pointer, ack by sequence (PR 352) | `rr_bench consume`, msg/s and client CPU per message, 100 B / 1 KB backlog, 1 / 4 consumers, server batch / 4,096; live 1 KB latency | 1.08-10.1M msg/s; 79-476 ns/msg | medians -0.6% to +4.3% msg/s, -3.8% to +0.5% CPU, same allocations: no change | Mac M5 Pro | [Issue 300 S5](Bench-300-S5-Consumer-Batch-By-Pointer) |
| 2026-12-18 | Issue 300 S4: `rrc_publish_poll` gives one answer by pointer (PR 351) | `rr_bench publish --client=library`, client CPU µs per message, 100 B / 1 KB, 1 / 4 connections | 22.96-25.94 | 22.92-25.87; after / before 0.998-1.024 (frames control 0.986-1.025): no change | Mac M5 Pro | [Issue 300 S4](Bench-300-S4-Publish-Poll-By-Pointer) |
| 2026-12-17 | W4a: checkpoint at the written watermark (PR 305) | Raft-thread time per checkpoint, 2 writers, 64 partitions, 40-80 MB dirty | 203-255 ms | 6-35 us; until saved 198-242 ms | Mac M5 Pro | [W4a](Bench-W4a-Checkpoint-At-Written-Watermark) |
| 2026-12-16 | W3b: segment writes on writer threads (PR 301) | `rr_bench apply`, 1 KB, enc on / off: whole-run ns per message (apply-thread) | writers 0: 1363 / 1035 (793 / 673) | writers 4: 979 / 905 (372 / 511); CPU up | Mac M5 Pro | [W3b](Bench-W3b-Segment-Writes-On-Writer-Threads) |
| 2026-12-16 | Issue 226: publish without waiting (PR 298) | one connection, msg/s, 1 KB / 1 MB; reused send buffer | `rrc_publish` 116 / 56 | 16 in flight 602 / 118; reused buffer no gain | Mac M5 Pro | [Issue 226](Bench-226-Publish-Without-Waiting) |
| 2026-12-16 | W3a: run segment writes as runs (PR 295) | `rr_apply_entry`, ns per message, 100 B / 1 KB | 260 / 477 | 254 / 484 (noise) | Mac M5 Pro | [W3a](Bench-W3a-Run-Segment-Writes) |
| 2026-12-16 | Throughput ceiling of one node (baseline) | batched publish, msg/s, 1 KB / 256 B | - | 202-314k / 567-668k | GCP n2-standard-32 | [Ceiling](Bench-VM-Throughput-Ceiling) |
| 2026-12-16 | File encryption off against on | node CPU µs per message, 1 KB | 19.5-23.9 | 21.4-26.7 (+4% to +12%) | GCP n2-standard-32 | [Encryption](Bench-VM-Encryption-On-Off) |
| 2026-12-15 | B282: segment writeback (PR 286) | c64 publish msg/s; p99.9 | 11-32k; 3-9.5 s | 80-94k; 8-42 ms at 8 MB | GCP n2-standard-32 | [B282](Bench-B282-Segment-Writeback) |
