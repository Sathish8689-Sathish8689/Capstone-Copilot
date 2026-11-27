# KAN-3 Architecture Design

- **Status:** Architecture approved
- **Source requirements:** [Approved KAN-3 requirements](../01-requirements/requirements-KAN-3.md)
- **Requirements approval:** User approved the revised requirements, including A-001, on 2026-11-25.
- **Implementation inspected:** [To Do list repository](../../../../To%20Do%20list)
- **Last updated:** 2026-11-25

**Classification key:** **[Req]** approved requirement; **[Existing]** confirmed in inspected implementation; **[Rec]** architecture recommendation, not an approved product requirement; **[Assump]** user-approved A-001; **[Open]** remaining detail needing confirmation. This architecture does not establish that the current implementation conforms to the requirements.

## Architecture Overview

KAN-3 adds an account-level appearance preference with three mutually exclusive values: System Default, Light, and Dark. The existing React web client can resolve and render the effective appearance locally from the saved preference: explicit Light/Dark override the device appearance, while System Default follows that individual browser/device's OS appearance. **[Req: FR-002, FR-005, FR-006; Assump: A-001]**

**Recommended simplest feasible design [Rec]:** retain the existing web SPA, profile API, and SQLite user record. Let the client hold an unsaved preference draft, submit it through the authenticated profile update, and update shared client session/theme state only after the save succeeds. Store only the preference enum on the account; do not store or synchronize the device's OS theme. No new service, push channel, or database field is needed based on the inspected implementation.

This approach supports save-then-apply without reload, local OS appearance changes in System Default, and preference restoration on a later login/profile load on another supported device. Existing open sessions on other devices do not receive live updates. **[Req: FR-004–FR-007; Assump: A-001]**

The approved client scope is responsive desktop/tablet/mobile web on current Chrome, Edge, Firefox, and Safari. Exact version cutoffs are unspecified and remain a nonblocking detail. **[Assump: A-001; Open]**

## Architecture Goals and Principles

1. Keep the persisted choice exactly `system`, `light`, or `dark`; selection is mutually exclusive. **[Req: FR-002]**
2. Do not preview an unsaved choice. The applied theme changes only after the save operation has succeeded. **[Req: FR-004; business rule]**
3. Keep the effective appearance local to each browser/device. System Default follows that device's own OS/browser preference, not another device's resolved appearance. **[Req: FR-002, FR-006; Assump: A-001]**
4. Persist the choice as account profile data and load it with the authenticated user at login/profile load. **[Req: FR-005; Assump: A-001]**
5. On a failed save, preserve the current applied client theme and unsaved draft, explain the failure, and let the user retry explicitly. Never automatically retry. **[Req: FR-007]**
6. Use shared semantic theme tokens across screens; define a verification plan for WCAG 2.2 AA rather than treating the existing palette as proof of conformance. **[Req: NFR-001]**
7. Prefer existing application boundaries and browser capabilities; add infrastructure only if a confirmed requirement later needs it. **[Rec]**

## Requirements Analysis and Architecture Mapping

### Requirements inventory

| ID | Required behavior | Architectural consequence |
|---|---|---|
| FR-001 | Appearance is accessible under Application Preferences. | Keep the control in Settings/Preferences and label the section clearly. |
| FR-002 | Exactly one of System Default, Light, Dark; System Default follows the device; Light/Dark override device settings. | Use a three-option radio group; persist the selected mode and resolve System Default in each client. |
| FR-003 | System Default is selected for a new user without a prior preference. | Default the account preference to `system`; initialize the control from the saved/default account value. |
| FR-004 | After a successful Save, apply to all screens/components immediately without restart/reload. | Apply returned saved user state to the shared client session/document theme after success. No pre-save preview. |
| FR-005 | Retain preference on the account and restore across sessions and supported devices. | Persist account value; load it at login/profile load on each supported client. |
| FR-006 | In System Default, appearance updates automatically when device appearance changes. | Leave explicit theme override absent in System Default; browser-native color-scheme resolution updates locally. |
| FR-007 | On save failure, keep the prior applied theme, retain unsaved selection, show a clear error, permit manual retry, and do not retry automatically. | Separate applied state from draft; only change applied state after successful response; keep draft and provide user-initiated retry. |
| NFR-001 | Consistent styling/readability/contrast/accessibility across modes and WCAG 2.2 AA. | Use shared semantic tokens and verify affected screens and modes against WCAG 2.2 AA before claiming conformance. |
| AC-001 | Appearance can be found from Application Preferences. | Settings page and Appearance section navigation/content. |
| AC-002 | Three named mutually-exclusive radio options with the specified behavior. | Accessible radio group mapped to the three persisted enum values and per-device resolver. |
| AC-003 | No existing preference means System Default. | New-account and missing-value default is `system`. |
| AC-004 | Successful Save applies the selected mode across all screens/components immediately, without restart/reload. | Apply after authoritative save response through shared app/session theme state. |
| AC-005 | Later session or account load on another supported device restores the preference. | Fetch account preference at login/profile load on each supported client; no live update of already-open sessions. |
| AC-006 | System Default tracks device appearance changes automatically. | Browser-native `prefers-color-scheme` resolution on each device. |
| AC-007 | All three modes meet the stated consistency/accessibility goal and WCAG 2.2 AA. | Theme-token coverage plus mode-by-mode accessibility and contrast verification; current conformance is unverified. |
| AC-008 | Save failure preserves old applied theme and draft, has no automatic retry, and shows a clear error. | Failure branch retains applied state and draft; expose error and explicit retry action only. |

### Business rules, dependencies, assumptions, and remaining question

| Item | Classification | Architecture interpretation |
|---|---|---|
| Available modes are System Default, Light, Dark; exactly one is selected. | [Req] | Persist one enum value, not independent boolean flags. |
| System Default follows current device theme; Light and Dark override device settings. | [Req] | Resolve `system` locally; set explicit `light`/`dark` document mode for overrides. |
| New users default to System Default. | [Req] | Use `system` as the account/data default and UI initial choice when no prior preference exists. |
| Successful Save applies immediately across all screens, without reload. | [Req] | Publish the successful profile response to shared client state; shared styles update all mounted routes. |
| Preference is retained across sessions and supported devices. | [Req] | Server account value is authoritative on the next login/profile load. |
| Supported clients are responsive web on desktop/tablet/mobile, current Chrome/Edge/Firefox/Safari. | [Assump] A-001, user-approved | Design and verification scope; exact meaning of “current” version cutoffs is not specified. |
| Cross-device preference is restored at login/profile load; already-open sessions do not live-update. | [Assump] A-001, user-approved | No polling, WebSocket, push, or cross-session event synchronization. |
| System Default is independently resolved by each supported device's OS/browser. | [Req] user clarification | Store `system`, not a computed Light/Dark value or OS state. |
| WCAG 2.2 AA is the accessibility target. | [Req] user clarification | Define review and test evidence for the target; do not infer current conformance. |
| Browser/OS appearance and its changes are needed for System Default. | [Dependency] | Browser exposes `prefers-color-scheme`; compatibility is to be verified across A-001 clients. |
| Exact browser-version cutoff within “current” support. | [Open], nonblocking | Confirm/document a support policy and test matrix before implementation verification; no architecture service dependency. |
| No blocking requirements question remains. | [Req source] | Only exact supported browser-version cutoff remains a nonblocking detail. |

## High-Level System Architecture

```mermaid
flowchart LR
    U[User]
    subgraph DeviceA["Supported browser/device A"]
        UIA["Responsive web client\nPreferences + shared session"]
        ResA["Theme resolver + shared styles"]
        OSA["This device OS/browser\nprefers-color-scheme"]
        UIA --> ResA
        OSA --> ResA
    end
    subgraph DeviceB["Supported browser/device B"]
        UIB["Responsive web client\nlogin/profile load"]
        ResB["Theme resolver + shared styles"]
        OSB["This device OS/browser\nprefers-color-scheme"]
        UIB --> ResB
        OSB --> ResB
    end
    subgraph Server["Existing application server boundary"]
        API["Authenticated profile API"]
        DB[(SQLite account preference)]
        API <--> DB
    end
    U --> UIA
    U --> UIB
    UIA -->|"Save selection; apply only after success"| API
    API -->|"Saved user/theme response"| UIA
    UIB -->|"Login/profile load reads saved theme"| API
    API -->|"Account preference"| UIB
```

**Boundary and trust:** Browser clients are untrusted presentation clients. The authenticated server validates and persists the enum; the browser's OS appearance is used only to render the local `system` mode. The server does not accept a client-computed effective color as the account preference. **[Rec; existing authentication controls confirmed in source]**

## Component Architecture and Diagrams

```mermaid
flowchart TB
    subgraph Browser["One supported browser session"]
        Settings["Settings / Application Preferences"]
        Draft["Unsaved theme draft"]
        Session["Authenticated user/session state"]
        Resolver["Document theme resolver"]
        Tokens["Shared semantic CSS tokens and components"]
        OS["Local OS/browser appearance"]
        Settings -->|"select one; no preview"| Draft
        Settings -->|"Save draft"| API
        Session -->|"update applied theme"| Resolver
        Resolver --> Tokens
        OS -->|"only when saved mode = system"| Resolver
    end
    subgraph Server["Server"]
        API["Authenticated profile API"]
        API --> Auth["Session + CSRF authentication"]
        Auth --> Validate["Validate theme enum"]
        Validate --> Write["Transactional account profile update"]
        Write --> DB[(users.theme)]
        DB --> Write
        Write --> API
    end
    API -->|"success: saved public user"| Session
    API -.->|"failure response; no automatic retry"| Error["Clear error + retain draft"]
    Error -->|"user explicitly retries"| Settings
    Error -.->|"does not change"| Session
```

### Key component responsibilities and interfaces

| Component | Responsibility and interface | Current implementation evidence / design note |
|---|---|---|
| Settings / Appearance control | Present exactly three mutually-exclusive named radio options; keep selected-but-unsaved value as draft; submit on Save. | **[Existing]** `ProfilePage` currently exposes a `<select>` in Settings and has local `theme` draft state. **[Rec]** replace/select with an accessible radio group; current control does not yet satisfy the radio-specific acceptance form. |
| Save/application state | Submit the draft; do not apply on selection; update shared account/session state only after successful response; on error retain the currently applied state and draft. | **[Existing]** profile page calls `setUser(updated)` only after the request resolves, and its catch does not overwrite the theme draft. **[Rec]** make failure status and manual retry explicit in the theme save interaction, and ensure the retry invokes one user-triggered request only. |
| Session/profile loader | Supply saved `theme` during login and authenticated session/profile retrieval. | **[Existing]** `/auth/login`, `/auth/me`, and `GET /profile` return a public user containing `theme`; app boot calls `me()`. |
| Profile API | Authenticated `GET /profile` and `PATCH /profile`; validate enum; update user row and return refreshed public user. | **[Existing]** Express profile router with Zod enum; `PATCH` is behind `requireAuth` and returns `publicUser(fresh)`. |
| Account preference storage | Store one enum on the account; default to `system`; constrain accepted values. | **[Existing]** SQLite `users.theme` has `NOT NULL`, `DEFAULT 'system'`, and an enum `CHECK`. |
| Theme resolver | For saved Light/Dark set explicit document theme; for System Default remove override and let browser OS preference resolve. | **[Existing]** App sets/removes `documentElement.dataset.theme`; stylesheet has explicit dark tokens and a `prefers-color-scheme: dark` rule. |
| Shared theme system | Route all screens/components through shared tokens so a single document-level change propagates immediately. | **[Existing]** `styles.css` defines shared root tokens, but full token coverage and WCAG conformance are not verified. **[Rec]** audit all component styling for hard-coded colors and semantic states. |
| Error feedback and retry | Show clear nontechnical save error, preserve draft/current applied state, offer manual retry, and do not retry automatically. | **[Existing]** API client surfaces network/server errors and toast UI exists. **[Rec]** explicit retry affordance and accessible error messaging must be verified/implemented; existing generic toast alone is not evidence that AC-008 is fully met. |

## Technology Stack and Justifications

Choices below preserve the inspected application where feasible; they are not new platform constraints in the approved requirements.

| Concern | Existing / recommended choice | Rationale | Meaningful alternative and tradeoff | Classification |
|---|---|---|---|---|
| Client | Existing React + Vite + TypeScript SPA | Reuse current shared session and document-level styling; immediate application needs no page navigation. | Server-rendered full-page changes add complexity and conflict with seamless post-save update. | [Existing], retain [Rec] |
| Server/API | Existing Express 5 + TypeScript profile endpoints | Authenticated profile read/update already carries the `theme` property. | New theme-specific service/endpoint duplicates profile behavior without a requirement. | [Existing], retain [Rec] |
| Persistence | Existing SQLite `users.theme` | Already stores the account preference and constrains valid values. | Browser-only localStorage would not meet account/session/device restoration; a separate database is unnecessary on available evidence. | [Existing], retain [Rec] |
| Theme representation | `system \| light \| dark` enum | Directly maps to approved three-choice behavior. | Persisting resolved light/dark would lose System Default intent and device-local resolution. | [Req], existing model |
| System theme | CSS `prefers-color-scheme` with explicit document override | Browser-native, local to device, responds to OS setting changes without a service or reload. | JavaScript `matchMedia` listener is viable if JS behavior is needed, but duplicates browser CSS resolution. | [Existing], retain [Rec] |
| Appearance control | Native radio group in a fieldset/legend | Communicates one-of-three mutually exclusive choices and supports native keyboard interaction. | Existing `<select>` is compact but does not meet explicit radio-option acceptance criterion. | [Rec] |
| Cross-device sync | Read account preference at login/profile load only | Explicitly matches approved A-001; no active-session live updates required. | WebSocket, polling, or push adds infrastructure and operational responsibility contrary to approved scope. | [Assump], retain [Rec] |
| Accessibility verification | Automated and manual WCAG 2.2 AA review across modes and supported responsive layouts | WCAG 2.2 AA is the target; current implementation evidence is insufficient to claim compliance. | Relying only on a generic “contrast check” misses non-color accessibility criteria. | [Req] target; verification method [Rec] |

## Key Components and Their Responsibilities

1. **Preferences UI:** lives in the existing Settings page; the Appearance section contains the three options and a draft value separate from the applied theme.
2. **Profile-save interaction:** sends the chosen value as part of the existing authenticated profile update. It does not update the global applied theme on radio selection. On confirmed success it publishes the returned saved user to session state. On failure it leaves the applied state untouched, leaves the draft selectable, reports the error, and waits for an explicit user retry.
3. **Session/profile state:** is the source of the currently confirmed user preference for the current browser session. It receives account state at login/session load and after successful profile updates.
4. **Theme resolver:** maps `light` and `dark` to explicit root theme overrides. For `system`, removes explicit override and delegates to that browser's OS media preference.
5. **Shared styling:** consumes semantic CSS variables across routes/components so a root mode change restyles all screens without reload. Accessibility audit includes this shared layer and rendered content.
6. **Profile API and validation:** authenticates the user, checks the enum, persists the account setting atomically with the profile update, and returns the saved public user.
7. **Account storage:** retains the preference for subsequent login/profile loads. It stores the chosen mode, not the OS appearance of any device.
8. **No live-sync subsystem:** other open sessions keep their own last-loaded preference until a subsequent login/profile load; no cross-device notification is sent. **[Assump: A-001]**

## Component Interactions and Dependencies

```mermaid
sequenceDiagram
    actor User
    participant Pref as Preferences UI (draft)
    participant App as Applied session/theme
    participant API as Authenticated profile API
    participant DB as Account preference store
    participant OS as This device OS/browser

    User->>Pref: Select System Default / Light / Dark
    Note over Pref,App: Draft changes only; applied theme is unchanged (no preview)
    User->>Pref: Save
    Pref->>API: PATCH profile with draft theme
    API->>API: Authenticate, CSRF check, validate enum
    API->>DB: Transactional account update
    alt Save succeeds
        DB-->>API: Commit and read saved account
        API-->>Pref: Success with saved public user
        Pref->>App: Publish successful user state
        App->>App: Apply saved mode to document; all routes update
        opt Saved mode is System Default
            OS-->>App: Local prefers-color-scheme resolves/changes
            App->>App: Update effective appearance without reload
        end
    else Save fails
        API-->>Pref: Error response
        Note over Pref,App: Keep prior applied theme; retain unsaved draft
        Pref-->>User: Clear error; expose manual retry
        Note over Pref,API: No automatic retry
    end
```

## End-to-End Data Flow

### Initial session and cross-device restoration

1. A supported browser starts or the user logs in; the existing authentication flow returns the public user, including the saved theme (or `system` for a new account).
2. The client initializes applied theme state from that user. A profile load can likewise refresh the saved user value.
3. The theme resolver sets an explicit Light/Dark override, or removes it for System Default.
4. On another supported device, login/profile load independently retrieves the same account preference. If that preference is System Default, the device resolves it against its own OS/browser appearance.
5. A preference change made in one open session does not update another already-open session. The other session sees the saved value at its next login/profile load; there is no live synchronization. **[Assump: A-001]**

### Selection and successful Save

1. The user opens Settings/Application Preferences and selects one of the three options.
2. The UI updates only its draft radio selection; the currently applied theme stays unchanged until Save succeeds.
3. Save submits the draft to the authenticated profile API.
4. The API authenticates/CSRF-checks the request, validates the enum, updates the account in a transaction, and returns the refreshed user.
5. Only after receiving success does the client update shared session state. The root resolver then applies the saved mode, and shared tokens restyle all screens/components without reload or restart.
6. For saved System Default, the browser's local media preference determines light/dark. A later OS appearance change updates the CSS-resolved appearance without an API call or reload.

### Save failure and manual retry

1. A validation, server, database, or network error is surfaced to the save interaction.
2. Before a successful response, the client does not publish the draft as applied theme; current applied state remains, and the draft stays selected.
3. The UI communicates that the preference was not confirmed as saved and provides a manual retry. It does not automatically retry.
4. A user-triggered retry submits the retained draft. Setting the same enum again is safe/idempotent at the preference level; success then updates the applied state.
5. For a response lost after the server has committed, the client cannot infer commit status from the network error alone. It still keeps the last confirmed applied state and draft locally; a subsequent manual retry or later login/profile load obtains authoritative account state. The UI should avoid claiming definitively that the server did not commit when the outcome is unknown. This is a general distributed-request uncertainty, not a reason to add automatic retries.

## API and External Integration Architecture

No new API or external provider is indicated.

| Interface | Role and relevant contract |
|---|---|
| `POST /api/auth/login` | Existing login returns public user (including `theme`) and CSRF token. |
| `GET /api/auth/me` | Existing session reload returns current public user (including `theme`) and CSRF token. |
| `GET /api/profile` | Existing authenticated profile read returns the public user and stored preference. |
| `PATCH /api/profile` | Existing authenticated, CSRF-protected profile update accepts `theme: system \| light \| dark` and returns refreshed public user. |
| Browser/OS `prefers-color-scheme` | Supplies this browser/device's local System Default appearance and responds to OS setting changes. No theme value is sent to the server from this dependency. |

The account profile API/storage is the server authority. OS settings are local rendering inputs. No external appearance provider, analytics integration, WebSocket, polling, or push service is needed for the approved behavior.

## Database and Data Storage Architecture

**[Existing]** The schema already contains:

```sql
theme TEXT NOT NULL DEFAULT 'system'
CHECK (theme IN ('light', 'dark', 'system'))
```

The preference is a scalar on the user/account record. This supports one saved account choice for later sessions/devices while each browser independently resolves `system`. No KAN-3 schema change is indicated by the inspected code.

**[Rec]** Continue using parameterized profile updates and the existing transaction boundary. If the profile update fails before commit, rollback keeps the stored preference unchanged. Store neither OS theme nor per-device effective theme. A versioned profile preference or per-device records are not justified by the requirements.

An HTTP response can be lost after a successful database commit. On that ambiguous outcome, preserve the last confirmed browser-applied theme and draft until user retry or a later profile/session load reconciles with the account authority; do not silently infer whether the server committed.

## Security Architecture

- Reuse authenticated session handling for profile reads and writes. **[Existing]** The server's profile router requires authentication; state-changing calls require the CSRF token.
- Validate the mode server-side against the exact three-value enum; client validation alone is insufficient. **[Existing]**
- Keep the server-owned account row authoritative; do not trust a browser-supplied effective color or OS value.
- Use the existing user identity in the profile update boundary; do not accept a target user ID from the client for this preference. **[Existing]**
- Theme enum values are fixed tokens, not arbitrary CSS or markup. Escape/encode all other displayed values according to existing client practices.
- Reuse standard API error responses; present user-safe details and never reveal SQL/database internals.
- Theme preference is not an authentication secret. Do not log full profile payloads; request/status/error identifiers are sufficient for operational diagnostics.
- Existing production deployment guidance calls for TLS termination and secure session-cookie configuration; deployment details remain those of the host application rather than a new KAN-3 service.

## Scalability and Performance Considerations

- Theme resolution and switching occur client-side through a root attribute and CSS; no full-page navigation, service, or network call is required for OS appearance changes.
- Preference persistence is one small update to an existing account row. No cache invalidation or distributed synchronization is needed under the approved next-login/profile-load semantics.
- Responsive layouts and browser support are bounded by approved A-001, but exact current-version cutoffs and test matrix must be recorded before verification.
- No scale, latency, throughput, availability, or uptime target is stated. Do not claim numeric performance or availability.
- If account/session scale or operational hosting changes later, reconsider SQLite and deployment separately; KAN-3 alone provides no evidence requiring a database migration or added service.

## Error Handling and Logging Strategy

- Reuse the existing API error envelope and request identifier. The client already distinguishes network errors and structured API errors.
- Keep profile/session applied state unchanged until the API returns success; keep the draft after failure.
- Show a concise, actionable error and explicit retry affordance. The retry must only happen after a user action; no automatic retry, background retry, or silent resubmission.
- Where a request outcome is ambiguous due to connection loss, describe that the save could not be confirmed rather than asserting the server definitely rolled back. A manual retry or later account load reconciles state.
- Do not show a success message or apply draft theme on a failed/unconfirmed request.
- Use accessible status/error announcement semantics and ensure keyboard users can reach the retry action. Existing toast is `role=status`/`aria-live=polite`; verify that error and retry presentation is sufficiently clear and accessible.
- Reuse request-level operational logging and request IDs. Avoid logging theme/profile payloads or exposing storage internals to the user.

## Deployment and Infrastructure Architecture

No KAN-3-specific deployment component is recommended. The existing application runs a web client and API against its existing SQLite storage. The production deployment may continue to serve the built SPA and API as already described in the implementation README, but this repository's deployment setup is not a requirement-backed hosting constraint.

```mermaid
flowchart LR
    A["Supported browser/device A"] -->|"HTTPS/session"| Host["Existing web/API host"]
    B["Supported browser/device B"] -->|"HTTPS/session at login/profile load"| Host
    Host --> DB[(Existing SQLite account store)]
    OSA["Device A OS/browser theme"] --> A
    OSB["Device B OS/browser theme"] --> B
```

Each device uses its own OS/browser input for System Default. The host returns the persisted account mode at session/profile load. It does not broadcast changes to connected browsers.

## Non-Functional Requirements Considerations

### NFR-001 and AC-007: WCAG 2.2 AA target

**Requirement:** consistent styling, readability, contrast, and accessibility across all three modes; WCAG 2.2 AA is the target. **[Req]**

**Architectural approach [Rec]:**

1. Use shared semantic tokens for page/surface backgrounds, primary and secondary text, borders, links, focus indicators, buttons, form controls, disabled states, and status/error/success/warning meaning. Keep mode values centralized rather than maintaining per-component palettes.
2. For each of Light, Dark, and System Default's resolved light/dark appearances, verify text and non-text contrast against applicable WCAG 2.2 AA success criteria; do not assume that changing colors alone meets the full target.
3. Review non-color concerns too: semantic structure/headings, accessible names and grouping for the Appearance radio set, keyboard operation and visible focus, error identification, status announcements, zoom/reflow and responsive behavior, and relevant interaction states.
4. Test the complete affected screen/component inventory in all modes and at responsive desktop/tablet/mobile layouts on the approved browser family. Combine automated accessibility checks with manual keyboard, screen-reader/interaction, and contrast review. Record findings and remediation evidence during implementation/verification.
5. Include stateful surfaces (focus, hover, disabled, validation, toast/status, dialogs, calendar/task indicators) in audit scope; semantic colors must remain legible in each mode.

**Current implementation evidence and limitation:** the stylesheet has root color variables, a dark `prefers-color-scheme` rule, an explicit dark override, and a visible focus style. The repository inspection does not establish that every screen uses tokens, that each relevant color pair passes, or that the app meets WCAG 2.2 AA. Therefore, conformance is a required verification outcome, not a current-state claim. No numeric ratios or extra accessibility target beyond WCAG 2.2 AA are invented here.

## Architectural Assumptions and Constraints

| Item | Classification | Statement |
|---|---|---|
| Product behavior and target | [Req] | Approved source is KAN-3 requirements; WCAG target is 2.2 AA. |
| Supported client family | [Assump] | User-approved A-001: responsive web on desktop/tablet/mobile using current Chrome, Edge, Firefox, Safari. |
| Cross-device behavior | [Assump] | A saved account preference is restored at login/profile load on another supported device; already-open sessions do not live-update. |
| System Default resolution | [Req] | Each supported device's own OS/browser independently resolves the saved `system` setting. |
| Existing stack | [Existing] | React/Vite/TypeScript client; Express 5/TypeScript API; Node.js with built-in SQLite storage, as evidenced by source and repository documentation. |
| Existing account preference | [Existing] | `users.theme` already exists, defaults to `system`, has an enum constraint, and is returned in the public user. |
| UI controls and styling | [Existing] | Current Settings implementation uses a select; CSS contains root tokens and OS dark-mode resolution. Neither alone proves AC-002/NFR-001. |
| Hosting/provider/scale | [Open/not specified] | No new hosting provider, region, performance target, scale, or availability target is assumed. Retaining current setup is a provisional reuse recommendation. |
| Browser version cutoffs | [Open], nonblocking | “Current” is approved, exact version policy is not. Decide and document before implementation verification. |
| Existing test evidence | [Existing] | README says there are no browser end-to-end tests or device/browser compatibility matrix; this limits current verification evidence. |

## Risks and Mitigation Strategies

| Risk | Impact | Mitigation / evidence needed |
|---|---|---|
| Existing Appearance control is a `<select>`, not the required radio group. | AC-002 and FR-002 may not be accepted despite enum behavior. | Use a labelled fieldset/radio group and verify keyboard/assistive technology behavior. |
| Theme draft could be applied before save success. | Violates FR-004 timing and FR-007 failure behavior. | Keep draft and applied session values separate; test success and failure branches, including no preview. |
| Save failure feedback/retry might remain generic or unclear. | AC-008 not demonstrated. | Provide a clear accessible failure state and explicit manual retry; test that no automatic retry occurs and draft remains. |
| Network failure may happen after a successful server commit. | Client and account can temporarily disagree if the response is lost. | Keep the last confirmed local theme until user retry or next profile/session load; explain unconfirmed outcome without false certainty. |
| Existing theme colors/tokens may not satisfy WCAG 2.2 AA across all components/states. | NFR-001/AC-007 may fail. | Audit full rendered UI in every mode/state and supported responsive layouts; record fixes and verification evidence. |
| Browser version meaning of “current” is unspecified. | Compatibility test coverage could be inconsistent. | Establish a concrete cutoff policy before implementation verification; retain A-001 browser families. |
| Another open device retains stale mode until its next profile/session load. | User might expect live updates absent the approved scope. | Document no-live-sync behavior; ensure login/profile load refreshes the account mode. Do not add a synchronization service absent a changed requirement. |
| System Default may resolve differently across devices. | A single saved value can render light on one device and dark on another. | This is explicitly intended by the approved per-device rule; test both local OS preferences. |

## Open Questions and Pending Decisions

No blocking requirements questions remain. The previously unresolved requirement topics are settled in the approved requirements.

| ID | Remaining detail | Blocking? | Design/verification impact |
|---|---|---|---|
| PD-001 | Define the exact browser version cutoffs meant by “current” Chrome, Edge, Firefox, and Safari. | No — nonblocking detail | Document the supported-version policy and use it to finalize the compatibility test matrix. The approved browser families and device classes remain unchanged. |

The WCAG 2.2 AA target, per-device System Default semantics, after-save timing, failure behavior, and A-001 device/login-profile synchronization behavior are approved decisions, not open questions.

## Requirement Coverage Validation

Coverage classifications describe architectural coverage, not implementation completion or conformance. **“Addressed by design” does not mean verified.**

| ID | Architectural component / decision | Coverage and validation evidence or gap |
|---|---|---|
| FR-001 | Settings/Application Preferences UI | Addressed by design; existing Settings page exists. Verify Appearance is accessible there. |
| FR-002 | Appearance radio group; `system/light/dark` enum; local device resolver | Behavior mapped. Existing enum and resolver exist, but current UI is a select rather than radios; AC form remains a required change/verification. |
| FR-003 | Account default and initial UI state | Addressed by existing schema default `system`; verify initial account and Settings control behavior. |
| FR-004 | Draft → successful profile response → shared session/document resolver | Addressed by design and consistent with existing `setUser` after resolved update; confirm no pre-save preview and all routes update without reload. |
| FR-005 | Account storage and login/profile-load reads on supported clients | Addressed under approved A-001; existing account field and login/me/profile read paths confirmed. Browser/device compatibility remains to verify against current-version cutoff. |
| FR-006 | Local `prefers-color-scheme` handling when mode is `system` | Addressed by existing CSS mechanism; verify each approved browser updates on OS appearance change. |
| FR-007 | Separate applied state/draft; failure error and manual retry; no automatic retry | Required design is explicit; existing page preserves draft and does not update session on rejected request, but clear dedicated retry UX and no-auto-retry behavior require implementation verification. Ambiguous lost-response handling is described. |
| NFR-001 | Shared semantic theme tokens and WCAG 2.2 AA audit plan | Target is explicitly addressed architecturally, but conformance is **not established**. Full mode/component/state review and evidence are required. |
| AC-001 | Settings/Application Preferences | Addressed structurally; verify Appearance is discoverable in the page. |
| AC-002 | Three mutually-exclusive named radio options and mode semantics | Addressed by recommended control and resolver; existing select does not yet meet radio presentation criterion. Test System/Light/Dark behavior. |
| AC-003 | New user without preference gets System Default | Existing database default is `system`; verify provisioned account and initial selection. |
| AC-004 | Apply after successful Save, globally, immediately, no reload | Sequence specified; verify by switching saved mode on multiple screens and confirming no pre-save preview. |
| AC-005 | Preference restored on later session/another supported device | Account field plus login/profile load path addresses it; verify A-001 client matrix. No live update is required for already-open sessions. |
| AC-006 | System Default updates on device appearance change | Existing CSS uses local `prefers-color-scheme`; verify on each supported browser family and both OS appearance states. |
| AC-007 | Consistency/readability/contrast/accessibility at WCAG 2.2 AA | Verification plan defined; **not currently demonstrated** by inspected source. Requires complete audit and remediation evidence. |
| AC-008 | Failure preserves applied mode and draft; clear error; manual/no-auto retry | Desired failure state and flows specified; explicit accessible retry and automated/manual test evidence remain necessary. |

### Validation checklist

- [x] Source is the approved KAN-3 requirements artifact, including every FR-001–FR-007, NFR-001, AC-001–AC-008, A-001, business rule, dependency, and remaining open detail.
- [x] All requirement and acceptance criterion IDs appear individually in the traceability matrix.
- [x] Diagrams and flows show apply-after-success/no-preview, save failure preserving applied theme while retaining draft, per-device System Default, account restoration on next login/profile load, and no live synchronization to open sessions.
- [x] WCAG 2.2 AA is treated as the target; current conformance is not claimed.
- [x] Remaining browser-version cutoff is marked nonblocking; the earlier blocking-question framing and stale Phase-1 approval phrasing are removed.
- [x] Existing implementation facts are distinguished from requirements and recommendations; the current select and accessibility evidence gaps are explicit.
- [x] No application code or KAN-2 artifact is changed by this architecture update.

**Coverage conclusion:** Every listed requirement and acceptance criterion has an architectural mapping. This is a reviewable design, not proof of implementation acceptance: radio control, success/failure interaction details, browser compatibility, and WCAG 2.2 AA all require implementation/verification evidence. The architecture was approved by the user for Phase 3 review.
