# Open Questions

Questions we're actively working through. Add answers as we figure them out, spawn new questions as they emerge.

---

## High-Level Architecture

### What are the actual layers?

We know we need something like:
1. Brand philosophy (highest abstraction)
2. Design policies
3. ??? (intermediate layers?)
4. Resolved output (lowest)

**Question:** How many layers? What does each layer's API look like? What can each layer express that the ones below can't?

**Related:** Do we need explicit IRs like compilers, or can agents reason directly from policy to output?

---

### Is the bottleneck tokens, components, or something else entirely?

We've established tokens are too rigid. But what *should* the agent consume?

**Options:**
- Pre-built component library (agent picks, fills data)
- Component *intent* specs (agent selects rendering strategy)
- Raw constraints (agent generates markup from scratch)
- Hybrid?

**Question:** What's the minimal vocabulary an agent needs to render brand-consistent UI?

---

### How do policies compose?

If you have 50 design policies, how does the agent know which ones apply in a given context? Do they:
- Have explicit precedence rules?
- Get scored like utility AI?
- Form a dependency graph?
- Something else?

**Question:** What's the composition model? How do designers debug when policies conflict?

---

## Authoring Experience

### What does it look like to write a design policy?

Current design systems: designer makes decisions in Figma, exports tokens.

**Question:** What tool does a designer use to author an intent-based system? Is it:
- Natural language? ("High-stakes confirmations should...")
- Structured DSL? (Something JSON-ish?)
- Visual tool? (New Figma plugin?)
- Code? (Designers learn to code policies?)

---

### What does the force-model authoring tool look like?

The force model is the most important audit artifact. If the force weighting for a situation is wrong, everything downstream is wrong. The force model will be argued about, tuned, and versioned more than anything else in the system.

**Question:** What does the tool look like that lets designers:
- Define which forces exist and what they mean for this product
- Weight forces per situation type (e.g., "publishing a change" vs. "updating draft")
- See force activations in production via resolution traces
- Test how force changes would affect pattern selection

This is distinct from pattern authoring — force modeling is a separate, earlier step that feeds into everything else.

**Related:** Is force modeling per-product, per-flow, per-user-segment, or some hybrid?

---

### How do you validate a policy before shipping it?

With traditional design systems, you see the output — the button, the screen. With intent-based systems, you're shipping *rules* that generate output later in contexts you haven't seen.

**Question:** How do designers test policies? Do we need a simulation mode? Example contexts to render against?

---

### What's the learning curve?

Designers currently think in screens and components. Intent-based systems ask them to think in policies and constraints.

**Question:** Is this a fundamentally different skill? Can current designers adopt it, or does it require a new generation trained differently?

---

## Resolution — The Runtime Layer

### Where does resolution happen?

**Options:**
- On the agent (agent calls policy API, resolves locally)
- On the backend (policy service returns resolved UI spec)
- Hybrid (agent gets constraints, resolves within them)

**Question:** What's the performance/flexibility tradeoff? Can agents resolve locally without calling home?

---

### What happens when resolution fails?

**Scenarios:**
- Conflicting policies (can't satisfy both)
- Missing context (agent doesn't have info needed to resolve)
- No valid solution (constraints are unsatisfiable)

**Question:** What's the fallback behavior? Does the system have a "safe mode" output?

---

## Relationship to Existing Tools

### Do we replace Figma, or sit alongside it?

Designers still need to design. Visual tools aren't going away.

**Question:** Where does intent-based thinking enter the workflow? Is Figma the "source of truth" that policies get extracted from, or does policy authoring happen elsewhere?

---

### Can we bridge to existing component libraries?

Most companies have existing design systems — Material UI, Ant Design, custom React components.

**Question:** Can an intent-based system resolve *to* an existing component library, or does it require ground-up new components?

---

### Do current protocols (A2UI, AG-UI, MCP Apps) help or hurt?

They're standardizing declarative GenUI specs. Do we:
- Adopt one and build on it?
- Ignore them and define our own?
- Wait and see which wins?

**Question:** Is early standardization helpful, or does it lock us into the wrong abstraction?

---

## Business / Adoption

### Who's the customer?

**Options:**
- Platforms building agentic experiences (Shopify, Zendesk)
- Design-tool companies (Figma, Supernova)
- Individual designers/devs
- Enterprises with design systems teams

**Question:** Where's the pain most acute? Who has budget to spend on this?

---

### What's the minimum viable version?

We could build:
- Full authoring tool + runtime resolver + agent SDK
- Just the runtime resolver (designers write policies manually)
- Just the conceptual framework (publish the ideas, let others build)

**Question:** What's the smallest thing we can ship that proves the idea works?

---

### How do you sell the problem if most people don't see it yet?

Current design systems work fine for dev-coded UI. The pain only hits when you go agentic.

**Question:** Do we need to wait for agentic UI to get more mainstream, or can we educate the market now?

---

## Research Gaps

### What prior work are we missing?

We've pulled from Kubernetes, SQL, game AI, compilers. What else?

**Candidates:**
- Robotics (motion planning under constraints)
- Architecture (beyond Alexander — computational design?)
- Music theory (beyond jazz — algorithmic composition?)
- Biology (emergent systems, pattern formation)

**Question:** Where else have people solved "declare intent, let system resolve to executable behavior"?

---

### Are there academic groups working on this?

Likely places:
- HCI labs (Stanford, CMU, MIT Media Lab)
- PL theory groups (declarative languages)
- Design schools with computational arms

**Question:** Who's already working on adjacent problems we can learn from or partner with?

---

## Philosophy / Values

### How much control should designers retain?

Spectrum:
- Full control (designers specify everything, agent just fills gaps)
- Principled autonomy (designers set policies, agent makes micro-decisions)
- Full autonomy (agent invents solutions, designer just sets goals)

**Question:** Where on this spectrum do we land? What feels right?

---

### When should the system say no?

If a designer's intent can't be satisfied, should the system:
- Refuse to render (fail loudly)
- Render best-effort (degrade gracefully)
- Ask the designer for clarification (interrupt workflow)

**Question:** What's the right failure mode? Depends on use case?

---

### What does success look like?

In five years, if this works, what changes?

**Possible outcomes:**
- Design systems are authored as policies by default
- Agentic UI is mainstream and uses these patterns
- New role emerges: "design policy engineer"
- Traditional tokens/components are legacy

**Question:** What's the ambitious vision? What does "we won" actually mean?

---

**Instructions:** When you answer a question, move it to `answered-questions.md` with the answer and date. Keep this doc for active unknowns only.
