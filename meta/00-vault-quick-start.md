# Reactive UI (RUI) — Project Overview

**Status:** Research phase, April 2026
**Codename:** Super-UI (vault name)
**Public concept:** Reactive UI (RUI)

---

## The One-Line Pitch

In current design systems, designers build one spec of the product and all users have to deal with it. With Reactive UI, designers model forces and author a pattern language, and an agent resolves the UI at runtime according to each user.

---

## The Paradigm Shift

GUI was the last paradigm shift — interfaces that responded to *input* rather than batch processing. RUI is the next: interfaces that respond to *the user themselves*, not just their clicks.

| Current (GUI) | Reactive (RUI) |
|--------------|----------------|
| One spec, all users | Resolved per user at runtime |
| Designer enumerates variants | Agent generates appropriate variant |
| UI responds to input | UI responds to the user |
| Tokens + components | Forces + patterns |
| Coherence by manual coordination | Coherence by shared grammar |

---

## The Six Atoms

RUI is built from six concepts. Everything else in the vault is either a lens for understanding them or a question about how to implement them.

| Atom | What it is |
|------|-----------|
| [[Forces]] | Real-world pressures any UI must contend with. Discovered, not invented. Designers model and weight them. |
| [[Patterns]] | Authored rules that resolve specific force combinations in specific contexts. |
| [[Pattern Language]] | The full hierarchy of patterns — the grammar of the system. Gives new UI genetic coherence with existing UI. |
| [[Capabilities]] | The typed, stable verbs the product can perform. Decoupled from how they're presented. |
| [[Intent Graph]] | The topology of user goals and how they transition. Prunes the agent's search space at runtime. |
| [[Resolution]] | The runtime act that combines all of the above into UI for a specific user at a specific moment. |

---

## What This Is Not

- Not tokens-over-API — that's crowded and solves the wrong problem
- Not another Figma-to-code pipeline
- Not a richer token vocabulary — more tokens won't help agents
- Not incremental improvement on Supernova, Specify, or Tokens Studio
- Not fully autonomous — designers author principles, agents execute within them

---

## Why Existing Tools Fail

Design tokens and component libraries solve human-to-human handoff. They compress designer decisions into a vocabulary developers look up and apply. That works for dev-coded UI.

It breaks for agentic UI. Agents don't need a dictionary — they need judgment. When an agent encounters a context the designer never imagined, it can't look up the answer. It needs to reason: "What would the designer decide here, and why?"

Tokens are nouns. Patterns are verbs. RUI replaces the dictionary with a grammar.

---

## Why This Is Possible Now

1. **LLMs can already do force resolution** — when an LLM writes well-structured text, it is doing primitive RUI implicitly. The generative capability exists. What's missing is the scaffolding: explicit force models, authored patterns, stable user models, inspectable resolution.
2. **Generative UI protocols are emerging** — A2UI, AG-UI, MCP Apps all need a design layer above them. RUI is that layer.
3. **Manual variant work is hitting its limit** — accessibility teams are burning out on hand-built modes. The ROI of automating resolution is high and concrete.

---

## The Accessibility Wedge

The most defensible starting point. WCAG policy exists but the resolution layer doesn't — humans are still the resolvers. RUI makes resolution automatic and continuous. No "accessible mode" toggle; every rendering is appropriate to its user.

If it works for accessibility, it generalizes to expertise, context, device, and task.

---

## Current Phase

Reading widely, building mental models, establishing the right abstractions before writing code. Primary sources: Christopher Alexander (generative patterns), Kubernetes (reconciliation loops), game AI (utility-based decision making), compiler theory (intermediate representations).

First prototype target: author three accessibility patterns for colorblindness + reading age. Build a minimal resolver that produces visibly different but principled UI for three user profiles. Prove the paradigm works on one vertical slice before generalizing.

---

## Key Files

| File | Purpose |
|------|---------|
| `concepts/Reactive UI (RUI).md` | Hub node — start here for the knowledge graph |
| `reading-list.md` | What to read next |
| `open-questions.md` | Active unknowns |
| `journal.md` | Progress log |
| `working-thesis/` | Versioned pitch documents |
| `research-notes/` | Per-source reading notes |
| `concepts/` | Knowledge graph — one file per concept |

---

**Last Updated:** April 2026
