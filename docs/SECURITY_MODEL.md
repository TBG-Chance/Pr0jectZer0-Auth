# Public Security Model

This document summarizes the security boundaries of Pr0jectZer0 Auth without publishing proprietary implementation details.

## Assets Protected

- The mobile device signing identity
- Trusted Pr0jectZer0 server records
- The app-local PIN credential
- Pending approval context
- Dashboard authentication challenges

## Trust Boundaries

### Mobile operating system

The app delegates biometric verification and protected local storage to the mobile operating system. Pr0jectZer0 Auth does not receive raw biometric data.

### Local Pr0jectZer0 server

The app communicates with a server that the user explicitly enrolled. The server stores the device public identity and validates signed one-time approvals.

Closed-beta deployments require a direct network route from the phone to the enrolled local server. Network reachability does not replace device enrollment, local user confirmation, challenge validation, or signature verification.

### Dashboard browser

The browser receives a private binding when it creates a login challenge. Mobile approval alone does not allow a different browser to claim the session.

## Security Controls

- Short-lived, single-use enrollment and login challenges
- Explicit trusted-server enrollment
- Device-bound digital signatures
- Local biometric or PIN confirmation
- Browser-bound session completion
- Protected local storage
- Server-side device enablement and revocation model
- No transmission of biometric data or the app-local PIN

## Threats Addressed

- Reuse of a previously consumed login code
- Approval from an unknown or revoked device
- Login-code substitution for a non-enrolled server
- Browser-session theft by someone who only observes the QR code
- Transmission of local biometric or PIN secrets to the server

## Production Hardening Direction

Before general availability, planned work includes formal threat modeling, transport-security requirements, native hardware-key evaluation, recovery and revocation testing, dependency review, release signing, security assessment, telemetry minimization review, and broader device compatibility validation.

This public description is not a warranty or security certification.
