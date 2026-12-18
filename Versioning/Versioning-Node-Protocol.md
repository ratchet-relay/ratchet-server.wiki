# Versioning: node protocol and replicated formats

Up: [Versioning](Versioning)

What two nodes of one cluster must agree on during a rolling upgrade:

- **Node protocol:** the node link frames (`HELLO`, consensus, the snapshot stream and the other frames between nodes).
- **Replicated formats:** what one node writes and another applies: log entry payloads, snapshot contents and cluster metadata. They are file formats and wire formats at once.

The operator controls every node, so this window is the tightest: adjacent majors only.

## Rules

N is a major release. F is the cluster's finalized version, stored in the cluster group.

1. A binary of major N speaks node protocol N and N-1, reads the formats of N and N-1, and **writes only the formats of F**.
2. **Rolling upgrade:** with F = N-1, replace nodes one at a time with N. A mixed cluster runs in N-1 formats and the new features of N stay off.
3. **Rollback:** before finalize, any node can go back to N-1 at any time, because nothing in an N format was written. This holds until finalize, not until the last node is upgraded: every node may run N for a week and still go back.
4. **Finalize:** `rr_cluster finalize` sets F = N. It is refused unless every member (voters, learners, read replicas) runs N. After it, N formats are written, a node of N-1 is refused at `HELLO` with the range, and going back takes a restore from backup.
5. **No skipping a major:** a binary of N+1 refuses to start, or to join, while F < N, and its error names the release to install first. From 2 to 4 is: 2 to 3, finalize, 3 to 4, finalize.
6. **Minors and patches** of one major work together in both directions with no finalize. They change no format and no node frame, unless a capability gates the change.

In 0.x: N is 0.y.

## Upgrade runbook (outline)

1. Check health: every node healthy, no group held out.
2. Upgrade one node at a time; wait until it is caught up in every group before the next.
3. Run with all nodes on N as long as you want; roll back any node if needed.
4. Run `rr_cluster finalize`.

## Status

Not built yet: the node `HELLO` carries no version today, and there is no finalized version or `rr_cluster finalize`. Planned in [issue 239](https://github.com/ratchet-relay/ratchet-server/issues/239) (node negotiation and replicated formats).
