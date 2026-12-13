# Lab 2.5 – Authentication strength for admins

## Scenario
Admin accounts are the main target of attackers. Smakonnect decided that admins must use phishing-resistant sign-in only, not just any MFA.

## Why it matters
Normal MFA (push notification, code) can still be phished by modern attack kits that relay the sign-in in real time. Passkeys and Windows Hello for Business are tied to the device and the real website, so a fake site can't use them. An authentication strength lets Conditional Access require exactly these methods.

## Built-in strengths reviewed
| Strength | Allows |
| --- | --- |
| Multifactor authentication | Password + any second factor |
| Passwordless MFA | Authenticator passwordless, passkeys, Windows Hello |
| Phishing-resistant MFA | Passkeys (FIDO2), Windows Hello for Business, certificate-based MFA |

## Build
1. Created the custom strength **Smakonnect-Admin-Strength**:
   **Windows Hello for Business / Platform Credential** OR **Passkeys (FIDO2)**.
2. Registered a **device-bound passkey in Microsoft Authenticator** on my admin account *before* any policy requires it, to avoid locking myself out.
3. Break-glass accounts were deliberately left out: they will be excluded from the policy.

## Evidence
![Admin authentication strength](screenshot/admin-auth-strength.png)
![Admin passkey registered](screenshot/admin-passkey-registered.png)

## Next step
Conditional Access policy **CA003** (Phase 3) will require Smakonnect-Admin-Strength for all admin roles.

## Outcome
A phishing-resistant sign-in standard for admins is defined, and the admin account is already registered for it, ready for enforcement.
