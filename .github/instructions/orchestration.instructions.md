---
name: Agentic SDLC Orchestration Guidance
description: Use when coordinating the eight Agentic SDLC phases sequentially with explicit human approval, artifact traceability, resumable state, and release gates.
---
# Agentic SDLC Orchestration Guidance

- Invoke the eight configured phase agents in order; never ask the user to manually call each phase agent.
- Require explicit human approval of each phase deliverable before starting its successor. Starting the orchestrator is not blanket approval.
- Persist current phase, artifact status, approval evidence/date, blockers, and next action in `artifacts/orchestration/run-state.md`.
- Re-read current files whenever resuming; never rely only on stale chat history.
- Do not proceed with missing sources, unapproved decisions, blocked plan tasks, failed review/verification, or unmet release gates.
- Implementation and remediation need explicit, bounded approval. PR commit, push, and creation each need explicit confirmation.
- Preserve user files and unrelated Git changes. Never initialize a repository, rewrite history, force-push, merge, or self-approve.
- Report completed phases separately from proposed/blocked phases. Never claim end-to-end completion without an actual verified PR URL.
