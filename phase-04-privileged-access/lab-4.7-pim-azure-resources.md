# Lab 4.7 – PIM for Azure resources (design)

> **Status: designed, not deployed.** This tenant has no Azure subscription linked to it, so there are no Azure resources to protect. Rather than start a paid trial only for this lab, I documented how I would configure it. The PIM flow (eligible, activate, reason, time limit, audit) is the same one I built and tested hands-on in Labs 4.2, 4.3 and 4.4.

## Scenario
Smakonnect's IT team needs **Contributor** rights on Azure resources, but only during maintenance windows. Nobody should hold standing rights that let them create, change or delete servers, storage or networks.

## Two separate role systems
| | Microsoft Entra roles (Labs 4.2–4.5) | Azure roles (Azure RBAC) |
|---|---|---|
| Controls | Users, groups, apps, tenant settings | VMs, storage, networks, databases, subscriptions |
| Examples | Global Administrator, User Administrator, Helpdesk Administrator | **Owner**, **Contributor**, **Reader**, User Access Administrator |
| Scope levels | Tenant or administrative unit | Management group → subscription → resource group → resource |
| Where PIM manages it | PIM → Microsoft Entra roles | PIM → **Azure resources** |

Being a Global Administrator gives **no** rights over Azure resources by default. A Global Admin can grant themselves access with **"Access management for Azure resources"** (it makes them User Access Administrator at the root), which is why that switch should stay off and be monitored.

## Scope matters: assign as low as possible
Azure role assignments **inherit downwards**. Contributor on a subscription means Contributor on every resource group and resource in it.

```
Management group
└── Subscription            ← Contributor here = everything below
    └── rg-smakonnect-lab   ← Contributor here = only this group  ✅
        └── VM, storage, network...
```

Least privilege means assigning at the **resource group**, not the subscription, unless the job really needs more.

## The design
| Setting | Value | Why |
|---|---|---|
| Resource | Resource group `rg-smakonnect-lab` | Lowest scope that covers the maintenance work |
| Role | **Contributor** | Can manage resources, but can't grant access to others (unlike Owner) |
| Who | IT staff (e.g. through a group) | Not individuals one by one |
| Assignment type | **Eligible** | No standing rights |
| Activation maximum duration | 2 hours | One maintenance window |
| Require justification | Yes | Every activation records why |
| Require approval | Yes, by a second IT admin | Changing production infrastructure is higher risk than resetting a password |
| Allow permanent active assignment | No | Closes the back door, as in Lab 4.2 |
| Owner role | Eligible only, approval required, very few people | Owner can grant access to others |

## How it would be configured
1. **PIM → Azure resources → Discover resources**: select the subscription and **Manage resource** (Azure resources still need to be brought under PIM explicitly).
2. Open `rg-smakonnect-lab` → **Roles → Contributor → Settings**: set the activation rules above.
3. **Add assignments**: Contributor, IT group, **Eligible**.
4. **Test:** an IT user activates Contributor in **My Access → Roles → Azure roles**, with a reason. After approval, the role appears under the resource group's **Access control (IAM) → Role assignments**, with an end time.
5. **Audit:** PIM → Azure resources → the resource group → **Resource audit** shows the activation, the approver and the reason.

## What carries over from my hands-on labs
| Concept | Proven in |
|---|---|
| Eligible vs active, activation with a reason and a time limit | Lab 4.2 (Entra roles), Lab 4.3 (groups) |
| Blocking permanent active assignments | Lab 4.2 |
| Audit trail of activations | Lab 4.2 |
| Assigning at the smallest scope | Lab 4.4 (administrative units) |
| Approval as an extra control on higher-risk roles | Designed here and for Global Admin; not used in the lab because there was only one approver |

## Outcome
- Documented how PIM protects **Azure resources**, separately from Entra roles.
- Designed a least-privilege setup: **eligible Contributor on one resource group**, 2-hour activation, justification and approval.
- Noted why Owner and the Global Admin "Access management for Azure resources" switch need extra care.
