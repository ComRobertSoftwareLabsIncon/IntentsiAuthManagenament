---
name: qa-release
description: Prepare, test, package and release itentsiAuthManagement through cloud CI with explicit readiness evidence; no Mac or Xcode dependency.
---

# QA and Release

## Preflight

- Confirm product identity and Robert Software Labs attribution.
- Validate TypeScript typecheck, lint and production build.
- Validate all versioned JSON schemas and configuration.
- Run PostgreSQL migrations against an isolated test database.
- Verify identity, age-assurance and WebAuthn relying-party adapters are configured for the target environment.
- Verify secrets are absent from client bundles, repository, logs and screenshots.
- Verify LLM gateway is optional and excluded from trust decisions; GPU is optional.

## Functional and security tests

Test identity lifecycle; age evidence subject binding and expiry; WebAuthn registration/assertion; consent grant/revocation; browser/OS permission denial; policy evaluation; provider outage; retries/cancellation; account suspension/deletion; replay; privilege escalation; malformed adapter responses and audit integrity.

## Accessibility

Test screen-reader semantics, keyboard navigation, responsive iPhone layouts, contrast, reduced motion, focus visibility and touch target sizing.

## Release decision

Use `READY`, `READY WITH LIMITATIONS` or `BLOCKED`. Include CI run, runtime versions, database migration status, test results, provider readiness, unresolved risks and owner approvals. Do not claim native iOS binary or App Store readiness; native packaging is outside the approved core delivery.
