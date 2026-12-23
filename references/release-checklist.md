# Software Quality Release Checklist

Use this as a practical release gate. Mark each item Pass / Fail / N/A and attach evidence.

## Scope
- [ ] Target platforms, versions, browsers, and devices are documented.
- [ ] Critical user journeys and acceptance criteria are documented.
- [ ] Data classification and security requirements are understood.

## Functionality
- [ ] Critical user journeys pass.
- [ ] Empty, invalid, boundary, duplicate, and failure cases are tested.
- [ ] Loading, empty, success, error, and disabled states are covered.
- [ ] Data integrity and migration behavior are verified.
- [ ] Destructive actions are guarded and recoverable.

## Security and privacy
- [ ] Authentication and server-side authorization are tested.
- [ ] Secrets are not committed or exposed in logs/client code.
- [ ] Input validation and output encoding are applied appropriately.
- [ ] Dependencies and secrets have been scanned.
- [ ] Sensitive data collection, storage, retention, and deletion are reviewed.
- [ ] Rate limiting and abuse controls are in place where needed.

## UX and accessibility
- [ ] Keyboard navigation and focus states work.
- [ ] Forms have labels and understandable errors.
- [ ] Contrast and screen-reader semantics are checked.
- [ ] Responsive layouts and text scaling are checked.
- [ ] Localization and right-to-left behavior are checked if supported.

## Performance and reliability
- [ ] Startup and critical interaction performance meet agreed budgets.
- [ ] Memory, CPU, network, and battery use are reasonable.
- [ ] Timeouts, retries, cancellation, and partial failures are tested.
- [ ] Logging and monitoring are actionable and avoid sensitive data.
- [ ] Backup restoration and recovery are tested where applicable.

## Platform and release
- [ ] Supported OS/browser/device matrix is tested.
- [ ] Install, update, rollback, and uninstall are tested where applicable.
- [ ] CI build and test pipeline passes.
- [ ] Release notes and user documentation are updated.
- [ ] No unresolved critical/high findings remain, or risks are explicitly accepted.
- [ ] Release owner and rollback/support plan are identified.

## Evidence
Build/version:
Commit:
Environment:
Tests run:
Known limitations:
Approver:
Date:
