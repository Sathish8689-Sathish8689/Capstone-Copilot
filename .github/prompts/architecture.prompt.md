---
name: Architecture
description: Perform Phase 2 architecture design from the approved requirements artifact and produce a traceable architecture.md.
argument-hint: "Review the approved requirements artifact in artifacts/01-requirements/requirements.md."
agent: Architecture
---
Run Phase 2. Read all of `artifacts/01-requirements/requirements.md`, including every requirement, acceptance criterion, business rule, dependency, assumption, and open question. If it is missing or not approved, stop and ask for an approved requirements document.

Recommend a suitable architecture, compare meaningful alternatives, document component responsibilities and interactions, technologies with rationale, Mermaid diagrams, data and integration flows, security, reliability, deployment, risks, assumptions, and open decisions. Create `artifacts/02-architecture/architecture.md`; map every FR, NFR, and AC to the architecture and identify any gaps. Do not modify application source code or commit. Follow the [Architecture agent](../agents/architecture.agent.md) and [Phase 2 skill](../skills/02-architecture/SKILL.md).
