# Lab 4.3 – PIM for groups

## Scenario
Only Finance staff should reach the payroll app at Smakonnect Tech Innovation, and only when they actually need it (for example at month-end).

Instead of putting people in the payroll group permanently, I made them **eligible members**. They join the group for a few hours when they activate, give a reason, and drop out by themselves when the time is up. In Phase 5 this group will be given access to an app.

## Step 1 – Create the group
**Groups → New group**

| Setting | Value |
|---|---|
| Group type | Security |
| Name | `PIM-Finance-PayrollAccess` |
| Membership type | **Assigned** (PIM can't manage dynamic or on-premises synced groups) |
| Microsoft Entra roles can be assigned to the group | **No** (the group gives app access, not admin roles; this setting can't be undone once set to Yes) |
| Owners / members | None |

## Step 2 – Bring the group under PIM
In the current portal there's no separate **Discover groups → Manage groups** step any more. Every assigned group is available in **PIM → Groups**. A group becomes a PIM group once its PIM settings are changed and eligible assignments are added.

## Step 3 – Member activation rules
**PIM → Groups → PIM-Finance-PayrollAccess → Settings → Member → Edit**

| Setting | Value | Why |
|---|---|---|
| Activation maximum duration | 8 hours | One working day |
| Require justification | Yes | Every activation records why |
| Require approval | No | Low-impact access for the lab |
| Allow permanent active assignment | No | Nobody can be put in the group permanently through PIM |
| Expire active assignments after | 15 days | Direct active assignments still end |

![Member settings](screenshot/pim-group-member-settings.png)

## Step 4 – Make Finance users eligible
**Roles → Member → Add assignments**: Mateo Garcia and Noah Fischer, assignment type **Eligible**. Their eligibility runs for 1 year and has to be renewed after that.

![Eligible members](screenshot/pim-group-eligible-members.png)

Being eligible does **not** put them in the group. Before anyone activates, the group's **Members** list is empty, so nobody has payroll access by default.

![Members before activation](screenshot/pim-group-members-before.png)

## Step 5 – Test: Mateo activates
Mateo is a regular user, so he can't open the Entra admin center. He activated from the end-user portal instead:

**myaccess.microsoft.com → My Access → Roles (Preview) → Groups → PIM-Finance-PayrollAccess → Activate**
- Duration: 2 hours
- Justification: *Run month-end payroll*

![Mateo activates group membership](screenshot/pim-group-activate.png)

## Step 6 – Result
A few minutes later the group's **Members** list showed **Mateo only**. Noah is still eligible but not a member, because he didn't activate. Mateo's membership ends automatically after 2 hours.

![Members after activation](screenshot/pim-group-members-active.png)

## What I learned
- **Eligible ≠ member.** Eligible means *allowed to join*; member means *in the group right now*.
- **PIM doesn't block the normal way in.** An admin could still add someone permanently under **Groups → Members**. PIM raises an alert for that (Lab 4.8).
- **Regular users activate from My Access**, not the admin center, which is the right experience for non-IT staff.

## Outcome
- Created `PIM-Finance-PayrollAccess` as a just-in-time access group with an 8-hour limit and required justification.
- Made 2 Finance users **eligible** members; the group has **no standing members**.
- Tested activation as a regular user through **My Access**: only the user who asked, with a reason, got in, and only for 2 hours.
