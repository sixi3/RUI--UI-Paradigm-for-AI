# Constraint-Based Layout

**Type:** Stub — Supporting Concept
**Part of:** [[Reactive UI (RUI)]]
**Lineage:** Sketchpad (1963), Cassowary algorithm, Apple Auto Layout, CSS Grid

## Definition

Specify **relationships** between elements rather than absolute positions. The system solves for a valid configuration.

Example: "This button is 16pt from the trailing edge, vertically centered in its parent" → system calculates actual coordinates at render time, across any screen size.

## In RUI

[[Patterns]] express relationships ("primary action should be more prominent than secondary") rather than absolutes ("primary button is 48px, secondary is 32px"). The resolver fills in concrete values per-context — different devices, different densities, different user accessibility needs.

This is distinct from responsive design, which is also relational but only varies on device dimensions. RUI constraint-based layout varies on user context holistically.

## Status

Stub. Full treatment should cover: what constraint vocabulary looks like for RUI patterns, how the solver works, failure cases when constraints are unsatisfiable.

See: [[Patterns]], [[Resolution]]
