# Lab 2.2 – Authentication methods policy

## Scenario
Security wanted Smakonnect staff off SMS codes and onto the Microsoft Authenticator app and passkeys, which are much harder to phish.

## Why it matters
SMS codes can be stolen through SIM swapping or interception. Authenticator with number matching and passkeys (FIDO2) resist phishing far better. The Authentication methods policy is now the single place to control which methods users can register and use for MFA and password reset.

## Before and after
| Method | Before | After | Reason |
| --- | --- | --- | --- |
| Microsoft Authenticator | Off | **On, all users** | Main MFA method; number matching, app name and location shown |
| Passkey (FIDO2) | Off | **On, all users** | Phishing-resistant, passwordless sign-in |
| SMS | On, all users | **Off** | Vulnerable to SIM swapping |
| Temporary Access Pass | On | On (one-time, 1 hour default, 8 hour max) | Onboarding and account recovery |
| Voice call | Off | Off | Same weaknesses as SMS |
| Email OTP | On | On | Used by guest users |

## Build
1. Checked **User registration details** first: no admin relied on SMS as their only method, so disabling SMS would not lock anyone out.
2. Enabled Microsoft Authenticator (any mode) and set *Show application name* and *Show geographic location* to **Enabled**.
3. Enabled passkeys (FIDO2) with self-service setup.
4. Confirmed Temporary Access Pass settings.
5. Disabled SMS.
6. Turned on the **registration campaign** for all users (snooze 1 day), excluding the break-glass group.

## Test
Signed in as Chloe Bennett: she was prompted to set up Microsoft Authenticator and completed registration.

## Evidence
![Methods before](screenshot/auth-methods-before.png)
![Methods after](screenshot/auth-methods-after.png)
![Authenticator settings](screenshot/authenticator-settings.png)


## Outcome
Staff now register phishing-resistant methods instead of SMS, and the change was made without locking out any existing admin.
