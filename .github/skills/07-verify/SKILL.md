---
name: 07-verify
description: 'Verify the implementation and final output document against requirements. Use for unit, integration, regression, dependency, edge-case and document-quality checks, and produce an evidence-based verification report.'
argument-hint: 'Identify the implementation path and the final output document to verify.'
---
# Phase 7: Verify

## Goal
Establish evidence that the implementation behaves against the approved requirements and the final output document is complete and accurate. Produce an honest report; passing tests alone is not sufficient.

## Preconditions
- Current approved requirements are available.
- The implementation path is accessible.
- The final output document is identified by the user or approved plan.

If a source is missing or inaccessible, mark that scope blocked or unverified. If multiple output documents could be intended, ask which one to assess.

## Procedure
1. **Refresh context.** Read current requirements, architecture, design review, implementation plan, implementation report, and code-review findings. Note approval state, known gaps, and chat-only decisions not yet reflected in requirements.
2. **Inspect current project.** Identify source, tests, test framework, package scripts, lockfiles, output artifact, and current Git status/diff if available. Exclude generated/vendor directories and never expose secrets.
3. **Map verification.** Build a checklist from every applicable FR, NFR, and AC. Include prior review findings and high-risk regressions. Use each requirement as expected behavior, not as proof it works.
4. **Review and generate tests.** Inspect existing test coverage, then add focused tests in the project's established framework for uncovered meaningful behavior. Include positive, negative, missing/invalid input, not-found, empty-state/repository where applicable, failure propagation, boundaries, concurrency, and end-to-end flows. Do not edit production code in this stage.
5. **Execute checks.** Run the project's test suite and appropriate integration, regression, typecheck/build/lint, and current dependency audit checks. Inspect commands first and use disposable/test data. Do not install/update dependencies, call external services, run destructive operations, or touch user data without explicit approval. Record exact commands and outcomes. Explain failures before asking approval to fix implementation code; do not weaken tests.
6. **Assess the output document read-only.** Verify required sections, source/implementation accuracy, missing or duplicate/conflicting content, placeholders, formatting, headings, tables, code blocks, grammar, links, references, and examples. Record precise section/line evidence. Report findings before editing the document.
7. **Report.** Create `artifacts/07-verify/verification-report.md` from [the template](./assets/verification-report-template.md). Mark each of the 18 supplied checklist items passed, failed, blocked, or unverified. The prompt's “0/15” label conflicts with its 18 enumerated checks; record this discrepancy and include all 18.
8. **Approved fixes only.** After findings are presented, make only the user-approved test, production-code, or document changes. Rerun affected checks and then the complete relevant suite. Re-review significant changes, update dispositions, and keep actual execution results distinct from recommendations.
9. **Handoff.** State overall verification status, remaining critical issues, and PR readiness. Do not commit or create a PR; Phase 8 owns that step.

## Completion criteria
- Applicable requirements and criteria have explicit verification status and evidence.
- Added tests are executed; results are reported accurately.
- Integration, regression, negative, failure, and boundary coverage gaps are listed.
- Dependency/security/build checks are current or explicitly unverified.
- The final document has a separate, read-only quality assessment before any approved edits.
- The final report includes all 18 checklist items and clearly identifies limitations.
