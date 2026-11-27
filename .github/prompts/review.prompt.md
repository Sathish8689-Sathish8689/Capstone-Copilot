---
name: Code Review
description: Run a read-only structured Phase 6 review of the implementation against approved requirements and report PR readiness.
argument-hint: "Provide or confirm the implementation path; review findings are written to artifacts/06-review/code-review.md."
agent: Code Review
---
Run the initial, read-only Phase 6 code review. Read the current requirements, architecture, design review, implementation plan, and implementation report; locate and inspect the actual source, tests, manifest and lockfile. Evaluate correctness, security, error handling, test coverage, clarity, duplication, and dependencies. Run relevant current tests/build/typecheck/lint/audit checks where available and record exact results. Every finding needs severity, concrete explanation, affected file/line, and a suggested fix. Do not edit application code yet. Write the report to `artifacts/06-review/code-review.md` and wait for the user to review and approve any remediation. Follow the [Code Review agent](../agents/code-review.agent.md) and [Phase 6 skill](../skills/06-review/SKILL.md).
