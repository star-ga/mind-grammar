# MIND-Grammar roadmap

## Deterministic parser interoperability — 2026-12-01

Status: BACKLOG / NOT_RUN. Preserve the existing TextMate grammar, editor configuration, packaging, snapshots and lexical-spec coverage checks. Add a versioned compatibility matrix between canonical MIND lexical grammar, compiler token/AST exports, editor scopes and optional standalone source-language syntax tools. Do not introduce a second authoritative MIND grammar, semantic frontend, or multilingual parser in this editor repository. Where useful, provide opt-in editor adapters for stable byte-span diagnostics and syntax queries, without mandatory runtime, model or private service dependencies. Test Unicode and byte/character offset conversion, nested comments, malformed and incomplete source, incremental editing, grammar-version mismatch and snapshot regressions; preserve existing compiler/spec differences explicitly. Release only after existing editor compatibility and packaging gates.

Local CLI: inspect HEAD, reconcile existing work, implement/test earliest eligible owned tasks, debug, record commands, pinned fixture/toolchain hashes and actual results, commit. NOT_RUN alone is not a blocker; record precise dependency/owner/unblock conditions and continue independent work. No implementation or release launched by this documentation commit.
