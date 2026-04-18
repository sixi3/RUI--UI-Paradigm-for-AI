# Reconciliation Loop

**Type:** Stub — Supporting Concept
**Part of:** [[Reactive UI (RUI)]]
**Lineage:** Kubernetes controller pattern

## Definition

A control loop that continuously compares **desired state** (intent) with **actual state** (world) and takes action to close the gap. Fundamental to Kubernetes and modern distributed systems.

## In RUI

The agent continuously resolves [[Patterns]] against changing user context. As context shifts, the UI reconciles. The designer's [[Pattern Language]] is the desired state; the current rendering is the actual state.

When a user's context changes mid-session (they switch from desktop to mobile, or their task urgency increases), the reconciliation loop detects the delta and updates the resolution accordingly.

## Status

Stub. Full treatment should cover: reconciliation frequency, what triggers re-resolution, cost of re-rendering vs. cost of stale UI.
