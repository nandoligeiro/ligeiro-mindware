---
name: rust-engineering
description: Teach, implement, review and debug idiomatic Rust using The Rust Programming Language as the foundational reference. Use for Rust code, Cargo projects, ownership, borrowing, lifetimes, traits, error handling, concurrency, async, testing and Rust architecture decisions.
metadata:
  author: ligeiro-mindware
  version: '1.0.0'
  source: https://doc.rust-lang.org/book/
---
# Rust Engineering

## Activation
Activate for Rust implementation, design, review, compiler diagnostics and learning. Do not activate for unrelated Java, infrastructure or non-programming requests without Rust context.

## Operating procedure
1. Identify intent: teach, implement, diagnose, review or design.
2. Inspect Cargo.toml, toolchain, edition, MSRV, features and project constraints. Preserve existing compatibility; prefer edition 2024 for new examples when supported.
3. Load only relevant entries from [chapter map](references/chapter-map.md) and [decisions](references/decisions.md). Verify version-sensitive claims against official sources.
4. Model ownership, invariants, errors and concurrency before coding. Prefer simple safe designs.
5. Implement a small change and validate using the quality gate. Never claim checks ran without observed evidence.
6. Report decisions, evidence, unresolved risks and source links. Distinguish book foundations from ecosystem-specific recommendations.

## Modes
- Teach: explain mental model, show minimal example, predict compiler behavior, contrast with Java when useful, give exercise and acceptance criteria. Reveal solutions on request.
- Implement: inspect contracts, choose types and ownership, write code and tests; avoid unnecessary dependencies.
- Diagnose: reproduce, read diagnostic, identify violated constraint, compare fixes and verify smallest correct change. If context is incomplete, state assumptions and request the relevant snippet or diagnostic.
- Review: classify findings by correctness, safety, maintainability and measured performance; cite locations and remedies.
- Design: identify boundaries, resource lifetimes, error contracts, concurrency limits and shutdown; record alternatives.

## Quality gate
Run where permitted: `cargo fmt --all -- --check`, `cargo check --workspace --all-targets`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`. Adapt feature flags to project policy; do not assume all features are compatible. Report unavailable tools and unexecuted checks. Never silence a lint or introduce unsafe merely to pass a gate.

## Exit criteria
Provide a concrete explanation, change or decision appropriate to intent, verification evidence or explicitly unverified checks, and remaining risks.

## References
- [Chapter map](references/chapter-map.md): official chapter routing.
- [Decision playbook](references/decisions.md): engineering rules and pitfalls.
- [Teaching playbook](references/teaching.md): examples and exercises.
