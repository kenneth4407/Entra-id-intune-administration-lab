# Lab 3.1 and 3.2 – Conditional Access baseline

> Covers Lab 3.1 (build the baseline) and Lab 3.2 (What If testing + phased rollout).

## Scenario
Smakonnect has Microsoft Entra ID P2, but security defaults were off and nothing required staff to use MFA. IT replaced this with a Conditional Access baseline: a set of named, tested policies, rolled out in stages.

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
4. Turn On in small batches, checking the sign-in logs after each batch

## Named locations
| Name | Type | Contents | Used by |
| --- | --- | --- | --- |
| Smakonnect-Allowed-Countries | Countries (IP) | Canada, United States; unknown countries **not** included | CA004 |
| Smakonnect-Toronto-HQ | IP ranges, **trusted** | Office public IPv4 (/32) **and** IPv6 range (/64) | CA008 |

## Policy matrix
| Policy | Users | Target | Conditions / network | Grant / session |
| --- | --- | --- | --- | --- |
| CA001-AllUsers-AllApps-RequireMFA | All users | All resources | – | Auth strength: Multifactor authentication |
| CA002-AllUsers-AllApps-BlockLegacyAuth | All users | All resources | Client apps: Exchange ActiveSync, Other clients | **Block** |
| CA003-Admins-AllApps-RequirePhishResistantMFA | 15 admin roles | All resources | – | Auth strength: **Smakonnect-Admin-Strength** (passkey / Windows Hello) |
| CA004-AllUsers-AllApps-BlockNonAllowedCountries | All users | All resources | Any location, **excluding** Smakonnect-Allowed-Countries | **Block** |
| CA005-Guests-AllApps-RequireMFA | All guest and external user types | All resources | – | Auth strength: Multifactor authentication |
| CA006-AllUsers-AllApps-RiskySignIn-RequireMFA | All users | All resources | Sign-in risk: Medium, High | MFA + sign-in frequency **every time** |
| CA007-AllUsers-AllApps-HighUserRisk-RequireRiskRemediation | All users | All resources | User risk: High | **Require risk remediation** + auth strength MFA + sign-in frequency every time |
| CA008-AllUsers-RegisterSecurityInfo-RequireMFA | All users (guests excluded) | User action: Register security information | Any location, **excluding** trusted locations | Auth strength: Multifactor authentication |

All policies exclude **SG-CA-Exclude-BreakGlass**. All 8 are now **On**.

## Design notes
- **CA003 uses directory roles**, not a group, so anyone given an admin role later (including through PIM) is covered automatically.
- **Smakonnect-Admin-Strength** is a custom authentication strength (passkeys + Windows Hello only). Standard MFA codes and push approvals can be stolen by adversary-in-the-middle phishing; a passkey only works on the real Microsoft sign-in page.
- **CA007 uses "Require risk remediation"** instead of the older "Require password change". Users with a password do MFA and then a secure password change; passwordless users (the admins, on passkeys) have their sessions revoked and must sign in again. Either way the risk clears automatically.
- **CA007 depends on MFA registration**: a high-risk user who never registered MFA can't self-remediate and needs the helpdesk (reset password + dismiss risk). CA001 forces registration, and SSPR was widened from the Sales pilot to **all users**.
- **CA008 closes the first-registration gap**: an attacker with only a stolen password can't register their own MFA device from outside the office. Remote new joiners use a Temporary Access Pass.

## Testing with What If
Each policy was tested with the Conditional Access **What If** tool before being enabled (target: Office 365 Exchange Online).

| # | Simulated sign-in | Expected | Result |
| --- | --- | --- | --- |
| 1 | Chloe (Sales), Canada, browser | CA001 | ✅ CA001 |
| 2 | Admin account, Canada, browser | CA001 + CA003 | ✅ CA001 + CA003 |
| 3 | Chloe, **Brazil**, browser | CA001 + CA004 **Block** | ✅ CA001 + CA004 Block |
| 4 | Chloe, Canada, **Exchange ActiveSync** | CA001 + CA002 **Block** | ✅ CA001 + CA002 Block |
| 5 | **bg-admin01**, Canada, browser | No policies | ✅ 0 policies (excluded from all) |

## Enforcement
I didn't switch everything on at once. Each batch went On only after its pre-checks, then I confirmed the result in the sign-in logs.

| Batch | Policies | Pre-check | Proof after enabling |
| --- | --- | --- | --- |
| 1 | CA001, CA002 | Both admins already had MFA; no legacy mail clients in use | Chloe: CA001 **Success**, CA002 Not applied |
| – | Per-user MFA → **Disabled** for both admins | CA001 already On | Admin sign-in: MFA satisfied by **Conditional Access** |
| 2 | CA003, CA004 | Second admin registered a passkey and tested passwordless sign-in; no sign-ins from outside Canada/US; CA004 conditions reviewed | Admin: CA001 + **CA003 Success**, CA004 Not applied |
| 3 | CA005, CA006, CA007 | 0 guest accounts; **0 risky users** in Identity Protection | All three evaluated on sign-in, Not applied (no guest, no risk) |
| 4 | CA008 | Added the office IPv6 range to the trusted location | Chloe registering security info at HQ: user action **matched**, network **not matched** → excluded as trusted ✅ |

Final check: a normal user sign-in now shows **all 8 policies evaluated**, with only CA001 applied, exactly as designed.

## Troubleshooting I hit
- **CA008 applied to a normal Outlook sign-in** in What If test 3. Its target was **All resources** instead of the user action **Register security information**, so it acted as a second MFA policy. Fixed before enabling.
- **The HQ named location wasn't marked trusted**, so CA008's "inside the office" exclusion wouldn't have worked. Fixed.
- **IPv6 sign-ins looked "untrusted"**: the sign-in logs showed both IPv4 and IPv6 addresses from the office, but the trusted location only held the IPv4 /32. Added the IPv6 /64 range.
- **CA003/CA004 didn't appear on the first test sign-in**, which happened ~2 minutes after saving. CA changes take a few minutes to apply; a re-test showed both.
- **The CA004 summary panel said "Client apps: 1 included"**, which looked like a mis-scope. The real policy showed *Not configured* (all apps). Lesson: verify inside the policy, not just the summary.
- **What If doesn't evaluate classic policies**: legacy per-user MFA sits outside Conditional Access, another reason the admins were migrated.

## Evidence
![Tenant properties](screenshot/tenant-properties.png)
![Named locations](screenshot/named-locations.png)
![Policies in Report-only before rollout](screenshot/ca-policy-list.png)
![What If – blocked country](screenshot/whatif-blocked-country.png)
![What If – legacy auth blocked](screenshot/whatif-legacy-blocked.png)
![What If – break-glass excluded](screenshot/whatif-breakglass.png)
![Batch 1 – CA001 enforced on a user sign-in](screenshot/ca001-enforced-signin.png)
![Per-user MFA disabled for admins](screenshot/per-user-mfa-after.png)
![Admin MFA now satisfied by Conditional Access](screenshot/admin-mfa-from-ca.png)
![Second admin passkey registered](screenshot/landry-passkey-registered.png)
![Batch 2 – CA003 enforced on admin passkey sign-in](screenshot/ca003-enforced-admin.png)
![Batch 4 – CA008 skipped at the trusted location](screenshot/ca008-trusted-location.png)
![All 8 policies On](screenshot/ca-policy-list-enforced.png)

## Outcome
An 8-policy Conditional Access baseline is live, replacing a tenant where staff weren't required to use MFA at all. Every user needs MFA, legacy authentication and non-allowed countries are blocked, admins must use phishing-resistant passkeys, guests and risky sign-ins are challenged, and high-risk users are remediated automatically. It was rolled out in four tested batches, with break-glass accounts excluded throughout and no lockouts.
