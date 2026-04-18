# Resolution

**Type:** Core Atom (most composed)
**Part of:** [[Reactive UI (RUI)]]
**Depends on:** [[Forces]], [[Patterns]], [[Pattern Language]], [[Capabilities]], [[Intent Graph]]

## Definition

Resolution is the runtime act of combining all other atoms into actual UI for a specific user in a specific moment. It is what the agent *does*. All other atoms exist to make resolution possible, fast, principled, and auditable.

## The Five-Step Process

Resolution is not a single decision. It is a sequence of five distinct, named decisions:

1. **Force activation and weighting** — given this user, this context, this moment: which forces from the designer's force model are active, and how heavily?
2. **Intent identification** — what is the user most likely trying to do right now, based on the [[Intent Graph]] + context?
3. **Pattern selection** — at each scale (meta → surface → composition → atomic), which patterns apply? When multiple candidates at the same scale qualify, the agent scores them against the active force weighting and picks the best-fit.
4. **Capability binding** — which [[Capabilities]] from the product's verb list does this intent need, and in what arrangement?
5. **Composition** — the concrete UI that embodies all of the above: layout, copy, spacing, color, interaction flow.

Each step depends on the one before it. Force weighting determines pattern scoring. Intent determines which capabilities get bound. Patterns constrain composition.

## Deterministic Core, Principled Soft Layer

Resolution is **not** uniformly probabilistic. It has two distinct layers:

**Deterministic core (hard decisions):**
- Force activation and weighting (steps 1-2)
- Layout and information hierarchy
- Which patterns apply at the meta and surface scale
- Which capabilities are surfaced
- Accessibility-critical decisions

These are fully deterministic given the same force model + user context + intent. Identical inputs produce identical outputs. This layer is cacheable, auditable, and brand-stable. It is what makes RUI trustworthy.

**Principled soft layer (fine-grain decisions):**
- Exact microcopy and labeling (chosen from a defined envelope)
- Micro-spacing within a defined range
- Animation timing within a defined envelope
- Tone calibration within the brand voice

These may vary within designer-defined bounds — a range, not a free choice. Variance is intentional and constrained, not stochastic. The designer sets the envelope; the agent operates within it.

This two-layer model resolves the apparent tension: brand consistency and cacheability live in the deterministic core; contextual warmth and expressiveness live in the soft layer.

## Auditability

Resolution is inspectable at every step. This is not a feature — it's a structural requirement. If the agent makes a choice that can't be named, logged, and reproduced, it's not auditable, and the system fails.

### Why Auditability Matters

Unlike neural network inference, RUI resolution is not opaque. Decisions emerge from a structured pipeline with discrete, named inputs and outputs at each step. Even if an LLM is used internally for some steps (e.g., scoring patterns, selecting microcopy), the inputs and outputs are loggable.

The LLM proposes decisions within a constrained frame — the frame is what we audit.

This is the same reason compilers are auditable even if they use ML for optimization passes: the input AST and output assembly are both inspectable, the optimization decisions are logged, and each pass has a known contract. Opacity only exists if you conflate the decision with the reasoning mechanism. Keep them separate and auditability is structural.

### What Gets Logged: The Resolution Trace

Every resolution produces a [[resolution-trace]] artifact. At minimum, a lightweight trace header + aggregate counters are always emitted; full six-section traces are emitted in locked mode and selected by sampling/triggers. The trace is the primary debugging artifact when UI feels wrong.

A resolution trace includes:

1. **User + context snapshot** — who, where, when, what device, what task state
2. **Force activation with weights** — which forces were active, scored how, and why
3. **Intent identification with probabilities** — what the agent believed the user was trying to do
4. **Pattern candidates at each scale with scores** — what patterns were considered, which won, and why
5. **Capability bindings** — which verbs were surfaced
6. **Composition decisions** — deterministic core choices + soft layer envelope used

The trace answers: "Why did this UI look this way?" at every layer of the decision stack.

See: [[resolution-trace]] for full specification and concrete examples.

### What Auditability Does NOT Mean

Auditability is not the same as justification. The trace shows *what was decided and why*, not *whether the decision was correct*. If the force model is wrong, the trace will faithfully show the wrong decision being made for the wrong reasons. That's good — it makes the root cause debuggable.

Auditability also does not mean determinism everywhere. The soft layer can vary within bounds, and those variations are logged too. The trace shows "microcopy chosen from envelope X" — the choice might differ on re-render, but the envelope is stable and loggable.

## Key Properties

- **Two-layer** — deterministic core + principled soft layer (see above)
- **Five-step** — force activation → intent → pattern selection → capability binding → composition
- **Auditable** — every decision is named, logged, and reproducible (see [[resolution-trace]])
- **Fast** — milliseconds, not seconds
- **Cacheable** — deterministic core combinations recur; precompute where possible

## Speed Levers

1. **Pre-compute at author time** — resolve common core combinations before users arrive; agent does lookup + local soft-layer adjustment at runtime
2. **Cache at intent level** — same user type + context + intent → cache the deterministic core
3. **Constrain search space aggressively** — pattern language narrows decisions; agent chooses between a small set of principled options
4. **Progressive resolution** — render the most important 20% first, stream the rest
5. **Hierarchy + laziness** — button hover color resolved on hover, not at page load

## The Core Tension

Resolution must be both:
- **Principled** — respecting the [[Pattern Language]] and the designer's intent
- **Responsive** — adapted to this user's specific context and forces

Too much principle → rigid, feels like traditional design systems
Too much responsiveness → incoherent, feels random

The two-layer model is the structural answer to this tension: principled where it matters (core), responsive where it can afford to be (soft layer).

## Locked Policy Mode

For regulated flows — financial transactions, healthcare data, legal agreements, compliance audits — the soft layer can be disabled entirely, making the full resolution deterministic and auditable. The designer flags certain patterns or flows as "locked," which freezes the output to a specific resolution that can be reviewed, approved, and reproduced exactly.

This is not a retreat from RUI's adaptive philosophy. It's an acknowledgment that some contexts require predictability as a regulatory requirement, and RUI can satisfy that without abandoning adaptivity everywhere else.

See also: [[Reactive UI (RUI)]] — "Locked Policy Mode" section.

## What Good Resolution Produces

UI that is simultaneously:
- Coherent with the product's [[Pattern Language]] (fits the grammar)
- Adapted to this specific user at this specific moment
- Auditable when needed (every decision is traceable)
- Reproducible for compliance where required
- Generated without anyone having explicitly designed this exact combination

This is the "living" quality Alexander describes in [[The Timeless Way of Building]], achieved through computation rather than craft.

## The Text Analogy

When an LLM writes a well-structured document, it is performing primitive resolution — balancing forces (thoroughness, cognitive load, scannability) against context (audience, purpose, prior knowledge). This is why LLMs doing text generation are a primitive form of [[Reactive UI (RUI)]].

The difference: RUI resolution is **explicit** (designer-authored force models and patterns), **inspectable** (resolution trace is visible), and **constrained** (hard UI constraints of pixels, affordances, performance).

See: [[working-thesis/02-working-thesis-17-04]]

## Relationship to Supporting Concepts

- [[Declarative Specification]] — patterns are the declarative spec; resolution is the imperative execution
- [[Reconciliation Loop]] — resolution is like Kubernetes reconciliation: continuously close the gap between desired state (pattern language) and current state (rendered UI)
- [[Utility-Based AI]] — within each pattern layer, agent scores candidate patterns against active forces
- [[GOAP]] — agent plans composition dynamically to reach the goal (resolve user intent)
- [[Design System as Compiler]] — resolution is the compilation step
- [[resolution-trace]] — the audit artifact produced by every resolution
