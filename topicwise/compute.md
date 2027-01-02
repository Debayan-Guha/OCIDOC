## 1. You launched an instance but cannot SSH. You confirmed the public IP is correct. Walk through all troubleshooting steps.

### Step 1: Check Whether the Server Is Running or Not (OCI Console)
* First, check the **OCI Console -> Compute -> Instances** to confirm the instance lifecycle state is **`RUNNING`** and not in **`PROVISIONING`**, **`STOPPING`**, **`STOPPED`**, **`TERMINATING`**, or **`TERMINATED`**.
* You can also run `ping <Public_IP>` to confirm the server is reachable over ICMP protocol.

### Step 2: Confirm the Instance Is in a PUBLIC Subnet
* Open the instance's **Attached VNICs** tab, click the **Subnet**, and confirm it is a **Public Subnet** rather than a Private Subnet.
* If the instance was launched inside a **Private Subnet**, you cannot SSH to it directly from the internet, so you must connect through a **Bastion Host / Jump Server**.

### Step 3: Check Route Table and Internet Gateway (IGW)
* Open the **VCN** and verify that an **Internet Gateway (IGW)** is created and attached.
* Open the Public Subnet's **Route Table** and confirm there is an active route rule with **Destination: `0.0.0.0/0` -> Target: Internet Gateway** (without this route, outbound and return response traffic cannot leave the public subnet back to your laptop).

### Step 4: Check Security List / NSG for Port 22 (Ingress & Stateful Rule)
* Open the Subnet's **Security List** and any **NSG** attached to the VNIC, and check the **Ingress Rules**:
  * Confirm **TCP Port `22`** is allowed from your source IP (`<My_laptop_IP>/32`).
  * Confirm the rule is **Stateful** (if marked *Stateless*, return traffic is dropped unless an explicit Egress rule allows outbound traffic to the destination CIDR, such as `<My_laptop_IP>/32`).
* You can also run **OCI Network Path Analyzer** (with **Bidirectional** enabled) using **Source Type: IP Address (`<My_laptop_IP>/32`)** and **Destination: Compute Instance / VNIC IP on Protocol `TCP`, Destination Port `22`** to verify OCI shows **`REACHABLE`**.

### Step 5: Check Whether the SSH Service (`sshd`) Is Running (`telnet` / `nc` / Console)
* From your laptop, test if Port `22` is reachable and listening using **`telnet <Public_IP> 22`** (or `nc -zv <Public_IP> 22`):
  * If it says **`Connected`**, the network and `sshd` service are working, so check your **SSH key pair (`-i key.pem`)**, file permissions (`chmod 400`), and username (`opc` for Oracle Linux or `ubuntu` for Ubuntu).
  * If it says **`Connection refused`**, the network reached the VM, but the **`sshd` service is stopped** inside the OS, so open an **OCI Instance Console Connection** and start it (`sudo systemctl start sshd`).
  
### Step 6: Check Whether the OS Firewall Is Enabled and Blocking Port 22 (`firewalld`)
* If `telnet <Public_IP> 22` still **times out** even after confirming Steps 1 to 4 are properly configured in OCI, the Linux OS firewall inside the VM may be enabled and blocking Port `22`.
* Connect via **OCI Instance Console Connection** and check if the OS firewall is active and allowing SSH port 22:
  ```bash
  sudo systemctl status firewalld
  sudo firewall-cmd --list-all
  ```


## 2. You Create an Instance and Select "No Public IP". Later You Need a Public IP. Can You Add One Without Recreating?

**Yes, you can add a Public IP without recreating the instance, provided the instance's VNIC (Virtual Network Interface Card, which acts as the virtual network adapter connecting the VM to a subnet) is inside a Public Subnet.**

### 1. How IP Allocation Works During Instance Creation (In a Public Subnet)
* **Private IPv4 Address (Always Allocated):** Every VNIC (Virtual Network Interface Card) always receives a Private IPv4 address from the subnet's CIDR block, either **automatically assigned by OCI** or **manually entered by you** during creation.
* **Public IPv4 Options During Instance Creation (Public Subnet Only):**
  1. **Assign a Public IPv4 Address (Auto / Ephemeral Public IP):** OCI automatically assigns a temporary public IP from Oracle's pool (if the VM is terminated, this IP is released).
  2. **Do Not Assign a Public IPv4 Address (No Public IP):** The VM launches with only its Private IP, leaving a slot open on that Private IP to attach a Public IP later.
  3. **Reserved Public IPv4 Address (Static IP):** You can select a pre-created **Reserved Public IP** from your tenancy pool (either during launch via CLI/Terraform or immediately after creation in the Console) so the VM keeps a permanent static IP.

### 2. Adding a Public IP Later Without Recreating (Step-by-Step)
* Because OCI attaches a Public IP onto a VNIC's Private IP, you can add one anytime to a running VM in a **Public Subnet** with zero downtime:
  1. Open the Compute Instance -> **Attached VNICs** -> Click the **Primary VNIC** (Virtual Network Interface Card) -> **IPv4 Addresses**.
  2. Click the three dots (`⋮`) next to the Private IP -> **Edit**.
  3. Choose **Ephemeral Public IP** or **Reserved Public IP** -> Click **Update**.
  
### 3. Can You Change or Remove the Public IP After Assigning It? (Important Rules)
* **What You CANNOT Do (In-Place Conversion):** Once an **Ephemeral Public IP** is assigned, you **cannot** convert that exact same IP address in place into a **Reserved Public IP**.
* **What You CAN Do (Remove, Swap, or Move):**
  * **Remove Public IP:** Edit the VNIC's IPv4 settings and select **No Public IP** anytime to remove internet access.
  * **Swap to a Different Public IP:** Set the Public IP to **No Public IP** first (which releases the old Ephemeral IP), then edit again to attach a **Reserved Public IP** or a brand-new **Ephemeral Public IP**.
  * **Move a Reserved Public IP to Another VM:** A **Reserved Public IP** can be unassigned from one VM and reassigned to another VM's VNIC in the same region, whereas an Ephemeral Public IP stays tied to that single Private IP until deleted.

### 4. What About the Private IP? Can You Change, Move, or Remove It After Creation? (Important Rules)
* **Primary Private IP (Permanent for the Life of the VNIC):**
  * **What You CANNOT Do (Edit or Delete Primary Private IP):** Every VNIC (Virtual Network Interface Card) must always have **one Primary Private IPv4 address**. Once assigned during VNIC/instance creation (either automatically by OCI or manually by you), you **cannot** edit its IP address, move it to another VM, or delete it without deleting the VNIC or terminating the instance.
  * **Why:** OCI locks the Primary Private IP to the VNIC so internal DNS (`oraclevcn.com`), routing, and OS network configuration never break unexpectedly.

### 5. What If the Instance Was Created in a Private Subnet?
* **Direct Public IP Is Blocked:** OCI does **not** allow assigning a Public IP to any VNIC (Virtual Network Interface Card) located inside a **Private Subnet**.
* **How to Solve Without Recreating the VM:**
  1. **Use a Bastion / Jump Server (Recommended):** Keep the VM private and connect through your **Hub Jump Server** or **OCI Bastion Service**.



## 3. You Launch an Instance. You Want to Run a Script Automatically When the Instance Starts. How Do You Do This?

### Approach 1: `cloud-init` / Initialization Script (First Boot Only, No Manual SSH Needed)

* **When to Use:** Use this when you want setup tasks to run **automatically once during initial instance provisioning** (for example, installing packages like Nginx/Docker, pulling code, creating users, or configuring initial firewall rules).
* **How to Configure During Launch:**
  1. Open **Compute -> Instances -> Create Instance**, fill in the basic details, and expand **Show advanced options**.
  2. Paste your script (or upload a `.sh` file) into the **Initialization script** field.
  3. Make sure the very first line starts with **`#!/bin/bash`** (for a Bash script) or **`#cloud-config`** (for cloud-init YAML).
  4. Click **Create**. OCI passes this script via instance metadata (`user_data`), and the **`cloud-init`** agent inside the OS executes it automatically as **`root`** during the **first boot**.

#### Important Rules About `cloud-init` After Instance Creation (Avoid Confusion):
1. **Cannot Add or Re-Trigger From OCI Console After Creation:** Once the instance is created, OCI does **not** give you a Console button to add or re-run the **Initialization script**.
2. **One-Time Execution Only (Does NOT Re-Run on Stop/Start or Reboot):** Your initialization script runs **only once on the very first boot**. If you later **Stop** and **Start** the instance (or **Reboot** it), `cloud-init` will **not** run your script again.
3. **Changes Stay on the Boot Volume Forever:** Even though the script does not execute again, **everything the script installed or configured** (packages, files, users, firewall rules) stays permanently saved on the **Boot Volume** (and even carries over if you create a **Custom Image** from that VM).
4. **What Happens If You Create a Custom Image From That VM:**
   * **The old script does NOT run again:** Creating a Custom Image does **not** carry over or re-execute the original `user_data` launch script when you launch new VMs from that image.
   * **All installed changes DO carry over:** Everything the script already installed or configured on the Boot Volume (packages, directories, firewall rules, `systemd` services) is baked into the Custom Image and exists automatically on every new VM launched from it.
   * **You can pass a NEW Initialization Script:** When launching a new instance from that Custom Image, `cloud-init` treats it as a new instance ID, so you can pass a **new** Initialization Script during launch and it will run once on that new VM's first boot.
5. **Logs & Manual Nuance:** If you ever need to check whether your launch script succeeded or failed, SSH into the VM and inspect `/var/log/cloud-init-output.log` (updating `user_data` via CLI/API later will not automatically re-run the script unless an admin manually cleans cloud-init state over SSH).

### Approach 2: `systemd` Service (Runs Automatically on Every Boot / Stop-Start / Reboot)

* **When to Use:** Use this when you need a script or application to start **every single time** the instance boots up (including after a **Stop/Start**, **Reboot**, or maintenance recovery).
* **How to Configure (Inside the Linux OS):**
  1. Connect to the instance via SSH (or Bastion / Jump Server).
  2. Create your executable script (e.g., `/usr/local/bin/startup.sh` with `chmod +x /usr/local/bin/startup.sh`).
  3. Create a `systemd` unit file at `/etc/systemd/system/my-startup.service`:
     ```ini
     [Unit]
     Description=Run Custom Startup Script on Every Boot
     After=network.target

     [Service]
     Type=oneshot
     ExecStart=/usr/local/bin/startup.sh
     RemainAfterExit=yes

     [Install]
     WantedBy=multi-user.target
     ```
  4. Enable the service so it runs automatically on every boot:
     ```bash
     sudo systemctl daemon-reload
     sudo systemctl enable my-startup.service
     ```
  *(Pro Tip: You can even use `cloud-init` on first boot to create and enable this `systemd` service automatically!)*



## 4. You Have an Instance Running for 1 Year. You Want to Move It From VM.Standard2.1 to VM.Standard.E3.Flex. Can You Do This Directly?

Yes, you can change the shape **directly in place** *without recreating the instance*, the image must be **compatible with the shape** and it causes the VM to **reboot** which causes **downtime**.

### 1. How It Works (In-Place Shape Change)
* You do **not** need to terminate or recreate the VM. All existing **Boot Volume data, Private/Public IPs, VNICs, and OCID** stay intact.
* In the OCI Console, open the Compute Instance -> **More Actions -> Edit -> Edit Shape** (or click **Edit** next to Shape), choose **VM.Standard.E3.Flex**, set your desired OCPUs and Memory, and click **Save Changes**.



## 5. You need to audit all instances that have public IPs. How do you find them?

There is no single built-in "show me all public IPs" report in the Console. You must either check each instance/VNIC individually, or use the **OCI CLI with a script** to enumerate all instances and filter those with a public IP.



## 6. You terminate an instance but accidentally delete the boot volume. You have a boot volume backup. How do you restore?

You cannot directly create an instance from a **backup**. You must first **restore the boot volume backup into a new boot volume**, then **create a new instance using that restored boot volume** as the boot source.



## 7. You launch an instance. You select a shape that is "Burstable". What does this mean for CPU performance?

A **Burstable instance** lets you pay a reduced price for a **baseline** percentage of CPU (typically **12.5%** or **50%** of your allocated OCPUs) while still allowing the VM to automatically **burst up to 100%** of those OCPUs during short traffic spikes.

### What Are Non-Burstable Shapes? (Flex vs. Non-Flex)
Non-burstable simply means you get **100% dedicated CPU performance at all times** (no baseline limit and no throttling). You pay for **100% of that CPU capacity 24/7**, even if your server sits idle most of the day. **RAM is not burstable**—in both Burstable and Non-Burstable shapes, you always get (and pay for) the **full 100% of the RAM** you allocated.

- **Flex shapes (e.g., `VM.Standard.E4.Flex`, `VM.Standard.E5.Flex`, `VM.Standard3.Flex`):** These can be **both Burstable and Non-Burstable**.
  - **When Burstable is ON (Burstable):** You pay a reduced price for a CPU baseline (**12.5%** or **50%**), can temporarily burst up to **100%** during spikes, and still get (and pay for) **100% of the RAM**.
  - **When Burstable is OFF (Non-Burstable):** You get **100% dedicated CPU** at all times (no baseline limit, no throttling) and pay for **100% of both OCPUs and RAM**.
- **Fixed / Non-Flex shapes (e.g., `VM.Standard2.1`, `VM.Standard2.2`):** Always **Non-Burstable**—OCPUs and RAM come in preset bundles and cannot be burstable.

#### Example (2 OCPUs with 50% Baseline)
- **Non-Burstable:** You allocate **2 OCPUs (CPU cores)** and pay for **all 2 OCPUs 24/7**, even when idle, plus **100% of the RAM**.
- **Burstable (50% baseline):** You allocate **2 OCPUs (CPU cores)** with a **50% baseline**, so you pay for **only 1 OCPU's cost** (`50% of 2 = 1`)—even though your VM can temporarily burst up to all **2 OCPUs (100%)** during spikes. You still pay for **100% of the RAM**.
- **Why use it:** Ideal for dev/test VMs, internal tools, jump servers, or low-traffic web apps that stay idle most of the time but occasionally need a quick CPU boost without crashing or slowing down.

### How Bursting & Limits Work (The Catch)
- **Temporary spikes only:** You cannot run at 100% CPU continuously. OCI tracks your **average CPU utilization over a 24-hour window** against your baseline.
- **Credit / throttling behavior:** When your VM runs *below* the baseline, it stays well within its allowance (builds headroom). When it spikes *above* the baseline, it bursts up to 100% temporarily—**if you keep pushing above your baseline too long**, OCI **throttles** your CPU back down to the baseline level.
- **Not for sustained heavy workloads:** If your app regularly needs high CPU all day, a standard (non-burstable) shape is more predictable and avoids throttling.











# Custom Image


## 1. What Is a Custom Image in OCI?

### 1. Definition
* A **Custom Image** is a reusable template of a virtual hard drive (**Boot Volume**) that you capture from an existing Compute instance.
* It is used to launch new, identical Compute instances with the same OS, software, and configuration—acting as a **golden blueprint**, not a backup.
  
### 2. What It Contains
* A Custom Image captures the entire state of the Boot Volume at the time of creation, including:
  * The **operating system** and kernel settings
  * Installed **software, runtime packages, and dependencies**
  * **Firewall (`firewalld`)** and **Oracle Cloud Agent** security/monitoring configurations
  * All custom **OS configuration changes** and scripts
  * All **data written to the Boot Volume** before image creation *(Note: Attached data Block Volumes are **not** included—only the Boot Volume).*
    
### 3. What Happens When You Launch a New Instance From a Custom Image
* **Pre-Populated Boot Volume Created Automatically:** OCI generates a brand-new Boot Volume for the new instance directly from the Custom Image template—so it is **not** empty and already contains everything captured at creation time.
* **Boot Volume Size Rule (Equal or Larger Only):** You can specify a Boot Volume size **equal to (`200 GB`)** or **larger than (`250 GB`, `500 GB`)** the Custom Image's size. If you request a **smaller** size (e.g., `200 GB` image + `100 GB` request), OCI **rejects the launch with a validation error** rather than ignoring the smaller size.



## 2. You create a custom image from an instance that had 200GB Boot Volume. You launch a new instance with 100GB Boot Volume using this image. What happens?

OCI will **reject the instance launch immediately with a validation error** because a Custom Image inherits the size of the source Boot Volume (`200 GB`) as its minimum required size. In OCI, Boot and Block Volumes can only stay the **same size (`200 GB`)** or be **expanded larger**, never shrunk to `100 GB`—if we strictly need a `100 GB` image, we must build a fresh instance on a `100 GB` boot volume, migrate the app setup, and capture a new Custom Image.




  
