# Issue 226: publish without waiting for each answer

Up: [Benchmarks](Benchmarks)

- Change: [PR 298](https://github.com/ratchet-relay/ratchet-server/pull/298), issue 226
- Tree: branch `feature/226-publish-without-waiting-for-each-commit` (rebased on f2fccbb). The "best case" is a throwaway patch of that tree, not in the PR.
- Date: 2026-12-16

## What was measured
1. What `rrc_publish_send` gains over `rrc_publish` on one connection, and whether librr_client costs anything against raw frames (`rr_bench publish --inflight=16`, which builds its frames itself).
2. Whether the per-message allocation of the send matters. "As is" encodes each PUBLISH into a new heap block, and the link layer copies it into a second block with the frame header: two allocations and two copies per message, as `rrc_publish` has always done. "Best case" encodes into one buffer kept per connection, with room for the header, which is written in place: no allocation and one copy. That is the floor for any variant (a caller-supplied buffer costs the same), so if it shows no gain, none can.

## Machine
Apple M5 Pro (18 cores), 48 GB, macOS 26.6.2, Apple clang 21.0.0, RelWithDebInfo (`-O2`), `RR_BENCH=ON`, `RR_TEST_HOOKS=OFF`. Load average 1.6 to 2.7 from other work during the runs (logged per round). Three `rrd` nodes on 127.0.0.1, file encryption on (a KEK per node), the default group led by one node, the client connected to that leader. Node logs: no ERROR lines.

## Method
- One connection, closed loop, 15 s a row, then a settle step until the nodes are idle (its CPU is charged to the row).
- Rows `rrc_publish` and `rrc_publish_send` run the program below; raw-frame rows run `rr_bench publish --connections=1 --inflight=16`.
- Rates are committed messages per second. Latency is from the send to the answer. Node CPU is the user plus system time of all three `rrd` processes per committed message.
- Three rounds per build, the row order rotated per round, nodes wiped between rounds.
- **Not A B B A:** the three "as is" rounds ran first (20:03-20:10), then the three "best case" rounds (20:10-20:17). The raw-frame rows do not use the client library, so they are the drift control between the two runs.

## Results, as is (the PR)
Messages per second:

| Row | Round 1 | Round 2 | Round 3 |
|---|---|---|---|
| `rrc_publish`, 1 KB | 106.5 | 120.4 | 116.3 |
| `rrc_publish_send`, 1 KB, 1 in flight | 102.4 | 110.3 | 113.8 |
| `rrc_publish_send`, 1 KB, 16 in flight | 601.8 | 597.1 | 602.9 |
| raw frames (`rr_bench`), 1 KB, 16 in flight | 582.4 | 577.0 | 599.4 |
| `rrc_publish`, 1 MB | 55.8 | 55.8 | 52.9 |
| `rrc_publish_send`, 1 MB, 16 in flight | 117.7 | 118.8 | 115.8 |
| raw frames (`rr_bench`), 1 MB, 16 in flight | 112.2 | 112.7 | 117.9 |

p50 / p99 latency, ms:

| Row | Round 1 | Round 2 | Round 3 |
|---|---|---|---|
| `rrc_publish`, 1 KB | 9.0 / 13.9 | 8.0 / 13.2 | 8.0 / 14.1 |
| `rrc_publish_send`, 1 KB, 1 in flight | 9.1 / 15.0 | 8.3 / 14.8 | 8.1 / 14.0 |
| `rrc_publish_send`, 1 KB, 16 in flight | 25.9 / 44.7 | 26.1 / 46.0 | 25.9 / 45.0 |
| raw frames (`rr_bench`), 1 KB, 16 in flight | 27.0 / 47.1 | 27.4 / 48.6 | 26.0 / 46.8 |
| `rrc_publish`, 1 MB | 16.9 / 30.4 | 16.1 / 29.0 | 17.0 / 32.1 |
| `rrc_publish_send`, 1 MB, 16 in flight | 113.6 / 402.7 | 112.6 / 396.8 | 117.2 / 403.2 |
| raw frames (`rr_bench`), 1 MB, 16 in flight | 126.5 / 393.2 | 121.9 / 393.2 | 114.7 / 385.0 |

Node CPU, µs per message:

| Row | Round 1 | Round 2 | Round 3 |
|---|---|---|---|
| `rrc_publish`, 1 KB | 732 | 808 | 843 |
| `rrc_publish_send`, 1 KB, 1 in flight | 787 | 870 | 826 |
| `rrc_publish_send`, 1 KB, 16 in flight | 270 | 261 | 280 |
| raw frames (`rr_bench`), 1 KB, 16 in flight | 273 | 263 | 278 |
| `rrc_publish`, 1 MB | 13871 | 13608 | 14641 |
| `rrc_publish_send`, 1 MB, 16 in flight | 9549 | 9012 | 10011 |
| raw frames (`rr_bench`), 1 MB, 16 in flight | 10083 | 10006 | 9872 |

## Results, best case (no allocation, one copy)
Messages per second:

| Row | Round 1 | Round 2 | Round 3 |
|---|---|---|---|
| `rrc_publish`, 1 KB | 102.0 | 102.8 | 112.9 |
| `rrc_publish_send`, 1 KB, 1 in flight | 105.2 | 102.1 | 101.4 |
| `rrc_publish_send`, 1 KB, 16 in flight | 597.0 | 629.2 | 578.0 |
| raw frames (`rr_bench`), 1 KB, 16 in flight | 610.8 | 587.0 | 617.2 |
| `rrc_publish`, 1 MB | 53.3 | 53.5 | 54.9 |
| `rrc_publish_send`, 1 MB, 16 in flight | 97.5 | 102.3 | 115.5 |
| raw frames (`rr_bench`), 1 MB, 16 in flight | 118.4 | 95.9 | 118.1 |

p50 / p99 latency, ms:

| Row | Round 1 | Round 2 | Round 3 |
|---|---|---|---|
| `rrc_publish`, 1 KB | 9.1 / 16.0 | 9.1 / 14.0 | 8.9 / 14.0 |
| `rrc_publish_send`, 1 KB, 1 in flight | 9.0 / 15.6 | 9.9 / 14.9 | 10.8 / 14.8 |
| `rrc_publish_send`, 1 KB, 16 in flight | 26.1 / 46.1 | 24.9 / 41.9 | 27.1 / 47.9 |
| raw frames (`rr_bench`), 1 KB, 16 in flight | 25.5 / 45.1 | 26.8 / 47.6 | 25.1 / 44.8 |
| `rrc_publish`, 1 MB | 16.6 / 33.4 | 16.6 / 30.1 | 16.1 / 26.2 |
| `rrc_publish_send`, 1 MB, 16 in flight | 146.4 / 405.5 | 138.4 / 404.9 | 115.8 / 408.1 |
| raw frames (`rr_bench`), 1 MB, 16 in flight | 115.7 / 399.4 | 149.5 / 397.3 | 116.2 / 389.1 |

Node CPU, µs per message:

| Row | Round 1 | Round 2 | Round 3 |
|---|---|---|---|
| `rrc_publish`, 1 KB | 869 | 791 | 768 |
| `rrc_publish_send`, 1 KB, 1 in flight | 963 | 881 | 888 |
| `rrc_publish_send`, 1 KB, 16 in flight | 286 | 264 | 271 |
| raw frames (`rr_bench`), 1 KB, 16 in flight | 276 | 277 | 265 |
| `rrc_publish`, 1 MB | 14488 | 14576 | 14769 |
| `rrc_publish_send`, 1 MB, 16 in flight | 11563 | 11211 | 10115 |
| raw frames (`rr_bench`), 1 MB, 16 in flight | 10089 | 11539 | 9866 |

## Reading
- `rrc_publish_send` with 16 in flight: 5.2x `rrc_publish` at 1 KB (medians 602 against 116 msg/s) and 2.1x at 1 MB (118 against 56). It matches raw frames (582 and 113), so the library adds nothing measurable. One in flight is the same as `rrc_publish`.
- Node CPU per message falls with the window at 1 KB (about 800 to 270 µs): the commit and the replication are shared by more messages.
- Best case against as is: no gain. At 1 KB, 16 in flight the medians are 597 against 602; at 1 MB, 102 against 118, but the raw-frame control also fell to 96 in one of those rounds, so the 1 MB difference is noise, not a cost. Each message waits milliseconds for its commit; an allocation and a copy do not show. The PR keeps the allocation (no measured gain, no optimization).

## Not measured here
- Linux, and a real network: the nodes share one Mac.
- More than one connection, and windows other than 1 and 16 (the server default `client_max_in_flight` is 16).
- The split between the allocation and the second copy: not built, since the floor showed nothing to split.

## Run it again
The program is not in the repository. Build it against a tree's client library:
```
cmake -B build-bench -DCMAKE_BUILD_TYPE=RelWithDebInfo -DRR_BENCH=ON -DRR_TEST_HOOKS=OFF
cmake --build build-bench -j8
cc -O2 -std=c11 -D_POSIX_C_SOURCE=200809L -I<tree>/include -o pubasync pubasync.c \
   -L<tree>/build-bench/src/client -lrr_client -Wl,-rpath,<tree>/build-bench/src/client
```
Set up the nodes as for the other cluster pages: certificates from `tools/bench_certs.sh --ports=27443,27444,27445`, three `rrd` nodes with `file_encryption_enabled = true`, `rr_cluster start-cluster`, then `rr_acl create-principal --grant='*:publish,consume'` for the bench principal and `rr_topic create-topic p1k` and `rr_topic create-topic --max-message-bytes=2MB p1m` on the leader. A row:
```
./pubasync 127.0.0.1 <leader port> admin.crt admin.key nodes-ca.pem p1k 1024 16 async 15
./pubasync 127.0.0.1 <leader port> admin.crt admin.key nodes-ca.pem p1m 1048576 1 sync 15
rr_bench publish --cert=admin.crt --key=admin.key --ca=nodes-ca.pem --port=<leader port> \
   --topic=p1k --connections=1 --inflight=16 --message-size=1KB --duration=15s
```

<details><summary>pubasync.c</summary>

```c
/* Throwaway issue 226 bench: one connection, closed loop, librr_client publish. Not committed. */
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#include "ratchet/client/rr_client.h"

static uint64_t now_us(void)
{
	struct timespec ts;
	clock_gettime(CLOCK_MONOTONIC, &ts);
	return (uint64_t) ts.tv_sec * 1000000u + (uint64_t) ts.tv_nsec / 1000u;
}

static int cmp(const void *a, const void *b)
{
	uint64_t x = *(const uint64_t *) a, y = *(const uint64_t *) b;
	return x < y ? -1 : x > y;
}

#define MAX_LAT (4u * 1000u * 1000u)

int main(int argc, char **argv)
{
	if (argc != 11) {
		fprintf(stderr, "usage: pubasync HOST PORT CERT KEY CA TOPIC SIZE INFLIGHT sync|async SECONDS\n");
		return 2;
	}

	rrc_options_t o = {0};
	o.host = argv[1];
	o.port = (uint16_t) atoi(argv[2]);
	o.cert_file = argv[3];
	o.key_file = argv[4];
	o.ca_file = argv[5];
	o.timeout_ms = 30000;
	const char *topic = argv[6];
	size_t size = (size_t) strtoull(argv[7], NULL, 10);
	uint32_t inflight = (uint32_t) atoi(argv[8]);
	int async = strcmp(argv[9], "async") == 0;
	uint64_t dur_us = (uint64_t) atoi(argv[10]) * 1000000u;

	rrc_conn_t *c = NULL;
	rrc_status_t rc = rrc_connect(&o, &c);
	if (rc != RRC_OK) {
		fprintf(stderr, "connect: %s\n", rrc_strerror(rc));
		return 1;
	}

	uint8_t *value = malloc(size);
	uint64_t *lat = malloc(MAX_LAT * sizeof(uint64_t));
	uint64_t *sent_at = calloc(65536, sizeof(uint64_t));
	rrc_publish_done_t *done = calloc(inflight, sizeof(*done));
	memset(value, 'x', size);
	uint64_t run = now_us();
	uint64_t seq = 0, ok = 0, errors = 0, nlat = 0, pending = 0;
	uint64_t start = now_us(), end = start + dur_us;
	uint8_t id[RRC_ID_BYTES];

	memcpy(id + 8, &run, 8);

	while (1) {
		uint64_t t = now_us();
		int sending = t < end;

		if (!async) {
			if (!sending) {
				break;
			}
			seq++;
			memcpy(id, &seq, 8);
			int res = -1;
			rc = rrc_publish(c, topic, id, NULL, 0, value, size, NULL, 0, &res);
			if (rc != RRC_OK || res != RRC_PUBLISH_OK) {
				fprintf(stderr, "publish: %s %d\n", rrc_strerror(rc), rrc_last_server_error(c));
				errors++;
				break;
			}
			ok++;
			if (nlat < MAX_LAT) {
				lat[nlat++] = now_us() - t;
			}
			continue;
		}

		while (sending && pending < inflight) {
			seq++;
			memcpy(id, &seq, 8);
			rc = rrc_publish_send(c, topic, id, NULL, 0, value, size, NULL, 0, seq);
			if (rc != RRC_OK) {
				fprintf(stderr, "send: %s\n", rrc_strerror(rc));
				return 1;
			}
			sent_at[seq & 65535u] = now_us();
			pending++;
		}

		if (pending == 0) {
			break;
		}

		size_t n = 0;
		rrc_publish_poll(c, 1000, done, inflight, &n);
		uint64_t at = now_us();

		for (size_t i = 0; i < n; i++) {
			pending--;
			if (done[i].status != RRC_OK || done[i].result != RRC_PUBLISH_OK) {
				fprintf(stderr, "answer: %s %d\n", rrc_strerror(done[i].status),
				        done[i].server_error);
				errors++;
				continue;
			}
			ok++;
			if (nlat < MAX_LAT) {
				lat[nlat++] = at - sent_at[done[i].tag & 65535u];
			}
		}
	}

	double secs = (double) (now_us() - start) / 1e6;
	qsort(lat, nlat, sizeof(uint64_t), cmp);
	double p50 = nlat ? (double) lat[nlat / 2] / 1000.0 : 0;
	double p99 = nlat ? (double) lat[(nlat * 99) / 100] / 1000.0 : 0;
	printf("{\"mode\":\"%s\",\"inflight\":%u,\"size\":%zu,\"ok\":%llu,\"errors\":%llu,"
	       "\"seconds\":%.2f,\"rate\":%.1f,\"p50_ms\":%.2f,\"p99_ms\":%.2f}\n",
	       async ? "async" : "sync", inflight, size, (unsigned long long) ok,
	       (unsigned long long) errors, secs, (double) ok / secs, p50, p99);
	rrc_close(c);
	return errors != 0;
}
```
</details>
