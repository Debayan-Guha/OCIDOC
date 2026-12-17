### 1. What "Router" / Routing Mechanism Did You Use in Your OCI Load Balancer?
### 2. What are the Components & Exact Parameters Required for OCI-to-Azure FastConnect
### 3. What Encryption in OCI FastConnect (Data-in-Transit vs. Data-at-Rest)
### 4. Difference between group and dynamic group
### 5. What Have You Done in Cloud Security & How Much Experience Do You Have?
### 6. Tell Me Some Instances Where You Have Done Cost Management in OCI
### 7. Difference between NSG and Security list
### 8. Types of Storage in Oracle Cloud Infrastructure (OCI)
### 9. Backup policy in block volume
### 10. Scheduled Backups Have a Time Gap (RPO) — If a Disaster Occurs Before the Next Backup, Data Is Lost. How Do You Prevent This?
### 11. How Do You Do Patching in OCI? Do You Have Any Idea?
### 12. Have You Worked With DR (Disaster Recovery)? How Do You Create a DR in OCI?
### 13. How Do You Migrate Workloads from OCI to Azure?
### 14. How Do You Do Migration Planning?
### 15. What Was Your Network Design in Your Tenancy?
### 16. Why Oracle Recommends Separate Boot Volume & Block Volume (Instead of Putting Everything on Boot Volume)
### 17. IAM Processes Followed in My Current Company (OCI Admin) & What I Have Done in It
### 18. When Subscribing to Another OCI Region for Disaster Recovery (DR) With an Existing Landing Zone, What Gets Replicated Automatically vs. What Must Be Created Manually?
### 19. How Do You Log In to Your Company's OCI Servers from the Office and from Home?





---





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




## 10. Scheduled Backups Have a Time Gap (RPO) — If a Disaster Occurs Before the Next Backup, Data Is Lost. How Do You Prevent This?

### 1. Understanding the Core Concept (RPO — Recovery Point Objective)
* Scheduled backups (like daily Gold backups) run at specific times, leaving a **data loss window (RPO)** between the last backup and the disaster.
* To shrink that data loss window from **24 hours down to minutes or near-zero**, we go beyond standard daily backups using **3 approaches**:

### 2. Three Ways to Prevent Data Loss Between Scheduled Backups

1. **Cross-Region Asynchronous Block Volume Replication (Best OCI Storage Solution):**
   * **How it works:** Instead of waiting for a scheduled backup, you enable **Block Volume Replication** directly on the volume (or Volume Group) to a **destination OCI Region**.
   * **Why it prevents data loss:** OCI continuously and automatically replicates block changes in the background from the source volume to the replica volume in another region—reducing your **RPO (data loss window) to minutes** instead of 24 hours.
   * **Recovery:** If a regional disaster strikes, you simply **activate** the replica in the DR region and attach it immediately to a standby Compute instance (no slow restore wait time).

2. **Custom High-Frequency Backup Policies + Volume Groups (For Crash-Consistency):**
   * **How it works:** Instead of relying only on once-a-day backups, create a **Custom Backup Policy** taking incremental backups **every few hours** (e.g., every 4 or 6 hours) and enable **Cross-Region Backup Copy**.
   * **Volume Groups:** Group all volumes attached to an application together so OCI takes a **point-in-time, crash-consistent snapshot** across all disks simultaneously.

3. **Database / Application-Level Synchronous or Real-Time Replication (Zero Data Loss — RPO = 0):**
   * **How it works:** For critical transactional databases (like MySQL InnoDB Cluster or Oracle Data Guard), rely on **database-level replication** across **Availability Domains (ADs)** or **Regions** rather than storage backups alone—ensuring every committed transaction is written to a standby node in real time.




## 11. How Do You Do Patching in OCI? Do You Have Any Idea?

### 1. Honest Role Framing (Your Scope vs. Senior / Linux Team)
* *"In my current role, full production OS patching is handled or led by our senior engineers and Linux admins, while I support the pre-patch preparation—such as taking Boot/Block Volume backups, verifying instance health, and coordinating during maintenance windows. However, I understand both the **native OCI patching service (OS Management Hub)** and the **standard Linux patching workflow**."*

### 2. Method 1: OCI OS Management Hub (Native Automated Patching in OCI Console)
* **What it is:** OCI's built-in service for automating OS updates, security patches, and bug fixes across Linux and Windows Compute instances without logging into VMs one by one.
* **How It Works (4 Steps):**
  1. **Enable Plugin:** Ensure the **OS Management Hub Agent** plugin is enabled on the Compute instance (via Oracle Cloud Agent).
  2. **Group Instances:** Organize VMs into **Managed Instance Groups** (e.g., `Dev-Servers`, `Prod-Web-Servers`) or **Lifecycle Environments** (`Dev` -> `Test` -> `Prod` so patches are tested in Dev before touching Prod).
  3. **Schedule Patch Job:** Create a scheduled **Update Job** to apply **Security Updates**, **Bug Fixes**, or **All Packages** during a defined maintenance window.
  4. **Verify & Reboot (If Kernel Updated):** Monitor job status in the OCI Console (`SUCCEEDED` / `FAILED`) and perform controlled reboots if kernel patches require it.


### 3. Method 2: Manual / Controlled Linux Patching Workflow (Safe 4-Step Process)
*(If patching a standalone VM manually during a maintenance window:)*

1. **Pre-Patch Backup (Mandatory Safety Step):**
   * Take a manual **Boot Volume Backup** in the OCI Console so you have an instant rollback point if a patch breaks the OS or application.
2. **Check Available Updates & Apply Patches:**
   ```bash
   # Check available security updates (Oracle Linux / RHEL)
   sudo dnf check-update --security

   # Apply security patches (or full update)
   sudo dnf update --security -y
   ```
3. **Reboot If Kernel Was Updated:**
   * Check if a reboot is required (`sudo needs-restarting -r`), reboot cleanly during the approved maintenance window, and monitor boot via OCI Console.
4. **Post-Patch Verification:**
   * Verify SSH access, check OS version/kernel (`uname -r`), confirm `df -h` / `top` look healthy, and confirm with the application team that services are running properly.




## 12. Have You Worked With DR (Disaster Recovery)? How Do You Create a DR in OCI?

### 1. Honest Experience Framing (Your Exact Role)
* *"In my current role, full DR architecture design and failover drills are handled by our senior engineers. My day-to-day contribution to DR readiness is managing **scheduled and manual Block Volume backups** according to team procedures. However, I understand the complete end-to-end architecture for setting up **Cross-Region Disaster Recovery in OCI**."*

### 2. How to Create a Cross-Region DR Setup in OCI (5 Core Steps)

1. **Choose a Secondary DR Region:**
   * Select a geographically separate OCI Region (for example, **Primary Region: Mumbai** -> **DR Region: Hyderabad**) so a regional outage doesn't affect both sites.

2. **Replicate Storage Across Regions (Data Layer):**
   * **Block & Boot Volumes:** Enable **Cross-Region Asynchronous Block Volume Replication** (or **Cross-Region Backup Copy**) from Mumbai to Hyderabad so disk data stays continuously synced in the background.
   * **Object Storage:** Configure **Cross-Region Bucket Replication** so backups, logs, and static files replicate automatically to a bucket in the DR region.

3. **Prepare Compute & Network Infrastructure in the DR Region:**
   * **Networking:** Create a matching **VCN, Subnets, Route Tables, Gateways, and Security Lists/NSGs** in the DR region (best automated using **Terraform** with a `dr.tfvars` file so the network matches Primary identically).
   * **Compute Readiness (Pilot Light / Warm Standby):** Copy hardened **Custom Images** to the DR region so standby Compute instances are either pre-provisioned in a `STOPPED` state (Pilot Light) or can be launched immediately from the replicated Boot/Block Volumes during a failover.

4. **Configure DNS / Traffic Failover (OCI DNS Traffic Management):**
   * Set up an **OCI DNS Traffic Management Steering Policy** (**Failover Policy**) with **Health Checks** pointing to your Primary Region endpoint (Priority 1) and DR Region endpoint (Priority 2)—so traffic automatically routes to the DR region if Primary becomes unreachable.

5. **Run Periodic DR Failover Drills (Validation):**
   * Test the DR setup without impacting production by activating the replicated volumes in the DR region, booting the standby VMs, verifying application connectivity, and documenting **RPO (data loss window)** and **RTO (recovery time)**.



## 13. How Do You Migrate Workloads from OCI to Azure?

### 1. Honest Opening Statement
* *"I haven't executed a full production OCI-to-Azure cloud migration yet, as cross-cloud migrations are led by senior architects. However, based on my knowledge of OCI and the OCI-Azure Interconnect, I understand the complete step-by-step migration workflow across networking, compute, and storage."*

### 2. Step-by-Step OCI-to-Azure Migration Workflow (5 Phases)

#### Phase 1: Assessment & Target Azure Foundation
1. **Inventory & Dependency Mapping:** Export a complete CSV inventory of OCI Compute instances (vCPUs, RAM, OS), Block Volumes, databases, and firewall rules using **OCI Cloud Shell CLI**.
2. **Build Target Azure Network:** Provision the Azure **VNet**, subnets, **NSGs**, and matching VM sizes (e.g., mapping OCI `VM.Standard.E4.Flex` to Azure `D-series` VMs) using Terraform.
3. **Establish Private Connectivity (Optional for Large Data):** Set up **OCI-Azure Interconnect (FastConnect + ExpressRoute)** so terabytes of VM disks and databases migrate privately at high speed without crossing the public internet.

#### Phase 2: VM / Compute Migration (2 Common Approaches)
* **Option A: Azure Migrate (Agent-Based Replication — Minimal Downtime):**
  * Treat the OCI Compute instances just like physical/remote servers by installing the **Azure Migrate Mobility Agent** inside the OCI Linux/Windows VMs.
  * Azure Migrate continuously replicates disk changes over the network into Azure Managed Disks, lets you run a **Test Migration**, and then executes a final cutover with minimal downtime.
* **Option B: Custom Image Export (`QCOW2` / `VMDK` -> `VHD`):**
  * Create a **Custom Image** of the OCI Compute instance -> Export it to an **OCI Object Storage bucket** (`QCOW2` or `VMDK` format).
  * Download/convert the image to fixed-size **`VHD`** format (`qemu-img convert`), upload it to **Azure Blob Storage**, create an **Azure Managed Image**, and launch the Azure VM.

#### Phase 3: Storage & Data Migration
* **Object Storage -> Azure Blob Storage:** Use **`rclone`** or **`AzCopy`** (configured with OCI S3-compatible API keys and an Azure SAS token) on a transfer VM to sync buckets directly into Azure Blob containers.
* **Block Volume Data:** Either migrate via Azure Migrate disk replication or sync files directly over FastConnect using `rsync` / `robocopy`.

#### Phase 4: Database Migration
* Use **Azure Database Migration Service (DMS)** or native database replication (e.g., MySQL replication / `mysqldump` or Oracle Data Guard/GoldenGate) to sync data to Azure before cutover.

#### Phase 5: Cutover, DNS Switch & Validation
1. Stop writes on the OCI source application -> Run final delta sync -> Start the Azure VMs/services.
2. Update **DNS records** (lowering TTL beforehand) to point user traffic to the new Azure Load Balancer / Public IP.
3. Validate application functionality, monitor Azure metrics, keep OCI instances `STOPPED` as a fallback for a few days, and then decommission OCI resources.




## 14. How Do You Do Migration Planning?

### Phase 1: Discovery & Assessment (Know What You Have)
1. **Resource Inventory (OCI Cloud Shell CLI):**
   * Export a full CSV report of all source Compute instances (shapes, vCPUs, RAM, OS versions), Block Volumes (size, IOPS/VPUs), Object Storage buckets, and firewall rules.
2. **Application & Network Dependency Mapping:**
   * Check which VMs talk to which databases or external APIs (using **VCN Flow Logs** and Security Lists) so dependent servers migrate together in the same wave.
3. **Define RPO, RTO & Downtime Window:**
   * Confirm with the application team and senior engineers how much downtime is acceptable during cutover (**RTO**) and acceptable data lag (**RPO**), and schedule an approved maintenance window.


### Phase 2: Target Architecture & Strategy Design (6 Rs)
1. **Choose the Migration Strategy:**
   * **1. Rehost (Lift-and-Shift):** Move VMs and applications as-is to the target cloud without code changes (using replication agents like Azure Migrate or Custom Image export/import). *Fastest and most common for infrastructure migrations.*
   * **2. Replatform (Lift-Tinker-and-Shift):** Make minor cloud optimizations during the move without changing core architecture (e.g., migrating self-managed MySQL on a VM to a managed cloud database service).
   * **3. Refactor / Re-architect:** Redesign the application from scratch to become cloud-native (e.g., breaking a monolithic app into microservices, containers/Kubernetes, or serverless functions).
   * **4. Repurchase (Drop-and-Shop):** Replace an existing self-hosted application with a commercial SaaS product (e.g., moving from a self-hosted CRM/email server to Salesforce or Microsoft 365).
   * **5. Retain (Revisit Later):** Keep certain workloads in the source environment because they have strict compliance rules, unsupported legacy OS dependencies, or are scheduled for replacement soon.
   * **6. Retire:** Decommission and shut down unused or obsolete servers/applications discovered during the inventory phase—saving migration effort and cloud costs immediately.

2. **Build Target Infrastructure (via Terraform):**
   * Provision the destination VNet/VCN, subnets, non-overlapping CIDRs, security rules (NSGs), and matching VM sizes using **Terraform** so the target environment is clean and repeatable.
3. **Plan Network Transfer & Security:**
   * Set up private connectivity (like **OCI-Azure FastConnect / ExpressRoute** or Site-to-Site VPN) for large data transfers and ensure encryption in transit.

### Phase 3: Pre-Migration Prep & Pilot Test (Dry Run)
1. **Take Full Pre-Migration Backups:**
   * Create manual **Boot Volume and Block Volume Backups** on the source environment before touching anything.
2. **Lower DNS TTL Early:**
   * Reduce DNS record TTL (e.g., from `3600s` down to `60s`) 24–48 hours before cutover so traffic switches rapidly when DNS is updated.
3. **Run a Pilot / Test Migration (Non-Prod First):**
   * Migrate a non-critical dev/test VM first to validate disk boot, network routing, firewall rules, and application connectivity—and fix any issues before touching production.


### Phase 4: Cutover Execution & Rollback Plan
1. **Final Sync & Cutover:**
   * Put the source application in maintenance mode (stop new writes) -> Run the final incremental disk/database sync -> Start services in the target cloud -> Update DNS records.
2. **Documented Rollback Plan (Safety Net):**
   * Keep the source OCI instances **STOPPED (not terminated)** for 48–72 hours after cutover. If any critical failure occurs in the new environment, simply point DNS back to the source IP and start the original VMs.

### Phase 5: Post-Migration Validation & Cleanup
1. **Health & Performance Verification:**
   * Verify application endpoints, SSL certificates, CPU/Memory/Disk metrics, and configure monitoring alarms in the new environment.
2. **Decommission Old Resources (Cost Control):**
   * Once signed off by the application team and senior engineers, terminate the old source VMs, unattached Block Volumes, and unused gateways so you don't pay double billing.





## 15. What Was Your Network Design in Your Tenancy?

### 1. Honest Context Framing (Current Job vs. Training / Project)
* *"In my current company, the core VCN network was already designed and deployed by our senior engineers—my role there is operational support, such as reviewing Security List rules, checking Route Tables, and troubleshooting connectivity issues."*
* *"However, during my intensive **OCI training and Terraform project**, I designed and built a complete **Hub-and-Spoke network architecture** from scratch."*

### 2. The Network Architecture I Designed (Hub-and-Spoke Topology)

#### A. CIDR Planning & VCN Layout (Non-Overlapping CIDRs)
* **Hub VCN (`10.0.0.0/16`):** Central entry and shared services network.
  * **Public Subnet (`10.0.1.0/24`):** Hosted the **Jump Server (Bastion)** for administrative access.
  * **Private Subnet (`10.0.2.0/24`):** Reserved for internal shared/management utilities.
* **Spoke-1 VCN (`10.1.0.0/16` — App / Workload Tier):**
  * **Private Subnets (`10.1.1.0/24`, `10.1.2.0/24`):** Hosted backend application instances deployed from hardened custom images—completely isolated with **no public IPs and no Internet Gateway**.
* **Spoke-2 VCN (`10.2.0.0/16` — Secondary / Isolated Workload Tier):**
  * **Private Subnet (`10.2.1.0/24`):** Hosted separate backend workloads with non-overlapping IP space.

#### B. Core Gateways & Central Routing (Exact Topology)
* **Dynamic Routing Gateway (DRG v2):** Connected the **Hub VCN** and all **Spoke VCNs** together using VCN Attachments and DRG Route Tables so traffic routes cleanly between the Hub and Spokes.
* **Internet Gateway (IGW):** Attached to the **Hub VCN** (for admin SSH access into the Jump Server in its public subnet) **and** to any **Public Spoke VCN** hosting public-facing subnets (such as web servers or public Load Balancers).
* **NAT Gateway:** Attached **only to the required Private Spoke VCNs/Subnets** so isolated backend instances can pull outbound OS updates and patches safely without allowing any inbound internet traffic.
* **Service Gateway:** Enabled private access to OCI services (like **Object Storage**) without traversing the public internet.

#### C. Security & Access Control (Defense-in-Depth)
* **Jump Server (Bastion) Access Pattern:** Admins never SSH directly into Spoke VMs from the internet—we first SSH into the **Hub Jump Server** (locked down to specific admin IP CIDRs), and from there connect privately via the **DRG** into the Spoke instances.
* **Security Lists & Route Tables:**
  * **Hub Route Table:** Directed `10.1.0.0/16` and `10.2.0.0/16` traffic to the **DRG**, and `0.0.0.0/0` to the **IGW**.
  * **Spoke Route Tables:** Directed `10.0.0.0/16` (Hub traffic) to the **DRG**, and outbound internet (`0.0.0.0/0`) to the **NAT Gateway**.
  * **Spoke Security Lists:** Allowed **Ingress TCP Port 22** strictly from the **Hub Jump Server subnet (`10.0.1.0/24`)** rather than `0.0.0.0/0`.
* **Automated via Terraform:** In my Terraform project, I codified this VCN, subnet, route table, and security list setup into reusable, configuration-driven modules using `.tfvars`, `for_each`, and `dynamic` blocks.




## 16. Why Oracle Recommends Separate Boot Volume & Block Volume (Instead of Putting Everything on Boot Volume)

### 1. Data Survival During VM Termination or OS Rebuilds
* **Separate Block Volume:** If a Compute instance gets corrupted, needs an OS upgrade, or is accidentally terminated, your **Block Volume automatically stays intact**—you simply detach it and attach it to a brand-new VM in seconds with zero data loss.
* **Everything on Boot Volume:** If the OS crashes beyond repair or someone checks *"Delete Boot Volume"* during termination, **both your OS and all your application/database data are wiped together**.

### 2. Zero-Downtime Resizing & Maintenance
* **Separate Block Volume:** You can attach, detach, move, or resize (`GB`) a data Block Volume **online while the VM is running (zero downtime)**—without rebooting the OS.
* **Boot Volume:** Increasing the Boot Volume size requires **stopping/rebooting the Compute instance** and extending root partitions (`oci-growfs`), causing unnecessary application downtime.

### 3. Prevents OS Crash When Application Logs/Data Fill Up the Disk
* **Separate Block Volume:** If an application suddenly generates massive logs or uploads and fills `/data` to `100%`, **the OS root partition (`/`) still has free space**, so SSH continues working and the server stays alive for troubleshooting.
* **Everything on Boot Volume:** If application data fills `/` to `100%`, **the entire Linux OS locks up**, services crash, and SSH sessions can fail.

### 4. Independent Performance Tuning (VPUs/GB) & Cost Control
* **Separate Block Volume:** Databases and heavy apps need high disk speed (**`20` or `30+ VPUs/GB`**), while the OS itself runs fine on standard **Balanced (`10 VPUs/GB`)**. Separating them lets you pay for high IOPS **only** on the data disk—and tune VPUs online anytime.
* **Everything on Boot Volume:** You are forced to pay for higher VPUs across the entire OS + data disk combined.

### 5. Faster, Cleaner Backups & Disaster Recovery
* **Separate Block Volume:** You can apply an aggressive **Gold Backup Policy** (or Cross-Region Replication) strictly to your changing business data on the Block Volume, while backing up the static OS Boot Volume far less frequently—saving backup storage cost and speeding up restores.


##  17. IAM Processes Followed in My Current Company (OCI Admin) & What I Have Done in It


### 1. My Role & Boundary (Clear Framing)
* In our six-member team, **Senior Engineers and the Team Lead** own tenancy-level IAM administration (writing root/compartment policies, creating privileged groups, and approving access requests).
* **My contribution** is working strictly within our least-privilege access boundaries, executing approved routine IAM operational tasks, and running periodic IAM audit checks.

### 2. Core IAM Processes & My Hands-On Contribution in Each

1. **Least-Privilege & Compartment Isolation Process:**
   * **Company Process:** Nobody uses the root Tenancy Administrator account for daily operations; all access is controlled via **IAM Groups** and **Compartment-scoped Policies** (`Dev`, `Prod`, `Network`).
   * **What I Have Done:** Operated strictly within my scoped junior admin permissions, verified compartment boundaries before provisioning or modifying resources, and escalated any cross-compartment or policy-level requirements to senior engineers.

2. **Approval-Driven Onboarding, Offboarding & Access Modification Process:**
   * **Company Process:** Every new user request, group assignment, or permission change requires formal **Team Lead / Senior Engineer approval** before execution, and access is revoked immediately upon role change or exit.
   * **What I Have Done:** Assisted with approved routine user onboarding/offboarding steps—verifying user group memberships, checking compartment visibility, and confirming stale API keys or console access are disabled when someone leaves or moves teams.

3. **Credential, MFA & SSH Key Hygiene Process:**
   * **Company Process:** **Multi-Factor Authentication (MFA)** is mandatory for OCI Console logins, team members must use individual SSH key pairs (never shared `.pem` files), and credentials must never be hardcoded in scripts or VMs.
   * **What I Have Done:** Maintained MFA on my own and assisted users with MFA setup checks, generated/rotated individual SSH key pairs for Compute instances when keys were lost or updated, and used **OCI Cloud Shell** (pre-authenticated) instead of storing local API keys.

4. **Periodic IAM & Access Review Audit Process:**
   * **Company Process:** Regular access reviews are conducted to catch inactive IAM users, ungrouped accounts, or outdated API keys.
   * **What I Have Done:** Ran **OCI CLI + Bash** scripts inside **OCI Cloud Shell** to export IAM user lists, group memberships, MFA status, and API key creation timestamps into `.csv` reports (uploaded to **OCI Object Storage**) for senior engineer review.



## 18. When Subscribing to Another OCI Region for Disaster Recovery (DR) With an Existing Landing Zone, What Gets Replicated Automatically vs. What Must Be Created Manually?


### 1. What Automatically Appears in the DR Region (Global IAM Resources — Zero Effort)
* Because **OCI IAM is a global service** tied to your **Tenancy** (Home Region), subscribing to a secondary region (e.g., `ap-hyderabad-1` alongside `ap-mumbai-1`) automatically makes these available in the DR region without recreating them:
  * **Compartments** (entire compartment hierarchy)
  * **IAM Users, IAM Groups & Dynamic Groups**
  * **IAM Policies** (unless a policy explicitly restricts `request.region = 'ap-mumbai-1'`)
  * **Tag Namespaces & Defined Tags**
  * **Tenancy-Level Cost Budgets**


### 2. What Does NOT Replicate Automatically (Must Be Created in DR Region — Ideally via Terraform)

*(All infrastructure resources in OCI are **Regional** and start completely empty in a newly subscribed region:)*

1. **Networking Landing Zone Components:**
   * **VCNs & Subnets** (must use **non-overlapping CIDR blocks** if peering Primary and DR regions via DRG Remote Peering!)
   * **Gateways:** Internet Gateway (IGW), NAT Gateway, Service Gateway, and a local **DRG** in the DR region
   * **Route Tables, Security Lists & Network Security Groups (NSGs)**
   * **Load Balancers** (Public/Private ALBs or NLBs) and **WAF Policies**

2. **Compute & Application Infrastructure:**
   * **Compute Instances** (not pre-created in Pilot Light/Warm DR until failover, or launched via Instance Pools / Terraform during DR)
   * **Custom Images** (must be exported/copied to the DR region first before launching VMs from them)
   * **OCI Bastion Service** / Hub Jump Server

3. **Security, Observability & Governance:**
   * **OCI Vault & Customer-Managed Keys (CMKs):** Vaults are regional—you must create a DR Vault/Key (or configure **Cross-Region Vault Key Replication**) so encrypted backups can be decrypted in DR!
   * **Service Limits / Quotas:** Newly subscribed regions often start with default or lower OCPU/storage limits—you must request **Service Limit increases** in the DR region beforehand.
   * **Monitoring Alarms, Events Rules & Notification Topics:** Regional alarms and events must be recreated in the DR region.


### 3. Storage & Data Replication (Must Be Explicitly Configured Across Regions)
* **Block & Boot Volumes:** Configure **Cross-Region Backup Replication** inside your Backup Policy (e.g., Mumbai -> Hyderabad) so backups automatically copy to DR.
* **Object Storage Buckets:** Create the target bucket in the DR region first, then enable **Cross-Region Object Replication Policy** on the source bucket.
* **File Storage (FSS):** Create the target File System in DR and configure **Cross-Region FSS Replication**.
* **Databases (Autonomous DB / Base DB):** Enable **Cross-Region Data Guard (Autonomous Data Guard)** to continuously replicate redo logs to a Standby DB in the DR region.


### 4. Quick Summary Table (Interview Cheat Sheet)

| Category | Automatically Available in DR Region? | How We Handle It in Practice |
| :--- | :--- | :--- |
| **Compartments, Users, Groups, Policies, Tags** | **Yes (Global IAM)** | Automatically synced across all subscribed regions. |
| **VCN, Subnets, Gateways, Route Tables, NSGs/SLs** | **No (Regional)** | Provisioned via reusable **Terraform Landing Zone modules** with non-overlapping CIDRs. |
| **Compute VMs, Load Balancers, Alarms, Vaults** | **No (Regional)** | Provisioned via **Terraform** (and Vault keys replicated cross-region). |
| **Block/Boot Backups, Object Storage, FSS, DBs** | **No (Requires Explicit Replication)** | Enable **Cross-Region Backup/Object/FSS Replication** and **Cross-Region Data Guard**. |




## 19. How Do You Log In to Your Company's OCI Servers from the Office and from Home?

### 1. Core Security Rule First (Why Direct Public SSH Is Never Allowed)
* In our company, production and private workload VMs sit inside **Private Subnets** with **no Public IPs**—so direct SSH (`0.0.0.0/0` on Port `22`) from the internet is completely blocked.
* Every admin uses their **own individual SSH key pair** (never a shared `.pem` file), and access goes through a controlled gateway (**Jump Server / Bastion Host**).
* *(How a Single Bastion Server Supports Multiple Keys: Each admin keeps their own `.pem` private key on their laptop, while each admin's `.pub` public key is added as a separate line inside `~/.ssh/authorized_keys` on the single Bastion Server—so one person's access can be revoked anytime without affecting others.)*

### 2. Logging In from the Company Office (On-Premises / Corporate Network)
1. **Corporate Network Exit (Static Office Public IP):**
   * When working from the office, all outbound internet traffic exits through our **corporate firewall/proxy** using the company's **approved static Public IP range** (which is already allow-listed in our OCI Jump Server's **Security List / NSG** on TCP Port `22`—or connected privately via **Site-to-Site VPN / FastConnect**).
2. **Step 1 — SSH into the Jump Server / Bastion Host:**
   * From my terminal, I first connect to the **Jump Server** inside our central Hub VCN using my personal SSH private key:
     ```bash
     ssh -i ~/.ssh/my_oci_key.pem opc@<Jump_Server_IP>
     ```
3. **Step 2 — Hop from Jump Server to the Private Target Server:**
   * From the Jump Server (using SSH Agent Forwarding `ssh -A` so my private key is never stored on the Jump Server disk), I SSH into the private backend VM over OCI's internal network:
     ```bash
     ssh opc@<Private_VM_IP>
     ```

### 3. Logging In from Home (Remote / Work-From-Home Setup)
1. **Connect to Company Corporate VPN First (Mandatory Security Gate):**
   * Because my home broadband IP is dynamic and **not** allow-listed in OCI Security Lists, I **cannot** reach the OCI Jump Server directly from my home internet.
   * First, I connect to our **Company Corporate VPN** (such as **Cisco AnyConnect / FortiClient / OpenVPN**, authenticated with my corporate credentials + **MFA**). Once connected, my laptop is routed through the company's secure network and receives the **corporate VPN egress IP** that OCI trusts.
2. **Step 2 — SSH to Jump Server -> Private Target Server (Same Two-Hop Flow):**
   * Once the Corporate VPN is active, I follow the exact same secure two-step login:
     1. SSH into the **Hub Jump Server** (`ssh -A -i ~/.ssh/my_oci_key.pem opc@<Jump_Server_IP>`)—or establish an **OCI Bastion Service** port-forwarding session via the OCI Console/CLI.
     2. Hop from the Jump Server into the **Private Subnet Compute VM** (`ssh opc@<Private_VM_IP>`).





