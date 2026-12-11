# Lab 1.8 – Device settings and license reporting

## Scenario
Before rolling out Intune, IT reviewed who can join devices to Microsoft Entra ID and how many licenses are in use.

## Why it matters
Device settings decide who can connect laptops to the company and whether those users become local administrators. Local admin rights are a common way for malware to take over a device. License reports show whether the company is paying for licenses nobody uses.

## Device settings
| Setting | Value | Reason |
| --- | --- | --- |
| Users may join devices to Microsoft Entra | All | Needed for Windows Autopilot; Intune enrollment restrictions will control which devices are allowed |
| Maximum number of devices per user | 5 | Limits how many devices one account can register |
| Require MFA to register or join devices | No | Will be enforced with a Conditional Access policy instead (Microsoft's recommended approach) |
| Registering user added as local administrator | None | Staff get standard user accounts on company laptops |

## License report
Exported the license summary from the Microsoft 365 admin center (Billing > Licenses > Export to CSV).

| Product | Total | Assigned | Available |
| --- | --- | --- | --- |
| Microsoft 365 E5 Developer | 25 | 22 | 3 |

- 20 staff are licensed through the LIC-M365-E5 group; leavers release their license automatically (Lab 1.4).
- 3 spare licenses are available for new joiners.
- The exported CSV is kept locally and is not stored in Git.

## Evidence
![Device settings before](screenshot/device-settings-before.png)
![Device settings after](screenshot/device-settings-after.png)
![License report](screenshot/license-report.png)

## Outcome
Device join is ready for Autopilot without giving staff local admin rights, and license usage is reported and under control.
