---
name: Agentic SDLC Orchestrator
description: Start or resume the complete eight-phase Agentic SDLC. The orchestrator dispatches each phase agent in sequence and pauses for human approval at every gate.
argument-hint: "Start/resume the pipeline; provide the Phase 1 story source or implementation repository/output-document path if needed."
agent: Agentic SDLC Orchestrator
---
Start or resume all eight phases in sequence using the current phase artifacts and persistent run-state. Dispatch the Requirements, Architecture, Design Review, Implementation Planning, Implementation, Code Review, Verification, and Pull Request agents in order. Automatically continue to the next agent after the human explicitly approves the current deliverable; do not make the user invoke each phase manually.

Do not treat this invocation as blanket approval. Pause at each phase boundary, before implementation scope, before remediation, and before each commit/push/PR action. Stop for unresolved decisions, failed checks, missing code/evidence, or missing Git/GitHub access. Record progress in `artifacts/orchestration/run-state.md`. Do not merge or self-approve. Follow the [SDLC Orchestrator agent](../agents/sdlc-orchestrator.agent.md) and [orchestration skill](../skills/sdlc-orchestrator/SKILL.md).
