# S3d: hold a topic attach until its dropped namesake is settled

Up: [Benchmarks](Benchmarks)

- Change: [PR 429](https://github.com/ratchet-relay/ratchet-server/pull/429) (issue 394): before each entry of a data group is applied, Raft asks the server whether it is ready; a topic attach whose name has a tombstone waits.
- Before (A): `2ec3a44` (origin/main). After (B): `b02461d`, the PR 429 commit on `2ec3a44`.
- Date: 2026-12-21. Every number below is generated from the raw `rr_bench` records of the run.

## What could cost more
Per applied entry of a data group (never the cluster group): one more entry fetch and release from the consensus window, one indirect call and one compare of the entry kind. Only a topic attach decodes its payload and looks at the tombstones. These are exact counts from the code, not measurements.

## Machine
Apple M5 Pro (18 cores), 48 GB, macOS 26.6.2, Apple clang 21.0.0. Build: `RelWithDebInfo`, `RR_BENCH=ON`, `RR_TEST_HOOKS=OFF`, both sides. Load average 2.7 to 5.8 during the runs (desktop apps, no other test runs). Files on the internal SSD.

## How it was run
`rr_bench replicate` founds a 3-node cluster in one process over real TCP and TLS on 127.0.0.1 and commits on the leader of the default group until every node applied every message. Rounds alternate A B, then B A. Certificates from `tools/bench_certs.sh`.

    rr_bench replicate --dir=D --certs=C --ports=27543,27544,27545 -n 3000 -z 1KB --inflight=1
    rr_bench replicate --dir=D --certs=C --ports=27543,27544,27545 -n 40000 -z 1KB --inflight=16

Columns: msg/s over the whole run; commit ms is the mean time from proposal to apply on the leader; allocations per message from the `rr_bench` counters. The CPU of the ticking thread is left out: it ticks in a loop, so its CPU equals the run time.

| Row | Round | Order | A msg/s | B msg/s | A commit ms | B commit ms | A allocs/msg | B allocs/msg |
|---|---|---|---|---|---|---|---|---|
| 1 KB, inflight 1 | 1 | A B | 153 | 158 | 6.49 | 6.28 | 19.879 | 19.852 |
| 1 KB, inflight 1 | 2 | B A | 128 | 123 | 7.78 | 8.11 | 20.046 | 20.091 |
| 1 KB, inflight 1 | 3 | A B | 161 | 158 | 6.16 | 6.31 | 19.834 | 19.852 |
| 1 KB, inflight 1 | 4 | B A | 158 | 158 | 6.29 | 6.27 | 19.852 | 19.852 |
| 1 KB, inflight 1 | 5 | A B | 160 | 158 | 6.26 | 6.32 | 19.844 | 19.852 |
| 1 KB, inflight 16 | 1 | A B | 1219 | 976 | 13.05 | 16.39 | 5.073 | 5.128 |
| 1 KB, inflight 16 | 2 | B A | 1281 | 1117 | 12.46 | 14.25 | 5.068 | 5.106 |
| 1 KB, inflight 16 | 3 | A B | 1290 | 1266 | 12.33 | 12.62 | 5.071 | 5.078 |
| 1 KB, inflight 16 | 4 | B A | 1273 | 1265 | 12.51 | 12.64 | 5.066 | 5.081 |
| 1 KB, inflight 16 | 5 | A B | 1290 | 1290 | 12.34 | 12.40 | 5.071 | 5.069 |
| 1 KB, inflight 16 | 6 | B A | 1177 | 1258 | 13.59 | 12.68 | 5.045 | 5.080 |
| 1 KB, inflight 16 | 7 | A B | 1124 | 1130 | 14.17 | 14.15 | 5.020 | 5.065 |
| 1 KB, inflight 16 | 8 | B A | 1290 | 1117 | 12.37 | 14.27 | 5.076 | 5.042 |

## Reading
- `--inflight=1`: medians 158 against 158 msg/s.
- `--inflight=16`: the runs fall in two groups, near 1,280 msg/s (commit 12.4 ms) and near 1,120 (14.2 ms), on both sides: A in rounds 6 and 7, B in rounds 1, 2, 7 and 8. Medians A 1,277, B 1,194. Eight rounds do not tell whether B falls in the slow group more often.
- Allocations per message are the same.
- Every row is bound by the log sync (a commit of 6 to 14 ms). Against that, the added work per entry (one callback and one compare) cannot be resolved on this machine, either way. A CPU-bound measure of the apply path (`rr_bench apply`) does not go through Raft and so does not see the change.

