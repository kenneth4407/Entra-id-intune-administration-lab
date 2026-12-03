# Lab 0.1 – Tenant baseline and company branding

## Scenario
I started as the new Identity & Endpoint Administrator at Smakonnect Tech Innovation. My first task was to check the state of the Microsoft Entra tenant and make the sign-in page look like our company.

## Why it matters
You can't secure what you haven't checked. A baseline shows what licenses, users, apps and old settings already exist. Branding also helps users spot fake (phishing) sign-in pages, because the real one always shows our logo.

## What I found (baseline)
| Item | Finding |
| --- | --- |
| License | Microsoft Entra ID P2 |
| Primary domain | Custom domain already verified |
| Users | 3 (all cloud-only) |
| Groups / Apps / Devices | 0 / 0 / 0 |
| Microsoft Entra Connect | Still enabled from earlier labs, but no users are synced |
| Alert | Migrate to the converged Authentication methods policy |
| Admin sign-in | Password only, no MFA prompt (security gap) |

## Build
1. Signed in to the Entra admin center and reviewed **Overview** (license, domain, object counts).
2. Checked **All users** for the *On-premises sync enabled* column: all 3 users show **No**.
3. Reviewed the **Microsoft Entra Connect** page: sync status enabled, password hash sync enabled, last sync more than 1 day ago.
4. Configured **Company branding**: background image, banner logo and sign-in text "Smakonnect Tech Innovation — authorized users only".

## Test
Opened a private browser window, went to myapps.microsoft.com and entered a user's email. The custom background, logo and text appeared.

## Evidence
![Branded sign-in page](screenshot/branding-signin.png)
![My Apps with company logo](screenshot/myapps-dashboard.png)

## Decisions and follow-ups
- **Entra Connect:** leftover setting with no synced users. I left it in place until the hybrid identity phase (Phase 6).
- **Password-only sign-in:** will be fixed in Phase 2 (sign-in methods) and Phase 3 (Conditional Access).
- **Authentication methods alert:** will be handled in Lab 2.2.

## Interview line
"I started by baselining the tenant: licensing, users, sync status and security gaps. Then I applied company branding, which also helps users recognize the real sign-in page."
