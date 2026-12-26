# Lab 4.2 – Privileged Identity Management (PIM) for Entra roles

## Scenario
Lab 4.1 found that every admin role at Smakonnect Tech Innovation was **permanent**. IT staff should be admins only while they are doing admin work.

**PIM** replaces standing admin rights with **just-in-time** access:
- A user is made **Eligible** for a role. They don't hold it yet.
- When they need it, they **activate** it for a limited time and give a reason.
- The role switches off by itself when the time runs out, and every activation is recorded.

I started small and safe: the **User Administrator** role, tested on Landry's account.

## Step 1 – Activation rules for User Administrator
**PIM → Microsoft Entra roles → Settings → User Administrator → Edit**

| Setting | Value | Why |
|---|---|---|
| Activation maximum duration | 4 hours | Enough for a helpdesk task, short enough to limit risk |
| On activation, require | None | Conditional Access already forces strong MFA for admin sign-ins |
| Require justification | Yes | Every activation records *why* |
| Require ticket information | No | No ticketing system in the lab |
| Require approval | No | Low-impact role; approval is kept for higher roles |
| Allow permanent active assignment | **No** | Closes the back door: nobody can be made a permanent User Admin |
| Expire active assignments after | 15 days | Even a direct Active assignment ends on its own |

![User Administrator PIM settings](screenshot/pim-user-admin-settings.png)

## Step 2 – Make Landry eligible
**PIM → Roles → User Administrator → Add assignments**: Landry, scope **Directory**, assignment type **Eligible**, permanently eligible.

Eligible means Landry can *ask* for the role at any time but never holds it until he activates it. Eligible assignments are reviewed in Lab 4.6 (access reviews).

![Landry eligible for User Administrator](screenshot/pim-landry-eligible.png)

## Step 3 – Test: activate as Landry
Signed in as Landry in a private window: **PIM → My roles → Eligible assignments → User Administrator → Activate**.
- Duration: 1 hour
- Reason: *Reset password for new Sales hire*

![Activation request](screenshot/pim-landry-activate.png)

The role moved to **Active assignments** with an end time 1 hour later (shown in Step 5).

## Step 4 – Check the audit trail
**PIM → Microsoft Entra roles → Resource audit** shows who activated which role, when, and the reason they gave. This is the record an auditor asks for.

![PIM audit record](screenshot/pim-audit-activation.png)

## Step 5 – Remove the standing roles
| Account | Removed | Kept |
|---|---|---|
| Landry | Global Administrator, Purview Workload Content Writer | Eligible User Administrator only |
| Microsoft.Azure.Sync | nothing | Directory Readers (Microsoft service identity; removing it could break a background service) |

After the clean-up, Landry's **Assigned roles** page shows only the User Administrator he activated through PIM, ending automatically 1 hour after activation.

![Landry roles after](screenshot/pim-landry-roles-after.png)

Global Administrator is now down from 4 permanent members to 3: my admin account and the 2 break-glass accounts.

![Global Administrator after](screenshot/roles-global-admin-after.png)

## Documented exception
My own admin account (Oghenewaire) keeps **permanent** Global Administrator, Purview Workload Content Writer and the two Attribute roles. I run the whole lab from this one account, so I chose not to activate roles every session.

> **Lab exception:** the main lab admin account is kept permanent for convenience. In production this account would be **Eligible** for Global Administrator with activation up to 8 hours, justification, and the admin authentication strength, while only the 2 break-glass accounts stay permanent.

Writing the exception down matters: an auditor accepts a known, explained exception, but not one nobody can explain.

## Before and after
| | Before (Lab 4.1) | After |
|---|---|---|
| Permanent Global Admins | 4 | 3 (2 break-glass + 1 documented exception) |
| Eligible (just-in-time) assignments | 0 | 1 (Landry, User Administrator) |
| Activation needs a reason, has a time limit, is logged | No | Yes |
| Permanent User Administrator possible | Yes | No |

## Outcome
- Set up PIM for the **User Administrator** role: max 4 hours, justification required, no permanent active assignments.
- Moved Landry from **permanent Global Admin** to **eligible User Administrator**, and tested activation end to end.
- Found the activation, the reason and the time window in the **PIM audit log**.
- Recorded one **documented exception** for my own lab admin account.
