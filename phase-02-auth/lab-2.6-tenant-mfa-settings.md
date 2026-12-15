# Lab 2.6 – Tenant-wide MFA settings audit

## Scenario
Before rolling out Conditional Access, IT audited the older, tenant-wide MFA settings so they would not weaken or clash with the new policies.

## Why it matters
Legacy MFA settings still apply alongside Conditional Access. App passwords skip MFA entirely, trusted IPs and "remember MFA" can quietly reduce prompts, and per-user MFA overrides smarter Conditional Access rules. Users also need a way to report MFA prompts they didn't start.

## Findings and changes
| Setting | Found | Action | Reason |
| --- | --- | --- | --- |
| Report suspicious activity | Not configured | **Enabled, all users** | Users can report MFA prompts they didn't start; the account is flagged as risky |
| System-preferred MFA | Microsoft managed | Kept | Users are asked for their strongest method first |
| App passwords | Allowed | **Not allowed** | App passwords bypass MFA for old apps |
| Trusted IPs | None | Kept empty | Named locations in Conditional Access will be used instead |
| Remember MFA on trusted device | Off | Kept off | Conditional Access sign-in frequency will be used instead |
| Legacy MFA/SSPR methods | Already migrated | None | Methods are managed in the Authentication methods policy |
| Per-user MFA | 2 admins **Enforced**, everyone else Disabled | Kept for now | See below |

## Per-user MFA migration plan
Two Global Administrator accounts use legacy per-user MFA (Enforced). Disabling it now would leave them without required MFA until Conditional Access is live. The plan:
1. Keep both accounts Enforced.
2. Turn on Conditional Access policy CA001 (require MFA for all users) in Phase 3.
3. Then set both accounts to Disabled in per-user MFA.
4. Confirm in the sign-in logs that MFA now comes from Conditional Access.

## Evidence
![MFA settings](screenshot/mfa-settings.png)
![Per-user MFA status](screenshot/per-user-mfa.png)
![MFA service settings](screenshot/mfa-service-settings.png)

## Outcome
MFA bypasses (app passwords, trusted IPs, remember MFA) are closed, users can report suspicious prompts, and there is a safe plan to move admins from per-user MFA to Conditional Access without a gap in protection.
