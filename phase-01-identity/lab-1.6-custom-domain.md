# Lab 1.6 – Custom domain

## Scenario
Staff should sign in as name@ollybanks.live (our company domain) instead of the default name@…onmicrosoft.com address.

## Why it matters
A custom domain makes sign-in names match the company brand. It must be proven (verified) through DNS so nobody else can claim it. Emergency accounts stay on the onmicrosoft.com domain so they keep working even if the custom domain has problems.

## Current state
| Domain | Status | Purpose |
| --- | --- | --- |
| ollybanks.live | Verified, **Primary** | Sign-in names for all staff |
| oginninbcc356.onmicrosoft.com | Initial domain | Permanent, can't be removed; used for break-glass accounts |
| oginninbcc356.mail.onmicrosoft.com | Verified | Created automatically by Exchange Online for mail routing |

- The domain was verified with a **TXT record** at the domain registrar.
- **Not federated**: sign-in happens directly in Microsoft Entra ID (cloud authentication).
- All staff accounts use @ollybanks.live as their user principal name.

## Evidence
![Domain names](screenshot/domain-dns-health.png)

## Outcome
The custom domain is verified and primary for all staff sign-ins, and the onmicrosoft.com domain is kept as a fallback for emergency accounts.
