# Lab 4.8 – PIM alerts and reports

## Scenario
PIM is set up. Now it has to be **watched**. PIM has built-in **alerts** that flag risky configurations, the same things an auditor would look for. For each alert, the job is to decide: **fix it**, or **accept it and write down why**.

## Step 1 – The alerts
**ID Governance → Privileged Identity Management → Microsoft Entra roles → Alerts**

![PIM alerts](screenshot/pim-alerts.png)

| Alert | Risk | Count | Decision |
|---|---|---|---|
| Roles are being assigned outside of PIM | High | 2 | **Accept** (break-glass) |
| Roles don't require MFA for activation | Medium | 6 | **Fix** the roles people activate |
| There are too many global administrators | Low | 4 | **Accept** (minimum needed); list was out of date |

## Alert 1 – Roles assigned outside of PIM (High) → accepted
The 2 assignments are **Break Glass Admin 01 and 02**, made directly as permanent Global Administrators before PIM was set up.

![Assignments outside PIM](screenshot/pim-alert-outside-pim.png)

This is **deliberate**. Break-glass accounts are the way back in if sign-in, MFA, Conditional Access or PIM itself fails, so they must be permanent and depend on nothing. Making them eligible in PIM would defeat their purpose.

**Compensating controls:** excluded from Conditional Access through a dedicated group, long random passwords stored offline, and their sign-ins should be alerted on (Phase 8, monitoring).

## Alert 2 – Roles don't require MFA for activation (Medium) → fixed
6 roles were set to *On activation, require: None*.

![Roles without MFA on activation](screenshot/pim-alert-mfa.png)

In Lab 4.2 I chose *None* for User Administrator because CA003 already forces a passkey for admin sign-ins. PIM doesn't know about Conditional Access, so it still flags the role. Requiring MFA at activation as well is **defence in depth**: if CA003 were ever switched off or misconfigured, activation would still need MFA.

| Role | Used through PIM? | Action |
|---|---|---|
| User Administrator | Yes (Landry, eligible) | **Set to Azure MFA** |
| Helpdesk Administrator | Yes (Oscar, AU-scoped) | **Set to Azure MFA** |
| Purview Workload Content Writer | No, permanent on my account | Accepted (documented exception, Lab 4.2) |
| Attribute Assignment / Definition Administrator | No, permanent on my account | Accepted (documented exception, Lab 4.2) |
| Directory Readers | No, held by the Microsoft.Azure.Sync service principal | Accepted (Microsoft service identity) |

![User Administrator requires Azure MFA on activation](screenshot/pim-mfa-setting-fixed.png)

The activation setting only matters when someone **activates** a role, so it was fixed where people activate.

## Alert 3 – Too many global administrators (Low) → accepted
The alert listed 4 accounts, including Landry, whose Global Admin role I had already removed in Lab 4.2.

![Global administrators alert](screenshot/pim-alert-global-admins.png)

**PIM alerts don't refresh instantly.** Even after **Scan**, the data can be hours old, so an alert is a prompt to check, not the final word. The real list is 3: two break-glass accounts plus my own documented exception. That's the accepted minimum for this tenant.

## Answering "what can this person actually do?"
An auditor's favourite question. Roles can reach a user in several ways, so one place isn't enough:

| Where to look | Shows |
|---|---|
| User → **Assigned roles** (Eligible / Active tabs) | Direct roles, with **scope** (tenant or an admin unit) and end dates |
| User → **Groups** | Groups that carry access (e.g. PIM-Finance-PayrollAccess) or put them under policies (SG-Scoped-Admins) |
| User → **Administrative units** | Which units they *belong to* (managed by others), as opposed to units they *manage* |
| PIM → **My roles / Resource audit** | What they actually activated, when and why |

For example, Oscar is a normal user in the directory, a **Helpdesk Administrator only on AU-FieldOperations**, a member of SG-Scoped-Admins (so CA003 applies to him), and he is himself inside AU-FieldOperations.

## Outcome
- Reviewed all 3 PIM alerts and made a decision on each: **1 fixed, 2 accepted with written reasons**.
- Required **MFA on activation** for the roles that are actually activated, on top of Conditional Access.
- Learned that PIM alert data **lags behind**, and to confirm against the real assignments before acting.
