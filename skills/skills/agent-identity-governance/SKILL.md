---
name: agent-identity-governance
description: Design, implement, provision, change or audit customer and agent identity, identity-bound age assurance, Passkey authentication, authorization and privacy boundaries in itentsiAuthManagement.
---

# itentsiAuthManagement — Identity and Access Governance

## Ownership and scope

Robert Software Labs, Inc. owns the product and policy model.

The platform governs customer and agent identity lifecycles, identity binding, age evidence, Passkey metadata, consent, capability grants, delegation, revocation and audit metadata.

External identity and relying-party systems are replaceable adapters.

## Separate decisions

- Identity: which verified customer or agent subject is represented?
- Authentication: what authenticator proves control of the account in this session?
- Age assurance: does trusted evidence prove the required threshold for that same verified subject?
- Authorization: may this subject perform this operation on this resource, for this purpose, in this environment, at this time?

Consent and applicable browser/OS permission are additional independent gates for device data.

A Passkey does not prove legal identity or age.

An LLM or GPU model is never an authority for these decisions.

## Approved technical baseline

- TypeScript implementation.
- JSON and JSON Schema configuration.
- PostgreSQL persistence.
- Web/PWA and iOS-compatible clients.
- Web-based provider-neutral LLM gateway.
- Optional GPU inference.

Development and delivery must not require a Mac, Xcode or SwiftUI.

## Lifecycle and policy

Register pending subjects with stable internal IDs, purpose, owner, environment and lifecycle status.

Start verification through a configured trusted provider.

Accept only authenticated provider results and bind provider subject to internal customer ID.

Reject ambiguity, mismatch, invalid signatures, stale results and revoked subjects.

Grant minimum capabilities from the registry.

Audit every state change.

Support suspension, revocation, re-verification, deletion and invalidation of dependent sessions/grants.

Evaluate:

- Principal.
- Subject.
- Capability.
- Action.
- Resource.
- Purpose.
- Data category.
- Environment.
- Time.
- Identity state.
- Evidence freshness.
- Consent.
- Platform permission.
- Policy version.

Default deny.

No wildcard grants.

Agents cannot grant themselves privileges.

Delegation cannot exceed the delegator's effective rights and must preserve the originating principal and audit chain.

## Canonical records

### Customer identity

- Internal customer ID.
- Provider ID.
- Opaque verified subject reference.
- State.
- Verification timestamp.
- Policy version.

### Age evidence

- Provider.
- Opaque evidence reference.
- Bound subject reference.
- Threshold.
- Result.
- Assurance level.
- Verified time.
- Expiry.
- Policy version.

### Passkey

- Credential ID.
- Subject reference.
- Relying-party ID.
- Status.
- Creation time.
- Last-use time if available.
- Revocation time.

Never store private keys.

### Consent

- Subject reference.
- Purpose.
- Exact data categories.
- Operations.
- Consent version.
- Grant time.
- Expiry/review time.
- Revocation time.

### Agent identity

- Agent ID.
- Owner.
- Purpose.
- Environment.
- Status.
- Provider subject reference.
- Authentication method.
- Capability grants.
- Adapter bindings.
- Delegation policy.
- Review time.
- Revocation state.

## Fail-closed and change workflow

Deny absent, unverified, suspended, revoked, ambiguous or mismatched identity.

Deny age-restricted access if evidence is absent, expired, unverifiable, below threshold or bound to another subject.

Deny device reads if any required consent, platform permission or policy gate is absent/revoked.

Provider outage means pending/unavailable, never success.

### Change workflow

1. Inspect current subject/grants.
2. Identify action and purpose.
3. Calculate least-privilege delta.
4. Obtain approval for privilege increases/sensitive reads.
5. Apply through owning adapter.
6. Read back non-secret metadata.
7. Report changed, verified, blocked and untested items separately.

## No implied integrations

Do not describe a provider, plugin, model, vault, LLM or GPU service as integrated unless a concrete adapter exists, is configured and has passed a connection test.

Development tools are not runtime dependencies.
