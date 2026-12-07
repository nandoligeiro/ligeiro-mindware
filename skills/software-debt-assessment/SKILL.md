---
name: software-debt-assessment
description: Diagnose technical, cognitive and intent debt when software changes are slow, risky, poorly understood or lack business rationale; assess AI-assisted development and prioritize evidence-based remediation. Do not activate for routine implementation without a debt assessment need.
---

# Software debt assessment

## Scope
Treat the three dimensions as overlapping diagnostic lenses, not a universal taxonomy. Technical debt concerns structural costs of future changes; cognitive debt concerns missing understanding of behavior; intent debt concerns missing rationale and business constraints.

## Workflow
1. Establish the change or business capability being blocked, scope, stakeholders and expected outcome. Identify missing inputs without inventing facts.
2. Collect authorized evidence: change history, coupling, tests, incidents, delivery timelines, ADRs, domain rules and interviews. Consider non-debt bottlenecks such as approvals, scope changes and external dependencies.
3. Assess each dimension independently using [the assessment rubric](references/rubric.md). Distinguish observation, inference and unknown. Cite paths or stakeholder evidence; never infer legal intent from code alone.
4. Estimate impact using observed change effort, risk, recurrence and business criticality. Separate measured costs from estimates. Do not equate AI-generated code with debt automatically.
5. Propose targeted interventions: technical — characterize behavior and refactor incrementally; cognitive — walkthroughs, pairing, failure-mode exercises and reviewed tests; intent — recover rule provenance with domain owners, validate examples, record business decisions and architectural ADRs separately.
6. Prioritize by evidence, impact, risk and effort, not a fixed ordering of debt types. Assign owners, acceptance evidence and a review date. Require human approval for production changes and ambiguous business rules.
7. Return the report below. Do not execute changes unless separately authorized.

## Output contract
- Scope, intended change and constraints.
- Evidence table: finding, dimension(s), evidence, confidence, impact, status.
- Alternative explanations and unanswered questions.
- Prioritized remediation: action, owner role, effort estimate or unknown, acceptance evidence, dependency.
- Baseline and follow-up metrics; explicitly label proxies.
- Decision: proceed, investigate or escalate; explain why.

## Exit criteria
Every confirmed finding is traceable to evidence; unknowns remain explicit; recommendations have verifiable acceptance criteria; no private material or unsupported regulatory claims are exposed.

## Provenance
Conceptual inspiration: Exímia's exposition on technical, cognitive and intent debt, supplied for study. The workflow and rubric are original operational synthesis; no source document is redistributed.
