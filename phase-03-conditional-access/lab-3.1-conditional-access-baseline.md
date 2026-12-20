# Lab 3.1 – Conditional Access baseline

## Scenario
Smakonnect has Microsoft Entra ID P2, but security defaults were off and nothing required staff to use MFA. IT replaced this with a Conditional Access baseline: a set of named, tested policies.

## Why it matters
Conditional Access decides, for every sign-in, who can access which app and what proof they need. Without a baseline, a stolen password alone is enough to get in. Security defaults can't be customized or exclude emergency accounts, so a P1/P2 tenant should use Conditional Access instead.

## Starting point (findings)
| Check | Found | Action |
| --- | --- | --- |
| Security defaults | **Disabled** – no MFA required for staff | Replaced with Conditional Access (below) |
| Per-user MFA | 2 Global Admins Enforced | **Disabled** after CA001 went On (see Enforcement) |
| Elevated access for Azure resources | **On** for my admin account | **Turned off** – only for short, specific tasks |
| Existing CA policy "Require Compliant Device" | Report-only, all users, **no break-glass exclusion** | **Deleted** (restorable for 30 days); tenant owner informed; replaced later by CA009 (Phase 11) |


## Rollout rule (every policy)
1. Exclude **SG-CA-Exclude-BreakGlass**
2. Create in **Report-only**
3. Test with **What If** and the sign-in logs
4. Turn On for a pilot group, then everyone

## Named locations
| Name | Type | Contents | Used by |
| --- | --- | --- | --- |
| Smakonnect-Allowed-Countries | Countries (IP) | Canada, United States; unknown countries **not** included | CA004 |
| Smakonnect-Toronto-HQ | IP range, **trusted** | Office public IP (/32) | CA008 |

## Policy matrix
| Policy | Users | Target | Conditions / network | Grant / session |
| --- | --- | --- | --- | --- |
| CA001-AllUsers-AllApps-RequireMFA | All users | All resources | – | Auth strength: Multifactor authentication |
| CA002-AllUsers-AllApps-BlockLegacyAuth | All users | All resources | Client apps: Exchange ActiveSync, Other clients | **Block** |
| CA003-Admins-AllApps-RequirePhishResistantMFA | 15 admin roles | All resources | – | Auth strength: **Smakonnect-Admin-Strength** (passkey / Windows Hello) |
| CA004-AllUsers-AllApps-BlockNonAllowedCountries | All users | All resources | Any location, **excluding** Smakonnect-Allowed-Countries | **Block** |
| CA005-Guests-AllApps-RequireMFA | All guest and external user types | All resources | – | Auth strength: Multifactor authentication |
| CA006-AllUsers-AllApps-RiskySignIn-RequireMFA | All users | All resources | Sign-in risk: Medium, High | MFA + sign-in frequency **every time** |
| CA007-AllUsers-AllApps-HighUserRisk-RequirePasswordChange | All users | All resources | User risk: High | MFA **and** password change + sign-in frequency every time |
| CA008-AllUsers-RegisterSecurityInfo-RequireMFA | All users (guests excluded) | User action: Register security information | Any location, **excluding** trusted locations | Auth strength: Multifactor authentication |

All policies exclude **SG-CA-Exclude-BreakGlass** and are currently in **Report-only**.

## Design notes
- **CA003 uses directory roles**, not a group, so anyone given an admin role later (including through PIM) is covered automatically.
- **CA007 requires MFA before the password change**, so an attacker who knows the password can't use the reset.
- **CA008 closes the first-registration gap**: an attacker with only a stolen password can't register their own MFA device from outside the office; new joiners use a Temporary Access Pass.
- **Before CA003 is turned On**, every admin must register a passkey (done for my account; pending for the second Global Admin).

## Testing with What If
Each policy was tested with the Conditional Access **What If** tool before being enabled (target: Office 365 Exchange Online).

| # | Simulated sign-in | Expected | Result |
| --- | --- | --- | --- |
| 1 | Chloe (Sales), Canada, browser | CA001 | ✅ CA001 |
| 2 | Admin account, Canada, browser | CA001 + CA003 | ✅ CA001 + CA003 |
| 3 | Chloe, **Brazil**, browser | CA001 + CA004 **Block** | ✅ CA001 + CA004 Block |
| 4 | Chloe, Canada, **Exchange ActiveSync** | CA001 + CA002 **Block** | ✅ CA001 + CA002 Block |
| 5 | **bg-admin01**, Canada, browser | No policies | ✅ 0 policies (excluded from all) |

## Troubleshooting I hit
- **CA008 applied to a normal Outlook sign-in** in test 3. Its target was **All resources** instead of the user action **Register security information**, so it acted as a second MFA policy. Fixed before enabling; test 3 then showed only CA001 + CA004.
- The HQ named location was not marked **trusted**, so CA008's "outside the office" exclusion would not have worked. Fixed.
- What If shows "Classic policies are not evaluated": legacy per-user MFA is outside Conditional Access, another reason to migrate the two admins.

## Enforcement (phase 1: CA001 + CA002)

I didn't switch everything on at once. I started with the two lowest-risk, highest-value policies, checked the sign-in logs, then moved the admins off legacy per-user MFA.

| Step | What I did | Result |
| --- | --- | --- |
| 1 | CA001 (require MFA) and CA002 (block legacy auth): Report-only → **On** | Both live |
| 2 | Test sign-in as Chloe Bennett | CA001 **Success**, CA002 **Not applied** (modern browser) |
| 3 | Per-user MFA: **Enforced → Disabled** for both admins | All 4 admin accounts show *disabled* |
| 4 | Admin sign-in after the change | Authentication Details: MFA satisfied by **Conditional Access**, not per-user MFA |

**Still in Report-only and why:**
- **CA003** (phish-resistant MFA for admins): one admin has no passkey registered yet, so turning it on now would lock him out.
- **CA004** (country block): reviewing Report-only results for sign-ins from outside Canada/US first.
- **CA005–CA008**: next rollout batch.

![CA001 enforced on a user sign-in](screenshot/ca001-enforced-signin.png)
![Per-user MFA disabled for admins](screenshot/per-user-mfa-after.png)
![Admin MFA now satisfied by Conditional Access](screenshot/admin-mfa-from-ca.png)

## Evidence
![Tenant properties](screenshot/tenant-properties.png)
![Conditional Access policies](screenshot/ca-policy-list.png)
![Named locations](screenshot/named-locations.png)
![What If – blocked country](screenshot/whatif-blocked-country.png)
![What If – legacy auth blocked](screenshot/whatif-legacy-blocked.png)
![What If – break-glass excluded](screenshot/whatif-breakglass.png)

## Outcome
An 8-policy Conditional Access baseline is built, documented and ready for testing, replacing a tenant where staff weren't required to use MFA at all.
