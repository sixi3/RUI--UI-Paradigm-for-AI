# Working Thesis

This is your evolving argument. Rewrite it as you read and think. The final version becomes your framing when you pitch or publish this work.

---

## Current Version (April 2026)

### The Problem

Design systems were built for a world where humans execute designs. They compress designer intent into tokens and components — a finite vocabulary that developers look up and apply. This works for dev-coded UI.

It breaks for agent-generated UI.

Agents don't need a dictionary. They need judgment. When an agent encounters a context the designer never imagined, it can't look up the answer in a token library. It needs to reason: "What should this feel like? What decisions would the designer make here?"

Current design-system tools (Supernova, Specify, Tokens Studio) are doubling down on the old model — richer token vocabularies, better handoff pipelines. They're solving the wrong problem. More tokens won't help. The abstraction itself is mismatched.

### The Insight

Multiple mature fields have solved "declare intent, let system resolve execution at runtime":
- Kubernetes declares desired cluster state, reconciliation loops make it real
- SQL describes what data you want, query planner figures out how to get it  
- Game AI uses utility functions and GOAP to make context-aware decisions
- Compilers turn high-level code into machine instructions through intermediate representations

These all separate *specification* (what you want) from *execution* (how to achieve it). The specification is stable. Execution adapts to context.

Design systems should work the same way.

### The Solution

An **intent-based design system** where:

1. **Designers author design policies** — rules that encode *why* decisions are made, not *what* was decided. Example: "High-stakes confirmations in financial contexts maximize visual weight and introduce friction before confirm."

2. **Agents resolve policies at render time** — given the actual context (user state, task stakes, platform, brand), the agent makes appropriate design decisions. The same policy produces different UI in different contexts.

3. **The system optimizes under constraints** — like a compiler or constraint solver. The agent makes thousands of micro-decisions (spacing, color, component choice) as long as the designer's intent is preserved.

This isn't a richer token system. It's a different primitive: **design as policy, not artifact**.

### What Changes

**For designers:**  
You're no longer drawing every screen. You're tuning the system that generates them. Your artifact isn't a Figma file — it's a set of generative rules. This is closer to being a game designer (tuning AI behavior) than a graphic designer (producing fixed assets).

**For agents:**  
UI generation stops being "pick from component library." It becomes "resolve policy against context." Agents that do this well produce better, more contextually appropriate UI than fixed component catalogs ever could.

**For the ecosystem:**  
- Declarative GenUI specs (A2UI, AG-UI) become the transport layer
- Design policies become the resolution layer above them
- Traditional tokens/components still exist, but as compiler output, not designer input

### Why This Matters Now

Agentic UI is emerging everywhere — Cursor, Linear, Claude Code, embedded agents in products. Every one of them hits the same wall: "How do we make this *feel* on-brand when the agent is generating novel UI?"

Current answer: constrain the agent to a fixed component set. This works but limits what agents can do. The agent can only operate in pre-mapped territory.

Intent-based design lets agents explore. Give them principles, not prescriptions. They generate UI that's on-brand in contexts you never anticipated.

### What We're Risking

This could fail in a few ways:

1. **Too abstract.** Designers can't think in policies, or the policies are too ambiguous to be useful.
2. **Too hard to validate.** You can't see the output before you ship the rules, so bugs hide until runtime.
3. **Timing wrong.** Agentic UI doesn't get mainstream enough fast enough to create market demand.
4. **Standardization locks us out.** A2UI or AG-UI wins and bakes in the old model before we can prove the new one.

Worth the risk because: if this works, it becomes the foundation layer for all agentic UI. Every agent generating interface needs this. It's infrastructure.

### Evidence We're On the Right Track

- The protocol fight (A2UI, AG-UI, MCP Apps) proves the space is live and nobody has the right answer yet
- Game AI solved this problem decades ago for NPC behavior; the patterns transfer
- Kubernetes reconciliation loops are now default architecture for distributed systems; same principle applies here
- Every designer/founder building agentic products is hitting this problem and has no good answer

### What's Missing

We don't have:
- An authoring tool for design policies (what's the designer's UI?)
- A proof that policies can be validated without rendering them in every context
- Evidence that designers can/will adopt policy-based thinking
- A working prototype (just theory so far)

### The Next Milestone

Pick one concept from the reading list (probably GOAP or reconciliation loops), build the dumbest possible prototype — an agent that resolves one design policy in two different contexts and produces visibly different but coherent UI. Prove it's possible before we design the full system.

---

**Status:** Draft. Rewrite freely. This crystallizes as we go.  
**Last Updated:** April 2026
