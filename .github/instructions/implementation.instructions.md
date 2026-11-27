---
name: Implementation Workflow Guidance
description: Use when implementing production code from approved GHCP recommendations and implementation-plan tasks. Enforces approval, scope, user-change preservation, test evidence, and requirement traceability.
---
# Implementation Workflow Guidance

- Re-read current requirements, architecture, design review, and implementation plan before each task; files may have changed since planning.
- Require an explicit human-approved recommendation and an unblocked plan task before changing application code. A recommendation recorded as pending is not approval.
- Inspect repository state and relevant code/tests before editing. Preserve existing user changes and limit edits to approved scope.
- Never invent features or silently resolve open decisions. Stop and request updated approval when prerequisites or architecture change.
- Ask for developer approval of the exact terminal/CLI command before running it. Do not run unapproved destructive, mutating, installation, network, migration, deployment, or commit commands.
- Review diffs and run approved, relevant tests. Report exact commands and observed outcomes; do not claim unrun checks passed.
- Map changes to requirement IDs and acceptance criteria, and record decisions, files, tests, and remaining gaps in the Phase 5 implementation report.
- Do not commit changes unless explicitly requested.
