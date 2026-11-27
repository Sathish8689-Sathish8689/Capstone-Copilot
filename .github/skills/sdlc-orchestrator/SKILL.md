---
name: sdlc-orchestrator
description: 'Orchestrate the complete eight-phase Agentic SDLC in sequence. Use to invoke the Requirements, Architecture, Design Review, Implementation Planning, Implementation, Code Review, Verification, and Pull Request agents automatically with human approval gates.'
argument-hint: 'Start or resume the eight-phase pipeline; provide a story source when Phase 1 is not complete.'
---
# Agentic SDLC Orchestration

## Goal
Run the eight specialist workflows in sequence from a single orchestration request. Automatically dispatch the next phase after a human approves the current phase output, and persist state so the run can resume after pauses or context changes.

Use [plain-language communication guidance](../../instructions/user-communication.instructions.md) for all user-facing questions, updates, findings, and approval requests, and include it when dispatching specialist agents.

## Phase order
1. **Requirements** — approved story source, clarification, requirements artifact.
2. **Architecture** — complete requirements mapping, proposed architecture and decisions.
3. **Design Review** — evidence-based findings, approved corrections, residual risks.
4. **Implementation Planning** — dependency-ordered tasks, blockers, verification mapping.
5. **Implementation** — only human-approved, unblocked task IDs and recommendations.
6. **Review** — read-only initial review; approved fixes only; current PR readiness.
7. **Verify** — executed code checks and read-only output-document assessment; approved fixes only.
8. **Pull Request** — truthful PR/changelog/reviewer package and confirmed GitHub submission.

## Procedure
1. Read `artifacts/orchestration/run-state.md` if present; otherwise initialize it from [the run-state template](./assets/run-state-template.md). Read current phase outputs and determine the first incomplete/unapproved phase.
2. Identify the story source, implementation path, and final output document where needed. Ask only for required missing inputs; stop if source access or project access is unavailable.
3. Dispatch the current specialist agent by its exact configured name. Do not run phases in parallel. Give it current approved artifacts, bounded scope, current blockers, expected artifact path, and approval context.
4. After the specialist returns, inspect its artifact and evidence. Record status and blockers. Present a compact gate summary and request explicit approval to accept this phase output and proceed to the next phase.
5. If approved, record the approval (verbatim or precise summary, date, scope) in run-state, then automatically dispatch the next phase. If rejected, ask for correction or clarification and do not advance.
6. Preserve specialist-specific gates: Phase 1 requires a permitted source; Phase 2 requires approved requirements; Phase 3 keeps unaccepted recommendations pending; Phase 4 gates blocked tasks; Phase 5 requires approved task scope; Phase 6 initial review is read-only; Phase 7 assesses documents read-only before fixes; Phase 8 separately confirms commit/push/PR.
7. Reconcile cross-phase artifact changes. If a change alters requirements or architecture, route back to the earliest invalidated phase and reapprove downstream artifacts before continuing.
8. Stop if requirements/decisions are unresolved, a task is blocked, Critical/High review findings remain, verification failed, or Git/GitHub access is absent. Continue only after the relevant blocker is resolved and documented.
9. On completion, report all phase statuses and artifact paths. Call the pipeline complete only after Phase 8 verifies the created PR URL; never merge or self-approve.

## Approval model
- The user's initial request starts orchestration and authorizes only the first phase.
- Each phase requires human approval of its output before the orchestrator invokes the next phase.
- Implementation scope, remediation, and publication actions require their own explicit approvals as defined by their phase agents.
- Do not interpret silence, a request to “continue” without clear scope, or approval of a prior phase as approval for production edits or external publication.

## Resumable run-state
Maintain `artifacts/orchestration/run-state.md` with phase status, inputs, outputs, approvals, findings, blockers, and next action. Never write secrets. Read current artifacts before resuming and reconcile user edits; do not overwrite existing run state without reading it.
