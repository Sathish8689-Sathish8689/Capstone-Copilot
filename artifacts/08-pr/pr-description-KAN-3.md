# Pull Request: Add KAN-3 Appearance Preferences

> **Status: Submitted for human review under the user's accepted exception.** WCAG 2.2 AA conformance remains unverified and is not claimed. Commit `f8e4f6c` contains the 15 approved application paths on `feature/kan-3-appearance`; the PR targets `master`.

## 1. Summary

Adds a System Default, Light, and Dark appearance setting to the Settings page, applying the account preference only after a successful save. It preserves the saved appearance and unsaved draft on failure with explicit retry, and adds repeatable client regression tests and selected theme-token contrast checks.

## 2. Changes Made

Current intended KAN-3 application paths in `C:\Users\Munisathish_Mallu\Desktop\To Do list`:

- `client/src/pages/ProfilePage.tsx`: adds the labeled appearance radio group and separate save flow; retains the active theme and draft on save failure and offers manual retry.
- `client/src/pages/CalendarPage.tsx`: replaces the custom ARIA grid with a labelled native table and semantic weekday headers/week rows.
- `client/src/components/TaskEditor.tsx`: isolates the portaled dialog from background content, traps keyboard focus, handles Escape, and restores focus on close.
- `client/src/styles.css`: styles the appearance control; adds mode-specific notification text and stronger light/dark shared border tokens; styles the calendar table and gives task buttons a 24px minimum height.
- `server/test/auth.test.ts`: tests the System Default profile contract, saved preference restoration, and authentication/CSRF/enum validation.
- `client/src/App.test.tsx`: adds App-level tests for draft/no-preview, successful apply, Dashboard route persistence, failed-save retention, and manual retry.
- `client/src/themeContrast.test.ts`: checks selected CSS text and border token contrast thresholds for light and dark palette resolutions.
- `client/src/pages/CalendarPage.accessibility.test.tsx`: checks native table semantics, weekday headers, and calendar week rows.
- `client/src/components/TaskEditor.accessibility.test.tsx`: checks background isolation, focus wrapping, Escape close, and focus restoration.
- `client/package.json`, `client/vite.config.ts`: adds client test command/dependencies and jsdom configuration.
- `package.json`: runs both workspace suites from the root `test` command.
- `server/package.json`: configures Vitest's fork pool with disabled file parallelism; the full server suite passes reliably under this setting.
- `package-lock.json`: records the approved client test dependencies.
- `README.md`: documents that root `npm test` runs both server and client suites.

The 11 tracked modifications and four new client test files are committed as `f8e4f6c`. The separate Phase 8 preparation artifacts are in the orchestration workspace, not the application PR.

## 3. Test Evidence

| Test category | Result | Evidence |
| --- | --- | --- |
| Unit tests | Pass | Current root command passed 10 files/65 tests (57 server, 8 client) using `vitest run --pool=forks --no-file-parallelism` for the server. A threads-pool run crashed before reporting results with Windows code `3221226505`; switching the configured pool to forks resolved the project test-runner blocker. |
| Integration tests | Partial | Local in-memory app browser run saved Light/System Default through the real profile API (HTTP 200 observed), propagated Light across four routes, restored Dark after reload, and exercised emulated OS scheme changes. The current root run passed the server Supertest suite. |
| Task creation | Smoke passed; raw POST capture incomplete | The earlier `TaskEditor` crash came from a browser/API target that did not match the checked-in app. In a fresh in-memory instance, the task form showed success, the editor rendered without error, and a subsequent `GET /api/tasks` returned the created task with `subtasks`, `checklist`, and `reminders` arrays. The response-capture predicate failed, so raw POST status/body was not recorded. |
| Regression tests | Pass with scope limits | Eight client tests cover draft/no-preview, success, failure/manual retry, Dashboard theme persistence, selected CSS token thresholds, calendar table semantics/target size, and task-editor focus lifecycle. A browser-side text scan found no sampled contrast failures in 16 default/empty-state route/theme/scheme combinations; full rendered accessibility coverage is not established. |
| Code coverage | Not configured / Not run | No coverage command/configuration was found; no percentage is claimed. |
| Typecheck/build | Pass | Current runs of `npm --prefix "C:\Users\Munisathish_Mallu\Desktop\To Do list" run typecheck` and `npm --prefix "C:\Users\Munisathish_Mallu\Desktop\To Do list" run build` passed. |
| Dependency audit | Install-time result | The approved dependency install reported 218 packages audited and 0 vulnerabilities. A separate post-install audit was not run. |
| Diff whitespace | Mixed | Raw `git diff --check` exited 2 on CRLF carriage returns; the CRLF-aware check passed. No line-ending normalization was performed. |
| Document quality | Pass for requirements baseline | The approved KAN-3 requirements received a read-only quality assessment in the orchestration workspace. Those artifacts are not included in the application PR; this was not a full app README audit. |
| CI | Unavailable | No CI status or link was verified. No GitHub checks were queried. |

## 4. Known Limitations

- Phase 7 verification remains **Failed / not fully verified**. The user accepted an exception to proceed with Phase 8 preparation without WCAG 2.2 AA verification; the requirement itself remains in the approved baseline, no conformance is claimed, and Phase 5 accessibility acceptance remains partial.
- KAN3-CR-002 is addressed with repeatable client tests. KAN3-CR-001 is partially remediated: selected text and border token pairs are tested, and the three scoped source findings (calendar table semantics, target size, and task-editor focus lifecycle) have focused fixes and regressions. Full rendered WCAG conformance remains unverified.
- The refreshed Phase 6 review found no Critical/High findings. KAN3-CR-003's low-severity README mismatch has been corrected after user approval.
- Bounded real API/cross-route/responsive coverage is now available from one local Chromium session. The supported browser/device matrix and exact browser-version cutoffs, physical OS appearance changes, all non-empty UI states, non-text contrast, and assistive-technology behavior remain unverified; browser matrix work was excluded from the current authorization.
- The server test script now uses the fork pool and no file parallelism; the current full root run passed 65/65. The prior threads-pool crash (Windows code `3221226505`) was isolated to that pool choice, though the lower-level cause remains unknown.
- The earlier task-creation UI crash was not reproduced against the checked-in API in a fresh in-memory smoke test. The task POST status/body was not independently captured; the success message, rendered editor, and subsequent task-list DTO were verified.
- The latest shared-browser audit attempt did not provide a functioning API session (stale task view with refused requests, a signed-out tab, a broken second client port, and `{}` from the health endpoint); it produced no additional acceptance evidence.
- The raw whitespace check flags CRLF; the CRLF-aware check passed.
- Commit `f8e4f6c` was created on `feature/kan-3-appearance` and pushed to `origin`; the PR base is `master`.
- CI status and reviewer availability were not verified when this description was prepared; check the submitted PR for current status.

## 5. Reviewer Checklist

- [x] Confirm the exact 15-file application scope and feature branch/base (`feature/kan-3-appearance` → `master`).
- [ ] Review requirements traceability for FR-001–FR-007, NFR-001, and AC-001–AC-008.
- [x] Record the user's exception to proceed without the WCAG 2.2 AA audit; conformance remains unverified and unclaimed.
- [x] Confirm the README `npm test` description matches the root package script (KAN3-CR-003).
- [ ] Review the four new client tests, test dependency changes, and Windows fork-pool configuration.
- [x] Establish a repeatable full-suite result using Vitest's fork pool (65/65 passed); monitor for recurrence.
- [ ] If later required, complete rendered/assistive-technology retesting; do not claim WCAG conformance from focused tests alone.
- [ ] Review API security, error handling, accessibility semantics, theme save sequencing, and retry behavior.
- [ ] Review test, typecheck, build, install-time audit, and CRLF-aware diff-check evidence and limitations.
- [ ] Review current CI checks and confirm reviewer assignments after PR creation.
- [ ] Confirm no unresolved Critical/High findings remain.

## 6. Changelog

### Added
- Added System Default, Light, and Dark appearance choices with save-on-success behavior and manual retry after failure.
- Added API and client regression tests for preference behavior, security boundaries, calendar semantics, target sizing, and modal focus handling.
- Added client Vitest/jsdom configuration and included client tests in the root test command.

### Changed
- Applied appearance only after successful preference saves; improved notification and shared border theme tokens.
- Replaced the calendar ARIA grid with a native table and added dialog background isolation, focus containment, Escape handling, and focus restoration.
- Configured the server Vitest fork pool for repeatable test execution on Windows and updated README test documentation.

### Fixed
- Corrected selected dark notification and shared border contrast token pairs. These focused corrections do not establish overall WCAG 2.2 AA conformance.

## 7. Final Status

**Submitted for human review under the user's accepted exception to proceed without the WCAG 2.2 AA audit.** Phase 7 remains Failed / not fully verified; conformance is unverified and is not claimed. Phase 6 found no Critical/High issues; the README correction is addressed. Root tests (65/65), typecheck, and build pass using the fork-pool test script. Task creation/editor smoke passed against a fresh in-memory instance; the raw POST status/body was not independently captured. Commit `f8e4f6c` is pushed on `feature/kan-3-appearance`; the PR targets `master`. CI/checks and reviewers require follow-up verification. Human reviewers decide approval and merge.
