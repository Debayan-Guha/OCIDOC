## 1. Troubleshooting Scenarios OCI Compute & Storage  (without networking)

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


### Scenario 3: Block Volume I/O Bottleneck (Slow Disk Read/Write Speed)

* **Option 1: Increase to Higher Performance (`20 VPUs/GB`)**
  * **How to Identify:**
    * **In OCI Console:** Open the Block Volume's **Metrics** tab. If the **IOPS** or **Throughput** graph hits a flat ceiling (like a flat straight line at the top), the disk has reached its maximum read/write speed limit for its current VPU tier — for example, on the default **Balanced (`10 VPUs/GB`)** tier, speed is capped at **`60 IOPS per GB`** (up to `25,000 IOPS`) and **`480 KB/s per GB`** throughput (up to `480 MB/s`).

  * **How to Solve:**
    1. Open the Block Volume in the OCI Console -> Click **Edit**.
    2. Slide **Volume Performance** from `10 VPUs/GB` (Balanced) to **`20 VPUs/GB` (Higher Performance)** -> **Save Changes** (`75 IOPS/GB`, up to `50,000 IOPS`).
    3. Verify in OCI Block Volume Metrics that IOPS/Throughput rises above the old cap and OS `%wa` drops.
  * **When to use:** A standard app or database hits disk IOPS limits during peak traffic, and you need an immediate speed boost with **zero downtime (100% online)**.


### Scenario 4: Block Volume Running Out of Disk Space (Extend Volume Size)

* **Option 1: Extend Existing Block Volume Size (`GB`)**
  * **How to Identify:**
    * An application fails to write logs/files, a disk space alert triggers, or running `df -h` inside the VM shows high **Disk Space Utilization** (`> 85–95%` full) on a mounted directory like `/data`.
  * **How to Solve:**
    1. Take a manual **Block Volume Backup** first in the OCI Console (safety step before modifying any disk).
    2. Click **Edit** on the Block Volume -> Increase **Size (GB)** (e.g., `50 GB` -> `100 GB`) -> **Save Changes**.
    3. Copy and run the OCI **Rescan Commands** inside the VM terminal so the Linux kernel detects the new disk size (`lsblk`), then extend the filesystem (`sudo xfs_growfs /data`).
    4. Verify the new total capacity and available free space using `df -h /data`.
  * **When to use:** Existing storage capacity on a data volume is running full or the application team requests more disk space. *(Note: Volume size can only be increased, never shrunk.)*



### Scenario 5: Instance Stuck / Unresponsive in Console (Reboot vs. Force Stop)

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




