# Code Review

- **Status:** Complete
- **Review date:** 2026-11-20
- **Implementation path:** `C:\Users\Munisathish_Mallu\Desktop\To Do list`
- **Requirements:** [requirements.md](../01-requirements/requirements.md) (Approved, last updated 2026-11-17)
- **Architecture/review/plan baseline:** [architecture.md](../02-architecture/architecture.md) (reviewed draft; owner decisions pending, 2026-11-17); [design-review.md](../03-design-review/design-review.md) (review complete; owner decisions pending, 2026-11-17); [impl-plan.md](../04-implementation-planning/impl-plan.md) (Draft; production gated, 2026-11-17)
- **Implementation report:** [implementation-report.md](../05-implementation/implementation-report.md) (Complete for reported local scope, dated 2026-11-18)
- **Git status/diff:** Unavailable; the implementation folder is not a Git repository.
- **Application files modified during initial review:** No. Build verification regenerated build output.

## Overall Summary

The implementation is available and was reviewed directly. The reported automated tests, typecheck, and build pass in this review. A current dependency audit reports no vulnerabilities, which does not reproduce the six high-severity development-tool findings recorded in the 2026-11-18 implementation report.

**PR readiness is Not ready.** The current approved requirements still require in-app, email, push, and SMS reminders (FR-008/AC-005). The implementation only has a working in-app adapter: email and push adapters log placeholder deliveries and return success, while SMS is unsupported. The implementation report says SMS was removed by a user decision, but the approved requirements and gated architecture/plan were not updated, and the report itself says G-01/D-18 remain outstanding. Browser-based acceptance tests are also absent.

## Findings

### Critical and High

| ID | Severity | File and line | Requirement/task | Finding and impact | Concrete fix | Status |
| --- | --- | --- | --- | --- | --- | --- |
| CR-001 | High | `server/src/notifications/adapters.ts:4,35-36`; `server/src/tasks/schemas.ts:59` | FR-008, AC-005; D-02/T-036 | Reminder delivery does not meet the approved channel requirement. `CHANNELS` has no SMS channel, and the email/push placeholder adapter only logs `fake_delivery` and resolves successfully, after which the dispatcher records a successful delivery. Users therefore receive neither email nor push reminders, and SMS cannot be selected. The reported decision to remove SMS has not been incorporated into the approved requirements; email/push providers are also explicitly unimplemented. | Do not represent placeholder sends as delivered. Before release, formally update and reapprove requirements/architecture/plan for any removed channel, then configure real email and push adapters; implement SMS and a verified destination if it remains in scope. Add adapter contract tests that prove delivery or explicit failure. | Open |

### Medium and Low

| ID | Severity | File and line | Requirement/task | Finding and impact | Concrete fix | Status |
| --- | --- | --- | --- | --- | --- | --- |
| CR-002 | Medium | `server/src/auth/routes.ts:29-31`; `server/src/auth/rateLimit.ts:8-35`; `server/test/auth.test.ts:45-70` | NFR-002; T-014 | The original combined IP/email key allowed email rotation to bypass IP throttling and allowed stale entries to accumulate. | Enforce independent account and IP limits, expire stale buckets independently of key reuse, and bound storage. Use shared limiter state if deployed with multiple processes. | **Fixed and verified 2026-11-20:** see Approved Remediation below. |
| CR-003 | Low | `client/src/App.tsx:43` | FR-018, AC-011 | The initial session check suppresses every error. Network failures and server errors are treated like an ordinary unauthenticated session, so users see the login page without an explanation or retry path. | Treat an expected 401 as signed out, but display a retryable error for network and server failures. | Open |

## Review Checklist

| Review area | Outcome | Evidence / limitation |
| --- | --- | --- |
| Correctness and requirements | Issues | Server CRUD, search/filter/sort, calendar data, dashboard, archive, and recurrence paths are implemented and covered by server tests. FR-008 remains unmet as detailed in CR-001; requirements and implementation decisions are not aligned. |
| Security and secrets | Issues | Authentication, CSRF, ownership checks, parameterized SQL, validation, password hashing, and security headers are present. CR-002 is fixed; the limiter remains in-memory/per-process. `.env` was not opened; only `.env.example` was inspected. Production proxy/cookie settings and deployment were not validated. |
| Error handling | Issues | API error envelope is present. CR-003 suppresses initial-session errors; notification polling also silently retries after failures. |
| Test coverage | Gaps | 55 server tests pass after CR-002 remediation. No browser end-to-end coverage for AC-001–AC-012, real provider contract tests, viewport/device verification, or separate worker-mode smoke test was found/reported. |
| Code clarity | Pass | Module boundaries and typed request validation are generally clear. |
| DRY / duplication | Pass | No material duplication defect identified in the reviewed paths. |
| Dependency safety | Pass | Current `npm audit --json` reports 0 vulnerabilities. This differs from the older audit result in the implementation report. |

## Verification

| Check | Exact command | Result |
| --- | --- | --- |
| Tests | `npm test` | Passed after CR-002 fix: 6 test files, 55 tests. |
| Lint | Not run | No lint script or configured linter is present in the project manifests. |
| Typecheck/build | `npm run typecheck`; `npm run build` | Both passed for server and client. |
| Dependency audit | `npm audit --json` | Passed: 0 critical, high, moderate, or low vulnerabilities. |
| Git status/diff | `git -C 'C:\Users\Munisathish_Mallu\Desktop\To Do list' status --short` | Unavailable: target folder is not a Git repository, so status/diff could not be verified. |

## Missing Test Cases

- Browser-level flows for task creation/edit/delete, checklist/subtasks, reminders, categories, authentication/session expiry, settings, notifications, and destructive-action confirmation (AC-001–AC-012).
- Provider contract tests verifying a real email/push delivery and ensuring failures are not recorded as sent; SMS coverage if it remains in approved scope.
- Responsive viewport and supported browser/device verification for NFR-001.
- A smoke test for standalone `npm run worker` mode and for production proxy/cookie configuration.
- Initial-session UI tests for network and server errors.

## Recommended Fixes

1. Resolve CR-001 and the artifact gate: update/reapprove the requirements and downstream artifacts for the reported channel decisions, or implement all currently approved channels. Do not treat placeholder adapters as successful delivery.
2. **Complete:** Hardened login throttling and limiter-state cleanup (CR-002). Shared state remains needed for multi-process deployments.
3. Surface initial-session network/server failures with a retry path (CR-003).
4. Complete the planned browser acceptance and operational checks before PR readiness is reassessed.

## Approved Remediation

| Finding | Human approval/reference | Change made | Verification |
| --- | --- | --- | --- |
| CR-002 | User approval on 2026-11-20 to fix CR-002 and authorize a scoped T-014 exception | Added independent IP/account limits, stale-key sweeping, and bounded storage; added regression tests and updated README wording. | `npm test`: 55/55 passed; `npm run typecheck`: passed; `npm run build`: passed. |

## PR Readiness

**Recommendation:** Not ready

**Rationale:** CR-001 is an open High finding against approved FR-008/AC-005. Formal architecture/design/implementation-plan approval and requirement updates are still outstanding according to the current artifacts. Required browser acceptance coverage and deployment/worker checks are also incomplete. Passing unit tests, typecheck, build, and the current dependency audit do not resolve these gaps.

## Review Limitations and Follow-up

- The implementation is outside the current workspace and is not a Git repository; no change history or diff could be checked.
- No browser session, external reminder provider, deployment environment, or supported-device matrix was available for validation.
- The architecture and implementation plan are drafts with owner decisions pending. The implementation report records decisions in chat but says it did not update the approved artifacts or clear G-01/D-18.
- At initial review, no application source had been changed. CR-002 was later fixed under the user's scoped approval; CR-001 and CR-003 remain open pending approval/remediation.
