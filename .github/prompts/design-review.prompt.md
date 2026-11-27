---
name: Design Review
description: Run a structured pre-implementation review of architecture.md against the approved requirements and record findings.
argument-hint: "Review the architecture and requirements artifacts in artifacts/01-requirements and artifacts/02-architecture."
agent: Design Review
---
Run Phase 3. Read the entire approved `artifacts/01-requirements/requirements.md` and complete `artifacts/02-architecture/architecture.md`. Identify evidence-based risks, gaps, inconsistencies, and improvement recommendations; verify every FR, NFR, and AC. Create `artifacts/03-design-review/design-review.md` with severity, impact, recommendation, and disposition. Correct only clear factual issues or changes explicitly approved by the user. Cross-check the review and architecture; do not modify application source code or commit. Follow the [Design Review agent](../agents/design-review.agent.md) and [Phase 3 skill](../skills/03-design-review/SKILL.md).
