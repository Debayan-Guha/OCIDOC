## 1. What "Router" / Routing Mechanism Did You Use in Your OCI Load Balancer?

### 1. Clarification (Important Distinction for Interviews)
* In OCI, a Load Balancer doesn't use a traditional standalone router inside itself. Instead, routing happens at **two levels**:
  1. **VCN Network Routing (Subnet Route Table):** Uses an **Internet Gateway (IGW)** (for a Public Load Balancer) or **DRG** (for internal/cross-VCN traffic) to bring traffic into the Load Balancer subnet.
  2. **Load Balancer Internal Traffic Routing:** Uses **Listeners**, **Routing Policies / Path Route Sets**, and **Backend Set Policies** to direct incoming requests to the right backend VMs.

### 2. The 3 Routing Policies (Load Balancing Algorithms) in OCI
*(When the interviewer asks "which routing policy/algorithm did you use?", pick **Weighted Round Robin** as your standard default:)*

1. **Weighted Round Robin (Default & Most Common):**
   * Distributes incoming requests sequentially across backend servers based on assigned weights (e.g., `Weight = 1` for equal VMs, or higher weight for a larger OCPU VM).
2. **Least Connections:**
   * Sends new requests to the backend server currently handling the fewest active connections (best when request processing times vary).
3. **IP Hash:**
   * Routes requests from the same client IP address to the exact same backend server (useful for sticky sessions without cookies).


### 3. Content / Path-Based Routing (Layer 7 HTTP/HTTPS Load Balancer)
* **Routing Policies / Path Route Sets:** Allows one Load Balancer to route traffic to different **Backend Sets** based on the URL path or host header:
  * Example: `://example.com*` -> routes to **API Backend Set**
  * Example: `://example.com*` -> routes to **Web App Backend Set**

### 4. Standard OCI Load Balancer Traffic Flow (Summary)
* **Client -> Internet Gateway (via Route Table) -> Public Subnet (Load Balancer IP) -> Listener (Port 80/443) -> Routing Policy -> Backend Set (Weighted Round Robin + Health Check) -> Private Subnet Backend VMs.**


## 2. What are the Components & Exact Parameters Required for OCI-to-Azure FastConnect

### 1. OCI-Side Infrastructure Components
1. **Virtual Cloud Network (VCN) & Non-Overlapping CIDR:**
   * OCI VCN (e.g., `10.0.0.0/16`) that **does not overlap** with the Azure VNet CIDR.
2. **Dynamic Routing Gateway (DRG v2):**
   * Attached to your OCI VCN, with VCN **Route Tables** pointing the Azure CIDR (`172.16.0.0/16`) to the **DRG**.
3. **OCI FastConnect Virtual Circuit (Partner: Microsoft Azure):**
   * Created under **Networking -> FastConnect**, selecting **Private Peering** and **Microsoft Azure** as the partner.

### 2. Azure-Side Infrastructure Components
4. **Azure Virtual Network (VNet) & `GatewaySubnet`:**
   * Azure VNet (e.g., `172.16.0.0/16`) with a dedicated **`GatewaySubnet`** (`/27` or larger).
5. **Azure Virtual Network Gateway (ExpressRoute Type):**
   * Deployed inside the `GatewaySubnet` and linked to the ExpressRoute circuit via a **Connection** resource.
6. **Azure ExpressRoute Circuit (Provider: Oracle Cloud):**
   * Created in Azure first so it generates the **Service Key** needed by OCI.

### 3. Exact Configuration Parameters Required in OCI FastConnect Setup
*(When filling out the FastConnect Virtual Circuit form in OCI, you must provide these exact values:)*

* **Partner Service Key (Service ID from Azure):**
  * The unique GUID copied from the **Overview** page of your **Azure ExpressRoute Circuit** (links OCI FastConnect directly to your Azure circuit).
* **Provisioned Bandwidth:**
  * Must match the bandwidth selected on your Azure ExpressRoute Circuit (e.g., **`1 Gbps`**, **`2 Gbps`**, **`5 Gbps`**, or **`10 Gbps`**).
* **Primary & Secondary BGP Peering IP Addresses (Key IPs):**
  * Two non-overlapping **`/30` or `/31` private point-to-point IP subnets** (one for Primary link, one for Secondary link) — e.g.:
    * **Primary BGP Peering:** `192.168.10.0/30` (OCI IP: `192.168.10.1`, Azure IP: `192.168.10.2`)
    * **Secondary BGP Peering:** `192.168.10.4/30` (OCI IP: `192.168.10.5`, Azure IP: `192.168.10.6`)
* **Customer / Partner BGP ASN (Autonomous System Number):**
  * Azure's ExpressRoute BGP ASN (default **`12076`**), which peers with OCI's default BGP ASN (**`31898`**).
* **Security Lists / NSGs (Both Clouds):**
  * Ingress/Egress rules on both OCI and Azure allowing traffic between the OCI VCN CIDR (`10.0.0.0/16`) and Azure VNet CIDR (`172.16.0.0/16`).
 

## 3. What Encryption in OCI FastConnect (Data-in-Transit vs. Data-at-Rest)

### 1. Default Behavior (Data-in-Transit Is Unencrypted)
* **Private Dedicated Circuit:** FastConnect bypasses the public internet using a private, dedicated Layer 2/Layer 3 fiber link between OCI and on-premises (or Azure). Because the circuit is physically isolated, network traffic in transit is **unencrypted by default** to keep latency ultra-low.
* **Important Distinction (Storage CMK vs. Network Transit):** Even though OCI Block Volumes and Object Storage are encrypted **at rest** by default (using Oracle-managed keys or **Customer-Managed Keys / CMK** in OCI Vault), that storage encryption only protects data while sitting on disk—once an application reads that data and sends it across FastConnect, encryption **in transit** must be handled separately.


### 2. How to Encrypt FastConnect Traffic in Transit (3 Ways)
1. **MACsec (IEEE 802.1AE — Layer 2 Hardware Encryption):**
   * Encrypts traffic at the physical port level on **10 Gbps and 100 Gbps** direct FastConnect links (AES-128/256) with zero latency penalty *(not supported on OCI-Azure Interconnect)*.
2. **Application-Level Encryption (TLS / HTTPS / SFTP / SSH):**
   * Encrypting the payload directly at the application layer (e.g., HTTPS/TLS 1.3 or SSH/SCP) before it ever enters the FastConnect link.



## 4. Difference between group and dynamic group

| Feature | IAM Group | Dynamic Group |
| :--- | :--- | :--- |
| **Who / What Is Inside?** | **Human Users** (IAM users or federated users). | **OCI Cloud Resources** (Compute instances, Functions, Autonomous Databases, DevOps pipelines). |
| **How Members Are Added** | **Manually** by an administrator adding users to the group. | **Automatically** using **Matching Rules** (evaluated dynamically when a resource is created or tagged). |
| **Primary Purpose** | Grant humans access to manage or view OCI resources via the Console/CLI. | Allow OCI resources (like a VM) to authenticate and access other OCI services (like Object Storage or Vault) **without storing API keys or credentials** on the VM. |
| **How Rules / Membership Work** | Static list of assigned user accounts. | Dynamic rule syntax based on **Compartment OCID**, **Instance OCID**, or **Defined Tags** (e.g., `ALL {instance.compartment.id = 'ocid1.compartment...'}`). |
| **How Permissions Are Granted** | Via **IAM Policies**:<br>`Allow group <GroupName> to manage instances in compartment <Name>` | Via **IAM Policies**:<br>`Allow dynamic-group <DynGroupName> to read objects in compartment <Name>` |
| **Real-World Example** | Grouping 3 junior OCI Admins into `OCI-Admins-Group` so they can manage Compute and Block Volumes. | Allowing a Compute instance to automatically upload daily backup/CSV reports to an **Object Storage bucket** or fetch secrets from **OCI Vault** using **Instance Principal**. |



## 5. What Have You Done in Cloud Security & How Much Experience Do You Have?

### 1. Honest Experience Framing (Opening Statement)
* **Experience Level:**
  * *"My cloud security experience comes from my current operational role as a junior **OCI Admin** alongside my intensive **hands-on OCI training and Terraform project**."*
  * *"In my current role, I handle **day-to-day operational security tasks** under senior guidance—such as Security List reviews, IAM boundary compliance, and volume backups—while major security architecture and IAM policy design are handled by senior engineers."*

### 2. Specific Cloud Security Areas You Have Worked On (4 Pillars)

#### A. Network Security & Isolation
* **Security Lists & NSGs:** Reviewing and configuring stateful/stateless **ingress and egress rules** to restrict traffic strictly to required ports and source CIDRs (avoiding open `0.0.0.0/0` exposure on administrative ports like SSH `22`).
* **Private Subnet & Jump Server Architecture:** In my training/project work, I placed backend application VMs inside **private subnets** with no public IPs and used a **Jump Server (Bastion)** in a public Hub subnet (routed via **DRG**) so private instances are never directly reachable from the internet.
* **Custom Hardened Images:** Deployed Spoke instances from hardened custom images pre-configured with approved OS baselines.

#### B. Identity & Access Management (IAM — Least Privilege)
* **Compartment Isolation:** Worked with **Compartments, Users, Groups, and Policies** to isolate resources and ensure users only have permissions scoped to their assigned responsibilities (following the principle of least privilege).
* **Role-Based Operational Access:** In my current job, my own access is scoped to assigned operational tasks—higher-impact or sensitive changes follow senior approval workflows.

#### C. Data Protection & Encryption (OCI Vault & Backups)
* **OCI Vault & Customer-Managed Keys (CMKs):** In my hands-on training, I worked with **OCI Vault** to generate, rotate, and apply **Customer-Managed Keys (CMKs)** for encrypting supported storage resources at rest.
* **Data Resiliency & Backups:** Regularly handle manual and scheduled **Block Volume and Boot Volume backups** following team procedures to ensure recovery points exist against accidental deletion or corruption.

#### D. Security Auditing & Monitoring
* **Monitoring & Alerts:** Configured **OCI Events, Alarms, and Notifications** to detect operational or configuration changes early.
* **Security Rule & IAM Audits (Cloud Shell):** Used **OCI Cloud Shell (OCI CLI + Bash)** to audit open Security List/NSG rules and IAM user/group configurations into CSV reports for review.



## 6. Tell Me Some Instances Where You Have Done Cost Management in OCI

### 1. Honest Role Framing (Opening Statement)
* *"As a junior OCI Admin, I don't manage company-wide billing budgets directly, but I actively support cost optimization in daily operations by identifying unused resources, right-sizing Compute and Storage, and automating non-production shutdowns under senior approval."*

### 2. Tools Used to Check & Track Cost Management in OCI
1. **OCI Cost Analysis (Billing & Cost Management):**
   * Visualizes spending trends filtered by **Compartment**, **Service** (Compute, Block Storage, Object Storage), **Region**, and **Cost-Tracking Tags** to spot sudden cost spikes.
2. **OCI Budgets & Budget Alerts:**
   * Sets monthly spending thresholds on specific compartments (e.g., `Dev` or `Test`) and triggers automated email alerts via **OCI Notifications** when actual or forecasted spend reaches `80%` or `100%`.
3. **OCI Cloud Advisor:**
   * Built-in OCI recommendation engine that automatically scans the tenancy and flags **underutilized Compute instances**, **unattached Block Volumes**, and **oversized resources** with estimated monthly savings.
4. **Cost-Tracking Tags (Defined Tags):**
   * Tagging resources with `Environment`, `Owner`, and `Project` so costs can be tracked per team or workload in Cost Analysis.
5. **OCI Cloud Shell (OCI CLI + Bash CSV Audits):**
   * Running CLI scripts to export inventories of `STOPPED` vs. `RUNNING` instances, unattached Block Volumes, and old manual backups into `.csv` reports for quick cleanup reviews.


### 3. Five Practical Cost Management Examples (From Your Day-to-Day & Lab Work)

#### 1. Stopping Idle / Non-Production Compute Instances Off-Hours
* **What Happened:** Dev/test or temporary troubleshooting VMs were left running 24/7 even when nobody was testing after work hours or on weekends.
* **What I Did:** Checked **OCI Compute Metrics** (confirming near-zero CPU/network activity), confirmed with the senior engineer/app team, and stopped those non-production instances outside business hours (and scripted scheduled start/stop via **OCI CLI** in Cloud Shell).
* **Cost Impact:** Eliminated unnecessary OCPU and Memory billing during idle hours while preserving the Boot Volume.

#### 2. Right-Sizing Over-Provisioned Flexible Shapes (OCPUs & RAM)
* **What Happened:** While monitoring Compute instances, I noticed certain VMs were provisioned with higher OCPUs and RAM (e.g., `4 OCPUs / 32 GB`) than needed, with average CPU/Memory utilization consistently staying below `15–20%`.
* **What I Did:** Highlighted the low utilization metrics to the senior engineer and, once approved, scaled down the **Flexible Shape** (`VM.Standard.E4.Flex`) to match actual workload needs.
* **Cost Impact:** Reduced monthly Compute costs without affecting application performance.

#### 3. Identifying & Cleaning Up Unattached (Orphaned) Block Volumes & Old Backups
* **What Happened:** After VMs were terminated or migrated, detached **Block Volumes** and old manual backups often remained in the compartment—continuing to incur monthly storage charges silently.
* **What I Did:** Used **OCI Console** and an **OCI Cloud Shell CLI audit script** to list all `DETACHED` Block Volumes and outdated manual backups, verified with senior engineers that the data was no longer needed, and removed them.
* **Cost Impact:** Stopped ongoing charges for unused storage capacity and redundant snapshots.

#### 4. Tuning Block Volume Performance (VPUs/GB) Instead of Over-Sizing Disks
* **What Happened:** Workloads needed better disk speed or didn't need high IOPS on non-critical volumes.
* **What I Did:** Used OCI's tunable **Volume Performance (VPUs/GB)**—keeping non-critical/archive Block Volumes on **Lower Cost (`0 VPUs/GB`)** or **Balanced (`10 VPUs/GB`)** instead of paying for Higher Performance (`20+ VPUs/GB`) everywhere, and adjusting VPUs online only when metrics showed actual IOPS throttling.
* **Cost Impact:** Paid for higher IOPS only on the specific volumes that genuinely required it.

#### 5. Moving Infrequently Accessed Data to Object Storage Archive / Infrequent Access Tiers
* **What Happened:** Old application logs, audit CSV reports, and historical backups were sitting in the default **Standard Object Storage** tier indefinitely, even though nobody accessed them after 30–60 days.
* **What I Did:** Configured **Object Lifecycle Management Policies** on the Object Storage bucket to automatically transition older objects from **Standard Tier** to **Infrequent Access** (after 30 days) and **Archive (Cold) Storage** (after 90 days)—and auto-delete expired logs after retention ends.
* **Cost Impact:** Significantly reduced monthly storage costs per GB while keeping historical compliance logs safely preserved.


## 7. Difference between NSG and Security list

| Feature | Security List | Network Security Group (NSG) |
| :--- | :--- | :--- |
| **Core Definition & Attachment Level** | Acts as a virtual firewall at the **Subnet level**, meaning its ingress and egress rules apply equally to **every VNIC inside that subnet**. | Works at the **VNIC (resource) level**, so you can apply different security rules to different VMs sitting inside the **exact same subnet**. |
| **Source / Destination Targets** | Only accepts **IP CIDRs** (e.g., `10.0.1.0/24`) or **Service CIDRs** as sources/destinations. | Accepts **IP CIDRs**, **Service CIDRs**, **AND another NSG** as a source or destination (e.g., allowing traffic from `App-NSG` to `DB-NSG` without hardcoding IP ranges). |
| **Granularity & Use Case** | Best for **subnet-wide baseline rules** where all instances in that subnet share the exact same access rules. | Best for **multi-tier app isolation** (`Web-NSG` -> `App-NSG` -> `DB-NSG`) inside a single subnet without creating multiple subnets. |
| **Resource Limits** | Up to **5 Security Lists** per Subnet. | Up to **5 NSGs** per VNIC (up to `100` NSGs per VCN). |
| **When Both Are Used Together** | **Union of Rules:** If a VNIC is inside a subnet with a **Security List** *and* also has an **NSG** attached, OCI applies the **combined union** of both—traffic is allowed if **either** the Security List **or** the NSG permits it. | **Union of Rules:** Evaluated alongside the subnet's Security List (Oracle recommends keeping Security Lists minimal and using NSGs for fine-grained app rules). |


## 8. Types of Storage in Oracle Cloud Infrastructure (OCI)

### 1. Quick Overview (The 5 Storage Types)

| Storage Type | What It Is (Simple Analogy) | How It Connects / Works | Best Use Case |
| :--- | :--- | :--- | :--- |
| **1. Boot Volume** | The **C: drive / root (`/`) OS disk** of a Compute instance. | Created automatically when launching a VM; attached 1-to-1 to a single instance. | Storing the **Operating System** and boot files (`46.6 GB` default for Linux). |
| **2. Block Volume** | An **external detachable hard drive** (SAN) for VMs. | Attached over the network (Paravirtualized or iSCSI) to one or multiple VMs; tunable **VPUs/GB**. | Application data, **databases (MySQL/Oracle DB)**, logs, and persistent VM storage (`50 GB` to `32 TB`). |
| **3. File Storage (FSS)** | A **shared network folder (NAS / NFS)** that many VMs access together. | Mounted simultaneously across thousands of Compute instances using **NFSv3** protocol via a **Mount Target**. | Shared application files, content management, media processing, or lift-and-shift enterprise apps needing shared directories. |
| **4. Object Storage** | Unlimited **cloud bucket storage** (like AWS S3) for unstructured files. | Accessed via **REST APIs, OCI CLI, SDKs, or Console** (not mounted as a hard drive); organized into **Buckets**. | Backups, database dumps, logs, images/videos, static website assets, and **Terraform remote state** files. |


### 2. Object Storage Tiers (Important Follow-Up Detail!)
* **Standard Tier:** Hot data accessed frequently with instant retrieval.
* **Infrequent Access Tier:** Warm data accessed rarely (minimum 31-day retention), lower storage cost with a small retrieval fee.
* **Archive Storage (Cold):** Cold compliance/historical backups (minimum 90-day retention), lowest storage cost, takes up to **1 hour to restore** before downloading.



## 9. Backup policy in block volume

### 1. By Data Capture Method (Full vs. Incremental)

| Backup Type | How It Works | Key Advantage |
| :--- | :--- | :--- |
| **1. Full Backup** | Copies **all occupied data blocks** on the entire Block Volume at that point in time into OCI Object Storage. | Completely standalone recovery point (the **very first backup** of any Block Volume is always a Full Backup). |
| **2. Incremental Backup** | Copies **only the data blocks that changed** since the previous backup (whether the last backup was Full or Incremental). | **Faster backup completion and lower storage cost**, while still letting you restore the complete volume from any single point-in-time snapshot. |


### 2. By Creation Method (Manual vs. Scheduled Backup Policies)

1. **Manual (On-Demand) Backup:**
   * Triggered manually by an OCI Admin before high-risk changes (e.g., before resizing a Block Volume, applying OS/app patches, or detaching disks).
   * Retained indefinitely until manually deleted.

2. **Scheduled Policy-Based Backup (Automated):**
   * Uses **Oracle-Defined Backup Policies** (or Custom Policies) attached to a Block Volume to automate backups and retention:
     * **Bronze Policy:** Monthly incremental backups (1st of every month), retained for **12 months**.
     * **Silver Policy:** Weekly incremental backups (every Sunday) + Monthly incremental backups, retained for **4 weeks / 12 months**.
     * **Gold Policy:** Daily incremental backups (retained for **7 days**) + Weekly incremental backups (retained for **4 weeks**) + Monthly incremental backups (retained for **12 months**) + Yearly full backups (retained for **5 years**).

### 3. Bonus Interview Details (Great to Mention!)
* **Where Backups Are Stored:** OCI stores all Block Volume backups automatically inside **OCI Object Storage** in the background (with high durability and encryption).
* **Cross-Region Copy:** You can copy any Block Volume backup to **another OCI Region** for Disaster Recovery (DR).
* **Volume Groups:** Lets you take **crash-consistent backups across multiple Block Volumes simultaneously** (e.g., for an app using separate `/data` and `/logs` volumes).






















