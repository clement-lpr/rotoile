<!--
Sync Impact Report
Version change: uninitialized → 1.0.0 (initial adoption)
Modified principles:
- Unfilled template principle 1 → I. Security-First Design
- Unfilled template principle 2 → II. Input Validation at Trust Boundaries
- Unfilled template principle 3 → III. Microservice Boundaries and Contracts
- Unfilled template principle 4 → IV. Complete Code Documentation
- Unfilled template principle 5 → V. Verification and Review
Added sections: Security & Architecture Constraints; Development Workflow & Compliance
Removed sections: None
Follow-up TODO: Original ratification date is unknown.
-->
# RoToile Constitution

## Core Principles

### I. Security-First Design
Security is a release criterion throughout design, implementation, and review. Services MUST
use secure defaults and least-privilege access. Sensitive data, including credentials, MUST NOT
be written to logs. Rationale: security controls are most effective when built into each service
and verified before release.

### II. Input Validation at Trust Boundaries
Every user-controlled input MUST be validated server-side at each service ingress before it is
processed, persisted, or forwarded. Validation MUST enforce explicit type, format, size, and
domain constraints; invalid input MUST be rejected without unsafe coercion. Client-side checks
may improve usability but MUST NOT replace server-side validation.

### III. Microservice Boundaries and Contracts
Each service MUST own and enforce its business behavior and data access. Services MUST interact
through explicit, documented contracts, and MUST validate data received across service
boundaries. A service MUST NOT directly access another service's private datastore.

### IV. Complete Code Documentation
All code MUST be documented. Each module, class, and function MUST state its purpose and describe
its inputs, outputs, side effects, and errors where applicable. Public service contracts and
security assumptions MUST be documented. Comments MUST clarify non-obvious logic, and
documentation MUST be updated when behavior changes.

### V. Verification and Review
Changes MUST include automated tests for changed behavior. Input-validation changes MUST test
accepted and rejected cases; service-contract changes MUST include contract or integration
tests. Reviewers MUST verify compliance with this constitution before release.

## Security & Architecture Constraints

- Each service MUST enforce authorization for operations and data it owns; callers and other
  services MUST NOT be treated as trusted solely because they are internal.
- Service boundaries, data ownership, and externally consumed contracts MUST be documented.
- Security-sensitive exceptions MUST document the risk, rationale, approver, and expiration
  before release.

## Development Workflow & Compliance

- Every change MUST be reviewed for input-validation coverage, service-boundary compliance,
  relevant tests, and current documentation.
- A change that does not meet these requirements MUST NOT be released. Any approved exception
  MUST be explicit, risk-assessed, time-limited, and tracked for resolution.

## Governance

This constitution takes precedence over conflicting project practices. Amendments MUST be
proposed with a rationale and reviewed and approved by project maintainers before adoption.
Every amendment MUST update the version and last-amended date.

Versioning follows semantic versioning: MAJOR for removals or backward-incompatible
redefinitions of principles; MINOR for new principles or material expansions; PATCH for
clarifications and non-semantic wording changes. Reviewers MUST assess each change and release
for compliance with the principles above.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): original adoption date unknown | **Last Amended**: 2026-12-08
