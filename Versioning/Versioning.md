# Versioning

How long Ratchet Relay keeps reading old files and talking to old clients and nodes, and what a release may change.

> [!WARNING]
> **0.x is not 1.x.** Until 1.0, each 0.x minor release counts as a major release for every rule on these pages: 0.2 may break what 0.1 did, inside the windows below. There are no long-term support (LTS) lines before 1.0. The full policy, LTS included, starts at 1.0. Until 0.1.0 every format and the wire protocol stay at version 1 and may still change without notice.

## Principles

- **Data integrity first.** No upgrade may lose or misread stored data. File formats live longest of all.
- **Operators upgrade on their schedule, inside a stated window.** Every rule below says how far apart two versions may be.
- **Few old code paths.** Windows are bounded wherever the data allows, so old code can be removed.
- **Strict decoders.** Every decoder, on the server and in every client, refuses an unknown flag bit, reserved byte, field or value. Nothing is ignored silently. So every addition comes with a new version, and a sender never sends anything the other side did not agree to.

## What a release may change

| Release | File formats | Client protocol | Node protocol and replicated formats |
|---|---|---|---|
| Patch (x.y.Z) | No change | No change | No change |
| Minor (x.Y) | Additive only | Additive, with a new protocol version | No change, unless a capability gates it |
| Major (X) | Additive only | May break; old versions leave the window | New version; needs finalize |

In 0.x a minor is a major: 0.y follows the Major row.

## The policies

| Kind | Window | Page |
|---|---|---|
| File formats (segments, log, checkpoints, metadata, indexes) | Additive only: every format stays readable | [File formats](Versioning-File-Formats) |
| Client protocol (clients and SDKs to nodes) | The node's major and the previous major, plus LTS | [Client protocol](Versioning-Client-Protocol) |
| Node protocol and replicated formats (node to node, log entries, snapshots) | Major N and N-1, no skipping a major | [Node protocol](Versioning-Node-Protocol) |
| LTS lines | From 1.0; defined at the 1.0 release | [LTS lifecycle](Versioning-LTS-Lifecycle) |

## Version numbers

A release is X.Y.Z. A protocol version is one 16-bit number, `major << 8 | minor`, so it compares as an integer: release 0.1 is protocol `0x0001`, 0.2 is `0x0002` and 1.0 is `0x0100`. Every file and block on disk carries its own format version.

## Status

Not built yet. The first part, version negotiation on the client connection, lands before the 0.1.0 release ([issue 239](https://github.com/ratchet-relay/ratchet-server/issues/239)). The LTS policy is tracked in [issue 357](https://github.com/ratchet-relay/ratchet-server/issues/357).
