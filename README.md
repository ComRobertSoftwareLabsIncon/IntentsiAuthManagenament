@itentsiAuthManagement

Native identity assurance and authentication governance platform developed by Robert Software Labs.

A modular, provider-agnostic identity platform supporting Web and iOS applications through a TypeScript-based architecture, JSON configuration and PostgreSQL persistence.

Core capabilities:

* Verified customer identity and identity lifecycle management.
* Identity-bound age assurance.
* Passkey authentication and lifecycle management.
* Explicit, purpose-specific device data authorization.
* Intent-based access policies and authorization governance.
* Agent identity, delegated authority and capability boundaries.
* Privacy controls, auditability and security evidence.

Technical architecture

* TypeScript as the primary implementation language.
* JSON as the configuration and schema format.
* PostgreSQL as the persistence layer.
* Web APIs and mobile-compatible interfaces.
* Web-based LLM integration through provider-neutral adapters.
* Optional GPU-backed inference, locally or through cloud infrastructure.
* Modular deployment, with independently replaceable providers.

The platform must not require a Mac, Xcode, SwiftUI, a specific LLM provider or a mandatory GPU.

Identity verification, age assurance, Passkey authentication and authorization remain separate, linked security controls.

No operation may be reported as successful without verified provider confirmation.

Third-party ChatGPT plugins are development integrations, not runtime dependencies of the platform.