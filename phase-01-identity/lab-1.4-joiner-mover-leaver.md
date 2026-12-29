# Lab 1.4 – … – Joiner, mover, leaver (identity lifecycle)

## Scenario
Three HR requests arrived on the same day: a new starter, an internal move and a leaver. Each had to be handled correctly and quickly.

## Why it matters
Most access problems come from the lifecycle: new staff waiting for access, movers keeping old access (privilege creep), and leavers who can still sign in. With attribute-driven groups, HR data controls access automatically.

## Joiner – Lena Hoffmann (Sales, Vancouver)
1. Created the user with department, job title, office, usage location and manager (Daniel Rossi).
2. Added **no groups or licenses by hand**.
3. Result: she joined DYN-Sales-Users, LIC-M365-E5 (license assigned) and Smakonnect-AllStaff automatically.

![Joiner groups](screenshot/joiner-groups.png)

## Mover – Noah Fischer (Sales → Finance, Toronto)
1. Changed department, job title, office, city and manager (Olivia Martin).
2. Result: he left DYN-Sales-Users and joined DYN-Finance-Users automatically. His license stayed, because Finance is also in the license rule.

![Before move](screenshot/mover-before.png)
![After move](screenshot/mover-after.png)

## Leaver – Mia Jensen (Sales)
1. **Blocked sign-in** (Account enabled = No).
2. **Revoked sessions**, so any existing sign-ins (for example Outlook on a phone) stop working.
3. Result: she dropped out of LIC-M365-E5 and Smakonnect-AllStaff, and her license was freed.
4. Practised **delete and restore**: deleted users stay in *Deleted users* for 30 days and can be restored.

![Before leaving](screenshot/leaver-before.png)
![After leaving](screenshot/leaver-after.png)
![Deleted users](screenshot/leaver-deleted.png)

## Noted improvement
The disabled leaver stayed in DYN-Sales-Users, because the department rules only check the department. In production I would add `and (user.accountEnabled -eq true)` to every department rule so groups contain only active staff.

## Outcome
Joiners get the right access with no manual group work, movers lose old access automatically, and leavers are cut off and their licenses freed within minutes.
