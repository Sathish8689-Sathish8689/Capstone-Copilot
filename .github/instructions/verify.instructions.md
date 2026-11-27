---
name: Verification Workflow Guidance
description: Use for Phase 7 code and output-document verification. Require executed evidence, requirements traceability, read-only document assessment before edits, and explicit fix approval.
---
# Verification Workflow Guidance

- Verify the current implementation and a clearly identified final output document against the current approved requirements.
- Re-read current source artifacts and inspect the actual project; prior reports and test results may be stale.
- Generate tests in the existing framework for meaningful unit, integration, regression, failure, boundary, and acceptance-criterion behavior. Do not inflate counts with trivial tests.
- Execute checks before reporting success. Record exact commands/results and distinguish pass, fail, blocked, and not run.
- Review output documents read-only first. Report missing/incorrect sections, placeholders, contradictions, links, formatting, and exact locations before modifying the document.
- Never expose secrets; do not open or print `.env` values. Use disposable test data and never run destructive operations against user data.
- Do not modify production code or output documents until findings are presented and the user approves specific fixes.
- Do not invent coverage targets, accepted requirements, or security/performance claims. Surface traceability gaps and unavailable tooling.
- The user checklist says “0/15” while enumerating 18 items; track all 18 and note the discrepancy.
- Do not commit or create a PR during verification unless separately requested.
