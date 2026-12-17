# Benchmarks

Before/after numbers for changes that touch a data path or a background job. One page per change, linked below, newest first.

Rules for a page:
- Give the machine, the OS, the compiler and the build type, and the load when the numbers were taken.
- Run before and after alternately (A B B A), at least three rounds, and show every round, not only an average.
- Label estimates as estimates. A number with no run behind it does not go in the table.
- Give the commands and the program, so anyone can run it again.

| Date | Change | What was measured | Before | After | Machine | Page |
|---|---|---|---|---|---|---|
| 2026-12-16 | W3a: run segment writes as runs (PR 295) | `rr_apply_entry`, ns per message, 100 B / 1 KB | 260 / 477 | 254 / 484 (noise) | Mac M5 Pro | [W3a](Bench-W3a-Run-Segment-Writes) |
