# Lab 2.4 – Banned passwords and smart lockout

## Scenario
A security test found staff using predictable passwords based on the company name and office cities, such as "Smakonnect1!" and "Toronto99".

## Why it matters
Attackers try company names, cities and years first (password spraying). Microsoft Entra Password Protection blocks weak passwords when users set them, and smart lockout slows down guessing attacks.

## Build
| Setting | Value |
| --- | --- |
| Enforce custom list | Yes |
| Custom banned words | smakonnect, kennethsmart, innovation, toronto, vancouver, calgary, montreal |
| Smart lockout threshold | 10 failed attempts |
| Lockout duration | 60 seconds |
| Password protection for Windows Server AD | Enabled, Enforced (takes effect once on-premises agents are installed, Phase 6) |

Microsoft's global banned password list is always applied as well.

## How the check works
Entra normalizes the password (lowercase, common substitutions such as 5→s, 3→e, @→a), then scores it:
- each banned word found = 1 point
- each remaining character = 1 point
- the password must score **at least 5**

| Password | Score | Result |
| --- | --- | --- |
| Smakonnect1! | 1 + 2 = 3 | Blocked |
| Smakonnect2026! | 1 + 5 = 6 | Allowed |

## Test
As Chloe Bennett in My Account > Change password:
- `Smakonnect1!` was refused: "You used an invalid word. Choose a different password."
- `Smakonnect2026!` was accepted, confirming the scoring rule.

## Evidence
![Password protection before](screenshot/password-protection-before.png)
![Password protection after](screenshot/password-protection-after.png)
![Banned password blocked](screenshot/banned-password-blocked.png)
![Longer password allowed](screenshot/scoring-allowed.png)

## Outcome
Passwords built on the company name or office cities are now blocked, and repeated guessing triggers smart lockout.
