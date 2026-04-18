# Intermediate Representation (IR)

**Type:** Stub — Supporting Concept
**Part of:** [[Reactive UI (RUI)]]
**Lineage:** Compiler theory

## Definition

In compilers, an IR is a layer between high-level source code and low-level machine code. Each IR is more concrete than the one above it. Multiple IRs allow each optimization pass to operate at the appropriate level of abstraction.

Example: Source code → AST → High IR → Low IR → Assembly → Machine code

## In RUI

The [[Pattern Language]] has natural IR layers:

1. Brand philosophy (most abstract)
2. Meta [[Patterns]]
3. Surface patterns
4. Composition patterns
5. Atomic patterns
6. Rendered markup (most concrete)

Each layer is a stable contract. Changes at high layers propagate down. The agent moves top-to-bottom during [[Resolution]], like a compiler moving through IR passes.

## Status

Stub. Full treatment should cover: what each RUI IR layer can express that the ones below cannot, how changes at one layer invalidate caches below it.

See: [[Design System as Compiler]], [[Pattern Language]]
