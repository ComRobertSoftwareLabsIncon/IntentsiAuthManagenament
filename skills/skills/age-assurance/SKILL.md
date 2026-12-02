---
name: age-assurance
description: Design, implement or audit age checks cryptographically or transactionally bound to a customer's verified identity.
---

# Identity-bound Age Assurance

## Required decision chain

`verified customer identity → trusted age evidence → subject-binding check → freshness check → policy decision → scoped access grant`

The threshold is policy-configurable; the reference experience may display 18+.

A UI badge, self-declared birthday, Passkey possession, sensor, semantic result or model inference is never proof of age.

## Evidence contract

Require:

- Provider ID.
- Evidence reference.
- Opaque bound subject reference.
- Threshold.
- Result.
- Assurance level.
- Verification timestamp.
- Expiry/recheck policy.
- Policy version.

Verify exact subject match and provider authenticity server-side.

## Privacy and policy

Prefer minimal claims such as `meetsMinimumAge: true`.

Do not persist full birth date, identity-document images, document number or raw biometric material without documented legal need, approval, retention and access controls.

Missing, invalid, expired, revoked or mismatched evidence denies age-restricted operations.

Provider outage returns pending/unavailable, never success.

## Acceptance tests

- Matching verified identity plus valid threshold evidence permits access.
- Wrong subject is rejected.
- Under-threshold evidence is rejected.
- Expired evidence is rejected.
- Passkey-only verification is insufficient.
- Provider timeout is rejected or left pending, as appropriate.
