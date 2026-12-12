# Lab 2.1 – Emergency access (break-glass) accounts

## Scenario
Before turning on Conditional Access, the CEO asked: "What if a policy or a lost admin account locks us out?"

## Why it matters
A single mistake in a sign-in policy, an expired domain or a compromised admin can lock everyone out of the tenant. Emergency access accounts are a tested backup way in, used only in an emergency.

## Build
| Setting | Value | Reason |
| --- | --- | --- |
| Accounts | bg-admin01, bg-admin02 | Two, so one failure doesn't remove all emergency access |
| Domain | landrynbcc.onmicrosoft.com | Doesn't depend on DNS, domain renewal or federation |
| Role | Global Administrator, active, permanent | Must work instantly, without a PIM activation |
| Passwords | Unique, 25+ characters, stored in a password manager | Strong and recoverable |
| License / department | None | Kept out of dynamic groups and license groups; no mailbox |
| MFA | Microsoft Authenticator registered | Admin portals require MFA |

1. Created both accounts with the settings above.
2. Created the assigned group **SG-CA-Exclude-BreakGlass** with both accounts as **members**.
3. Tested sign-in and MFA for each account.

## Troubleshooting I hit
The accounts were first added as group **owners** instead of **members**. Conditional Access exclusions only apply to members, so they would not have been protected. Fixed by adding them as members.

## Evidence
![Break-glass accounts](screenshot/bg-users.png)
![Global Administrator role](screenshot/bg-roles.png)
![Exclusion group members](screenshot/bg-group-members.png)

## Next steps
- Exclude SG-CA-Exclude-BreakGlass from every Conditional Access policy (Phase 3).
- Alert on any sign-in by these accounts (Lab 8.4).
- Test sign-in every 3 months. Last tested: December 12, 2026.

## Outcome
The tenant has two tested emergency admin accounts that will stay excluded from sign-in policies, so a configuration mistake can't lock the company out.
