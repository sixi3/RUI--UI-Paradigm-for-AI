# Declarative Specification

**Type:** Stub — Supporting Concept
**Part of:** [[Reactive UI (RUI)]]

## Definition

Describe *what* you want, not *how* to achieve it. The system figures out execution.

## Examples

- SQL: "Give me customers who spent over $1000 last month" — not "loop through rows, join tables, filter, aggregate"
- Kubernetes: "I want 3 replicas of this pod" — not "start this container, restart if it dies"
- Terraform: "I want this infrastructure state" — not "run these API calls in this order"

## In RUI

[[Patterns]] are declarative ("resolve stakes-proportional confirmation"). [[Resolution]] is the imperative work the agent does. The designer writes declaratively; the agent handles execution.

## Status

Stub. Full treatment should cover: what makes a good declarative spec, failure modes of over-specification, relationship to [[Constraint-Based Layout]].
