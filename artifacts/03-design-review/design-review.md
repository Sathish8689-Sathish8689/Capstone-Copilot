# Architecture Design Review

- **Status:** Review complete; factual corrections applied; owner decisions pending
- **Review date:** 2026-11-17
- **Reviewer role:** Senior solution architect (AI assistant)
- **Reviewed architecture:** [architecture.md](../02-architecture/architecture.md)
- **Source of truth:** [requirements.md](../01-requirements/requirements.md) (Approved, KAN-2, 2026-11-17)
- **Production code changed:** No

## Executive Summary

The architecture (modular monolith, relational database, background worker, provider adapters) is proportionate to a single-user responsive web application and maps every requirement ID to a component. No component is missing for any FR, NFR, or AC.

The main weaknesses are not coverage but under-specified behavior in areas where the requirements are thin. The three most important are:

1. **Recurrence ownership (DR-001):** the data model attaches the recurrence rule to a single task row but generates new task rows, so deleting or finishing an occurrence can silently end the series.
2. **SMS has no destination (DR-002):** FR-008 lists SMS, but no phone number exists in the profile.
3. **Authentication scope and recovery (DR-003):** requirements are contradictory about login for a "single-user" app, and no password-recovery path exists.

Two factual defects were corrected in the architecture (diagram/prose mismatch, and an exactly-once delivery overclaim). Everything else is recorded as a recommendation with disposition **Pending**; no owner approval has been given for any recommendation.

## Review Scope and Method

- Read all of the approved requirements and the full architecture.
- Evaluated: requirement coverage, system boundary, component responsibilities, data ownership, flows, integrations, transaction and failure semantics, security, performance and scalability, reliability, deployment, observability, and diagram-to-prose consistency.
- Programmatically checked that every FR, NFR, and AC ID in the requirements appears in the architecture's coverage matrix, and compared open-question IDs between the two documents.
- Mermaid diagrams were reviewed by reading only; they were **not rendered** with a Mermaid tool in this review (see DR-014).
- Severity reflects impact on the project if unresolved: **High** = likely rework or a requirement that cannot be met as designed; **Medium** = notable behavior gap or risk; **Low** = minor or clarification.

## Findings and Dispositions

| ID | Severity | Evidence / finding | Impact | Recommendation | Disposition |
| --- | --- | --- | --- | --- | --- |
| DR-001 | High | Database section: `TASK ||--o| RECURRENCE_RULE` (rule belongs to one task row). Data Flow step 3 and A5: the next occurrence is created as a *new* task when the current one is completed. Deleting a task cascades to its rule (FR-002). | Deleting or archiving the current occurrence silently ends the series; unclear whether "delete" means one occurrence or the series; with generate-on-completion, future occurrences never appear in the calendar view (FR-013) and an uncompleted recurring task never repeats. Affects FR-009, FR-002, FR-013, AC-005. | Introduce a task-series concept (or copy the rule to each generated occurrence) and define: delete occurrence vs series, effect of archive, whether future occurrences are pre-generated for a horizon or generated on completion. Decide with owner together with OQ-002. | Pending (owner decision) |
| DR-002 | High | Requirements FR-016: profile fields are name, email, password. FR-008 and Decision: SMS is a reminder channel. Architecture OQ-010 / R1. | SMS reminders cannot be delivered; FR-008 and AC-005 cannot be fully met for SMS. Coverage exists on paper but is not achievable. | Add a phone number (with verification) to the profile requirements, or drop SMS from scope. Requires a requirements change. | Pending (requirements change needed) |
| DR-003 | High | Requirements: "single-user web app" vs FR-016 (password), FR-019/NFR-002 ("securely"), OQ-001. Architecture Security section assumes one authenticated account but defines no account provisioning and no password-reset flow. | If login is required and the password is lost, the single user is locked out, with login lockout/backoff making it worse. If login is not required, the Identity module and several controls are unnecessary. | Owner to confirm whether login is required. If yes, define provisioning (self-registration or seeded) and a recovery path (e.g., email reset link). If no, use deployment-level access control. | Pending (owner decision, OQ-001) |
| DR-004 | Medium | Architecture prose: "the worker never calls a provider directly; all deliveries pass through Notification". Component diagram drew `JR --> CH` and `CH --> NT`; sequence diagram showed the worker calling the provider directly. | Diagram contradicted prose and could lead to adapters bypassing the delivery log. | Align diagrams with prose. | **Addressed** (factual correction applied) |
| DR-005 | Medium | Architecture stated worker row locking and idempotency keys mean notifications are "never double-sent", while also stating at-least-once delivery (Goal 3). | Overclaim: a crash after provider acceptance and before state update causes a duplicate. Could mislead test planning. | Reword to at-least-once with reduced duplicates; update risk R4. | **Addressed** (factual correction applied) |
| DR-006 | Medium | Subtasks are child TASK rows (Database section); no rules for parent/child behavior. | Undefined: can a parent be completed with open subtasks, does completing a parent complete children, do subtasks appear in main lists, dashboard counts, overdue counts, calendar, and search, and what happens when a parent is archived. Affects FR-006, FR-011–014, FR-015. | Owner to define parent/subtask rules (with OQ-004); the data model supports either choice. | Pending (owner decision) |
| DR-007 | Medium | Data Flow step 5: archived tasks are excluded from default list and dashboard active counts; archived tasks must be completed (A4). | Completed count on the dashboard could drop after archiving, misreporting progress (FR-014). Whether the dashboard counts archived tasks as completed is undefined. | Define whether "completed" includes archived tasks (with OQ-006). | Pending (owner decision) |
| DR-008 | Medium | Architecture defines reminder creation and delete cascade only. | Reminder lifecycle is incomplete: should pending reminders be cancelled when a task is completed, archived, or its due date changes; are reminders re-created on restore; what happens to existing reminders when the user changes the time zone preference. Risk of notifying about finished tasks. Affects FR-008, FR-015, FR-017. | Define lifecycle rules: cancel on complete/archive/delete; recalculate on due-date or time-zone change; restore behavior (owner decision). | Pending |
| DR-009 | Medium | Sequence diagram: worker "Select due, undelivered reminders (lock rows)" then calls providers; Scalability: `FOR UPDATE SKIP LOCKED`. | Holding row locks across slow external provider calls ties up database connections and risks long transactions. The stale in-progress re-queue in Error Handling implies a lease model that is not stated. | Use a claim/lease pattern (mark rows claimed with an expiry, commit, then call providers); state this in the architecture. | Pending (design recommendation; not applied) |
| DR-010 | Medium | Email is both profile field (FR-016) and a notification destination (FR-008); no verification described. | An unverified or mistyped email sends reminders to the wrong address (data exposure) and is a possible account-takeover vector if used for recovery. | Require email verification on change; decide with DR-003. | Pending |
| DR-011 | Low | ER diagram: `NOTIFICATION` has no link to `TASK`; FR-018 allows notifications not tied to reminders; `DELIVERY` ties only to `REMINDER`. | In-app notifications cannot deep-link to the task; deleted tasks leave dangling references or message-only entries. | Add optional `task_id` to notifications and define behavior on task delete (e.g., remove or keep text-only). | Pending |
| DR-012 | Low | `TASK.due_at` is a timestamp; AC-003 says "due date". OQ-006 mentions "date and time". | Date-only vs date-and-time due is unresolved; storing a date-only due as a UTC instant causes day-shift bugs across time zones (FR-013, FR-014). | Decide granularity; if date-only, store as a calendar date plus user time zone at evaluation. | Pending |
| DR-013 | Low | Architecture introduced OQ-010–OQ-013; requirements define OQ-001–OQ-009 only. | Open-question IDs would diverge between the two artifacts. | Mark the new IDs as architecture-phase items and carry them into the requirements on next revision. | **Addressed** (note added in architecture); requirements update remains Pending |
| DR-014 | Low | Mermaid diagrams (six) were not machine-validated. The deployment diagram references node `A` outside and inside the `Private` subgraph, which may render inconsistently. | Diagrams could fail or render with misplaced nodes. | Render all diagrams in a Mermaid preview before relying on them; define `A` once. | Pending (verification not performed) |
| DR-015 | Low | FR-010 "search tasks" with a full-text index on title and description only. | Whether search covers subtasks, checklist items, and category names is undefined. | Define search scope. | Pending |

## Requirement Coverage Review

| Requirement set | Expected | Reviewed | Result |
| --- | ---: | --- | --- |
| Functional requirements | 19 (FR-001–FR-019) | 19 present in the architecture coverage matrix | All mapped to a component. Mapping is not the same as resolved behavior: FR-002, FR-006, FR-008, FR-009, FR-014, FR-015, FR-019 have open behavior (DR-001–DR-003, DR-006–DR-008). |
| Non-functional requirements | 3 (NFR-001–NFR-003) | 3 present | Mapped. NFR-003 states no targets and the architecture claims none. NFR-002 depends on OQ-001; NFR-001 lacks a supported-device list (OQ-012). |
| Acceptance criteria | 12 (AC-001–AC-012) | 12 present | Mapped. AC-005 cannot be satisfied for SMS (DR-002) and is incompletely defined for recurrence (DR-001). AC-008 depends on DR-007. |

Business rules (priority High/Medium/Low, user-defined categories, permanent deletion, single-user) are each represented in the architecture. Requirement OQ-001–OQ-009 are all carried into the architecture.

## Architecture Updates Made

Only factual corrections were applied to [architecture.md](../02-architecture/architecture.md):

1. Component diagram: `Reminder dispatcher → Notification → Channel adapters` (was dispatcher → adapters → Notification). (DR-004)
2. Sequence diagram: worker participant relabeled as acting through the Notification module and channel adapters. (DR-004)
3. Scalability and Error Handling sections and risk R4: replaced "never double-send" with at-least-once wording. (DR-005)
4. Open Questions section: noted that OQ-010–OQ-013 are architecture-phase IDs not yet in the requirements, and linked this review; status line updated. (DR-013)

No recommendation requiring product, security, or operations approval was applied.

## Decisions Requiring Owner Confirmation

1. **Login required?** (DR-003, OQ-001) and if yes, account provisioning and password recovery, email verification (DR-010).
2. **SMS:** add a phone number to the profile, or remove SMS (DR-002).
3. **Recurring tasks:** series model, delete occurrence vs series, generate on completion vs ahead of time (DR-001, OQ-002).
4. **Subtasks:** parent/child completion, visibility, counting, and archiving rules (DR-006, OQ-004).
5. **Dashboard and archive:** whether archived tasks count as completed; overdue definition (DR-007, OQ-006).
6. **Reminder lifecycle:** cancellation, restore, and time-zone change behavior (DR-008).
7. **Due-date granularity:** date only vs date and time (DR-012).
8. **Search scope** (DR-015).
9. **Worker claim/lease approach** (DR-009) and in-app notification linkage (DR-011), which are design recommendations awaiting acceptance.

## Final Cross-Check

- Every FR, NFR, and AC ID from the requirements is present in the architecture coverage matrix (verified programmatically: 19, 3, and 12).
- Component and sequence diagrams now agree with the written flow (worker → Notification → adapters). The other diagrams were checked by reading only (DR-014).
- Dispositions: Addressed = DR-004, DR-005, DR-013 (partly); all others Pending. No finding is recorded as agreed by the owner.
- All unresolved risks and questions remain visible in the architecture's Risks and Open Questions sections and in this review.
- Links between [architecture.md](../02-architecture/architecture.md), this review, and [requirements.md](../01-requirements/requirements.md) are consistent.
