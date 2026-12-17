# Ratchet Relay Server wiki

> [!WARNING]
> **Not production ready.** Ratchet Relay is under heavy development. The wire protocol, the client API, the config and the on-disk formats change without notice.

Ratchet Relay Server is a transactional event broker written in C11. A producer publishes a group of messages in one transaction, and consumers see it all or not at all, in commit order. The transaction log is replicated with Raft, topics live in groups with their own leader and log, and clients talk to it over mutual TLS 1.3.

## Benchmarks
Before/after numbers for the work on the server, with the machine, the method and every round: **[Benchmarks](Benchmarks)**.

Latest:
- [W3a: run segment writes as runs](Bench-W3a-Run-Segment-Writes) (PR 295): no change outside the noise.
- [Throughput ceiling of one node](Bench-VM-Throughput-Ceiling): 202-314k msg/s with 1 KB messages on one GCP n2-standard-32, limited by one thread.
- [File encryption on against off](Bench-VM-Encryption-On-Off): +4% to +12% CPU per message.
- [B282: segment writeback](Bench-B282-Segment-Writeback) (PR 286): the checkpoint freeze is gone.

## Current work
One node uses about one core today: the Raft thread also writes the segments. The writer stage (W3-W5) moves segment writes, rolls and index work to writer threads per group, then each group gets its own Raft thread. Each step gets a benchmark page.

## In the repository
- [README](https://github.com/ratchet-relay/ratchet-server#readme): what the broker does, build and first start.
- [Known limitations](https://github.com/ratchet-relay/ratchet-server/blob/main/KNOWN-LIMITATIONS.md): gaps we know of and accept for now.
- [Client changes](https://github.com/ratchet-relay/ratchet-server/blob/main/CLIENT-CHANGES.md): every change a client can see.
- [Contributing](https://github.com/ratchet-relay/ratchet-server/blob/main/CONTRIBUTING.md) and [licensing](https://github.com/ratchet-relay/ratchet-server/blob/main/LICENSING.md).
- [Issues](https://github.com/ratchet-relay/ratchet-server/issues) and [pull requests](https://github.com/ratchet-relay/ratchet-server/pulls).
