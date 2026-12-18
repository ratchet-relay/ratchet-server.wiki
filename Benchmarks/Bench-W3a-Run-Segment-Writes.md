# W3a: run segment writes as runs made on the apply

Up: [Benchmarks](Benchmarks)

- Change: [PR 295](https://github.com/ratchet-relay/ratchet-server/pull/295), merged 2026-12-17
- Before: origin/main 41ec0d8. After: ab7ea8c, merged as 8b98e8f.
- Date: 2026-12-16

## What could cost more
The apply (Raft) thread now projects each partition file's size so it can decide the roll without reading the file handle. Per message that is one subtraction in `assign` and one add-and-compare in `project_bytes`. The write is split into make, exec and report, and a FIFO per topic publishes `visible`.

## Machine
Apple M5 Pro (18 cores), 48 GB, macOS 26.6.2, Apple clang 21.0.0, `-O2` (the build's RelWithDebInfo level). Load average about 2.4 from other work during the runs. Files on the internal SSD, page cache only (no fsync in the path measured).

## 1. Projection alone (microbenchmark)
`project_bytes` compiled from `src/txn/apply_run.c`, over 1,048,576 slots, best of 15 passes.

| Messages per run | Record size | ns per message |
|---|---|---|
| 1 | ~1,070 B | 0.90 |
| 10 | ~1,070 B | 0.56 |
| 100 | ~1,070 B | 0.71 |
| 1,000 | ~1,070 B | 0.74 |
| 100 | ~130 B | 0.72 |

## 2. Whole apply, before vs after
`rr_apply_entry` over pre-encoded COMMIT entries of 100 messages to one topic with 4 partitions and a definition (segment_bytes 1 TB, so no roll). The same program is linked against each `librr_txn.a`. Rounds run main, W3a, W3a, main.

100 B values, 5,000 entries (500,000 messages), ns per message:

| Round | main | W3a | W3a | main |
|---|---|---|---|---|
| 1 | 253.7 | 245.8 | 245.4 | 242.4 |
| 2 | 287.3 | 251.8 | 290.0 | 278.3 |
| 3 | 253.2 | 249.3 | 242.4 | 242.8 |

1 KB values, 2,000 entries (200,000 messages), ns per message:

| Round | main | W3a | W3a | main |
|---|---|---|---|---|
| 1 | 470.1 | 502.2 | 515.8 | 514.8 |
| 2 | 467.5 | 476.3 | 473.7 | 483.9 |
| 3 | 463.6 | 465.3 | 469.4 | 463.9 |

Result: no change outside the noise (rounds vary by 5 to 10 percent). Means: 100 B 260 vs 254, 1 KB 477 vs 484.

## Not measured here
- Linux, and the VM bench (planned for W5 with writer threads on).
- Rolls: segment files never filled in run 2.

## Run it again
The two programs are not in the repository yet: `proj_bench.c` includes `apply_run.c` directly, and `apply_ab.c` uses only the public `txn/apply.h` API. Build each `librr_txn.a` with `cmake -B build -DRR_TEST_HOOKS=ON`, then:
```
cc -O2 -std=c11 -I<tree>/include -o ab apply_ab.c <build>/src/txn/librr_txn.a <build>/src/abi/librr_abi.a \
   <build>/src/storage/librr_storage.a <build>/src/format/librr_format.a <build>/src/crypto/librr_crypto.a \
   <build>/src/platform/librr_platform.a <build>/src/core/librr_core.a -lcrypto
./ab <scratch dir> 100 100 5000     # value bytes, messages per entry, entries
```
