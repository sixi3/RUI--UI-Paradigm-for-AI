# Design System as Compiler

**Type:** Supporting Mental Model
**Part of:** [[Reactive UI (RUI)]]

## The Analogy

| Compiler | RUI Design System |
|----------|-------------------|
| Source code | [[Pattern Language]] (designer-authored) |
| Compiler | Agent performing [[Resolution]] |
| Machine code | Rendered UI |
| Optimization passes | Micro-decisions (spacing, color, hierarchy) |
| Build time | Author time (pre-compute common resolutions) |
| Runtime | Per-user render time |

## What This Buys

Designers focus on source (patterns). The compiler (agent) handles translation to specific contexts. Like software engineers who don't write assembly by hand — they write high-level code and trust the compiler to optimize.

Just like a compiler makes hundreds of optimization decisions while preserving program behavior, the RUI agent makes hundreds of micro-decisions while preserving design intent.

## The IR Layer

Compilers use Intermediate Representations (IRs) — layers between source and output, each more concrete than the last. RUI has natural IRs:

1. Brand philosophy (most abstract)
2. Meta [[Patterns]]
3. Surface patterns
4. Composition patterns
5. Atomic patterns
6. Rendered markup (most concrete)

Each layer is a stable contract. Changes at high layers propagate down.

## Relationship to Other Concepts

- [[Pattern Language]] is the source code
- [[Resolution]] is the compilation step
- [[Design Tokens]] are compiler output, not designer input
- [[Declarative Specification]] — designers write declaratively; the compiler handles execution
- [[Intermediate Representation]] — the pattern hierarchy maps to IR layers
