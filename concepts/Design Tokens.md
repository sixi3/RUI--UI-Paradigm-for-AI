# Design Tokens

**Type:** Existing Paradigm (what RUI replaces)
**Examples:** Supernova, Specify, Tokens Studio

## Definition

Design tokens are named, stored design decisions — color values, spacing scales, typography sizes — intended to create a shared vocabulary between designers and developers.

## What They Solve

Tokens solve **human-to-human handoff**: compressing designer decisions into a vocabulary that developers look up and apply. They work well for dev-coded UI.

## Why They Break for Agentic UI

Agents don't need a dictionary. They need judgment. When an agent encounters a context the designer never imagined, it can't look up the answer in a token library. It needs to reason: "What would the designer decide here?"

Tokens assume decisions are already made. Agents need to make new decisions.

## The Brittleness Problem

Tokens have no [[Genetic Power of Language|genetic power]]:
- You can only assemble pre-made shapes
- New UI must be explicitly designed to match existing UI
- Coherence is manual work

A [[Pattern Language]] generates new UI coherently. Tokens cannot.

## Why Existing Tools Miss the Point

Tools like Supernova, Specify, and Tokens Studio are solving for richer token vocabularies and better handoff pipelines. They're doubling down on the old model. More tokens won't help agents. The abstraction itself is wrong.

## The Right Framing

Tokens are **nouns** — "what color is primary?"
[[Patterns]] are **verbs** — "what should primary feel like in this context, and why?"

The shift from tokens to patterns is the shift from a dictionary to a grammar.

## Relationship to RUI

In [[Reactive UI (RUI)]], tokens don't disappear entirely — they become **compiler output**, not designer input. The designer authors [[Patterns]]; the agent performs [[Resolution]]; tokens are the resolved values that come out the bottom of the process.

See: [[Design System as Compiler]], [[Reactive UI (RUI)]]
