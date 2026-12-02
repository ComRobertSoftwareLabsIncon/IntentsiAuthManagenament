---
name: passkey-lifecycle
description: Implement or audit Passkey enrollment, authentication, recovery, replacement and revocation using browser WebAuthn APIs and a real server-side relying party.
---

# Passkey Lifecycle

## Trust boundary

Use browser WebAuthn APIs (`navigator.credentials`) in supported Web/PWA clients. The relying-party server must generate unpredictable one-time challenges and verify origin, RP ID, challenge, user presence/verification, signatures, credential ownership, attestation policy and replay resistance. Client-side success is not proof of completed authentication.

## Registration

1. Authenticate the customer and resolve the verified subject.
2. Request a one-time registration challenge from the relying party.
3. Validate RP ID and allowed origin configuration.
4. Call `navigator.credentials.create()` with server-issued options.
5. Send the credential response to the relying party over TLS.
6. Accept registration only after server-side verification and storage of public credential metadata.
7. Record opaque credential reference, RP ID, creation time, status and audit event.

## Assertion

1. Request a fresh one-time assertion challenge.
2. Call `navigator.credentials.get()` with server-issued options.
3. Submit the assertion to the relying party.
4. Accept authentication only after server-side cryptographic validation, origin/RP checks and replay protection.

## Storage and recovery

Never export or store authenticator private keys. Store only public credential metadata. Require step-up authentication and an auditable process for credential removal, recovery or account transfer. Revoke compromised credentials and dependent sessions.

## UX and fallback

Handle unsupported browsers, user cancellation, malformed challenges, origin mismatch, network timeout and server rejection explicitly. Do not report success because a browser prompt appeared. Provide an accessible fallback without silently weakening authentication.

## Tests

Cover successful registration/assertion, cancellation, malformed challenge, RP ID mismatch, wrong origin, replay, wrong subject, revoked credential, timeout and server rejection.
