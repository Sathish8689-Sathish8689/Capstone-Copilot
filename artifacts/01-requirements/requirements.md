# Requirements

- **Status:** Approved
- **Source type:** Jira
- **Source reference:** KAN-2 "To Do List Application" (Story, project "E Commerce", Jira status "Idea", priority Medium) — https://sathish8689.atlassian.net/browse/KAN-2
- **Source access:** Complete (issue description read via Atlassian MCP; the issue has no comments, attachments, subtasks, or linked issues)
- **Last updated:** 2026-11-17

## Summary
Provide a single-user, responsive web application where a user can create, organize, prioritize, schedule, and track tasks so that they can manage daily activities and complete tasks on time. Source statements are marked "KAN-2 AC#"; answers from the 2026-11-17 clarification session are marked "Decision".

## User Story
Quoted from KAN-2: "As a user, I want to create, view, edit, delete, organize, prioritize, schedule, and track my tasks, so that I can manage my daily activities efficiently and complete my tasks on time."

## Goals
- Let the user manage the full task lifecycle: create, view, edit, delete, complete, archive, and restore (KAN-2 AC1, AC8).
- Help the user organize, prioritize, and schedule tasks and track progress (KAN-2 user story, AC2–AC7).
- Help the user complete tasks on time through reminders and notifications (KAN-2 AC4, AC10).

## Scope
### In scope
- All 11 acceptance criteria of KAN-2.
- Single-user, responsive web application (Decision).
- User-defined categories (Decision).
- Reminder channels: in-app, email, push, and SMS (Decision).
- Profile fields: name, email, password; preferences: theme, time zone, default view, notification settings (Decision).

### Out of scope
- Nothing was explicitly excluded by the user ("nothing"). Capabilities not in KAN-2 or the decisions above (e.g., sharing, collaboration, attachments) are not part of these requirements.

## Functional Requirements
| ID | Requirement | Source or decision | Priority |
| --- | --- | --- | --- |
| FR-001 | The user can create, view, and edit tasks. | KAN-2 AC1 | Not specified |
| FR-002 | The user can delete a task. Deletion is permanent (not recoverable). | KAN-2 AC1; Decision ("permanent") — see OQ-005 | Not specified |
| FR-003 | The user can mark a task as completed or pending. | KAN-2 AC1 | Not specified |
| FR-004 | A task can have a description, a due date, a priority of High, Medium, or Low, and a category. | KAN-2 AC2 | Not specified |
| FR-005 | The user can create, rename, and delete their own categories and assign them to tasks. | KAN-2 AC2; Decision (user-defined) — see OQ-003 | Not specified |
| FR-006 | The user can create and manage subtasks for a task. | KAN-2 AC3 | Not specified |
| FR-007 | The user can create and manage checklists. | KAN-2 AC3 | Not specified |
| FR-008 | The user can set reminders for tasks. Reminders can be delivered via in-app, email, push, and SMS. | KAN-2 AC4; Decision (channels) — see OQ-002 | Not specified |
| FR-009 | The user can create recurring tasks. | KAN-2 AC4 | Not specified |
| FR-010 | The user can search tasks. | KAN-2 AC5 | Not specified |
| FR-011 | The user can filter tasks by status, priority, category, and due date. | KAN-2 AC5 | Not specified |
| FR-012 | The user can sort tasks by status, priority, category, and due date. | KAN-2 AC5 | Not specified |
| FR-013 | The user can view tasks in a list format and in a calendar format. | KAN-2 AC6 | Not specified |
| FR-014 | A dashboard shows the user's pending, completed, and overdue tasks. | KAN-2 AC7; Decision ("all" dashboard metrics) — see OQ-006 | Not specified |
| FR-015 | The user can archive completed tasks and restore archived tasks. | KAN-2 AC8 | Not specified |
| FR-016 | The user can manage their profile (name, email, password). | KAN-2 AC9; Decision (profile fields) | Not specified |
| FR-017 | The user can manage application preferences (theme, time zone, default view, notification settings). | KAN-2 AC9; Decision (preference list) | Not specified |
| FR-018 | The application provides appropriate notifications, input validations, and error messages. | KAN-2 AC10 — see OQ-007 | Not specified |
| FR-019 | The user can securely access and manage their tasks. | KAN-2 AC11 — see OQ-001 | Not specified |

## Non-Functional Requirements
| ID | Requirement | Source or decision | Priority |
| --- | --- | --- | --- |
| NFR-001 | The application is a web application that works across supported devices through a responsive layout. | KAN-2 AC11; Decision (responsive web) | Not specified |
| NFR-002 | Task data is accessed securely; the specific security measures are not yet defined. | KAN-2 AC11 — see OQ-001 | Not specified |
| NFR-003 | No performance, availability, accessibility, or data-volume targets. | Decision ("none") | N/A |

## Acceptance Criteria
| ID | Related requirement | Given | When | Then |
| --- | --- | --- | --- | --- |
| AC-001 | FR-001, FR-003 | A user is using the application | The user creates, views, or edits a task, or marks it completed or pending | The change is saved and reflected in the task view (KAN-2 AC1) |
| AC-002 | FR-002 | A task exists | The user deletes it | The task is permanently removed (KAN-2 AC1; Decision) |
| AC-003 | FR-004, FR-005 | The user is creating or editing a task | The user adds a description, due date, priority (High/Medium/Low), and category | The values are stored with the task (KAN-2 AC2) |
| AC-004 | FR-006, FR-007 | A task exists | The user creates or manages subtasks and checklists | They are stored with and shown under the task (KAN-2 AC3) |
| AC-005 | FR-008, FR-009 | A task exists | The user sets a reminder or recurrence | The reminder is delivered and the recurring task is generated according to the setting (KAN-2 AC4) |
| AC-006 | FR-010, FR-011, FR-012 | Tasks exist | The user searches, filters, or sorts by status, priority, category, or due date | Matching tasks are shown in the requested order (KAN-2 AC5) |
| AC-007 | FR-013 | Tasks exist | The user selects list or calendar view | Tasks are displayed in the selected format (KAN-2 AC6) |
| AC-008 | FR-014 | Tasks exist | The user opens the dashboard | Pending, completed, and overdue tasks are shown (KAN-2 AC7) |
| AC-009 | FR-015 | A completed task exists | The user archives it, then restores it | The task moves to the archive and back to the active list (KAN-2 AC8) |
| AC-010 | FR-016, FR-017 | The user is in profile or settings | The user changes profile details or preferences | The changes are saved and applied (KAN-2 AC9) |
| AC-011 | FR-018 | Invalid input, an error, or a notifiable event occurs | The condition is detected | An appropriate notification, validation, or error message is shown (KAN-2 AC10) |
| AC-012 | FR-019, NFR-001, NFR-002 | The user uses a supported device | The user accesses and manages tasks | Access is secure and works on supported devices (KAN-2 AC11) |

## Business Rules and Constraints
- Priority values are limited to High, Medium, and Low (KAN-2 AC2).
- Categories are user-defined (Decision).
- Deleted tasks are permanently removed (Decision).
- Single-user web application (Decision).

## Dependencies
- Delivery services for email, push, and SMS reminders are implied by the chosen channels; none are identified in the source (see OQ-002).

## Assumptions
- None confirmed.

## Open Questions
- **OQ-001:** The user said "single-user web app", but profile management includes a password and KAN-2 AC11 requires "secure access". Is login/authentication required? What does "securely" mean? Deferred to architecture/review unless answered.
- **OQ-002:** Reminder details are not defined: how far ahead of a due date a reminder can be set, which recurrence patterns apply (daily/weekly/monthly/custom), and how email, push, and SMS are provided.
- **OQ-003:** Can a task have more than one category? Can categories be shared across tasks (assumed yes but unconfirmed)?
- **OQ-004:** How do checklists differ from subtasks? Is subtask nesting limited to one level? (Not answered.)
- **OQ-005:** The answer "permanent" was given for delete and archive. Is deletion permanent, and are archived tasks kept indefinitely with no retention period? Can only completed tasks be archived (per KAN-2 AC8)?
- **OQ-006:** "All" dashboard metrics was requested; which metrics exactly beyond pending/completed/overdue counts? Is a task overdue when its due date, or date and time, has passed?
- **OQ-007:** Which events trigger notifications beyond reminders, and what are the validation rules (e.g., required fields, length limits)?
- **OQ-008:** Priority per requirement (MoSCoW or High/Medium/Low) has not been set by the user.
- **OQ-009:** The Jira project is named "E Commerce" and the issue is in status "Idea"; confirm that the To-Do List application is a standalone product and not part of an e-commerce system.
