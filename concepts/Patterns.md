# Patterns

**Type:** Core Atom
**Part of:** [[Reactive UI (RUI)]]
**Depends on:** [[Forces]]

## Definition

A pattern is an authored rule that encodes how to resolve a specific combination of [[Forces]] in a specific context. Patterns are the primary authoring artifact for designers in RUI.

## Structure (Three-Part Rule)

1. **Context** — when does this apply?
2. **Forces** — what pressures are in play?
3. **Resolution** — what response reliably resolves these forces?

## Example

```
PATTERN: Stakes-Proportional Confirmation

CONTEXT: User is about to take an irreversible action.

FORCES:
- Urgency (user wants to proceed quickly)
- Reversibility (action is costly to undo)
- Attention (user may be distracted)
- Friction fatigue (repeated confirmations get dismissed)

RESOLUTION: Introduce friction proportional to stakes.
Trivial → no confirmation
Moderate → subtle inline prompt  
Severe → explicit acknowledgment (type the name, wait 3 seconds)
```

## Key Properties

- **Rules, not components.** "Confirmation modal" is a component. "Stakes-proportional confirmation" is a pattern. Same pattern, different implementations.
- **Multi-output.** One pattern generates many possible UIs depending on context. This is the generative property.
- **Patterns reference patterns.** This is how [[Pattern Language]] forms.
- **Patterns encode judgment**, not decisions. The reasoning behind a decision, not the decision itself.

## What Patterns Are NOT

- Syntax (structural rules)
- Specifications (finished output)
- Components (reusable building blocks)
- Tokens (resolved values)

## Relationship to Other Atoms

- Resolve [[Forces]] — this is their purpose
- Organized into [[Pattern Language]] — a hierarchy from meta to atomic
- Used during [[Resolution]] — the agent selects and applies patterns largest-to-smallest
- Applied to [[Capabilities]] — patterns determine how capabilities are surfaced

## Relationship to Alexander

Alexander defined a pattern as "a field of relationships that resolves a system of conflicting forces." His insight: patterns are **generative**, not prescriptive. A pattern doesn't say what to build — it says what conditions a good solution must satisfy. Infinite valid solutions can satisfy the same pattern.

See: [[The Timeless Way of Building]]

## Authorship Levels

1. **Universal patterns** — from HCI research, apply to all software
2. **Domain patterns** — apply to a class of software (finance, productivity, social)
3. **Product patterns** — specific to this product's voice and users

Designers primarily author level 3. The agent composes all three at [[Resolution]] time.
