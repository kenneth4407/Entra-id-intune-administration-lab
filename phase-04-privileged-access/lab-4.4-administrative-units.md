# Lab 4.4 – Administrative units (scoped admins)

## Scenario
At Smakonnect Tech Innovation, the Field Operations team lead should be able to reset passwords for **field technicians only**, not for executives or anyone else. Executive accounts should be protected from every tenant-wide admin role.

An **administrative unit (AU)** is a container of users that limits what an admin can touch. Unlike a group, being in an AU gives the members nothing. It only sets the boundary of an admin's power.

| | Group | Administrative unit |
|---|---|---|
| Purpose | Gives the members something (access, licenses, policies) | Limits what an admin can manage |
| Used in Conditional Access / licensing | Yes | No |

## Part 1 – A scoped helpdesk admin

### Step 1 – Create AU-FieldOperations
**Roles & admins → Admin units → Add**
- Name: `AU-FieldOperations`
- Restricted management: No
- Membership: **Dynamic User**, rule `(user.department -eq "Field Operations")`

The 6 Field Operations staff joined the unit automatically.

![AU-FieldOperations members](screenshot/au-fieldops-members.png)

### Step 2 – Give the team lead a role inside the unit
**AU-FieldOperations → Roles and administrators → Helpdesk Administrator → Add assignments**
- Oscar Novak (Field Operations Lead)
- Active, time-bound (30 days), justification *Field team password resets*

The role's scope is **AU-FieldOperations**, not the whole tenant.

![Helpdesk Administrator scoped to the AU](screenshot/au-fieldops-helpdesk-role.png)

### Step 3 – Test as Oscar
| Test | Target | Expected | Result |
|---|---|---|---|
| Reset password | Jack Murphy (field technician, in the AU) | Works | ✅ Temporary password issued |
| Reset password | Kenneth Smart (CEO, outside the AU) | Fails | ❌ Not permitted |

![Oscar resets Jack's password](screenshot/au-oscar-reset-jack.png)

![Oscar can't reset the CEO's password](screenshot/au-oscar-reset-kenneth-denied.png)

Oscar can **see** every user (all users can read the directory by default), but he can **change** only the people in his unit.

## Part 2 – A gap I found: scoped admins skip the admin CA policy
Oscar holds an admin role, but when he signed in he was **not** asked for phishing-resistant sign-in. The sign-in log showed **CA003-Admins: Not Applied**; only the all-users MFA policy (CA001) applied.

![CA003 not applied to Oscar](screenshot/au-oscar-ca-not-applied.png)

**Why:** CA003 targets **directory roles**, and that condition only counts roles assigned at **tenant** scope. A role assigned **inside an administrative unit** isn't counted, so Conditional Access treats Oscar as a normal user.

**Fix:**
1. Created the security group `SG-Scoped-Admins` and added Oscar.
2. Added the group to **CA003 → Users → Include**, alongside the directory roles. The break-glass exclusion was left unchanged.

![CA003 includes SG-Scoped-Admins](screenshot/ca003-include-scoped-admins.png)

After signing in again, CA003 applied to Oscar.

![CA003 now applies to Oscar](screenshot/au-oscar-ca-applied.png)

**Rule going forward:** anyone given a role **on** an administrative unit is also added to `SG-Scoped-Admins`. The unit's members (the people being managed) are not.

## Part 3 – Protecting executives with a restricted management AU

### Step 4 – Create AU-Executives
**Roles & admins → Admin units → Add**
- Name: `AU-Executives`
- **Restricted management administrative unit: Yes** (this can only be set when the unit is created)
- Membership: **Dynamic User**, rule `(user.department -eq "Executives")`

![AU-Executives members](screenshot/au-executives-members.png)

In a restricted management AU, users can be changed **only** by admins assigned **on that unit**. Tenant-wide admins, including User Administrators, Helpdesk Administrators and Global Administrators, can't change them directly.

### Step 5 – Test as Landry
Landry activated **User Administrator** (tenant-wide) through PIM in My Access, then tried to reset the CEO's password.

- An orange banner appeared on Kenneth Smart's profile: *"This user is a member of a restricted management administrative unit."*
- **Edit properties, Delete and Revoke sessions** were greyed out.
- **Reset password** failed: *"The password can not be reset… incorrect level of administrative privilege."*

![User Administrator blocked from the CEO](screenshot/au-landry-reset-exec-denied.png)

### What a Global Admin can still do
A Global Admin can't edit an executive **directly**, but can still manage the **unit itself**: add or remove its members, assign a role on it, or delete it. Each of those is a deliberate, logged step. A restricted AU stops changes **by mistake or through a lower admin role** (for example a phished helpdesk account). Protection against a rogue Global Admin comes from keeping very few Global Admins, PIM, and audit monitoring.

## Outcome
- **AU-FieldOperations:** the Field Operations Lead can reset passwords for his 6 field staff and nobody else.
- **Found and fixed a gap:** AU-scoped admins weren't covered by the admin Conditional Access policy; added them through `SG-Scoped-Admins`.
- **AU-Executives (restricted):** even an active tenant-wide User Administrator couldn't reset or edit an executive's account.
- In production the scoped Helpdesk role would also be **Eligible** in PIM, so the scope limits *who* the lead can manage and PIM limits *when*.
