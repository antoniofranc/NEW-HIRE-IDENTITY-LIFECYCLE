# New Hire Identity Lifecycle

📄 [View Full Document on Google Docs](https://docs.google.com/document/d/1psXPjnNuLytH55CxEZ-yVPz99jjNn-KZ/edit)
 
**IAM Workflow Design & Build Documentation**  
Final IAM Project — Day 1 Portfolio Artifact
 
> Microsoft Entra ID &nbsp;|&nbsp; Identity Governance &nbsp;|&nbsp; Entitlement Management  
> May 2026
 
---
 
## Table of Contents
 
1. [Overview](#1-overview)
2. [Lifecycle Stages](#2-lifecycle-stages)
   - [Phase 1 — Pre-boarding (HR Trigger)](#21-phase-1--pre-boarding-hr-trigger)
   - [Phase 2 — Provisioning](#22-phase-2--provisioning)
   - [Phase 3 — Access Assignment](#23-phase-3--access-assignment)
   - [Phase 4 — MFA & Conditional Access](#24-phase-4--mfa--conditional-access)
   - [Phase 5 — Ongoing Governance](#25-phase-5--ongoing-governance)
   - [Phase 6 — Offboarding](#26-phase-6--offboarding)
3. [Lab Implementation Steps](#3-lab-implementation-steps)
4. [Design Decisions & Rationale](#4-design-decisions--rationale)
5. [Next Steps](#5-next-steps)
---
 
## 1. Overview
 
This document captures the design and implementation of a full new hire identity lifecycle workflow using **Microsoft Entra ID** and **Entra ID Governance**. It covers every stage from the initial HR trigger through provisioning, access assignment, ongoing governance, and eventual offboarding. It is intended as a portfolio artifact demonstrating real-world IAM lifecycle competency.
 
The workflow follows a **least-privilege model**, ensuring new hires receive only the access required for their role from day one, with automated controls enforcing MFA and Conditional Access policies on first sign-in.
 
### 1.1 Scope
 
| Area | Technology |
|---|---|
| Identity store | Microsoft Entra ID (Azure AD) |
| Access governance | Entra ID Governance — Entitlement Management |
| Authentication controls | Conditional Access + MFA |
| Privileged access | Privileged Identity Management (PIM) |
| Offboarding | Account disable, license removal, access revocation |
 
### 1.2 Key Principles
 
| Principle | Description |
|---|---|
| **Least Privilege** | Access granted only as needed, reviewed regularly |
| **Zero Trust** | Every access request verified regardless of location |
| **Automation** | Group-based licensing and access packages reduce manual steps |
| **Auditability** | All access changes logged and reviewable |
 
---
 
## 2. Lifecycle Stages
 
The new hire identity lifecycle is divided into five phases: **Pre-boarding, Provisioning, Access Assignment, Governance, and Offboarding**. Each phase and its component steps are described below.
 
### 2.1 Phase 1 — Pre-boarding (HR Trigger)
 
The lifecycle begins when HR creates a new hire record in the HR system (e.g., Workday, SAP, or directly in Entra ID). This record contains the attributes that drive automated provisioning.
 
| Attribute | Description |
|---|---|
| `displayName` | Full name as it will appear in the directory |
| `userPrincipalName` | Primary sign-in email (`firstname.lastname@domain.com`) |
| `department` | Used by dynamic group rules to assign role-based access |
| `jobTitle` | Informs access package eligibility and PIM role assignment |
| `manager` | Required for approval workflows in Entitlement Management |
| `startDate` | Used to schedule account activation and access package start time |
 
> **Lab action:** Create the user in Entra ID admin center under **Users > New user**. Set all attributes above. Note the Object ID for reference.
 
---
 
### 2.2 Phase 2 — Provisioning
 
Once the account exists, the provisioning phase assigns a license and enables the foundational Microsoft 365 services. License assignment is handled via group membership to avoid manual per-user assignment.
 
#### License Assignment via Group
 
1. Create or identify a security group (e.g., `SG-M365-E3`) with group-based licensing configured for Microsoft 365 E3 or equivalent.
2. Add the new hire account to this group.
3. Entra ID automatically assigns the license within minutes.
4. Verify under the user's **Licenses** blade that the license shows as **Active**.
> <img width="1230" height="380" alt="Screenshot 2026-06-01 234614" src="https://github.com/user-attachments/assets/e3d47a2a-4ed5-4b27-94a0-f11cd6f254c4" />

 ---
 
### 2.3 Phase 3 — Access Assignment
 
Access is assigned through two complementary mechanisms: **dynamic group membership** (for broad role-based access) and **Entra ID Governance access packages** (for structured resource bundles with approval workflows).
 
#### Dynamic Group Membership
 
Dynamic groups use attribute-based rules to automatically add users matching a condition. Example rule for all Sales department users:
 
```
user.department -eq "Sales"
```
 
> **Lab action:** Create a dynamic security group in Entra ID. Set the membership rule to match the `department` attribute of the new hire. Verify the user is auto-added within minutes.
 
#### Access Packages (Entitlement Management)
 
Access packages bundle multiple resource roles (SharePoint sites, Teams, application roles) with approval workflows and lifecycle policies. The new hire workflow uses a `New Employee — [Department]` access package.
 
| Package Component | Details |
|---|---|
| Catalog | General catalog or a department-specific catalog |
| Resources | SharePoint team site, Teams channel, line-of-business application role |
| Policy — who can request | Manager requests on behalf of new hire (admin direct assignment for day-1) |
| Approval | Single-stage: manager approval within 3 business days |
| Lifecycle — expiration | 365 days, with annual access review required to extend |
| Hidden | No — visible in My Access portal for self-service requests |
 
> **Lab action:** Navigate to **Identity Governance > Entitlement Management > Access Packages > New access package**. Follow the wizard to configure the catalog, resource roles, request policy, approval settings, and lifecycle. Assign the package to the new hire account.
>
> <img src="https://github.com/user-attachments/assets/87101263-38fb-40e8-800a-9c4db6607ade" style="width: 70%;" />

 
---
 
### 2.4 Phase 4 — MFA & Conditional Access
 
On first sign-in, the new hire is intercepted by Conditional Access policies enforcing MFA registration and device compliance. These policies are configured using Microsoft-recommended secure foundation templates.
 
| Policy Name | Behavior on First Sign-In |
|---|---|
| Require MFA for all users | Prompts for MFA registration via Microsoft Authenticator |
| Secure security info registration | Restricts MFA registration to trusted network or existing MFA session |
| Block legacy authentication | Prevents sign-in via basic auth protocols (SMTP, POP3, IMAP) |
| Require compliant device *(optional)* | Blocks access from non-Intune-enrolled devices (if applicable) |
 
> **Lab action:** Navigate to **Entra ID > Security > Conditional Access**. Deploy the `Require multifactor authentication for all users` template in **report-only mode** first. Monitor sign-in logs to confirm the policy is being evaluated, then enable it.
>
> <img width="499" height="509" alt="Screenshot 2026-06-02 021614" src="https://github.com/user-attachments/assets/e4da3c2f-d298-4d9e-b64d-004808f1cd4d" />

 
---
 
### 2.5 Phase 5 — Ongoing Governance
 
Access does not remain static. The governance phase ensures access remains appropriate as roles change, and provides just-in-time elevation for privileged actions.
 
#### Access Reviews
 
- Quarterly access review created for the access package: manager certifies each assigned user
- Reviewers receive email notifications with a direct link to the review in My Access
- If no response within the review period, access is **auto-removed** (access denied = safer default)
- Results are logged in the Entra ID audit log
#### Privileged Identity Management (PIM)
 
- Privileged roles (e.g., Helpdesk Administrator) are **not permanently assigned**
- New hires eligible for a privileged role receive an **eligible assignment** in PIM
- To activate: user navigates to **My roles** in PIM, selects the role, provides justification, and activates for a time-limited session (e.g., 8 hours)
- Activation can require MFA and approval by a second administrator
> <img width="720" height="738" alt="Screenshot 2026-06-02 033255" src="https://github.com/user-attachments/assets/c4505e68-541c-430b-9c84-7dbfa3273d33" />

 
---
 
### 2.6 Phase 6 — Offboarding
 
When a user leaves the organization, the following steps are executed to revoke access and protect the tenant. These steps should be completed **on or before the last day of employment**.
 
| Step | Action |
|---|---|
| 1 | Revoke all active sessions: `Users > [user] > Revoke sessions` |
| 2 | Reset password to a complex random value and remove from user's knowledge |
| 3 | Disable the account: `Users > [user] > Edit > Block sign-in = Yes` |
| 4 | Remove from all group memberships *(dynamic groups remove automatically when attributes change)* |
| 5 | Cancel all active access package assignments in Entitlement Management |
| 6 | Remove assigned licenses to free up license seats |
| 7 | Convert mailbox to shared mailbox *(if required for business continuity)* |
| 8 | Delete account after 30-day retention period or per policy |
 
---
 
## 3. Lab Implementation Steps
 
The following steps walk through building the new hire workflow in a Microsoft Entra ID lab tenant. nshot placeholders mark where you should capture evidence for your portfolio.
 
### Step 1 — Create the New Hire Account
 
1. Sign in to [entra.microsoft.com](https://entra.microsoft.com) as Global Administrator or User Administrator.
2. Navigate to **Identity > Users > All users > New user > Create new user**.
3. Set: Display name, UPN, department, job title, manager, usage location.
4. Generate a temporary password and record it.
5. Select **Create**.
> <img width="1148" height="862" alt="Screenshot 2026-06-01 221908" src="https://github.com/user-attachments/assets/c08b62fa-d0b4-4c77-97d2-77896066fd78" />

 
---
 
### Step 2 — Assign License via Group
 
1. Navigate to **Groups > All groups** > find or create `SG-M365-License`.
2. Under the group, go to **Licenses** and assign the appropriate SKU.
3. Add the new hire account to the group.
4. Wait 2–3 minutes, then verify under **Users > [user] > Licenses**.
> <img width="1424" height="386" alt="image" src="https://github.com/user-attachments/assets/538ed08d-48ca-4d4c-b739-062bc267b4c4" />


 
---
 
### Step 3 — Create a Dynamic Group for the Department
 
1. Navigate to **Groups > New group**. Type: Security, Membership: Dynamic User.
2. Click **Add dynamic query**. Set rule: `user.department -eq "[DeptName]"`.
3. Validate the rule. Save and create the group.
4. Wait for the membership to process. Verify the new hire appears as a member.
> <img width="1353" height="421" alt="image" src="https://github.com/user-attachments/assets/921fccba-4426-498d-a329-32f5b8c1b1b0" />

 
---
 
### Step 4 — Create and Assign an Access Package
 
1. Navigate to **Identity Governance > Entitlement Management > Access packages > New access package**.
2. **Basics tab:** Name the package `New Employee — [Department]`. Select catalog.
3. **Resource roles tab:** Add a SharePoint site or application role from the catalog.
4. **Requests tab:** Select `None (administrator direct assignments only)` for day-1 assignment.
5. **Lifecycle tab:** Set expiration to 365 days. Enable access review (quarterly, manager as reviewer).
6. **Review + create.** Then navigate to **Assignments > New assignment** and assign to the new hire.
> <img width="1302" height="759" alt="Screenshot 2026-06-02 010748" src="https://github.com/user-attachments/assets/9d60e481-472f-410d-8c63-57ea62c03b9f" />

 
---
 
### Step 5 — Configure and Test Conditional Access
 
1. Navigate to **Protection > Conditional Access > New policy from templates**.
2. Select `Require multifactor authentication for all users`. Review settings. Deploy in **Report-only mode**.
3. Sign in as the new hire in an InPrivate/Incognito window.
4. Check **Sign-in logs** to confirm the policy was evaluated (result: *Would have required MFA*).
5. Enable the policy after confirming report-only results.
> **Screenshot:** Sign-in log showing Conditional Access evaluation — MFA required
 
---
 
## 4. Design Decisions & Rationale
 
| Decision | Rationale |
|---|---|
| Group-based licensing over per-user assignment | Scales automatically; removes licenses on group removal; reduces admin overhead |
| Dynamic groups over assigned groups for departments | Attribute-driven membership ensures access follows role changes without manual intervention |
| Access packages over direct role assignment | Bundles resource roles with approval, lifecycle, and review — supports audit and governance requirements |
| Direct assignment policy for day-1 access | Manager or admin can grant access before the new hire can self-request, ensuring day-1 productivity |
| Annual access review with auto-remove on no-response | Enforces periodic certification; defaults to deny on inaction — safer than allowing access to persist |
| Report-only mode before enabling CA policies | Allows impact assessment before enforcement; prevents accidental lockout |
| PIM eligible (not active) for privileged roles | Enforces just-in-time privilege elevation with audit trail; reduces standing privilege exposure |
| 30-day retention before account deletion | Allows recovery in case of disputes; aligns with common legal hold requirements |
 
---
 
## 5. Next Steps
 
This document covers **Day 1** of the final IAM project. The remaining days build on this foundation:
 
- **Day 2 — Conditional Access Strategy:** Design baseline and admin-specific CA policies; document rationale as if presenting to a security lead.
- **Day 3 — SAML Architecture:** Create a SAML flow diagram, document common troubleshooting issues, and write a clear explanation of how SAML works in your own words.
- **Day 4 — Access Package Governance:** Design, build, and test an access package for a contractor role; document the full governance workflow.
---
 
*Document prepared as a portfolio artifact for the Final IAM Project.*
