# KAN-3 Implementation Plan

- **Status:** Approved by user on 2026-11-25 for planning. No production implementation is authorized by this plan.
- **Source requirements:** `artifacts/01-requirements/requirements-KAN-3.md` — Approved
- **Architecture:** `artifacts/02-architecture/architecture-KAN-3.md` — Approved
- **Design review:** `artifacts/03-design-review/design-review-KAN-3.md` — Approved by the user on 2026-11-25; the artifact status now matches the run-state approval record.
- **Run state:** `artifacts/orchestration/run-state.md` — Phase 5 in progress; Phases 1–4 approved.
- **Last updated:** 2026-11-25
- **Implementation repository:** `C:\Users\Munisathish_Mallu\Desktop\To Do list`
- **Separate Phase 5 authorization:** User authorized K3-FND-01/02, K3-IM-01–07, K3-VF-01/02/04 on 2026-11-25. This does not authorize excluded tasks or scope expansion.

## Planning Basis and Status

This roadmap is based on the complete approved KAN-3 requirements and architecture, the complete KAN-3 design review, and the current run-state. It is scoped to the existing responsive React web client, authenticated profile API, account preference storage, and browser-native device theme behavior described by the architecture. Those are existing-boundary/reuse recommendations, not authorization to change production code or expand the architecture.

The approved behavior is:

- The three choices are radio options named **System Default**, **Light**, and **Dark**.
- System Default is stored as the account preference and resolves independently from each device's OS/browser appearance.
- A saved account preference is restored at login/profile load on another supported device; already-open sessions do not live-update.
- Selection is a draft. Apply it only after Save succeeds, across the application without a reload; do not preview before save.
- On save failure, preserve the last applied appearance and draft, show an accessible clear error, and allow explicit manual retry only. Never auto-retry. For ambiguous network outcomes, do not claim the server definitely rolled back.
- Scope is responsive desktop/tablet/mobile web on current Chrome, Edge, Firefox, and Safari. Exact version cutoffs are unspecified and nonblocking to requirements/architecture approval.
- Accessibility target is WCAG 2.2 AA. Current conformance is not established.

The architecture recommends reuse of the current application, profile API and `users.theme` enum; no new API, schema, service, synchronization channel, hosting component, or external provider is indicated. These remain subject to baseline confirmation in Phase 5. This plan adds **no tools, packages, dependencies, platforms, or technology**. If implementation is found to require one, stop and obtain explicit user approval and any necessary architecture reapproval before adding it.

### Approval and finding status

The current run-state records dated human approval for Phase 1 requirements, Phase 2 architecture, and Phase 3 design review. The design-review artifact's header and final cross-check were corrected to record the user's 2026-11-25 approval; no review finding, requirement, or architecture decision changed. The approval-record inconsistency is reconciled (G-DOC complete).

Review dispositions carried forward:

- **DR-001 — Addressed:** the architecture approval-status factual correction is complete. No implementation task or new product decision is needed; retain the status distinction above.
- **DR-002 — Pending, Medium:** current control evidence is a `<select>` and a “System” label; the required mutually exclusive radio group and exact labels must be implemented and verified (K3-IM-02, K3-VF-01).
- **DR-003 — Pending, Medium:** dedicated accessible, durable failure and manual-retry UX is not demonstrated by the generic auto-dismissing toast. Implement and verify the specified explicit retry behavior (K3-IM-05, K3-VF-01/02).
- **DR-004 — Partially addressed, Low:** audit scope was corrected to the complete affected screen/component inventory; WCAG 2.2 AA evidence remains outstanding (K3-IM-03, K3-VF-04). Exact browser-version cutoffs (PD-001) remain a nonblocking detail, but must be recorded before finalizing compatibility verification (K3-DEC-01, K3-VF-03).

## Approval and Decision Gates

| Gate / decision | Required outcome and evidence | Blocks |
|---|---|---|
| **G-4 — Phase 4 approval** | Human approves this KAN-3 plan and its scoped task IDs/recommendations. Record approval in the run-state. | Does not itself authorize production coding; all K3-IM/K3-VF/K3-REL/K3-OPS production tasks remain gated. |
| **G-5 — Separate Phase 5 authorization** | Approved 2026-11-25 for K3-FND-01/02, K3-IM-01–07, and K3-VF-01/02/04 only. Do not infer approval for excluded tasks or scope expansion. | Only the named task IDs; K3-DEC-01, K3-VF-03/05, K3-IM-08, K3-OPS-01, and K3-REL-01/02 remain unauthorized. |
| **G-DOC — Phase 3 approval-record reconciliation** | Complete — design-review status/final statement and run-state now agree with the dated user approval; findings and product decisions are unchanged. | Does not block Phase 5; retain the approval record. |
| **PD-001 — “Current browser” cutoffs** | Owner records version-policy interpretation for current Chrome, Edge, Firefox, and Safari, retaining approved desktop/tablet/mobile web scope. This detail is nonblocking to requirements and architecture approval. | Final compatibility matrix and completion of K3-VF-03; must be settled before release readiness. |
| **Scope-change gate** | If work requires different supported clients, live cross-session synchronization, new persistence/API/infrastructure, different save/error semantics, or a new accessibility target, stop; update and reapprove affected requirements/architecture/review before implementation. | Only affected tasks; do not resolve by assumption. |

Task priorities indicate dependency and risk order, not product priority (requirements priorities are unspecified). **Gated** means planned but not authorized to execute. Task completion evidence is required even if a change is ultimately unnecessary; in that case record the inspected baseline and test evidence showing no change was needed.

## Prioritized, Dependency-Ordered Tasks

| ID | Priority | Task, deliverable and completion evidence | Prerequisites | Blocker / status | Verification activity |
|---|---|---|---|---|---|
| **K3-PL-01** | P0 | Approve this planning artifact and its task roadmap. **Evidence:** dated Phase 4 approval recorded in run-state. This does not select or authorize production task IDs. | Phase 4 review | Complete — Phase 4 approval recorded; G-5 separately authorizes listed task IDs | Confirm the plan is accurate and gated; separately request G-5 authorization before code work. |
| **K3-PL-02** | P0 | Reconcile the Phase 3 approval-record inconsistency without changing product decisions. **Evidence:** design-review status/final statement or authoritative linked approval record agrees with the dated run-state approval. | Phase 3 approval evidence | Complete — factual status correction recorded; no production code authorized | Confirm dated approval evidence and consistent approval status before G-5. |
| **K3-DEC-01** | P1 | Record exact browser version cutoffs meant by “current” and freeze the compatibility matrix without changing approved browser families/device classes. **Evidence:** dated owner decision and test matrix. | G-5; before K3-VF-03 | PD-001, nonblocking for architecture but blocks final browser verification/release | Matrix lists Chrome, Edge, Firefox, Safari and responsive desktop/tablet/mobile coverage and exact tested versions. |
| **K3-FND-01** | P0 | Reconfirm the implementation repository baseline, branch/worktree status, existing build/test scripts, UI/API boundaries, theme preference flow, and available test capabilities before coding. **Evidence:** concise baseline report and existing test commands/results; no source changes. | G-5; K3-PL-01/02 | G-5; gated | Read-only inspection; compare findings to approved architecture. If a material mismatch or new component is needed, stop for architecture review. |
| **K3-FND-02** | P0 | Establish KAN-3 acceptance-test checklist and reuse existing test/lint/build tooling; identify any verification gap without installing packages. **Evidence:** traceable test inventory and baseline result. | K3-FND-01 | G-5; gated | Demonstrate each planned test can run with existing repository setup; any proposed tool/dependency requires separate user approval. |
| **K3-IM-01** | P0 | Confirm and, only if needed, maintain the existing account preference data contract: enum `system \| light \| dark`, server-side validation, account default `system`, authenticated profile save and login/profile-load reads. Do not add a schema migration or new API unless separately approved. **Evidence:** source/schema/API contract and data-flow notes. | K3-FND-01; G-5 | G-5; any schema/API expansion triggers scope gate | Verify new-user/missing-value default, valid enum persistence, and authenticated profile response. |
| **K3-IM-02** | P0 | Deliver the Appearance setting under Application Preferences as a labelled, mutually exclusive radio group with the exact labels **System Default**, **Light**, **Dark**; preserve responsive layout and draft-only selection. **Evidence:** reviewed UI change and control-level tests. | K3-FND-01/02; K3-IM-01; G-5 | G-5; DR-002 pending | Inspect DOM/accessibility tree, group name/legend and labels; keyboard-select each option; ensure selection alone does not change the applied theme. |
| **K3-IM-03** | P0 | Ensure the shared theme resolver and styling apply explicit Light/Dark modes and per-device System Default using existing architecture boundaries; audit affected screens/components for shared semantic token use. **Evidence:** component/token inventory, implementation diff if needed, and no-reload behavior evidence. | K3-FND-01; K3-IM-02; G-5 | G-5; WCAG evidence remains separately required | Verify root mode and shared styling on multiple routes; change OS appearance in System Default and confirm local update; explicit modes must override OS. |
| **K3-IM-04** | P0 | Implement/confirm save sequencing: submit the draft using the existing authenticated profile update; update shared applied/session state only after confirmed success; apply across screens without reload. **Evidence:** success-path change or inspected baseline plus tests. | K3-IM-01/02/03; K3-IM-06; G-5 | G-5 | Test saved Light/Dark/System transitions across routes; assert no pre-save preview, no reload, no state update before success. |
| **K3-IM-05** | P0 | Provide a dedicated accessible save-failure state with retained draft, unchanged last-confirmed applied theme, concise actionable error, and explicit user-operated retry; no automatic/background retry or silent resubmission. Handle an ambiguous lost response without asserting definite rollback. **Evidence:** interaction design in code and failure-path tests. | K3-IM-02/04; K3-IM-06; G-5 | G-5; DR-003 pending | Force validation, server, and network failures; confirm draft and applied theme; activate Retry and observe exactly one user-triggered request; inspect keyboard and announcement behavior. |
| **K3-IM-06** | P0 | Preserve/use the existing profile API, transaction, account record and response boundary for the scalar preference; verify account authority and login/profile restoration, including independent local System Default resolution on another device. **Evidence:** API/data-flow tests and confirmation no migration/service is needed. | K3-FND-01; K3-IM-01; G-5 | G-5; architecture change if baseline differs materially | Verify save/read/login paths and that a second device resolves `system` against its own OS setting. Confirm already-open sessions are not required to live-update. |
| **K3-IM-07** | P0 | Apply security boundaries to the preference flow: authenticated user identity only, CSRF on state change, server enum validation, safe errors, and no account/profile payload or database internals in user-facing output/logs. **Evidence:** security review and negative API tests. | K3-IM-01/06; G-5 | G-5 | Test unauthenticated write, missing/invalid CSRF, invalid enum, attempts to target another account, and safe handling of server/storage errors. |
| **K3-IM-08** | P1 | Reuse existing request-level operational logging/request identifiers for save failures; avoid logging full profile payloads or theme/account data beyond what existing policy permits. **Evidence:** logging inspection and operational note. | K3-FND-01; K3-IM-04/05/07; G-5 | G-5; no new monitoring product authorized | Cause a controlled failure; confirm correlation using existing request ID/logs and absence of sensitive payloads. |
| **K3-VF-01** | P0 | Build/run component and acceptance checks for preference discoverability, exact radio labels/exclusivity, default, draft/no-preview, post-save all-route application, and failure/manual-retry behavior. **Evidence:** passing automated results and recorded manual interaction checks. | K3-IM-02/04/05; K3-FND-02; G-5 | G-5 | Exercise each option, save success/failure, keyboard operation, retained draft/applied mode, and no auto-retry. |
| **K3-VF-02** | P0 | Verify profile/API/data/security cases and error/transaction outcomes. **Evidence:** passing API/integration results, including the negative cases below. | K3-IM-01/06/07; K3-FND-02; G-5 | G-5 | Test new account default, enum boundaries, authenticated save/read, persistence after reload/login, unauthorized/CSRF/invalid requests, server rollback/error, lost response after commit, and manual reconciliation. Never infer commit status from a lost response. |
| **K3-VF-03** | P1 | Verify responsive behavior, supported-browser behavior and account restoration across the finalized A-001 matrix. **Evidence:** dated matrix/results by browser/version, device class, mode and relevant OS preference. | K3-DEC-01; K3-IM-02/03/06; G-5 | G-5; PD-001 | In each finalized browser family and responsive class, test Light/Dark override, both OS states for System Default, OS theme changes, login/profile restoration on another supported device, and expected absence of live update in an already-open session. |
| **K3-VF-04** | P0 | Complete the WCAG 2.2 AA audit across the complete affected screen/component inventory, all three modes/resolved System states, responsive layouts and relevant focus/hover/disabled/validation/status/error/dialog states. **Evidence:** audit scope and results, findings, fixes, and retest record; do not claim conformance until evidence passes. | K3-IM-02/03/05; K3-FND-02; G-5 | G-5; DR-004 partially addressed | Combine existing automated checks (if available) with manual keyboard, screen-reader/announcement, focus, semantic grouping, zoom/reflow, contrast and non-color review. Test desktop/tablet/mobile and all three choices, including System Default under light and dark OS settings. |
| **K3-VF-05** | P1 | Characterize overlapping/duplicate preference saves and transaction outcomes without inventing a conflict-resolution contract. **Evidence:** recorded observed behavior and decision/escalation if an ordering guarantee is requested. | K3-IM-01/04/06; K3-VF-02; G-5 | G-5; expected winner/order is unspecified | Issue overlapping saves from separate sessions and repeated user actions; confirm valid enum/data integrity and capture server/client outcomes. Do not assert last-writer-wins, ordering, live synchronization, or add locking/idempotency behavior beyond approved architecture. If product-visible conflict semantics are needed, stop for requirement/architecture decision and reapproval. |
| **K3-REL-01** | P0 | Prepare a release candidate using the existing deployment path only after all implementation and verification evidence is complete. **Evidence:** build artifact/version, deployment checklist, staging smoke results and rollback-ready prior release. | K3-VF-01–05; K3-IM-08; K3-OPS-01; G-5 | G-5; all verification gates and PD-001 must clear | In staging, smoke-test login/profile load, saved modes, no-reload application, error/retry, responsive layouts and rollback procedure; verify no unapproved infrastructure or migration. |
| **K3-OPS-01** | P1 | Document operational support for rollout and rollback using existing host/logging procedures; include how to diagnose failed/unconfirmed saves without exposing user data. **Evidence:** concise operator/release note, rollback steps and escalation path. | K3-FND-01; K3-IM-08; G-5 | G-5 | Walk through a simulated save failure and rollback; confirm request-ID investigation and user-safe messaging; no new observability service or SLA is introduced. |
| **K3-REL-02** | P0 | Complete acceptance/release sign-off and record residual findings. **Evidence:** every FR/NFR/AC mapped to completed implementation and passing verification, DR-002–004 evidence resolved, no unapproved scope, and explicit release approval. | K3-REL-01; K3-VF-01–05; G-5 | G-5; release approval separate from plan approval | Re-run the ID coverage checklist and verify all evidence links, browser matrix and WCAG audit; unresolved failures block release or require explicit owner disposition without claiming acceptance. |

## Dependency Order and Milestones

1. **Planning authorization:** approve this plan (K3-PL-01); Phase 3 status reconciliation (K3-PL-02) is complete. Separately authorize named Phase 5 task IDs (G-5). Until G-5 clears, the roadmap is planning-only.
2. **Foundation and contract confirmation:** read-only baseline/tool inventory (K3-FND-01/02), confirm existing enum/profile boundaries (K3-IM-01), and record PD-001 before browser verification.
3. **Core implementation:** radio control and draft (K3-IM-02), account/profile flow (K3-IM-06), shared resolver/tokens (K3-IM-03), save-after-success (K3-IM-04), and accessible failure/retry (K3-IM-05). Security boundaries (K3-IM-07) are applied with API work.
4. **Verification:** component/acceptance and API/security tests (K3-VF-01/02); complete browser/device and WCAG evidence (K3-VF-03/04); bounded concurrency characterization (K3-VF-05).
5. **Operational readiness and release:** existing-path operational notes (K3-IM-08/K3-OPS-01), staged release/rollback (K3-REL-01), then explicit acceptance and release sign-off (K3-REL-02).

Tasks may proceed in parallel only after G-5 and shared contracts are confirmed: for example, security negative tests and accessible UI testing may run alongside independent work, but browser compatibility awaits PD-001 and WCAG audit awaits the complete implementation/component inventory. Do not merge parallel work across unresolved behavioral decisions.

## Blocked Task Register

| Blocker / decision | Affected tasks | Why blocked | Exit evidence |
|---|---|---|---|
| **G-4: Phase 4 plan approval** | K3-PL-01; all K3-IM, K3-VF, K3-REL and K3-OPS tasks | Planning is in progress; no approval of this roadmap has yet been recorded. | Dated human approval of this KAN-3 plan in run-state. |
| **G-5: Separate, scoped Phase 5 authorization** | All production implementation, changed-code verification, release and operational tasks | User explicitly requires a separate approval of selected Phase 5 task IDs/recommendations; approval of this plan alone is not coding authorization. | Explicit human approval listing exact task IDs/recommendations authorized. |
| **G-DOC: Phase 3 status record inconsistency** | None — reconciled | The design-review header/final statement now match the explicit dated user approval and run-state. | Complete; review findings and dispositions remain unchanged. |
| **DR-002: radio group implementation gap** | K3-IM-02, K3-VF-01, K3-VF-03, K3-VF-04 | Current evidence is a select and imprecise “System” label; AC-002 specifically requires the three named mutually exclusive radio choices. | Implemented and tested labelled fieldset/radio group, exact labels, keyboard behavior and mode semantics. |
| **DR-003: failure/retry UX gap** | K3-IM-05, K3-VF-01/02/04 | Existing generic auto-dismissing toast does not establish durable, clear accessible failure feedback or explicit retry. | Accessible error and user-operated Retry verified; old applied mode and draft retained; no automatic retry; ambiguous outcome messaging tested. |
| **DR-004 / PD-001: WCAG evidence and browser cutoff** | K3-DEC-01, K3-IM-03, K3-VF-03/04, K3-REL-01/02 | WCAG scope is corrected but evidence is absent; the “current” browser version cutoff is unspecified. Browser detail is nonblocking to approved requirements/architecture, but final compatibility tests need a defined matrix. | Complete cross-mode/component WCAG 2.2 AA audit and remediation evidence; owner-recorded browser/version/device matrix with passing results. |
| **Unspecified overlapping-save conflict semantics** | K3-VF-05 and any follow-on behavior change | No approved requirement defines the winning preference/order for concurrent writes. Characterize existing transaction/data-integrity behavior only; do not assume a product conflict policy or silently add coordination. | Test report documenting observed behavior. If a deterministic conflict policy is needed, obtain owner decision and reapproval of affected requirements/architecture before implementation. |
| **Unapproved technology/dependency or architectural expansion** | Any affected K3-FND/K3-IM/K3-VF/K3-REL/K3-OPS task | Architecture recommends reuse and no new service/tool/dependency. A discovered need cannot be treated as approved by this plan. | Explicit user approval plus updated/reapproved architecture and revised plan/task authorization as applicable. |

DR-001 is addressed and is not an open blocker. There are no unresolved KAN-3 requirement decisions that require reapproval for the planned scope. The listed operational gates and verification gaps do not amend approved requirements or architecture.

## Requirement-to-Task Coverage

The mappings below name both implementation work and verification work. A task mapping means planned coverage only, not implementation completion, conformance, or acceptance.

### Functional requirements

| ID | Implementation tasks | Verification tasks | Open decision/blocker |
|---|---|---|---|
| FR-001 | K3-IM-02 | K3-VF-01, K3-VF-04 | G-5 |
| FR-002 | K3-IM-02, K3-IM-03 | K3-VF-01, K3-VF-03, K3-VF-04 | DR-002; G-5 |
| FR-003 | K3-IM-01, K3-IM-06 | K3-VF-01, K3-VF-02 | G-5 |
| FR-004 | K3-IM-03, K3-IM-04 | K3-VF-01, K3-VF-02, K3-VF-03 | G-5 |
| FR-005 | K3-IM-01, K3-IM-06 | K3-VF-02, K3-VF-03 | PD-001 for final compatibility matrix; G-5 |
| FR-006 | K3-IM-03 | K3-VF-03, K3-VF-04 | PD-001 for final compatibility matrix; G-5 |
| FR-007 | K3-IM-04, K3-IM-05, K3-IM-07 | K3-VF-01, K3-VF-02, K3-VF-04, K3-VF-05 | DR-003; ambiguous concurrent-write semantics are not specified; G-5 |

### Non-functional requirements

| ID | Implementation tasks | Verification tasks | Open decision/blocker |
|---|---|---|---|
| NFR-001 | K3-IM-02, K3-IM-03, K3-IM-05 | K3-VF-01, K3-VF-03, K3-VF-04 | DR-004 evidence pending; PD-001 for browser matrix; G-5 |

### Acceptance criteria

| ID | Related requirement | Implementation tasks | Verification tasks | Open decision/blocker |
|---|---|---|---|---|
| AC-001 | FR-001 | K3-IM-02 | K3-VF-01, K3-VF-04 | G-5 |
| AC-002 | FR-002 | K3-IM-02, K3-IM-03 | K3-VF-01, K3-VF-03, K3-VF-04 | DR-002; G-5 |
| AC-003 | FR-003 | K3-IM-01, K3-IM-06 | K3-VF-01, K3-VF-02 | G-5 |
| AC-004 | FR-004 | K3-IM-03, K3-IM-04 | K3-VF-01, K3-VF-02, K3-VF-03 | G-5 |
| AC-005 | FR-005 | K3-IM-01, K3-IM-06 | K3-VF-02, K3-VF-03 | PD-001 for matrix; G-5 |
| AC-006 | FR-006 | K3-IM-03 | K3-VF-03, K3-VF-04 | PD-001 for matrix; G-5 |
| AC-007 | NFR-001 | K3-IM-02, K3-IM-03, K3-IM-05 | K3-VF-03, K3-VF-04 | DR-004; PD-001 for matrix; G-5 |
| AC-008 | FR-007 | K3-IM-04, K3-IM-05, K3-IM-07 | K3-VF-01, K3-VF-02, K3-VF-04, K3-VF-05 | DR-003; G-5 |

**ID validation:** FR-001–FR-007 (7/7), NFR-001 (1/1), and AC-001–AC-008 (8/8) are individually mapped above. No other FR/NFR/AC IDs are defined in the approved KAN-3 requirements.

## Validation and Exit Criteria

- Phase 4 is complete only when this artifact is approved and the run-state records the approval. That approval does not authorize implementation.
- Phase 5 work starts only after the separate G-5 approval names the scoped task IDs and recommendations, and the Phase 3 approval record is reconciled.
- Every implementation task is complete only with its stated evidence and passing verification. An existing behavior can satisfy a task only when its baseline and test evidence are recorded.
- Release requires all FR/NFR/AC verification, completed DR-002 and DR-003 remediation evidence, complete WCAG 2.2 AA audit evidence, resolved browser policy/matrix and successful results, security checks, operational/rollback readiness, and explicit release approval.
- No migration, new service, live cross-session update, new browser family, new support target, dependency/tool, numeric performance target, or unapproved acceptance behavior may be introduced by inference.
- If execution shows approved requirements or architecture must change, stop affected work and seek explicit owner decision and reapproval before proceeding. No such semantic reapproval trigger was uncovered during planning.
- No production application code was changed, no package was installed, no Phase 5 work was dispatched, and no commit was made as part of this planning activity.

## Plan Maintenance

Update task status and evidence only after the corresponding approval gate is cleared. Record human decisions with date and scope; keep DR dispositions visible. Re-run the requirement-ID completeness check after any plan edit. Preserve all KAN-2 artifacts; this KAN-3 plan is intentionally separate from `artifacts/04-implementation-planning/impl-plan.md`.
