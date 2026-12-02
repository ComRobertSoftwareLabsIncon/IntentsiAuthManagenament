
---
name: adapter-contracts
description: Define provider-neutral TypeScript interfaces, versioned JSON API contracts, capability registration and backend boundaries for identity and authorization.
---

# Provider-neutral Adapter Contracts

## Required adapters

The platform must expose provider-neutral interfaces for the following components:

- `CustomerIdentityProvider`: start verification, retrieve authenticated result, map provider subject, suspend/revoke.
- `AgeAssuranceProvider`: verify threshold for an already verified subject and return evidence bound to that subject.
- `PasskeyRelyingParty`: issue WebAuthn registration/assertion challenges and verify completed ceremonies server-side.
- `DeviceAuthorizationProvider`: query platform permission, request permission through platform UX, and gate data reads.
- `AuditEventSink`: append immutable decision metadata without secrets or raw sensitive payloads.
- `PolicyDecisionPoint`: evaluate subject, capability, resource, action, purpose, data category, environment, time, consent and platform permission.
- `LLMGateway`: optional web API for non-authoritative assistance; must not implement trust decisions.
- `GPUInferenceProvider`: optional inference execution adapter; never required by core identity or authorization flows.

## Capability IDs

The following capability identifiers are supported:

- `identity.verify`
- `identity.read.self`
- `age.assurance`
- `passkeys.register`
- `passkeys.authenticate`
- `passkeys.revoke`
- `device-data.read.interaction-metadata`
- `consent.grant`
- `consent.revoke`
- `privacy.read`
- `audit.read`
- `agent.delegate`

No wildcard grants.

Registry entries describe owner, risk tier, allowed resources, approval requirement and revocation behavior.

## API contract rules

Use:

- TypeScript interfaces.
- Versioned JSON schemas.
- Typed errors.
- Correlation IDs.
- Idempotency keys for writes.
- Bounded retries.
- Timeouts.
- Pagination.
- Explicit status enums.

Return opaque evidence references rather than documents.

All write endpoints authenticate and authorize server-side. Never trust client-provided `verified` booleans.

## Provider independence

Select adapters through validated JSON configuration.

Do not hard-code one identity vendor, LLM model, cloud, GPU provider or database implementation.

Optional integrations must be explicitly configured, independently replaceable and connection-tested before being described as active.
