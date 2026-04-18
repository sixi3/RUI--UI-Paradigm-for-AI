# Forces

**Type:** Core Atom (most fundamental)
**Part of:** [[Reactive UI (RUI)]]

## Definition

Forces are the real-world pressures, constraints, and needs that any UI inherently must contend with. They exist whether or not a designer acknowledges them. Good UI resolves them; bad UI ignores or contradicts them.

Forces are continuous and weighted — not binary acceptance criteria. They frequently conflict with each other.

## Important Distinction: Discovered vs. Modeled

Forces are **discovered, not invented**. They exist in the real world independently of any design system — cognitive load limits are real, urgency is real, the cost of irreversible actions is real. A designer who ignores them doesn't make them go away; they just make bad UI.

However, designers do **model and weight** forces for their specific product context. This is where design judgment enters:

- Which forces are most active for our users in our context?
- When forces conflict, which takes precedence for our product?
- How severely does each force apply given our user's task and stakes?

The forces themselves are objective. The model a designer builds of them is a design artifact — and the primary authoring work of RUI.

## Categories

- **Human forces** — cognitive load, working memory, visual acuity, motor precision, emotional state
- **Task forces** — urgency, stakes, reversibility, complexity, novelty
- **Context forces** — device, input modality, interruption likelihood, social setting
- **System forces** — latency, bandwidth, data freshness, computational budget
- **Trust forces** — consequence of error, user confidence, regulatory constraint
- **Organizational forces** — brand voice, legal requirements, accessibility standards

## Key Insight

Forces conflict. Urgency says fewer clicks. Stakes say add confirmation. Cognitive load says reduce density. Expertise says increase density. The job of [[Patterns]] is to resolve these conflicts intelligently, guided by the designer's force model.

## Example

A user clicking "delete account" activates competing forces: user autonomy (respect the action), stakes (catastrophic if unintended), reversibility (low), attention (user may be frustrated). These forces exist regardless of design. A designer models their relative severity for this product. A good pattern resolves all four simultaneously.

## Why This Is the Most Fundamental Atom

Forces exist in the real world. They are discovered, not invented. Everything else in RUI is built to resolve them. [[Patterns]] encode how. [[Resolution]] executes how. But forces themselves exist independently of any design system — the designer's job is to model them accurately, not to create them.

## Relationship to "The Timeless Way of Building"

Alexander called these "forces" too — the human, social, and environmental pressures a pattern must resolve to achieve [[Quality Without a Name]]. His insight: forces are objective. They exist in the world. Good architecture (and good UI) can be evaluated empirically because the forces being resolved are real.

See: [[The Timeless Way of Building]]

## Relationship to Other Atoms

- [[Patterns]] encode how to resolve specific force combinations
- [[Resolution]] identifies which forces are active and weights them per the designer's model
- [[Context]] determines which forces are most active at any moment
- [[Capabilities]] create their own forces when surfaced (destructive capability → stakes force)
- [[Intent Graph]] modulates force probabilities (different intents activate different force sets)

## The Text Analogy

When an LLM writes a well-structured document, it implicitly resolves forces — thoroughness vs. cognitive load, narrative flow vs. scannability. This is primitive [[Reactive UI (RUI)]]. The difference: in RUI, forces are **explicitly modeled** by the designer, not implicitly baked into training data.

See: [[working-thesis/02-working-thesis-17-04]]
