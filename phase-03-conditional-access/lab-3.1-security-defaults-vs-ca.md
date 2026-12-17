# Lab 3.1 – Conditional Access baseline

## Scenario
Smakonnect has Microsoft Entra ID P2, but security defaults were off and nothing required staff to use MFA. IT replaced this with a Conditional Access baseline: a set of named, tested policies.

## Why it matters
Conditional Access decides, for every sign-in, who can access which app and what proof they need. Without a baseline, a stolen password alone is enough to get in. Security defaults can't be customized or exclude emergency accounts, so a P1/P2 tenant should use Conditional Access instead.

## Starting point (findings)
| Check | Found | Action |
| --- | --- | --- |
| Security defaults | **Disabled** – no MFA required for staff | Replaced with Conditional Access (below) |
| Per-user MFA | 2 Global Admins Enforced | Keep until CA001 is On, then disable (Lab 2.6 plan) |
| Elevated access for Azure resources | **On** for my admin account | **Turned off** – only for short, specific tasks |
| Existing CA policy "Require Compliant Device" | Report-only, all users, **no break-glass exclusion** | Not enabled; flagged to the tenant owner; replaced later by CA009 (Phase 11) |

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

## Evidence
![Tenant properties](screenshot/tenant-properties.png)
![Conditional Access policies](screenshot/ca-policy-list.png)
![Named locations](screenshot/named-locations.png)

## Outcome
An 8-policy Conditional Access baseline is built, documented and ready for testing, replacing a tenant where staff weren't required to use MFA at all.
