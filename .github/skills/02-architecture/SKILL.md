---
name: 02-architecture
description: 'Run Phase 2 Architecture Design from an approved requirements.md. Use to review all requirements, recommend and validate a system architecture, create Mermaid diagrams, and write architecture.md.'
argument-hint: 'Review artifacts/01-requirements/requirements.md and produce artifacts/02-architecture/architecture.md.'
---
# Phase 2: Architecture Design

## Goal
Produce a technically feasible, reviewable architecture that traces back to every requirement in the approved requirements artifact and provides a clear foundation for implementation planning.

## Procedure
1. **Check the source.** Read all of `artifacts/01-requirements/requirements.md`. Confirm its status is approved. If the file is absent, unreadable, incomplete, or unapproved, stop and ask for the approved artifact.
2. **Inventory requirements.** Record every FR, NFR, AC, business rule, dependency, assumption, and open question. Keep an ID checklist while designing.
3. **Analyze constraints.** Identify the system boundary, users, workflows, external integrations, data ownership, security boundaries, failure cases, and operational needs. Distinguish explicitly stated requirements from architecture decisions.
4. **Recommend the architecture.** Select an architecture style and patterns proportionate to known constraints. Describe alternatives and tradeoffs for consequential choices. Mark recommendations provisional when platform, workload, provider, team, region, or targets are unspecified. Do not invent missing product behavior.
5. **Design components and flows.** Define each major component's responsibilities, inputs, outputs, dependencies, and communication contracts. Include component and end-to-end flow diagrams using Mermaid. Cover normal, failure, retry, and reconciliation paths where relevant.
6. **Create the artifact.** Create or update `artifacts/02-architecture/architecture.md` using [the template](./assets/architecture-template.md). Include every section in the template and all deliverables requested by the phase.
7. **Validate coverage.** Map each FR, NFR, and AC ID to a component, interaction, or architectural control. Identify unresolved design gaps and requirement dependencies. Verify the diagrams agree with the text and all requirement IDs from the source appear in the coverage matrix.
8. **Report.** Summarize the recommended style, key provisional decisions, artifact path, open questions, and any coverage gaps. Do not modify application source code or commit the artifact unless separately requested.

## Completion criteria
- The entire approved requirements document was reviewed.
- The architecture explains the system structure, component boundaries, data flows, external integrations, security, reliability, scalability, deployment, and technology rationale.
- Every FR, NFR, and AC is traceably addressed or explicitly marked as an unresolved gap.
- Assumptions, risks, alternatives, and decisions requiring confirmation are visible.
- `artifacts/02-architecture/architecture.md` is internally consistent and ready to guide implementation planning.
