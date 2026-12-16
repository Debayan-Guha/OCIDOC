## 1. For an Application Using a Hub-and-Spoke Architecture, What Do You Configure Inside an OCI Landing Zone? (Complete 8-Pillar Blueprint)


### 1. What a Landing Zone Is (Simple Definition)
* A **Landing Zone** is the **secure, standardized cloud foundation** you configure in OCI *before* deploying application servers—ensuring identity, networking, storage, security, observability, disaster recovery, and cost controls are properly established from day one.

### 2. Eight Core Pillars Configured Inside the OCI Landing Zone

#### 1. Compartment Hierarchy (Consistent Nested Structure Across Hub & Spokes)
* Create a **2-level nested compartment hierarchy** inside the Root Compartment using the **exact same functional sub-compartment pattern** across both the Hub and each Environment Spoke:
  * **`Hub` Compartment (Shared Central Services):**
    * **`Hub-Network`:** Holds the **Hub VCN**, **DRG**, central gateways, and Jump Server / OCI Bastion.
    * **`Hub-Compute`:** Holds shared management/monitoring VMs and Jump Server compute instances.
    * **`Hub-Security-Observability`:** Holds central **OCI Vault (CMKs)**, Cloud Guard configurations, and centralized audit/flow logs.
  * **`Prod` Environment Compartment (Production Spoke):**
    * **`Prod-Network`:** Holds the Production Spoke VCN, subnets, route tables, and Security Lists/NSGs.
    * **`Prod-Compute-Storage`:** Holds Production App VMs, Load Balancers, Boot/Block Volumes, and Object Storage buckets.
    * **`Prod-Database`:** Holds Production Databases.
    * **`Prod-Security-Observability`:** Holds Prod-specific Vault keys, Cloud Guard targets, Monitoring Alarms, and Logs.
  * **`Non-Prod` (`Dev` / `Test`) Environment Compartments (Non-Prod Spokes):**
    * Mirrors the exact same pattern (`Dev-Network`, `Dev-Compute-Storage`, `Dev-Database`, `Dev-Security-Observability`) so Dev/Test stays completely isolated from Production.


#### 2. IAM Groups, Policies & Dynamic Groups (Least-Privilege Governance)
* **IAM Groups & Scoped Policies:** Separate access by role (`Network-Admins`, `Compute-Admins`, `Storage-Admins`, `App-Developers`, `Auditors`) scoped strictly to their assigned compartments.
* **Mandatory MFA & SSO:** Enforce Multi-Factor Authentication for all console users.
* **Dynamic Groups & Instance Principals:** Configure matching rules so Compute instances and CLI scripts can access **OCI Object Storage** and **OCI Vault** without hardcoding API keys inside VMs.

#### 3. Hub-and-Spoke Network Foundation (Non-Overlapping CIDRs)
* **Hub VCN (`10.0.0.0/16`):**
  * **Public Subnet (`10.0.1.0/24`):** Hosts the **Jump Server (Bastion)** and **Internet Gateway (IGW)** for controlled admin access.
  * **Private Subnet (`10.0.2.0/24`):** Hosts shared management/monitoring utilities.
* **Spoke VCNs (`10.1.0.0/16` for Prod, `10.2.0.0/16` for Non-Prod):**
  * **Private Subnets:** Host backend application VMs and databases with **no public IPs**.
  * **Public Subnet (Only on Public-Facing Spoke):** Hosts the **Public Load Balancer + IGW** (protected by **OCI WAF**) if the app is internet-facing.
  * **NAT Gateway & Service Gateway:** Attached individually to each required **Spoke VCN** so that Spoke's private instances can pull outbound OS updates (via NAT Gateway) and access OCI Object Storage privately (via Service Gateway) independently.
* **Central Routing (DRG v2):**
  * **Dynamic Routing Gateway (DRG v2):** Connects the Hub VCN and all Spoke VCNs together using VCN Attachments and DRG Route Tables.
* **Baseline Security Lists & NSGs:** Lock down SSH (`Port 22`) on Spoke VMs strictly to the **Hub Jump Server subnet CIDR**, and isolate Web/App/DB tiers using **NSGs**.

#### 4. Storage Baseline, Backup Policies & Object Storage Setup
* **Private Object Storage Buckets:** Create dedicated **Private Buckets** (for backups, audit CSV logs, and Terraform remote state) with **Object Lifecycle Management Policies** (auto-archiving after 30/90 days) and **Retention Rules (WORM)** for compliance logs.
* **Standardized Block Volume Backup Policies:** Configure **Oracle-Defined Backup Policies** (**Gold** for Prod, **Silver/Bronze** for Non-Prod) and **Volume Groups** so all disks are backed up automatically from day one.
* **Hardened Custom Compute Images:** Prepare CIS-hardened **Custom Images** with the **Oracle Cloud Agent** plugins enabled.

#### 5. Encryption & Key Management (OCI Vault)
* Create an **OCI Vault** and **Customer-Managed Keys (CMKs)** in the `Security` compartment so all Block Volumes, Boot Volumes, Object Storage buckets, and backups are encrypted using company-controlled keys with automatic rotation.

#### 6. Disaster Recovery (DR) & Multi-Region Readiness
* **Secondary DR Region Subscription:** Subscribe to a secondary OCI region (e.g., **Mumbai Primary -> Hyderabad DR**).
* **DR Network & Service Limits:** Pre-provision a matching DR VCN (with non-overlapping CIDRs) via **Terraform**, verify **Service Limits / Quotas** in the DR region, and enable **Cross-Region Backup Replication** (for volumes/buckets) and **Cross-Region Data Guard** (for databases).

#### 7. Centralized Logging, Monitoring & Security Posture
* **OCI Cloud Guard:** Enable across the tenancy to continuously detect misconfigurations (like public buckets or open port `22`).
* **VCN Flow Logs & Audit Logs:** Enable flow logs on Hub and Spoke subnets and archive logs to Object Storage via **Service Connector Hub**.
* **OCI Monitoring Alarms, Events & Notifications:** Set up baseline CPU/Memory/Disk alarms, state-change Event rules, and **OCI Notification Topics** for real-time email alerts.

#### 8. Cost Governance & Tagging Standards
* **Tag Namespaces & Defined Tags:** Enforce mandatory cost-tracking tags (`Environment`, `Owner`, `Project`, `CostCenter`) via Tag Defaults.
* **Compartment Budgets & Quotas:** Configure monthly **OCI Budgets** (with `80%` / `100%` email alerts) and **Compartment Quotas** on `Dev`/`Test` compartments to prevent unexpected overspending.
* **Codified via Terraform:** Automate this entire Landing Zone foundation using modular **Terraform** code so new Spoke environments can be spun up consistently in minutes.
