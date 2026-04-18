# Reactive UI (RUI)

**Type:** Project hub
**Status:** Research phase, April 2026

## The One-Line Pitch

In current design systems, designers build one spec of the product and all users have to deal with it. With Reactive UI, designers model forces and author a pattern language, and an agent resolves the UI at runtime according to each user.

## The Paradigm Shift

| Current (GUI) | Reactive (RUI) |
|--------------|----------------|
| One spec, all users | Constraints resolved per user |
| Designer enumerates variants | Agent generates appropriate variant |
| UI responds to input | UI responds to the user |
| Compiled UI (one binary) | Runtime-resolved UI |
| Tokens + components | [[Forces]] + [[Patterns]] |

"GUI" was the last paradigm shift — interfaces that responded to *input* rather than batch processing. RUI is the next: interfaces that respond to *the user themselves*, not just their clicks.

## The Six Atoms

Everything in RUI is built from six concepts, ordered from most fundamental to most composed:

1. [[Forces]] — real-world pressures any UI must contend with; designers model and weight them, not invent them
2. [[Patterns]] — authored rules that resolve specific force combinations
3. [[Pattern Language]] — the full hierarchy of patterns; the grammar of the system
4. [[Capabilities]] — the typed, stable verbs the product can perform
5. [[Intent Graph]] — the topology of user goals and transitions
6. [[Resolution]] — the runtime act that combines all of the above into UI

## How It Works

1. Designers model [[Forces]] and author a [[Pattern Language]]
2. The system holds a model of the user (deferred — see [[open-questions]])
3. An agent performs [[Resolution]] — applying the pattern language against the user model at render time
4. Every user sees an interface tuned to their context, without the designer having explicitly designed for them

## The Accessibility Wedge

The most defensible starting point. Accessibility policy (WCAG) exists but the resolution layer doesn't — humans are still the resolvers. RUI makes resolution automatic and continuous. No "accessible mode" toggle; every rendering is appropriate to its user.

If it works for accessibility, it generalizes to expertise, context, device, and task.

## Locked Policy Mode

RUI is adaptive by default, but some contexts require predictability as a regulatory or compliance requirement — financial transactions, healthcare data, legal agreements, enterprise audit trails.

For these flows, RUI supports a **locked policy mode**: the designer flags specific patterns or flows as locked, which freezes the [[Resolution]] output to a deterministic, reviewable result. The agent still resolves (no hand-coding), but the output is fixed and reproducible.

This is not a retreat from RUI's adaptive philosophy. It acknowledges that adaptivity and auditability are not mutually exclusive — they apply to different flows within the same product. A trading terminal might have adaptive dashboards and locked order-confirmation flows, both using the same pattern language.

## Why Now

1. **Agentic systems are real** — LLMs can reason about context and resolve constraints
2. **Generative UI protocols are emerging** — A2UI, AG-UI, MCP Apps all need a design layer; RUI is that layer
3. **Manual variant work is hitting its limit** — accessibility teams are burning out on hand-built modes

## The Text Analogy

LLMs already do primitive RUI for text. When an LLM writes a well-structured document, it resolves [[Forces]] implicitly — balancing cognitive load, thoroughness, scannability. RUI is the infrastructure that makes this explicit, controllable, and applicable to UI.

See: [[working-thesis/02-working-thesis-17-04]]

## Supporting Concepts (Borrowed From Other Fields)

- [[Declarative Specification]] — SQL, Kubernetes, Terraform
- [[Reconciliation Loop]] — Kubernetes controller pattern
- [[Constraint-Based Layout]] — Cassowary, Auto Layout, CSS Grid
- [[Utility-Based AI]] — game AI, NPC behavior scoring
- [[GOAP]] — Goal-Oriented Action Planning, F.E.A.R.
- [[Intermediate Representation]] — compiler theory
- [[Genetic Power of Language]] — Alexander
- [[Design System as Compiler]] — pattern language as source, agent as compiler

## Supporting Concepts (Early Drafts)

The following supporting concepts now have first-pass docs, but most are still early drafts and need deeper formalization:

- [[Context]] — everything the agent knows about the current situation
- [[Declarative Specification]] — describe what, not how
- [[Reconciliation Loop]] — Kubernetes-style desired vs. actual state
- [[Constraint-Based Layout]] — relational not absolute specification
- [[Utility-Based AI]] — scored decisions over hard branches
- [[GOAP]] — goal-oriented action planning from game AI
- [[Intermediate Representation]] — compiler IR layers

## Source Material

- [[The Timeless Way of Building]] — Alexander; foundational philosophy of forces, patterns, and genetic power
- `concepts/` — full working definitions of all atoms and supporting concepts
- [[working-thesis/02-working-thesis-17-04]] — current pitch and argument
- [[open-questions]] — active unknowns
- [[07-my-thoughts]] — Anand's reflections on Alexander and early RUI thinking
