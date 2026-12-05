# MIND-Grammar roadmap

## Deterministic parser interoperability — 2026-12-01

Status: Proposed; implementation and validation pending. Preserve the existing TextMate grammar, editor configuration, packaging, snapshots and lexical-spec coverage checks. Add a versioned compatibility matrix between canonical MIND lexical grammar, compiler token/AST exports, editor scopes and optional standalone source-language syntax tools. Do not introduce a second authoritative MIND grammar, semantic frontend, or multilingual parser in this editor repository. Where useful, provide opt-in editor adapters for stable byte-span diagnostics and syntax queries, without mandatory runtime, model or private service dependencies. Test Unicode and byte/character offset conversion, nested comments, malformed and incomplete source, incremental editing, grammar-version mismatch and snapshot regressions; preserve existing compiler/spec differences explicitly. Release only after existing editor compatibility and packaging gates.

## Editor adapters on structured diagnostic spans — 2026-12-01

Status: Proposed; implementation and validation pending.

Based on recent research. This entry makes the opt-in adapters of the section "Deterministic parser interoperability — 2026-12-01" concrete. It waits for one entry of the compiler roadmap. The entry has the title "Trap site records and structured diagnostics (2026-12-01)". It stands in the section "Deterministic numbers, parallel loops, trap records and library base (2026-12-01)". The entry gives each diagnostic as structured data with a code, a span, a reason class and one fix hint.

Owned work: an optional adapter reads the structured diagnostic of the compiler. It converts each byte span to the range that the editor uses. It then shows the diagnostic. The adapter defines no span format of its own. It does not parse the text form of a diagnostic. It needs no mandatory runtime, no model and no private service. The TextMate grammar, the editor configuration and the packaging do not change. This repository stays an editor repository. It holds no second authoritative grammar and no semantic front end. MIND syntax and meaning stay with the compiler and the specification. A diagnostic with a format version that the adapter does not know shows as unsupported. The adapter never guesses its content.

Acceptance: a fixture set holds one diagnostic for each reason class, taken from the compiler. The converted range equals the expected range for each fixture. Fixtures cover multi-byte characters, a span at the end of a line, a span at the end of the file, nested comments and incomplete source. A planted span that splits one multi-byte character gets a refusal (positive control). A planted diagnostic with a wrong format version shows as unsupported. The existing unit, snapshot and corpus checks pass with the adapter present and with the adapter absent. The adapter is opt-in and off by default.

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


## Machine-native program synthesis and verified evolution (2026-12-05)

Status: proposed / NOT_RUN. Research intake; no implementation or release claim.

Own generated grammar artifacts and syntax conformance for restricted profiles and structured program generation: versioned syntax, deterministic generation, grammar ambiguity/negative tests, source-span fidelity and compatibility with compiler-owned semantics. No duplicate semantic checker or independent language fork; preserve current grammar tooling.

Worker: inspect HEAD, reconcile existing work, record ADOPT / MERGE / DEFER / REJECT with rationale and prerequisites; preserve active priorities and existing approval gates. Eligible native work Pure MIND; independently verify before promotion. No training, spend, deployment or publication authorized.
