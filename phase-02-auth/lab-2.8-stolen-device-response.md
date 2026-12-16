# Lab 2.8 – Stolen device response and runbook

## Scenario
Chloe Bennett (Sales) reported that her laptop and phone were stolen overnight. The phone had Microsoft Authenticator, so an attacker could hold both her device and her second factor.

## Why it matters
Speed matters: the attacker must be cut off before they use open sessions or approve MFA prompts. The user also needs a safe way back in without the lost phone. A written runbook means any helpdesk member can respond the same way, every time.

## Runbook – lost or stolen device / compromised account

### 1. Confirm identity
Call the user back on a known number or confirm with their manager. Never act only on an email request.

### 2. Contain (first 15 minutes)
| # | Action | Where | Why |
| --- | --- | --- | --- |
| 1 | Revoke sessions | Entra > Users > user > Revoke sessions | Signs out every app and device |
| 2 | Reset password | Entra > Users > user > Reset password | Old password may be known |
| 3 | Delete the lost phone's Authenticator method | User > Authentication methods | Stolen phone can no longer approve sign-ins |
| 4 | Wipe or retire the device (once devices are in Intune) | Intune > Devices | Removes company data |

### 3. Recover
| # | Action | Notes |
| --- | --- | --- |
| 5 | Issue a Temporary Access Pass | One-time, 1 hour; give it by phone or in person |
| 6 | User signs in with the TAP and registers a new Authenticator | aka.ms/mysecurityinfo |
| 7 | User sets a new password | |

### 4. Verify and record
- Check audit logs: TAP issued, method deleted, password reset, token refresh time updated.
- Check sign-in logs for suspicious sign-ins before the report; escalate to security if found.
- Record the ticket: time reported, actions taken, who approved.

## What I did for Chloe
1. **Revoked sessions**: every token issued before that moment stopped working (StsRefreshTokenValidFrom updated).
2. **Reset her password** as admin.
3. **Deleted the Authenticator method** tied to the stolen phone.
4. Issued a **Temporary Access Pass** (one-time, 1 hour).
5. Chloe signed in with the TAP, **registered Authenticator on a new phone**, and set a new password.

## Verification
The audit log shows: Admin registered temporary access pass → User registered Authenticator app → Reset password (by admin) → token refresh time updated → user changed password.

## Evidence
![Methods before](screenshot/chloe-methods-before.png)
![Temporary Access Pass issued (blurred)](screenshot/chloe-tap-issued.png)
![Audit trail](screenshot/stolen-laptop-audit.png)

## Outcome
The stolen phone and laptop lost all access within minutes, the user was back to work with new credentials the same morning, and the response is written as a repeatable runbook.
