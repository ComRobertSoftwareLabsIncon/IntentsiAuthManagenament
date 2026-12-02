---
name: app-implementation
description: Build, extend or review the TypeScript Web/PWA and iOS-compatible client, API, state, adapters and identity workflows in itentsiAuthManagement. No Mac or Xcode required.
---

# Cross-platform Application Implementation

## Product and delivery constraints

- Product display name: `itentsiAuthManagement`.
- Attribution: `Robert Software Labs, Inc.`.
- Primary delivery: TypeScript and JSON.
- Target responsive Web/PWA and iOS-compatible browser client.
- Use a cloud-first workflow that can be operated from iPhone.
- Do not require macOS, Xcode, Swift, SwiftUI or a local desktop to develop, build, test or deploy the core product.
- PostgreSQL is the approved persistence layer.
- LLM integration is web-based and provider-neutral. GPU inference is optional and isolated.

## Architecture

Keep UI, API, domain logic, policy engine, identity provider, age assurance, WebAuthn relying-party service, device authorization, audit and LLM gateway separate.

Provider credentials stay server-side.

Use typed TypeScript contracts and versioned JSON schemas.

## Screens and flows

1. Dashboard: brand, service status and truthful verification states.
2. Identity verification: pending, verified, rejected, expired, suspended and retry states.
3. Age assurance: show threshold satisfied only after trusted evidence is accepted and bound to the same verified subject.
4. Passkeys: register, authenticate, list status, revoke and recover through a real WebAuthn relying party.
5. Consent: exact purpose, data categories, operations, retention, permission explanation, grant and revoke.
6. Privacy and audit: data categories, active grants, consent, retention, export and deletion requests.
7. Agent governance: agent identity, owner, purpose, capability grants, delegation and revocation.

## Client rules

- Never render success for pending or unverified state.
- Every asynchronous operation has loading, success, failure, cancellation and retry states.
- Validate API payloads against schemas at trust boundaries.
- Meet WCAG accessibility expectations; support keyboard navigation, screen readers, responsive layout and adequate touch targets.
- Never imply a device signal was read unless a platform adapter performed the read after every required gate passed.

## LLM and GPU boundaries

- LLMs may assist with explanation, support and non-authoritative workflow orchestration only.
- Never delegate identity proofing, age decisions, Passkey verification or authorization policy decisions to an LLM.
- Treat model output as untrusted; schema-validate and policy-check all proposed actions.
- GPU-backed inference is optional, replaceable and off the critical security path.
