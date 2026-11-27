---
name: Architecture Artifact Guidance
description: Use when creating or editing the Phase 2 architecture artifact. Keep decisions traceable to approved requirements, surface assumptions, and validate complete requirement coverage.
applyTo: "artifacts/02-architecture/*.md"
---
# Architecture Artifact Guidance

- Treat the approved `artifacts/01-requirements/requirements.md` as the source of truth; do not silently add product requirements.
- Preserve every requirement and acceptance-criterion ID in a traceability matrix.
- Separate confirmed requirements, architecture recommendations, assumptions, and pending decisions.
- Explain technology choices in relation to stated requirements; label choices provisional when platform, team, scale, provider, or policy details are unknown.
- Use Mermaid for architecture and sequence diagrams. Keep diagrams syntactically valid and consistent with the written component boundaries and flows.
- Identify external systems and security boundaries. Never design the application to store raw payment card data unless requirements and compliance review explicitly require it.
- Do not claim numeric performance, availability, or compliance targets that are absent from requirements.
- Keep Phase 2 focused on architecture; do not implement application code.
