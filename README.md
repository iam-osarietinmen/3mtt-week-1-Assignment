# Microsoft Azure Free Tier Account Creation Guideline - Cloud Computing

## Task 1: Account Registration
**Completed the following:**
- Azure Free Tier account created successfully.
- Identity verification completed.
- Payment method and phone verification completed.
- Active subscription available in Azure Portal.

**Screenshot below:**
![Azure Subscription Dashboard Screenshot](Screenshot_1.png)

---

## Task 2: Portal Exploration

### Activities Performed Successfully
- Accessed Azure Portal.
- Explored Dashboard.
- Used Global Search feature.
- Reviewed Azure services menu.
- Navigated through common Azure resources.

---

## Task 3: Governance Setup
**Successfully created a Resouce Group under Azure subscription 1**

### Subscription
- Primary Subscription Name: `Azure subscription 1`

### Resource Group
- Resource Group Name: `rg-3mttfoundation-lab`
- Region: `South Africa North`

### Evidence
**Screenshot below:**
![Resource Group Screenshot](RG-Screenshot.png)

---

## Task 4: Identity Awareness
**Status:** Completed

### Activities Performed
- Explored Microsoft Entra ID (formerly known as Azure Active Directory).
- Reviewed Users and Groups.
- Studied Role-Based Access Control (RBAC).
- Identified built-in roles such as:
  - Owner
  - Contributor
  - Reader

### Key Learning
RBAC controls who can access Azure resources and what actions they can perform.

---

## Task 5: Region Selection
**Selected Region:** `South Africa North`

### Reason for Selection
Chosen based on proximity to my location (Port Harcourt) to reduce latency and improve performance.

### Examples of Nearby Azure Regions
- South Africa North
- South Africa West
- UAE North
- UK South

---

## Task 6: Resource Deployment

### Successfully Resource Deployed
- Resource Type: `Storage Account`
- Resource Name: `3mttstoragelab01`
- Region: `South Africa North`

### Resource Deployed: Storage Account
A **Storage Account** was selected over a Virtual Machine for this test deployment. This decision was made because:

- A Storage Account falls under Azure's **always-free tier** (5 GB of Blob storage free for 12 months), meaning it does not consume the $200 trial credit.

- A Virtual Machine left running would rapidly deplete the $200 credit — relevant for learners in Nigeria who need to avoid unexpected USD charges on their payment cards.

- A Storage Account still fully demonstrates the Azure deployment and configuration workflow.

### Key Learning
Successfully completed the Azure resource deployment workflow, including:
- Resource configuration
- Validation checks
- Deployment review
- Resource creation

### Service Model Classification
This deployment is a **PaaS (Platform as a Service)** resource. Azure manages the underlying physical hardware, host OS, virtualisation layer, and storage infrastructure. The user is responsible for configuration, access control, and data management.

---

## Task 7: Cost Monitoring Configuration

### Activities Performed
- Accessed Cost Management + Billing.
- Reviewed Cost Analysis.
- Explored Budget creation.
- Reviewed usage monitoring options.

### Evidence
**See screenshot below:**
![Cost Management Screenshot](cost-screenshot.png)

---

# Summary Report

## Selected Region
**Region:** `South Africa North`

### Why This Region?
The selected region is geographically closer to my location (Port Harcourt, Nigeria), helping reduce network latency and improve application responsiveness.

## Shared Responsibility Model

For the deployed Azure resource:

### Microsoft Responsibilities
- Physical data center security
- Hardware maintenance
- Network infrastructure
- Cloud platform availability

### My Responsibilities
- User access management
- Identity and permissions
- Data protection
- Resource configuration
- Operating system management (for Virtual Machines)

### Conclusion
The Shared Responsibility Model ensures that Microsoft secures the cloud infrastructure, while I remain responsible for securing and properly configuring the resources I deploy within Azure.

---

## Submission Checklist

- [ ] Azure Subscription Screenshot
- [ ] Resource Group Evidence
- [ ] Region Selection Summary
- [ ] Shared Responsibility Explanation
- [ ] Cost Management Evidence

