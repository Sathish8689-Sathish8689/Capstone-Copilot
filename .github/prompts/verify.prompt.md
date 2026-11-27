---
name: Verify
description: Run Phase 7 verification for the implementation and its final output document against approved requirements.
argument-hint: "Provide the application path and final output document, or identify them in the approved implementation plan."
agent: Verification
---
Run Phase 7. Re-read current requirements, architecture, design review, implementation plan, implementation report, and Phase 6 findings. Locate the actual current codebase and final output document. Review/add relevant unit, integration, regression, negative, boundary, and error-path tests using the existing framework; run the actual project checks and record exact results. Assess the output document read-only and report its section-level findings before making any document edits. Create `artifacts/07-verify/verification-report.md`; do not claim unrun checks passed. The source prompt says “0/15” but lists 18 checklist items: track all 18 and record this discrepancy. Do not edit production code or the output document until findings are presented and the user approves specific fixes. Follow the [Verification agent](../agents/verification.agent.md) and [Phase 7 skill](../skills/07-verify/SKILL.md).
