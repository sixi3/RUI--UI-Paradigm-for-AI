# Research Notes Template

Use this template for each resource you read. Keep notes lightweight — one page max. The goal is synthesis, not transcription.

---

## [Resource Title]

**Type:** Book / Paper / Essay / Video / Tool docs  
**Author:**  
**Date Published:**  
**Date Read:**  
**Link (if applicable):**

---

### One-Sentence Summary

What's the core idea in one sentence?

---

### Why I Read This

What question was I trying to answer? What gap was I filling?

---

### Key Takeaways (3-5 bullets)

-
-
-

---

### Concepts That Connect

Which concepts from `concepts/` does this illuminate? Which open questions from `open-questions.md` does it help answer?

**Tags:** #declarative #constraints #game-ai #compiler #pattern-language

---

### Surprising / Unexpected

What did I learn that I didn't expect going in?

---

### Quotes Worth Keeping

> "Direct quote here with page number or timestamp"

Keep these short. Don't over-quote.

---

### How This Changes My Thinking

Before reading this, I thought X. Now I think Y.

---

### Next Steps

Does this point to something else I should read? Does it suggest a prototype to try?

---

### Overall Value

**1-5 stars:** How valuable was this for the project?  
**Why that rating:**

---

## Example Notes (delete this section after first use)

### Christopher Alexander — *The Timeless Way of Building*

**Type:** Book  
**Author:** Christopher Alexander  
**Date Published:** 1979  
**Date Read:** April 2026  
**Link:** ISBN 978-0195024029

---

### One-Sentence Summary

Patterns are generative rules that produce living structure, not templates to copy.

---

### Why I Read This

Foundation text for understanding pattern languages. Needed to grasp why most pattern-language thinking in software missed the point.

---

### Key Takeaways

- Patterns aren't artifacts, they're *generators* of artifacts
- "Quality without a name" — the goal of generative patterns is coherence that emerges from local rules
- The fatal flaw: people treat pattern catalogs as cookbook recipes rather than grammatical rules
- Aliveness in architecture comes from solving local constraints, not following global templates

---

### Concepts That Connect

**Tags:** #pattern-language #generative #constraints

Directly connects to: design policies as generative rules. A policy isn't "use this component," it's "generate UI that satisfies these qualities."

Helps answer open question: "How do you validate a policy?" Alexander's answer: you look for aliveness in the output, not conformance to spec.

---

### Surprising / Unexpected

The book is as much philosophy as architecture. Alexander is arguing against modernism's "architect as genius dictator" model. Generative patterns are democratic — they distribute decision-making to the moment of creation.

This maps directly to agent-generated UI: you're distributing design decisions to render time.

---

### Quotes Worth Keeping

> "Each pattern describes a problem which occurs over and over again in our environment, and then describes the core of the solution to that problem, in such a way that you can use this solution a million times over, without ever doing it the same way twice." (p. x)

---

### How This Changes My Thinking

Before: Patterns are reusable components.  
After: Patterns are rules that generate appropriate solutions in each context. The catalog (*A Pattern Language*) failed because people missed this distinction.

For design systems: Don't build a better token library. Build rules that generate appropriate tokens/components per context.

---

### Next Steps

Read *A Pattern Language* to see the catalog in action. Then look for where the software pattern-language movement (Gang of Four, etc.) got this right vs. wrong.

---

### Overall Value

**5 stars** — This is the conceptual foundation. Everything else builds on this.
