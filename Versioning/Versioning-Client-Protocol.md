# Versioning: client protocol

Up: [Versioning](Versioning)

The protocol between a client (librr_client, an SDK, a tool) and a node. Every change a client can see is listed in [`CLIENT-CHANGES.md`](https://github.com/ratchet-relay/ratchet-server/blob/main/CLIENT-CHANGES.md); the byte layouts are in `include/ratchet/net/protocol.h`.

## Negotiation

1. The client sends `CLIENT_HELLO` with the highest protocol version it speaks.
2. The node answers `SERVER_HELLO` with the highest version it supports at or below that one. The whole connection uses that version.
3. A client whose version is below the node's lowest gets `VERSION_REFUSED` with the node's range (lowest, highest), and the node closes the connection.
4. The client uses the answered version if it speaks it. Otherwise it gives up and reports both ranges, so the operator knows whether the client or the node needs an upgrade. librr_client returns `RRC_ERR_VERSION`.

There is one round trip: a newer client against an older node steps down within the same connect.

## Window

A node accepts every protocol version of its own major and of the previous major. From 1.0 it also accepts the versions of the newest LTS line still in support (see [LTS lifecycle](Versioning-LTS-Lifecycle)).

In 0.x: a 0.3 node accepts 0.2 and 0.3 clients and refuses a 0.1 client with its range.

Across 1.0: the last 0.x release counts as the major before 1.0. A 1.0 node accepts its clients and flags them as deprecated; a 2.0 node refuses them.

## What a release may change

- **Patch:** nothing.
- **Minor (from 1.0):** additions only, each with a new protocol version: a new frame, a field, an error code, a flag bit, an enum value. With strict decoders even one new bit is a change an old client refuses, so there are no free additions. The node never sends anything outside the version agreed for the connection.
- **Major:** may remove something or change a layout or a meaning, and drops the versions that leave the window.
- In 0.x every 0.y is a major, so the protocol changes only from one 0.y to the next.

## Fixed in every version

So that any client can always reach any node and get an answer, these never change:

- The hello exchange uses frame header version 1.
- `CLIENT_HELLO` is 8 bytes: version, reserved, capabilities.
- The version is the first field of `SERVER_HELLO`.
- `VERSION_REFUSED` and `ERROR` keep their layouts.

## Deprecation

When the agreed version will leave the window at a later release, `SERVER_HELLO` sets a deprecated flag and names the last release that still accepts it. librr_client prints nothing; an application reads it with `rrc_conn_deprecated`. The command-line tools print one line on stderr after the command, without changing the exit code. An SDK logs it as a warning.

## Status

Negotiation, `VERSION_REFUSED` and the deprecation fields land before the 0.1.0 release (part 1 of [issue 239](https://github.com/ratchet-relay/ratchet-server/issues/239)). One codec per major, with fields gated by version, comes with the first protocol change after 0.1.
