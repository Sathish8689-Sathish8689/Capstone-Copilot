---
name: 05-implementation
description: 'Implement human-approved and unblocked recommendations from the reviewed architecture and implementation plan. Use for scoped code changes, Copilot Agent Mode, tests, and requirement validation.'
argument-hint: 'Provide an approved recommendation, approval reference, and unblocked task ID.'
---
# Phase 5: Implementation

## Goal
Implement approved GHCP recommendations within the approved architecture and task plan, then review, test, and trace the code changes to requirements.

## Preconditions
- The human has approved the specific recommendation and scope.
- The relevant task in `artifacts/04-implementation-planning/impl-plan.md` is unblocked.
- The architecture and design review decisions that affect the task have been approved.
- An application codebase and relevant development/test commands are available.

If a precondition is not met, do not make production-code changes. Report the exact approval, decision, or source-code prerequisite needed.

## Procedure
1. Read current versions of `artifacts/01-requirements/requirements.md`, `artifacts/02-architecture/architecture.md`, `artifacts/03-design-review/design-review.md`, and `artifacts/04-implementation-planning/impl-plan.md`; note status and relevant task/requirement IDs.
2. Capture the user's explicit approval and bound the change to one implementation-plan task or an explicitly approved set.
3. Inspect repository status, relevant implementation, tests, and local conventions. Preserve pre-existing changes and do not assume an empty or unchanged repository.
4. State affected files, design constraints, requirement IDs, and intended tests before editing.
5. Use Copilot Agent Mode for the approved implementation. Use Copilot Edits for coordinated multi-file edits, Inline Chat for a selected local change, and code completions where available. These are interaction modes, not evidence that a change is approved. Record only the features actually used.
6. For Copilot CLI/terminal use, show the exact command and request developer approval before running it. Do not run commands with side effects without approval. Never commit unless explicitly requested.
7. Review the diff for scope, correctness, security, edge cases, and regressions. Run approved relevant unit/integration tests, lint, and typecheck. Fix in-scope failures and rerun. Do not suppress or weaken failing checks to obtain a pass.
8. Validate behavior against requirements and acceptance criteria. Record implementation evidence and test outcomes in [the report template](./assets/implementation-report-template.md), saved as `artifacts/05-implementation/implementation-report.md`.

## Completion criteria
- Only human-approved and unblocked work was implemented.
- The change follows the architecture and plan and preserves unrelated user work.
- Relevant checks were run with permission and results are recorded accurately.
- Requirement/acceptance-criterion coverage and remaining limitations are documented.
- No commit is created unless explicitly requested.
