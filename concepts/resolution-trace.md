# Resolution Trace

**Type:** Core Concept (audit artifact) **Part of:** [[Reactive UI (RUI)]] **Produced by:** [[Resolution]]

## Definition

A resolution trace is a structured, versioned, auditable log of the [[Resolution]] process — a record of the five-step decision pipeline that shows exactly why a specific UI was generated for a specific user at a specific moment. The trace is the primary debugging artifact when UI feels wrong, and the compliance record when auditability is required.

## Why This Exists

RUI resolution must be auditable. Unlike neural network inference, which is opaque by design, RUI resolution is a structured decision pipeline. Every choice is named, discrete, loggable, and reproducible. The resolution trace is how we make that auditability real.

The trace is not a post-hoc explanation. It's a first-class output of the resolution process, generated at the same time as the UI itself.

## Reproducibility Contract

A trace must be fully reproducible. Given the same trace inputs and the same system versions, re-running resolution must produce identical output (in the deterministic core) or bounded variance (in the soft layer).

Every trace includes a **version fingerprint** of everything that contributed to the resolution:

```json
{
  "trace_schema_version": "0.1.0",
  "trace_id": "res_a3f9d2c1",
  "timestamp": "2026-04-17T14:32:18Z",
  "versions": {
    "pattern_language": "v2.3.1",
    "force_model": "v1.8.0",
    "intent_graph": "v1.2.0",
    "resolver_build": "0.4.2-a7f3d9c",
    "renderer_build": "1.1.0",
    "model": "claude-sonnet-4-20250514",
    "soft_layer_seed": "8f3a9d2c"
  }
}
```

Without version fingerprints, the trace can't answer: "Did the UI change because the user changed, or because we deployed new patterns?" Versioning makes temporal debugging possible.

The soft-layer seed enables deterministic replay of the soft layer when needed (e.g., for compliance review). Normally the soft layer varies within bounds; for audit, it can be frozen.

## Security and Privacy Model

Traces log rich user and context data. Without explicit controls, RUI becomes a surveillance system. The trace design must include redaction, retention, and access control from day one.

### Redaction Tiers

Three tiers, each with different use cases and retention:

**Minimal (compliance/audit tier):**

- Pattern selections, force weights, scores, version fingerprints
- NO user PII, NO individual user IDs, NO detailed context
- User represented as generalized archetype: "expert engineer" not "user_priya_eng"
- Context aggregated: "desktop, work hours" not "14:32 UTC Thursday"
- Use case: regulatory compliance, long-term audit trails
- Retention: per regulatory requirement (7 years finance, varies by domain)

**Standard (designer debugging tier):**

- All of minimal, plus:
- User role/tier (generalized)
- Pseudonymized user ID (`hmac_sha256(real_id, tenant_scoped_key)`)
- Aggregated context (device type, time of day, not GPS/exact timestamp)
- Accessibility needs if they influenced resolution
- Use case: designer feedback, pattern tuning, A/B test analysis
- Retention: 90 days rolling window

**Full (security/fraud investigation tier):**

- Everything, no redaction
- Real user IDs, exact timestamps, full session context
- Use case: security incidents, fraud investigation, user-requested data export (GDPR)
- Retention: 30 days, then auto-downgrade to standard
- Access: requires justification + approval, access itself is logged

### Access Controls

- **Designers** see standard traces (pseudonymized, no full PII)
- **Compliance officers** see minimal traces (fully anonymized)
- **Security team** sees full traces with justification + approval + access audit log
- **Users** can request their own full traces (GDPR right of access)

### PII Minimization

- User IDs pseudonymized with keyed hashing: `hmac_sha256(user_id, tenant_scoped_key)` not raw `user_id`
- Accessibility needs logged only if they influenced resolution
- Location logged as region/timezone, not GPS coordinates
- Session IDs rotated per session, not persistent user tracking
- Force weightings logged, not the raw behavioral data that produced them

This is not optional. Without these controls, RUI is a privacy violation wearing an audit hat.

## What Gets Logged: The Six Sections

A complete resolution trace includes:

### 1. User + Context Snapshot

Who, where, when, what device, what task state — and what's missing or uncertain.

```json
{
  "user": {
    "id": "hmac_sha256:7a3f9d2c...",  // pseudonymized
    "role": "engineer",
    "tier": "expert",
    "accessibility": ["colorblind_deuteranopia"]
  },
  "context": {
    "device": "desktop",
    "time_of_day": "work_hours",
    "sprint_state": "active",
    "session_confirmations": 3,
    "previous_action": "edited_description_40s_ago",
    "missing_context": [
      "user_current_task_urgency",  // inferred, not explicit
      "team_notification_preference" // using product default
    ],
    "uncertain_context": [
      {
        "field": "attention",
        "value": 0.6,
        "confidence": 0.6,
        "reason": "inferred from idle time, not measured"
      }
    ]
  }
}
```

**Why missing/uncertain context matters:** If a resolution feels wrong, you need to know whether the agent was working from complete information or making educated guesses. Logging uncertainty explicitly prevents misleadingly "certain" debugging.

### 2. Force Activation with Weights

Which [[Forces]] were active, how they were weighted, and why.

```json
{
  "forces": {
    "stakes": {
      "weight": 0.9,
      "reason": "action is logged + notifies team",
      "source": "force_model v1.8.0, rule 'publish_change'"
    },
    "reversibility": {
      "weight": 0.3,
      "reason": "can be rolled back within 10min",
      "source": "force_model v1.8.0, rule 'publish_change'"
    },
    "urgency": {
      "weight": 0.4,
      "reason": "no deadline pressure detected",
      "confidence": 0.7,
      "uncertain": true
    },
    "friction_fatigue": {
      "weight": 0.7,
      "reason": "3rd confirmation this session",
      "source": "session state counter"
    },
    "attention": {
      "weight": 0.6,
      "reason": "user idle 40s, suggests focused review",
      "confidence": 0.6,
      "uncertain": true
    }
  }
}
```

Forces are weighted 0.0 to 1.0. Each weight includes its source (which rule in the force model) and confidence if uncertain. This is the first place to check when debugging.

### 3. Intent Identification with Probabilities

What the agent believed the user was trying to do, based on the [[Intent Graph]].

```json
{
  "intent": {
    "primary": {
      "name": "publish_change",
      "probability": 0.68,
      "evidence": [
        "user completed ticket edit",
        "status is 'ready_for_publish'",
        "time_of_day matches typical publish window"
      ]
    },
    "secondary": [
      {
        "name": "review_before_publish",
        "probability": 0.21,
        "evidence": ["user idle 40s suggests review"]
      },
      {
        "name": "revert_to_draft",
        "probability": 0.08,
        "evidence": ["low probability fallback"]
      }
    ],
    "intent_graph_version": "v1.2.0"
  }
}
```

The highest-probability intent wins. If the wrong intent was identified, pattern selection downstream will be wrong even if the patterns themselves are correct. Evidence fields make intent identification debuggable.

### 4. Pattern Candidates at Each Scale with Machine-Checkable Scores

At each layer of the [[Pattern Language]], what patterns were considered, which won, and why — with full score breakdowns.

```json
{
  "patterns": {
    "composition": {
      "candidates": [
        {
          "name": "Stakes-Proportional Confirmation",
          "score": 0.78,
          "score_breakdown": {
            "stakes_component": {
              "force_weight": 0.9,
              "pattern_weight": 0.6,
              "contribution": 0.54
            },
            "reversibility_component": {
              "force_weight": 0.3,
              "pattern_weight": 0.2,
              "contribution": 0.06
            },
            "urgency_component": {
              "force_weight": 0.4,
              "pattern_weight": 0.1,
              "contribution": 0.04
            },
            "friction_fatigue_penalty": -0.05,
            "attention_bonus": 0.19,
            "total": 0.78
          },
          "selected": true,
          "selection_threshold": 0.65,
          "pattern_version": "v2.3.1/composition/stakes-prop-confirm"
        },
        {
          "name": "Inline Undo-First Design",
          "score": 0.71,
          "score_breakdown": {
            "reversibility_component": {
              "force_weight": 0.3,
              "pattern_weight": 0.8,
              "contribution": 0.24
            },
            "stakes_component": {
              "force_weight": 0.9,
              "pattern_weight": 0.2,
              "contribution": 0.18
            },
            "urgency_component": {
              "force_weight": 0.4,
              "pattern_weight": 0.1,
              "contribution": 0.04
            },
            "friction_fatigue_bonus": 0.25,
            "total": 0.71
          },
          "rejection_reason": "scored 0.07 below winner"
        },
        {
          "name": "Ambient Status Indicator",
          "score": 0.44,
          "score_breakdown": {
            "stakes_component": {"contribution": 0.18},
            "urgency_component": {"contribution": 0.16},
            "attention_component": {"contribution": 0.10},
            "total": 0.44
          },
          "rejection_reason": "scored 0.34 below winner"
        }
      ]
    },
    "atomic": {
      "applied": [
        {
          "name": "Non-Color Signaling",
          "score": 1.0,
          "reason": "accessibility requirement, mandatory application",
          "pattern_version": "v2.3.1/atomic/non-color-signal"
        },
        {
          "name": "Destructive Color for Severe Actions",
          "score": 0.85,
          "pattern_version": "v2.3.1/atomic/destructive-color"
        }
      ]
    }
  }
}
```

**Why this matters:** Score breakdowns are machine-checkable. An auditor can verify the math independently, check if pattern weights are correct per the pattern definition, and trace why one pattern beat another down to the component level. This turns "the system said so" into "here's the formula, check it yourself."

### 5. Capability Bindings

Which [[Capabilities]] were surfaced, and how.

```json
{
  "capabilities": {
    "bound": [
      {
        "name": "publish_change",
        "args": {
          "ticket_id": "TKT-1234",
          "notify_team": true
        },
        "presentation": "modal_primary_button",
        "force_implications": {
          "stakes": "increases by presence of notify_team=true"
        }
      },
      {
        "name": "revert_to_draft",
        "args": {"ticket_id": "TKT-1234"},
        "presentation": "modal_secondary_link"
      }
    ]
  }
}
```

If the wrong capability was surfaced, the issue is likely in intent identification or in the pattern's capability mapping. Logging capability args makes this debuggable.

### 6. Composition Decisions (Core + Soft Layer)

What was resolved in the deterministic core, and what envelope was used for the soft layer.

```json
{
  "composition": {
    "core": {
      "layout": "modal_center",
      "hierarchy": "actions_top_right",
      "confirmation_tier": "severe_type_to_confirm",
      "accessibility": {
        "pattern": "pattern_plus_color",
        "contrast_min": "4.5:1",
        "adjustments": ["deuteranopia_color_shift"]
      }
    },
    "soft": {
      "wording": {
        "selected": "Publish this change to production",
        "envelope": "severe_confirmation_4_options",
        "envelope_contents": [
          "Publish this change to production",
          "Confirm publish to production",
          "This will publish your changes",
          "Proceed with publish"
        ],
        "seed": "8f3a9d2c"
      },
      "color": {
        "selected": "#C41E3A",
        "envelope": "red_deuteranopia_adjusted",
        "adjustments": "hue shift +15deg"
      },
      "timing": {
        "fade_in_ms": 300,
        "envelope": "200_to_400ms"
      }
    }
  }
}
```

The deterministic core is stable and reproducible. The soft layer shows what envelope was used and which option was selected — the exact choice might vary on re-render, but the envelope itself is stable and loggable. The seed enables deterministic replay when needed.

## Tamper-Evidence for Compliance

In [[Resolution#Locked Policy Mode|locked policy mode]], the trace is the audit record. If the trace can be edited after the fact, it's useless for compliance. Locked traces must be tamper-evident.

```json
{
  "trace_id": "res_a3f9d2c1",
  "locked_mode": true,
  "integrity": {
    "hash": "sha256:a7f3d9c2e8b1f4a6d3c9e2b5a1f8d4c7...",
    "signed_by": "resolver-production-key-2026",
    "signature": "base64-encoded-ecdsa-signature...",
    "chain_prev": "sha256:8e2b1a4d...",  // previous trace in this session
    "timestamp_authority": "rfc3161-timestamp-token",
    "verified": true
  }
}
```

**How tamper-evidence works:**

- Each trace is cryptographically signed with the resolver's production key
- Traces link to the prior trace in the session (hash chain)
- External timestamp authority (RFC 3161) proves when the trace was created
- Any modification breaks the signature and chain linkage

Auditors can verify the chain independently without trusting the RUI system itself. This is the right model for compliance-grade traces.

**When tamper-evidence applies:**

- Always in locked policy mode
- Optional in standard mode (adds overhead)
- Never in sampled/aggregated modes (not needed)

## Trace Tiers and Cost Strategy

Full traces on every render would be expensive and overwhelming. Most traces are routine and uninteresting. A realistic system needs tiers.

### Three Trace Modes

**Full trace (expensive, verbose):**

- All six sections, full score breakdowns, machine-checkable formulas, version fingerprints
- Use for: locked policy mode, user-facing issues, A/B test variants, first N renders of new patterns
- Cost: ~5-10KB per trace, computational overhead for signature generation
- Retention: depends on redaction tier (see Security and Privacy section)

**Sampled trace (middle ground):**

- Same structure as full trace
- Sample 1-5% of routine renders randomly
- Use for: production monitoring, designer feedback on pattern performance
- Cost: 1-5% of full trace cost
- Retention: 30 days standard tier

**Aggregated metrics (cheap, always-on):**

- No individual traces, just counters and distributions
- "Pattern X won Y times today, lost Z times, avg score 0.73"
- "Force weight 'stakes' distribution: p50=0.6, p95=0.9, p99=0.95"
- Use for: dashboards, alerting ("pattern is losing more than usual")
- Cost: nearly free (increment counters in memory, flush periodically)
- Retention: indefinite (small volume)

### Triggering Full Traces

The system defaults to sampled traces and upgrades to full on-demand:

- User reports an issue → full trace retained + flagged
- Pattern selection was close (scores within 0.1) → full trace for analysis
- New user archetype detected → full trace for first N sessions of that archetype
- Designer explicitly requests trace (via dev tools or API) → always full
- First 1000 renders of a newly deployed pattern → full traces
- Locked policy mode → always full + tamper-evident

Cost model: aggregated metrics run continuously at negligible cost; sampled traces are 1-5% overhead; full traces are expensive but rare and targeted.

## What the Trace Enables

### 1. Root-Cause Debugging

When UI feels wrong, the trace tells you which layer to fix:

- **Force weighting wrong** → fix the force model for this situation
- **Intent misidentified** → fix the intent graph or add more context signals
- **Wrong pattern selected** → check pattern scoring or add missing pattern
- **Wrong capability surfaced** → check intent-to-capability mapping
- **Composition feels off** → check if pattern resolution is too loose

Each is a targeted, debuggable question — not "the AI did something weird."

### 2. Designer Feedback Loop

Designers inspect production traces (standard tier, pseudonymized) to see how their patterns perform in real contexts. If a pattern consistently loses when designers expected it to win, the force model or pattern scoring needs tuning.

This turns RUI from "set and forget" to "tune and improve" based on empirical data.

### 3. Compliance and Audit

In locked policy mode, the trace is the audit record. Regulators or compliance teams inspect traces (minimal tier, anonymized) to verify that correct patterns were applied and output matches expectations. The tamper-evident signature proves the trace wasn't modified.

The trace is machine-readable and can be archived for regulatory retention requirements (7 years finance, varies by domain).

### 4. Performance Optimization

Aggregated metrics reveal patterns that are expensive to score, intents that are frequently misidentified, or force models that trigger excessive recalculations. This guides where to invest in optimization.

### 5. A/B Testing and Pattern Tuning

When testing new patterns, full traces for both variants show exactly why one pattern won more often — down to the component-level score breakdown. This is the tight feedback loop that makes pattern authoring empirical rather than guesswork.

## What the Trace Does NOT Do

The trace shows _what was decided and why_, not _whether the decision was correct_. If the force model is wrong, the trace will faithfully show a wrong decision being made for wrong reasons. That's the point — it makes the root cause visible and fixable.

The trace is not a justification. It's a record. The designer is responsible for authoring good force models and patterns. The trace shows whether the system executed them correctly.

## Format and Tooling

The trace is structured data — JSON with a versioned schema. A proper RUI system includes:

### Schema Contract (v0.1)

Every trace must include:
- `trace_schema_version`
- `trace_id`, `timestamp`
- `versions` (pattern language, force model, intent graph, resolver build, renderer build, model)
- enough decision data to validate deterministic-core outputs

Core invariants:
- Deterministic-core replay with identical inputs + versions must match exactly
- Soft-layer replay must either match when `soft_layer_seed` is provided or remain within envelope bounds
- Any locked-mode trace must include verifiable integrity metadata (signature + chain linkage)

**Trace viewer (web UI or CLI tool):**

- Human-readable rendering of traces
- Syntax highlighting for score breakdowns
- Expandable sections (start with summary, drill into details)

**Trace diffing tools:**

- Compare two traces side-by-side
- Highlight where decisions diverged
- "Why did this user get a different UI than that user?"

**Trace search/filter:**

- Find all resolutions where a specific pattern won
- Find all resolutions where force X exceeded threshold Y
- "Show me all traces where Stakes-Proportional won with score < 0.7"

**Trace aggregation dashboard:**

- "How often is this pattern winning vs. losing?"
- "What's the distribution of force weights for 'stakes' this week?"
- Alerting: "Pattern X is losing 30% more often than baseline"

**Trace replay (for debugging):**

- Given a trace + version fingerprints, re-run resolution
- Compare replayed output to original — should be identical (deterministic core) or within envelope (soft layer)
- Replay scope by tier: full traces support complete replay (core + soft layer).
- Replay scope by tier: standard traces support deterministic-core replay; soft layer replay only if seed/envelope is retained.
- Replay scope by tier: minimal traces support compliance verification only (pattern/score/integrity), not user-level UX replay.

These tools turn the trace from a log into an actual design feedback and compliance system.

## Status and Open Questions

This is a design requirement, not yet implemented. The exact schema will evolve during prototyping.

**Key constraints:**

- Trace must be generated _during_ resolution, not reconstructed afterward (otherwise can't be trusted)
- Trace generation must be fast enough not to slow resolution (target: <5ms overhead for full trace)
- Privacy controls must be enforced at generation time, not applied post-hoc

**Open questions:**

- Exact schema for pattern score breakdowns (may vary by pattern type)
- Storage backend (time-series DB? Object storage? SQL?)
- Retention enforcement mechanism (automated downgrade/deletion)
- Key rotation strategy for tamper-evident signatures

See: [[open-questions.md]]

## Relationship to Other Concepts

- Produced by [[Resolution]] for every render as a trace artifact (at minimum: lightweight header + aggregate counters; full traces emitted in locked mode and by sampling/triggers)
- References [[Forces]], [[Patterns]], [[Pattern Language]], [[Capabilities]], [[Intent Graph]]
- Essential for [[Resolution#Locked Policy Mode|locked policy mode]] compliance
- The primary artifact designers use to tune patterns and force models
- Analogous to compiler output logs, Kubernetes reconciliation events, or database query plans
