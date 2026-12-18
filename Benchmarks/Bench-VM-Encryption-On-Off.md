# File encryption on against off

Up: [Benchmarks](Benchmarks)

- What: the cost of `file_encryption_enabled` (AES-256-GCM per block) on the publish path.
- Date: 2026-12-16. Tree: the PR 286 branch with segment writeback 8 MB / 1 s.

## Machine
GCP n2-standard-32 (Intel Xeon 2.8 GHz, 16 cores / 32 threads, 125 GB), us-central1-a, Debian 13 (kernel 6.12.121+deb13-cloud-amd64), GCC 14.2.0, RelWithDebInfo. One node, standalone (no replication), `network_threads = 2`, file encryption on unless a table says otherwise. Data on one local NVMe SSD (375 GB). The VM was created for these runs and deleted after; load average under 1.5 at the start of each round.

## Rows
Each round restarts the node on an empty data folder and runs the rows in this order, all with `rr_bench publish`, durable (each request waits for the log fsync):
- `prefill-1k`: 400,000 messages of 1 KB in transactions of 100, 4 connections.
- `prefill-1m`: 2,000 messages of 1 MB in transactions of 4, 4 connections.
- `pmc-1k-cC-iN`: 15 s of single 1 KB publishes over C connections with N requests in flight on each.
- `pbt-SIZE-cC-iN-bB`: the same with transactions of B messages.

Columns: msg/s over the row; latency of each request (for transactions, of the transaction); node cores = node CPU seconds over the row's wall time; errors = failed requests. Percentiles are the lower bound of the histogram bucket, as `rr_bench` reports them.

Round names: `enc-true|false-rN`, rotated.

## Results

| Round | Row | msg/s | p50 ms | p99 ms | p99.9 ms | p99.99 ms | node cores | errors |
|---|---|---|---|---|---|---|---|---|
| enc-false-r1 | prefill-1k | 193k | 33.5 | 41.7 | 51.5 | 51.5 | 0.6 | 0 |
| enc-false-r1 | prefill-1m | 198 | 1.25 s | 1.74 s | 1.79 s | 1.79 s | 0.5 | 0 |
| enc-false-r1 | pmc-1k-c16-i16 | 112k | 1.8 | 7.7 | 40.2 | 169.0 | 2.2 | 0 |
| enc-false-r1 | pmc-1k-c64-i4 | 95k | 2.0 | 6.4 | 38.9 | 1.02 s | 2.2 | 0 |
| enc-false-r1 | pmc-1k-c64-i32 | 110k | 15.2 | 50.7 | 1.76 s | 1.76 s | 2.4 | 0 |
| enc-false-r2 | prefill-1k | 193k | 33.3 | 44.8 | 52.2 | 52.2 | 0.6 | 0 |
| enc-false-r2 | prefill-1m | 199 | 1.24 s | 1.80 s | 1.96 s | 1.96 s | 0.5 | 0 |
| enc-false-r2 | pmc-1k-c16-i16 | 126k | 1.7 | 5.7 | 8.6 | 92.7 | 2.4 | 0 |
| enc-false-r2 | pmc-1k-c64-i4 | 97k | 2.0 | 6.1 | 33.5 | 1.01 s | 2.3 | 0 |
| enc-false-r2 | pmc-1k-c64-i32 | 118k | 13.9 | 50.7 | 1.78 s | 1.79 s | 2.4 | 0 |
| enc-false-r3 | prefill-1k | 193k | 33.5 | 44.8 | 50.9 | 50.9 | 0.6 | 0 |
| enc-false-r3 | prefill-1m | 198 | 1.25 s | 1.84 s | 1.89 s | 1.89 s | 0.5 | 0 |
| enc-false-r3 | pmc-1k-c16-i16 | 114k | 1.8 | 6.9 | 39.7 | 75.8 | 2.2 | 0 |
| enc-false-r3 | pmc-1k-c64-i4 | 98k | 1.9 | 6.3 | 26.2 | 962.6 | 2.3 | 0 |
| enc-false-r3 | pmc-1k-c64-i32 | 117k | 14.4 | 49.9 | 1.82 s | 1.83 s | 2.4 | 0 |
| enc-true-r1 | prefill-1k | 190k | 19.1 | 64.0 | 65.5 | 65.5 | 0.7 | 0 |
| enc-true-r1 | prefill-1m | 197 | 1.27 s | 1.85 s | 1.89 s | 1.89 s | 0.6 | 0 |
| enc-true-r1 | pmc-1k-c16-i16 | 113k | 2.0 | 6.2 | 32.6 | 59.9 | 2.4 | 0 |
| enc-true-r1 | pmc-1k-c64-i4 | 88k | 2.1 | 7.1 | 40.2 | 938.0 | 2.3 | 0 |
| enc-true-r1 | pmc-1k-c64-i32 | 118k | 13.4 | 51.7 | 917.5 | 1.75 s | 2.6 | 0 |
| enc-true-r2 | prefill-1k | 193k | 32.4 | 43.0 | 56.1 | 56.1 | 0.7 | 0 |
| enc-true-r2 | prefill-1m | 198 | 1.26 s | 1.79 s | 1.91 s | 1.91 s | 0.6 | 0 |
| enc-true-r2 | pmc-1k-c16-i16 | 102k | 2.1 | 6.9 | 37.4 | 59.4 | 2.2 | 0 |
| enc-true-r2 | pmc-1k-c64-i4 | 90k | 2.1 | 6.0 | 32.8 | 929.8 | 2.4 | 0 |
| enc-true-r2 | pmc-1k-c64-i32 | 121k | 13.6 | 46.3 | 1.78 s | 1.78 s | 2.6 | 0 |
| enc-true-r3 | prefill-1k | 193k | 32.5 | 45.3 | 56.6 | 56.8 | 0.8 | 0 |
| enc-true-r3 | prefill-1m | 197 | 1.23 s | 1.82 s | 1.86 s | 1.86 s | 0.6 | 0 |
| enc-true-r3 | pmc-1k-c16-i16 | 111k | 2.0 | 6.3 | 9.1 | 57.9 | 2.4 | 0 |
| enc-true-r3 | pmc-1k-c64-i4 | 94k | 2.1 | 6.5 | 8.8 | 946.2 | 2.4 | 0 |
| enc-true-r3 | pmc-1k-c64-i32 | 121k | 13.8 | 25.9 | 942.1 | 1.77 s | 2.7 | 0 |

## Summary (from the tables)
- Throughput is within the noise in most rows (c16 medians 111k on, 114k off); c64-i4 runs about 8% faster off (95-98k against 88-90k).
- Node CPU per message (node CPU seconds of the row over its messages), medians of 3 rounds:

| Row | off µs/msg | on µs/msg | cost |
|---|---|---|---|
| pmc-1k-c16-i16 | 19.5 | 21.4 | +1.9 (+10%) |
| pmc-1k-c64-i4 | 23.9 | 26.7 | +2.8 (+12%) |
| pmc-1k-c64-i32 | 21.0 | 21.9 | +0.9 (+4%) |
