# Lab 0.3 – Build the Windows 11 test laptop (Proxmox VM)

## Scenario
Smakonnect needs a test laptop to try enrollment, Autopilot, compliance and app deployment before rolling anything out to staff.

## Why it matters
Changes are tested on a test device first, never on a real user's laptop. A snapshot lets me reset the device to "brand new" in seconds and repeat tests.

## Build
| Setting | Value | Why |
| --- | --- | --- |
| Host | Proxmox VE home lab | Snapshots, always on |
| VM name | SMK-W11-01 | Follows naming standard |
| OS | Windows 11 Pro | Home can't join Entra ID or Intune |
| Firmware | OVMF (UEFI) + Secure Boot keys | Required by Windows 11 |
| TPM | v2.0 | Required for BitLocker, Windows Hello, Autopilot |
| CPU / RAM / Disk | 2 cores / 4 GB / 64 GB | Enough for Windows 11 + Microsoft 365 Apps |
| Network | Intel E1000 | Built-in Windows driver, no extra install |
| SMBIOS serial | SMK-W11-0001 | Autopilot uses the serial to identify the device |

1. Created the VM with the settings above.
2. Installed Windows 11 Pro ("I don't have a product key").
3. Stopped at the first setup screen ("Is this the right country or region?").
4. Shut down and took a snapshot called **Clean-OOBE**.

## Evidence
![Proxmox VM hardware](screenshot/proxmox-hardware.png)
![Clean-OOBE snapshot](screenshot/proxmox-snapshot.png)

## Troubleshooting I hit
- The first disk was 32 GB, which is too small for Windows 11 with updates and apps. I resized it to 64 GB.
- I chose Windows 11 Pro instead of the 90-day Enterprise evaluation, because the evaluation would expire before the Intune phase.

## Outcome
A Windows 11 Pro test device with UEFI, Secure Boot and TPM 2.0 is ready, with a clean snapshot so enrollment and Autopilot tests can be repeated safely.
