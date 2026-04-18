# Utility-Based AI

**Type:** Stub — Supporting Concept
**Part of:** [[Reactive UI (RUI)]]
**Lineage:** Game AI for NPC behavior

## Definition

Every possible action gets a score based on context. The agent picks the highest scorer. No hard-coded branching.

## In RUI

When multiple [[Patterns]] at the same scale could apply, the agent scores each against the current [[Forces]] weighting. The highest-scoring pattern wins. This is how [[Pattern Language]] applies utility scoring *within* each layer — while still maintaining strict largest-to-smallest ordering *across* layers.

## Status

Stub. Full treatment should cover: how scores are computed, how force weights feed scoring, how designers inspect or tune scores.

See: [[Pattern Language]], [[Resolution]]
