# Lab 1.1 – Bulk user onboarding from an HR file

## Scenario
HR sent a spreadsheet of 20 new Smakonnect staff across 4 Canadian offices and asked for accounts by the next day.

## Why it matters
Department, job title, office, usage location and manager are not just labels. Dynamic groups, licensing, access reviews and approvals all depend on them. Clean data now means automation works later.

## Build
1. Downloaded the **Bulk create** CSV template (Entra admin center > Users > Bulk operations).
2. Filled in 20 users with display name, UPN on our custom domain, job title, department, office, city, province and usage location **CA**.
3. Uploaded the file and checked **Bulk operation results**: 20 succeeded, 0 failed.
4. Set each user's **manager** to build the reporting structure.

| Office | Department | Staff |
| --- | --- | --- |
| Toronto HQ (ON) | Executives + Finance | 6 |
| Vancouver Office (BC) | Sales | 6 |
| Calgary Depot (AB) | Field Operations | 6 |
| Montreal Office (QC) | IT | 2 |

Reporting lines: CEO Kenneth Smart → COO Lucas Schneider → Sales Manager, Field Operations Lead and Systems Administrator. Finance Manager reports to the CEO.

## Test
- All users list shows 23 users (20 new + 3 existing).
- Checked users' Job information: correct department, office and manager.

## Evidence
![All users](screenshot/all-users.png)
![User job information and manager](screenshot/user-job-info.png)

## Security note
For this lab every new user got the same temporary password, with a forced change at first sign-in. In production I would use unique passwords or a Temporary Access Pass, and the CSV would never be stored in Git (blocked by `.gitignore`).

## Outcome
20 staff accounts were created in minutes instead of one by one, with clean HR attributes and reporting lines ready for dynamic groups, licensing and access reviews.
