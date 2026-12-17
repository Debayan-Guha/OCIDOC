### 1. Difference between Tenancy vs. Compartment in OCI
### 2. Types of DRG Attachments in OCI (DRG v2)
### 3. In Your Company, Do You Create Instances With the Latest Version of a Shape?
### 4. What type of OCI Object Storage: Private vs. Public Buckets you used in your company






---





## 1. Difference between Tenancy vs. Compartment in OCI

| Feature | Tenancy | Compartment |
| :--- | :--- | :--- |
| **What It Is** | Your **entire root OCI account** created when your organization signs up for Oracle Cloud. | A **logical container/folder** created inside a Tenancy to group and isolate cloud resources (VCNs, VMs, Block Volumes, etc.). |
| **How Many You Have** | **One** root Tenancy per organization (also acts as the **Root Compartment** itself). | **Multiple** Compartments inside one Tenancy (can be nested up to **6 levels deep**). |
| **Primary Purpose** | Acts as the **top-level account boundary** holding all users, groups, regions, and global billing. | Used to **organize resources**, enforce **access control (IAM policies)**, and separate **cost/billing** by environment (`Dev`, `Test`, `Prod`) or team. |
| **Resource Scope** | Contains **global resources** (IAM Users, Groups, Tenancy-level Policies) as well as all Compartments. | Contains **cloud infrastructure resources** (Compute instances, VCNs, Block Volumes, Object Storage buckets). |


## 2. Types of DRG Attachments in OCI (DRG v2)

| Attachment Type | What It Connects To | Primary Use Case |
| :--- | :--- | :--- |
| **1. VCN Attachment** | A **Virtual Cloud Network (VCN)** in the **same OCI Region**. | Connecting multiple VCNs in a **Hub-and-Spoke** architecture (e.g., attaching Hub VCN, Spoke-1 VCN, and Spoke-2 VCN to one central DRG). |
| **2. Remote Peering Connection (RPC)** | Another **DRG in a different OCI Region** (Cross-Region). | Private cross-region communication between VCNs (e.g., connecting **Mumbai DRG** to **Hyderabad DRG** over Oracle's private backbone for DR or data sync). |
| **3. Virtual Circuit (FastConnect)** | An **OCI FastConnect** private circuit. | Dedicated, high-bandwidth private connectivity to **on-premises data centers** or **other clouds** (like **OCI-Azure Interconnect**). |
| **4. IPSec Tunnel (Site-to-Site VPN)** | An encrypted **Site-to-Site VPN** tunnel over the public internet. | Encrypted, cost-effective connectivity between OCI and an **on-premises router (CPE)** (or as a backup link for FastConnect). |
| **5. Loopback Attachment** | A virtual internal interface inside the **DRG itself** (automatically created/used for Transit Routing & Firewall inspection). | Advanced **Transit Routing** where traffic entering the DRG is inspected or looped through an OCI Network Firewall / appliance. |
| **6. Cross-Tenancy VCN Attachment** | A **VCN belonging to a different OCI Tenancy** in the same region. | Connecting shared services or partner VCNs owned by another OCI tenancy securely (with IAM policies on both tenancies). |



## 3. In Your Company, Do You Create Instances With the Latest Version of a Shape?

### 1. Direct Answer (No — We Follow Approved Standards & Requirements)
* **Direct Answer:** *"No, we don't automatically choose the latest shape just because it's new. In our company, we typically use the **proven previous generation (one generation below the newest, e.g., `E4.Flex` rather than a brand-new release)** because newly released shapes may still have early bugs, driver compatibility issues, or stability quirks—so our shape selection is guided by **approved baseline standards**, **stability**, **OS/app compatibility**, **regional capacity**, and **senior approval**."*



## 4. What type of OCI Object Storage: Private vs. Public Buckets you used in your company

### 1. Direct Answer (What We Use in Practice)
* **Private Buckets (Default & Standard Practice):** In our company and in production OCI environments, **99% of buckets are kept Private**. Any access requires proper **IAM authentication** (via IAM Users/Policies or Dynamic Groups/Instance Principals).
* **Public Buckets (Rare / Exception Only):** Only used when data is intentionally meant for open, unauthenticated internet access (such as public website assets, logos, or public software installers)—and even then, only with **Read-Only** public access (never public write/list!).







