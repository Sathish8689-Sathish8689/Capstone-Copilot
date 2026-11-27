---
name: Implementation
description: Implement a human-approved, unblocked implementation-plan task, then review and verify the scoped change.
argument-hint: "Provide the approved recommendation, approval reference, and task ID from impl-plan.md."
agent: Implementation
---
Run Phase 5 for the specified implementation-plan task. Re-read the current requirements, architecture, design review, plan, and relevant source files. Confirm the task is unblocked and the exact GHCP recommendation has explicit human approval. If there is no approved scope or application code to modify, stop without making product changes and report the blocker.

Implement only the approved scope, preserve unrelated work, review the diff, execute relevant tests only after approval of the exact terminal commands, and validate against the linked requirements. Record evidence in `artifacts/05-implementation/implementation-report.md`. Do not commit unless explicitly requested. Follow the [Implementation agent](../agents/implementation.agent.md) and [Phase 5 skill](../skills/05-implementation/SKILL.md).
