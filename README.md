<p align="center">
  <img src="https://raw.githubusercontent.com/TBG-Chance/Pr0jectZer0/main/assets/pr0jectzer0-hero.png" alt="Pr0jectZer0" width="100%">
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-closed%20beta%20companion-0077b6">
  <img alt="Platform" src="https://img.shields.io/badge/validated-Android-3ddc84">
  <img alt="Authentication" src="https://img.shields.io/badge/approval-biometric%20or%20app%20PIN-20b2aa">
  <img alt="Repository" src="https://img.shields.io/badge/repository-documentation%20only-263238">
</p>

# Pr0jectZer0 Auth

## Trusted mobile approval for Pr0jectZer0

Pr0jectZer0 Auth is the companion mobile authentication experience for the [Pr0jectZer0 Cyber Exposure Management Platform](https://github.com/TBG-Chance/Pr0jectZer0).

It allows an enrolled phone to approve a dashboard login using biometrics or an app-local PIN. The phone signs a one-time challenge, and the Pr0jectZer0 server grants access only to the browser that initiated the request.

This is the official public product-showcase repository. It intentionally contains **no mobile application source code, signing material, private API definitions, or distributable binaries**.

## User Experience

### Enroll once

1. The Pr0jectZer0 administrator creates an enrollment invitation.
2. The app scans the QR code and displays the local server identity.
3. The user reviews and confirms the trusted server.
4. The app registers its device signing identity.
5. The phone displays **Trusted Device** and retains the server locally.

### Approve dashboard access

1. The dashboard displays a one-time login QR code.
2. Pr0jectZer0 Auth scans the code and verifies the saved server identity.
3. The user confirms with biometrics or the app PIN.
4. The app submits a signed approval directly to the local server.
5. The originating browser receives its dashboard session automatically.

```mermaid
sequenceDiagram
    participant B as Dashboard browser
    participant S as Pr0jectZer0 server
    participant A as Auth app
    B->>S: Begin one-time login
    S-->>B: Browser-bound QR challenge
    B-->>A: User scans QR
    A->>A: Verify server and confirm locally
    A->>S: Signed device approval
    S-->>B: Browser-bound session
```

## Security Design

- **Biometrics stay on the phone.** The app receives only the operating system's success or failure result.
- **The app PIN stays local.** It is not transmitted to the Pr0jectZer0 server.
- **Approvals are signed.** The server verifies the enrolled device identity before accepting an approval.
- **Challenges are short-lived and single-use.** Previously consumed approvals cannot be replayed.
- **Sessions are browser-bound.** A photographed QR code alone cannot claim dashboard access.
- **Trusted servers are explicit.** Login codes are accepted only for a locally enrolled server identity.
- **Security data remains local.** Authentication participates in the customer-controlled Pr0jectZer0 deployment boundary.

See the public [Security Model](docs/SECURITY_MODEL.md) and [User Flow](docs/USER_FLOW.md).

## Validated Closed-Beta Milestone

The current private development build has demonstrated:

- Enrollment with an installed Windows Pr0jectZer0 beta server
- Physical Android device operation
- OS biometric confirmation
- App-local PIN fallback
- Device-bound signed approval
- Automatic browser session completion
- Persistent trusted-server state
- Correct trusted-device status presentation
- Dashboard approval across a local wireless network

This is a controlled development beta, not a generally available release, security certification, or public app-store distribution.

## Repository Policy

This repository may contain public product documentation, screenshots, design concepts, roadmap information, release notes, security-reporting guidance, and high-level security architecture.

It does **not** contain proprietary source code, credentials, keys, signing certificates, internal endpoints, private build infrastructure, customer information, or application packages.

## Roadmap

Near-term work focuses on recovery and revocation UX, native key-storage hardening, release engineering, accessibility, broader physical-device validation, and production security review. See [ROADMAP.md](ROADMAP.md).

## Status

Pr0jectZer0 Auth is under active private closed-beta development. Features, screenshots, platform support, release timing, and distribution plans may change.

## Website and Contact

- Platform showcase: [Pr0jectZer0](https://github.com/TBG-Chance/Pr0jectZer0)
- Product website: [pr0jectzer0.com](https://pr0jectzer0.com)
- General and security contact: **info@thebostromgroup.com**

## Legal

Pr0jectZer0 Auth, Pr0jectZer0, Fix First™, related branding, product concepts, documentation, and unpublished implementation materials are proprietary. See [LICENSE.md](LICENSE.md) and [NOTICE.md](NOTICE.md).

Copyright © 2026 The Bostrom Group. All rights reserved.
