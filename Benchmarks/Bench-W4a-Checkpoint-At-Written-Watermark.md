# W4a: checkpoint at the written watermark

Up: [Benchmarks](Benchmarks)

- Change: [PR 305](https://github.com/ratchet-relay/ratchet-server/pull/305) (commit 3849848), against origin/main 394e970.
- Date: 2026-12-17

## What moved
Before, a data group's checkpoint ran on the Raft thread as one call: drain the writer threads, fsync every partition, record the state. After, the Raft thread captures the state at the applied index and posts a sync barrier to each writer; the writers fsync their partitions and answer with the sizes; a later tick saves the checkpoint. Apply goes on in between. The Raft thread no longer pays for the fsyncs, and the checkpoint holds the captured state in memory while it is pending (the size of the meta's rows; not measured here, see below).

## Machine
Apple M5 Pro (18 cores), 48 GB, macOS 26.6.2, Apple clang 21.0.0, Release build. Load average 1.3 to 2.1 during the runs (other work on the machine). Files on the internal SSD (APFS).

## Program
A scratch `main` added to `tests/txn/test_apply_writers.c` (it reuses that file's helpers: `setup`, `new_apply`, `make_commit`), built with `-DRR_TEST_HOOKS=ON -DCMAKE_BUILD_TYPE=Release`, once on origin/main and once on the branch with `#define W4A_AFTER 1` at the top. The original `main` is renamed `orig_main`. Run as `./test_apply_writers 5` in `build/tests/txn`.

- One topic, 64 partitions, 1 GB segments (no roll), 2 writer threads (real threads).
- Each round: a fresh apply, 40 COMMIT entries (1 KB: 1,000 messages each, about 40 MB; 1 MB: 2 messages each, about 80 MB), then one checkpoint. No writeback ran before it, so all of it is dirty.
- queued: the checkpoint starts right after the last entry, with runs still queued on the writers. drained: the writers are drained first, so only the fsyncs remain.
- Before: the time of `rr_apply_checkpoint`. After: the time of `rr_apply_checkpoint_begin` plus `rr_apply_checkpoint_finish` (the wait between them is not Raft-thread time); "until saved" runs from the start of begin to the end of finish.
- Runs in A B B A order, 5 rounds per setting each.

## Results (medians of the two runs of each side)

| Messages | Start | Raft thread before | Raft thread after | Until saved before | Until saved after |
|---|---|---|---|---|---|
| 1 KB | queued | 235 / 235 ms | 10 / 10 us | 235 / 235 ms | 220 / 211 ms |
| 1 KB | drained | 214 / 219 ms | 9 / 10 us | 214 / 219 ms | 205 / 213 ms |
| 1 MB | queued | 252 / 247 ms | 9 / 8 us | 252 / 247 ms | 223 / 227 ms |
| 1 MB | drained | 239 / 241 ms | 9 / 10 us | 239 / 241 ms | 223 / 226 ms |

## Every round

**before (main)**

| Messages | Start | Raft thread, us, per round | Until saved, us, per round |
|---|---|---|---|
| 1 KB | queued | 248953 242137 234560 221231 222439 | 248953 242137 234560 221231 222439 |
| 1 KB | drained | 212940 213571 215457 203272 234648 | 212940 213571 215457 203272 234648 |
| 1 MB | queued | 254939 244527 250072 252246 253476 | 254939 244527 250072 252246 253476 |
| 1 MB | drained | 242641 238794 234916 217487 248454 | 242641 238794 234916 217487 248454 |

**after (branch)**

| Messages | Start | Raft thread, us, per round | Until saved, us, per round |
|---|---|---|---|
| 1 KB | queued | 35 10 9 17 6 | 225080 220436 221486 209054 203466 |
| 1 KB | drained | 9 9 11 8 10 | 197838 197731 205244 209208 218268 |
| 1 MB | queued | 10 8 9 6 9 | 227665 220656 230415 215073 223417 |
| 1 MB | drained | 10 8 11 9 7 | 241647 223110 219602 217413 224508 |

**after (branch)**

| Messages | Start | Raft thread, us, per round | Until saved, us, per round |
|---|---|---|---|
| 1 KB | queued | 25 10 8 27 6 | 210648 213973 210577 208844 207962 |
| 1 KB | drained | 10 13 10 11 8 | 206329 216844 218346 205813 213318 |
| 1 MB | queued | 7 8 7 8 9 | 221479 226875 225731 234372 229513 |
| 1 MB | drained | 9 9 10 10 10 | 226164 225808 226206 218224 228235 |

**before (main)**

| Messages | Start | Raft thread, us, per round | Until saved, us, per round |
|---|---|---|---|
| 1 KB | queued | 234520 227177 248549 245610 231102 | 234520 227177 248549 245610 231102 |
| 1 KB | drained | 219459 226938 215608 219108 222123 | 219459 226938 215608 219108 222123 |
| 1 MB | queued | 245255 253281 247025 246629 255587 | 245255 253281 247025 246629 255587 |
| 1 MB | drained | 243364 254253 241306 238750 239563 | 243364 254253 241306 238750 239563 |

## Reading
- The Raft thread no longer waits for segment fsyncs at a checkpoint: about 0.2 s per checkpoint per data group at this dirty size becomes about 10 us.
- The time until the checkpoint is saved is a little lower, because the two writers fsync their partitions in parallel.
- In a running server the periodic writeback runs before most checkpoints, so less is dirty than here: these numbers are an upper bound on what moved off the Raft thread.
- Not measured: the capture cost and the memory held while a checkpoint is pending with a large meta (many cursors or topics). Both grow with the meta's rows. Estimate, not measured: 100k cursors at about 300 B each would hold about 30 MB while a checkpoint is pending.

## Driver
```c

/* ---- W4a bench driver (scratch only) ---- */
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

static uint64_t bench_now_ns(void)
{
	struct timespec ts;

	clock_gettime(CLOCK_MONOTONIC, &ts);
	return (uint64_t) ts.tv_sec * 1000000000u + (uint64_t) ts.tv_nsec;
}

static int cmp_u64(const void *x, const void *y)
{
	uint64_t a = *(const uint64_t *) x;
	uint64_t b = *(const uint64_t *) y;

	return a < b ? -1 : a > b;
}

/* One round: fill, then one checkpoint. raft = Raft-thread ns, total = until saved. */
static int bench_round(uint32_t count, uint32_t size, int drained, uint64_t *raft, uint64_t *total)
{
	rr_topic_def_t d = make_def(64, 1024u * MB);
	rr_apply_t *w;
	rr_meta_t m;

	CHECK(setup(0, 0) == 0);
	CHECK(new_apply(&app, app_buf, 2, false, &d, &w) == 0);

	for (uint64_t n = 2; n < 42; n++) {
		rr_txlog_entry_t e;

		CHECK(make_commit(n, count, size, &e) == 0);
		CHECK(rr_apply_entry(w, &e) == RR_OK);
	}

	if (drained) {
		CHECK(rr_apply_writers_drain(w) == RR_OK);
	}

	rr_meta_init(&m, GROUP);

	uint64_t t0 = bench_now_ns();
#ifdef W4A_AFTER
	uint64_t index = 0;
	bool ready = false;

	CHECK(rr_apply_checkpoint_begin(w, &index) == RR_OK);

	uint64_t t1 = bench_now_ns();

	while (!ready) {
		CHECK(rr_apply_checkpoint_poll(w, &ready) == RR_OK);

		if (!ready) {
			struct timespec ts = {0, 20000};

			nanosleep(&ts, NULL);
		}
	}

	uint64_t t2 = bench_now_ns();

	CHECK(rr_apply_checkpoint_finish(w, &m) == RR_OK);

	uint64_t t3 = bench_now_ns();

	*raft = (t1 - t0) + (t3 - t2);
	*total = t3 - t0;
#else
	CHECK(rr_apply_checkpoint(w, &m) == RR_OK);
	*raft = bench_now_ns() - t0;
	*total = *raft;
#endif
	CHECK(m.applied_index == 41);
	rr_meta_free(&m);
	CHECK(rr_apply_writers_drain(w) == RR_OK);
	release_written(w);
	rr_apply_destroy(w);
	free_kept();
	clean();
	return 0;
}

int main(int argc, char **argv)
{
	rr_header_t h = {
	    .name = "trace", .name_len = 5, .value = (const uint8_t *) "abc123", .value_len = 6};
	int rounds = argc > 1 ? atoi(argv[1]) : 5;

	values = rr_alloc(RR_MEM_TXN, RR_MESSAGE_HARD_MAX_BYTES + 256u);
	scratch = rr_alloc(RR_MEM_TXN, RR_TXN_ENTRY_MAX_BYTES);
	CHECK(values != NULL && scratch != NULL);
	CHECK(rr_hdrblock_encode(&h, 1, hdr, sizeof(hdr), &hdr_len) == RR_OK);

	for (size_t i = 0; i < RR_MESSAGE_HARD_MAX_BYTES + 256u; i++) {
		values[i] = (uint8_t) (i * 131u + 17u);
	}

	ref.fail_roll_part = -1;
	app.fail_roll_part = -1;

	static const uint32_t sizes[] = {KB, MB};
	static const uint32_t counts[] = {1000, 2};

	for (int s = 0; s < 2; s++) {
		for (int drained = 0; drained <= 1; drained++) {
			uint64_t raft[64];
			uint64_t total[64];

			for (int r = 0; r < rounds; r++) {
				CHECK(bench_round(counts[s], sizes[s], drained, &raft[r], &total[r]) == 0);
			}

			qsort(raft, (size_t) rounds, sizeof(raft[0]), cmp_u64);
			qsort(total, (size_t) rounds, sizeof(total[0]), cmp_u64);
			printf("%s %s raft_us_median %.1f min %.1f max %.1f total_us_median %.1f\n",
			       s == 0 ? "1KB" : "1MB", drained ? "drained" : "queued",
			       (double) raft[rounds / 2] / 1000.0, (double) raft[0] / 1000.0,
			       (double) raft[rounds - 1] / 1000.0, (double) total[rounds / 2] / 1000.0);
		}
	}

	rr_free(values);
	rr_free(scratch);
	return 0;
}

```
