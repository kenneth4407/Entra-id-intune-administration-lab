# Lab 5.1 – SAML single sign-on for the payroll app

## Scenario
Smakonnect Tech Innovation's payroll app should use company sign-in (Entra ID) instead of its own passwords. Only Finance staff who have **activated** their PIM group membership (Lab 4.3) should get in.

I used the **Microsoft Entra SAML Toolkit**, a free test app from the gallery, to stand in for the payroll app.

**SAML roles in this lab:**
- **Identity provider (IdP):** Entra ID. It signs users in and sends the app a signed SAML assertion.
- **Service provider (SP):** the SAML Toolkit, playing "Smakonnect Payroll". It trusts the assertion and lets the user in.

## Step 1 – Add the app
**Enterprise applications → New application → Microsoft Entra SAML Toolkit**, named `Smakonnect Payroll`.

The gallery showed **"Risk score: not available"**. Defender for Cloud Apps rates gallery apps from 0 to 10, and this one has no rating.

![Payroll app overview](screenshot/payroll-app-overview.png)

## Step 2 – Only assigned users get in
**Properties → Assignment required = Yes**

**Users and groups → Add → PIM-Finance-PayrollAccess**

Because the group is a PIM group, nobody is in it until they activate. So by default **nobody** can use the app.

![Group assigned to the app](screenshot/payroll-assigned-group.png)

## Step 3 – Set up SAML in Entra
**Single sign-on → SAML → Basic SAML Configuration**

| Setting | Value | What it means |
|---|---|---|
| Identifier (Entity ID) | `https://samltoolkit.azurewebsites.net` | The app's name in SAML; it must match what the app expects |
| Reply URL (ACS) | `https://samltoolkit.azurewebsites.net/SAML/Consume/26764` | Where Entra sends the signed assertion |
| Sign on URL | `https://samltoolkit.azurewebsites.net/SAML/Login/26764` | Where users start (SP-initiated sign-in) |

**Attributes & Claims:** Unique User Identifier (NameID) = `user.userprincipalname`, format **Email address**.

**SAML Certificates:** downloaded the **Certificate (Raw)** for the app (valid for 3 years).

![Basic SAML configuration](screenshot/saml-basic-config.png)

## Step 4 – Set up SAML in the app
In the toolkit (**SAML Configuration → Create**) I pasted the values from box 4 of Entra's SAML page and uploaded the certificate:

| Toolkit field | Value from Entra |
|---|---|
| Login URL / Logout URL | `https://login.microsoftonline.com/<tenant-id>/saml2` |
| Microsoft Entra Identifier | `https://sts.windows.net/<tenant-id>/` |
| Certificate | Certificate (Raw) from Step 3 |

The toolkit gave its own Login and Consume URLs with a configuration number. Those numbers went back into Entra's Reply URL and Sign on URL. The first configuration (26763) broke, so I created a new one (26764) and updated Entra to match.

![Toolkit SAML configuration](screenshot/toolkit-saml-config.png)

## Step 5 – Test: Mateo without PIM activation
Mateo signed in to the app **without** activating his PIM membership. Entra blocked him before sending anything to the app:

> **AADSTS50105**: the user is not assigned to the application.

![Mateo refused](screenshot/saml-mateo-refused.png)

## Step 6 – Test: Mateo with PIM activation
Mateo activated `PIM-Finance-PayrollAccess` in **My Access**, then signed in again.

Entra returned a **signed SAML response with status Success**. The toolkit's own page then crashed with "Object reference not set to an instance of an object". That's a bug in the test site after it receives the response, not a problem with Entra.

To prove what Entra sent, I took the SAML response and decoded it:

| Part of the response | Value |
|---|---|
| Status | `Success` |
| NameID (Email address format) | `mateo.garcia@kennethsmart.tech` |
| Destination / Recipient | `…/SAML/Consume/26764` (matches the Reply URL) |
| Audience | `https://samltoolkit.azurewebsites.net` (matches the Identifier) |
| Signature | RSA-SHA256, signed with the app's certificate |
| Valid for | About 1 hour (NotBefore / NotOnOrAfter) |
| Claims | givenname, surname, displayname, emailaddress, name, tenantid, objectidentifier, authentication methods (password + MFA) |

Decoded response (tenant ID, object ID and signature removed): [saml-mateo-response-decoded.xml](screenshot/saml-mateo-response-decoded.xml)

The app's **Sign-in logs** show the same sign-in as **Success**. The note *"MFA requirement satisfied by claim in the token"* shows my Conditional Access MFA policy applied to this app too.

![Mateo success in sign-in logs](screenshot/saml-mateo-success-log.png)

## Step 7 – Test: PIM expired
The next day Mateo's 1-hour activation had ended. He tried the app again and got **AADSTS50105** again.

His access **removed itself** when PIM expired, with no admin action.

![Access gone after PIM expired](screenshot/saml-mateo-pim-expired.png)

## Step 8 – Break it on purpose: wrong Reply URL
I changed the Reply URL in Entra to `…/SAML/Consume/99999`, activated Mateo again and signed in:

> **AADSTS50011**: the reply URL in the request does not match the reply URLs configured for the application.

The app asked for the response to go to `/26764`, but Entra only trusted `/99999`, so it refused to send it. This stops a token going to an address the admin didn't approve. I set the Reply URL back to `/26764`.

![Reply URL mismatch](screenshot/saml-replyurl-mismatch.png)

## What I learned
- **SAML is two-sided.** Entra needs the app's Identifier and Reply URL. The app needs Entra's Login URL, Identifier and certificate. If one side is wrong, sign-in fails.
- **Entra checks in order:** first "is this user assigned?" (50105), then "is the reply address trusted?" (50011). Only then does it send the assertion.
- **PIM + app assignment = just-in-time app access.** Assigning the PIM group, not users, means access starts when someone activates and ends when it expires.
- **When the app errors, check the IdP side first.** The sign-in log and the decoded SAML response proved Entra worked, even though the test site crashed.
- **Error codes to know:** 50105 (not assigned), 50011 (Reply URL mismatch).

## Outcome
- Connected a SAML app to Entra ID with a signed assertion, Email-address NameID and a 3-year certificate.
- Limited the app to the **PIM-Finance-PayrollAccess** group with **Assignment required = Yes**: there is no standing access.
- Proved 4 results: **refused without PIM**, **signed in with PIM**, **refused again after PIM expired**, **refused on a wrong Reply URL**.
- Decoded the SAML response to check the claims, signature and audience myself.
