# Lab 3.6 – MFA registration policy and workload identities

## Scenario
To close Phase 3, I reviewed the remaining Identity Protection controls: the MFA registration policy and the older user-risk and sign-in-risk policies. I also looked at how Entra protects **workload identities**: the accounts that apps and scripts use to sign in. Smakonnect has no custom apps yet, so this lab is a review with design decisions, ready for Phase 5.

## Why it matters
Overlapping controls make sign-in problems hard to troubleshoot, so an admin should know which control does what and switch off the duplicates on purpose. Apps and scripts are a growing target: they sign in with a secret or certificate, have no MFA, often hold powerful permissions and are rarely monitored.

## Part 1 – Identity Protection policies reviewed
| Policy | Found | Decision | Why |
| --- | --- | --- | --- |
| MFA registration policy | Disabled, all users, no exclusions | **Left disabled** | CA001 already requires MFA for all users, which forces registration at the next sign-in instead of after a 14-day grace period. As configured it would also hit the break-glass accounts. |
| User risk policy (legacy) | Disabled | **Left disabled** | Replaced by CA007 (high user risk → risk remediation) |
| Sign-in risk policy (legacy) | Disabled | **Left disabled** | Replaced by CA006 (medium/high sign-in risk → MFA every time) |

**How MFA registration is covered without it:**

| Control | Lab | Job |
| --- | --- | --- |
| Registration campaign | 2.2 | Nudges users to set up Microsoft Authenticator |
| CA001 | 3.1 | Requires MFA for all users, so anyone not registered must register before getting in |
| CA008 | 3.1 | Registering security info needs MFA or a trusted location |

Running the legacy risk policies alongside CA006/CA007 would apply the same controls twice. Microsoft's guidance is to use the Conditional Access versions, which give report-only mode, exclusions and the sign-in log detail used in Labs 3.3 and 3.4.

## Part 2 – Workload identities
A **workload identity** (service principal) is an identity for an app, service or script, for example a backup tool, an HR import script or a reporting app reading Microsoft Graph. It signs in with a **client secret** or **certificate**, so there's no MFA.

**Risky workload identities** (Identity Protection) flags service principals showing signs of compromise, such as leaked credentials or unusual sign-in activity. It currently shows **no risky service principals**, because the tenant has no custom apps yet.

## Part 3 – Conditional Access for workload identities
Conditional Access can target **workload identities** instead of users: **All owned service principals** or **Select service principals**. Using it requires the separate **Workload Identities Premium** licence, which isn't included in Microsoft 365 E5, so I documented the design without creating a policy.

**Planned policy for App-Graph-Reports (built in Phase 5, Lab 5.2):**

| Setting | Value |
| --- | --- |
| Name | `CA-WL01-AppGraphReports-BlockOutsideHQ` |
| Applies to | Workload identities → Select service principals → App-Graph-Reports |
| Target | All resources |
| Condition | Locations: any, **excluding** Smakonnect-Toronto-HQ |
| Grant | **Block** |
| State | Report-only first |

A second policy would block the app when its **service principal risk** is High. Without the licence, the same protection comes from using a **certificate instead of a client secret**, granting least-privilege Graph permissions, and reviewing the app's sign-in logs.

## Evidence
![MFA registration policy – starting state](screenshot/mfa-registration-policy.png)
![Risky workload identities – none found](screenshot/risky-workload-identities.png)
![Conditional Access – workload identity targeting](screenshot/ca-workload-identities.png)

## Outcome
Reviewed the Identity Protection MFA registration and legacy risk policies and kept them off on purpose, because Conditional Access already covers registration and risk with better control and logging. Documented how workload identities work, checked the risky workload identities report, and designed a location-based Conditional Access policy for the first custom app, ready for Phase 5.
