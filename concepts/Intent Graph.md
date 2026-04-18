# Intent Graph

**Type:** Core Atom
**Part of:** [[Reactive UI (RUI)]]

## Definition

The intent graph is a model of what users typically want to do, how those wants relate, and how they transition between each other. It is the **topology of user goals** — not what the product does (that's [[Capabilities]]), but what users are trying to accomplish.

## Why "Graph" and Not "Flow"

Flows are linear and predetermined. Graphs allow cycles, skips, and multiple entry points. Real user behavior is graph-shaped:

- A user can enter at any node
- They can skip nodes, revisit nodes, cycle through nodes
- The same user can take different paths through the same session

Flows bake in assumptions about sequence that users constantly violate. The graph is honest about how people actually behave.

## Structure

- **Nodes** — specific intents (things users might want to do)
- **Edges** — transitions between intents, with probability weights
- **Context modifiers** — how probabilities shift based on user type, time, prior action

## Concrete Example (RUI-Jira)

User opens a ticket. Possible intents and approximate probabilities for an engineer during active sprint:

| Intent | Probability |
|--------|-------------|
| Update status | 45% |
| Read new comments | 30% |
| Review work required | 15% |
| Check blockers | 10% |

Each intent activates different [[Patterns]] and surfaces different [[Capabilities]] prominently.

## Critical Role: Pruning the Search Space

Without an intent graph, the agent reasons from scratch about what to show — slow and unprincipled. With an intent graph, it pulls the few most-likely intents and composes from a narrow set of patterns and capabilities. This is a primary lever for [[Resolution]] speed.

## How It's Authored

Three ways, typically combined:
1. **Explicit** — designers write "these are the intents we serve"
2. **Derived from capabilities** — if the system can do X, users sometimes want X
3. **Learned from behavior** — usage data reveals actual transition patterns

## Relationship to Other Atoms

- Consults [[Capabilities]] — intents map to the operations that fulfill them
- Activates [[Patterns]] — intents determine which patterns are prioritized
- Informs [[Resolution]] — the agent uses the graph to prioritize what to render
- Shaped by [[Forces]] — user forces (cognitive load, urgency) modulate intent probabilities
- Analogous to **routes** in a web app, but probabilistic and responsive rather than deterministic and fixed
