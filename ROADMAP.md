# MIND-Grammar roadmap

## Lexical compatibility matrix — 2026-12-01

Status: Proposed; implementation and validation pending.

Owned work: a versioned compatibility matrix between the lexical grammar of the specification and the editor scopes of this repository. A column for compiler token exports joins when the compiler has such an export; none exists today. This repository stays a grammar repository: no second authoritative MIND grammar, no semantic front end, no multilingual parser and no executable editor code. The existing TextMate grammar, editor configuration, packaging, snapshots and lexical-spec coverage checks stay.

Acceptance: tests for Unicode, nested comments, malformed and incomplete source, a grammar-version mismatch and snapshot regressions. Each known difference between the compiler and the specification is listed. A deliberately removed keyword scope turns the check red. The release gates of the editor package stay in force.

## Grammar check of new standard-library text — 2026-12-01

Status: Proposed; implementation and validation pending.

Based on recent research. This entry waits for entries of the compiler roadmap. It adds no grammar scope for a form that no released compiler accepts. The entries stand in two sections of the compiler roadmap.

- In the section "Compact layout, scope allocation and checked claims (2026-12-01)":
  - "Packed record log in the standard library (2026-12-01)"
  - "Mark, rewind and in-place growth for arenas (2026-12-01)"
  - "Compiler-checked claims report (2026-12-01)"
- In the section "Deterministic numbers, parallel loops, trap records and library base (2026-12-01)":
  - "Shared leaf modules of the standard library (2026-12-01)"
  - "Claims ladder for checked functions (2026-12-01)"
  - "Documentation examples that compile (2026-12-01)"

Owned work: the corpus check of this repository runs on three groups of text. The first group is each new standard-library module, when the module ships. The second group is the two source marks of the two claims entries. The third group is the documentation blocks that pass the example gate of the compiler. A new snapshot of a module has a pin to the release tag that holds it. The pin stands beside the snapshot. The existing snapshots keep their pinned commit. A source mark gets a scope test of its own. The check fails on an invalid token. It fails on a file that ends inside an unclosed string, comment or attribute. It fails on a corpus path that holds no file. The output shows the number of files and lines that the check read.

Acceptance: the check reports 0 failing files on each new module, on the two marks and on the corpus of passing blocks. A planted invalid token in a scratch copy of one file fails the check (positive control). The count of checked files never falls between two runs on the same pinned corpus. After a grammar change, each existing snapshot stays equal byte for byte. Otherwise a reviewer reads the diff of the snapshot and records it. The release gates of the editor package stay in force.
