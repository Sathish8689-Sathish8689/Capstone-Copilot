---
name: 06-review
description: 'Run a structured senior-engineer code review against approved requirements. Use for correctness, security, error handling, tests, code clarity, DRY, dependency safety, and pull-request readiness; apply fixes only after human approval.'
argument-hint: 'Review the current implementation against requirements.md and write code-review.md.'
---
# Phase 6: Code Review

## Goal
Find and document actionable implementation risks before PR creation, validate evidence using the current code and tools, and make approved fixes only after the user reviews the findings.

## Procedure
1. Read the current approved requirements, architecture, design review, implementation plan, and implementation report. Record versions/dates/status and any mismatch between implementation claims and approved artifacts.
2. Locate the real implementation path. Prefer the current workspace; use an external path only when explicitly identified and accessible. If code is unavailable, stop with review status `Blocked` or `Documentation-only`; never infer code quality from a report.
3. Inspect source, tests, configuration, package manifests/lockfiles, README and Git diff/status when available. Exclude generated/dependency directories. Never expose secret contents or open `.env` files.
4. Perform a structured review:
   - Correctness and requirement/acceptance-criterion coverage.
   - Security, secret handling, authz, input validation, data exposure, and dependency risk.
   - Error handling for API failures, not-found, malformed/empty input, empty repositories, and worker/provider failures.
   - Happy-path, negative, boundary, concurrency, integration, and UI test coverage.
   - Clarity, complexity, duplication, and maintainability.
   - Build, deployment, operational, and PR risks.
5. Use evidence from current code. Each finding must include severity (Critical/High/Medium/Low), exact file and line, explanation/impact, requirement reference when applicable, and a concrete proposed fix. Keep missing tests and lower-priority recommendations distinct from confirmed defects.
6. Inspect available scripts and run applicable tests, typecheck/build, lint if configured, and current dependency audit. Record exact commands and results. Do not install, update, deploy, migrate, or run destructive commands in review-only mode. If Git metadata is absent, state that status/diff could not be verified.
7. Write the review to `artifacts/06-review/code-review.md` using [the template](./assets/code-review-template.md). Include the checklist, overall summary, critical/high issues, missing tests, dependency results, and a PR readiness recommendation.
8. Stop for user review. Do not edit application code during the initial review, even if fixes are obvious. After the user explicitly approves selected fixes, apply only those, run relevant checks again, and update the report with disposition and evidence.
9. Do not commit or create a PR; hand that work to Phase 8.

## Severity guidance
- **Critical:** severe exploit, broad compromise, catastrophic data loss, or fundamental application compromise.
- **High:** major requirement failure, likely security incident, persistent data corruption/loss, or serious production defect.
- **Medium:** bounded but material bug, resilience gap, or missing test that could allow a regression.
- **Low:** localized maintainability, clarity, or minor usability issue.

## PR readiness
Recommend **Not ready** when any Critical/High finding remains, required coverage is missing, core checks are failing/unavailable without an accepted explanation, dependency risk is unresolved, or source/diff cannot be reviewed. Recommend **Ready with caveats** only when no Critical/High issue remains and limitations are explicit. Do not call it ready solely because tests pass.
