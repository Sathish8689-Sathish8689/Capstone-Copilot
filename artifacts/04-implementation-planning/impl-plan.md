# Implementation Plan

- **Status:** Draft; production implementation is gated. The architecture is a reviewed draft without owner approval, and the design review has pending decisions.
- **Source requirements:** [requirements.md](../01-requirements/requirements.md) (Approved, KAN-2)
- **Architecture:** [architecture.md](../02-architecture/architecture.md) (status: reviewed draft; owner decisions pending)
- **Design review:** [design-review.md](../03-design-review/design-review.md) (review complete; DR-001–DR-003, DR-006–DR-012, DR-014, DR-015 pending)
- **Last updated:** 2026-11-17

## Planning Basis

- The plan is derived from the complete requirements (FR-001–FR-019, NFR-001–NFR-003, AC-001–AC-012), the architecture, and the design review.
- The architecture (modular monolith, relational database, background worker, provider adapters, responsive SPA/PWA) is a **provisional recommendation**. All technology, provider, and hosting names in this plan are provisional until gate D-12 is cleared; this plan adds no component or technology beyond the architecture.
- Task statuses:
  - **Ready:** non-code work with no blocker.
  - **Gated:** can start once approval gate G-01 is cleared.
  - **Blocked:** waiting on named decisions (see Blocked Task Register).
  - Production tasks are never marked ready while G-01 is open.
- Requirements contain no NFR numbered above NFR-003 and no stated numeric performance, availability, or volume targets (NFR-003); this plan sets none. Quality gates below are recommended engineering practice, not requirements.
- Requirement priorities are unset (OQ-008); task priorities (P0 highest to P3) reflect dependency order and risk only, not product priority.

## Approval and Decision Gates

| Gate / decision | Required outcome | Blocks |
| --- | --- | --- |
| **G-01** Architecture and design review approval | Owner approves (or amends) the architecture and accepts or rejects each pending finding | All production tasks (T-010 onward), except explicitly approved scoped exceptions recorded in this plan |
| **D-01** Login scope and account provisioning/recovery (DR-003, OQ-001) | Decide if login is required; if so, provisioning and password-recovery approach | T-014, T-026, T-040, T-050 |
| **D-02** SMS destination (DR-002, OQ-010) | Add phone number to profile requirements, or remove SMS from scope | T-026, T-036, T-044 |
| **D-03** Recurrence model (DR-001, OQ-002) | Series model, delete occurrence vs series, generation timing, supported patterns, reminder lead-time limits | T-012, T-030, T-031, T-033 |
| **D-04** Subtask and checklist rules (DR-006, OQ-004) | Checklist vs subtask distinction, nesting, completion/visibility/counting/archive behavior | T-012, T-022, T-024, T-025 |
| **D-05** Dashboard, archive, and overdue semantics (DR-007, OQ-006, OQ-005) | Metrics list, overdue definition, whether archived counts as completed, archive eligibility and retention | T-023, T-025, T-043 |
| **D-06** Reminder lifecycle (DR-008) | Rules for cancel/recalculate/restore and time-zone change | T-030, T-033 |
| **D-07** Due-date granularity (DR-012) | Date-only vs date and time | T-012, T-024, T-030, T-042 |
| **D-08** Search scope (DR-015) | What fields and entities search covers | T-024 |
| **D-09** Worker claim/lease approach (DR-009) | Accept or reject lease pattern | T-033 |
| **D-10** Notification linkage and triggers (DR-011, OQ-007) | Optional task link on notifications; which events notify; validation rules | T-012, T-032, T-045 |
| **D-11** Email verification (DR-010) | Accept or reject verification on email change | T-014, T-026 |
| **D-12** Technology, hosting, and providers (OQ-011) | Confirm stack, hosting, region, and email/SMS/push providers | T-003, T-010, T-034–T-036, T-052 |
| **D-13** Supported devices/browsers (OQ-012) | A defined list | T-035, T-040, T-065 |
| **D-14** Backup frequency and retention (OQ-013) | Stated expectations | T-053 |
| **D-15** Category cardinality (OQ-003) and delete behavior | One or many categories per task; behavior on category deletion | T-012, T-021 |
| **D-16** Delete confirmation and permanence details (OQ-005) | Confirm permanence and any confirmation step | T-020 |
| **D-17** Requirement priorities and product context (OQ-008, OQ-009) | Priorities set; confirm standalone product | Prioritization only; T-066 |
| **D-18** Requirements update (DR-013) | Carry OQ-010–OQ-013 and any decisions into requirements.md (re-approve) | T-066 |

## Prioritized, Dependency-Ordered Tasks

| ID | Priority | Task and completion evidence | Prerequisites / dependency | Status |
| --- | --- | --- | --- | --- |
| T-001 | P0 | Collect owner decisions D-01–D-18; update requirements/architecture/review accordingly. *Evidence:* approved updated artifacts. | None | Ready |
| T-002 | P2 | Render all six architecture Mermaid diagrams and fix errors (DR-014). *Evidence:* diagrams render without errors. | None | Ready |
| T-003 | P0 | Record confirmed stack, hosting, region, providers as an approved decision. *Evidence:* decision section in architecture. | D-12 | Blocked |
| T-010 | P0 | Project scaffolding (API, worker, client), build, lint, test tooling, CI pipeline. *Evidence:* green CI on an empty skeleton. | G-01, T-003 | Blocked |
| T-011 | P0 | Environment configuration and secret handling (dev/staging/production). *Evidence:* no secrets in source; config documented. | T-010 | Blocked |
| T-012 | P0 | Database schema and versioned migrations for users, preferences, categories, tasks (incl. subtasks), checklist items, reminders, recurrence, deliveries, notifications, push subscriptions. *Evidence:* migrations apply and roll back; schema matches approved model. | T-010; D-03, D-04, D-07, D-10, D-15 | Blocked |
| T-013 | P0 | HTTP layer: routing, schema validation, consistent error envelope, request IDs, structured logging. *Evidence:* integration tests for error shapes. | T-010 | Blocked |
| T-014 | P0 | Identity/session: login/logout, password hashing, session cookies, CSRF, rate limiting, password change; recovery and provisioning per D-01; email verification per D-11. *Evidence:* auth tests pass. | T-012, T-013; D-01, D-11 | CR-002 rate-limit remediation complete under scoped authorization (2026-11-20); remaining T-014 work blocked |
| T-020 | P0 | Tasks module: create/read/update/status/delete with permanent cascade, ownership checks. *Evidence:* API tests for AC-001, AC-002. | T-012, T-013, T-014; D-16 | Blocked |
| T-021 | P1 | Categories module: create/rename/delete user-defined categories, assignment. *Evidence:* API tests. | T-020; D-15 | Blocked |
| T-022 | P1 | Subtasks and checklist items per approved rules. *Evidence:* API tests for AC-004. | T-020; D-04 | Blocked |
| T-023 | P1 | Archive and restore per approved eligibility. *Evidence:* API tests for AC-009. | T-020; D-05 | Blocked |
| T-024 | P1 | Query service: search, filters, sorts, date-range for calendar, pagination. *Evidence:* API tests for AC-006, AC-007 data. | T-020, T-021; D-04, D-07, D-08 | Blocked |
| T-025 | P1 | Dashboard service for approved metrics. *Evidence:* API tests for AC-008. | T-020, T-023; D-04, D-05 | Blocked |
| T-026 | P1 | Profile and preferences (name, email, password, theme, time zone, default view, notification settings; phone per D-02). *Evidence:* API tests for AC-010. | T-014; D-01, D-02, D-11 | Blocked |
| T-030 | P1 | Scheduling module: reminder definitions and lifecycle rules, time-zone-correct next-fire computation. *Evidence:* unit tests including DST cases. | T-020, T-026; D-03, D-06, D-07 | Blocked |
| T-031 | P1 | Recurrence rules and occurrence generation per approved model. *Evidence:* tests for AC-005 recurrence. | T-030; D-03 | Blocked |
| T-032 | P1 | Notification module: in-app feed, delivery log, per-channel settings, de-duplication. *Evidence:* API tests. | T-012, T-026; D-10 | Blocked |
| T-033 | P1 | Background worker: reminder dispatcher, recurrence generator, retry with backoff, reconciliation, claim/lease. *Evidence:* reliability tests (T-062). | T-030, T-031, T-032; D-03, D-06, D-09 | Blocked |
| T-034 | P1 | Email adapter behind the adapter interface. *Evidence:* contract test with provider sandbox or fake. | T-032; D-12 | Blocked |
| T-035 | P1 | Web Push adapter, push subscription endpoints, service worker, PWA manifest. *Evidence:* push received on supported browsers. | T-032; D-12, D-13 | Blocked |
| T-036 | P2 | SMS adapter (only if SMS stays in scope). *Evidence:* contract test; phone number source implemented. | T-032; D-02, D-12 | Blocked |
| T-040 | P1 | Client shell: responsive layout, routing, auth screens (per D-01), theming. *Evidence:* renders on target viewports. | T-010; D-01, D-13 | Blocked |
| T-041 | P1 | Task list and editor UI: CRUD, status, attributes, categories, subtasks, checklist, reminders, recurrence, archive/restore, search/filter/sort. *Evidence:* E2E for AC-001–AC-006, AC-009. | T-020–T-024, T-040 | Blocked |
| T-042 | P1 | Calendar view. *Evidence:* E2E for AC-007. | T-024, T-040; D-07 | Blocked |
| T-043 | P2 | Dashboard UI. *Evidence:* E2E for AC-008. | T-025, T-040; D-05 | Blocked |
| T-044 | P2 | Profile and settings UI. *Evidence:* E2E for AC-010. | T-026, T-040 | Blocked |
| T-045 | P1 | Notification center, toasts, inline validation and error messages. *Evidence:* E2E for AC-011. | T-013, T-032, T-040; D-10 | Blocked |
| T-050 | P1 | Security hardening: TLS/HSTS, CSP and headers, input/output safeguards, PII-safe logging. *Evidence:* security checklist and T-064 results. | T-014; D-01 | Blocked |
| T-051 | P2 | Observability: structured logs, health endpoints, worker heartbeat. *Evidence:* missed worker run visible. | T-013, T-033 | Blocked |
| T-052 | P2 | Deployment pipeline and infrastructure per approved hosting. *Evidence:* deploy to staging, migrations run at deploy. | T-010, T-011; D-12 | Blocked |
| T-053 | P3 | Database backup and restore procedure. *Evidence:* restore rehearsal documented. | T-052; D-14 | Blocked |
| T-060 | P1 | Unit tests per module (validation, scheduling, recurrence, time zones). *Evidence:* suite green in CI. | Alongside each module task | Blocked |
| T-061 | P1 | API integration tests per resource (ownership, errors, cascades). *Evidence:* suite green. | T-020–T-026, T-032 | Blocked |
| T-062 | P1 | Worker reliability tests: due dispatch, retries, crash/restart recovery, duplicate handling (at-least-once), DST. *Evidence:* suite green. | T-033, T-034–T-036 | Blocked |
| T-063 | P1 | End-to-end tests for every AC-001–AC-012. *Evidence:* suite green, mapped to AC IDs. | T-041–T-045 | Blocked |
| T-064 | P1 | Security tests: authz/ownership, session, CSRF, injection, rate limiting. *Evidence:* report with no unresolved high issues. | T-014, T-050 | Blocked |
| T-065 | P2 | Responsive and cross-device checks on the approved device list. *Evidence:* checklist results. | T-040–T-045; D-13 | Blocked |
| T-066 | P0 | Final traceability review: every FR/NFR/AC verified; every decision reflected in requirements. *Evidence:* completed coverage tables with test results. | All above; D-17, D-18 | Blocked |

## Dependency Order and Milestones

1. **M0 Decisions and approval:** T-001, T-002, T-003 (gates G-01, D-01–D-18). No application code.
2. **M1 Foundations:** T-010, T-011, T-012, T-013 (then T-014 identity).
3. **M2 Core task management:** T-020, then T-021–T-026 (T-022, T-023, T-024, T-026 can run in parallel once the T-012 schema and T-013 contracts are approved).
4. **M3 Scheduling and notifications:** T-030, T-031, T-032, then T-033; adapters T-034–T-036 can run in parallel against the adapter interface once T-032 is defined.
5. **M4 Client:** T-040 can start after T-010 and the API contract is approved; T-041–T-045 follow their API tasks.
6. **M5 Quality and operations:** T-050–T-053, T-060–T-065 (T-060 runs continuously).
7. **M6 Release readiness:** T-066.

Parallel work is allowed only after shared contracts (schema, API error envelope, adapter interface) are approved.

## Blocked Task Register

| Blocker | Blocked tasks | Why work is blocked | Exit evidence |
| --- | --- | --- | --- |
| G-01 | T-010 onward, except the scoped T-014 / CR-002 remediation | Architecture is unapproved; the owner authorized only the specific login-throttling remediation on 2026-11-20; no broader architecture or pending finding approval is implied | Owner approval recorded in architecture and design review for general production work |
| D-01 (DR-003, OQ-001) | T-014 except scoped CR-002 rate-limit remediation; T-026, T-040, T-050 | Login, provisioning, and recovery undefined; the scoped rate-limit fix does not resolve the broader identity decision | Owner decision recorded in requirements and architecture |
| D-02 (DR-002, OQ-010) | T-026, T-036, T-044 | SMS has no phone number source | Requirement added or SMS removed |
| D-03 (DR-001, OQ-002) | T-012, T-030, T-031, T-033 | Recurrence model and limits undefined; data model could change | Approved series model and patterns |
| D-04 (DR-006, OQ-004) | T-012, T-022, T-024, T-025 | Parent/subtask rules undefined | Approved rules |
| D-05 (DR-007, OQ-006, OQ-005) | T-023, T-025, T-043 | Dashboard, overdue, and archive semantics undefined | Approved definitions |
| D-06 (DR-008) | T-030, T-033 | Reminder lifecycle undefined | Approved rules |
| D-07 (DR-012) | T-012, T-024, T-030, T-042 | Due-date granularity affects schema and queries | Decision recorded |
| D-08 (DR-015) | T-024 | Search scope undefined | Decision recorded |
| D-09 (DR-009) | T-033 | Claim/lease approach unapproved | Approved or rejected |
| D-10 (DR-011, OQ-007) | T-012, T-032, T-045 | Notification linkage and triggers undefined | Decision recorded |
| D-11 (DR-010) | T-014 except scoped CR-002 rate-limit remediation; T-026 | Email verification remains unapproved; the scoped rate-limit fix does not resolve this decision | Decision recorded |
| D-12 (OQ-011) | T-003, T-010, T-034–T-036, T-052 | Stack, hosting, and providers unconfirmed | Approved decision |
| D-13 (OQ-012) | T-035, T-040, T-065 | No device/browser list | List recorded |
| D-14 (OQ-013) | T-053 | No backup expectations | Expectations recorded |
| D-15 (OQ-003) | T-012, T-021 | Category cardinality unknown | Decision recorded |
| D-16 (OQ-005) | T-020 | Delete details unconfirmed | Decision recorded |
| D-17 (OQ-008, OQ-009) | T-066 (and prioritization) | Priorities and product context unset | Decision recorded |
| D-18 (DR-013) | T-066 | Requirements not updated with new questions/decisions | Re-approved requirements |
| DR-014 (diagram validation) | None (T-002 is Ready) | Verification not yet performed | Diagrams render cleanly |

## Requirement-to-Task Coverage

Implementation tasks / verification tasks. Coverage means work is planned; it does not mean the behavior is resolved.

### Functional requirements

| ID | Implementation tasks | Verification tasks | Open decisions |
| --- | --- | --- | --- |
| FR-001 | T-012, T-020, T-041 | T-060, T-061, T-063 | — |
| FR-002 | T-020, T-041 | T-061, T-063 | D-16, D-03 |
| FR-003 | T-020, T-041 | T-061, T-063 | — |
| FR-004 | T-012, T-020, T-041 | T-061, T-063 | D-07 |
| FR-005 | T-021, T-041 | T-061, T-063 | D-15 |
| FR-006 | T-022, T-041 | T-061, T-063 | D-04 |
| FR-007 | T-022, T-041 | T-061, T-063 | D-04 |
| FR-008 | T-030, T-032, T-033, T-034, T-035, T-036, T-041, T-045 | T-060, T-062, T-063 | D-02, D-03, D-06, D-10, D-12 |
| FR-009 | T-031, T-033, T-041 | T-060, T-062, T-063 | D-03 |
| FR-010 | T-024, T-041 | T-061, T-063 | D-08 |
| FR-011 | T-024, T-041 | T-061, T-063 | — |
| FR-012 | T-024, T-041 | T-061, T-063 | — |
| FR-013 | T-024, T-041, T-042 | T-061, T-063, T-065 | D-07 |
| FR-014 | T-025, T-043 | T-061, T-063 | D-05 |
| FR-015 | T-023, T-041 | T-061, T-063 | D-05 |
| FR-016 | T-014, T-026, T-044 | T-061, T-063, T-064 | D-01, D-02, D-11 |
| FR-017 | T-026, T-044 | T-061, T-063 | — |
| FR-018 | T-013, T-032, T-045 | T-061, T-063 | D-10 |
| FR-019 | T-014, T-040, T-050 | T-064, T-063 | D-01 |

### Non-functional requirements

| ID | Implementation tasks | Verification tasks | Open decisions |
| --- | --- | --- | --- |
| NFR-001 | T-035, T-040–T-045 | T-065, T-063 | D-13 |
| NFR-002 | T-014, T-050 | T-064 | D-01 |
| NFR-003 | None; no targets exist. T-051 gives visibility only. | T-066 confirms no target was asserted | — |

### Acceptance criteria

| ID | Related FR/NFR | Implementation tasks | Verification tasks |
| --- | --- | --- | --- |
| AC-001 | FR-001, FR-003 | T-020, T-041 | T-061, T-063 |
| AC-002 | FR-002 | T-020 | T-061, T-063 |
| AC-003 | FR-004, FR-005 | T-020, T-021, T-041 | T-061, T-063 |
| AC-004 | FR-006, FR-007 | T-022, T-041 | T-061, T-063 |
| AC-005 | FR-008, FR-009 | T-030–T-036 | T-062, T-063 |
| AC-006 | FR-010–FR-012 | T-024, T-041 | T-061, T-063 |
| AC-007 | FR-013 | T-024, T-041, T-042 | T-063, T-065 |
| AC-008 | FR-014 | T-025, T-043 | T-061, T-063 |
| AC-009 | FR-015 | T-023, T-041 | T-061, T-063 |
| AC-010 | FR-016, FR-017 | T-026, T-044 | T-061, T-063 |
| AC-011 | FR-018 | T-013, T-032, T-045 | T-061, T-063 |
| AC-012 | FR-019, NFR-001, NFR-002 | T-014, T-040, T-050 | T-063, T-064, T-065 |

## Validation and Exit Criteria

- Implementation may start only after G-01 is cleared and each task's listed decisions are resolved and recorded.
- A task is complete only when its stated evidence exists and linked verification tasks pass in CI.
- Release readiness (T-066): every FR, NFR, and AC has implemented and passing verification, no high-severity security issue is open, and all pending design-review findings are resolved or explicitly accepted by the owner.
- SMS-related tasks (T-036) are complete only if D-02 keeps SMS in scope; otherwise FR-008 and AC-005 are updated by the owner.
- No numeric performance, availability, or compliance claim may be made, since none is required.

## Plan Maintenance

- Update task status and this document whenever a gate or decision is resolved; record the decision source (user, date).
- If requirements change (D-02, D-18), re-approve requirements, update the architecture and design review, then revise affected tasks and coverage tables.
- Add new tasks only for approved scope; mark any recommendation as provisional until approved.
- Re-run the ID cross-check (all FR/NFR/AC IDs present in the coverage tables) after every edit.
