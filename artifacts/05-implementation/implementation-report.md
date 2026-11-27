# Implementation Report

- **Status:** Complete for the approved local application scope (see Known Gaps for what is not covered)
- **Plan task ID(s):** T-003 (decision recorded below), T-010–T-014, T-020–T-026, T-030–T-034, T-040–T-045, plus partial T-050, T-051, T-060–T-062 and T-064 (automated server tests only). Not done: T-002, T-035 (Web Push/PWA), T-036 (SMS, removed from scope), T-052, T-053, T-063, T-065, T-066.
- **Approval reference:** User message 2026-11-18: "approved and create a project code implementation in the folder path `C:\Users\Munisathish_Mallu\Desktop\To Do list`", followed by an interactive confirmation of decisions D-01–D-16 (below) and "Approve all" for the install, typecheck, test, build and smoke-test commands.
- **Architecture/design-review baseline:** [architecture.md](../02-architecture/architecture.md) (Reviewed draft), [design-review.md](../03-design-review/design-review.md), [impl-plan.md](../04-implementation-planning/impl-plan.md) (Draft, last updated 2026-11-17); requirements KAN-2 Approved. The architecture, review and plan documents were **not** edited. The decisions below were recorded by the user in chat only and still need to be written back into those artifacts (D-18).
- **Date:** 2026-11-18

## Approved Scope

Application code in `C:\Users\Munisathish_Mallu\Desktop\To Do list` (outside this artifacts workspace). Decisions confirmed by the user:

| Decision | Choice |
| --- | --- |
| D-12 Stack | TypeScript, Express API, React SPA, SQLite (via built-in `node:sqlite`); schema kept portable to PostgreSQL. Deviates from the recommended PostgreSQL because none is installed locally. |
| D-12 Providers | In-app notifications real; email and push behind the adapter interface with console placeholder providers. |
| D-01, D-11 Login | Required; single account seeded from environment variables; password change; no email verification; no recovery flow. |
| D-02 SMS | Removed from scope (no phone number in the profile). |
| D-03, D-06 | Daily/weekly/monthly; next occurrence generated on completion; delete removes one occurrence; reminders cancelled on complete/archive/delete and recalculated on due or time-zone change. |
| D-04, D-05, D-07, D-08, D-10, D-15, D-16 | One category per task; one-level subtasks excluded from dashboard counts; checklist items are simple ticks; archived counts as completed; overdue = pending, not archived, due before now; date and time due; search covers title, description, subtasks, category; notifications link to a task; permanent delete with confirmation. |
| D-09 | Claim/lease pattern for the worker (recommended in DR-009; applied). |

Items I chose without an explicit decision (flag for review): reminder lead time capped at 30 days; maximum 5 delivery attempts per channel with exponential backoff (30 s doubling, capped at 1 h); reopening a completed task re-arms its still-future reminders; notifications are created for due reminders and for generated recurring occurrences; login lockout after 5 failures per email/IP for 15 minutes; 24 h session TTL; checklist items are not searched.

## Requirements and Acceptance Criteria

| ID | Evidence (code / test) | Result |
| --- | --- | --- |
| FR-001, AC-001 | `tasks/service.ts` create/update/get; `tasks.test.ts` "creates, views, edits, completes and reopens" | Automated test passed |
| FR-002, AC-002 | delete cascade; UI confirm dialog; `tasks.test.ts` permanent delete | Passed (UI confirm not browser-tested) |
| FR-003 | status toggle; `tasks.test.ts` | Passed |
| FR-004, AC-003 | attributes and validation; `tasks.test.ts` | Passed |
| FR-005 | `tasks/categories.ts`; `tasks.test.ts` categories | Passed |
| FR-006, FR-007, AC-004 | subtasks and checklist; `tasks.test.ts` | Passed |
| FR-008, AC-005 (reminders) | `worker/dispatcher.ts`, `tasks/reminders.ts`; `worker.test.ts` | Passed for in-app; email/push only reach placeholder adapters; SMS out of scope |
| FR-009, AC-005 (recurrence) | `tasks/recurrence.ts`; `recurrence.test.ts` including DST | Passed |
| FR-010–FR-012, AC-006 | `listTasks`; `tasks.test.ts` search/filter/sort | Passed |
| FR-013, AC-007 | list page and `CalendarPage.tsx`; date-range API tested | API passed; calendar UI built and typechecked only |
| FR-014, AC-008 | `dashboard()`; `tasks.test.ts` | API passed; UI built only |
| FR-015, AC-009 | archive/restore; `tasks.test.ts` | Passed |
| FR-016, FR-017, AC-010 | `profile.ts`; `auth.test.ts` | API passed; UI built only |
| FR-018, AC-011 | error envelope, validation details, notifications, toasts | API passed; toasts and inline errors built only |
| FR-019, NFR-002, AC-012 | sessions, CSRF, rate limit, ownership checks, helmet/CSP; `auth.test.ts`, ownership and injection tests | Server passed |
| NFR-001 | responsive CSS (grid breakpoints at 720 px) | Not verified on real devices or viewports |
| NFR-003 | No performance, availability or volume targets asserted | N/A |

## Changes Made

All files were created new under `C:\Users\Munisathish_Mallu\Desktop\To Do list` (no pre-existing files changed; the folder was empty).

| File | Change | Related requirement/task |
| --- | --- | --- |
| `package.json`, `.gitignore`, `.env.example`, `README.md` | Workspace root, scripts, config template, setup/behavior/limitations docs | T-010, T-011 |
| `server/src/config.ts`, `logger.ts`, `errors.ts`, `http.ts`, `context.ts`, `app.ts`, `index.ts` | Config, structured logging, error envelope, request IDs, auth/CSRF middleware, security headers, static hosting | T-011, T-013, T-050 |
| `server/src/db.ts` | Versioned migrations with rollback; `schema_migrations` | T-012 |
| `server/src/auth/*`, `profile.ts` | Seeded account, scrypt hashing, sessions, CSRF, login rate limit, profile/preferences/password | T-014, T-026, FR-016, FR-017, FR-019 |
| `server/src/tasks/*` | Task, subtask, checklist, reminder, category, archive, dashboard, search/filter/sort, recurrence, reminder lifecycle | T-020–T-025, T-030, T-031, FR-001–FR-015 |
| `server/src/notifications/*`, `worker/*` | Adapters, notification feed, claim/lease dispatcher with retry/backoff, worker loop, heartbeat, standalone entry | T-032–T-034, T-051 (partial), FR-008, FR-018 |
| `server/test/*.test.ts` | 52 automated tests | T-060–T-062, T-064 (partial) |
| `client/*` | Login, task list/editor, calendar, dashboard, settings, notification bell, toasts, theming, responsive CSS | T-040–T-045 |
| `artifacts/05-implementation/implementation-report.md` | This report (replaces the earlier blocked-status version) | Phase 5 |

Copilot features used: Copilot Agent Mode (CLI) for multi-file creation and test/build iteration. No Inline Chat or completions.

## Review Notes

- Self-review of the diff for scope, security and edge cases. Two defects were found during verification and fixed: wrong relative imports in `profile.ts` (caught by typecheck) and a session cookie `expires` derived from the application clock (caught by tests; now `maxAge`).
- Security measures present: scrypt hashing with per-password salt; equalized login timing for unknown emails; HttpOnly, SameSite=Strict, optionally Secure cookies; CSRF header token compared in constant time; hashed session tokens at rest; per-user ownership predicate on every query (404 on foreign ids); parameterized SQL only, with sort columns chosen from a fixed allowlist and LIKE wildcards escaped; zod validation on all inputs; JSON body limit 100 kB; helmet headers and a self-only CSP; `Cache-Control: no-store` on the API; no secrets in source (`ADMIN_PASSWORD` has no default); logs exclude emails, tokens and passwords.
- `npm audit` reports 6 high-severity findings, all from a picomatch ReDoS in dev-time tooling (vite, vitest and their transitive dependencies). The suggested fix downgrades vite to a breaking version, so it was not applied. No runtime server dependency is affected. Revisit when patched versions are released.
- Installed versions are newer than the architecture's examples (for example TypeScript 7, Vite 8, Vitest 5, Zod 4, Express 5). Everything typechecks, builds and passes under them.
- The client has not been opened in a browser. Behavior beyond typecheck/build is untested.

## Verification

Working directory: `C:\Users\Munisathish_Mallu\Desktop\To Do list`.

| Check | Exact approved command/action | Result |
| --- | --- | --- |
| Install server deps | `npm install express helmet zod -w server`; `npm install -D typescript tsx vitest supertest @types/node @types/express @types/supertest -w server` | Succeeded |
| Install client/root deps | `npm install react react-dom -w client` (first attempt failed with a transient network error and was retried successfully); `npm install -D vite @vitejs/plugin-react typescript @types/react @types/react-dom -w client`; `npm install -D concurrently` | Succeeded; `npm audit` reports the dev-tooling findings noted above |
| Typecheck | `npm run typecheck` | Passed (server and client). It first failed on the wrong imports in `profile.ts`, which were fixed and rerun |
| Tests | `npm test` | 5 files, 52 tests passed. The first run failed 39 tests because of the cookie `expires` defect; fixed and rerun |
| Build | `npm run build` | Passed; client bundle 251 kB (77 kB gzip) |
| Smoke test | `node server/dist/index.js` with a temporary `DB_PATH`, `ADMIN_PASSWORD` and `PORT=3456`, then `curl` | `/api/health` returned ok with a worker heartbeat; SPA and fallback served with CSP headers; unauthenticated `/api/tasks` returned 401; login succeeded with an HttpOnly cookie; task creation worked; a POST without CSRF returned 403; dashboard counts were correct. Server stopped and temp files removed |
| Lint | Not run | No linter is configured in the project |

## Known Gaps or Follow-up

- **Artifacts not updated:** write the confirmed decisions (D-01–D-12, D-15, D-16) and the SQLite/`node:sqlite` stack choice back into `architecture.md`, `design-review.md`, `impl-plan.md` and `requirements.md` (D-18, T-066), and obtain the formal G-01 approval record.
- **Not implemented:** Web Push subscriptions, service worker and PWA manifest (T-035); SMS (removed from scope); real email/push providers (D-12); password recovery; email verification; deployment pipeline and backups (T-052, T-053, D-14); CI.
- **Not tested:** browser end-to-end tests for AC-001–AC-012 (T-063); cross-device and viewport checks (T-065, D-13); the client UI behavior; a security-focused review beyond the automated tests (T-064); the standalone `npm run worker` mode; production `SECURE_COOKIES`/`TRUST_PROXY` behind a TLS proxy.
- **Known limitations:** search uses `LIKE`, not a full-text index; the login limiter is in memory and per process; time-zone changes do not move stored due instants; monthly recurrence anchors on the previous occurrence's day (Jan 31 → Feb 28 → Mar 28); a completed recurring task that is reopened and completed again does not generate a second occurrence.
- **Not touched:** DR-014 (rendering the Mermaid diagrams, T-002).

## Commit

Not requested. The target folder is not a git repository and no commit was created.

## 2026-11-20 Approved Remediation: CR-002

- **Approval:** User approved fixing CR-002 and authorized the CR-002-only exception to G-01 for T-014 in this session. This does not clear G-01 or approve other pending architecture/design findings.
- **Scope:** Harden login throttling for NFR-002 / FR-019 / AC-012 only.
- **Changes:** Replaced the combined IP/email key with independent IP and normalized-account buckets; stale buckets are swept on limiter operations; storage is capped at 10,000 entries and fails closed for untracked keys at capacity. The account bucket resets after successful authentication; the IP bucket remains until its window expires.
- **Files:** `server/src/auth/rateLimit.ts`, `server/src/auth/routes.ts`, `server/test/auth.test.ts`, `server/test/helpers.ts`, `server/test/rateLimit.test.ts`, and the README login description.
- **Approved validation commands:** `npm test`; `npm run typecheck`; `npm run build`.
- **Results:** `npm test` passed (6 test files, 55 tests); `npm run typecheck` passed; `npm run build` passed. The first run exposed an incorrect expectation in the new storage-capacity test; that test was corrected and the complete suite rerun successfully.
- **Remaining limitations:** The limiter is still in-memory and per-process, as already noted above; distributed deployments need shared rate-limit state.
