# Lab 1.2 – Dynamic groups and group design

## Scenario
New staff kept missing access because IT forgot to add them to the right groups. The CEO asked for groups that update themselves.

## Why it matters
Dynamic groups use user attributes (here, Department) to add and remove members automatically. When HR changes someone's department, their access follows, with no ticket needed. Admin groups stay manually assigned so nobody can become an admin through a data mistake.

## Build
| Group | Type | Membership | Rule / members | Purpose |
| --- | --- | --- | --- | --- |
| DYN-Executives-Users | Security | Dynamic | `(user.department -eq "Executives")` | Exec policies and apps |
| DYN-Finance-Users | Security | Dynamic | `(user.department -eq "Finance")` | Finance apps, access reviews |
| DYN-Sales-Users | Security | Dynamic | `(user.department -eq "Sales")` | BYOD and Sales apps |
| DYN-FieldOperations-Users | Security | Dynamic | `(user.department -eq "Field Operations")` | Shared device policies |
| DYN-IT-Users | Security | Dynamic | `(user.department -eq "IT")` | IT tools |
| SG-IT-Admins | Security | Assigned | Honda Egbowawa, Ryan Cooper | Eligible for admin roles (PIM) |
| Smakonnect-AllStaff | Microsoft 365 | Dynamic | `(user.accountEnabled -eq true) and (user.userType -eq "Member")` | Company-wide mailbox and Teams |

1. Created each dynamic group and used **Validate Rules** to test the rule against one user who should match and one who should not, before saving.
2. Created SG-IT-Admins as an **assigned** group on purpose.
3. Created a company-wide Microsoft 365 group that excludes guests.

## Test
- DYN-Sales-Users filled itself with all 6 Sales staff within minutes.
- Validate Rules: Chloe Bennett (Sales) matched; Mateo Garcia (Finance) did not.

## Evidence
![All groups](screenshot/all-groups.png)
![Sales group members](screenshot/dyn-sales-members.png)

## Outcome
Department-based access is now automatic for 20 staff, and admin access is kept in a separate, manually controlled group.
