# Throughput ceiling of one node (1M msg/s push)

Up: [Benchmarks](Benchmarks)

- Question: how far one standalone node goes with batched 1 KB and 256 B transactions.
- Date: 2026-12-16. Tree: the PR 286 branch (writeback defaults). `txlog_dir` on its own local SSD volume.

## Machine
GCP n2-standard-32 (Intel Xeon 2.8 GHz, 16 cores / 32 threads, 125 GB), us-central1-a, Debian 13 (kernel 6.12.121+deb13-cloud-amd64), GCC 14.2.0, RelWithDebInfo. One node, standalone (no replication), `network_threads = 2`, file encryption on unless a table says otherwise. Data on one local NVMe SSD (375 GB). The VM was created for these runs and deleted after; load average under 1.5 at the start of each round.

## Rows
Each round restarts the node on an empty data folder and runs the rows in this order, all with `rr_bench publish`, durable (each request waits for the log fsync):
- `prefill-1k`: 400,000 messages of 1 KB in transactions of 100, 4 connections.
- `prefill-1m`: 2,000 messages of 1 MB in transactions of 4, 4 connections.
- `pmc-1k-cC-iN`: 15 s of single 1 KB publishes over C connections with N requests in flight on each.
- `pbt-SIZE-cC-iN-bB`: the same with transactions of B messages.

Columns: msg/s over the row; latency of each request (for transactions, of the transaction); node cores = node CPU seconds over the row's wall time; errors = failed requests. Percentiles are the lower bound of the histogram bucket, as `rr_bench` reports them.

Rounds: `p1`-`p4` with data on local SSD; `p5` with the data folder on tmpfs (`/dev/shm`), a diagnostic that takes the segment disk away.

## Results

| Round | Row | msg/s | p50 ms | p99 ms | p99.9 ms | p99.99 ms | node cores | errors |
|---|---|---|---|---|---|---|---|---|
| p1 | pbt-1k-c16-i4-b16 | 255k | 3.4 | 9.2 | 32.4 | 1.47 s | 1.8 | 0 |
| p1 | pbt-1k-c16-i4-b64 | 266k | 11.1 | 23.4 | 1.38 s | 1.46 s | 1.4 | 0 |
| p1 | pbt-1k-c16-i4-b256 | 258k | 53.8 | 610.3 | 1.45 s | 1.47 s | 1.4 | 0 |
| p1 | pbt-1k-c64-i4-b64 | 202k | 61.4 | 827.4 | 1.46 s | 1.46 s | 1.5 | 0 |
| p2 | pbt-1k-c16-i4-b64 | 292k | 10.9 | 21.9 | 1.40 s | 1.43 s | 1.3 | 0 |
| p3 | pbt-1k-c64-i4-b64 | 286k | 43.3 | 216.1 | 1.55 s | 1.55 s | 1.4 | 0 |
| p4 | pbt-1k-c64-i4-b64 | 314k | 34.0 | 876.5 | 2.41 s | 2.41 s | 1.5 | 0 |
| p4 | pbt-1k-c64-i8-b64 | 275k | 73.7 | 1.50 s | 1.87 s | 1.88 s | 1.6 | 0 |
| p4 | pbt-256b-c64-i4-b64 | 668k | 15.4 | 32.3 | 4.55 s | 4.55 s | 1.7 | 0 |
| p4 | pbt-256b-c64-i8-b256 | 567k | 141.3 | 4.52 s | 5.01 s | 5.01 s | 1.3 | 0 |
| p5 | pbt-1k-c64-i4-b64 | 404k | 31.4 | 85.0 | 1.11 s | 1.11 s | 1.9 | 0 |
| p5 | pbt-256b-c64-i4-b64 | 718k | 13.7 | 34.6 | 4.23 s | 4.23 s | 1.9 | 0 |

## Summary
- 1 KB: 202-314k msg/s on disk across rounds (c16: 255-266k for batches of 16, 64 and 256, so flat from 16); 404k with the data on tmpfs. 256 B: 567-668k on disk, 718k on tmpfs.
- The limit is the node's main thread at 90-100% of one core in every row (per-thread sampler during the runs, from the session notes; the whole node used 1.3-1.9 cores); the network loops and the flusher were at 30-60%.
- perf on `pbt-1k-c64-i4-b64` (from the session notes): id set probe 9.7%, `rr_idindex_find` 6.3%, CRC32C 3.9%, `rr_idindex_write` 3.3% (the roll seal).
- This led to the group-threads work: the segment write and the roll leave the Raft thread (W0-W3a so far).
