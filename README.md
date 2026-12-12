# 🔑 Modernizing to PaaS and Securing Secrets on Azure

**Azure SQL Database · Azure Key Vault · Managed Identity · Azure RBAC · Azure Monitor**

### 🎥 Watch me build this lab!
👉 [Watch the video walkthrough on Loom]([PASTE-LOOM-LINK-HERE](https://www.loom.com/share/6bd74694a70e4bd9abf3ba2a2a575464))

| | |
|---|---|
| **Cloud** | Microsoft Azure |
| **Services** | Azure SQL Database, Azure Key Vault, Virtual Machines, Azure Monitor |
| **Security** | Managed Identity, Azure RBAC, least-privilege role assignments |
| **Author** | Fanta Amouzougan |

---

## Overview

I modernized an application's data tier by replacing a self-managed database server (a virtual machine) with **Azure SQL Database**, a fully managed Platform as a Service (PaaS) database. I then secured the database password in **Azure Key Vault** and gave the web server a **Managed Identity**, so it can retrieve that password without any credential being stored in code or on the server.

| | Before | After |
|---|---|---|
| Database | Database software on a VM I had to patch, back up, and keep running | Azure SQL Database: Microsoft handles patching, backups, and availability |
| Database password | Would live in a config file or in code on the web server | Stored once in Key Vault, retrieved at runtime |
| Web server authentication | Would need its own stored credential | Managed Identity: Azure handles the credential behind the scenes |

**Skills demonstrated**

- Migrating a workload from IaaS to PaaS and decommissioning the old infrastructure
- Deploying and configuring Azure SQL Database (server, database, networking, pricing tier)
- Storing secrets in Azure Key Vault
- Enabling a system-assigned Managed Identity on a virtual machine
- Granting least-privilege access with Azure RBAC role assignments
- Verifying a resource with Azure Monitor metrics

---

## 🏗️ Architecture

![Architecture diagram](architecture.svg)

**How the web server gets to the database**

1. The web server proves who it is using its **Managed Identity**. No password is involved in this step.
2. Its RBAC role lets it **read the database password** from Key Vault, and nothing more.
3. It uses that password to **connect to Azure SQL Database**.

At no point is the password written into code, a config file, or the server's disk.

---

## Prerequisites

- Active Azure subscription
- An existing Linux web server VM (`vm-web-01`) to receive the Managed Identity
- Permission to create role assignments on resources in the subscription

---

## Resource Configuration

| Resource | Name | Configuration |
|---|---|---|
| Resource group | `rg-lab03-[yourname]` | East US |
| SQL logical server | `sql-server-[yourname]` | SQL authentication · admin `sqladmin` |
| SQL database | `sqldb-app` | Basic tier (DTU-based) · locally-redundant backups |
| Key Vault | `kv-lab03-[yourname]` | Standard tier · Azure RBAC permission model |
| Secret | `SqlAdminPassword` | The SQL admin password |
| Web server | `vm-web-01` | Existing VM · system-assigned Managed Identity |

SQL server and Key Vault names must be **globally unique**, because each one becomes a public hostname (for example, `sql-server-[yourname].database.windows.net`).

---

## 🚀 Build Steps

### 1. Decommission the database VM

In a real migration, data is moved to the new platform and verified before the old server is shut down. This step represents that final decommission.

Deleted the database VM along with the resources tied to it:

| Resource | Why it must be deleted too |
|---|---|
| `vm-db-01` | The virtual machine itself |
| OS disk (`vm-db-01_OsDisk_...`) | Disks keep billing even when the VM is stopped |
| Network interface (`vm-db-01-nic`) | Left behind otherwise as an orphaned resource |

The web server and its networking were left in place.

### 2. Deploy Azure SQL Database

In Azure, a **SQL logical server** is a management container (admin login, firewall rules, region), and the **SQL database** lives inside it. Both were created in one wizard.

| Setting | Value | Reason |
|---|---|---|
| Free offer | Removed | The free offer hides the DTU-based Basic tier |
| Database name | `sqldb-app` | Databases can't be renamed after creation |
| Server | New → `sql-server-[yourname]` | |
| Authentication | SQL authentication | Username and password login |
| Workload environment | Development | Production defaults to a far more expensive tier |
| Compute + storage | DTU-based → **Basic** (5 DTUs) | Lowest-cost tier, about $5/month |
| Backup storage redundancy | Locally-redundant (LRS) | Lowest cost; production would use zone- or geo-redundant |
| Connectivity | Public endpoint | Reachable for management and by Azure services |
| Allow Azure services to access server | Yes | Lets the web server connect |
| Add current client IP | Yes | Lets me manage the database from my machine |
| Minimum TLS version | 1.2 | Encrypted connections only |
| Microsoft Defender for SQL | Not now | Paid add-on |

**Checkpoint:** the database Overview shows `sqldb-app` with status **Online**.

### 3. Deploy Azure Key Vault

| Setting | Value | Reason |
|---|---|---|
| Name | `kv-lab03-[yourname]` | |
| Region | East US | Same region as the other resources |
| Pricing tier | Standard | Covers secrets, keys, and certificates; Premium adds hardware security modules |
| Soft-delete | Enabled (enforced by Azure) | Deleted vaults can be recovered for 90 days |
| Purge protection | Disabled | Allows the vault to be fully deleted during cleanup |
| Permission model | Azure role-based access control (RBAC) | Microsoft's recommended model, consistent across Azure |
| Network access | Public access, all networks | Access is still controlled by RBAC |

With RBAC, **nobody has access to the vault's contents by default, including its creator.** I assigned myself the **Key Vault Administrator** role (Access control (IAM) → Add role assignment) before adding any secrets.

### 4. Store the database password as a secret

Key Vault → Objects → **Secrets** → **Generate/Import**:

| Field | Value |
|---|---|
| Upload options | Manual |
| Name | `SqlAdminPassword` |
| Secret value | The SQL admin password |
| Enabled | Yes |

**Checkpoint:** `SqlAdminPassword` appears with status **Enabled**. Key Vault shows its metadata but hides the value itself.

### 5. Enable Managed Identity and grant access

**Part A: turn on the identity**
`vm-web-01` → Security → **Identity** → System assigned → Status **On** → Save.

Azure registers the VM in Microsoft Entra ID and shows an **Object (principal) ID**, confirming the identity exists. A system-assigned identity is tied to this one VM and is deleted automatically with it.

**Part B: give it permission to read secrets**
Key Vault → **Access control (IAM)** → Add role assignment:

| Field | Value |
|---|---|
| Role | Key Vault Secrets User |
| Assign access to | Managed identity |
| Member | `vm-web-01` (Virtual machine) |

A role assignment connects three things: **who** (the VM's identity), **what** (the role), and **where** (this Key Vault).

| Identity | Role | What it can do |
|---|---|---|
| Me (administrator) | Key Vault Administrator | Create, read, update, and delete secrets |
| Web server | Key Vault Secrets User | Read secret values only |

Each identity gets only the access it needs. That is the **principle of least privilege**.

**Checkpoint:** the Role assignments tab lists `vm-web-01` with **Key Vault Secrets User**.

### 6. Validate with Azure Monitor

`sqldb-app` → Monitoring → **Metrics**:

| Field | Value |
|---|---|
| Metric | DTU percentage |
| Aggregation | Max |

A chart line appears, confirming the database is live and being monitored. **DTU (Database Transaction Unit)** blends CPU, memory, and disk I/O into one number: near 0% means idle, and a sustained 80% or more is a signal to scale up.

---

## Troubleshooting

| Issue | Resolution |
|---|---|
| Only the serverless tier appears, no DTU option | The free offer is still applied. Remove it at the top of the Basics tab, then reopen Configure database. |
| SQL server name already taken | Names are global across Azure. Add a unique suffix. |
| Database created with the wrong name | Databases can't be renamed. Delete it and recreate it on the existing server. |
| "Operation not allowed by RBAC" on the Secrets page | Assign yourself Key Vault Administrator, wait 1 to 2 minutes, and refresh. |
| `vm-web-01` missing when assigning the role | Confirm the Object ID exists on the VM's Identity page, wait 60 seconds, and retry. |
| Metrics chart is empty | New databases can take a few minutes to report metrics. Wait and refresh. |

---

## 🛡️ Production Hardening

| Area | Current configuration | Production configuration |
|---|---|---|
| Database authentication | SQL username and password | **Microsoft Entra authentication**, so the web server's Managed Identity logs into the database directly and no password exists at all |
| Database network access | Public endpoint, "Allow Azure services" on | **Private endpoint**. "Allow Azure services" permits traffic from any Azure customer's resources, not only mine. |
| Key Vault network access | All networks | Selected networks or a **private endpoint** |
| Key Vault recovery | Purge protection off | **Purge protection on**, so a deleted vault can't be permanently destroyed early |
| Secret lifecycle | No expiration | Expiration dates and scheduled **rotation** |
| Threat detection | Defender for SQL off | **Microsoft Defender for SQL** enabled |
| Monitoring | Viewed metrics manually | **Alerts** on DTU percentage before the database becomes a bottleneck |

---

## Key Concepts

| Concept | Meaning |
|---|---|
| **IaaS vs. PaaS** | IaaS: I manage the VM and everything on it. PaaS: I use the service, and the provider manages the server underneath. |
| **Refactor** | Improving how something is built without changing what it does |
| **Azure SQL Database** | A fully managed relational database based on SQL Server |
| **SQL logical server** | The container that holds a database's admin login, firewall rules, and region |
| **Azure Key Vault** | A secure store for secrets, keys, and certificates |
| **Secret** | A sensitive value, like a password or API key, stored in Key Vault |
| **Managed Identity** | An identity Azure assigns to a resource so it can authenticate without a stored password |
| **Azure RBAC** | Permissions granted by assigning a role to an identity at a specific scope |
| **Least privilege** | Granting only the minimum access needed for a task |
| **DTU** | Database Transaction Unit: a bundled measure of CPU, memory, and I/O |
| **Observability** | Using metrics, logs, and traces to understand whether a system is healthy |

---

## Cleanup

1. Search **Resource groups** → `rg-lab03-[yourname]` → **Delete resource group**.
2. Type the resource group name to confirm.
3. Check **Cost Management + Billing** the next day to confirm charges have stopped.

Deleting the resource group removes the SQL server, the database, and the Key Vault in one action. Because soft-delete is enforced, the vault remains recoverable for 90 days. To free its name immediately, go to **Key vaults** → **Manage deleted vaults** → **Purge**.

---

## 👩🏾‍💻 Author

**Fanta Amouzougan**

- GitHub: [github.com/Fantabeser](https://github.com/Fantabeser)
- LinkedIn: [linkedin.com/in/fanta-amouzougan-bb5b78252](https://www.linkedin.com/in/fanta-amouzougan-bb5b78252)

---

## References

- [What is Azure SQL Database?](https://learn.microsoft.com/azure/azure-sql/database/sql-database-paas-overview)
- [DTU-based purchasing model](https://learn.microsoft.com/azure/azure-sql/database/service-tiers-dtu)
- [About Azure Key Vault](https://learn.microsoft.com/azure/key-vault/general/overview)
- [Azure RBAC for Key Vault](https://learn.microsoft.com/azure/key-vault/general/rbac-guide)
- [What are managed identities for Azure resources?](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview)
- [Azure Monitor metrics overview](https://learn.microsoft.com/azure/azure-monitor/essentials/data-platform-metrics)
