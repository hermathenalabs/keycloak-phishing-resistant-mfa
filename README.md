# Phishing-Resistant MFA on Keycloak

NIST SP 800-171 Rev 2 and CMMC Level 2, practice IA.L2-3.5.3. This guide takes a Keycloak realm from passwords and one-time passwords to passkeys (WebAuthn) that resist phishing, keeps a FIPS-enabled crypto posture intact, and ends with an evidence pack for the assessment. Read the parts in order.

It was written against Keycloak 26.5.4. Keycloak renames admin console labels between releases, so this guide names settings by their administration REST API field names.

Two terms mean the same thing in every part. A **passkey (WebAuthn)** is a sign-in credential held on a device or hardware key that works only for the website name it was created for. A **one-time password (OTP)** is a short code that the user types in at sign-in.

## License and Terms of Use

Copyright 2026 Hermathena Labs LLC. Licensed under [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/), the full legal text in [LICENSE](LICENSE), together with the Hermathena Labs LLC License Clarification and Internal-Use Grant in **[TERMS-OF-USE.md](TERMS-OF-USE.md)**. Read [TERMS-OF-USE.md](TERMS-OF-USE.md) before using this guide.

**Free for your own sign-in.** Any organization, including a for-profit defense contractor, may copy, use, and adapt this guide for its own internal use to harden sign-in on its own Keycloak realms at no cost.

> ### Note to MSPs, Consultants, and Service Providers
>
> This guide is free for the defense companies that use it on their own Keycloak realms. It is not free material for paid services.
>
> **You may:**
>
> - Use it to harden your own company's Keycloak sign-in.
> - Send a client the link to this repository so the client can use it on its own Keycloak realms.
> - Open issues to report Keycloak UI drift, errors, or questions.
>
> **You may not, without a written commercial license from Hermathena Labs LLC:**
>
> - Use it to deliver paid client work, including implementation, hardening, remediation, managed services, assessments, or training.
> - Copy, package, white-label, rebrand, or resell it, in whole or in part, in your own deliverables, playbooks, templates, or products.
> - Remove or hide the Hermathena Labs attribution or this notice.
>
> For a commercial license, email [info@hermathenalabs.com](mailto:info@hermathenalabs.com).

## The parts

| Done | Part | Guide | What you do |
|------|------|-------|-------------|
| [ ] | 1 | [The mandate](01-the-mandate.md) | Read what the Department of War guidance and NIST SP 800-171 Rev 2 ask for. You learn why a clean assessment does not establish phishing resistance. |
| [ ] | 2 | [WebAuthn policy](02-webauthn-policy.md) | Set the WebAuthn policy values that carry AAL2, confirm FIPS is undisturbed, and capture the configuration read-back. |
| [ ] | 3 | [Browser flow](03-browser-flow.md) | Build the browser flow node by node, bind it, and enroll yourself with two authenticators. |
| [ ] | 4 | [Enrollment](04-enrollment.md) | Push the passkey enrollment action to every existing user, keep the fallback working, and wait at the gate until everyone has enrolled. |
| [ ] | 5 | [Retire the fallback and collect evidence](05-retire-fallback-and-evidence.md) | Disable the one-time password branch, set session lifetimes to AAL2 bounds, write the recovery process, and assemble one artifact per assessment objective. |

## Contents of this repository

- [LICENSE](LICENSE) and [TERMS-OF-USE.md](TERMS-OF-USE.md): the license and the internal-use grant.
- [CONTRIBUTING.md](CONTRIBUTING.md): how to report Keycloak drift or errors.
- [SECURITY.md](SECURITY.md): how to report a problem privately.
- [CHANGELOG.md](CHANGELOG.md): release history.

## Feedback and Issues

Found a Keycloak console change, a renamed setting, or an error? Report it with a GitHub Issue or Discussion. This repository does not accept pull requests. See [CONTRIBUTING.md](CONTRIBUTING.md). To report a security issue or errata privately, see [SECURITY.md](SECURITY.md).

## About

Published by [Hermathena Labs LLC](https://hermathenalabs.com). Questions and corrections: [info@hermathenalabs.com](mailto:info@hermathenalabs.com).

Hermathena Cloud is our managed CUI enclave with a NIST SP 800-171 compliance package for defense contractors. To talk it through, email [info@hermathenalabs.com](mailto:info@hermathenalabs.com).
