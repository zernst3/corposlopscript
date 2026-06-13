# CorpoSlopScript

A satirical programming language whose entire vocabulary is corporate-speak, specified to a real engineering bar.

```
assuming revenue > TARGET {
    the takeaway is on track
} pivot {
    escalate "missed projections"
}
```

That is an `if/else` that returns a boolean or throws. It also reads like a status meeting.

## The idea

Every keyword maps a corporate phrase onto the construct whose real meaning it matches. A function is an `action item`. A variable is a `deliverable`. A constant is `low-hanging fruit`. Inheritance is `reports to` (or `supervises`, depending on which way the org chart reads). A switch is `tradeoffs`, and its default branch is `worst case`. `true` and `false` are `on track` and `a learning`, because corporate culture calls a failure "a learning."

The joke is the skin. The point is the substance: a real tree-walking interpreter (lexer, parser, evaluator, REPL), dynamically typed with runtime-checked declarations, classes with single inheritance, an async-lite scheduler, and a satirical linter named `optics` whose severity levels are performance-review ratings (Meets Expectations, Needs Improvement, Performance Improvement Plan).

## Status

This repository is the Phase 0 artifact: the full language specification plus a worked example suite, written before a line of interpreter code. The spec is the build contract; implementation is pending.

- [`SPEC.md`](SPEC.md) is the complete spec: type system, grammar (EBNF), evaluation semantics, the golden-test plan, crate layout, build phases, and the `optics` linter.
- [`examples/`](examples) holds working programs with their exact expected output, including the flagship `review_cycle.corp`, a Q4 performance review that decides who lands on a Performance Improvement Plan.

## Why it exists

It is a proof artifact. The thesis: a language can be given a genuine point of view and built to a production bar (clippy-pedantic-clean, `unsafe` forbidden, fully tested) in roughly a day, through AI orchestration under a strict governance bar. Satire for reach, rigor underneath. The spec is deliberately honest about its own scope, a tree-walking interpreter rather than a bytecode VM or a static type system, because the claim only counts if it stays true.
