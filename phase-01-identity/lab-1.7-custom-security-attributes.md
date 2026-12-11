# Lab 1.7 – Custom security attributes

## Scenario
Finance wanted every staff member tagged with a cost centre, and only specific people should be able to see or change it.

## Why it matters
Custom security attributes are business labels on users and apps that normal admins can't read. Even a Global Administrator needs extra roles to see them. They are used for sensitive data (cost centre, project, clearance level) and can drive access decisions, for example in Conditional Access app filters.

## Build
1. Assigned myself **Attribute Definition Administrator** (create attributes) and **Attribute Assignment Administrator** (give values to users). Global Administrator does not include these.
2. Created the attribute set **Smakonnect**.
3. Created the attribute **CostCenter**: String, single value, predefined values only.

| Value | Department |
| --- | --- |
| CC100 | Executives |
| CC200 | Finance |
| CC300 | Sales |
| CC400 | Field Operations |
| CC500 | IT |

4. Assigned values to one person per department (for example Olivia Martin = CC200).

## Design decisions
- **Predefined values only**, so nobody can type "cc-200" or "CC 200" and break reports.
- Attributes and sets **can't be deleted** (only deactivated), so names were planned before saving.
- In production the two attribute roles would be **eligible through PIM** rather than permanent (Phase 4).

## Test
- Olivia Martin's Custom security attributes page shows CostCenter = CC200.
- Her normal Properties page does **not** show it; it is hidden from standard user views.
- Filtering All users by CostCenter = CC200 returns only Olivia Martin.

## Evidence
![CostCenter attribute](screenshot/csa-costcenter.png)
![Attribute assigned to user](screenshot/csa-user-assigned.png)
![Filter users by attribute](screenshot/csa-filter.png)

## Outcome
Sensitive cost-centre data is stored on user accounts, visible only to people with the attribute roles, and ready for reporting and access decisions.
