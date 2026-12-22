# Lab 3.3 – Simulating a risky sign-in with Tor

## Scenario
The Conditional Access baseline (Lab 3.1) includes two risk-based policies, but What If can only *simulate* risk. Security wanted proof that they work against a real attacker hiding behind an anonymizer. I signed in as a test user through the **Tor Browser**, which is Microsoft's documented way to trigger an **Anonymous IP address** detection, then investigated and closed the risk like an admin would.

## Why it matters
Attackers who steal a password usually hide their location with VPNs or Tor. Identity Protection (Entra ID P2) scores every sign-in for risk in real time, and Conditional Access can act on that score: challenge, block or force remediation. Seeing the whole chain work, and knowing where to look in the logs, is core identity-admin work.

## Setup
| Item | Value |
| --- | --- |
| Test user | Chloe Bennett (Sales, standard user, Authenticator + OATH code registered) |
| Device / browser | Windows laptop, Tor Browser |
| Policies in play | CA001 (MFA), CA004 (block non-allowed countries), CA006 (sign-in risk Medium/High → MFA every time), CA007 (user risk High → risk remediation) |

## What happened
Tor switched exit countries partway through one browser session (same Correlation ID on both sign-ins):

| Time | Tor exit (as Microsoft saw it) | Result | Why |
| --- | --- | --- | --- |
| 17:48 | 🇺🇸 Almont, Colorado | **Interrupted** – MFA challenge | Identity Protection flagged **Anonymous IP address, Medium, real-time** → **CA006** required MFA. US is allowed, so CA004 didn't apply. |
| 17:53 | 🇳🇱 Alkmaar, Netherlands | **Failure – AADSTS53003** | CA001 ✅ and **CA006 ✅** (MFA completed), but **CA004 = Failure**: Netherlands isn't an allowed country. A block always wins. |

The attacker (me) had the **correct password and MFA** and was still stopped.

## Investigation
| Where I looked | What it showed |
| --- | --- |
| Sign-in logs → blocked sign-in → **Conditional Access** tab | CA001 Success, **CA004 Failure**, **CA006 Success** – two policies acted on one sign-in |
| Sign-in logs → **Location** tab | Alkmaar, NL, hosting-provider network (typical Tor exit) |
| ID Protection → **Risky sign-ins** → Risk info | Detection: **Anonymous IP address**, risk level **Medium**, timing **Real-time**, source Identity Protection |
| ID Protection → **Risky users** | Chloe's **user risk** raised to **Medium (At risk)** |

**Why CA007 didn't fire:** CA007 only acts on **High** user risk. One anonymous sign-in raised Chloe to Medium, which is correct: a single risky sign-in shouldn't force a full remediation. More evidence (such as leaked credentials) would push her to High and trigger CA007.

**Why the risk didn't clear itself:** MFA only remediates sign-in risk when the user completes the sign-in. This session ended blocked by CA004, so the risk stayed **At risk** and needed an admin.

## Closing the case
The detection was **correct** (it really was Tor), but the activity was an **authorized test**, so I **dismissed** the user risk and sign-in risk.

- **Dismiss**, not **Confirm safe**: *Confirm safe* tells Microsoft the detection was a false positive, which trains the model the wrong way.
- **Confirm compromised** would have been the choice if this had been a real attacker. It raises the user to High risk, so CA007 forces remediation.

## Troubleshooting I hit
- **The Authenticator push never arrived** on the phone (the number-matching screen showed, but no notification). I used the **OATH 6-digit code** instead, the same workaround a helpdesk gives a user. Usual causes: notifications are off for Authenticator, or iOS delays the push; opening the app manually usually shows the pending request.
- **Risky sign-ins looked empty at first.** Detections take time to appear, and the default filters only show *At risk* / *Confirmed compromised* states.
- **Dismissing the risk took several minutes to show** in the reports.

## Helpdesk takeaway
When a user sends a "Sign-in failed" screen, the useful parts are the **error code** (53003 = blocked by Conditional Access), the **Correlation ID** and the **timestamp**. The Correlation ID finds the exact sign-in in the logs, where the Conditional Access tab shows which policy blocked it and why.

## Evidence
![Sign-in failed – AADSTS53003](screenshot/tor-error-53003.png)
![Blocked sign-in – Conditional Access tab](screenshot/tor-blocked-ca-tab.png)
![Blocked sign-in – Netherlands exit](screenshot/tor-blocked-location-nl.png)
![Risky sign-ins list](screenshot/risky-signins-list.png)
![Risk info – Anonymous IP address, Medium, real-time](screenshot/risky-signin-risk-info.png)
![Risky users – Chloe at Medium](screenshot/risky-users-chloe.png)
![Risk dismissed after the test](screenshot/risk-dismissed.png)

## Outcome
Proved the risk-based part of the Conditional Access baseline against a real anonymizer: Identity Protection flagged the Tor sign-in as **Medium risk in real time**, **CA006** challenged it with MFA, and **CA004** blocked the attempt from a non-allowed country even with the correct password and MFA. I traced every decision in the sign-in logs and Identity Protection reports, explained why CA007 correctly stayed out of it, and closed the risk with the right admin action.
