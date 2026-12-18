# Issue 300 S4: rrc_publish_poll gives one answer by pointer

Up: [Benchmarks](Benchmarks)

- Change: [PR 351](https://github.com/ratchet-relay/ratchet-server/pull/351), issue 300 slice S4
- Date: 2026-12-18

## What was measured
Whether giving one publish answer per `rrc_publish_poll` call, by pointer into the connection, costs the client CPU against the old form that filled a caller array with every answer that had come. The client CPU (user plus system time of the `rr_bench` process, which links librr_client) per committed message is the measure: one node answers a connection's requests one at a time, so the message rate is the node's, not the client's.

`rr_bench publish --client=library` (new in this change) sends with `rrc_publish_send` and reads answers with `rrc_publish_poll`; `--client=frames` builds its frames itself and does not use the two calls, so its rows are the drift control.

## Machine
Apple M5 Pro (18 cores), 48 GB, macOS 26.6.2, Apple clang 21.0.0.21000101, RelWithDebInfo, `RR_BENCH=ON`, `RR_TEST_HOOKS=OFF`. Load average 2.06 to 6.35 from other work during the runs (a Linux VM of another test rig), logged per row. One standalone `rrd` on 127.0.0.1, file encryption on, `fsync_policy = interval` (so the log sync does not hide client cost). Node logs: no ERROR lines.

## Builds
- Before: main at 721fa6e plus the `--client` mode on the old `rrc_publish_poll` (array, cap, count). Its records show git `unknown`: it was built from a copy of the tree.
- After: the same plus the change (records: git 721fa6e, dirty).
- Only librr_client and `rr_bench` differ, so each round runs one node (the after `rrd`) and both `rr_bench` binaries against it.

## Method
- 5 rounds. In each, every row runs both builds back to back, A B then B A, the order flipping per row and per round. A fresh node per round.
- Each run: `rr_bench publish --topic=t --client=CLIENT --message-size=SIZE --connections=N --inflight=16 --duration=5s` (16 is the node's `client_max_in_flight`).
- CPU and allocations are per committed message; latency is from the planned send to the answer.

## Results
Client CPU, µs per message, each round (before / after):

| Row | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 | Median after / before |
|---|---|---|---|---|---|---:|
| library, 100 B, 1 conn | 22.52 / 24.13 | 24.65 / 24.33 | 23.78 / 24.49 | 23.78 / 22.96 | 23.70 / 23.64 | 0.998 |
| library, 100 B, 4 conns | 22.96 / 22.92 | 21.50 / 20.63 | 21.23 / 21.43 | 23.22 / 23.65 | 23.90 / 23.01 | 0.998 |
| library, 1 KB, 1 conn | 24.08 / 24.94 | 26.78 / 25.87 | 26.08 / 26.58 | 25.92 / 26.05 | 25.94 / 25.55 | 1.005 |
| library, 1 KB, 4 conns | 23.32 / 21.03 | 21.43 / 23.33 | 23.15 / 24.42 | 25.46 / 25.81 | 25.16 / 25.78 | 1.024 |
| frames, 100 B, 1 conn | 20.93 / 20.48 | 20.76 / 21.19 | 21.63 / 22.42 | 20.40 / 20.24 | 20.67 / 20.93 | 1.012 |
| frames, 100 B, 4 conns | 19.10 / 19.30 | 19.82 / 19.77 | 19.83 / 19.85 | 20.92 / 21.00 | 21.18 / 20.62 | 1.001 |
| frames, 1 KB, 1 conn | 20.48 / 22.96 | 23.14 / 22.57 | 22.19 / 22.07 | 21.92 / 22.48 | 18.60 / 21.62 | 1.025 |
| frames, 1 KB, 4 conns | 21.40 / 19.70 | 21.58 / 21.29 | 22.67 / 22.60 | 22.82 / 22.59 | 20.60 / 14.08 | 0.986 |

Medians over the rounds:

| Row | Build | msg/s | Client CPU µs/msg | Allocations/msg | Mean latency ms |
|---|---|---:|---:|---:|---:|
| library, 100 B, 1 conn | before | 2217 | 23.78 | 2.00 | 7.2 |
| library, 100 B, 1 conn | after | 1814 | 24.13 | 2.00 | 8.6 |
| library, 100 B, 4 conns | before | 7144 | 22.96 | 2.00 | 8.9 |
| library, 100 B, 4 conns | after | 7465 | 22.92 | 2.00 | 8.3 |
| library, 1 KB, 1 conn | before | 1957 | 25.94 | 2.00 | 8.1 |
| library, 1 KB, 1 conn | after | 1974 | 25.87 | 2.00 | 7.9 |
| library, 1 KB, 4 conns | before | 6781 | 23.32 | 2.00 | 9.4 |
| library, 1 KB, 4 conns | after | 7539 | 24.42 | 2.00 | 8.2 |
| frames, 100 B, 1 conn | before | 1872 | 20.76 | 1.00 | 8.5 |
| frames, 100 B, 1 conn | after | 1823 | 20.93 | 1.00 | 8.8 |
| frames, 100 B, 4 conns | before | 6573 | 19.83 | 1.00 | 9.7 |
| frames, 100 B, 4 conns | after | 7109 | 19.85 | 1.00 | 9.0 |
| frames, 1 KB, 1 conn | before | 2187 | 21.92 | 1.00 | 7.3 |
| frames, 1 KB, 1 conn | after | 2293 | 22.48 | 1.00 | 7.0 |
| frames, 1 KB, 4 conns | before | 6934 | 21.58 | 1.00 | 9.2 |
| frames, 1 KB, 4 conns | after | 7214 | 21.29 | 1.00 | 8.9 |

## Reading
- No measurable change. The library rows' median after / before CPU ratio lies inside the spread of the frames rows, whose code did not change; single rounds of either move by 10% and more.
- Library against frames: about 3 µs more client CPU per message and one more allocation, the encoded body that `rrc_publish_send` allocates per message. The issue 226 page measured a reused buffer for that and found no gain, so it stays.

## Run it again
The driver and the table program are kept with the project notes (`s4_run.sh BEFORE_BUILD AFTER_BUILD WORK OUT 5`, `s4_page.py OUT`); each run writes one `rr_bench` JSON record.
