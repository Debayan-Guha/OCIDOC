### 1. what  Key Metrics Used in OCI Monitoring Alarms
### 2. Can You Configure Multiple Default Routes (`0.0.0.0/0`) Pointing to Different Gateways in the Same Route Table, and How Does OCI Handle Routing Conflicts?
### 3. When executing custom automated backups for multiple OCI volumes beyond built-in policies, how do you orchestrate the execution, monitor status, isolate specific volume failures, and verify that the entire workload completes successfully?
### 4. Beyond Manually Starting and Stopping Compute Instances via Scripts or Console, How Can You Implement Automated Lifecycle Management?




---


## 1. what  Key Metrics Used in OCI Monitoring Alarms

### 1. Compute Instance Metrics (`oci_computeagent` Namespace)
*(Requires the **Oracle Cloud Agent — Monitoring plugin** to be enabled on the VM)*

| Metric Name | What It Measures | Typical Alarm Threshold Example |
| :--- | :--- | :--- |
| **`CpuUtilization`** | Percentage of allocated OCPUs currently in use. | `> 85%` for `5 minutes` (Warning / Critical) |
| **`MemoryUtilization`** | Percentage of allocated RAM currently in use. | `> 90%` for `5 minutes` (High memory pressure) |
| **`DiskBytesRead` / `DiskBytesWritten`** | Data read/write throughput on attached disks (bytes/sec). | Sudden sustained spike indicating heavy disk activity |
| **`DiskIopsRead` / `DiskIopsWritten`** | Read/write I/O operations per second from the OS view. | Sustained spike causing high I/O wait (`%wa`) |
| **`NetworksBytesIn` / `NetworksBytesOut`** | Incoming and outgoing network traffic on the VNIC. | Abnormal traffic drop (`0`) or unexpected spike |

### 2. Block & Boot Volume Metrics (`oci_blockstore` Namespace)

| Metric Name | What It Measures | Typical Alarm Threshold Example |
| :--- | :--- | :--- |
| **`VolumeReadOps` / `VolumeWriteOps`** | Total read/write **IOPS** hitting the Block/Boot Volume. | Reaching near the volume's max VPU IOPS limit (throttling) |
| **`VolumeReadThroughput` / `VolumeWriteThroughput`** | Read/write data transfer speed (**MB/s or KB/s**). | Hitting the volume's throughput ceiling |
| **`VolumeThrottledIOs`** | Number of I/O requests throttled because the volume hit its VPU speed cap. | `> 0` sustained (signals need to increase **VPUs/GB**) |

### 3. Load Balancer & Network Metrics (`oci_lbaas` / `oci_vcn` Namespaces)

| Metric Name | Namespace | What It Measures | Typical Alarm Threshold Example |
| :--- | :--- | :--- | :--- |
| **`UnHealthyBackendServers`** | `oci_lbaas` | Count of backend VMs failing Load Balancer health checks. | `> 0` (Immediate alert — backend VM down/unhealthy) |
| **`HttpResponses5xx`** | `oci_lbaas` | Server-side application errors (`500`, `502`, `503`, `504`). | Spike in `5xx` errors (backend app crash or timeout) |
| **`VnicConntrackUtilPercent`** | `oci_vcn` | Connection tracking table usage on a VNIC. | `> 80%` (Packets start dropping if it hits `100%`) |


## 2. Can You Configure Multiple Default Routes (`0.0.0.0/0`) Pointing to Different Gateways in the Same Route Table, and How Does OCI Handle Routing Conflicts?

### 1. Direct Answer (No — Duplicate Destination CIDRs Are Blocked)
* **No.** Within a single OCI VCN **Route Table**, every route rule must have a **unique Destination CIDR block**.
* If you already have a default route (`0.0.0.0/0` -> **Internet Gateway**) and try to add a second `0.0.0.0/0` rule pointing to a **NAT Gateway** or **DRG** in the same Route Table, the OCI Console / API / Terraform will **reject the configuration with a validation error** (*duplicate destination CIDR*).
* *(Note: OCI does **not** support ECMP/equal-cost load balancing across two different default routes inside a VCN Route Table.)*

### 2. How OCI Handles Routing When Multiple Rules Exist (Longest Prefix Match)
* Even though two rules cannot share the **exact same CIDR** (`0.0.0.0/0`), you *can* have overlapping CIDR ranges of **different subnet mask lengths** (e.g., `0.0.0.0/0` alongside `10.1.0.0/16` or `192.168.10.5/32`).
* **Conflict Resolution Rule — Longest Prefix Match (Most Specific Route Wins):**
  * When evaluating outbound traffic, OCI always selects the route rule with the **longest/most specific subnet mask** (highest `/prefix` number) regardless of the order the rules appear in the table:
    1. **`192.168.10.5/32`** -> Target: **DRG** *(Wins first — exact host match `/32`)*
    2. **`192.168.0.0/16`** -> Target: **DRG** *(Wins second — specific network `/16`)*
    3. **`0.0.0.0/0`** -> Target: **NAT Gateway** *(Fallback catch-all `/0` — used only if no more specific rule matches)*





## 3. When executing custom automated backups for multiple OCI volumes beyond built-in policies, how do you orchestrate the execution, monitor status, isolate specific volume failures, and verify that the entire workload completes successfully?

When automating custom backups across multiple OCI volumes, I first group dependent app disks into an **OCI Volume Group** for crash-consistency, and for independent volumes I use an **OCI CLI + Bash script** (authenticated via **Instance Principal**) that loops through target Volume OCIDs and triggers incremental backups. Because OCI backups run asynchronously, the script captures each **Backup OCID** and polls its lifecycle state until it reaches **`AVAILABLE`** (or triggers an **OCI Event**). To isolate failures, each volume runs inside its own error-handling block so one failed disk doesn't stop the batch—its Volume OCID and error details are logged to a **CSV report** and sent immediately via **OCI Notifications**. Finally, the script verifies end-to-end completion by matching the total target volume count against backups in the **`AVAILABLE`** state before uploading the CSV audit log to **Object Storage**. For make it scheduled we will use linux cron job.


## 4. Beyond Manually Starting and Stopping Compute Instances via Scripts or Console, How Can You Implement Automated Lifecycle Management?

### 1. OCI Resource Scheduler (Native Scheduled Start / Stop — Zero Code)
* **What It Is:** OCI's built-in, serverless scheduling service that automatically starts and stops Compute instances on a defined calendar schedule (e.g., stopping Dev/Test VMs at `8:00 PM` on weekdays and starting them at `8:00 AM`).
* **How It Works:**
  1. Create a **Schedule** in **Governance & Administration -> Resource Scheduler**.
  2. Target instances either by selecting specific **Compute Instance OCIDs** or dynamically using **Defined Tags** (e.g., `Schedule = BusinessHours`) or **Compartments**.
  3. Set the recurrence rule (CRON expression or simple UI frequency) and grant the scheduler permissions via a **Dynamic Group + IAM Policy**.
* **Key Benefit:** Completely native and maintenance-free—no external management VM or Linux `cron` server needed.











