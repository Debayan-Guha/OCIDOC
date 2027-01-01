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


## 2. You create an instance. You select "No public IP". Later you need a public IP. Can you add one without recreating?

Yes, you can add a public IP without recreating the instance, **but only if the instance's subnet is a public subnet**. If the subnet is private, you cannot directly add a public IP. You must create a new public subnet and attach a **secondary VNIC** to the instance in that new subnet.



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




  
