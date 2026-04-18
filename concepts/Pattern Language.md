#  Pattern Language

**Type:** Core Atom
**Part of:** [[Reactive UI (RUI)]]
**Depends on:** [[Patterns]], [[Forces]]

## Definition

A pattern language is the full set of [[Patterns]] available to a system, organized hierarchically from largest-scale to smallest-scale, interconnected by references. It is the grammar of a RUI system — not just a list of patterns but a structured generative system.

## Why It's Distinct From Individual Patterns

A single pattern resolves one situation. A pattern language produces **coherent whole systems** because its patterns work together. The language is what gives new UI grown from it automatic coherence with existing UI.

## Hierarchy (Largest to Smallest)

In RUI, patterns are organized in four scales — mirroring Alexander's region → town → building → construction:

| Scale                    | Governs                   | Example                                     |
| ------------------------ | ------------------------- | ------------------------------------------- |
| **Meta patterns**        | Whole product shape       | "Task-Oriented Over Feature-Oriented"       |
| **Surface patterns**     | Areas of the product      | "Information Hierarchy by Current Goal"     |
| **Composition patterns** | Elements within a surface | "Related Actions Cluster"                   |
| **Atomic patterns**      | Smallest-grain decisions  | "Destructive Color for Destructive Actions" |

## Ordering and Scoring: How They Work Together

Two principles govern how the agent applies the pattern language during [[Resolution]]. These are not in conflict — they operate at different levels:

**Strict ordering across layers (largest-to-smallest):**
An agent cannot decide button color before deciding the page's purpose. Meta patterns are resolved before surface patterns, surface before composition, composition before atomic. This ordering is not negotiable — violating it produces incoherence, because small decisions presuppose large ones.

**Utility scoring within each layer:**
When multiple patterns at the *same* scale could apply, the agent scores them against the active [[Forces]] and selects the best-fit. For example, two surface patterns might both be valid candidates for a dashboard — the agent scores each against the current force weighting (urgency, user expertise, task type) and picks the higher scorer.

The result: strict sequence across layers, principled selection within them. Both properties hold simultaneously.

## Three Authorship Levels

1. **Universal** — HCI research; apply to all software
2. **Domain** — apply to a class of software (finance, productivity, social)
3. **Product** — specific to this product's voice, users, brand ← *designer's core work*

The agent composes all three during [[Resolution]]. When patterns from different levels conflict, product-level patterns take precedence over domain, domain over universal — unless the universal pattern is safety- or accessibility-critical, in which case it cannot be overridden.

## Genetic Power

The most important property of a pattern language: it is **generative**, not prescriptive.

Three properties of genetic power:
1. **Coherent extension** — new UI grown from the language fits existing UI automatically
2. **Repair and adaptation** — when the language evolves, the whole system can regenerate consistently
3. **Emergence at scale** — many independent acts produce coherent wholes when they share a grammar

This is why [[Design Tokens]] feel brittle: they have no genetic power. You can only assemble existing shapes from tokens. A pattern language generates new UI coherently, without anyone having designed it beforehand.

See: [[Genetic Power of Language]]

## Relationship to Alexander

Alexander's 253 patterns in *A Pattern Language* form a complete language for architecture — ordered from regions (largest) to construction details (smallest), with each pattern explicitly referencing the patterns above and below it. The language has genetic power: villages built by different people using the same language share a recognizable character without central coordination.

See: [[The Timeless Way of Building]]

## Relationship to Other Atoms

- Made of [[Patterns]]
- Used by [[Resolution]] — agent applies language largest-to-smallest, scoring within each layer
- Surfaces [[Capabilities]] — the language determines how operations are presented
- Informed by [[Intent Graph]] — common intents shape which patterns are prioritized
- Analogous to [[Design System as Compiler]] — the language is the source code
