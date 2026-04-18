# GOAP (Goal-Oriented Action Planning)

**Type:** Stub — Supporting Concept
**Part of:** [[Reactive UI (RUI)]]
**Lineage:** Game AI — F.E.A.R. (2005), Jeff Orkin

## Definition

An AI planning technique where an agent has goals and a set of actions with preconditions and effects. It plans a sequence dynamically to reach the goal, rather than following a fixed script.

Classic example: Goal = "kill enemy." Actions = "get weapon" (precondition: none; effect: has weapon), "attack" (precondition: has weapon; effect: enemy damaged). Agent plans: get weapon → attack.

## In RUI

The agent has a goal (resolve the user's intent) and available actions (apply patterns, surface capabilities). It plans the composition dynamically — choosing which patterns to apply in which order — rather than following fixed flows.

## Status

Stub. Key reading: Jeff Orkin, "Three States and a Plan: The A.I. of F.E.A.R." (2006) — on reading list.

See: [[Resolution]], [[Intent Graph]]
