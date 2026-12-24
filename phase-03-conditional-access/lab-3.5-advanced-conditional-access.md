# Lab 3.5 – Advanced Conditional Access

## Scenario
With the baseline live (Lab 3.1), Smakonnect needed the finer controls: shorter sessions on personal devices, a step-up for sensitive actions, protection for the CA policies themselves, faster cut-off for compromised accounts, and browser-only file access on unmanaged devices. I built and tested each one as a small mini-lab.

## Why it matters
The baseline answers *who gets in*. These features answer *how long, from what, and for which action*. They're also the parts of Conditional Access the SC-300 exam and senior interviews dig into.

## Summary
| # | Feature | What I built | Result |
| --- | --- | --- | --- |
| 1 | Templates | Policy from the "Require MFA for Azure management" template, compared with my baseline | Reviewed and deleted: it overlapped CA001 and missed the break-glass exclusion |
| 2 | Session controls | `CA012-AllUsers-UnmanagedDevices-Session` | Report-only until Intune marks devices compliant (Phase 11) |
| 3 | Authentication context | `c1 - Sensitive data` + `CA013-AllUsers-AuthContext-c1-PhishResistant` | On. Fires only when an app or action requests c1 |
| 4 | Protected actions | 6 CA and named-location permissions tied to c1 | Editing a protected setting forced a fresh passkey sign-in |
| 5 | Continuous access evaluation | Revoked a user's sessions while she had Outlook open | Signed out after **3 minutes**, not the ~1-hour token lifetime |
| 6 | App-enforced restrictions | SharePoint "limited, web-only access" + its CA policies, scoped to one test user | Browser-only access, no download on an unmanaged device |

## 1. Templates
The template created: **All users**, excluding **only the admin who created it**, target **Microsoft Azure Management**, grant **Require multifactor authentication** (the older grant, not an authentication strength).

| Check | Template | My baseline |
| --- | --- | --- |
| Exclusions | Current user only | **SG-CA-Exclude-BreakGlass** on every policy |
| Scope | Azure management only | CA001: all resources |
| Grant | Any MFA | Authentication strengths |

**Takeaway:** templates are a fast starting point, not a finished policy. Before enabling one I would add the break-glass exclusion, upgrade the grant, rename it and test it. Here it duplicated CA001, so I deleted it.

## 2. Session controls – CA012
| Setting | Value |
| --- | --- |
| Users | All users, break-glass excluded |
| Target | All resources (required for persistent browser session) |
| Condition | Filter for devices: **exclude** `device.isCompliant -eq True` |
| Session | Sign-in frequency **12 hours** · Persistent browser session **never** |
| State | **Report-only** |

Grant controls decide *if* you get in; session controls decide *how long and how* you stay in. Personal devices get shorter sessions and can't "stay signed in". It stays Report-only because no device is Intune-compliant yet, so every device currently counts as unmanaged.

## 3. Authentication context – c1 and CA013
- **c1 - Sensitive data**, published to apps.
- **CA013** targets authentication context **c1**, requires **Smakonnect-Admin-Strength** (passkey / Windows Hello) and **sign-in frequency: every time**. Break-glass is excluded.

Normal CA protects a whole app; an authentication context protects **one sensitive action**, as a step-up. CA013 is On but only fires when something requests c1: protected actions now, and PIM role activation in Phase 4.

## 4. Protected actions
Tied to **c1**:

| Permission | Authentication context | Why |
| --- | --- | --- |
| `microsoft.directory/conditionalAccessPolicies/basic/update` | c1 - Sensitive data | A stolen admin session can't weaken an existing CA policy |
| `microsoft.directory/conditionalAccessPolicies/create` | c1 - Sensitive data | Can't add a new policy, for example one that blocks everyone |
| `microsoft.directory/conditionalAccessPolicies/delete` | c1 - Sensitive data | Can't remove a policy |
| `microsoft.directory/namedLocations/basic/update` | c1 - Sensitive data | Can't add an attacker's IP to a trusted location, or a new country to the allowed list |
| `microsoft.directory/namedLocations/create` | c1 - Sensitive data | Can't create a new trusted location (see below) |
| `microsoft.directory/namedLocations/delete` | c1 - Sensitive data | Can't remove a location a policy depends on |

Not protected: the Conditional Access **policy plans** permissions (a preview feature not in use) and the cross-tenant access settings (covered with guests in Phase 5).

**Result:** editing a named location showed the banner *"Editing is protected by an additional access requirement. Click the banner to reauthenticate."* After a passkey sign-in the edit went through, and that sign-in shows **CA013 = Success** on its Conditional Access tab.

**Why `namedLocations/create` matters:** a test location I created as **trusted** was instantly listed against **CA008**, because CA008 excludes *all trusted locations*. No one edited CA008. An attacker able to create a trusted location could skip it the same way.

## 5. Continuous access evaluation
1. Chloe signed in to Outlook on the web.
2. As admin: **Users → Chloe → Revoke sessions**.
3. Outlook forced her back to the sign-in page after **3 minutes**.

Without CAE, an access token stays valid for up to about an hour after an account is disabled or its sessions are revoked. With CAE, Exchange Online listens for these events and ends access within minutes, which is what you need for a compromised account or a leaver.

## 6. App-enforced restrictions
Two pieces work together:

| Piece | Where | Job |
| --- | --- | --- |
| "Allow limited, web-only access" | SharePoint admin center | SharePoint removes download, print and sync |
| Session: **Use app enforced restrictions** | CA policy (browser) | Tells SharePoint the device is unmanaged |
| Block access from apps on unmanaged devices | CA policy (desktop and mobile apps) | Stops the sync client and desktop apps from bypassing it |

The SharePoint admin center creates both CA policies for **all users, switched On**. I scoped them straight away to one test user. On her unmanaged device, OneDrive opened the file in the browser with a banner, and **Download was not available**.

## Troubleshooting I hit
- **Wrong template first:** my first template policy actually came from "Require MFA for admins" (16 admin roles, all resources) although I'd named it for Azure management. Recreated it from the right template. Lesson: a policy's name must match what it does.
- **No step-up prompt at first:** Microsoft's guide lists two causes: the user isn't in the c1 policy, or they already satisfied it in the same session. What If (user + authentication context c1) showed CA013 applied, ruling out the first. My admin sign-in already uses a passkey (CA003), so the step-up was satisfied silently. Adding **sign-in frequency: every time** to CA013 forces a fresh passkey for each protected change.
- **The step-up is a banner, not a pop-up:** in the Entra admin center the fields stay locked until you click the banner at the top of the page.
- **Trusted named location couldn't be deleted:** a location that's marked trusted or used by a policy can't be deleted. Unticked *trusted* first, then deleted it.
- **SharePoint admin center returned 403 Forbidden:** it tries to create CA policies on my behalf, but `conditionalAccessPolicies/create` now requires the c1 step-up, which that tool can't perform. Microsoft documents this: some tools fail on protected actions. I removed the `create` protection temporarily, saved the SharePoint setting, then **added the protection back**.
- **CAE in the sign-in logs:** the browser Outlook tokens showed "Continuous access evaluation: No", so I proved CAE with the revoke test instead.

## Clean-up
- Deleted the template policy and the test named location.
- Set SharePoint **Unmanaged devices** back to full access and deleted the two SharePoint CA policies; this will be rebuilt with compliant-device exclusions in Phase 11.
- CA012 left in **Report-only**; CA013 and the 6 protected actions left **On**.

## Evidence
![Template policy review](screenshot/template-policy.png)
![CA012 session controls](screenshot/session-policy.png)
![Authentication context c1](screenshot/auth-context.png)
![CA013 – authentication context policy](screenshot/auth-context-policy.png)
![What If – CA013 applies to c1](screenshot/whatif-c1.png)
![Protected actions tied to c1](screenshot/protected-actions.png)
![New trusted location picked up by CA008](screenshot/trusted-location-autoapplied.png)
![Step-up banner on a protected action](screenshot/protected-action-prompt.png)
![Sign-in log – CA013 Success](screenshot/protected-action-ca013.png)
![CAE – signed out 3 minutes after revoke](screenshot/cae-kicked-out.png)
![SharePoint 403 caused by protected actions](screenshot/sharepoint-403-protected-action.png)
![App-enforced restrictions policy](screenshot/app-enforced-policy.png)
![Browser-only access, no download](screenshot/app-enforced-restricted.png)

## Outcome
Extended the Conditional Access baseline with session limits for unmanaged devices, a phishing-resistant step-up for sensitive actions, protected actions that stop a stolen admin session from changing CA policies or trusted locations, continuous access evaluation that cut a revoked user off in 3 minutes, and browser-only file access on unmanaged devices. I also hit and solved real-world problems along the way: a silent step-up, a tool that can't handle protected actions, and a trusted location that changed a policy without anyone editing it.
