# Capabilities

**Type:** Core Atom
**Part of:** [[Reactive UI (RUI)]]

## Definition

Capabilities are the atomic operations the product can perform — the typed, stable **verbs** available to the system. They are not features, not pages, not UI. They are what the product *can do*.

## Example (RUI-Jira)

```
create_ticket(title, description, assignee?) → ticket
list_tickets(filter, sort) → ticket[]
update_ticket_status(ticket_id, new_status) → ticket
link_tickets(source_id, target_id, relationship) → link
compute_velocity(team_id, time_range) → metric
send_notification(recipient, message) → delivered
```

## Key Properties

- **Stable** — change slowly, based on business logic not UI decisions
- **Composable** — chain into workflows
- **Typed** — inputs and outputs are explicit
- **Metadata-bearing** — expose what [[Forces]] they create, what [[Patterns]] typically surface them, what other capabilities they chain with

## Why Separation From UI Matters

In traditional software, features and UI are bundled. You design "the ticket detail page" and ship it. In RUI they separate: `get_ticket_details` is a capability, and the agent decides how to present it based on user, context, and patterns.

**The same capability produces different UI:**
- `list_tickets` → kanban for engineers
- `list_tickets` → roadmap for PMs
- `list_tickets` → executive summary for directors

Same verb. Different [[Resolution]].

## Relationship to Other Atoms

- Create [[Forces]] when surfaced (destructive capabilities create stakes forces; complex capabilities create cognitive load forces)
- Presented through [[Patterns]] — patterns determine how capabilities are surfaced
- Organized by [[Intent Graph]] — common intents determine which capabilities are most prominent
- Resolved by [[Resolution]] — agent binds capabilities to the generated UI
- Analogous to verbs in a language; [[Patterns]] are the grammar; [[Pattern Language]] is the whole system

## Contrast With Features

| Features | Capabilities |
|----------|-------------|
| User-facing chunks | Atomic operations |
| Designed upfront | Defined by domain logic |
| Bundled with UI | Decoupled from UI |
| Change with design | Change with business rules |
| Nouns ("Sprint Board") | Verbs ("list_tickets") |
