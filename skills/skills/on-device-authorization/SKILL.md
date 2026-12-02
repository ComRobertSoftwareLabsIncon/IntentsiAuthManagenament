---
name: on-device-authorization
description: Govern purpose-bound consent, browser/OS permission checks, device interaction signals, local processing and revocation in itentsiAuthManagement.
---

# Device Data Authorization

## Three independent gates

Before any read or observation, require all applicable checks:

1. Explicit, purpose-specific application consent.
2. Applicable browser/operating-system permission or entitlement.
3. Policy approval for principal, data category, operation, resource, environment and time window.

A grant at one layer never implies a grant at another.

## Consent record

Record:

- Subject reference.
- Purpose.
- Exact data categories.
- Allowed operations.
- Consent version.
- Grant time.
- Expiry/review condition.
- Revocation time.

Never use broad scopes such as `all-device-data`.

## Collection limits

- Request just in time.
- Explain why a data category is needed before prompting.
- Process locally where feasible.
- Do not infer consent from continued use.
- Do not silently monitor.
- Do not bypass system prompts.
- Do not transmit raw interaction streams to an LLM/server without a separately authorized purpose and transfer policy.

## Revocation and tests

Revocation blocks subsequent reads, cancels active observers/tasks where possible and invalidates dependent capabilities.

Test:

- Absent consent.
- Wrong consent.
- Expired consent.
- Revoked consent.
- Denied platform permission.
- Revoked platform permission.
- Wrong subject.
- Wrong data category.
- Authorized access case.
