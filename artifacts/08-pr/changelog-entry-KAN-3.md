# Changelog Entry — KAN-3 (Draft)

> Review-only draft based on the current intended KAN-3 application diff. Not a release announcement.

## [Unreleased]

### Added
- Added System Default, Light, and Dark appearance choices with a dedicated save action and manual retry after a save error.
- Added API tests for saved appearance preference defaults, persistence, and validation/security boundaries.
- Added repeatable client tests for appearance draft/save/failure behavior, shared theme persistence after Dashboard navigation, selected CSS token contrast thresholds, calendar semantics/target sizing, and task-editor focus handling.
- Added client Vitest/jsdom test configuration and wired client tests into the root test command.

### Changed
- Separated appearance preference saving from profile detail saving so the applied theme changes only after a successful response.
- Added responsive layout styling for the appearance radio group.
- Replaced the calendar's custom ARIA grid with a labelled native table and semantic weekday headers/week rows.
- Isolated the task-editor dialog from background content and added keyboard focus containment and focus restoration.
- Strengthened shared border tokens in light and dark palettes; configured the server Vitest fork pool with disabled file parallelism for repeatable Windows test execution.
- Updated the README test-script description to include both server and client suites.

### Fixed
- Corrected the dark-mode notification count foreground token for its danger-color background. This addresses one measured contrast pair only; overall WCAG 2.2 AA conformance is not established.
- Corrected measured low-contrast shared border token pairs. Automated checks cover selected CSS token pairs only and do not establish full WCAG 2.2 AA conformance.
- Fixed the calendar task controls' undersized click targets by setting a 24px minimum height and full-cell width; this change has focused CSS regression coverage, not a full rendered accessibility audit.
