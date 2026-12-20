# Lab 2.3 – Self-service password reset (SSPR)

## Scenario
The helpdesk was spending hours every week resetting forgotten passwords. Staff should be able to reset their own password safely, any time.

## Why it matters
SSPR cuts helpdesk tickets and gets users working again in minutes. Requiring two verification methods stops an attacker who only knows the password or only has one factor. Rolling it out to a pilot group first catches problems before everyone is affected.

## Build
| Setting | Value |
| --- | --- |
| SSPR enabled | **Selected** → DYN-Sales-Users (pilot) |
| Methods required to reset | 2 |
| Require registration at sign-in | Yes |
| Reconfirm registration | Every 180 days |
| Notify users on password reset | Yes |
| Notify all admins when another admin resets | Yes |

## Test
1. As Chloe Bennett (Sales), went to aka.ms/sspr and entered her user ID.
2. Verified with two methods from Microsoft Authenticator (approve notification + code).
3. Set a new password: "Your password has been reset".

## Monitoring
Password reset > Audit logs (Service: Self-service Password Management) records every step of the flow: user ID submitted, verification completed, password reset. It also records failed or cancelled attempts and every change an admin makes to the SSPR settings.

> **Update:** SSPR was later widened from the Sales pilot to all users (see Lab 3.1, CA007 design note).

## Evidence
![SSPR properties](screenshot/sspr-properties-after.png)
![Verification step](screenshot/sspr-verification.png)
![Password reset](screenshot/sspr-success.png)
![Audit log](screenshot/sspr-audit.png)

## Next step
After the pilot, change the scope from Selected (Sales) to **All**.

## Outcome
Sales staff can reset their own password with two-factor verification, every reset is audited, and the rollout is ready to extend to the whole company.
