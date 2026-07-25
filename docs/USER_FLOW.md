# Enrollment and Login User Flow

## First-Time Enrollment

1. Open Pr0jectZer0 Auth on the mobile device.
2. Choose **Enroll Device**.
3. Scan the enrollment QR displayed by the local Pr0jectZer0 deployment.
4. Review the server name, organization, and address.
5. Confirm enrollment.
6. The app registers the device and stores the server as trusted.

The enrollment invitation expires automatically and can be used only once.

## Dashboard Login

1. Open the Pr0jectZer0 dashboard.
2. Open the login scanner in Pr0jectZer0 Auth.
3. Scan the dashboard's one-time QR code.
4. Review the trusted server and challenge details.
5. Approve with biometrics or the app-local PIN.
6. The dashboard completes sign-in automatically.

There is no second dashboard PIN prompt in the normal registered-device flow.

## Clear Code Separation

The app distinguishes enrollment codes from login codes. Enrollment codes register a new trust relationship; login codes request approval from a phone that is already enrolled.

## Local-Beta Connectivity

The phone must be able to reach the local Pr0jectZer0 server address shown during enrollment and login approval. Both devices normally use the same trusted network during closed-beta testing. VPN routing, wireless client isolation, or a host firewall can prevent the phone from reaching the server even when the dashboard works locally on the server computer.

## Recovery Direction

Planned recovery work includes clearer device revocation, guided replacement-phone enrollment, maintenance access, lost-device handling, and administrator-visible authentication-device management.
