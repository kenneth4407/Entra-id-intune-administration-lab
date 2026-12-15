# Lab 2.7 – Certificate-based authentication (design)

## Scenario
A government customer requires smart-card sign-in for the 3 Smakonnect engineers working on its contract.

## Why it matters
Many governments, banks and defence contractors already issue smart cards (X.509 certificates on a card with a PIN). Microsoft Entra certificate-based authentication (CBA) lets those certificates sign in to Microsoft 365 directly, without federation servers. It is passwordless and phishing-resistant.

## Current state (reviewed, not enabled)
- **Certificate authorities:** none uploaded. Microsoft now recommends its newer Entra Public Key Infrastructure capability.
- **CBA method:** disabled.

Default Configure settings reviewed:
| Setting | Default | Note |
| --- | --- | --- |
| CRL validation | Off | Would be required in production so revoked certificates are rejected |
| Authentication binding | Single-factor, low affinity | Can be raised to multifactor for smart cards protected by a PIN |
| Username binding | PrincipalName → UPN (low), RFC822Name → UPN (low), SKI → CertificateUserIds (high) | High-affinity bindings are harder to spoof |
| Issuer scoping policy | None | Can restrict a CA to one group of users |

## Design for the government contract
1. Upload the customer's **root and intermediate CA certificates** (Certificate authorities / Entra PKI), with CRL endpoints.
2. Turn on **Require CRL validation**.
3. Enable CBA for a group **SG-CBA-GovEngineers** (the 3 engineers) only.
4. **Authentication binding:** add a rule so certificates from this issuer count as **multifactor** (smart card + PIN).
5. **Username binding:** use a **high-affinity** binding (SKI or issuer+serial → CertificateUserIds).
6. **Issuer scoping:** allow this CA only for SG-CBA-GovEngineers.
7. Add CBA to an authentication strength and require it with Conditional Access for the customer's apps.
8. Pilot with one engineer, then roll out to all three.

## Evidence
![Certificate authorities](screenshot/cba-pki.png)
![CBA configuration](screenshot/cba-configure.png)

## Outcome
The CBA settings are understood and documented, with a step-by-step design ready if a customer requires smart-card sign-in.
