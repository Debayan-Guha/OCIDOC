### 1. Suppose We Have 2 Report Files — One in a Public Bucket and One in a Private Bucket — and We Need to Share Both With a Client. How Will You Do It?
### 2. A User Downloads a Report from the DB — Previously It Took 5 Minutes, Now It Takes 5 Hours. What Are the Possibilities?
### 3. RTO vs RPO
### 4. How Do You Create an Exception for Non-Compliant Resources in OCI? (Who Approves & How It Is Implemented)






---




## 1. Suppose We Have 2 Report Files — One in a Public Bucket and One in a Private Bucket — and We Need to Share Both With a Client. How Will You Do It?


### 1. File in a Public Bucket -> Share Direct Object URL
* **How It Works:** Because the bucket has **Public (Read-Only by default)** visibility enabled, every object inside it already has an openly accessible HTTPS URL.
* **Steps:**
  1. Go to **OCI Console -> Storage -> Buckets -> Open the Public Bucket**.
  2. Click the **three-dots menu (`⋮`)** next to the report file (e.g., `report_public.csv`) -> Select **View Object Details**.
  3. Copy the **URL Path (URI)** (e.g., `https://objectstorage.<region>://<namespace>/b/<bucket>/o/report_public.csv`).
  4. Send that URL directly to the client—they can download it immediately without any login credentials.


### 2. File in a Private Bucket -> Create a Pre-Authenticated Request (PAR)
* **How It Works:** We **never** convert a Private Bucket into a Public Bucket just to share a file. Instead, we generate a **Pre-Authenticated Request (PAR)**—a temporary, unique HTTPS link scoped strictly to that single report file with an expiration date/time.
* **Steps:**
  1. Go to **OCI Console -> Storage -> Buckets -> Open the Private Bucket**.
  2. Click the **three-dots menu (`⋮`)** next to the private report file (e.g., `report_private.csv`) -> Select **Create Pre-Authenticated Request**.
  3. Configure the PAR settings:
     * **Name:** Give a descriptive name (e.g., `Client-Report-Download`).
     * **Pre-Authenticated Request Target:** Select **Object** (so access is restricted *only* to that single file, not the entire bucket).
     * **Access Type:** Select **Permit object reads** (read-only download).
     * **Expiration:** Set an exact expiration date and time (e.g., expires in **24 hours** or **7 days**).
  4. Click **Create Pre-Authenticated Request** -> **Copy the generated PAR URL immediately** *(OCI displays it only once!)* and share it with the client.


## 2. A User Downloads a Report from the DB — Previously It Took 5 Minutes, Now It Takes 5 Hours. What Are the Possibilities?

### 1. OCI Infrastructure & Storage Bottlenecks (What I Check First as OCI Admin)

1. **Block Volume I/O Throttling (IOPS / Throughput Ceiling):**
   * **Possibility:** The database Block Volume is hitting its maximum **IOPS or Throughput limit** (e.g., stuck on `10 VPUs/GB` Balanced tier while heavy report reads are running), or an **automated Block Volume Backup** is running simultaneously and competing for disk I/O.
   * **How to Check:** Check OCI **Block Volume Metrics** (`VolumeThrottledIOs`, `VolumeReadOps`, `VolumeReadThroughput`) and run `top` inside the VM to see if **I/O Wait (`%wa`)** is high.

2. **CPU or Memory (RAM) Exhaustion on the DB / App VM:**
   * **Possibility:** The VM running the database or reporting service is starved of **CPU (`100%`)** or **RAM (`> 90%`)**, causing the OS to swap memory to disk (`swap`), which slows down report generation from minutes to hours.
   * **How to Check:** Check OCI **Compute Metrics** (`CpuUtilization`, `MemoryUtilization`) and run `top` / `free -h`.

3. **Network Bandwidth Bottleneck or Routing / Load Balancer Timeout:**
   * **Possibility:**
     * Network throughput is saturated on a low-OCPU VM (in OCI Flexible shapes, **network bandwidth scales linearly with OCPUs**—e.g., `1 OCPU = 1 Gbps`).
     * The download is routing through a **NAT Gateway / VPN / Public Internet** with packet loss, or a **Load Balancer / Proxy** is timing out and retrying large chunks.
   * **How to Check:** Check OCI **Compute Network Metrics** (`NetworksBytesOut`), **VCN Flow Logs** (`REJECT` packets), and test transfer speed.

4. **Disk Space Full (`/` or `/tmp` Near `100%`):**
   * **Possibility:** Database reporting queries write large temporary sort/temp files to `/tmp` or `/var`. If disk space is nearly full (`> 95%`), sorting and file generation slow down drastically.
   * **How to Check:** Run `df -h` inside the VM.


### 2. Database & Application Possibilities (Checked With DBA / App Team)

5. **Massive Growth in Report Data Volume (Unfiltered Date Range):**
   * **Possibility:** Previously the user downloaded 1 week or 1 month of records (`50 MB`), whereas now they are pulling **years of unarchived historical data (`10+ GB`)** without pagination or filters.

6. **Database Locks, Blocking Sessions, or Concurrent Heavy Jobs:**
   * **Possibility:** Another batch job, ETL sync, or `UPDATE`/`DELETE` transaction is **locking the database tables** while the report query is trying to read them—forcing the report to wait for hours.

7. **Missing Index / Execution Plan Degradation (Slow SQL Query):**
   * **Possibility:** A recent schema change, stale database statistics, or missing index caused the database to switch from a fast **Index Scan** to a massive **Full Table Scan** across millions of rows.
  


## 3. RTO vs RPO

### 1. Recovery Time Objective (RTO)
* **Definition:** The maximum acceptable duration of **downtime** after a disaster before services must be fully restored or how fast you need your systems back online after a crash.
* **Key Question:** *"How quickly must the application/workload be back online?"*
* **Focus:** Infrastructure, compute, network provisioning, application startup, DNS switchover, and service availability.
* **Impact:** Affects business operational continuity, SLA commitments, and customer experience.
* **Examples:** If your RTO is 2 hours, your team has exactly 2 hours to get everything up and running after a disaster before it causes unacceptable loss to the business.

### 2. Recovery Point Objective (RPO)
* **Definition:** The maximum acceptable amount of **data loss** measured in time prior to the disaster event or how much data you can afford to lose after a crash.
* **Key Question:** *"How much data (in terms of time) can the business afford to lose?"*
* **Focus:** Data replication frequency, backup schedules, database transaction logs, and storage synchronicity.
* **Impact:** Affects transaction history, financial records, data integrity, and compliance.
* **Examples:** If you back up your database every 4 hours, your RPO is 4 hours. If a server crashes at 3:59 PM right before the 4:00 PM backup, you will lose the last 4 hours of transactions and have to recreate them.




## 4. How Do You Create an Exception for Non-Compliant Resources in OCI? (Who Approves & How It Is Implemented)

### 1. Governance & Approval First (Who Approves an Exception?)
* **Approval Authority:** As a junior OCI Admin, **I never create security or compliance exceptions on my own**.
* **Exception Workflow:**
  1. The application/project team submits a formal exception request explaining the **business justification**, **exact resource OCID**, and **expiration duration** (exceptions must be temporary, never permanent).
  2. The **Security Lead / Team Lead / Senior Architect** reviews the risk and grants written approval (often requiring compensating controls like restricted CIDR ranges or extra monitoring).
  3. Once approved, we apply the exception **narrowly to that specific resource or compartment**—never globally across the whole tenancy.

### 2. Four Technical Ways to Implement a Compliance Exception in OCI (With Clear Real-Life Examples)

#### 1. OCI Cloud Guard — Dismissing a Single Problem (Instead of Turning Off the Whole Security Rule)
* **Simple Real-Life Example:**
  * Your company's security rule says: *"No Object Storage bucket should be Public."*
  * However, the marketing team needs **one specific bucket** (`website-images`) to be Public so customers can see logos on the company website.
  * **OCI Cloud Guard** scans the account and flags `website-images` as **Non-Compliant (Problem)**.
* **How We Handle It:**
  * We do **NOT** turn off the *"Public Bucket Detector Rule"* for the whole company (otherwise, if someone accidentally makes a backup bucket public tomorrow, Cloud Guard wouldn't catch it).
  * Instead, we open that **one single problem** for `website-images` in Cloud Guard, click **Dismiss**, and write the **Approval Ticket ID** in the comment. Now Cloud Guard ignores *only* `website-images` while still protecting every other bucket in OCI.

#### 2. Dedicated Exception Compartment (Putting Risky Workloads in a Separate Room)
* **Simple Real-Life Example:**
  * Normally, your `Prod` compartment strictly blocks legacy protocols or old software versions.
  * Suppose one old billing application requires an older OS or special access rule for 2 months until it is upgraded.
* **How We Handle It:**
  * Instead of relaxing security rules inside your main `Prod` compartment (which would weaken security for all 15–20 production VMs), we create a separate **Compartment** called `Legacy-Exceptions` and put **only that one VM** inside it.
  * That way, the special rule applies *only* inside `Legacy-Exceptions`, and your main `Prod` compartment stays 100% locked down.

#### 3. Tag-Based IAM Policy Exception (Giving a "VIP Pass" Sticker to One Resource)
* **Simple Real-Life Example:**
  * Normally, your IAM policy blocks developers from deleting or modifying production resources, or requires every VM to follow a strict naming/backup rule.
  * Suppose one specific test VM needs an exception so a senior developer can modify it during a migration.
* **How We Handle It:**
  * Only an authorized admin/lead puts a special **Defined Tag** (like `Exception = Approved-Ticket101`) onto that **one VM** (like sticking a VIP pass on it).
  * The IAM Policy says: *"Allow this action ONLY if the resource has the tag `Exception = Approved-Ticket101`."* Any VM without that tag is still blocked.

#### 4. Dedicated NSG on One VM (Opening a Door for One Person Instead of the Whole Building)
* **Simple Real-Life Example:**
  * Normally, your subnet's **Security List** blocks external vendor access (for example, Port `8443` is closed for all 10 VMs in that subnet).
  * Suppose an external vendor needs temporary access on **Port `8443`** to **only VM-3** to troubleshoot an application.
* **How We Handle It:**
  * We do **NOT** open Port `8443` on the subnet's **Security List** (because that would open Port `8443` on all 10 VMs in that subnet!).
  * Instead, we create a dedicated **Network Security Group (NSG)** that opens Port `8443` **strictly from the vendor's single IP (`203.0.113.25/32`)**, and attach that NSG **only to VM-3's VNIC**. Once the vendor finishes, we remove the NSG.

### 3. Periodic Review & Expiration (Closing the Exception)
* Every approved exception is logged with an **expiry date** and reviewed during our periodic **OCI Cloud Shell CLI / Cloud Guard audit** so temporary exceptions are removed as soon as they are no longer needed.



