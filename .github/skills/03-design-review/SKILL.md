---
name: 03-design-review
description: 'Perform a senior-architect design review of the complete architecture against approved requirements. Use to identify risks and gaps, record findings, correct agreed documentation issues, and validate both artifacts before implementation.'
argument-hint: 'Review the approved requirements and architecture artifacts, then write design-review.md.'
---
# Phase 3: Design Review

## Goal
Complete a structured pre-implementation review of the architecture, document findings and dispositions, and ensure factual corrections or explicitly approved changes are reflected consistently.

## Procedure
1. **Verify inputs.** Read all of `artifacts/01-requirements/requirements.md` and `artifacts/02-architecture/architecture.md`. Stop if requirements are missing/unapproved or architecture is missing.
2. **Review the design.** Evaluate requirement coverage, system boundaries, component responsibilities, data ownership, end-to-end flows, external integrations, transaction and failure semantics, security, performance, scalability, reliability, deployment, observability, and consistency between diagrams and prose.
3. **Check traceability.** Verify every FR, NFR, and AC ID from requirements is represented. Identify coverage gaps separately from unresolved business decisions and missing target values.
4. **Write findings.** Create `artifacts/03-design-review/design-review.md` from [the template](./assets/design-review-template.md). For each finding include severity, evidence, impact, recommendation, and disposition. Never describe a recommendation as an agreed decision without explicit approval.
5. **Apply corrections carefully.** Update architecture only for factual defects or changes the user explicitly approves. Keep unresolved issues as risks/open questions and state their design impact. Do not modify application source code.
6. **Cross-check.** Ensure architecture and review agree on finding dispositions, requirement coverage, diagrams, decisions, and links. Confirm all unresolved risks remain visible.
7. **Report.** Summarize findings, changes, pending decisions, and artifact paths. Do not commit unless separately requested.

## Completion criteria
- The entire architecture and approved requirements have been read.
- Findings are evidence-based, severity-ranked, and actionable.
- Every requirement ID has been checked; gaps are not hidden by aggregate coverage claims.
- Architecture changes are limited to factual or approved corrections.
- The review and architecture are consistent, and unresolved risks are clearly identified.
