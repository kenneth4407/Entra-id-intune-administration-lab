# Lab 1.3 – Group-based licensing

## Scenario
Finance asked why licenses were handed out one person at a time, and how we make sure leavers don't keep paid licenses.

## Why it matters
With group-based licensing, a license follows group membership. New staff get licensed automatically, and when someone leaves the group (or is disabled), the license is freed. No manual clicks, fewer mistakes, less wasted money.

## Build
1. Created a dynamic security group **LIC-M365-E5**:
   `(user.department -in ["Executives","Finance","Sales","Field Operations","IT"]) and (user.accountEnabled -eq true)`
2. Validated the rule: Kenneth Smart (CEO) matched; Admin Account (no department) did not.
3. In the Microsoft 365 admin center (Billing > Licenses > Microsoft 365 E5 Developer), assigned the license to the **group**.

## Design decisions
- Only staff with a department are licensed. Admin and emergency (break-glass) accounts are excluded on purpose; they should never have mailboxes or apps.
- `accountEnabled -eq true` means disabled accounts drop out of the group, so a leaver's license is released automatically.
- License assignment now happens in the Microsoft 365 admin center. The Entra admin center shows tenant entitlements (Entra ID P1 and P2: 25 each, included in E5).

## Test
- License page: 22 of 25 assigned (20 staff through the group + 2 existing admin accounts).
- Errors & Issues: none.
- Chloe Bennett shows Microsoft 365 E5 Developer, inherited from the group.

## Evidence
![License assigned to group](screenshot/license-group-assigned.png)
![User license from group](screenshot/user-license.png)

## Outcome
Licensing is automatic for all 20 staff, and licenses are released when accounts are disabled. Three spare licenses remain for joiners.
