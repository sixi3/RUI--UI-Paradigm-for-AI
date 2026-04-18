# Working Thesis — Reactive UI (RUI)

This is your evolving argument. Rewrite it as you read and think. The final version becomes your framing when you pitch or publish this work.

---

## Current Version (April 2026)

### The One-Line Pitch

**In current design systems, designers build one spec of the product and all users have to deal with it. With Reactive UI, designers define constraints and an agent adapts the UI at runtime according to each user.**

### The Problem

The current model of UI is fundamentally one-to-many: one designed interface, many users forced to conform to it. Every user — regardless of ability, expertise, context, or need — navigates the same screens.

We've papered over this with accessibility modes, responsive breakpoints, dark/light themes, and user preferences. But these are discrete buckets designers had to imagine in advance. Users who don't fit the buckets are left out. Users at the intersection of multiple buckets (colorblind _and_ elderly, expert _and_ motion-sensitive, dyslexic _and_ on mobile) get designs built for none of them.

The root constraint is that the designer has to enumerate every variant upfront. This doesn't scale.

### The Shift

Reactive UI (RUI) inverts the authorship model:

- Designer authors **constraints and principles**, not finished screens
- An **agent resolves** those constraints against each user's specific context at render time
- Every user sees an interface tuned to their state, without the designer having explicitly designed for them

This is the move from **compiled UI** (one binary for all users) to **runtime-resolved UI** (a new interface synthesized per user).

### The Name

**Reactive UI (RUI)** — a deliberate nod to "reactive programming" in the software world, where systems respond to changing state rather than executing fixed procedures. RUI applies the same principle to interface design: the UI reacts to each user, not to a static specification.

"GUI" was the last paradigm shift — interfaces that responded to _input_ rather than batch processing. RUI is the next: interfaces that respond to _the user themselves_, not just their clicks.

### How It Works

At a high level:

1. **Designers define constraints.** These are rules and principles, not pixel-perfect designs. Example: "Information hierarchy should prioritize the user's current goal. Cognitive load should be minimized for users with reduced working memory. Color should be secondary to structure for information signaling."
    
2. **The system holds a model of the user.** What that model contains — we're deliberately deferring this. It could include accessibility needs, expertise level, device context, historical behavior, stated preferences, inferred goals. The model is dynamic.
    
3. **An agent resolves constraints against the user model at render time.** It makes decisions: what to show, what to hide, what order, what emphasis, what interaction pattern. It isn't picking from pre-designed variants — it's generating the appropriate interface from principles.
    
4. **The output is an interface that reacts to this specific user.** No two users necessarily see the same thing. The variation isn't ad hoc — it's principled, because it derives from designer-defined constraints applied to user context.
    

### What This Enables

- **Accessibility becomes continuous, not discrete.** No more "accessible mode" as a toggle. Every rendering is accessible to whoever is using it.
- **Personalization without pre-designed variants.** The UI adapts to users the designer never specifically considered.
- **Designers focus on principles, not permutations.** Less variant work, more core thinking about what the design is actually trying to achieve.
- **Agentic UI gets a coherent design layer.** Agents generating interfaces have something principled to resolve against, not just a token library.

### What "According to the User" Means — Deferred

We're not yet defining what the user model contains or how the agent evaluates it. That's the next hard problem. For now, the paradigm stands independent of the implementation details.

Candidate dimensions to explore:

- Accessibility needs (vision, motor, cognitive)
- Expertise / familiarity with the product
- Device, input modality, network
- Current goal or task
- Emotional or cognitive state
- Stated preferences
- Inferred behavior patterns

Which of these matter, how they're gathered, and how conflicts between them get resolved — all open questions. Worth treating carefully because this is where privacy, consent, and autonomy concerns live.

### Why This Matters Now

Three forces make RUI viable now when it wasn't five years ago:

1. **Agentic systems are real.** LLMs can reason about context and resolve constraints in ways earlier AI couldn't. The resolution layer finally works.
2. **Generative UI protocols are emerging.** A2UI, AG-UI, MCP Apps all need a design layer above them. RUI is that layer.
3. **Accessibility and personalization are hitting the wall of manual variant design.** Companies are maintaining dozens of UI modes by hand. The ROI of automating this is high.

### The Accessibility Wedge

The most concrete, defensible starting point for RUI is **accessibility**.

Current accessibility tooling is extensive but exhausting. Designers hand-build every mode. Enterprise accessibility teams spend most of their time producing variants. The policy layer (WCAG) exists, but the resolution layer doesn't — humans are still the resolvers.

RUI for accessibility: "Write accessibility policies that resolve automatically against each user's specific needs." The policy stays stable. The resolution adapts continuously. Teams ship one set of principles instead of thirty variants.

If this works for accessibility, it generalizes to expertise, context, device, task — every dimension of user variation.

### What We're Not Claiming

- RUI isn't a replacement for design work. Designers author principles; they still design.
- RUI isn't fully autonomous. Humans set policy; the agent executes within it.
- RUI isn't a reason to stop caring about users. It's a way to care about _each_ of them.
- RUI isn't ready to ship as a product. We're articulating a paradigm shift, building out the thinking, and prototyping small examples.

### The Risks

1. **User modeling is a minefield.** Getting personalization right without being creepy, biased, or presumptuous is hard. Consent and transparency need to be first-class.
2. **Agents hallucinate.** Resolving constraints probabilistically introduces variance. Brand consistency and predictability become harder.
3. **Designers may resist.** Moving from "I designed this screen" to "I designed principles that shape screens" is a career-identity shift for many.
4. **Validation is hard.** You can't review every possible rendering. You can only review the principles and sample the output.

### Evidence We're On the Right Track

- The protocol fight (A2UI, AG-UI, MCP Apps) proves the space is live and nobody has the right design layer yet
- Declarative systems (Kubernetes, SQL) have already won in every domain they've entered
- Accessibility teams at large companies are burning out on manual variant work
- Users already expect adaptive experiences from ML-driven products (Netflix, Spotify); extending that expectation to UI is a matter of time

### What's Missing

- A formal definition of what a design constraint looks like (syntax, structure, composition rules)
- A user model that's useful without being invasive
- A resolution engine we've actually built and tested
- Evidence that designers can author constraint-based systems effectively

### The Next Milestone

Pick one narrow dimension of user variation (leaning toward accessibility — specifically colorblindness combined with reading age). Author three design policies for that dimension. Build the dumbest possible resolver that takes a "user profile" + the policies and produces visibly different but principled UI output for three different user profiles. Prove the paradigm works on one vertical slice before generalizing.

---

**Status:** Draft — but this version feels closer to right than the previous one.  
**Last Updated:** April 2026
---

## The Text Analogy: LLMs Already Do Primitive RUI

### The Observation

When an LLM generates well-structured text — like a research document, explanation, or argument — it isn't picking from a pre-made template. It's making thousands of micro-decisions: where to use a header vs. a paragraph, when to bold vs. italicize, how long a section should be, whether to include an example or a list. Each decision is a **force resolution**.

For instance, writing a dense research document creates competing forces:
- Completeness of explanation (force: thoroughness)
- Cognitive load on the reader (force: density)
- Scannability (force: structure)
- Narrative flow (force: coherence)
- Familiarity with prior context (force: recapping vs. assuming knowledge)

A good LLM resolves these forces implicitly. It doesn't follow a rulebook. It weights the forces in context — considering the audience, the purpose, prior conversation — and generates output that balances them. The structure emerges from the resolution.

Concretely: the core concepts docs in `concepts/` were generated through force resolution. I decided on a two-part structure (Part 1: atoms, Part 2: supporting concepts) because that resolved the competing forces of completeness and clarity. I chose to present the six atoms in a specific order because that resolved the force of "fundamentalness vs. practical usefulness." I broke paragraphs at specific points because that resolved cognitive load against information density.

**The analogy holds: LLMs doing text generation *are* doing a primitive form of RUI.**

### What This Reveals About RUI

This observation clarifies what RUI actually is and what it isn't.

**What the text case shows RUI does:**

1. **Implicit force resolution** — the system can balance competing pressures and make coherent decisions without explicit enumeration.
2. **Context awareness** — output adapts based on situation (audience, purpose, prior knowledge).
3. **Generative coherence** — the system doesn't assemble pre-made pieces; it generates something new that feels coherent because it emerges from consistent principles.
4. **Largest-to-smallest reasoning** — big structural decisions are made first, then refined in detail.

**Where the text case falls short of full RUI:**

1. **No explicit pattern language** — I drew on implicit learned priors, not authored principles. The output reflects my training data's notion of "good research writing," not your project's explicit grammar.

2. **No persistent user model** — I adapted to you within this conversation, but I don't carry forward a stable model of "Anand prefers direct pushback over validation" or "Anand's audience is researchers who read Alexander." I re-derive that from context each time.

3. **No capability layer** — there's no separation between "what the system can do" (verbs) and "how it presents them" (UI). Text generation fuses both.

4. **No intent graph** — I didn't model "after reading this, what will Anand want to do next?" I just wrote the file.

5. **No resolution trace** — I can't show you the decision tree. The resolution happened inside a neural network's forward pass. It's opaque.

6. **The medium is forgiving** — markdown has almost no constraints. UI has hard constraints: pixel budgets, interaction affordances, accessibility requirements, performance budgets. Resolving constraints in constrained media is much harder than text.

### What This Tells Us About the RUI Problem

The text analogy reveals where the real work is:

**The generative capability already works.** LLMs can do implicit force resolution. That's not what we're solving.

**What we're solving is the scaffolding:**

1. **Externalizing forces** so they're weighted explicitly by the designer, not implicit in a training dataset
2. **Authoring patterns** so resolution is principled by *your* product's grammar, not generic priors
3. **Modeling users** stably over time, not re-derived each session
4. **Separating capabilities from presentation** so the same operations resolve into different UIs
5. **Making resolution inspectable** so designers can debug why a decision was made
6. **Meeting UI's constraints** — speed (milliseconds, not seconds), affordances, coherence across a session, brand consistency

In other words: **RUI is the infrastructure layer that turns the generative capability LLMs already possess into a designable, controllable, product-coherent system.**

### The Sharpened Pitch

This reframes the value proposition:

> "LLMs already resolve forces implicitly when generating text. We're building the infrastructure to do the same for UI — with explicit forces, authored patterns, stable user models, and inspectable resolution. This lets designers control what the agent generates while the agent explores contexts the designer never anticipated."

This is tighter than "design systems are wrong." It says:

- The capability exists (LLMs can do force resolution)
- What's missing isn't intelligence, it's infrastructure (externalizing forces, patterns, models)
- The payoff is designers get control + agents get freedom

### Why This Matters for the Prototype

When you build the first RUI prototype, this analogy suggests the proof-of-concept structure:

1. **Pick a narrow domain** (maybe accessibility for colorblindness)
2. **Author forces explicitly** (what real pressures exist?)
3. **Author patterns** (how should the system resolve these forces?)
4. **Build a resolver** (can it generate visibly different but principled UI for different user profiles?)
5. **Verify the analogy holds** (does the resolved UI feel coherent across variants the way well-written text does?)

If the resolver produces UI as coherent as an LLM produces text, you've proven the principle works. Then you scale.

---
