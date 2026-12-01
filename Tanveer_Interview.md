## 1. My Day-to-Day Activities as an OCI Admin (Detailed Breakdown)

### 1. Start of Shift: Handover, Health & Backup Verification
* **Shift Handover & Ticket Queue Review:** Check handover notes from the previous shift/team lead and review open tasks or alerts prioritized by service impact.
* **Daily Infrastructure Health Check:** Review **OCI Monitoring** dashboards for our 15–20 Compute instances—verifying instance lifecycle states (`RUNNING`), CPU/Memory utilization trends, and checking for any overnight **OCI Events** or triggered **Alarms**.
* **Scheduled Backup Verification:** Verify that overnight automated **Block Volume and Boot Volume backups** completed cleanly (`AVAILABLE` state) without failures—and export quick status/inventory CSV checks via **OCI Cloud Shell CLI** when needed for reporting.

### 2. Mid-Day: Provisioning, Storage & Network Tasks (Approval-Based)
* **Compute Instance Operations:** Provision new Compute instances from approved standard shapes (`VM.Standard.E4.Flex` / `A1.Flex`) or Custom Images when requested by senior engineers/app teams, or perform approved stop/start/reboot operations during maintenance windows.
* **Block Volume Management:** Create, attach, detach, or resize **Block Volumes** (taking manual backups first), verify disk visibility inside Linux (`lsblk`, `df -h`), and tune **VPU performance tiers** when workloads need higher IOPS.
* **Network & Security List Checks:** Review and update basic **Security List ingress/egress rules** (opening/restricting specific ports and source CIDRs under senior approval) and verify **Route Table** or **Gateway** configurations.

### 3. Ongoing Throughout the Day: Alert Handling & Troubleshooting
* **Responding to Monitoring Alarms & Notifications:** Whenever an **OCI Notification** email alert fires (e.g., high CPU/Memory or disk usage), inspect real-time metrics to separate brief spikes from real bottlenecks.
* **First-Level Connectivity & OS Troubleshooting:**
  * When an app team reports an SSH or port reachability issue, follow a step-by-step check: confirm VM state -> verify **Security List** rules -> inspect **Subnet Route Tables** -> run **OCI Network Path Analyzer** -> run read-only OS checks (`ping`, `telnet`, `df -h`, `top`, `free -h`) via **OCI Cloud Shell** or SSH.
* **Structured Escalation:** For complex root-cause issues or high-impact production changes outside my junior scope, document all diagnostic steps taken and escalate cleanly to a **Senior Engineer** or **Team Lead**.

### 4. End of Shift: Post-Change Validation, Documentation & Handover
* **Verify All Completed Tasks:** Double-check that every change made during the day (instance status, attached storage, port reachability, or alarm state) is healthy and working as expected.
* **Update Documentation & Shift Notes:** Record completed tasks, configuration updates, and any open items clearly so the team and next shift have complete visibility.


## 2. Boot Volume Backup vs. Custom Image in OCI

| Feature | Boot Volume Backup | Custom Image |
| :--- | :--- | :--- |
| **Primary Purpose** | **Data Protection & Recovery** — restores a broken or deleted VM back to an exact point in time. | **Standardized Provisioning (Golden Template)** — launches multiple identical new Compute instances pre-loaded with your OS settings and apps. |
| **What It Captures** | Exact block-level copy of a single Boot Volume (including host-specific data, logs, and unique IDs at that moment). | Clean, reusable OS + software template captured from a running or stopped Compute instance. |
| **Impact on Source VM** | **Zero downtime (100% online)** — runs in the background while the VM stays live. | **Requires brief downtime** — OCI automatically stops/reboots the source VM while capturing the image so the disk is consistent. |
| **How You Use It** | Click **Create Boot Volume** (or **Create Instance**) from the backup to recover a failed server or roll back a bad change. | Click **Create Instance** from the Custom Image to scale out 5, 10, or 50 identical servers across any AD or VCN. |
| **Backup Types & Schedules** | Supports **Full & Incremental** backups, plus automated **Bronze / Silver / Gold** scheduled policies. | Always a **standalone full image** created manually (or via Terraform/CLI); no incremental chains. |
| **Cross-Region / Sharing** | Can be **copied to another OCI Region** for Disaster Recovery (DR). | Can be **exported to OCI Object Storage** (`QCOW2`/`VMDK`) and imported into **other OCI Regions or Tenancies**. |
| **Storage Billing** | Billed based on **actual occupied data blocks** (incremental backups only pay for changed blocks). | Billed for the **full size of the captured image** stored in OCI. |
