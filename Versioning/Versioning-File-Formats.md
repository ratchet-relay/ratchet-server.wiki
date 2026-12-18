# Versioning: file formats

Up: [Versioning](Versioning)

Data on disk may outlive every release that wrote it: a topic with no retention limit keeps its segments forever. So file formats get the strongest rule.

## The rule: additive only

- Every file and every block carries a format version and a CRC32C.
- A change to a file format is additive: a new field or a new block version that the new reader knows, while the old layouts stay readable. **A release keeps reading every format that any earlier release wrote.**
- A new format is written only after the cluster is finalized on the release that brings it (see [Node protocol](Versioning-Node-Protocol)). Before that, a node can go back to the previous release and never meet a file it cannot read.

## Per file

| File | Lifetime | On an upgrade |
|---|---|---|
| Segments (`.prt`) | As long as retention: forever with no limit | Never rewritten. New segments use the new format; old ones are read as they are until retention removes them. |
| Transaction log (`.bin`) and checkpoints | Short: a checkpoint cuts the log | May be upgraded at startup when needed. An upgrade may require a clean checkpoint first. |
| Metadata (`.mta`) | Small, rewritten often | May be upgraded at startup when needed, with an atomic rename. |
| Id index (`.idx`) | Derived from the segments | Not kept across formats: deleted and rebuilt. |

Segments are local to each node: the apply step writes them from the log. Two nodes of one group may hold segments in different formats, so a rolling upgrade has no ordering problem for them.

## Last resort: a migration tool

If a change can ever not be made additive, the release that brings it ships an offline migration tool for it. The node is stopped, the tool runs on that node only, resumes where it stopped, rewrites one file at a time with an atomic rename, and does a dry run unless given `--force`. The old format stays readable for the whole window, so running the tool is optional until the release that drops it, which refuses to start while old files remain and names the tool.

This tool does not exist and is not planned. It is a last resort, built only if an additive change is impossible.

## What we never do

- Rewrite segments at startup. Hours of I/O hidden inside a restart, with no progress shown, is worse than an explicit tool.
- Drop or skip data that a newer reader does not understand.
