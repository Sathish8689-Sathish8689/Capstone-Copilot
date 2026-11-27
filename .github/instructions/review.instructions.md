---
name: Code Review Workflow Guidance
description: Use for Phase 6 structured implementation reviews, evidence-based findings, approved remediations, and PR-readiness assessment.
---
# Code Review Workflow Guidance

- Use the latest approved requirements as the source of truth and review the actual current implementation, not just its report.
- The first review pass is read-only for application code. Write findings only to the Phase 6 review artifact.
- Record each issue with severity, precise file/line evidence, impact, requirement/task reference when relevant, and a concrete fix.
- Review correctness, security, errors/failure paths, tests, readability/complexity, duplication, and dependency safety.
- Re-run current tests and dependency checks when possible; never treat old audit output as current. Record exact commands and results.
- Handle missing code, empty repositories, non-Git directories, unavailable tooling, and inaccessible paths as explicit review limitations; do not claim readiness without evidence.
- Do not expose secrets. Never print `.env` values or credential material; redact suspected secret locations.
- Wait for explicit approval of specific fixes before editing application source. Preserve unapproved/unrelated changes and do not commit or create a PR in this phase.
- After approved fixes, review the diff, rerun relevant tests, update finding dispositions, and reassess PR readiness.
