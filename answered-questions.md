# Answered Questions

Questions that were in `open-questions.md` but have been resolved. Kept for the intellectual record.

---

## Resolution — The Runtime Layer

### Is resolution deterministic? Probabilistic? How much variation is acceptable before brand consistency breaks?

**Answered:** April 17, 2026

Resolution has a **two-layer model**:

**Deterministic core (hard decisions):**
- Force activation and weighting
- Layout and information hierarchy
- Which patterns apply at the meta and surface scale
- Which capabilities are surfaced
- Accessibility-critical decisions

Identical inputs → identical outputs. Fully cacheable, auditable, brand-stable.

**Principled soft layer (fine-grain decisions):**
- Exact microcopy (chosen from a defined envelope)
- Micro-spacing (within a defined range)
- Animation timing (within a defined envelope)
- Tone calibration (within brand voice)

Varies within designer-defined bounds — not stochastic, but intentionally flexible.

The answer: deterministic where it matters (core), bounded variance where it doesn't (soft layer). Brand consistency lives in the core. This resolves the apparent tension between "trustworthy" and "adaptive."

See: [[Resolution#Deterministic Core, Principled Soft Layer]]

---

### How do policies compose?

**Answered:** April 17, 2026

Two principles work together:

**Strict ordering across layers (largest-to-smallest):**
Patterns must be applied in scale order: meta → surface → composition → atomic. You cannot decide button color before deciding page purpose. This is non-negotiable.

**Utility scoring within each layer:**
When multiple patterns at the *same* scale could apply, the agent scores them against the active force weighting and selects the best-fit.

The composition model: strict sequence across layers, principled selection within them. Both properties hold simultaneously. No conflict.

When patterns from different authorship levels conflict (universal vs. domain vs. product), product-level patterns take precedence unless the universal pattern is safety/accessibility-critical.

See: [[Pattern Language#Ordering and Scoring]]

---

**Instructions:** Add new answered questions here as they resolve. Include the date and a link to where the answer lives in the vault.
