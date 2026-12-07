# Assessment rubric

Use low, medium, high or unknown independently for each dimension. This is a heuristic, not a validated scoring model.

| Dimension | Low | Medium | High |
|---|---|---|---|
| Technical | Localized change with stable tests | Repeated cross-module edits or workarounds | Frequent regressions or prohibitive change cost |
| Cognitive | Multiple people explain behavior and failure modes | Knowledge concentrated or gaps in critical flows | No available owner can safely explain critical behavior |
| Intent | Rules have validated rationale and owner | Partial provenance or stale rationale | Critical rule cannot be changed safely because rationale is missing |

Unknown means insufficient evidence, not low risk. Confidence is separate: direct reproducible evidence, corroborated testimony or hypothesis. Avoid numerical totals that conceal critical risks.

## Example
A rounding rule is understood technically but has no known provenance. Classify intent as a candidate finding; do not invent a regulation. Recover policy or contract evidence with the domain owner, create characterization tests and obtain approval before changing behavior.

## Follow-up
Track comparable change lead time, investigation and rework effort, critical rules with validated provenance, and critical flows explained by multiple engineers. Record baseline, measurement window and confounders. Documentation volume and generated lines of code are not success criteria.
