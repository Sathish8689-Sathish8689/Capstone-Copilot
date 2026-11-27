# Changelog Entry (Draft)

> Based on the implementation and verification reports, not a verified Git diff. Reconcile with actual changed files before submission. This entry is not a release announcement.

## Added
- A single-user responsive To-Do application with task management, categories, subtasks, checklists, reminders, recurrence, calendar, dashboard, profile settings, and in-app notifications (reported implementation scope).

## Changed
- Login throttling was changed to track account and IP failures independently, reclaim stale entries, and bound limiter storage (CR-002; reported fixed and verified 2026-11-20).

## Fixed
- Addressed a login-throttling bypass involving rotating email/IP values (CR-002; 55 server tests, typecheck, and build were reported passing on 2026-11-20).

## Not included in this entry
- Email/push provider delivery and SMS are not implemented as approved functionality; requirements alignment remains unresolved.
