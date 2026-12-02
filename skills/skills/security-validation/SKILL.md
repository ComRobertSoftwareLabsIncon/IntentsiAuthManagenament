---
name: security-validation
description: Threat-model, test, audit or release-gate identity, age assurance, WebAuthn Passkeys, consent, privacy, LLM boundaries and capability controls.
---

# Security Validation and Release Gate

## Threat model

Protect identity binding, age evidence, WebAuthn ceremonies, consent, device data, capability grants, provider credentials, LLM tool boundaries and audit integrity. Consider account takeover, subject substitution, challenge replay, phishing/origin confusion, consent laundering, stale evidence, privilege escalation, provider compromise, prompt injection, malicious model output, log leakage and malformed adapter responses.

## Mandatory invariants

- Age evidence subject equals the authenticated verified identity subject.
- Age evidence is authentic, fresh and meets the configured threshold.
- WebAuthn challenges are unpredictable, one-time, origin/RP-bound and verified by the relying party.
- Device reads require app consent + applicable OS/browser permission + policy allow.
- No agent can grant itself privileges or read unrelated secrets/identity data.
- Secrets and private keys never enter logs, prompts, source code, client bundles or plugin metadata.
- LLM/GPU components cannot approve identity, age, authentication or authorization decisions.
- Revocation blocks future operations and invalidates dependent grants/sessions where supported.

## Test matrix

Run unit tests for schema validation and policy evaluation; adapter contract tests for signatures, timeout, malformed payload and retries; integration tests for identity → age → Passkey → authorization; UI/accessibility tests; and security tests for replay, subject mismatch, expired claims, revoked consent, prompt injection and privilege escalation.

## Release blockers

Do not release as production-ready if identity/age provider verification, relying-party validation, permission gates, secret management, audit integrity or revocation are incomplete, or if model output can override policy.

## Reporting

Report each requirement as `PASS`, `FAIL`, `NOT RUN` or `BLOCKED`; include environment, evidence, test identifier and remaining risk. Never convert “not tested” into “passed”.
