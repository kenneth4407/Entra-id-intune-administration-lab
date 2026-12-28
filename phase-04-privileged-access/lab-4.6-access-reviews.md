# Lab 4.6 – Access reviews

## Scenario
The auditor wants proof that access at Smakonnect Tech Innovation is **checked regularly**, not handed out and forgotten.

An **access review** asks a reviewer, on a schedule: *"Should these people still have this access?"* Approved people keep it. Denied people can be removed automatically, and every decision is recorded with who made it, when, and why.

## What I reviewed
`SG-Scoped-Admins`, the group of admins Conditional Access can't see on its own (AU-scoped and custom role holders, from Labs 4.4 and 4.5). Groups like this grow quietly, so they are exactly what reviews are for.

## Step 1 – Create the review
**ID Governance → Access reviews → New access review → Resource review**

| Setting | Value | Why |
|---|---|---|
| What to review | Teams + Groups → `SG-Scoped-Admins`, all users | The hidden-admin group |
| Inactive users only | Off | Review everyone, not just stale accounts |
| Reviewer | Selected user (my admin account) | A named, accountable person |
| Duration | 3 days | Time to answer each round |
| Recurrence | Weekly for the lab; **quarterly** in production | Weekly reviews cause "review fatigue", where reviewers approve without reading |
| Auto apply results | On | Denied users are removed without manual work |
| If reviewers don't respond | **No change** | A forgotten review must not silently remove an admin from the CA group and reopen the gap |
| Justification required | On | Every decision has a written reason for the auditor |

## Step 2 – The decisions
| User | Decision | Reason |
|---|---|---|
| Oscar Novak | **Approve** | Still Field Operations Lead with a scoped Helpdesk role |
| Mateo Garcia | **Deny** | HR role test finished; access no longer needed |

Entra's **recommended action** was *Approve* for both, because it only looks at sign-in activity. I overrode it for Mateo because I knew the business reason. Recommendations help, but the reviewer makes the call.

![Review decisions](screenshot/review-decisions.png)

## Step 3 – What went wrong
I stopped the review early and it showed **Result applied**, but Mateo was **still in the group**. The completed round showed **1 Approved, 1 Not reviewed, 0 Denied**: the Deny decision had been lost.

![Result applied with one user not reviewed](screenshot/review-result-applied.png)

**Why:** while the round was running, I changed the **series** settings (switching the recurrence to weekly). The decision I had made didn't survive into the applied result, so Mateo counted as *not reviewed*. Because I'd set *If reviewers don't respond → No change*, Entra applied "no change" and kept him in the group.

**Lessons:**
- **Don't edit a review series while a round is running.** Series changes are meant for future rounds; make them before the review starts or after it ends.
- **Check "Result applied" against the actual group membership.** "Applied" means the results were processed, not that every decision came through as expected.
- **"No change" for non-responses is a trade-off:** it protects against accidental removal, but anything not reviewed keeps its access.

## Step 4 – Finishing the clean-up
- Removed Mateo from `SG-Scoped-Admins` manually.
- Removed his **Smakonnect HR - Job Info Editor** assignment at the same time. Removing only one would either leave him with an admin role outside CA003's reach, or in an admin group with no admin role.
- Set the review series back to **quarterly**.

## Outcome
- Set up a **recurring access review** of the hidden-admin group, with auto-apply, required justifications and a safe default for non-responses.
- Recorded reviewer decisions, including overriding Entra's activity-based recommendation.
- Found that a decision can be **lost** when the series is edited mid-round, verified the result against group membership, and documented the fix.
