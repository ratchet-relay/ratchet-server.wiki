# B282: write back segments early so checkpoints are short

Up: [Benchmarks](Benchmarks)

- Change: [PR 286](https://github.com/ratchet-relay/ratchet-server/pull/286), issue 282. New settings `[storage] segment_writeback_bytes` (default 8 MB) and `segment_writeback_interval` (default 1 s).
- Problem before: the checkpoint fsynced every topic segment on the main thread and froze the node for 5 to 11 s.
- Date: 2026-12-15/16. Tree: the PR 286 branch, built from a source copy (the records say git `unknown`); `0` / `0` is the before state (writeback off).

## Machine
GCP n2-standard-32 (Intel Xeon 2.8 GHz, 16 cores / 32 threads, 125 GB), us-central1-a, Debian 13 (kernel 6.12.121+deb13-cloud-amd64), GCC 14.2.0, RelWithDebInfo. One node, standalone (no replication), `network_threads = 2`, file encryption on unless a table says otherwise. Data on one local NVMe SSD (375 GB). The VM was created for these runs and deleted after; load average under 1.5 at the start of each round.

## Rows
Each round restarts the node on an empty data folder and runs the rows in this order, all with `rr_bench publish`, durable (each request waits for the log fsync):
- `prefill-1k`: 400,000 messages of 1 KB in transactions of 100, 4 connections.
- `prefill-1m`: 2,000 messages of 1 MB in transactions of 4, 4 connections.
- `pmc-1k-cC-iN`: 15 s of single 1 KB publishes over C connections with N requests in flight on each.
- `pbt-SIZE-cC-iN-bB`: the same with transactions of B messages.

Columns: msg/s over the row; latency of each request (for transactions, of the transaction); node cores = node CPU seconds over the row's wall time; errors = failed requests. Percentiles are the lower bound of the histogram bucket, as `rr_bench` reports them.

Round names: `wb-BYTES-INTERVAL-rN` (`0` is off). Rounds of one sweep were rotated between settings.

## Sweep 1: off against on

| Round | Row | msg/s | p50 ms | p99 ms | p99.9 ms | p99.99 ms | node cores | errors |
|---|---|---|---|---|---|---|---|---|
| wb-0-0-r1 | prefill-1k | 263k | 24.4 | 37.4 | 41.7 | 41.7 | 0.9 | 0 |
| wb-0-0-r1 | prefill-1m | 243 | 1.01 s | 1.61 s | 1.67 s | 1.67 s | 0.8 | 0 |
| wb-0-0-r1 | pmc-1k-c16-i16 | 105k | 2.2 | 4.9 | 6.9 | 163.8 | 2.3 | 0 |
| wb-0-0-r1 | pmc-1k-c64-i4 | 20k | 2.2 | 4.6 | 5.73 s | 11.34 s | 0.7 | 52 |
| wb-0-0-r2 | prefill-1k | 368k | 16.8 | 28.4 | 33.5 | 33.5 | 1.2 | 0 |
| wb-0-0-r2 | prefill-1m | 367 | 663.6 | 978.9 | 991.2 | 991.2 | 1.0 | 0 |
| wb-0-0-r2 | pmc-1k-c16-i16 | 123k | 1.9 | 4.0 | 4.8 | 57.6 | 2.5 | 0 |
| wb-0-0-r2 | pmc-1k-c64-i4 | 15k | 2.1 | 4.3 | 7.77 s | 9.18 s | 0.5 | 0 |
| wb-0-0-r3 | prefill-1k | 364k | 16.6 | 29.7 | 32.0 | 32.1 | 1.2 | 0 |
| wb-0-0-r3 | prefill-1m | 357 | 688.1 | 983.0 | 1.04 s | 1.04 s | 1.1 | 0 |
| wb-0-0-r3 | pmc-1k-c16-i16 | 116k | 2.1 | 4.1 | 4.8 | 58.6 | 2.5 | 0 |
| wb-0-0-r3 | pmc-1k-c64-i4 | 16k | 2.3 | 4.9 | 5.08 s | 8.78 s | 0.6 | 0 |
| wb-0-1s-r1 | prefill-1k | 294k | 18.3 | 57.1 | 57.1 | 57.1 | 1.0 | 0 |
| wb-0-1s-r1 | prefill-1m | 192 | 1.29 s | 2.10 s | 2.10 s | 2.10 s | 0.6 | 0 |
| wb-0-1s-r1 | pmc-1k-c16-i16 | 108k | 2.0 | 5.7 | 24.1 | 292.9 | 2.3 | 0 |
| wb-0-1s-r1 | pmc-1k-c64-i4 | 90k | 2.1 | 5.0 | 17.4 | 1.98 s | 2.4 | 0 |
| wb-0-1s-r2 | prefill-1k | 306k | 18.4 | 50.2 | 53.2 | 53.5 | 1.0 | 0 |
| wb-0-1s-r2 | prefill-1m | 189 | 1.30 s | 1.84 s | 2.09 s | 2.09 s | 0.6 | 0 |
| wb-0-1s-r2 | pmc-1k-c16-i16 | 100k | 2.0 | 4.8 | 196.6 | 325.6 | 2.2 | 0 |
| wb-0-1s-r2 | pmc-1k-c64-i4 | 84k | 2.1 | 4.7 | 229.4 | 933.9 | 2.2 | 0 |
| wb-0-1s-r3 | prefill-1k | 308k | 17.0 | 46.6 | 53.8 | 53.8 | 1.1 | 0 |
| wb-0-1s-r3 | prefill-1m | 190 | 1.32 s | 1.82 s | 1.90 s | 1.90 s | 0.6 | 0 |
| wb-0-1s-r3 | pmc-1k-c16-i16 | 111k | 1.9 | 5.2 | 39.2 | 297.0 | 2.3 | 0 |
| wb-0-1s-r3 | pmc-1k-c64-i4 | 93k | 2.0 | 5.0 | 17.2 | 958.5 | 2.4 | 0 |
| wb-256MB-1s-r1 | prefill-1k | 290k | 18.3 | 57.3 | 62.0 | 76.3 | 1.0 | 0 |
| wb-256MB-1s-r1 | prefill-1m | 189 | 1.27 s | 1.82 s | 2.09 s | 2.09 s | 0.6 | 0 |
| wb-256MB-1s-r1 | pmc-1k-c16-i16 | 91k | 2.1 | 4.8 | 225.3 | 464.9 | 1.9 | 0 |
| wb-256MB-1s-r1 | pmc-1k-c64-i4 | 80k | 2.1 | 4.6 | 292.9 | 1.16 s | 2.2 | 0 |
| wb-256MB-1s-r2 | prefill-1k | 268k | 18.4 | 65.0 | 70.7 | 71.2 | 0.9 | 0 |
| wb-256MB-1s-r2 | prefill-1m | 193 | 1.29 s | 1.97 s | 2.06 s | 2.06 s | 0.6 | 0 |
| wb-256MB-1s-r2 | pmc-1k-c16-i16 | 103k | 2.0 | 4.9 | 71.2 | 305.2 | 2.2 | 0 |
| wb-256MB-1s-r2 | pmc-1k-c64-i4 | 86k | 2.0 | 4.9 | 231.4 | 946.2 | 2.3 | 0 |
| wb-256MB-1s-r3 | prefill-1k | 305k | 18.4 | 45.1 | 52.2 | 52.5 | 1.1 | 0 |
| wb-256MB-1s-r3 | prefill-1m | 189 | 1.29 s | 2.09 s | 2.28 s | 2.28 s | 0.6 | 0 |
| wb-256MB-1s-r3 | pmc-1k-c16-i16 | 106k | 2.0 | 4.9 | 29.1 | 454.7 | 2.3 | 0 |
| wb-256MB-1s-r3 | pmc-1k-c64-i4 | 87k | 2.1 | 5.0 | 207.9 | 950.3 | 2.3 | 0 |
| wb-64MB-0-r1 | prefill-1k | 215k | 31.0 | 56.8 | 57.1 | 57.1 | 0.7 | 0 |
| wb-64MB-0-r1 | prefill-1m | 197 | 1.24 s | 1.88 s | 1.96 s | 1.96 s | 0.6 | 0 |
| wb-64MB-0-r1 | pmc-1k-c16-i16 | 102k | 2.1 | 5.0 | 58.9 | 315.4 | 2.2 | 0 |
| wb-64MB-0-r1 | pmc-1k-c64-i4 | 88k | 2.1 | 5.6 | 25.7 | 1.89 s | 2.3 | 0 |
| wb-64MB-0-r2 | prefill-1k | 223k | 30.6 | 45.6 | 52.0 | 52.0 | 0.8 | 0 |
| wb-64MB-0-r2 | prefill-1m | 199 | 1.18 s | 1.89 s | 1.90 s | 1.90 s | 0.6 | 0 |
| wb-64MB-0-r2 | pmc-1k-c16-i16 | 113k | 2.0 | 5.2 | 18.4 | 175.1 | 2.4 | 0 |
| wb-64MB-0-r2 | pmc-1k-c64-i4 | 84k | 2.1 | 4.9 | 164.9 | 1.17 s | 2.3 | 0 |
| wb-64MB-0-r3 | prefill-1k | 222k | 31.4 | 47.9 | 54.3 | 54.5 | 0.8 | 0 |
| wb-64MB-0-r3 | prefill-1m | 195 | 1.25 s | 1.86 s | 1.87 s | 1.87 s | 0.6 | 0 |
| wb-64MB-0-r3 | pmc-1k-c16-i16 | 100k | 2.1 | 5.0 | 58.9 | 311.3 | 2.2 | 0 |
| wb-64MB-0-r3 | pmc-1k-c64-i4 | 84k | 2.2 | 5.6 | 158.7 | 1.05 s | 2.3 | 0 |
| wb-64MB-1s-r1 | prefill-1k | 222k | 30.7 | 52.0 | 57.3 | 57.3 | 0.8 | 0 |
| wb-64MB-1s-r1 | prefill-1m | 195 | 1.17 s | 2.24 s | 2.38 s | 2.38 s | 0.6 | 0 |
| wb-64MB-1s-r1 | pmc-1k-c16-i16 | 91k | 2.1 | 4.7 | 204.8 | 319.5 | 2.0 | 0 |
| wb-64MB-1s-r1 | pmc-1k-c64-i4 | 89k | 2.1 | 5.5 | 21.5 | 2.02 s | 2.4 | 0 |
| wb-64MB-1s-r2 | prefill-1k | 221k | 29.2 | 53.0 | 57.6 | 57.6 | 0.8 | 0 |
| wb-64MB-1s-r2 | prefill-1m | 194 | 1.25 s | 1.97 s | 2.02 s | 2.02 s | 0.6 | 0 |
| wb-64MB-1s-r2 | pmc-1k-c16-i16 | 110k | 2.0 | 5.8 | 24.8 | 226.3 | 2.3 | 0 |
| wb-64MB-1s-r2 | pmc-1k-c64-i4 | 87k | 2.1 | 4.9 | 152.6 | 1.16 s | 2.3 | 0 |
| wb-64MB-1s-r3 | prefill-1k | 221k | 26.6 | 55.8 | 57.1 | 57.1 | 0.8 | 0 |
| wb-64MB-1s-r3 | prefill-1m | 199 | 1.20 s | 1.75 s | 1.84 s | 1.84 s | 0.6 | 0 |
| wb-64MB-1s-r3 | pmc-1k-c16-i16 | 107k | 2.0 | 5.1 | 30.1 | 303.1 | 2.3 | 0 |
| wb-64MB-1s-r3 | pmc-1k-c64-i4 | 87k | 2.1 | 5.0 | 209.9 | 1.11 s | 2.3 | 0 |
| wb-8MB-1s-r1 | prefill-1k | 193k | 32.5 | 42.8 | 56.1 | 56.3 | 0.7 | 0 |
| wb-8MB-1s-r1 | prefill-1m | 197 | 1.24 s | 1.90 s | 2.06 s | 2.06 s | 0.6 | 0 |
| wb-8MB-1s-r1 | pmc-1k-c16-i16 | 111k | 2.0 | 6.2 | 29.7 | 59.1 | 2.3 | 0 |
| wb-8MB-1s-r1 | pmc-1k-c64-i4 | 91k | 2.1 | 6.2 | 35.6 | 942.1 | 2.4 | 0 |
| wb-8MB-1s-r2 | prefill-1k | 193k | 32.4 | 43.8 | 57.3 | 57.3 | 0.7 | 0 |
| wb-8MB-1s-r2 | prefill-1m | 196 | 1.24 s | 2.15 s | 2.16 s | 2.16 s | 0.6 | 0 |
| wb-8MB-1s-r2 | pmc-1k-c16-i16 | 105k | 2.1 | 6.5 | 38.9 | 64.0 | 2.2 | 0 |
| wb-8MB-1s-r2 | pmc-1k-c64-i4 | 87k | 2.1 | 7.2 | 40.7 | 913.4 | 2.3 | 0 |
| wb-8MB-1s-r3 | prefill-1k | 193k | 33.0 | 42.8 | 52.5 | 52.7 | 0.7 | 0 |
| wb-8MB-1s-r3 | prefill-1m | 195 | 1.22 s | 1.77 s | 1.79 s | 1.79 s | 0.6 | 0 |
| wb-8MB-1s-r3 | pmc-1k-c16-i16 | 101k | 2.2 | 6.7 | 40.2 | 60.2 | 2.2 | 0 |
| wb-8MB-1s-r3 | pmc-1k-c64-i4 | 88k | 2.1 | 7.0 | 38.4 | 970.8 | 2.3 | 0 |

## Sweep 2: size, interval 1 s

| Round | Row | msg/s | p50 ms | p99 ms | p99.9 ms | p99.99 ms | node cores | errors |
|---|---|---|---|---|---|---|---|---|
| wb-16MB-1s-r1 | prefill-1k | 196k | 33.5 | 44.5 | 52.0 | 52.0 | 0.7 | 0 |
| wb-16MB-1s-r1 | prefill-1m | 198 | 1.23 s | 1.97 s | 2.01 s | 2.01 s | 0.6 | 0 |
| wb-16MB-1s-r1 | pmc-1k-c16-i16 | 100k | 2.2 | 7.6 | 64.0 | 115.7 | 2.2 | 0 |
| wb-16MB-1s-r1 | pmc-1k-c64-i4 | 89k | 2.1 | 7.6 | 68.6 | 962.6 | 2.4 | 0 |
| wb-16MB-1s-r2 | prefill-1k | 196k | 33.8 | 46.3 | 51.5 | 52.5 | 0.7 | 0 |
| wb-16MB-1s-r2 | prefill-1m | 199 | 1.21 s | 1.88 s | 1.92 s | 1.92 s | 0.6 | 0 |
| wb-16MB-1s-r2 | pmc-1k-c16-i16 | 109k | 2.0 | 6.8 | 59.1 | 143.4 | 2.3 | 0 |
| wb-16MB-1s-r2 | pmc-1k-c64-i4 | 91k | 2.1 | 6.1 | 58.1 | 1.83 s | 2.4 | 0 |
| wb-16MB-1s-r3 | prefill-1k | 195k | 34.8 | 46.1 | 52.7 | 53.0 | 0.7 | 0 |
| wb-16MB-1s-r3 | prefill-1m | 198 | 1.25 s | 1.88 s | 2.34 s | 2.34 s | 0.6 | 0 |
| wb-16MB-1s-r3 | pmc-1k-c16-i16 | 114k | 2.0 | 6.8 | 12.5 | 65.5 | 2.4 | 0 |
| wb-16MB-1s-r3 | pmc-1k-c64-i4 | 87k | 2.1 | 7.4 | 80.4 | 946.2 | 2.3 | 0 |
| wb-32MB-1s-r1 | prefill-1k | 205k | 32.4 | 48.9 | 50.9 | 51.7 | 0.7 | 0 |
| wb-32MB-1s-r1 | prefill-1m | 194 | 1.27 s | 1.93 s | 1.94 s | 1.94 s | 0.6 | 0 |
| wb-32MB-1s-r1 | pmc-1k-c16-i16 | 107k | 2.0 | 7.3 | 79.4 | 162.8 | 2.3 | 0 |
| wb-32MB-1s-r1 | pmc-1k-c64-i4 | 86k | 2.1 | 6.6 | 144.4 | 942.1 | 2.3 | 0 |
| wb-32MB-1s-r2 | prefill-1k | 205k | 32.4 | 46.1 | 52.5 | 52.5 | 0.7 | 0 |
| wb-32MB-1s-r2 | prefill-1m | 195 | 1.25 s | 1.87 s | 1.87 s | 1.87 s | 0.6 | 0 |
| wb-32MB-1s-r2 | pmc-1k-c16-i16 | 101k | 2.1 | 7.4 | 91.6 | 159.7 | 2.2 | 0 |
| wb-32MB-1s-r2 | pmc-1k-c64-i4 | 84k | 2.1 | 7.0 | 148.5 | 1.02 s | 2.2 | 0 |
| wb-32MB-1s-r3 | prefill-1k | 204k | 18.6 | 185.3 | 188.4 | 189.4 | 0.7 | 0 |
| wb-32MB-1s-r3 | prefill-1m | 196 | 1.20 s | 1.84 s | 1.88 s | 1.88 s | 0.6 | 0 |
| wb-32MB-1s-r3 | pmc-1k-c16-i16 | 106k | 2.0 | 7.5 | 59.1 | 150.5 | 2.3 | 0 |
| wb-32MB-1s-r3 | pmc-1k-c64-i4 | 83k | 2.1 | 6.8 | 150.5 | 1.79 s | 2.2 | 0 |
| wb-8MB-1s-r1 | prefill-1k | 192k | 33.0 | 44.5 | 54.8 | 54.8 | 0.7 | 0 |
| wb-8MB-1s-r1 | prefill-1m | 198 | 1.30 s | 1.88 s | 1.89 s | 1.89 s | 0.6 | 0 |
| wb-8MB-1s-r1 | pmc-1k-c16-i16 | 105k | 2.1 | 6.4 | 39.9 | 104.4 | 2.2 | 0 |
| wb-8MB-1s-r1 | pmc-1k-c64-i4 | 92k | 2.1 | 6.6 | 8.8 | 921.6 | 2.4 | 0 |
| wb-8MB-1s-r2 | prefill-1k | 193k | 32.5 | 44.0 | 55.6 | 55.8 | 0.7 | 0 |
| wb-8MB-1s-r2 | prefill-1m | 197 | 1.18 s | 1.88 s | 1.95 s | 1.95 s | 0.6 | 0 |
| wb-8MB-1s-r2 | pmc-1k-c16-i16 | 108k | 2.1 | 6.3 | 30.0 | 64.0 | 2.4 | 0 |
| wb-8MB-1s-r2 | pmc-1k-c64-i4 | 86k | 2.1 | 18.2 | 41.7 | 1.01 s | 2.3 | 0 |
| wb-8MB-1s-r3 | prefill-1k | 189k | 31.9 | 64.5 | 78.8 | 78.8 | 0.7 | 0 |
| wb-8MB-1s-r3 | prefill-1m | 200 | 1.27 s | 1.70 s | 1.71 s | 1.71 s | 0.6 | 0 |
| wb-8MB-1s-r3 | pmc-1k-c16-i16 | 106k | 2.1 | 6.5 | 37.9 | 169.0 | 2.3 | 0 |
| wb-8MB-1s-r3 | pmc-1k-c64-i4 | 81k | 2.3 | 12.2 | 39.2 | 1.88 s | 2.2 | 0 |

## Sweep 3: interval at 8 MB

This build added debug WARN lines (slow ticks, saves, syncs, fsyncs); its code is otherwise the same. The table has 2 busy partitions, so the size trigger does the work: the interval matters for many slow partitions, which this does not test.

| Round | Row | msg/s | p50 ms | p99 ms | p99.9 ms | p99.99 ms | node cores | errors |
|---|---|---|---|---|---|---|---|---|
| wb-8MB-0-r1 | prefill-1k | 192k | 33.3 | 61.4 | 62.7 | 62.7 | 0.7 | 0 |
| wb-8MB-0-r1 | prefill-1m | 198 | 1.26 s | 1.90 s | 2.15 s | 2.15 s | 0.6 | 0 |
| wb-8MB-0-r1 | pmc-1k-c16-i16 | 108k | 2.1 | 6.3 | 31.0 | 58.4 | 2.4 | 0 |
| wb-8MB-0-r1 | pmc-1k-c64-i4 | 81k | 2.2 | 14.7 | 41.0 | 1.04 s | 2.2 | 0 |
| wb-8MB-0-r2 | prefill-1k | 193k | 33.0 | 44.0 | 53.2 | 53.2 | 0.7 | 0 |
| wb-8MB-0-r2 | prefill-1m | 198 | 1.19 s | 1.92 s | 1.92 s | 1.92 s | 0.6 | 0 |
| wb-8MB-0-r2 | pmc-1k-c16-i16 | 110k | 2.0 | 6.6 | 32.3 | 59.1 | 2.4 | 0 |
| wb-8MB-0-r2 | pmc-1k-c64-i4 | 90k | 2.1 | 6.8 | 37.4 | 1.80 s | 2.4 | 0 |
| wb-8MB-0-r3 | prefill-1k | 192k | 32.4 | 42.8 | 56.1 | 56.3 | 0.7 | 0 |
| wb-8MB-0-r3 | prefill-1m | 197 | 1.21 s | 1.92 s | 1.92 s | 1.92 s | 0.6 | 0 |
| wb-8MB-0-r3 | pmc-1k-c16-i16 | 108k | 2.1 | 6.4 | 37.1 | 59.1 | 2.3 | 0 |
| wb-8MB-0-r3 | pmc-1k-c64-i4 | 85k | 2.1 | 7.7 | 39.2 | 1.04 s | 2.3 | 0 |
| wb-8MB-1s-r1 | prefill-1k | 194k | 32.8 | 45.3 | 53.0 | 53.0 | 0.7 | 0 |
| wb-8MB-1s-r1 | prefill-1m | 201 | 1.25 s | 1.70 s | 1.86 s | 1.86 s | 0.6 | 0 |
| wb-8MB-1s-r1 | pmc-1k-c16-i16 | 102k | 2.1 | 6.7 | 38.1 | 163.8 | 2.2 | 0 |
| wb-8MB-1s-r1 | pmc-1k-c64-i4 | 90k | 2.1 | 6.5 | 36.9 | 1.00 s | 2.4 | 0 |
| wb-8MB-1s-r2 | prefill-1k | 193k | 32.4 | 44.5 | 55.8 | 56.1 | 0.7 | 0 |
| wb-8MB-1s-r2 | prefill-1m | 197 | 1.27 s | 1.88 s | 1.88 s | 1.88 s | 0.6 | 0 |
| wb-8MB-1s-r2 | pmc-1k-c16-i16 | 103k | 2.1 | 6.6 | 39.2 | 100.9 | 2.3 | 0 |
| wb-8MB-1s-r2 | pmc-1k-c64-i4 | 92k | 2.0 | 6.1 | 14.8 | 991.2 | 2.4 | 0 |
| wb-8MB-1s-r3 | prefill-1k | 192k | 32.5 | 45.1 | 50.4 | 56.1 | 0.7 | 0 |
| wb-8MB-1s-r3 | prefill-1m | 198 | 1.28 s | 1.86 s | 1.87 s | 1.87 s | 0.6 | 0 |
| wb-8MB-1s-r3 | pmc-1k-c16-i16 | 107k | 2.2 | 6.1 | 8.2 | 57.9 | 2.3 | 0 |
| wb-8MB-1s-r3 | pmc-1k-c64-i4 | 94k | 2.1 | 5.5 | 8.2 | 962.6 | 2.5 | 0 |
| wb-8MB-250ms-r1 | prefill-1k | 193k | 32.8 | 55.6 | 65.5 | 65.5 | 0.7 | 0 |
| wb-8MB-250ms-r1 | prefill-1m | 196 | 1.25 s | 1.79 s | 1.79 s | 1.79 s | 0.6 | 0 |
| wb-8MB-250ms-r1 | pmc-1k-c16-i16 | 109k | 2.0 | 6.3 | 28.5 | 60.4 | 2.3 | 0 |
| wb-8MB-250ms-r1 | pmc-1k-c64-i4 | 88k | 2.0 | 6.3 | 34.0 | 1.88 s | 2.3 | 0 |
| wb-8MB-250ms-r2 | prefill-1k | 192k | 32.5 | 44.8 | 57.6 | 57.6 | 0.7 | 0 |
| wb-8MB-250ms-r2 | prefill-1m | 197 | 1.25 s | 1.99 s | 2.16 s | 2.16 s | 0.6 | 0 |
| wb-8MB-250ms-r2 | pmc-1k-c16-i16 | 115k | 1.9 | 5.9 | 29.4 | 59.9 | 2.4 | 0 |
| wb-8MB-250ms-r2 | pmc-1k-c64-i4 | 92k | 2.0 | 6.3 | 33.3 | 991.2 | 2.4 | 0 |
| wb-8MB-250ms-r3 | prefill-1k | 193k | 32.8 | 43.0 | 55.3 | 55.3 | 0.7 | 0 |
| wb-8MB-250ms-r3 | prefill-1m | 198 | 1.25 s | 1.89 s | 1.89 s | 1.89 s | 0.6 | 0 |
| wb-8MB-250ms-r3 | pmc-1k-c16-i16 | 111k | 2.0 | 6.0 | 8.3 | 60.2 | 2.4 | 0 |
| wb-8MB-250ms-r3 | pmc-1k-c64-i4 | 92k | 2.1 | 6.1 | 8.5 | 1.77 s | 2.5 | 0 |
| wb-8MB-2s-r1 | prefill-1k | 193k | 32.8 | 43.5 | 55.3 | 55.6 | 0.7 | 0 |
| wb-8MB-2s-r1 | prefill-1m | 199 | 1.20 s | 1.90 s | 2.11 s | 2.11 s | 0.6 | 0 |
| wb-8MB-2s-r1 | pmc-1k-c16-i16 | 109k | 2.0 | 6.2 | 21.6 | 57.9 | 2.3 | 0 |
| wb-8MB-2s-r1 | pmc-1k-c64-i4 | 92k | 2.1 | 6.3 | 29.8 | 933.9 | 2.4 | 0 |
| wb-8MB-2s-r2 | prefill-1k | 193k | 32.8 | 44.8 | 53.8 | 53.8 | 0.7 | 0 |
| wb-8MB-2s-r2 | prefill-1m | 197 | 1.18 s | 1.94 s | 2.06 s | 2.06 s | 0.6 | 0 |
| wb-8MB-2s-r2 | pmc-1k-c16-i16 | 106k | 2.1 | 6.4 | 37.6 | 58.1 | 2.3 | 0 |
| wb-8MB-2s-r2 | pmc-1k-c64-i4 | 89k | 2.1 | 7.3 | 35.6 | 925.7 | 2.3 | 0 |
| wb-8MB-2s-r3 | prefill-1k | 193k | 32.5 | 43.3 | 57.1 | 57.1 | 0.8 | 0 |
| wb-8MB-2s-r3 | prefill-1m | 197 | 1.26 s | 1.76 s | 1.85 s | 1.85 s | 0.6 | 0 |
| wb-8MB-2s-r3 | pmc-1k-c16-i16 | 106k | 2.1 | 6.5 | 35.3 | 60.4 | 2.3 | 0 |
| wb-8MB-2s-r3 | pmc-1k-c64-i4 | 82k | 2.1 | 19.7 | 41.2 | 1.00 s | 2.2 | 0 |
| wb-8MB-500ms-r1 | prefill-1k | 193k | 33.3 | 43.5 | 55.6 | 55.6 | 0.7 | 0 |
| wb-8MB-500ms-r1 | prefill-1m | 200 | 1.23 s | 1.90 s | 1.98 s | 1.98 s | 0.6 | 0 |
| wb-8MB-500ms-r1 | pmc-1k-c16-i16 | 106k | 2.1 | 6.2 | 34.3 | 125.4 | 2.3 | 0 |
| wb-8MB-500ms-r1 | pmc-1k-c64-i4 | 89k | 2.1 | 6.3 | 33.8 | 1.02 s | 2.4 | 0 |
| wb-8MB-500ms-r2 | prefill-1k | 193k | 32.8 | 44.5 | 52.5 | 52.5 | 0.7 | 0 |
| wb-8MB-500ms-r2 | prefill-1m | 197 | 1.20 s | 1.88 s | 1.96 s | 1.96 s | 0.6 | 0 |
| wb-8MB-500ms-r2 | pmc-1k-c16-i16 | 110k | 2.0 | 6.0 | 28.7 | 58.1 | 2.3 | 0 |
| wb-8MB-500ms-r2 | pmc-1k-c64-i4 | 85k | 2.1 | 7.6 | 39.4 | 933.9 | 2.3 | 0 |
| wb-8MB-500ms-r3 | prefill-1k | 193k | 32.6 | 45.6 | 58.1 | 63.5 | 0.7 | 0 |
| wb-8MB-500ms-r3 | prefill-1m | 196 | 1.27 s | 1.88 s | 1.93 s | 1.93 s | 0.6 | 0 |
| wb-8MB-500ms-r3 | pmc-1k-c16-i16 | 113k | 2.0 | 6.1 | 11.2 | 58.6 | 2.4 | 0 |
| wb-8MB-500ms-r3 | pmc-1k-c64-i4 | 92k | 2.1 | 6.1 | 29.4 | 1.92 s | 2.4 | 0 |
| wb-8MB-5s-r1 | prefill-1k | 192k | 33.0 | 45.1 | 53.0 | 53.0 | 0.7 | 0 |
| wb-8MB-5s-r1 | prefill-1m | 197 | 1.19 s | 1.95 s | 2.15 s | 2.15 s | 0.6 | 0 |
| wb-8MB-5s-r1 | pmc-1k-c16-i16 | 107k | 2.1 | 6.4 | 30.6 | 58.4 | 2.3 | 0 |
| wb-8MB-5s-r1 | pmc-1k-c64-i4 | 93k | 2.0 | 6.3 | 33.3 | 929.8 | 2.4 | 0 |
| wb-8MB-5s-r2 | prefill-1k | 193k | 32.8 | 43.5 | 55.6 | 55.8 | 0.7 | 0 |
| wb-8MB-5s-r2 | prefill-1m | 199 | 1.26 s | 1.91 s | 1.92 s | 1.92 s | 0.6 | 0 |
| wb-8MB-5s-r2 | pmc-1k-c16-i16 | 113k | 2.0 | 5.9 | 34.3 | 59.6 | 2.4 | 0 |
| wb-8MB-5s-r2 | pmc-1k-c64-i4 | 86k | 2.2 | 6.7 | 40.2 | 938.0 | 2.3 | 0 |
| wb-8MB-5s-r3 | prefill-1k | 193k | 32.8 | 44.0 | 49.7 | 49.9 | 0.7 | 0 |
| wb-8MB-5s-r3 | prefill-1m | 199 | 1.24 s | 1.91 s | 1.92 s | 1.92 s | 0.6 | 0 |
| wb-8MB-5s-r3 | pmc-1k-c16-i16 | 101k | 2.1 | 7.7 | 40.7 | 106.5 | 2.2 | 0 |
| wb-8MB-5s-r3 | pmc-1k-c64-i4 | 93k | 2.1 | 6.6 | 9.4 | 1.78 s | 2.4 | 0 |

## Writeback against the log fsync, one shared disk

Debug WARN build. `fs-off` = writeback off, `fs-on` = 8 MB / 1 s. The log and the segments share one SSD.

| Round | Row | msg/s | p50 ms | p99 ms | p99.9 ms | p99.99 ms | node cores | errors |
|---|---|---|---|---|---|---|---|---|
| fs-off-r1 | prefill-1k | 368k | 17.0 | 28.9 | 32.0 | 33.5 | 1.2 | 0 |
| fs-off-r1 | prefill-1m | 364 | 675.8 | 1.02 s | 1.10 s | 1.10 s | 1.0 | 0 |
| fs-off-r1 | pmc-1k-c16-i16 | 120k | 2.0 | 4.0 | 4.8 | 58.6 | 2.5 | 0 |
| fs-off-r1 | pmc-1k-c64-i4 | 11k | 2.2 | 4.9 | 9.50 s | 9.50 s | 0.5 | 0 |
| fs-off-r2 | prefill-1k | 368k | 16.9 | 31.7 | 35.1 | 35.1 | 1.3 | 0 |
| fs-off-r2 | prefill-1m | 365 | 643.1 | 987.1 | 1.01 s | 1.01 s | 1.1 | 0 |
| fs-off-r2 | pmc-1k-c16-i16 | 116k | 2.0 | 4.3 | 5.2 | 59.1 | 2.5 | 0 |
| fs-off-r2 | pmc-1k-c64-i4 | 18k | 2.0 | 4.5 | 4.15 s | 8.85 s | 0.6 | 0 |
| fs-on-r1 | prefill-1k | 192k | 35.6 | 45.8 | 53.5 | 53.5 | 0.7 | 0 |
| fs-on-r1 | prefill-1m | 199 | 1.23 s | 1.74 s | 1.75 s | 1.75 s | 0.6 | 0 |
| fs-on-r1 | pmc-1k-c16-i16 | 97k | 2.2 | 7.8 | 39.2 | 145.4 | 2.1 | 0 |
| fs-on-r1 | pmc-1k-c64-i4 | 90k | 2.1 | 7.1 | 39.2 | 929.8 | 2.3 | 0 |
| fs-on-r2 | prefill-1k | 193k | 32.8 | 44.3 | 54.5 | 54.8 | 0.7 | 0 |
| fs-on-r2 | prefill-1m | 195 | 1.19 s | 1.88 s | 1.89 s | 1.89 s | 0.6 | 0 |
| fs-on-r2 | pmc-1k-c16-i16 | 101k | 2.1 | 7.2 | 38.7 | 58.6 | 2.2 | 0 |
| fs-on-r2 | pmc-1k-c64-i4 | 90k | 2.1 | 6.8 | 40.2 | 909.3 | 2.4 | 0 |

## Writeback against the log fsync, log on its own disk

Same as above with `txlog_dir` on a second local SSD.

| Round | Row | msg/s | p50 ms | p99 ms | p99.9 ms | p99.99 ms | node cores | errors |
|---|---|---|---|---|---|---|---|---|
| fs-off-r1 | prefill-1k | 368k | 16.5 | 28.9 | 32.8 | 33.0 | 1.3 | 0 |
| fs-off-r1 | prefill-1m | 365 | 679.9 | 1.07 s | 1.08 s | 1.08 s | 1.1 | 0 |
| fs-off-r1 | pmc-1k-c16-i16 | 116k | 2.0 | 4.2 | 5.4 | 58.1 | 2.5 | 0 |
| fs-off-r1 | pmc-1k-c64-i4 | 32k | 2.1 | 4.4 | 6.1 | 6.29 s | 1.0 | 32 |
| fs-off-r2 | prefill-1k | 365k | 16.8 | 29.1 | 33.8 | 33.8 | 1.3 | 0 |
| fs-off-r2 | prefill-1m | 356 | 692.2 | 983.0 | 1.05 s | 1.05 s | 1.0 | 0 |
| fs-off-r2 | pmc-1k-c16-i16 | 115k | 2.1 | 4.3 | 6.3 | 58.4 | 2.5 | 0 |
| fs-off-r2 | pmc-1k-c64-i4 | 32k | 2.2 | 4.3 | 3.08 s | 7.27 s | 1.0 | 0 |
| fs-on-r1 | prefill-1k | 263k | 23.9 | 41.2 | 49.4 | 49.7 | 1.0 | 0 |
| fs-on-r1 | prefill-1m | 249 | 966.7 | 1.56 s | 1.65 s | 1.65 s | 0.8 | 0 |
| fs-on-r1 | pmc-1k-c16-i16 | 100k | 2.2 | 5.6 | 7.6 | 58.1 | 2.2 | 0 |
| fs-on-r1 | pmc-1k-c64-i4 | 86k | 2.2 | 6.0 | 7.7 | 925.7 | 2.3 | 0 |
| fs-on-r2 | prefill-1k | 358k | 17.0 | 28.0 | 32.8 | 33.0 | 1.3 | 0 |
| fs-on-r2 | prefill-1m | 356 | 684.0 | 1.09 s | 1.20 s | 1.20 s | 1.1 | 0 |
| fs-on-r2 | pmc-1k-c16-i16 | 115k | 2.0 | 4.6 | 6.7 | 59.9 | 2.4 | 0 |
| fs-on-r2 | pmc-1k-c64-i4 | 94k | 2.1 | 4.9 | 6.9 | 970.8 | 2.5 | 0 |

## Summary (from the tables)
- Off: the c64-i4 row falls to 11-32k msg/s with p99.9 of 3 to 9.5 s (the checkpoint freeze); two rounds had failed requests (52 and 32).
- On, at any size or interval: c64-i4 80-94k msg/s and no failed request. In sweep 2, 8 MB had the lowest c64 p99.9 (9-42 ms, against 58-80 ms at 16 MB and 144-151 ms at 32 MB). The intervals from 250 ms to 5 s and off fall within each other's range (c64 81-94k, p99.9 8-41 ms).
- Cost in steady state (c16-i16): with the log on the same disk, 97-101k against 116-120k msg/s (about -17%), p99.9 39 against 5 ms; with the log on its own disk, 100-115k against 115-116k (about -7%). `conf/rr.conf` gives both and advises its own disk for `txlog_dir`.
- The ~1 s p99.99 left in every setting is the segment roll on the main thread: issue 284, fixed by PRs 290, 291 and 294 (Mac numbers; a VM run is still to do).
