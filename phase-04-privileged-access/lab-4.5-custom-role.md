# Lab 4.5 – A custom role (least privilege)

## Scenario
HR at Smakonnect Tech Innovation keeps asking IT to update **job titles, departments and managers** when people join or move teams. The built-in **User Administrator** role would let HR do that, but it would also let them reset passwords, create and delete users and manage groups.

The goal is **least privilege**: a role with exactly the permissions the job needs, and nothing else.

## Why this small permission matters here
In this tenant, **department** drives the dynamic groups (Lab 1.2), group-based licensing (Lab 1.3) and the administrative units (Lab 4.4). Changing someone's department moves them into new groups and new admin units automatically. So "just editing job info" actually controls access, which is why it belongs in a tightly limited role.

## Step 1 – What a built-in role gives you
Built-in roles come as fixed bundles. Even **Helpdesk Administrator**, one of the smaller ones, includes password resets, forcing sign-outs, reading BitLocker keys, Azure and Microsoft 365 support tickets and service health. **User Administrator** goes much further: creating and deleting users, managing groups and licenses.

![Helpdesk Administrator permissions](screenshot/role-helpdesk-builtin-permissions.png)

Note `microsoft.directory/users/password/update`, marked **PRIVILEGED**, in this built-in role. It comes up again below.

## Step 2 – Build the custom role
**Roles & admins → New custom role**, starting from scratch.

| Setting | Value |
|---|---|
| Name | `Smakonnect HR - Job Info Editor` |
| Description | Can update job title, department, office and manager. Cannot reset passwords, create, delete or manage groups. |

| Permission | Why |
|---|---|
| `microsoft.directory/users/standard/read` | See the users being edited |
| `microsoft.directory/users/jobInfo/update` | Job title, department, office |
| `microsoft.directory/users/manager/update` | Reporting lines |

![Custom role permissions](screenshot/role-custom-permissions.png)

**Finding:** custom roles can't include **password reset**. There is no `users/password/update` permission in the custom role list, so password resets stay with the built-in roles (Helpdesk Administrator, scoped to an admin unit as in Lab 4.4).

## Step 3 – Assign it
Mateo Garcia played the HR person for the test. **Active** and time-bound (ends June 2027), with a justification.

![Custom role assigned](screenshot/role-custom-assigned.png)

## Step 4 – Test as Mateo
| Test | Expected | Result |
|---|---|---|
| Change Jack Murphy's job title | Works | ✅ Changed |
| Reset Jack Murphy's password | Fails | ❌ Not permitted |
| Change Kenneth Smart's (CEO) job title | Fails | ❌ Blocked by the restricted AU-Executives unit |

![Job title change works](screenshot/role-custom-jobtitle-works.png)

![Password reset denied](screenshot/role-custom-reset-denied.png)

![Executive edit denied](screenshot/role-custom-exec-denied.png)

The third test shows two layers working together: the custom role limits **what** Mateo can change, and the restricted admin unit from Lab 4.4 limits **who** he can change it on. Jack's job title was set back afterwards.

## Step 5 – The same Conditional Access gap, again
Mateo's successful sign-in showed **CA003-Admins: Not Applied**, although he holds an admin role.

![CA003 not applied to a custom role holder](screenshot/role-custom-ca-not-applied.png)

CA003 targets **directory roles**, and that list only covers **built-in** roles assigned tenant-wide. Custom roles aren't included, just like AU-scoped roles in Lab 4.4.

**Fix:** added Mateo to `SG-Scoped-Admins`, which CA003 already includes, and updated the group's description to *Admins with AU-scoped or custom roles*. His next sign-in applied CA003.

![CA003 applied after the fix](screenshot/role-custom-ca-applied.png)

**Rule going forward:** anyone given a **custom role** or an **AU-scoped role** is added to `SG-Scoped-Admins`.

## Outcome
- Built a **3-permission custom role** for HR instead of handing out User Administrator.
- Tested it: job info changes work; password resets and executive accounts are out of reach.
- Found that **custom roles can't include password reset**.
- Found that **custom role holders skip the admin Conditional Access policy**, and covered them through `SG-Scoped-Admins`.
