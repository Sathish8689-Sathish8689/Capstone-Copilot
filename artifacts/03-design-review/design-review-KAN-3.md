# KAN-3 Architecture Design Review

- **Status:** Approved by user on 2026-11-25
- **Review date:** 2026-11-25
- **Reviewed architecture:** `artifacts/02-architecture/architecture-KAN-3.md`
- **Source of truth:** `artifacts/01-requirements/requirements-KAN-3.md`
- **Production code changed:** No

## Executive Summary

The KAN-3 architecture maps all approved FR, NFR, and AC IDs to explicit components and flows. The design is consistent with the approved A-001 assumptions: account preference is server-authoritative, `system` resolves locally per browser/device, restoration occurs at login/profile load, and already-open sessions do not live-update.

The architecture has one concrete documentation approval inconsistency that was corrected during this review: it stated that approval was pending even though the run state and user approval record show the architecture was approved for Phase 3. Remaining readiness issues are implementation/verification evidence gaps rather than unresolved requirement decisions: the current control is a select rather than the required radio group, dedicated accessible retry behavior is not demonstrated, and WCAG/browser verification has not been performed. The implementation repository was inspected only to validate these claims; no implementation remediation was made.

## Review Scope and Method

The review covered the complete approved KAN-3 requirements and architecture, including component boundaries, data ownership and flows, transactions and failure semantics, security, scalability/performance, deployment, observability, diagrams, alternatives, residual risks, WCAG 2.2 AA verification strategy, and approved A-001 behavior. Implementation evidence was used to distinguish established design facts from unverified behavior.

## Findings and Dispositions

| ID | Severity | Evidence / finding | Impact | Requirement / area | Recommendation | Disposition |
| --- | --- | --- | --- | --- | --- | --- |
| DR-001 | Medium | `architecture-KAN-3.md` line 3 originally called the architecture “draft — unapproved”; the final coverage paragraph at line 397 likewise said human Phase 2 approval remained pending. This contradicted `artifacts/orchestration/run-state.md`, where Phase 2 is Complete and the architecture was approved on 2026-11-25. | Stale status could make the gate/review state ambiguous and imply architecture approval was not granted. | Document consistency / run state | Update the architecture status and coverage conclusion to reflect that architecture is approved; retain design-review approval as separate and unapproved. | **Addressed** — factual correction made in the architecture. No product decision was changed. |
| DR-002 | Medium | Architecture lines 141, 161, 371, and 379 explicitly identify the existing `<select>` as an implementation gap against FR-002/AC-002. Source evidence: `ProfilePage.tsx` lines 84–86 uses a select and also names the first option “System” rather than the approved “System Default” label. | The design permits the radio form and exact semantics, but current UI evidence does not establish acceptance of AC-002. | FR-002; AC-002 | Implement a labelled fieldset/native radio group and exact three option labels; verify keyboard and assistive-technology behavior. This is implementation evidence/remediation, not an owner approval decision. | **Pending** — architecture already specifies the required radio design; implementation and verification remain unresolved. |
| DR-003 | Medium | Architecture lines 229–236 and 345–347 require an accessible clear failure state, retained draft, explicit manual retry, and no automatic retry. Implementation evidence: `ProfilePage.tsx` line 33 updates session state only after success, and the catch leaves the theme draft; however it has no dedicated retry control. `context.tsx` lines 27 and 42–46 auto-dismisses toasts after five seconds and renders generic status/`aria-live=polite` toasts rather than a dedicated error/Retry affordance. | The code may allow retry by resubmitting the same Save form, but the architecture requirement for clear, durable, accessible feedback and explicit retry affordance is not demonstrated. AC-008 readiness cannot be claimed. | FR-007; AC-008 | Define and verify a dedicated accessible error/retry interaction that retains the unsaved choice and prior applied theme and does not auto-retry. | **Pending** — design behavior is specified, but implementation/verification evidence is absent. |
| DR-004 | Low | Architecture line 321 originally said “representative complete screens/components,” which could be read as a sampling plan and weakened NFR-001/AC-007's requirement to cover consistent styling across the application. The risk table and limitations also establish that WCAG conformance is not currently proved and no browser compatibility matrix exists. | Ambiguity or sampling could leave uncovered components/states and prevent an evidence-based WCAG or browser acceptance conclusion. | NFR-001; AC-007; PD-001 | The architecture line was corrected to require the complete affected screen/component inventory. Complete the automated/manual cross-mode, responsive, keyboard, screen-reader, and contrast audit; record remediation evidence. Separately, record the exact “current” browser-version policy if it is needed to finalize the A-001 test matrix. | **Partially addressed** — WCAG scope wording is corrected; browser policy and WCAG evidence remain pending. |

## Requirement Coverage Review

| Requirement set | Expected | Reviewed | Result |
| --- | ---: | --- | --- |
| Functional requirements | 7 | 7 | Each of FR-001–FR-007 has an architectural response and requirement-level flow. |
| Non-functional requirements | 1 | 1 | NFR-001 maps to semantic tokens plus an explicit WCAG 2.2 AA verification plan. Conformance is correctly not claimed. |
| Acceptance criteria | 8 | 8 | AC-001–AC-008 each appear in the architecture traceability matrix and corresponding component/flow evidence. |

| ID | Architectural coverage evidence | Coverage status / remaining validation |
| --- | --- | --- |
| FR-001 / AC-001 | Architecture lines 34–35, 135–148, and 223–224 place Appearance in Settings/Application Preferences and route it from the existing Settings page. | Addressed by design; verify discoverability in implementation. |
| FR-002 / AC-002 | Architecture lines 38, 46, 114, 141, 161, and 379 define an exclusive radio group, exact enum, and per-device resolver. | Addressed by design; current select is a pending implementation gap (DR-002). |
| FR-003 / AC-003 | Architecture lines 39, 49, 82, and 378 use `system` as the account/UI default. | Existing schema and seed behavior support this; verify initial account/control state. |
| FR-004 / AC-004 | Architecture lines 40, 50, 168, 223–227, and 373–374 separate draft from confirmed session state and apply after successful profile response. | Addressed by design; verify no preview and immediate all-route update. |
| FR-005 / AC-005 | Architecture lines 41, 51, 219–223, and 382 use account storage plus login/profile-load restoration. | Addressed under approved A-001; no already-open session live update is required. |
| FR-006 / AC-006 | Architecture lines 42, 52, 150, 222, 227, and 383 use CSS `prefers-color-scheme` for local `system` resolution. | Addressed by design; verify OS changes across the approved browser family. |
| FR-007 / AC-008 | Architecture lines 43, 52, 229–236, 347, and 384 specify retained applied theme/draft, clear failure, manual retry, and no automatic retry. | Behavior is specified but dedicated accessible retry evidence is pending (DR-003). |
| NFR-001 / AC-007 | Architecture lines 44, 53, 313–324 specify semantic tokens and WCAG 2.2 AA verification, including non-color concerns and stateful surfaces. | Scope is addressed; conformance and evidence remain pending. Browser policy is separate PD-001. |

## Architecture Updates Made

1. Corrected the architecture status to “Architecture approved,” consistent with run-state evidence and explicit user approval.
2. Corrected the final coverage statement to preserve the approved architecture gate while leaving design review unapproved.
3. Tightened the WCAG verification wording from “representative complete screens/components” to the complete affected screen/component inventory.

No application source code or KAN-2 artifact was changed.

## Decisions Requiring Owner Confirmation

| ID | Decision / detail | Status | Design impact |
| --- | --- | --- | --- |
| PD-001 | Exact version cutoffs for “current” Chrome, Edge, Firefox, and Safari. | **Pending owner confirmation / implementation policy** | Finalize the A-001 compatibility test matrix. The approved browser families, device classes, and no-live-sync behavior remain unchanged; this is nonblocking to architecture. |

No other requirements decision is unresolved. The radio, failure, WCAG, per-device, and no-live-sync meanings are explicitly approved and are not reopened here.

## Final Cross-Check

- The complete approved requirements artifact and complete architecture-KAN-3 document were reviewed.
- Every FR-001–FR-007, NFR-001, and AC-001–AC-008 is represented individually.
- Approved A-001 behavior is consistent across prose and diagrams.
- The component diagram, sequence diagram, API contracts, data store, and failure flow agree on one account enum and per-device effective resolution.
- The architecture’s transaction, retry, and network-ambiguity treatment is consistent with current implementation evidence.
- The user approved this design review on 2026-11-25 and authorized Phase 4. Approval does not assert implementation acceptance or WCAG conformance.
- PR/readiness implications: planning may proceed under the approved Phase 4 gate. Before a PR may be considered acceptance-ready, KAN-3-specific radio labels/control behavior, save-failure retry accessibility, complete-mode WCAG evidence, and supported-browser verification evidence must be resolved or explicitly tracked.
