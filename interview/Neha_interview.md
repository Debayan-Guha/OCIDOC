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
  





