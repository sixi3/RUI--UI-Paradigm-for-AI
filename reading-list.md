# Reading List

Organized by what each resource teaches, not by medium. Check items as you read them, add one-line takeaways.

## Foundations — Mental Model Shift

- [x] **Christopher Alexander — *The Timeless Way of Building* (1979)**  
  Why: Theory of generative patterns vs. catalog patterns. Read before *A Pattern Language*.

- [x] **Christopher Alexander — *A Pattern Language* (1977)**  
  Why: The catalog. Patterns are rules that generate coherent outcomes, not templates to copy.

- [ ] **Bret Victor — "Magic Ink" (2006)**  
  Why: UI as information software that infers intent from context.  
  Link: worrydream.com/MagicInk

- [ ] **Bret Victor — "Learnable Programming" (2012)**  
  Why: Recalibrates thinking on specification vs. behavior.  
  Link: worrydream.com/LearnableProgramming

- [ ] **Don Norman — *The Design of Everyday Things*, chapters on affordances**  
  Why: Affordances are proto-policies.

- [ ] **Horst Rittel — "Dilemmas in a General Theory of Planning" (1973)**  
  Why: Wicked problems can't be solved by specification, only negotiation. Intent-based systems negotiate with reality at render time.

## Declarative Systems — Architectural Patterns

- [ ] **Martin Kleppmann — *Designing Data-Intensive Applications***  
  Why: Best text on declarative vs. imperative, eventual consistency, reconciliation. Chapters 2, 3, 10 essential.

- [ ] **Kubernetes docs — "Controllers" and "Custom Resources"**  
  Why: Reconciliation-loop pattern is the core architectural idea.  
  Link: kubernetes.io/docs/concepts

- [ ] **Google — "Borg, Omega, and Kubernetes" (2016)**  
  Why: Retrospective on how declarative cluster management evolved.

- [ ] **Terraform docs — Plan/Apply model**  
  Why: "Show the plan before executing" pattern for agentic UX.

- [ ] **E.F. Codd — "A Relational Model of Data" (1970)**  
  Why: The original "describe what you want, not how to get it" paper.

- [ ] **Chamberlin & Boyce — SEQUEL paper (1974)**  
  Why: SQL as realized declarative system.

- [ ] **React docs — "Thinking in React"**  
  Why: Declarative rendering pattern. Describe what UI *is* given state, not what it should *do*.  
  Link: react.dev/learn/thinking-in-react

## Constraint Systems and Relational Layout

- [ ] **Ivan Sutherland — *Sketchpad* thesis (1963)**  
  Why: Big Bang of interactive constraint systems. Watch the demo video first.  
  Link: YouTube — "The Mother of All Demos" lineage

- [ ] **Greg Badros — Cassowary papers**  
  Why: How soft constraints with priorities get resolved (Auto Layout's engine).

- [ ] **CSS Grid and Container Queries specs**  
  Why: Closest current UI to genuinely context-aware rendering.

- [ ] **Una Kravets & Miriam Suzanne — writing on container queries**  
  Why: Practical application of context-aware layout.

## Game AI — Richest Unexpected Mine

- [ ] **Jeff Orkin — "Three States and a Plan: The A.I. of F.E.A.R." (2006)**  
  Why: GOAP paper that changed game AI. 30-minute read.

- [ ] **Dave Mark — *Behavioral Mathematics for Game AI* (2009)**  
  Why: Practitioner's bible on utility-based AI. Every chapter maps to "agent making design decisions under constraints."

- [ ] **Ian Millington — *AI for Games* (3rd edition, 2019)**  
  Why: Textbook-level coverage of behavior trees, GOAP, utility systems. Reference, not front-to-back.

- [ ] **Bobby Anguelov — "AI Architecture Tours" blog**  
  Why: Real-world messy version of textbook patterns in AAA games.

## Agentic UI — Current Protocol Fight

- [ ] **Google — A2UI announcement and spec (Dec 2025)**  
  Why: Declarative agent-generated UI spec. Check both announcement and GitHub repo.  
  Link: developers.googleblog.com/introducing-a2ui

- [ ] **CopilotKit — AG-UI protocol docs**  
  Why: Commercial alternative to A2UI. Useful for seeing the design space.  
  Link: copilotkit.ai

- [ ] **Anthropic — MCP specification, MCP Apps extension**  
  Why: Protocol you'll probably need to speak eventually.  
  Link: modelcontextprotocol.io

- [ ] **Matt Ström-Awn — "A Design API in Practice" (2020)**  
  Why: Real working example of tokens-as-runtime-API. Small scale, limitations visible.  
  Link: mattstromawn.com

- [ ] **Nathan Curtis — EightShapes Medium archive**  
  Why: Design systems at the "policies and decisions" layer. Search for "decisions," "principles," "subatomic."

## Adjacent Fields Worth Raiding

- [ ] **Karen McGrane — *Content Strategy for Mobile* (2012)**  
  Why: "Content shouldn't know where it's going" chapter. Substitute "UI" for "content."

- [ ] **Bruce Schneier — *Beyond Fear***  
  Why: Writing policies that survive adversarial and unforeseen contexts.

- [ ] **Lawrence Lessig — *Code and Other Laws of Cyberspace***  
  Why: "Code as law" frame for policies systems execute autonomously.

- [ ] **Any intro to linguistic pragmatics — Grice's cooperative principle**  
  Why: Agentic UI is a communication act. Philosophy of language has thought harder about "intent, context, resolution" than design has.

## People to Follow (Not One-Time Reads)

- Jared Spool
- Julie Zhuo  
- Ryan Singer (Shape Up)
- Matt Webb (Interconnected blog)
- Maggie Appleton (writing on agents)
- Geoffrey Litt (Ink & Switch — malleable software, potluck)

**Special note on Litt:** His research program circles the same territory from different angle. Read "malleable software" and "potluck" essays.

---

**Reading Strategy:**  
Don't go linear. Pick 2-3 from different categories, read in parallel, let them cross-pollinate. Add one-paragraph takeaways to each item as you finish.
