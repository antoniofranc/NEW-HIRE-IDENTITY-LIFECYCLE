 📑 Microsoft Entra ID IAM Lab: Enterprise-Grade Lifecycle Workflows
 
## 🚀 Day 1: New Hire Workflow — Directory Foundation & Identity Provisioning
 
---
 
## Table of Contents
 
1. [Objective & Architecture Overview](#-objective--architecture-overview)
2. [Prerequisites & Lab Environment Spec](#️-prerequisites--lab-environment-spec)
3. [Part 1 — Provisioning the Management Persona (Terry.Manager)](#-part-1--provisioning-the-management-persona-terrymanager)
4. [Part 2 — Provisioning the Administrative Persona (HR-Admin)](#-part-2--provisioning-the-administrative-persona-hr-admin)
5. [Architectural Deep Dive & Security Analysis](#-architectural-deep-dive--security-analysis)
---
 
## 🎯 Objective & Architecture Overview
 
This lab demonstrates the design and execution of an automated enterprise joiner workflow using **Microsoft Entra ID**. Day 1 focuses on establishing the secure directory foundation by provisioning isolated identities following **Zero Trust security principles**.
 
```
[Identity Governance Context]
   ├── Terry.Manager  (Standard Persona: No Elevated Privileges)
   └── HR-Admin       (Privileged Persona: Active User Administrator Role)
```
 <img width="672" height="740" alt="image" src="https://github.com/user-attachments/assets/41569294-b473-4a9e-ad52-6d15dbafd0fc" />

---
 
## 🛠️ Prerequisites & Lab Environment Spec
 
To replicate this setup, the following cloud licensing and environment baselines are required:
 
| Requirement | Detail |
|---|---|
| **Directory Tenant** | Dedicated Microsoft Entra ID developer or lab tenant |
| **Licensing Tier** | Entra ID Governance / P2 *(mandated for Entitlement Management, Access Packages, and PIM)* |
| **Productivity Baseline** | Microsoft 365 E3 or E5 equivalent assigned to the tenant pool |
 
---
 
## 👤 Part 1 — Provisioning the Management Persona (Terry.Manager)
 
This identity represents the **line-of-business manager**. In a production environment, this account acts as an access and workflow approver but holds **no global administrative privileges**.
 
1. Navigate to the **Microsoft Entra admin center → Identity → Users → All users**.
2. Select **New user → Create new user**.
3. Configure the identity profile with these exact parameters:
   | Field | Value |
   |---|---|
   | User Principal Name (UPN) | `Terry.Manager@<your-tenant>.onmicrosoft.com` |
   | Display Name | `Terry Manager` |
   | Password | Auto-generate *(storage optional — this persona acts as a workflow endpoint)* |
   | Usage Location | United States *(mandatory: required for licensing assignment policy evaluation)* |
4. Click **Create** to commit the object to the directory schema.
---
 
## 🔑 Part 2 — Provisioning the Administrative Persona (HR-Admin)
 
This identity represents the **HR Specialist** tasked with provisioning downstream cloud identities. It requires elevated directory capabilities.
 
### Step 1 — Object Creation
 
1. Click **New user → Create new user**.
2. Configure the administrative identity profile:
   | Field | Value |
   |---|---|
   | User Principal Name (UPN) | `HR-Admin@<your-tenant>.onmicrosoft.com` |
   | Display Name | `HR Admin` |
   | Password | Auto-generate — **securely cache this temporary credential** *(required for HR-driven workflow testing phases)* |
   | Usage Location | United States |
3. Click **Create**.
### Step 2 — Role Assignment
 
1. Search for `HR Admin` within the **All users** blade and select the user object.
2. In the left navigation pane under **Manage**, select **Assigned roles**.
3. Click **+ Add assignments**.
4. In the role catalog search bar, locate and check **User Administrator**.
5. Click **Add**.
6. Set the **Assignment Type** to `Active`.
---
 
## 🧠 Architectural Deep Dive & Security Analysis
 
### 🛡️ Architectural Isolation: The Principle of Least Privilege (PoLP)
 
This lab specifically isolates `HR-Admin` from `Terry.Manager` to mirror enterprise Zero Trust strategies:
 
- **Blast Radius Reduction** — The User Administrator role possesses high-severity directory privileges, including user creation, modification, and basic password resets. If an administrator uses this account for daily operations (like checking email or browsing), an endpoint compromise could expose the entire directory.
- **Separation of Duties (SoD)** — By separating administrative power from operational management (`Terry.Manager`), we ensure that privileged credentials are only leveraged when executing explicit directory changes.
---
 
### ⚙️ Assignment Type Analysis: Active vs. Eligible
 
During the role assignment phase, the assignment was designated as **Active**. Understanding this mechanism is critical for production engineering:
 
| Assignment Type | Operational Behavior | Security Implication | Best Use Case |
|---|---|---|---|
| **Active** | Permissions are permanently injected into the user's OAuth access token. No activation required upon login. | Higher risk profile — the privilege is always "hot" and vulnerable to immediate abuse if compromised. | Core lab foundations, service accounts, or break-glass accounts. |
| **Eligible** | The user has the right to claim the role. They must log into Entra PIM to request activation. | Zero Trust compliant. Supports Just-In-Time (JIT) access, forcing MFA, business justification, and optional peer approval. | Production administrative personnel and daily engineering workflows. |
 
> **Architectural Decision Note:** For Day 1 of this lab, an **Active** assignment is selected to bypass PIM escalation steps, allowing rapid establishment of bootstrapping directory workflows without getting stuck in activation loops. In production, **Eligible** is the recommended posture for all privileged roles.
 
---
 
*Microsoft Entra ID IAM Lab — Day 1 Portfolio Artifact*
