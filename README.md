# Azure Key Vault RBAC Security Audit & Least-Privilege Redesign

> **Course:** INT328 — Network Virtualization and Cloud Security (CA-3)  
> **Author:** Aryan Raj | **GitHub:** [@AryanRaj108](https://github.com/AryanRaj108)

---

## Problem Statement

A security audit of an Azure Key Vault (`panal`) identified two critical access-control misconfigurations:
1. **Over-Privileged Intern:** An intern is able to read and delete every secret in the vault.
2. **Blocked Subscription Owner:** The subscription Owner receives a **`403 Forbidden`** error when attempting to create a new secret.

### Objectives
* Analyze the root cause of both issues using Azure's **Control Plane vs. Data Plane** architecture and **Azure RBAC**.
* Differentiate between **Key Vault Secrets Officer**, **Key Vault Secrets User**, and **Key Vault Reader**.
* Redesign the access model using the **Principle of Least Privilege (PoLP)**.
* Implement and verify the configuration via the **Azure Portal**, **Azure CLI**, and an **application user account**.

---

## Root Cause Analysis: Control Plane vs. Data Plane

Azure Key Vault strictly separates management operations from secret operations:

| Plane | Scope of Operations | Governed By | Why the Issue Occurred |
| :--- | :--- | :--- | :--- |
| **Control Plane** | Creating/deleting the Key Vault itself, viewing vault properties, managing tags, and configuring access settings (`Microsoft.KeyVault/vaults/*`). | Standard Azure RBAC roles (`Owner`, `Contributor`, `Reader`, `Key Vault Reader`). | The **Subscription Owner** has full control-plane privileges by default, allowing them to deploy and manage the vault resource, **not** the secrets inside it. |
| **Data Plane** | Reading, creating, updating, or deleting secrets, keys, and certificates (`Microsoft.KeyVault/vaults/secrets/*`). | Azure RBAC Data Actions (`Key Vault Secrets Officer`, `Key Vault Secrets User`). | Because RBAC data-plane permissions are **not** inherited from the control-plane `Owner` role, the Owner gets a `403 Forbidden` error until explicitly assigned a data-plane role. Conversely, the intern was mistakenly assigned a broad data-plane role (such as `Key Vault Administrator` or `Key Vault Secrets Officer`). |

---

## Azure Key Vault Built-In RBAC Role Comparison

| Role Name | Plane | Permissions | Intended Persona |
| :--- | :--- | :--- | :--- |
| **Key Vault Reader** | Control Plane | Read vault metadata and properties only. Cannot read, create, or delete secret values. | Auditors, junior staff, or interns requiring visibility without secret exposure. |
| **Key Vault Secrets User** | Data Plane | Read secret contents (`get`, `list`). Cannot create, update, or delete secrets. | Applications, VMs, or services consuming runtime secrets via Managed Identity. |
| **Key Vault Secrets Officer** | Data Plane | Full secret lifecycle management (`get`, `list`, `set`, `delete`, `recover`, `backup`, `restore`). | Security administrators or DevOps engineers managing secrets. |

---

## Least-Privilege Access Redesign

To remediate the audit findings, access is redesigned at the **Key Vault resource scope** (`/subscriptions/<SUB_ID>/resourceGroups/KeyVault_RG/providers/Microsoft.KeyVault/vaults/panal`):

1. **Intern Account:** Revoke over-privileged data-plane access and assign **`Key Vault Reader`** (Control Plane only) so they can inspect vault metadata without reading or deleting secrets.
2. **Subscription Owner / Admin:** Explicitly assign **`Key Vault Secrets Officer`** at the Key Vault scope to resolve the `403 Forbidden` error and enable secret creation (`DataBasePassword`).
3. **Application User / Service Account:** Assign **`Key Vault Secrets User`** so applications can fetch secret values at runtime without modification or deletion rights.

---

## Implementation & Verification Walkthrough

### 1. Azure Portal Implementation
1. **Resource Group & Vault Deployment:** Created resource group `KeyVault_RG` in `Central India` and deployed Key Vault `panal` with **Azure role-based access control (RBAC)** enabled as the permission model.
2. **Control-Plane Assignment:** Navigated to **Access control (IAM) → Add role assignment**, selected **Key Vault Reader**, and assigned it to the restricted user (`sonu`).
3. **Data-Plane Assignment:** Assigned **Key Vault Secrets Officer** to resolve the `403 Forbidden` restriction on data-plane actions.
4. **Secret Creation & Verification:** Navigated to **Objects → Secrets → + Generate/Import**, created secret `DataBasePassword`, and verified access via its Secret Identifier (`https://panal.vault.azure.net/secrets/DataBasePassword/...`).

### 2. Azure CLI Verification Commands

```bash
# 1. Assign Key Vault Reader (Control Plane) to the intern
az role assignment create \
  --role "Key Vault Reader" \
  --assignee "<intern-user-principal-name>" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/KeyVault_RG/providers/Microsoft.KeyVault/vaults/panal"

# 2. Assign Key Vault Secrets Officer (Data Plane) to the administrator
az role assignment create \
  --role "Key Vault Secrets Officer" \
  --assignee "<admin-user-principal-name>" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/KeyVault_RG/providers/Microsoft.KeyVault/vaults/panal"

# 3. Assign Key Vault Secrets User (Read-Only Data Plane) to the application account
az role assignment create \
  --role "Key Vault Secrets User" \
  --assignee "<app-user-or-service-principal-id>" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/KeyVault_RG/providers/Microsoft.KeyVault/vaults/panal"

# 4. Verify secret creation and retrieval
az keyvault secret set --vault-name "panal" --name "DataBasePassword" --value "StrongP@ssw0rd2026!"
az keyvault secret show --vault-name "panal" --name "DataBasePassword"
