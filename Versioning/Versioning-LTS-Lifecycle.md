# Versioning: LTS lifecycle

Up: [Versioning](Versioning)

Long-term support (LTS) lines start at 1.0. There are none in 0.x. The numbers on this page are decided when 1.0 is released and are tracked in [issue 357](https://github.com/ratchet-relay/ratchet-server/issues/357).

## What is decided

- An LTS line is a major release that gets fixes for longer than other releases: security and data-integrity fixes only, as patch releases.
- While an LTS line is supported, nodes of later majors keep accepting its client protocol, even outside the two-major window (see [Client protocol](Versioning-Client-Protocol)).
- Majors cannot be skipped on a node upgrade (see [Node protocol](Versioning-Node-Protocol)). Leaving an LTS line for a later one passes through each major in between, unless the 1.0 policy adds a direct path.

## To be decided at 1.0

- Which releases are LTS.
- How long an LTS line is supported.
- How long before the end of an LTS line it is announced, and where.
- Whether an upgrade may go straight from one LTS line to the next.

## Calendar

| Release | LTS | Released | End of support |
|---|---|---|---|
| (none before 1.0) | | | |
