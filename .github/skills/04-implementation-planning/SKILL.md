---
name: 04-implementation-planning
description: 'Create a prioritized, dependency-ordered implementation roadmap from the reviewed architecture and design review. Use to identify prerequisites, blockers, implementation tasks, and verification coverage before coding.'
argument-hint: 'Review the complete Phase 2 architecture, Phase 3 design review, and approved requirements.'
---
# Phase 4: Implementation Planning

## Goal
Create a traceable, prioritized roadmap that orders work by dependencies, carries unresolved design decisions as explicit blockers, and maps every requirement to implementation and verification tasks.

## Procedure
1. Read the complete design review, architecture, and approved requirements.
2. Record artifact status. A reviewed but unapproved architecture means the plan is a draft and production implementation is gated.
3. Translate architecture components, integrations, data, security, operations, and NFR-006 quality gates into bounded tasks with IDs, priorities, prerequisites, deliverables, and verification evidence.
4. Carry forward all open review findings and decisions. For each blocker state affected tasks, impact, and evidence needed to clear it.
5. Order tasks by dependencies and identify tasks that can run in parallel only after shared contracts are approved.
6. Map all FR, NFR, and AC IDs to implementation and test tasks. Do not imply unresolved behavior is accepted.
7. Create or update `artifacts/04-implementation-planning/impl-plan.md` from [the template](./assets/implementation-plan-template.md).
8. Cross-check task coverage, statuses, design review dispositions, and architectural scope. Do not write application code or commit unless requested.

## Completion criteria
- Full source artifacts were reviewed.
- Tasks have explicit priority, dependency, status/blocker, and completion evidence.
- All open decisions are visible and block the affected work.
- Every requirement and acceptance criterion has implementation and verification coverage.
- The plan introduces no unapproved technology or architecture change.
