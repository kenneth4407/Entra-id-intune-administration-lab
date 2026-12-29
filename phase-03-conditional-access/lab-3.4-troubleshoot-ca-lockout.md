# Lab 3.4 – Troubleshooting a Conditional Access lockout

## Scenario
Chloe Bennett (Sales) calls the helpdesk: *"It says I don't have access to this."* She sends a screenshot of the error page. As the admin, I traced the block to the exact policy, confirmed the cause with the Sign-in diagnostic, fixed it and confirmed she could sign in again.

To make it realistic, I first created the most common real-world cause on purpose: a **mis-scoped policy**. `CA900-TEST-Chloe-Block` assigned Chloe directly to a Block policy on all apps. It targeted her only, so no one else was affected and the break-glass accounts were never at risk.

## Why it matters
"I can't get in" is one of the most common identity tickets. With Conditional Access in place, the admin has to tell quickly whether the cause is a policy, the password, MFA or the account itself, and which exact policy if it's CA. The Correlation ID on the user's error page leads straight to the answer.

## What the user saw
| Field on the error page | Value |
| --- | --- |
| Message | You don't have access to this |
| Error code | **53003** (blocked by Conditional Access) |
| App | My Apps |
| Correlation ID | Used to find the exact sign-in in the logs |

## Investigation
| Step | Where | Finding |
| --- | --- | --- |
| 1 | Sign-in logs → **Add filters → Correlation ID** | Exactly one sign-in: Chloe, My Apps, **Status: Failure** |
| 2 | That sign-in → **Conditional Access** tab | **CA900-TEST-Chloe-Block = Failure** (the culprit). **CA001 = Success**: she passed MFA, so her MFA setup was fine. |
| 3 | Basic info → **Launch the Sign-in Diagnostic** | Named CA900 and why it matched: Chloe is assigned **directly**, it targets **all apps**, and the grant is **Block access**. Suggested fix: remove the user from the assignment. |

## Fix
1. Set **CA900 → Off** first, not Delete, so the change could be undone in one click if I had picked the wrong policy.
2. Waited about 15 minutes for the change to apply.
3. Chloe signed in again: **Status: Success**, CA001 **Success**, and CA900 now showed **Disabled** (a policy that is Off is still listed, but not enforced).
4. Deleted CA900 once the fix was confirmed. It stays in **Deleted Policies** for 30 days.

In a real tenant the fix is usually narrower: remove the wrong user or group from the policy, or exclude them, rather than turning off a policy that protects everyone else.

## How to read the results
- **Status** (sign-in list) is the final verdict for the whole sign-in: Success, Failure or Interrupted.
- **Conditional Access tab** shows what each policy decided: **Success** = the user met its requirement, **Failure** = the user didn't get through it, **Not Applied** = its conditions didn't match, **Disabled** = the policy is Off.
- A **Block** policy that works always shows **Failure**. You check a policy by comparing the result with its intent. An unexpected **Not Applied** usually means a scoping mistake.

## Troubleshooting guide: "I can't sign in"
1. **Get the details from the user:** error code, Correlation ID, timestamp (the "More details" link on the error page, or "Copy info to clipboard").
2. **Find the sign-in:** Sign-in logs → filter by **Correlation ID** (or user + time).
3. **Read the error code:**

   | Code | Meaning | Where to look |
   | --- | --- | --- |
   | 53003 | Blocked by Conditional Access | Conditional Access tab → the policy with **Failure** |
   | 50126 | Wrong username or password | Not CA: password reset or typo |
   | 50053 | Account locked (smart lockout) | Wait for lockout to end, or check for an attack |
   | 50057 | Account disabled | User's account status (leaver?) |
   | 50074 / 50076 | MFA required | User needs to complete or register MFA |

4. **If it's CA:** open the failing policy and check **Users**, **Target resources** and **Conditions**. Run the **Sign-in diagnostic** to confirm.
5. **Fix the scope, not the whole policy:** remove or exclude the wrong user or group. Never weaken a policy for everyone to unblock one person.
6. **Confirm:** ask the user to sign in again (allow a few minutes), and check the new sign-in shows **Success**.
7. **Document it** in the ticket: cause, policy, change made, confirmation.

## Evidence
![Error page – 53003](screenshot/lockout-error.png)
![Sign-in found by Correlation ID – CA900 Failure](screenshot/lockout-ca-tab.png)
![Sign-in diagnostic names CA900 and the fix](screenshot/lockout-diagnostic.png)
![After the fix – sign-in succeeds](screenshot/lockout-fixed.png)

## Outcome
Traced a user lockout from the error page to the exact Conditional Access policy in minutes, using the Correlation ID, the sign-in's Conditional Access tab and the Sign-in diagnostic. Fixed it safely (Off first, delete after confirming), verified the user could sign in, and wrote a reusable "I can't sign in" troubleshooting guide covering the most common Entra error codes.
