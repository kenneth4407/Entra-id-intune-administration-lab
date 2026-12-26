# Lab 4.1 – Audit who has admin rights

## Scenario
An auditor asks Smakonnect Tech Innovation: *"How many Global Admins do you have, and why?"*

Before changing anything, I checked who holds admin roles in the tenant and whether those rights are permanent.

## What I checked
In the **Microsoft Entra admin center → Roles & admins**, I sorted the full list by the **Assignments** column to see every role that has someone in it.

![All roles before](screenshot/roles-all-before.png)

I then opened the most powerful roles and checked their **Eligible**, **Active** and **Expired** assignment tabs:

- Global Administrator
- Privileged Role Administrator
- User Administrator
- Intune Administrator
- Conditional Access Administrator
- Security Administrator

## Findings (before)
5 roles have members. Every assignment is **Active** and **Permanent**, assigned directly (not through a group). No one is **Eligible** yet.

| Role | Members | Count |
|---|---|---|
| **Global Administrator** (privileged) | Oghenewaire Egbowawa (my admin account), Landry (demo account), Break Glass Admin 01, Break Glass Admin 02 | 4 |
| Purview Workload Content Writer | Oghenewaire Egbowawa, Landry | 2 |
| Attribute Assignment Administrator | Oghenewaire Egbowawa | 1 |
| Attribute Definition Administrator | Oghenewaire Egbowawa | 1 |
| Directory Readers | Microsoft.Azure.Sync (a Microsoft service principal, not a person) | 1 |
| Privileged Role Admin, User Admin, Intune Admin, CA Admin, Security Admin | none | 0 |

![Global Administrator assignments before](screenshot/roles-global-admin-before.png)

## Risk
- The 2 **break-glass** accounts are supposed to be permanent Global Admins. They are the emergency way back in if Conditional Access or MFA ever locks everyone out, so they must not depend on anything.
- The other 2 Global Admins are **everyday sign-in accounts** with full control of the tenant 24/7, even when no admin work is being done. If one of them were phished, an attacker would own the whole tenant.
- My admin account has piled up **3 extra roles** on top of Global Administrator. The two **Attribute** roles are needed for custom security attributes (Global Administrator doesn't include them), but they don't need to be on all the time.
- **Directory Readers** is held by **Microsoft.Azure.Sync**, a service principal (an app identity) that Microsoft uses for a background directory service. App identities with permanent roles are normal for Microsoft's own services, but they should be known and left alone, not removed by accident.
- No role uses **Privileged Identity Management (PIM)** yet, so there's no approval, no time limit and no record of *why* someone used admin rights.

## Plan (after)
| Account | Now | Target |
|---|---|---|
| Break Glass Admin 01 and 02 | Permanent Global Admin | **Stay** permanent (excluded from CA, monitored) |
| Oghenewaire Egbowawa | Permanent Global Admin + 3 other roles | **Eligible** in PIM for Global Admin and the Attribute roles |
| Landry (demo) | Permanent Global Admin + Purview role | **Eligible** in PIM for smaller roles (e.g. User Administrator) |
| Purview Workload Content Writer | 2 permanent members | Remove from Landry; review for Oghenewaire |
| Microsoft.Azure.Sync | Permanent Directory Readers | **Leave as is** (Microsoft service identity) |

Safe order: create and **test** the Eligible assignments first, then remove the permanent ones, so nobody gets locked out.

## Outcome
- Found **4 permanent Global Admins** and **4 other roles** in use, all permanent: 3 on my admin account and 1 on a Microsoft service principal.
- Separated the 2 that should stay permanent (break-glass) from the accounts that should become just-in-time.
- Wrote a before/after plan that Lab 4.2 (PIM for Entra roles) carries out.
