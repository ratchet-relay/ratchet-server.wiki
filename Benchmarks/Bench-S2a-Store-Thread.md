# S2a: the store half of apply on its own thread

Up: [Benchmarks](Benchmarks)

- Change: [PR 403](https://github.com/ratchet-relay/ratchet-server/pull/403) (the store half of each entry's apply runs on a store thread per data group, off the Raft thread), with the follow-up fix [PR 405](https://github.com/ratchet-relay/ratchet-server/pull/405).
- Before (A): `261d74d`, the commit before PR 403. After (B): `046eaf0`, main with PR 403 and PR 405.
- Date: 2026-12-20. Every number below is generated from the raw `rr_bench` records of the run.

## What could cost more
Each entry is now handed from the Raft thread to the group's store thread through a ring, with directives and notes on two more rings, and the reply to a publish waits for the store's written index. That is one more thread per data group, cross-thread hand-offs per entry, and one more wake-up between the log sync and the answer. When the store falls behind, the Raft thread waits for room in the ring (a later change removes that wait).

## Machine
GCP `n2-standard-32` in us-central1-a: Intel(R) Xeon(R) CPU @ 2.80GHz, 16 cores / 32 threads on two NUMA nodes, 125 GB. Debian 13, kernel 6.12.121+deb13-cloud-amd64, GCC 14.2.0, OpenSSL 3.5.10. Build: `RelWithDebInfo`, `RR_BENCH=ON`, `RR_TEST_HOOKS=OFF`.

- Disks: the transaction log on two local NVMe SSDs in RAID0, the topic segments on the other two in RAID0, both XFS (`noatime`). Measured with `dd` (8 GiB, `oflag=direct`): 819 MB/s per volume.
- `rrd` pinned to NUMA node 0 (vCPUs 0-7, 16-23), `rr_bench` to node 1 (8-15, 24-31). Nothing else ran on the VM.
- One standalone node, file encryption on, 8 data groups with one topic each, 8 partitions per topic. Every row runs 8 `rr_bench publish` processes at once, one per topic, merged with `rr_bench merge`.

## How it was run
Rounds alternate A B B A A B (three per build), the row order rotates per round, 20 s per row, and the node idles until its CPU settles between rows. A round starts a fresh node on empty disks. A shell script ran these steps; the tables below are generated from the raw records. Each row is, per topic K of 8:

    rr_bench publish --topic=tK --connections=C/8 --inflight=N --message-size=SIZE --duration=20s [--rate=R/8]

Columns: `msg/s` and latency are the merged client records. `rrd CPU %` is the node's average over the row from `pidstat` (1,600% = all 16 vCPUs). `rrd CPU µs/msg` is the node's CPU time over the row divided by the messages. `client busy %` is the busy share of the client's 16 vCPUs: near 100% means the client, not the node, limits the row.

Two node configurations:

Default (only paths, logging and connections set; `writer_threads = 0`, as shipped):

    [server]
    server_role = standalone
    listen_addr = 127.0.0.1
    listen_port = 27443
    pid_file =
    max_connections = 1100
    
    
    [security]
    file_encryption_enabled = true
    
    
    [resources]
    
    
    [storage]
    data_dir = /mnt/data/rr
    txlog_dir = /mnt/log/rr
    
    
    [extensions]
    extension_path = extensions
    
    
    [logging]
    level = info
    format = text
    file = rrd.log

Tuned (chosen from a one-round search on B, below):

    [server]
    server_role = standalone
    listen_addr = 127.0.0.1
    listen_port = 27443
    pid_file =
    max_connections = 1100
    client_max_in_flight = 64
    
    
    [security]
    file_encryption_enabled = true
    
    
    [resources]
    network_threads = 8
    writer_threads = 2
    
    
    [storage]
    data_dir = /mnt/data/rr
    txlog_dir = /mnt/log/rr
    flusher_queue_entries = 65536
    txlog_file_bytes = 1GB
    
    
    [extensions]
    extension_path = extensions
    
    
    [logging]
    level = info
    format = text
    file = rrd.log

## Summary
With the default configuration (no writer threads), the Raft thread no longer writes segments itself:

- 1 MB closed loop: 640 -> 776 msg/s (671 -> 814 MB/s; B is at the disks' write rate).
- 1 MB at 400 and 640 msg/s: p99 274.4 -> 8.3 ms and 1081.3 -> 9.4 ms; A delivered 626 of the 640 msg/s asked.
- 1 KB closed loop, 128 x 16: throughput 145,230 -> 149,086 msg/s, p99.9 117.8 -> 29.1 ms, node CPU 23.3 -> 28.8 µs per message (the store thread's work is now parallel, and costs more CPU).

With writer threads (tuned), the segment writes were already off the Raft thread before this change, and the two builds are level: 1 KB peak 357,363 / 346,100 msg/s (A / B), 31.0 / 32.4 µs per message; 1 MB 775 / 775 msg/s, at the disks' rate in both.

In the tuned set, the 1 KB ceiling of both builds is one thread: the node's main thread, which runs Raft and the apply decisions of all 8 groups, is at 93-97% while the node uses about 10-11 of its 16 vCPUs. More cores do not lift it; a Raft thread per data group would.

What this page does not show: 1 KB latency at a fixed rate. `rr_bench --rate` keeps the client's 16 vCPUs busy at these rates ([issue 408](https://github.com/ratchet-relay/ratchet-server/issues/408)), so those rows measure the client; they are listed at the end, labeled.

## Default configuration

#### 1 KB, closed loop, 128 connections x 16 in flight

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 138,935 | 142.3 | 13.18 | 83.97 | 117.76 | 148.7 | 336 | 24.3 | 12 |
| 2 | B | 149,086 | 152.7 | 13.70 | 25.22 | 40.45 | 84.3 | 425 | 28.8 | 12 |
| 3 | B | 148,060 | 151.6 | 13.95 | 24.32 | 29.06 | 42.7 | 426 | 29.0 | 12 |
| 4 | A | 150,137 | 153.7 | 12.35 | 87.04 | 120.83 | 154.5 | 338 | 22.7 | 12 |
| 5 | A | 145,230 | 148.7 | 12.54 | 86.53 | 111.10 | 125.4 | 336 | 23.3 | 12 |
| 6 | B | 150,434 | 154.0 | 13.44 | 24.96 | 29.06 | 43.4 | 421 | 28.2 | 12 |
| median | A | 145,230 | 148.7 | 12.54 | 86.53 | 117.76 | 148.7 | 336 | 23.3 | 12 |
| median | B | 149,086 | 152.7 | 13.70 | 24.96 | 29.06 | 43.4 | 425 | 28.8 | 12 |

#### 1 KB, closed loop, 128 connections x 64 in flight asked (the default configuration allows 16 per connection, client_max_in_flight)

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 147,868 | 151.4 | 49.92 | 152.58 | 177.15 | 198.5 | 330 | 22.4 | 13 |
| 2 | B | 152,564 | 156.2 | 51.20 | 82.43 | 118.78 | 142.2 | 420 | 27.6 | 13 |
| 3 | B | 147,048 | 150.6 | 53.76 | 80.38 | 91.14 | 104.5 | 418 | 28.6 | 13 |
| 4 | A | 152,237 | 155.9 | 48.64 | 148.48 | 201.73 | 223.8 | 336 | 22.2 | 13 |
| 5 | A | 151,670 | 155.3 | 48.64 | 150.53 | 189.44 | 215.4 | 336 | 22.3 | 13 |
| 6 | B | 151,126 | 154.8 | 51.97 | 78.34 | 89.09 | 108.4 | 425 | 28.2 | 12 |
| median | A | 151,670 | 155.3 | 48.64 | 150.53 | 189.44 | 215.4 | 336 | 22.3 | 13 |
| median | B | 151,126 | 154.8 | 51.97 | 80.38 | 91.14 | 108.4 | 420 | 28.2 | 13 |

#### 1 MB, closed loop, 32 connections x 4 in flight

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 640 | 671.1 | 179.20 | 468.99 | 536.58 | 626.0 | 163 | 2522.8 | 5 |
| 2 | B | 776 | 813.6 | 160.77 | 319.49 | 430.08 | 451.2 | 226 | 2904.1 | 6 |
| 3 | B | 777 | 814.8 | 159.74 | 296.96 | 366.59 | 438.1 | 228 | 2932.0 | 6 |
| 4 | A | 629 | 659.2 | 179.20 | 524.29 | 577.54 | 628.4 | 155 | 2461.6 | 5 |
| 5 | A | 645 | 676.1 | 178.18 | 462.85 | 565.25 | 578.3 | 158 | 2449.8 | 5 |
| 6 | B | 776 | 813.5 | 158.72 | 303.10 | 432.13 | 458.3 | 225 | 2894.3 | 6 |
| median | A | 640 | 671.1 | 179.20 | 468.99 | 565.25 | 626.0 | 158 | 2461.6 | 5 |
| median | B | 776 | 813.6 | 159.74 | 303.10 | 430.08 | 451.2 | 226 | 2904.1 | 6 |

#### 1 MB, open loop at 400 msg/s, 32 connections

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 400 | 419.5 | 6.94 | 274.43 | 342.02 | 362.8 | 103 | 2590.0 | 3 |
| 2 | B | 400 | 419.5 | 3.33 | 7.49 | 9.73 | 12.3 | 101 | 2541.2 | 2 |
| 3 | B | 400 | 419.5 | 4.22 | 8.58 | 10.43 | 11.4 | 103 | 2590.0 | 7 |
| 4 | A | 400 | 419.4 | 6.21 | 292.86 | 337.92 | 359.4 | 103 | 2570.0 | 2 |
| 5 | A | 398 | 416.9 | 6.24 | 268.29 | 307.20 | 322.7 | 100 | 2495.0 | 4 |
| 6 | B | 400 | 419.5 | 4.08 | 8.32 | 11.20 | 12.1 | 112 | 2801.2 | 1 |
| median | A | 400 | 419.4 | 6.24 | 274.43 | 337.92 | 359.4 | 103 | 2570.0 | 3 |
| median | B | 400 | 419.5 | 4.08 | 8.32 | 10.43 | 12.1 | 103 | 2590.0 | 2 |

#### 1 MB, open loop at 640 msg/s, 32 connections

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 629 | 659.1 | 358.40 | 1032.19 | 1204.22 | 1330.8 | 167 | 2622.7 | 7 |
| 2 | B | 640 | 671.1 | 4.32 | 9.41 | 11.90 | 15.8 | 182 | 2855.5 | 6 |
| 3 | B | 640 | 671.0 | 4.99 | 9.41 | 11.46 | 19.5 | 198 | 3097.7 | 7 |
| 4 | A | 620 | 650.6 | 337.92 | 1081.34 | 1687.55 | 1944.0 | 161 | 2560.9 | 7 |
| 5 | A | 626 | 656.7 | 339.97 | 1302.53 | 2056.19 | 2558.3 | 160 | 2515.6 | 7 |
| 6 | B | 640 | 671.1 | 4.74 | 134.14 | 253.95 | 347.9 | 180 | 2825.8 | 6 |
| median | A | 626 | 656.7 | 339.97 | 1081.34 | 1687.55 | 1944.0 | 161 | 2560.9 | 7 |
| median | B | 640 | 671.1 | 4.74 | 9.41 | 11.90 | 19.5 | 182 | 2855.5 | 6 |

## Tuned configuration

#### 1 KB, closed loop, 512 connections x 16 in flight

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 337,921 | 346.0 | 23.04 | 66.56 | 102.40 | 175.5 | 1014 | 30.9 | 36 |
| 2 | B | 346,100 | 354.4 | 22.27 | 59.90 | 116.74 | 148.2 | 1091 | 32.4 | 37 |
| 3 | B | 354,914 | 363.4 | 22.14 | 47.87 | 93.18 | 126.0 | 1111 | 32.2 | 38 |
| 4 | A | 357,363 | 365.9 | 22.02 | 45.82 | 89.60 | 137.6 | 1084 | 31.1 | 37 |
| 5 | A | 361,440 | 370.1 | 21.63 | 55.81 | 90.11 | 112.9 | 1088 | 31.0 | 38 |
| 6 | B | 338,456 | 346.6 | 23.30 | 49.66 | 69.12 | 103.2 | 1062 | 32.4 | 36 |
| median | A | 357,363 | 365.9 | 22.02 | 55.81 | 90.11 | 137.6 | 1084 | 31.0 | 37 |
| median | B | 346,100 | 354.4 | 22.27 | 49.66 | 93.18 | 126.0 | 1091 | 32.4 | 37 |

#### 1 KB, closed loop, 128 connections x 64 in flight asked (the default configuration allows 16 per connection, client_max_in_flight)

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 342,205 | 350.4 | 22.91 | 52.48 | 101.38 | 133.4 | 1014 | 29.8 | 34 |
| 2 | B | 355,107 | 363.6 | 22.14 | 44.54 | 60.67 | 80.4 | 1103 | 31.2 | 35 |
| 3 | B | 343,816 | 352.1 | 22.40 | 62.21 | 86.02 | 136.3 | 1069 | 31.3 | 35 |
| 4 | A | 338,438 | 346.6 | 23.04 | 53.50 | 66.56 | 85.2 | 1003 | 29.8 | 34 |
| 5 | A | 348,755 | 357.1 | 22.02 | 60.93 | 117.76 | 145.4 | 1042 | 30.0 | 35 |
| 6 | B | 333,396 | 341.4 | 23.30 | 56.58 | 92.16 | 103.9 | 1041 | 31.4 | 33 |
| median | A | 342,205 | 350.4 | 22.91 | 53.50 | 101.38 | 133.4 | 1014 | 29.8 | 34 |
| median | B | 343,816 | 352.1 | 22.40 | 56.58 | 86.02 | 103.9 | 1069 | 31.3 | 35 |

#### 1 MB, closed loop, 32 connections x 4 in flight

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 775 | 812.4 | 160.77 | 296.96 | 387.07 | 415.2 | 264 | 3407.4 | 6 |
| 2 | B | 773 | 810.5 | 160.77 | 327.68 | 370.69 | 431.9 | 262 | 3395.4 | 7 |
| 3 | B | 776 | 813.2 | 164.86 | 301.06 | 389.12 | 403.4 | 258 | 3324.8 | 7 |
| 4 | A | 775 | 813.0 | 161.79 | 294.91 | 339.97 | 392.7 | 253 | 3261.8 | 6 |
| 5 | A | 771 | 808.2 | 163.84 | 309.25 | 434.18 | 456.6 | 266 | 3442.5 | 7 |
| 6 | B | 775 | 812.2 | 163.84 | 292.86 | 358.40 | 382.8 | 265 | 3414.0 | 7 |
| median | A | 775 | 812.4 | 161.79 | 296.96 | 387.07 | 415.2 | 264 | 3407.4 | 6 |
| median | B | 775 | 812.2 | 163.84 | 301.06 | 370.69 | 403.4 | 262 | 3395.4 | 7 |

#### 1 MB, open loop at 400 msg/s, 32 connections

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 400 | 419.6 | 3.41 | 6.69 | 8.83 | 9.6 | 105 | 2628.8 | 5 |
| 2 | B | 400 | 419.6 | 3.63 | 7.90 | 10.24 | 11.3 | 106 | 2645.0 | 5 |
| 3 | B | 400 | 419.6 | 3.62 | 8.26 | 35.58 | 55.7 | 110 | 2766.2 | 3 |
| 4 | A | 400 | 419.6 | 3.49 | 7.46 | 11.14 | 24.3 | 107 | 2668.8 | 4 |
| 5 | A | 400 | 419.6 | 3.47 | 31.36 | 175.10 | 227.4 | 109 | 2726.2 | 8 |
| 6 | B | 400 | 419.5 | 4.45 | 8.64 | 10.05 | 13.0 | 112 | 2817.5 | 1 |
| median | A | 400 | 419.6 | 3.47 | 7.46 | 11.14 | 24.3 | 107 | 2668.8 | 5 |
| median | B | 400 | 419.6 | 3.63 | 8.26 | 10.24 | 13.0 | 110 | 2766.2 | 3 |

#### 1 MB, open loop at 640 msg/s, 32 connections

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 640 | 671.1 | 3.84 | 34.56 | 142.34 | 187.5 | 180 | 2814.1 | 6 |
| 2 | B | 640 | 671.0 | 4.48 | 24.96 | 109.06 | 135.8 | 186 | 2907.0 | 7 |
| 3 | B | 640 | 671.0 | 4.22 | 9.54 | 10.88 | 13.0 | 182 | 2854.7 | 6 |
| 4 | A | 640 | 671.0 | 4.16 | 10.05 | 84.99 | 111.5 | 182 | 2851.6 | 6 |
| 5 | A | 640 | 671.0 | 4.22 | 9.54 | 11.20 | 11.9 | 173 | 2713.3 | 7 |
| 6 | B | 640 | 671.1 | 4.54 | 9.92 | 11.65 | 13.4 | 201 | 3145.3 | 7 |
| median | A | 640 | 671.0 | 4.16 | 10.05 | 84.99 | 111.5 | 180 | 2814.1 | 6 |
| median | B | 640 | 671.0 | 4.48 | 9.92 | 11.65 | 13.4 | 186 | 2907.0 | 7 |

## Where the Raft thread waits with no writer threads
With `writer_threads = 0`, the tuned set but writers 0, 1 KB, 128 connections x 16: 20 stack samples of the main thread per build with `gdb`, one a second from 12 s into a 40 s row. The samples pause the node, so this row's throughput is not part of the A/B. 
| Main thread is in | A (20 samples) | B (20 samples) |
|---|---|---|
| draws a block nonce (`rr_crypto_random` -> `RAND_bytes`) | 5 | 0 |
| other (request handling, Raft, apply decide) | 2 | 16 |
| starts segment writeback (`sync_file_range`) | 3 | 0 |
| waits for room in the ring to the store (`rr_apply_store_push` -> `wait_room`) | 0 | 4 |
| writes a segment block (`rr_segment_append_batch` -> `pwrite`) | 10 | 0 |

Before, the Raft thread does the segment I/O itself. After, the I/O is gone from it, and the most frequent single stack is a wait for room in the ring to the store: the back-pressure that the next step of this work removes.

## The apply step alone: `rr_bench apply`
`rr_bench apply` replays the COMMIT entries of a fixture log through the apply step into new segments, then syncs; the log reads are not timed. Fixtures: 512 MB of 1 KB messages and 512 MB of 1 MB messages, 8 partitions, 64 MB segments, made once with B. A has no store thread; B runs with `--store=off` (as A) and `--store=on`. Six rounds, the order of the three points reversed every other round. Cells: elapsed ms. The bench's CPU figure leaves out CPU used during log reads, which with a store thread includes store work, so CPU is not shown.

### 1 KB, writers 0

| Round | Order | A (no store) ms | B --store=off ms | B --store=on ms |
|---|---|---|---|---|
| 1 | A Boff Bon | 1281.5 | 1293.7 | 931.1 |
| 2 | Bon Boff A | 1301.5 | 1284.0 | 935.2 |
| 3 | A Boff Bon | 1297.5 | 1294.3 | 948.8 |
| 4 | Bon Boff A | 1296.8 | 1294.4 | 934.1 |
| 5 | A Boff Bon | 1295.5 | 1296.3 | 940.1 |
| 6 | Bon Boff A | 1286.3 | 1273.4 | 927.6 |
| median | | 1296.1 | 1294.0 | 934.7 |

(messages, writes, write bytes, syncs): A (no store) [(524288, 41952, 562079776, 24)]; B --store=off [(524288, 41952, 562079776, 24)]; B --store=on [(524288, 41952, 562079776, 24)]

### 1 KB, writers 2

| Round | Order | A (no store) ms | B --store=off ms | B --store=on ms |
|---|---|---|---|---|
| 1 | A Boff Bon | 911.9 | 900.2 | 835.0 |
| 2 | Bon Boff A | 910.6 | 907.9 | 845.6 |
| 3 | A Boff Bon | 901.4 | 904.0 | 837.1 |
| 4 | Bon Boff A | 906.1 | 925.6 | 836.9 |
| 5 | A Boff Bon | 914.9 | 907.9 | 841.6 |
| 6 | Bon Boff A | 897.1 | 894.0 | 827.4 |
| median | | 908.3 | 906.0 | 837.0 |

(messages, writes, write bytes, syncs): A (no store) [(524288, 41952, 562079776, 24)]; B --store=off [(524288, 41952, 562079776, 24)]; B --store=on [(524288, 41952, 562079776, 24)]

### 1 MB, writers 0

| Round | Order | A (no store) ms | B --store=off ms | B --store=on ms |
|---|---|---|---|---|
| 1 | A Boff Bon | 933.9 | 927.7 | 612.9 |
| 2 | Bon Boff A | 929.0 | 945.0 | 635.2 |
| 3 | A Boff Bon | 910.4 | 941.0 | 640.0 |
| 4 | Bon Boff A | 936.1 | 936.4 | 637.6 |
| 5 | A Boff Bon | 929.9 | 924.9 | 643.1 |
| 6 | Bon Boff A | 930.5 | 925.5 | 639.1 |
| median | | 930.2 | 932.1 | 638.3 |

(messages, writes, write bytes, syncs): A (no store) [(512, 514, 536931584, 12)]; B --store=off [(512, 514, 536931584, 12)]; B --store=on [(512, 514, 536931584, 12)]

### 1 MB, writers 2

| Round | Order | A (no store) ms | B --store=off ms | B --store=on ms |
|---|---|---|---|---|
| 1 | A Boff Bon | 584.1 | 580.9 | 598.4 |
| 2 | Bon Boff A | 582.4 | 582.1 | 582.4 |
| 3 | A Boff Bon | 579.5 | 583.3 | 581.4 |
| 4 | Bon Boff A | 584.7 | 579.5 | 582.5 |
| 5 | A Boff Bon | 585.9 | 583.8 | 583.7 |
| 6 | Bon Boff A | 581.7 | 582.1 | 580.2 |
| median | | 583.3 | 582.1 | 582.5 |

(messages, writes, write bytes, syncs): A (no store) [(512, 514, 536931584, 12)]; B --store=off [(512, 514, 536931584, 12)]; B --store=on [(512, 514, 536931584, 12)]

## How the tuned configuration was chosen
One round per configuration on B only, before the A/B, so these are not comparisons. On ext4 with one NVMe SSD per role, 1 MB rows stayed at about 408 MB/s in every configuration: the write rate of one local SSD (`iostat`: 100% busy, about 400 MB/s on both disks). The disks were then rebuilt as the RAID0 XFS pairs above. 1 KB peak on ext4: network threads 4 / writers 0 225k msg/s, 8 / 0 244k, 8 / 2 310k; on XFS RAID0, 8 / 2: 355k. Writer threads gave the largest gain, and with writers 0 the 1 KB p99.9 was 274-650 ms.

The default set's first attempt ran 512 connections x 16 in flight: 8,192 requests, above the default commit queue of 4,096 (`flusher_queue_entries`). The node refused some with BUSY and logged nothing ([issue 407](https://github.com/ratchet-relay/ratchet-server/issues/407)); those rounds were dropped and the set was run again with 128 connections.

## Not node numbers: 1 KB at a fixed rate
These rows are client-bound (client busy near 100%, [issue 408](https://github.com/ratchet-relay/ratchet-server/issues/408)); in the default set, 175,000 and 280,000 msg/s are also above the node's ceiling of about 150,000 msg/s in that configuration, so the latency there is queueing.

#### 1 KB, open loop at 175,000 msg/s, 64 connections

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 174,869 | 179.1 | 5.57 | 44.54 | 104.96 | 126.5 | 737 | 42.3 | 99 |
| 2 | B | 174,830 | 179.0 | 5.25 | 39.17 | 100.86 | 130.5 | 808 | 46.4 | 99 |
| 3 | B | 174,842 | 179.0 | 5.60 | 100.86 | 205.82 | 239.0 | 811 | 46.5 | 99 |
| 4 | A | 174,841 | 179.0 | 5.57 | 55.04 | 149.50 | 182.7 | 745 | 42.7 | 99 |
| 5 | A | 174,834 | 179.0 | 5.44 | 38.91 | 92.16 | 116.2 | 739 | 42.4 | 99 |
| 6 | B | 174,854 | 179.1 | 5.47 | 94.21 | 193.54 | 225.7 | 821 | 47.1 | 99 |
| median | A | 174,841 | 179.0 | 5.57 | 44.54 | 104.96 | 126.5 | 739 | 42.4 | 99 |
| median | B | 174,842 | 179.0 | 5.47 | 94.21 | 193.54 | 225.7 | 811 | 46.5 | 99 |

#### 1 KB, open loop at 280,000 msg/s, 64 connections

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 279,752 | 286.5 | 9.54 | 199.68 | 235.52 | 262.8 | 970 | 34.8 | 96 |
| 2 | B | 279,640 | 286.4 | 9.66 | 83.97 | 112.13 | 134.1 | 1023 | 36.7 | 96 |
| 3 | B | 279,573 | 286.3 | 9.28 | 88.58 | 132.10 | 156.0 | 1028 | 36.9 | 97 |
| 4 | A | 279,757 | 286.5 | 9.66 | 106.50 | 132.10 | 166.5 | 967 | 34.7 | 93 |
| 5 | A | 279,780 | 286.5 | 9.60 | 200.70 | 235.52 | 258.9 | 974 | 34.9 | 96 |
| 6 | B | 279,788 | 286.5 | 9.60 | 32.77 | 42.75 | 64.5 | 1034 | 37.0 | 98 |
| median | A | 279,757 | 286.5 | 9.60 | 199.68 | 235.52 | 258.9 | 970 | 34.8 | 96 |
| median | B | 279,640 | 286.4 | 9.60 | 83.97 | 112.13 | 134.1 | 1028 | 36.9 | 97 |

#### 1 KB, open loop at 175,000 msg/s, 512 connections

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 174,638 | 178.8 | 10.30 | 148.48 | 206.85 | 262.2 | 820 | 47.9 | 99 |
| 2 | B | 174,645 | 178.8 | 10.18 | 47.62 | 69.12 | 110.3 | 868 | 50.9 | 99 |
| 3 | B | 174,637 | 178.8 | 10.50 | 153.60 | 209.92 | 259.5 | 874 | 51.1 | 99 |
| 4 | A | 174,653 | 178.8 | 10.18 | 48.13 | 67.58 | 107.6 | 818 | 47.9 | 99 |
| 5 | A | 174,634 | 178.8 | 10.24 | 96.77 | 179.20 | 224.8 | 825 | 48.2 | 99 |
| 6 | B | 174,646 | 178.8 | 10.24 | 45.06 | 60.93 | 97.6 | 886 | 52.0 | 99 |
| median | A | 174,638 | 178.8 | 10.24 | 96.77 | 179.20 | 224.8 | 820 | 47.9 | 99 |
| median | B | 174,645 | 178.8 | 10.24 | 47.62 | 69.12 | 110.3 | 874 | 51.1 | 99 |

#### 1 KB, open loop at 280,000 msg/s, 512 connections

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 279,315 | 286.0 | 21.12 | 105.47 | 137.22 | 206.7 | 1018 | 37.3 | 99 |
| 2 | B | 279,301 | 286.0 | 22.02 | 240.64 | 290.82 | 371.4 | 1051 | 38.4 | 98 |
| 3 | B | 279,249 | 286.0 | 21.38 | 136.19 | 174.08 | 229.6 | 1056 | 38.7 | 99 |
| 4 | A | 279,233 | 285.9 | 21.63 | 187.39 | 232.45 | 330.5 | 1013 | 37.0 | 98 |
| 5 | A | 279,347 | 286.1 | 21.50 | 107.52 | 151.55 | 206.5 | 1011 | 37.1 | 99 |
| 6 | B | 279,057 | 285.8 | 22.53 | 246.78 | 290.82 | 367.4 | 1055 | 38.6 | 97 |
| median | A | 279,315 | 286.0 | 21.50 | 107.52 | 151.55 | 206.7 | 1013 | 37.1 | 99 |
| median | B | 279,249 | 286.0 | 22.02 | 240.64 | 290.82 | 367.4 | 1055 | 38.6 | 98 |

#### 1 KB, open loop at 175,000 msg/s, 64 connections

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 149,977 | 153.6 | 1310.72 | 4751.36 | 5144.58 | 5215.2 | 352 | 23.4 | 21 |
| 2 | B | 153,034 | 156.7 | 913.41 | 5406.72 | 5931.01 | 6036.0 | 429 | 28.0 | 16 |
| 3 | B | 152,034 | 155.7 | 1036.29 | 5636.10 | 6160.38 | 6384.7 | 432 | 28.4 | 14 |
| 4 | A | 150,089 | 153.7 | 1081.34 | 4587.52 | 4980.74 | 5069.2 | 349 | 23.2 | 21 |
| 5 | A | 150,396 | 154.0 | 1392.64 | 4653.06 | 4980.74 | 5068.8 | 345 | 23.0 | 18 |
| 6 | B | 153,528 | 157.2 | 917.50 | 5439.49 | 5996.54 | 6150.6 | 434 | 28.2 | 14 |
| median | A | 150,089 | 153.7 | 1310.72 | 4653.06 | 4980.74 | 5069.2 | 349 | 23.2 | 21 |
| median | B | 153,034 | 156.7 | 917.50 | 5439.49 | 5996.54 | 6150.6 | 432 | 28.2 | 14 |

#### 1 KB, open loop at 280,000 msg/s, 64 connections

| Round | Build | msg/s | MB/s | p50 ms | p99 ms | p99.9 ms | max ms | rrd CPU % | rrd CPU µs/msg | client busy % |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 149,388 | 153.0 | 8650.75 | 17956.86 | 18481.15 | 18729.7 | 351 | 23.4 | 13 |
| 2 | B | 150,844 | 154.5 | 8257.54 | 18874.37 | 19398.66 | 19590.7 | 433 | 28.7 | 13 |
| 3 | B | 152,241 | 155.9 | 8224.77 | 18350.08 | 18874.37 | 19035.5 | 427 | 27.9 | 13 |
| 4 | A | 150,144 | 153.7 | 7995.39 | 17563.65 | 18087.94 | 18312.5 | 345 | 22.8 | 12 |
| 5 | A | 150,353 | 154.0 | 8454.14 | 17825.79 | 18219.01 | 18384.0 | 348 | 23.1 | 12 |
| 6 | B | 154,228 | 157.9 | 8093.70 | 17956.86 | 18612.22 | 18750.9 | 427 | 27.6 | 13 |
| median | A | 150,144 | 153.7 | 8454.14 | 17825.79 | 18219.01 | 18384.0 | 348 | 23.1 | 12 |
| median | B | 152,241 | 155.9 | 8224.77 | 18350.08 | 18874.37 | 19035.5 | 427 | 27.9 | 13 |

