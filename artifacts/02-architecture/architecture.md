# Architecture Design

- **Status:** Reviewed draft; owner decisions pending (see [design-review.md](../03-design-review/design-review.md))
- **Source requirements:** [requirements.md](../01-requirements/requirements.md) (status: Approved, KAN-2 "To Do List Application", last updated 2026-11-17)
- **Last updated:** 2026-11-17

Legend: **[Req]** = stated in approved requirements; **[Rec]** = architecture recommendation (provisional unless confirmed); **[Assump]** = assumption; **[Open]** = pending decision (links to OQ-### in the requirements).

## Architecture Overview

This document proposes the architecture for a single-user, responsive To-Do List web application **[Req: FR-001–FR-019, NFR-001–NFR-003]**. The user manages tasks (create, edit, complete, delete, archive, restore), organizes them (priority, user-defined categories, subtasks, checklists), schedules them (due dates, reminders, recurrence), finds and views them (search, filter, sort, list and calendar views, dashboard), and manages a profile and preferences.

**Recommended style [Rec]: modular monolith with a separate background worker.**
- A responsive single-page web client (installable as a PWA so push notifications work on mobile browsers).
- One versioned HTTP/JSON API application organized into strict business modules.
- One relational database as the system of record.
- A background worker (same codebase, separate process) that evaluates due reminders, generates recurring tasks, and delivers notifications through email, push, and SMS provider adapters.

The scale is a single user and the requirements state no numeric performance, availability, or volume targets (NFR-003), so microservices or event streaming would be disproportionate. Module boundaries and a `user_id` on every owned row keep a later move to multiple users or separate services possible without redesign.

All technology choices below are **provisional**: platform, team skills, hosting provider, region, and email/SMS/push providers are unspecified.

## Architecture Goals and Principles

1. **Traceability.** Every FR/NFR/AC maps to a component or control (see Requirement Coverage Validation).
2. **Simplicity proportional to need.** One deployable API, one database, one worker.
3. **Reliable reminders.** Reminder and recurrence state lives in the database, not in memory; delivery is at-least-once with idempotent de-duplication.
4. **Secure by default.** Authenticated access, ownership checks on every query, TLS, hashed credentials, validated input.
5. **Time-correct.** Store instants in UTC; render and evaluate dates in the user's time-zone preference (FR-017).
6. **Responsive, device-independent UI.** One web client for all supported devices (NFR-001).
7. **Do not invent product behavior.** Undefined behavior is listed as pending decisions, with a provisional default marked as such.

## Requirements Analysis and Architecture Mapping

**System boundary.** Inside: web client, API, worker, database. Outside: browser/OS push services, email provider, SMS provider, DNS/TLS/hosting.

**Actor.** One user (single-user web app, Decision) [Req].

**Key workflows.** Task lifecycle; organization (categories, subtasks, checklists); scheduling (reminders, recurrence); discovery (search/filter/sort, list/calendar); tracking (dashboard); archive/restore; profile and preferences; notifications and error feedback.

**Requirement-to-architecture mapping (summary).**

| Requirement area | Architectural response |
| --- | --- |
| Task CRUD, status, delete (FR-001–003) | Tasks module; REST resource; hard delete cascades to children |
| Task attributes, categories (FR-004–005) | Tasks and Categories modules; enum priority; per-user categories |
| Subtasks, checklists (FR-006–007) | Child task rows (subtasks) and checklist item rows |
| Reminders, recurrence (FR-008–009) | Scheduling module + worker + Notification module with channel adapters |
| Search/filter/sort, views (FR-010–013) | Query service with indexed filters; date-range endpoint for calendar |
| Dashboard (FR-014) | Aggregation queries computed on demand |
| Archive/restore (FR-015) | `archived_at` flag on tasks |
| Profile and preferences (FR-016–017) | Identity and Preferences modules |
| Notifications, validation, errors (FR-018) | Validation layer, standard error envelope, in-app notification feed, UI toasts |
| Secure access, responsive web (FR-019, NFR-001–002) | Auth/session, TLS, ownership checks; responsive SPA |

**Constraints from requirements:** priority limited to High/Medium/Low; categories user-defined; deletion permanent; single-user; no stated performance/availability targets.

## High-Level System Architecture

```mermaid
flowchart LR
    User([User - browser on any device])
    subgraph Client["Web Client (responsive SPA / PWA)"]
        UI[UI: list, calendar, dashboard, settings]
        SW[Service worker: push receiver]
    end
    subgraph Backend["Application backend"]
        API[API application - modular monolith]
        WRK[Background worker]
    end
    DB[(Relational database)]
    subgraph Ext["External providers"]
        EM[Email provider]
        SM[SMS provider]
        PS[Web Push service]
    end
    User --> UI
    UI -->|HTTPS JSON| API
    API --> DB
    WRK --> DB
    WRK --> EM
    WRK --> SM
    WRK --> PS
    PS --> SW
    SW --> User
```

Security boundary: the browser is untrusted; the API is the only component exposed publicly; the database and worker are in a private network segment and are not publicly reachable.

## Component Architecture and Diagrams

```mermaid
flowchart TB
    subgraph SPA["Web Client"]
        V1[Task views: list / calendar]
        V2[Task editor: subtasks, checklist, reminders, recurrence]
        V3[Dashboard]
        V4[Profile and preferences]
        V5[Notification center and toasts]
    end
    subgraph API["API application"]
        GW[HTTP layer: routing, validation, error envelope, rate limiting]
        AU[Identity and Session module]
        TK[Tasks module]
        CT[Categories module]
        QS[Query and Search service]
        DS[Dashboard service]
        PF[Profile and Preferences module]
        SC[Scheduling module: reminders and recurrence rules]
        NT[Notification module: in-app feed, delivery log]
    end
    subgraph WORKER["Worker"]
        JR[Reminder dispatcher]
        JC[Recurrence generator]
        CH[Channel adapters: email, SMS, push]
    end
    DB[(Database)]
    SPA --> GW
    GW --> AU
    GW --> TK
    GW --> CT
    GW --> QS
    GW --> DS
    GW --> PF
    TK --> SC
    TK --> CT
    SC --> DB
    NT --> DB
    AU --> DB
    TK --> DB
    CT --> DB
    QS --> DB
    DS --> DB
    PF --> DB
    JR --> DB
    JC --> DB
    JR --> NT
    NT --> CH
```

## Technology Stack and Justifications

All items are **[Rec] provisional**.

| Concern | Recommendation | Justification | Alternatives |
| --- | --- | --- | --- |
| Client | TypeScript SPA (e.g., React) with responsive CSS, PWA manifest and service worker | NFR-001 requires responsive web; push (FR-008) on mobile browsers needs a service worker | Server-rendered pages (simpler, weaker push/calendar interactivity) |
| API | TypeScript on Node.js with a structured framework (e.g., NestJS) in one deployable | Shared language with client; module system suits modular monolith | Python/Django, .NET, Java/Spring — equally valid if team prefers |
| Database | PostgreSQL | Relational integrity for task trees, date-range and text queries, transactions, JSON for recurrence rule | SQLite (simpler, weaker concurrency with a worker), document DB (weaker relational integrity) |
| Job scheduling | Database-backed job/queue table polled by the worker | Durable, no extra infrastructure; sufficient for one user | Redis queue, cloud scheduler/queue (adds infrastructure) |
| Push | Web Push (VAPID) | Standards-based; no native app required | Native mobile push (not in scope: web app only) |
| Email / SMS | Third-party providers behind adapter interfaces | Avoids running mail/SMS infrastructure; swappable | Self-hosted SMTP (deliverability burden) |
| Password hashing | Argon2id (or bcrypt) | Industry practice | — |
| Observability | Structured JSON logs, request IDs | Supports error-handling strategy | Full tracing stack (disproportionate for now) |

## Key Components and Their Responsibilities

| Component | Responsibilities | Inputs → Outputs | Depends on |
| --- | --- | --- | --- |
| Web client | Responsive UI, list/calendar rendering, forms and client-side validation, receives push | User actions → API calls; API data → views | API, push service |
| HTTP layer | Authentication check, schema validation, rate limiting, consistent error envelope | Requests → validated commands or 4xx/5xx | All modules |
| Identity and Session | Credential verification, session issuance/expiry, password change | Credentials → session | Database |
| Tasks | Task CRUD, status, delete, archive/restore, subtasks, checklist items | Commands → persisted state, scheduling events | Categories, Scheduling, Database |
| Categories | Create/rename/delete user-defined categories; assignment | Commands → categories | Database |
| Query and Search | Text search, filter, sort, date-range for calendar | Query params → task lists | Database |
| Dashboard | Counts of pending, completed, overdue (plus any metrics decided in OQ-006) | Request → aggregates | Database |
| Profile and Preferences | Name, email, password; theme, time zone, default view, notification settings | Commands → stored settings | Identity, Database |
| Scheduling | Persist reminder and recurrence definitions; compute next fire/occurrence times in user time zone | Task changes → reminder/recurrence rows | Database |
| Notification | In-app feed, delivery log, per-channel preferences, de-duplication | Dispatch requests → deliveries | Channel adapters, Database |
| Worker: Reminder dispatcher | Find due reminders, create delivery records, call adapters, retry failures | Clock + DB → notifications | Notification, adapters |
| Worker: Recurrence generator | Create the next occurrence of a recurring task | Completed occurrence/schedule → new task | Tasks, Scheduling |
| Channel adapters | Uniform interface to email, SMS, Web Push providers | Message → provider call → result | External providers |

## Component Interactions and Dependencies

- Modules interact only through in-process interfaces; no module reads another module's tables directly except through that module's service (keeps boundaries enforceable).
- Tasks → Scheduling: when a task's due date, reminder, or recurrence changes, Scheduling recalculates reminder rows in the same database transaction.
- Worker → Notification → adapters: the worker never calls a provider directly; all deliveries pass through Notification so every attempt is logged.
- Delete: Tasks deletes the task, its subtasks, checklist items, reminders, and pending jobs in one transaction (FR-002 permanence).

```mermaid
sequenceDiagram
    autonumber
    participant U as User (browser)
    participant API as API
    participant DB as Database
    participant W as Worker (via Notification module and channel adapters)
    participant P as Channel provider
    U->>API: POST /tasks (due date, reminder, channels)
    API->>API: Authenticate, validate
    API->>DB: Insert task + reminder rows (one transaction)
    API-->>U: 201 Created
    loop Polling interval
        W->>DB: Select due, undelivered reminders (lock rows)
        W->>DB: Insert delivery record (idempotency key)
        W->>P: Send via email / SMS / push
        alt Success
            P-->>W: Accepted
            W->>DB: Mark delivered; add in-app notification
        else Failure
            P-->>W: Error
            W->>DB: Record attempt, schedule retry with backoff
        end
    end
    U->>API: GET /notifications
    API-->>U: In-app notifications
```

## End-to-End Data Flow

1. **Create/edit:** client validates → API validates (authoritative) → Tasks persists → Scheduling updates reminders → response.
2. **View:** client requests list (filters, sort, page) or calendar range → Query service reads indexed columns → client renders in the user's time zone.
3. **Complete a recurring task:** Tasks marks complete → Recurrence generator creates the next occurrence from the stored rule, and Scheduling creates its reminders **[Rec; see OQ-002 for patterns]**.
4. **Reminder:** worker detects `remind_at <= now` → dispatches per selected channels → logs deliveries → in-app notification appears in the feed.
5. **Archive/restore:** Tasks sets or clears `archived_at`; archived tasks are excluded from the default list and dashboard active counts and appear in an Archive view.
6. **Dashboard:** Dashboard service runs aggregate queries on pending, completed, and overdue tasks.
7. **Preferences:** saved to Preferences; time zone and notification settings are read by Scheduling and Notification at evaluation time.

```mermaid
flowchart LR
    A[User action] --> B[Client validation]
    B --> C[API validation and ownership check]
    C --> D[(Database transaction)]
    D --> E[Scheduling rows]
    E --> F[Worker poll]
    F --> G[Notification module]
    G --> H[Email / SMS / Push]
    G --> I[In-app feed]
    I --> J[Client refresh]
```

## API and External Integration Architecture

**API style [Rec]:** versioned REST/JSON (`/api/v1`), cookie-based session, consistent error envelope (`code`, `message`, `fieldErrors[]`, `requestId`), pagination for lists, standard HTTP status codes. Concrete paths are for implementation planning; resources are:

| Resource | Operations | Requirements |
| --- | --- | --- |
| `/tasks` | create, read, update, delete; filter, sort, search, date range; status change; archive, restore | FR-001–004, FR-010–013, FR-015 |
| `/tasks/{id}/subtasks`, `/tasks/{id}/checklist` | CRUD | FR-006, FR-007 |
| `/tasks/{id}/reminders`, `recurrence` | CRUD | FR-008, FR-009 |
| `/categories` | CRUD | FR-005 |
| `/dashboard` | read | FR-014 |
| `/notifications` | list, mark read | FR-008, FR-018 |
| `/push-subscriptions` | register, remove | FR-008 |
| `/me`, `/me/preferences`, `/auth/*` | profile, preferences, login/logout, password change | FR-016, FR-017, FR-019 |

**External integrations (all behind adapter interfaces):**

| System | Purpose | Contract | Failure handling |
| --- | --- | --- | --- |
| Email provider | Email reminders/notifications | Send message to profile email | Retry with backoff; log; fall back to in-app |
| SMS provider | SMS reminders | Send text to a phone number (**not captured in profile, see OQ-010**) | Retry; log; in-app fallback |
| Web Push service | Push to browser/device | Standard Web Push with stored subscription | Remove expired subscriptions; retry transient errors |

## Database and Data Storage Architecture

Relational database, UTC timestamps, `user_id` on all owned tables **[Rec]**.

```mermaid
erDiagram
    USER ||--o{ TASK : owns
    USER ||--o{ CATEGORY : defines
    USER ||--|| PREFERENCES : has
    USER ||--o{ PUSH_SUBSCRIPTION : registers
    USER ||--o{ NOTIFICATION : receives
    CATEGORY ||--o{ TASK : classifies
    TASK ||--o{ TASK : "has subtasks"
    TASK ||--o{ CHECKLIST_ITEM : contains
    TASK ||--o{ REMINDER : schedules
    TASK ||--o| RECURRENCE_RULE : repeats
    REMINDER ||--o{ DELIVERY : "attempted as"
    USER {
        uuid id
        string name
        string email
        string password_hash
    }
    PREFERENCES {
        string theme
        string time_zone
        string default_view
        json notification_settings
    }
    CATEGORY {
        uuid id
        string name
    }
    TASK {
        uuid id
        uuid parent_task_id
        uuid category_id
        string title
        string description
        string priority
        timestamp due_at
        string status
        timestamp completed_at
        timestamp archived_at
    }
    CHECKLIST_ITEM {
        uuid id
        string text
        bool is_done
        int position
    }
    REMINDER {
        uuid id
        timestamp remind_at
        string channels
        string state
    }
    RECURRENCE_RULE {
        uuid id
        json rule
        timestamp next_occurrence_at
    }
    DELIVERY {
        uuid id
        string channel
        string idempotency_key
        string state
        int attempts
    }
    NOTIFICATION {
        uuid id
        string message
        bool is_read
    }
    PUSH_SUBSCRIPTION {
        uuid id
        string endpoint
    }
```

**Decisions and rules.**
- `priority` is constrained to `High`, `Medium`, `Low` **[Req]**; `status` is `pending` or `completed` **[Req]**.
- **Overdue** is derived at query time: `status = pending`, not archived, and `due_at < now` **[Assump, see OQ-006]**; not stored, so it cannot go stale.
- Subtasks are child task rows with `parent_task_id`, limited to one level **[Rec, see OQ-004]**; checklist items are lightweight rows with text and a done flag.
- Category is a single optional foreign key on a task **[Rec, see OQ-003]**.
- Deleting a task hard-deletes its subtasks, checklist items, reminders, and delivery records in one transaction **[Req: permanent]**. Deleting a category leaves tasks uncategorized **[Rec]**.
- Archive is a flag (`archived_at`), allowed only for completed tasks **[Rec per KAN-2 AC8; OQ-005]**; archived data is kept with no retention limit **[Assump; OQ-005]**.
- Indexes (non-numeric guidance): `(user_id, status, due_at)`, `(user_id, priority)`, `(user_id, category_id)`, reminder `(state, remind_at)`, and a full-text index over title and description for search.
- Backups and restore: scheduled database backups at the hosting provider; frequency/retention not specified **[Open]**.

## Security Architecture

| Threat / need | Control |
| --- | --- |
| Unauthorized access (FR-019, NFR-002) | Authenticated session for all API calls except login; ownership check (`user_id`) on every query and mutation |
| Credential theft | Argon2id/bcrypt hashes; login rate limiting and lockout/backoff; password change requires current password |
| Session hijack / CSRF | Secure, HttpOnly, SameSite cookies; CSRF token on state-changing requests; session expiry and logout invalidation |
| Transport | TLS everywhere, HSTS |
| Injection / XSS | Parameterized queries; schema validation; output encoding; Content-Security-Policy |
| Secrets | Provider API keys and VAPID keys in a secrets manager or environment-level secret store, never in source |
| Data at rest | Provider-managed disk/database encryption **[Rec]** |
| PII in logs | Do not log passwords, tokens, or full message bodies; mask email/phone |
| Third-party data | Only the minimum (recipient address, message text) is sent to email/SMS/push providers |

**Open [OQ-001]:** the requirements say "single-user" yet include password management and secure access. The design assumes **one authenticated account** (login required). How that account is provisioned (self-registration vs seeded) is undecided. If no login is wanted, a deployment-level access control (e.g., private network or reverse-proxy auth) is the alternative, and Identity module scope reduces.

## Scalability and Performance Considerations

- No numeric targets exist (NFR-003); none are claimed.
- One API instance and one worker are sufficient for a single user. Stateless API with database-held sessions permits adding instances later.
- Pagination and indexed filters protect list/search/calendar queries; calendar fetches only the visible date range.
- Worker polling uses row locking (`SELECT … FOR UPDATE SKIP LOCKED`) so multiple workers do not claim the same reminder at the same time. Delivery to external providers remains at-least-once (see Error Handling and Logging Strategy).
- Dashboard aggregates are computed on demand; caching is deferred until measured need.

## Error Handling and Logging Strategy

- **Validation (FR-018):** client-side for responsiveness, server-side as authority; field-level errors in the error envelope (e.g., missing title, invalid priority, due date format, invalid reminder time).
- **User-facing errors:** clear messages via inline form errors and toasts; no stack traces exposed; request ID shown for support.
- **Notifications (FR-018):** in-app feed for reminders and system events; further notification triggers undefined **[OQ-007]**.
- **Delivery failures:** bounded retries with backoff; permanent failures recorded; in-app notification is the guaranteed fallback channel.
- **Idempotency:** delivery keyed by `(reminder_id, channel)` so retries and worker restarts do not create duplicate delivery records. Delivery is at-least-once: if a worker fails after a provider accepts a message but before the delivery is marked, that message can be sent again, because providers cannot be made exactly-once from this side.
- **Reconciliation:** on worker start and periodically, reminders due in the past with state `pending` are dispatched (missed-while-down recovery); stale `in-progress` deliveries are re-queued.
- **Logging:** structured JSON logs with request ID, user ID, module, outcome; separate log of delivery attempts; log levels configurable.

## Deployment and Infrastructure Architecture

```mermaid
flowchart LR
    B([Browser]) -->|HTTPS| LB[Reverse proxy / TLS termination]
    LB --> S[Static web assets]
    LB --> A[API process]
    subgraph Private["Private network"]
        A --> D[(Managed PostgreSQL)]
        W[Worker process] --> D
    end
    W --> X[Email / SMS / Push providers]
```

- **[Rec]** Containerized API and worker from one build; static client served from the same origin (simplifies cookies/CSRF) or a CDN.
- Environments: development, staging, production **[Rec]**; configuration via environment variables; database migrations versioned and run at deploy.
- Hosting provider, region, and CI/CD tooling are not specified **[Open]**.
- Health endpoints for API and worker; the worker's last-run heartbeat is monitored so missed reminder processing is visible.

## Non-Functional Requirements Considerations

| NFR | Treatment |
| --- | --- |
| NFR-001 Responsive web across supported devices | Mobile-first responsive SPA; PWA for push on mobile browsers; supported browser/device list to be defined **[Open]** |
| NFR-002 Secure access | Security Architecture controls; specific meaning of "securely" pending OQ-001 |
| NFR-003 No performance/availability/accessibility/volume targets | No targets claimed. Accessible markup (semantic HTML, keyboard support) is recommended practice but not a stated requirement **[Rec]** |

## Architectural Assumptions and Constraints

**Constraints (from requirements):** single-user; web only (responsive); priority High/Medium/Low; user-defined categories; permanent delete; channels in-app/email/push/SMS; profile and preference fields as listed.

**Assumptions (architecture-level, unconfirmed):**
- A1: Login is required for the single account (OQ-001).
- A2: One category per task; one-level subtasks; checklists are separate from subtasks (OQ-003, OQ-004).
- A3: Overdue = pending and due time passed (OQ-006).
- A4: Only completed tasks can be archived; archives kept indefinitely (OQ-005).
- A5: Recurring next occurrence is created when the current occurrence is completed (OQ-002).
- A6: Reminders are expressed as absolute times or offsets from the due date; limits undefined (OQ-002).
- A7: Providers for email, SMS, and push are third-party services accessed over the internet.

## Risks and Mitigation Strategies

| # | Risk | Mitigation |
| --- | --- | --- |
| R1 | SMS requires a phone number, but the profile has none (OQ-010) | Decide whether to add a phone field to the profile; until then SMS cannot be delivered |
| R2 | Push on iOS/some browsers requires PWA installation and permission | Provide in-app and email fallback; document browser support |
| R3 | Missed reminders if worker is down | DB-persisted reminders, catch-up reconciliation, heartbeat monitoring |
| R4 | Duplicate notifications from retries (at-least-once delivery) | Idempotency keys and unique constraint on `(reminder_id, channel)` reduce, but cannot fully eliminate, duplicates after a crash between provider acceptance and state update |
| R5 | Time-zone/DST errors in reminders and recurrence | Store UTC; compute using IANA time zone; test DST transitions |
| R6 | Ambiguous requirements (OQ list) lead to rework | Resolve before Phase 4 or accept the provisional defaults above |
| R7 | SMS/email provider cost and compliance (consent, opt-out) | Opt-in per channel in notification settings; compliance review before enabling SMS |
| R8 | Permanent delete cannot be undone | Confirmation step in UI before delete (UX recommendation; behavior otherwise per requirement) |

## Open Questions and Pending Decisions

Carried from requirements: **OQ-001** login/authentication and meaning of "secure"; **OQ-002** reminder lead time, recurrence patterns, provider approach; **OQ-003** multiple categories; **OQ-004** checklist vs subtask and nesting; **OQ-005** delete/archive permanence and eligibility; **OQ-006** dashboard metrics and overdue definition; **OQ-007** notification triggers and validation rules; **OQ-008** requirement priorities not set; **OQ-009** standalone product vs part of e-commerce project.

New from architecture analysis (these IDs exist only in this document; they are not yet in the requirements artifact and must be added there if the owner accepts them). Design-review findings that remain pending are in [design-review.md](../03-design-review/design-review.md).
- **OQ-010 (new):** SMS needs a phone number, but the requirements' profile fields are name, email, password only. Should a phone number be added to the profile? (Requires a requirements update.)
- **OQ-011 (new):** Hosting provider, region, and email/SMS/push providers.
- **OQ-012 (new):** Supported browsers/devices list for NFR-001.
- **OQ-013 (new):** Data backup frequency and retention expectations.

## Requirement Coverage Validation

### Functional requirements
| ID | Addressed by | Notes |
| --- | --- | --- |
| FR-001 | Tasks module; `/tasks`; TASK table | |
| FR-002 | Tasks module hard delete cascade | Permanence per Decision |
| FR-003 | Tasks module; `status` field | |
| FR-004 | TASK fields: description, due_at, priority, category_id | |
| FR-005 | Categories module; CATEGORY table | OQ-003 |
| FR-006 | Subtasks as child TASK rows | OQ-004 |
| FR-007 | CHECKLIST_ITEM table | OQ-004 |
| FR-008 | Scheduling, Notification, worker, adapters; REMINDER/DELIVERY/NOTIFICATION | OQ-002; SMS gap OQ-010 |
| FR-009 | RECURRENCE_RULE; Recurrence generator | OQ-002 |
| FR-010 | Query and Search service; full-text index | |
| FR-011 | Query service filters on status, priority, category, due date | |
| FR-012 | Query service sort on same fields | |
| FR-013 | List view; calendar date-range endpoint | |
| FR-014 | Dashboard service | OQ-006 |
| FR-015 | `archived_at`; archive/restore endpoints | OQ-005 |
| FR-016 | Identity and Profile modules | |
| FR-017 | PREFERENCES table; Preferences module | |
| FR-018 | Validation layer, error envelope, in-app feed, toasts | OQ-007 |
| FR-019 | Identity/Session, ownership checks, TLS | OQ-001 |

### Non-functional requirements
| ID | Addressed by | Notes |
| --- | --- | --- |
| NFR-001 | Responsive SPA/PWA | OQ-012 |
| NFR-002 | Security Architecture | OQ-001 |
| NFR-003 | No targets claimed; documented in Scalability section | |

### Acceptance criteria
| ID | Verified through | Components |
| --- | --- | --- |
| AC-001 | Create/view/edit/complete flow | Tasks, `/tasks` |
| AC-002 | Delete cascade is permanent | Tasks, transaction |
| AC-003 | Task attribute persistence | Tasks, Categories |
| AC-004 | Subtask and checklist persistence | Tasks, CHECKLIST_ITEM |
| AC-005 | Reminder delivery and recurrence generation | Scheduling, worker, adapters |
| AC-006 | Search/filter/sort results | Query service |
| AC-007 | List and calendar views | Client views, date-range query |
| AC-008 | Dashboard counts | Dashboard service |
| AC-009 | Archive and restore | Tasks, `archived_at` |
| AC-010 | Profile/preference save and apply | Identity, Preferences |
| AC-011 | Validation, notification, error messages | HTTP layer, Notification, client |
| AC-012 | Secure access on supported devices | Identity/Session, TLS, responsive client |

### Business rules, dependencies, and assumptions from requirements
| Item | Addressed by |
| --- | --- |
| Priority High/Medium/Low | Constrained enum in TASK |
| User-defined categories | Categories module |
| Permanent deletion | Hard delete cascade |
| Single-user web app | System boundary; one account; `user_id` kept for future-proofing |
| Dependency: email/push/SMS delivery services | Channel adapters and external provider integrations |
| Requirements assumptions: none confirmed | All architecture assumptions A1–A7 are labeled unconfirmed |

### Unresolved gaps
- SMS delivery cannot be fully designed without a phone number source (OQ-010).
- Login/authentication scope is unconfirmed (OQ-001).
- Recurrence patterns, reminder lead time, and notification triggers are undefined (OQ-002, OQ-007); the design supports a generic rule structure but the concrete behavior needs confirmation.
- No requirement is left without a component; all FR-001–FR-019, NFR-001–NFR-003, and AC-001–AC-012 are mapped.
