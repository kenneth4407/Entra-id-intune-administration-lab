# Lab 1.5 – Harden default tenant settings

## Scenario
A security review found that, by default, any Smakonnect user could register applications, create groups, invite outside guests and browse the admin portal.

## Why it matters
Attackers and careless users exploit permissive defaults: a phishing app registered by a user, an outsider invited without approval, or a guest browsing the staff list. Locking these down is one of the first jobs of a new identity admin.

## Changes made
| Area | Setting | Before | After | Reason |
| --- | --- | --- | --- | --- |
| User settings | Users can register applications | Yes | **No** | Only IT registers apps |
| User settings | Restrict non-admin users from creating tenants | No | **Yes** | No shadow tenants |
| User settings | Restrict access to Microsoft Entra admin center | No | **Yes** | Staff don't need the admin portal |
| Groups > General | Users can create security groups | Yes | **No** | IT controls groups and naming |
| Groups > General | Users can create Microsoft 365 groups | Yes | **No** | Stops unmanaged Teams and mailboxes |
| External collaboration | Guest user access | Limited access | **Most restrictive** | Guests can't browse the directory |
| External collaboration | Guest invite settings | Anyone in the organization | **Only specific admin roles** | Outsiders only invited through IT |

Device join settings were left for Lab 1.8 so Autopilot is not blocked in Phase 9.

## Evidence
![User settings before](screenshot/user-settings-before.png)
![User settings after](screenshot/user-settings-after.png)
![Group settings before](screenshot/group-settings-before.png)
![Group settings after](screenshot/group-settings-after.png)
![Guest settings before](screenshot/guest-settings-before.png)
![Guest settings after](screenshot/guest-settings-after.png)

## Outcome
Seven risky defaults are closed. Users can no longer create apps, groups or tenants, or invite guests, without IT.
