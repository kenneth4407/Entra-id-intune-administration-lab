# Lab 5.1b – App registration with OpenID Connect and consent control

## Scenario
Smakonnect's developers are building an internal **Staff Portal**. It should sign users in with Entra ID using **OpenID Connect (OIDC)**, the modern alternative to SAML.

Staff must not be able to approve apps by themselves (consent phishing risk). An admin decides which apps can read company data.

No code was needed: Microsoft's test site **jwt.ms** played the app and received the token.

## Step 1 – Register the app
**App registrations → New registration**

| Setting | Value |
|---|---|
| Name | `Smakonnect Staff Portal` |
| Supported account types | This organizational directory only (single tenant) |
| Redirect URI | Web – `https://jwt.ms` |

Registering creates two objects:
- The **app registration**: the blueprint (client ID, redirect URIs, permissions).
- The **enterprise app** (service principal): the app's copy in the tenant, where assignment, consent and sign-in logs live.

> The portal showed "Failed to create" but actually created the app twice. I deleted the duplicate and kept one.

![App registration overview](screenshot/appreg-overview.png)

## Step 2 – Allow only the token the app needs
**Authentication (Preview) → Settings**

| Setting | Value | Why |
|---|---|---|
| ID tokens (implicit and hybrid flows) | On | jwt.ms has no back end, so the ID token comes straight back in the address |
| Access tokens | Off | The app calls no API |
| Allow public client flows | Disabled | It's a web app; these flows (device code, ROPC) aren't needed and ROPC bypasses the normal sign-in page |

![Token settings](screenshot/appreg-idtokens-setting.png)

## Step 3 – Sign in and read the ID token
I signed in as Mateo using the authorize address:

```
https://login.microsoftonline.com/kennethsmart.tech/oauth2/v2.0/authorize
  ?client_id=<client-id>
  &response_type=id_token
  &redirect_uri=https://jwt.ms
  &scope=openid profile email
  &response_mode=fragment
  &nonce=12345
```

User consent was still allowed, so Mateo saw **Permissions requested** and accepted for himself. The screen also warned that the app is **not published by Microsoft**: the kind of prompt attackers use in consent phishing.

![User consent prompt](screenshot/appreg-consent.png)

jwt.ms was down (HTTP 403), but the address bar held `#id_token=…`, so Entra had sent the token. I decoded it myself:

| Claim | Value | Meaning |
|---|---|---|
| `aud` | Staff Portal's client ID | Who the token is for |
| `iss` | `login.microsoftonline.com/<tenant>/v2.0` | Who issued it |
| `name` / `email` | Mateo Garcia / mateo.garcia@… | Who signed in |
| `oid` | Mateo's object ID | Same value as in the Lab 5.1 SAML response: one identity, two protocols |
| `nonce` | 12345 | Echoes the request; stops replay |
| `iat` / `exp` | About 1 hour apart | Short-lived |
| `alg` | RS256 | Signed by Entra |

Decoded token (tenant ID, object ID, subject and signature removed): [appreg-idtoken-decoded.json](screenshot/appreg-idtoken-decoded.json)

## Step 4 – Turn off user consent
**Enterprise apps → Consent and permissions → User consent settings → Do not allow user consent**

![User consent off](screenshot/consent-settings-off.png)

Noah, who had never used the app, then got **Need admin approval**. There was no Accept button and no way to ask.

![Noah blocked](screenshot/consent-noah-blocked.png)

Mateo could still sign in: turning user consent off stops **new** approvals but doesn't remove ones already given.

## Step 5 – Grant admin consent
**App registrations → Staff Portal → API permissions**

Before: only the default **User.Read**, with no tenant-wide approval.

![Permissions before](screenshot/appreg-permissions-before.png)

I added the OpenID permissions (Microsoft Graph → Delegated → **openid, profile, email, offline_access**) and clicked **Grant admin consent for Smakonnect Tech Innovation**. All 5 permissions changed to **Granted**.

![Admin consent granted](screenshot/appreg-admin-consent.png)

Noah signed in again and went straight through with **no consent screen**. His ID token came back with his name, email and object ID.

All 5 permissions are **delegated** and read-only: the app acts as the signed-in user and sees only that user's basic profile.

## Step 6 – Admin consent workflow
So that blocked users can **ask** instead of hitting a dead end:

**Consent and permissions → Admin consent settings**
- Users can request admin consent: **Yes**
- Reviewer: **Oghenewaire**
- Email notifications and expiry reminders: **Yes**
- Requests expire after: **30 days**

![Workflow settings](screenshot/consent-workflow-settings.png)

To test it, I **revoked** the admin consent on API permissions. The Status column went back to empty, which is how an admin cuts off a risky app straight away.

![Consent revoked](screenshot/appreg-consent-revoked.png)

Noah now got **Approval required** with a justification box. He wrote *"Need Staff Portal for my HR tasks"* and sent the request.

![Request form](screenshot/consent-request-form.png)
![Request sent](screenshot/consent-request-sent.png)

The request appeared under **Enterprise apps → Admin consent requests → My pending**, showing who asked, why, when, and for which app.

![Pending request](screenshot/consent-request-pending.png)

Reviewer options:
- **Review permissions and consent**: approve for the whole organisation.
- **Deny**: reject this request; the user can ask again.
- **Block**: reject and block the app for the tenant.

The **Review permissions and consent** pop-up kept returning without approving, so I granted admin consent from **API permissions** instead. The result is the same.

## What I learned
- **OIDC vs SAML:** both prove who the user is. SAML sends an XML assertion to a Reply URL; OIDC sends a JSON token (JWT) to a redirect URI.
- **Permissions vs consent:** API permissions are *what* the app asks for; consent is *who approved it*. Users approve for themselves only; admins approve for everyone. Admin consent only covers permissions on the list.
- **Least privilege in app settings:** only ID tokens, no access tokens, no public client flows.
- **Turning off user consent doesn't undo old consents.** Admins also need to review existing user consents.
- **Revoking admin consent** is the quick way to cut off an app.
- **When a test site fails, check the identity side first.** The token in the address bar proved Entra worked even though jwt.ms was down.

## Outcome
- Registered an OIDC app with single-tenant access, one redirect URI, and only the token type it needs.
- Signed users in and decoded the ID token to check audience, issuer, user claims and expiry.
- Turned off user consent and showed a new user blocked until an admin approved.
- Granted, revoked and re-granted tenant-wide admin consent for 5 delegated, read-only permissions.
- Turned on the admin consent workflow so users can request apps with a justification that reviewers can approve, deny or block.
