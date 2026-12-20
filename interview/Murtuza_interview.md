## 1. Troubleshooting Scenarios OCI Compute 

### Scenario 1: Lost SSH Private Key for a Running Compute Instance

* **How to Identify:**
  * SSH fails with `Permission denied (publickey)` because the `.pem` private key file was lost or deleted, and OCI does not store private keys for re-download.

* **Method 1: Instance Console Connection (GRUB Maintenance Mode)**
  * **What it is:** Connecting directly to the VM's serial boot screen via OCI Cloud Shell to reset the SSH key without removing any disks.
  * **How it works:**
    1. Create a **Console Connection** in OCI Console -> Launch **Cloud Shell Connection** -> **Reboot** the VM.
    2. Press `e` at the **GRUB boot menu**, add `rd.break` to the `linux` line, and press `Ctrl + X` to enter maintenance mode.
    3. Remount `/sysroot` (`mount -o remount,rw /sysroot` -> `chroot /sysroot`), paste your new `.pub` key into `/home/opc/.ssh/authorized_keys`, run `restorecon -Rv /home/opc/.ssh`, and `reboot`.
  * **When to use:** You have **only 1 VM** available and don't want to detach volumes.

* **Method 2: Boot Volume Detach & Attach to Helper VM**
  * **What it is:** Moving the locked VM's boot disk onto a second working Linux VM to edit the SSH key file safely.
  * **How it works:**
    1. **Stop** the locked VM -> **Detach** its **Boot Volume**.
    2. **Attach** that Boot Volume as a secondary Block Volume to a working **Helper VM** (in the same Availability Domain).
    3. Mount the disk (`mount /dev/sdb3 /mnt`), append your new `.pub` key to `/mnt/home/opc/.ssh/authorized_keys`, unmount, re-attach as the original VM's **Boot Volume**, and **Start** the VM.
  * **When to use:** **GRUB is password-protected**, or you already have a second Linux VM available for easier file editing.



### Scenario 2: OS CPU / Memory Bottleneck (Need to Increase OCPUs / RAM)

* **Option 1: Increase OCPUs Only (CPU Bottleneck)**
  * **How to Identify:**
    * OCI **CPU Utilization** stays above `85–90%`, and `uptime` load average is consistently higher than `nproc` (total vCPUs), while `free -h` shows plenty of available RAM.
  * **How to Solve:**
    1. Confirm approval, then **Stop** the VM (changing shape requires downtime).
    2. Go to **More Actions -> Edit -> Edit Shape** -> Increase **OCPUs** (e.g., `1` -> `2` or `4` OCPUs) while keeping Memory the same -> **Save Changes**.
    3. **Start** the VM and verify with `nproc` and OCI CPU Metrics.
  * **When to use:** The workload is compute-heavy (e.g., high API requests, compilation) and RAM is not the bottleneck. *(Note: On x86 Flexible shapes, `1 OCPU = 2 vCPUs`.)*

* **Option 2: Increase Memory / RAM Only (Memory Bottleneck)**
  * **How to Identify:**
    * OCI **Memory Utilization** stays above `90%`, and `free -h` shows `available` RAM near `0` with heavy Swap usage, while CPU Utilization stays normal (`< 50%`).
  * **How to Solve:**
    1. Confirm approval, then **Stop** the VM.
    2. Go to **More Actions -> Edit -> Edit Shape** -> Keep OCPUs the same and increase **Memory (GB)** (e.g., `8 GB` -> `16 GB` or `32 GB`) -> **Save Changes**.
    3. **Start** the VM and verify with `free -h` and OCI Memory Metrics.
  * **When to use:** The workload is memory-heavy (e.g., Java/Spring Boot heap, caching) or hitting Out-Of-Memory (`OOMKilled`) errors. *(Note: Flexible shapes allow up to `64 GB RAM per OCPU`.)*


### Scenario 3: Instance Stuck / Unresponsive in Console (Reboot vs. Force Stop)

* **Option 1: Graceful Reboot (First Choice)**
  * **How to Identify:**
    * The application stops responding, SSH hangs or times out, and OCI **Compute Metrics** show CPU stuck at `100%` or flatlined at `0%`, while **Work Requests** show no ongoing OCI maintenance or backup job.
  * **How to Solve:**
    1. Confirm approval from your senior engineer or team lead before rebooting any production VM.
    2. In the OCI Console -> Compute Instance -> Click **Reboot** (sends a clean ACPI shutdown signal so the OS closes files and services safely).
    3. Verify the instance returns to `RUNNING`, SSH connects normally, and CPU/Memory metrics stabilize.
  * **When to use:** Always try this **first** when a VM is unresponsive, as it prevents filesystem corruption.

* **Option 2: Force Stop & Start (Only If Graceful Reboot Hangs)**
  * **How to Identify:**
    * After clicking **Reboot** or **Stop**, the instance stays stuck in the `STOPPING` state for more than `10–15 minutes` because the OS kernel is completely frozen and ignoring shutdown signals.
  * **How to Solve:**
    1. Inform your senior engineer that the graceful reboot is hung in `STOPPING`.
    2. In the OCI Console -> Click **Reboot / Stop -> Force Stop** (performs a hard power-off, equivalent to unplugging the power cable).
    3. Once the status turns `STOPPED`, click **Start** to boot the VM back up.
    4. Verify the instance reaches `RUNNING`, SSH works, and check with the app/Linux team that services recovered cleanly.
  * **When to use:** **Last resort only** when a graceful reboot fails to stop a frozen VM. *(Note: Never delete or terminate—use **Force Stop** so Boot Volume data is preserved.)*



### Scenario 4: Compute Instance Accidentally Terminated or OS Corrupted (Recovery via Boot Volume Backup)

* **How to Identify:**
  * A Compute instance is accidentally **Terminated** (with its Boot Volume deleted) or suffers severe OS/patch corruption during maintenance and fails to boot normally.

* **How to Solve:**
  1. Confirm the incident with your senior engineer/team lead and locate the latest healthy **Boot Volume Backup** (`AVAILABLE` state) in **OCI Console -> Storage -> Boot Volume Backups**.
  2. Click **Create Boot Volume** (or **Create Instance** directly from the backup), selecting the **same Availability Domain, VCN, Subnet, and Private IP** so network rules and DNS entries remain unchanged.
  3. Attach any existing data **Block Volumes** back onto the newly restored Compute instance.
  4. Verify the restored VM reaches `RUNNING`, SSH connects normally, and check OCI Monitoring metrics.
  * **When to use:** Recovering a deleted or unbootable Compute instance back to its last known good state.









## 2. Main Components of Oracle Cloud Infrastructure (OCI)

* **1. Physical Infrastructure (High Availability)**
  * **Regions:** Geographic locations (e.g., Mumbai, Hyderabad) hosting OCI data centers.
  * **Availability Domains (ADs):** Isolated, fault-tolerant data centers within a Region with independent power, cooling, and networking.
  * **Fault Domains (FDs):** Three logical hardware groupings inside each AD (separate racks/power) to protect VMs from hardware-level failures.

* **2. Identity & Access Management (IAM)**
  * **Tenancy:** The root OCI account container holding all cloud resources.
  * **Compartments:** Logical folders used to organize resources and isolate access/billing (e.g., `Dev`, `Prod`, `Network`).
  * **Users, Groups & Policies:** Identities assigned to groups and governed by human-readable **Policies** (`Allow group X to manage Y in compartment Z`).

* **3. Compute**
  * **Compute Instances (VMs & Bare Metal):** Flexible virtual machines (`VM.Standard.E4.Flex`, `A1.Flex`) and dedicated physical servers.
  * **Platform & Custom Images:** OS templates used to provision VMs, including hardened custom images pre-configured with app components.
  * **Instance Console Connections:** Serial console access to troubleshoot boot failures or GRUB maintenance mode when SSH is unreachable.

* **4. Storage**
  * **Boot Volumes:** System disks storing the OS image and boot files for a Compute instance.
  * **Block Volumes:** Detachable, persistent network disks attached to VMs with tunable performance tiers (**VPUs/GB**) and scheduled/manual backups.
  * **Object Storage:** Scalable, unstructured storage organized into **Buckets** for backups, logs, static files, and Terraform remote state.
  * **File Storage (FSS):** Shared NFS file system mountable across multiple Compute instances simultaneously.

* **5. Networking (VCN & Connectivity)**
  * **VCN & Subnets:** Software-defined private network segmented into **Public** and **Private Subnets** with planned CIDR blocks.
  * **Gateways:**
    * **Internet Gateway (IGW):** Bidirectional internet access for public subnets.
    * **NAT Gateway:** Outbound-only internet access for private subnets (e.g., OS updates/patches).
    * **Service Gateway:** Private access to OCI services (like Object Storage) without traversing the public internet.
    * **Dynamic Routing Gateway (DRG):** Virtual router connecting multiple VCNs (Hub-and-Spoke) or on-premises networks (VPN/FastConnect).
  * **Routing & Firewalls:** **Route Tables** (control outbound traffic paths), **Security Lists** (subnet-level firewall rules), and **Network Security Groups / NSGs** (VNIC-level firewall rules).

* **6. Monitoring & Operations**
  * **OCI Monitoring (Metrics & Alarms):** Tracks CPU, Memory, Disk I/O, and Network health, firing alarms when thresholds breach.
  * **OCI Notifications (Topics & Subscriptions):** Delivers real-time alerts via Email or messaging channels when alarms or events trigger.
  * **OCI Events & Logging:** Captures resource state changes and centralizes system/audit logs.

* **7. Security & Automation**
  * **OCI Vault:** Manages encryption keys (Master Encryption Keys) and secrets securely.
  * **Terraform / Resource Manager:** Automates repeatable, configuration-driven infrastructure provisioning across OCI services.
 


## 3. Difference Boot vs Block Volume

| Feature | Boot Volume | Block Volume |
| :--- | :--- | :--- |
| **Primary Purpose** | Stores the **Operating System (OS)** and boot files required to start the Compute instance. | Stores **application data, databases, backups, and logs** separately from the OS. |
| **Creation** | Created **automatically** when you launch a Compute instance from an image. | Created **separately** by you and manually attached to one or more Compute instances. |
| **Requirement** | **Mandatory** — every Compute instance must have one Boot Volume to boot up. | **Optional** — a Compute instance can run with zero or multiple attached Block Volumes. |
| **Default Size** | Starts at **`46.6 GB`** for Linux images (`256 GB` for Windows) and can be increased up to `32 TB`. | Configurable from **`50 GB` up to `32 TB`** at creation (and expandable anytime). |
| **Detaching / Moving** | Can only be detached **after stopping** the Compute instance (commonly used for key/OS recovery). | Can be attached and detached **online (zero downtime)** while the VM is running (after `umount`). |
| **Multi-Attach** | **1-to-1 only** — attached to a single Compute instance as its root disk. | Supports **Multi-Attach** (can be attached to multiple VMs simultaneously in read/write or read-only mode). |


## 4. Hub-and-Spoke Model 

### 1. What It Is (In Simple Words)
* The **Hub-and-Spoke model** is a centralized network design where we have **one central Hub VCN** and multiple isolated **Spoke VCNs** (hosting our backend applications and databases), all connected through a **Dynamic Routing Gateway (DRG)**.
* **For security purposes**, we do not want our Spoke VCNs to be directly reachable from the public internet (no direct SSH from outside). Instead, the **Hub acts as the central gateway**—so for any SSH access, troubleshooting, or maintenance, we first connect to a **Jump Server (Bastion)** inside the Hub VCN, and from there we connect to the private Spoke VMs through the DRG.


### 2. How Each Part Works
* **Hub VCN (Central Unit):** Contains the public subnet with the **Jump Server**, an **Internet Gateway** (for admin access into the Jump Server).
* **Spoke VCNs (Isolated Workloads):** Completely **private networks** with no Internet Gateway and no public IPs—keeping backend servers hidden from outside attacks—and using a **NAT Gateway** (either local or shared via the Hub) only for safe outbound OS updates and patches.
* **DRG (Dynamic Routing Gateway):** Acts as the central router connecting the Hub VCN and all Spoke VCNs together.
* **Non-Overlapping CIDRs:** Each VCN (`Hub`, `Spoke-1`, `Spoke-2`) uses a unique IP range (e.g., `10.0.0.0/16`, `10.1.0.0/16`, `10.2.0.0/16`) so the DRG can route traffic cleanly without IP conflicts.

### 3. Why We Use It
* **Better Security:** Backend Spoke VMs are never exposed to the internet; every connection must pass through the controlled Hub.
* **Centralized Management & Lower Cost:** Instead of creating separate Jump Servers and NAT Gateways in every VCN, we manage them in one central Hub and share them across all Spokes.



## 5. One Spoke VCN Is Compromised — How Do You Protect the Other Spokes?

### Step 1: Immediate Containment (Block Lateral & Outbound Traffic)
1. **Isolate at the DRG (Fastest Kill-Switch):** Go to **Networking -> DRG -> VCN Attachments** and either **detach** the compromised Spoke or remove routes to other Spoke CIDRs (`Spoke-2`, `Spoke-3`) and the Hub in its **DRG Route Table**.
2. **Lock Down Security Lists / NSGs:**
   * **Compromised Spoke:** Remove all **Egress rules** (stops outbound scanning) and restrict **Ingress** strictly to a forensic Jump Server IP.
   * **Healthy Spokes:** Confirm Security Lists/NSGs block all ingress traffic from the compromised Spoke's CIDR.
3. **Cut Off Internet / NAT Access:** Remove the compromised Spoke's route to the Hub's **NAT Gateway** to block external Command-and-Control (C2) communication or data exfiltration.

### Step 2: Preserve Evidence & Escalate
* **Do NOT terminate the compromised VM** (wipes forensic evidence).
* Create **Boot/Block Volume Backups** (snapshots), collect **VCN Flow Logs** to trace lateral connection attempts, and **escalate immediately to the senior engineer and security team**.



## 6. What is tfvars file ? Difference between variables and parameter

* **`.tfvars` File:**
  * A configuration file (like `dev.tfvars` or `prod.tfvars`) that contains all the **environment-specific input values** (such as CIDR blocks, VM shapes, and OCIDs) needed to provision resources without changing the main `.tf` code.

* **Variables (`variables.tf`):**
  * **Input placeholders** declared in `variables.tf` that accept and store values passed from `.tfvars` or CLI flags so the code stays dynamic and reusable.

* **Parameters (or Arguments):**
  * The **actual settings/values passed into a resource or module block** (e.g., `shape = var.instance_shape` or `cidr_block = "10.0.0.0/16"`) that define how Terraform creates that resource.



## 7. OCI Cloud Shell Operational Automation & Reporting Topics

### Part A: Operational CSV Audit & Inventory Reports (Uploaded to Object Storage)
1. **Compute Instance Inventory & State Report:** Exporting instance names, lifecycle states (`RUNNING` / `STOPPED`), shapes, OCPUs, memory, and Private/Public IPs across compartments into CSV.
2. **Block Volume & Attachment Audit Report:** Listing all Block Volumes with size (`GB`), performance tier (`VPUs/GB`), attachment status (`ATTACHED` vs. unattached/orphaned), and linked VM name into CSV.
3. **Backup Compliance & Status Report:** Exporting recent **Boot Volume & Block Volume Backup** timestamps, backup types (`MANUAL` / `SCHEDULED`), and states (`AVAILABLE` / `FAILED`) into CSV for daily/weekly checks.
4. **Network & Security Rule Audit Report:** Dumping **Security List** and **NSG** ingress/egress rules (source CIDRs, protocols, open ports) into CSV to spot overly open ports like `0.0.0.0/0` on port `22`.
5. **IAM User & Access Audit Report:** Listing IAM users, group memberships, MFA status, and API key creation dates into CSV for security reviews.


### Part B: Action-Based Operational Automations (By Resource OCID)
6. **Automated Monitoring Alarm Provisioning:** Using **OCI CLI + Bash** (or Terraform `for_each`) to attach standardized CPU, Memory, and Disk I/O alarms (`oci monitoring alarm create`) directly to specific resource OCIDs (`resourceId = "<OCID>"`), linking them to **OCI Notification Topics**, and exporting the alarm summary to CSV.
7. **Automated Scheduled Start/Stop for Non-Prod VMs (Cost Optimization):** Running an OCI CLI script that reads a list of Dev/Test instance OCIDs (or specific tags) to stop idle VMs after business hours and start them in the morning, logging the execution status to CSV.
8. **Automated Tagging & Policy Assignment:** Applying standardized **Defined Tags** (like `Environment`, `Owner`, `CostCenter`) or attaching **Scheduled Backup Policies** across multiple Compute/Block Volume OCIDs in bulk via OCI CLI.
9. **Automated On-Demand Pre-Change Backups:** Running a pre-maintenance script that takes a list of Block/Boot Volume OCIDs, triggers manual backups (`oci bv backup create`), waits for `AVAILABLE` state, and logs the backup OCIDs to CSV before applying patches or resizes.
10. **Automated Unattached / Orphaned Resource Cleanup Audit:** Identifying unattached Block Volumes, unused Public IPs, or old manual backups past retention dates by OCID, exporting the cleanup candidate list to CSV for senior approval.


### Centralized Delivery & Storage
* **Automatic Upload to OCI Object Storage:** Every script in **OCI Cloud Shell** (`OCI CLI + jq / Bash`) automatically uploads its generated `.csv` report or execution log to a central **OCI Object Storage** bucket (`oci os object put`) for team access, historical tracking, and auditing.


## 8. Troubleshooting Scenarios OCI Networking

### Scenario 1: Cannot SSH to a Public Compute Instance (`Connection Timed Out`)

* **How to Identify:**
  * Running `ssh -i key.pem opc@<Public_IP>` hangs and fails with `Connection timed out` (not `Permission denied`), while OCI Console confirms the instance state is green (`RUNNING`).

* **How to Solve (Step-by-Step Top-Down Network Check):**
  1. **Verify Public IP Assignment:** Check the instance's **Attached VNICs** tab to confirm a **Public IP** is actually assigned (if missing, edit the VNIC's IPv4 address and assign an Ephemeral Public IP).
  2. **Check Subnet Type & Internet Gateway (IGW):** Verify the VM is in a **Public Subnet** and the VCN has an active **Internet Gateway** attached.
  3. **Verify Route Table:** Open the subnet's **Route Table** and confirm there is a route rule sending `0.0.0.0/0` -> Target: **Internet Gateway**.
  4. **Check Security List / NSG Rules:** Confirm **Ingress** allows **TCP Port `22`** from your source IP (or `0.0.0.0/0` in lab) — and if using **Stateless** rules, verify **Egress** also allows return traffic on ephemeral ports (`1024–65535`).
  5. **Run OCI Network Path Analyzer & OS Check:** Run **OCI Network Path Analyzer** (Source: Internet IP -> Destination: VM IP, TCP `22`) to confirm `REACHABLE`; if OCI shows reachable, check Linux `firewalld` or `sshd` service via **Instance Console Connection**.


### Scenario 2: Private Subnet VM Cannot Download OS Updates (`dnf` / `yum` / `curl` Fails)

* **How to Identify:**
  * You SSH into a private VM (via Jump Server), and running `sudo dnf update` or `curl https://google.com` hangs or fails with `Cannot download repomd.xml` / `Could not resolve host`.

* **How to Solve (Step-by-Step Outbound Check):**
  1. **Check NAT Gateway / Service Gateway:** Verify the VCN has a **NAT Gateway** (for general internet updates) or **Service Gateway** (for Oracle Linux YUM repositories inside OCI) created and **Unblocked** (traffic not paused).
  2. **Verify Private Subnet Route Table:** Open the private subnet's **Route Table** and confirm a rule exists sending `0.0.0.0/0` -> Target: **NAT Gateway** (or `All <Region> Services In Oracle Services Network` -> Target: **Service Gateway**).
  3. **Check Security List / NSG Egress Rules:** Confirm the subnet's **Security List / NSG** allows **Outbound (Egress)** traffic on **TCP Port `80` and `443`** to `0.0.0.0/0` (and **UDP/TCP Port `53`** if using a custom DNS resolver).
  4. **Verify DNS Resolution Inside VM:** Run `nslookup oracle.com` or check `/etc/resolv.conf` inside the VM to ensure VCN DNS Resolver is working, then re-test `sudo dnf check-update`.


### Scenario 3: Hub-and-Spoke Connectivity Failure (Jump Server Cannot Reach Private Spoke VM)

* **How to Identify:**
  * You can SSH into the **Hub Jump Server**, but `ping <Spoke_Private_IP>` or `ssh opc@<Spoke_Private_IP>` from the Hub times out, even though both VMs are `RUNNING`.

* **How to Solve (Step-by-Step Cross-VCN Check):**
  1. **Check for Overlapping CIDRs:** Verify that the **Hub VCN CIDR** (e.g., `10.0.0.0/16`) and **Spoke VCN CIDR** (e.g., `10.1.0.0/16`) do **not** overlap (overlapping CIDRs break DRG routing).
  2. **Verify DRG Attachments & DRG Route Tables:** Go to **Networking -> DRG -> VCN Attachments** and confirm both Hub VCN and Spoke VCN are `ATTACHED` and importing/exporting routes cleanly in their **DRG Route Tables**.
  3. **Check Subnet Route Tables on BOTH Sides (Symmetric Routing):**
     * **Hub Subnet Route Table:** Must route `Spoke CIDR (10.1.0.0/16)` -> Target: **DRG**.
     * **Spoke Subnet Route Table:** Must route `Hub CIDR (10.0.0.0/16)` -> Target: **DRG** (missing return route is the #1 cause of timeouts).
  4. **Check Security Lists / NSGs on Both Sides:**
     * **Hub Security List:** Allows **Egress** on TCP `22` / ICMP to `Spoke CIDR`.
     * **Spoke Security List:** Allows **Ingress** on TCP `22` (and ICMP for ping) from **Hub Subnet CIDR**.
  5. **Validate with OCI Network Path Analyzer:** Run a path trace from **Hub Jump Server VNIC** to **Spoke VM VNIC** on Port `22` to pinpoint the exact missing route or blocked firewall rule.


### Scenario 4: Load Balancer Backend Health Shows `CRITICAL` (502 / 503 Bad Gateway)

* **How to Identify:**
  * Users hit the Load Balancer URL and get **`502 Bad Gateway` / `503 Service Unavailable`**, and OCI Console -> **Load Balancer -> Backend Sets -> Health** shows backend VMs as **`CRITICAL` (Red)**.

* **How to Solve (Step-by-Step Backend & Health Check Isolation):**
  1. **Verify Backend App Service Is Running:** SSH into the backend VM and check `systemctl status <app_service>` and `ss -tulpn` to confirm the application is actually listening on the configured port (e.g., `8080`).
  2. **Check Load Balancer Health Check Settings:** Open **Backend Set -> Health Check** and verify the **Protocol (`HTTP`/`TCP`)**, **Port (`8080`)**, **URL Path** (e.g., `/health` vs `/`), and **Expected Return Code (`200`)** match what the app actually returns (test locally on the VM with `curl -I http://localhost:8080/health`).
  3. **Check Security Lists / NSGs Between LB and Backends:**
     * **Load Balancer Subnet:** Must allow **Egress** on the backend/health-check port to the Backend Subnet CIDR/NSG.
     * **Backend VM Subnet:** Must allow **Ingress** on the backend/health-check port from the Load Balancer Subnet CIDR/NSG.
  4. **Check Linux OS Firewall (`firewalld`) Inside the VM:** Run `sudo firewall-cmd --list-all` on the backend VM—if the OS firewall is active and blocking port `8080`, add the port (`sudo firewall-cmd --add-port=8080/tcp --permanent && sudo firewall-cmd --reload`) and watch Load Balancer health turn **`OK` (Green)**.


### Scenario 5: Return Traffic Dropped Due to Stateless Security Rule (Firewall State Issue)

* **How to Identify:**
  * A service port (like HTTP `80` or SSH `22`) is explicitly allowed in the **Ingress** Security List or NSG, **VCN Flow Logs** show `ACCEPT` on incoming packets, yet the connection still hangs and never completes (and `REJECT` appears on outbound return packets).

* **How to Solve:**
  1. **Inspect Stateless Flag on Security List / NSG:** Open the Security List or NSG rules and check whether the **Stateless** checkbox was accidentally ticked on the Ingress rule.
  2. **Fix Option A (Recommended — Make Rule Stateful):** Uncheck **Stateless** (make it **Stateful**) so OCI automatically tracks the connection and permits return response traffic without needing a separate Egress rule.
  3. **Fix Option B (If Stateless Is Required):** Add an explicit **Stateless Egress rule** allowing outbound TCP traffic back to the client CIDR on **ephemeral destination ports (`1024–65535`)** (and vice versa for outbound calls).




## 9. Troubleshooting Scenarios Storage

### Scenario 1: Block Volume I/O Bottleneck (Slow Disk Read/Write Speed)

* **Option 1: Increase to Higher Performance (`20 VPUs/GB`)**
  * **How to Identify:**
    * **In OCI Console:** Open the Block Volume's **Metrics** tab. If the **IOPS** or **Throughput** graph hits a flat ceiling (like a flat straight line at the top), the disk has reached its maximum read/write speed limit for its current VPU tier — for example, on the default **Balanced (`10 VPUs/GB`)** tier, speed is capped at **`60 IOPS per GB`** (up to `25,000 IOPS`) and **`480 KB/s per GB`** throughput (up to `480 MB/s`).

  * **How to Solve:**
    1. Open the Block Volume in the OCI Console -> Click **Edit**.
    2. Slide **Volume Performance** from `10 VPUs/GB` (Balanced) to **`20 VPUs/GB` (Higher Performance)** -> **Save Changes** (`75 IOPS/GB`, up to `50,000 IOPS`).
    3. Verify in OCI Block Volume Metrics that IOPS/Throughput rises above the old cap and OS `%wa` drops.
  * **When to use:** A standard app or database hits disk IOPS limits during peak traffic, and you need an immediate speed boost with **zero downtime (100% online)**.


### Scenario 2: Block Volume Running Out of Disk Space (Extend Volume Size)

* **Option 1: Extend Existing Block Volume Size (`GB`)**
  * **How to Identify:**
    * An application fails to write logs/files, a disk space alert triggers, or running `df -h` inside the VM shows high **Disk Space Utilization** (`> 85–95%` full) on a mounted directory like `/data`.
  * **How to Solve:**
    1. Take a manual **Block Volume Backup** first in the OCI Console (safety step before modifying any disk).
    2. Click **Edit** on the Block Volume -> Increase **Size (GB)** (e.g., `50 GB` -> `100 GB`) -> **Save Changes**.
    3. Copy and run the OCI **Rescan Commands** inside the VM terminal so the Linux kernel detects the new disk size (`lsblk`), then extend the filesystem (`sudo xfs_growfs /data`).
    4. Verify the new total capacity and available free space using `df -h /data`.
  * **When to use:** Existing storage capacity on a data volume is running full or the application team requests more disk space. *(Note: Volume size can only be increased, never shrunk.)*



### Scenario 3: Accidental Data Corruption or Deletion on a Block Volume (Restore from Backup)

* **How to Identify:**
  * Application files or database records on `/data` were accidentally deleted or corrupted, and you need to recover data from the last healthy backup without overwriting the live disk blindly.

* **How to Solve:**
  1. Go to **OCI Console -> Storage -> Block Volume Backups** and locate the latest healthy backup (`AVAILABLE`).
  2. Click **Create Block Volume** from that backup (selecting the **exact same Availability Domain** as the target Compute instance) to create a newly restored volume.
  3. **Attach** the restored Block Volume to the Compute instance (or a recovery VM) and mount it to a temporary directory (e.g., `/mnt/restore`).
  4. Verify and copy the recovered files back into `/data` (with senior/app team confirmation), then unmount and clean up the temporary restored volume once verified.
  * **When to use:** Recovering accidentally deleted or corrupted files from a scheduled or manual Block Volume Backup.

### Scenario 4: Object Storage Upload / Access Denied (`403` / `404` Error) or Expired Client Download Link

* **How to Identify:**
  * A backup script (`oci os object put`), application, or client download link fails with **`404 NotAuthorizedOrNotFound`** or **`403 Access Denied`**.

* **How to Solve:**
  1. **Verify Bucket Details:** Confirm the exact **Bucket Name, Object Storage Namespace, and Region** in the command or URL.
  2. **Check IAM / Dynamic Group Permissions (For VMs & Scripts):** Ensure the Compute instance belongs to a **Dynamic Group** with an **IAM Policy** granting `manage objects in compartment <name>` (or `read objects` for read-only access), and check that the subnet has a **Service Gateway** or **NAT Gateway** for outbound reachability.
  3. **Check Pre-Authenticated Request (PAR) Status (For External Client Links):** If sharing a report from a **Private Bucket**, verify the **PAR URL** has not passed its **expiration date/time** and was created with **Permit object reads** enabled (create a new time-bound PAR if expired).
  * **When to use:** Troubleshooting automated CSV/backup upload failures or client report download errors in Object Storage.



### Scenario 5: Scheduled Block Volume Backup Failing or Not Triggering

* **How to Identify:**
  * During daily backup verification (or via an **OCI Event / Notification** alert), you notice a scheduled **Block Volume Backup** failed (`FAULTY` state) or did not run at its expected time.

* **How to Solve:**
  1. **Verify Backup Policy Attachment:** Open the Block Volume in the OCI Console -> Check the **Backup Policy** field to confirm a valid policy (`Gold`, `Silver`, `Bronze`, or `Custom`) is still attached and was not accidentally removed.
  2. **Check Work Requests for Exact Error Message:** Open the Block Volume's **Work Requests** tab and inspect the failed `CreateVolumeBackup` job to see why it failed (common causes: **Service Limit / Backup Storage Quota exceeded** in that compartment/region, or a temporary service timeout).
  3. **Check IAM Policy Permissions (For Custom / Cross-Region Policies):** If the policy copies backups to a DR region or uses a Customer-Managed Vault Key (CMK), verify the **Block Storage service principal** has the required IAM policy (`Allow service blockstorage to use keys...`).
  4. **Trigger a Manual Backup & Escalate If Needed:** Once the quota/policy issue is resolved (or while awaiting a Service Limit increase), take an immediate **Manual Block Volume Backup** so data protection is not delayed, and verify it reaches `AVAILABLE`.
  * **When to use:** When overnight automated backups miss their schedule or appear in a `FAULTY` state during morning health checks.




## 10. What Certificate Format Do You Upload for OCI Load Balancer HTTPS Listeners, and Which Files (PEM, CRT/CER, Private Key, CA Chain) Are Required?

### Supported Certificate Format (PEM Only)
* **Required Format:** OCI Load Balancer **only accepts Base64-encoded X.509 PEM format** (typically saved with `.pem`, `.crt`, or `.cer` extensions, starting with `-----BEGIN CERTIFICATE-----` and `-----BEGIN PRIVATE KEY-----` / `-----BEGIN RSA PRIVATE KEY-----`).





## 11. How Does Attaching and Mounting a Boot Volume Differ From a Block Volume — at Initial Instance Launch vs. During Recovery or Reattachment?

### Simple Core Rule (Easy to Remember)
* **Boot Volume = Pre-Formatted OS Disk (Automatic):** Comes pre-built with the OS image—OCI automatically attaches and mounts it as `/` with **no manual Linux formatting or mounting commands needed** (unless you temporarily attach it as a secondary disk to a Helper VM during recovery).
* **Block Volume = Raw Data Disk (Manual Linux OS Steps Required):** Comes unformatted from OCI—you **must run Linux OS commands** to format (if brand new), mount, and add it to `/etc/fstab`.

### 1. At Initial Instance Launch (Creating a New VM)
* **Boot Volume:**
  * OCI automatically creates, attaches, and mounts it as the root OS filesystem (`/`). Zero manual Linux commands required.
* **Block Volume:**
  * After attaching it in OCI (if **iSCSI**, run `iscsiadm` commands; if **Paravirtualized**, it appears automatically as `/dev/sdb`), you must run manual Linux OS commands:
    1. **Format** the brand-new disk (`sudo mkfs.xfs /dev/sdb`).
    2. **Create folder & mount** (`sudo mkdir /data && sudo mount /dev/sdb /data`).
    3. **Persist in `/etc/fstab`** using UUID and `_netdev` so it stays mounted after reboot.

### 2. During Recovery or Reattachment
* **Boot Volume:**
  * **To Detach:** You must **Stop** the VM first (cannot detach while running).
  * **During Recovery on a Helper VM:** When attached as a secondary disk to a working Helper VM (to fix a lost SSH key or broken file), it behaves like a Block Volume—you **manually mount** its partition (`sudo mount /dev/sdb3 /mnt`) without formatting, edit the file, unmount, and reattach it back as the original VM's primary **Boot Volume** (where it auto-mounts as `/` again on boot).
* **Block Volume:**
  * **To Detach:** Can be unmounted (`sudo umount /data`) and detached **online** while the VM stays running.
  * **On Reattachment to Another VM:** Because it already contains data, **never format it (`mkfs`)**—simply attach it and run manual Linux OS **mount commands** (`sudo mount /dev/sdb /data` + `/etc/fstab`).




