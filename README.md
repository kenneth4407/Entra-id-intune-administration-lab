# Microsoft Entra ID + Intune Administration Lab

Hands-on identity and device administration project for **Smakonnect Tech Innovation**, a fictional 60-person tech company. I am the company's new Identity & Endpoint Administrator.

This project also covers every skill in the **SC-300: Microsoft Identity and Access Administrator** exam.

## The company

| Department | Staff | Devices |
| --- | --- | --- |
| Executives | 4 | Company laptops + personal phones |
| Finance | 8 | Company laptops |
| Sales | 15 | Laptops + personal phones (BYOD) |
| Field Operations | 25 | Shared PCs + rugged Android tablets |
| IT | 3 | Admin laptops |
| Contractors & partners | 5 guests | Their own devices |

## What I am building

- **Part A – Identity (Microsoft Entra ID, SC-300):** users and groups, MFA and passkeys, Conditional Access, PIM, access reviews, app SSO, guests, hybrid identity, Global Secure Access, monitoring
- **Part B – Devices (Microsoft Intune):** Autopilot, compliance, configuration, app deployment, BYOD app protection
- **Part C – Operations:** PowerShell + Microsoft Graph automation, helpdesk tickets

## Labs

| Phase | Topic | Status |
| --- | --- | --- |
| 0 | Setup: [tenant baseline & branding](phase-00-setup/lab-0.1-tenant-baseline.md) · [naming standards](docs/naming-standards.md) · [test laptop VM](phase-00-setup/lab-0.3-test-laptop-vm.md) | Done |
| 1 | Identity foundation: [bulk onboarding](phase-01-identity/lab-1.1-bulk-user-onboarding.md) · [dynamic groups](phase-01-identity/lab-1.2-dynamic-groups.md) · [group licensing](phase-01-identity/lab-1.3-group-based-licensing.md) · [joiner/mover/leaver](phase-01-identity/lab-1.4-joiner-mover-leaver.md) · [hardening](phase-01-identity/lab-1.5-harden-default-settings.md) · [custom domain](phase-01-identity/lab-1.6-custom-domain.md) · [custom attributes](phase-01-identity/lab-1.7-custom-security-attributes.md) . [devices & licenses](phase-01-identity/lab-1.8-device-settings-license-report.md)| Done |
| 2 | Secure sign-in: [break-glass](phase-02-auth/lab-2.1-break-glass-accounts.md) · [auth methods](phase-02-auth/lab-2.2-authentication-methods.md) · [SSPR](phase-02-auth/lab-2.3-self-service-password-reset.md) · [banned passwords](phase-02-auth/lab-2.4-banned-passwords.md) · [admin auth strength](phase-02-auth/lab-2.5-admin-authentication-strength.md) · [MFA settings](phase-02-auth/lab-2.6-tenant-mfa-settings.md) · [CBA design](phase-02-auth/lab-2.7-certificate-based-authentication.md) · [stolen device + runbook](phase-02-auth/lab-2.8-stolen-device-response.md) | Done |
| 3 | Conditional Access + ID Protection: [CA baseline, testing & rollout](phase-03-conditional-access/lab-3.1-conditional-access-baseline.md) · [risky sign-in with Tor](phase-03-conditional-access/lab-3.3-risky-signin-tor.md) · [lockout troubleshooting](phase-03-conditional-access/lab-3.4-troubleshoot-ca-lockout.md) · [advanced CA](phase-03-conditional-access/lab-3.5-advanced-conditional-access.md) · [MFA registration & workload identities](phase-03-conditional-access/lab-3.6-mfa-registration-workload-identities.md) | Done |
| 4 | Privileged access (PIM): [admin audit](phase-04-privileged-access/lab-4.1-admin-rights-audit.md) · [PIM for roles](phase-04-privileged-access/lab-4.2-pim-entra-roles.md) · [PIM for groups](phase-04-privileged-access/lab-4.3-pim-for-groups.md) · [admin units](phase-04-privileged-access/lab-4.4-administrative-units.md) · [custom role](phase-04-privileged-access/lab-4.5-custom-role.md) · [access reviews](phase-04-privileged-access/lab-4.6-access-reviews.md) · [PIM for Azure (design)](phase-04-privileged-access/lab-4.7-pim-azure-resources.md) · [PIM alerts](phase-04-privileged-access/lab-4.8-pim-alerts.md) | Done |
| 5 | Apps, workload identities, guests | Not started |
| 6 | Hybrid identity | Not started |
| 7 | Global Secure Access + Defender for Cloud Apps | Not started |
| 8 | Monitoring + SC-300 exam | Not started |
| 9 | Intune foundation | Not started |
| 10 | Apps and BYOD | Not started |
| 11 | Zero Trust + device operations | Not started |
| 12 | Automation | Not started |
| 13 | Helpdesk tickets | Not started |

## Certifications

- SC-300 (in progress)
- AZ-104 (studied)
