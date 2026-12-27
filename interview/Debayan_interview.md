## 1. How Would You Design a Comprehensive Security Strategy Within OCI?

### Layer 1: Identity & Access Management (Zero Trust & Least Privilege)
1. **Compartment Isolation:** Structure the tenancy into isolated **Compartments** (`Shared-Network`, `Prod`, `Dev`, `Security`) so environments and blast radii stay strictly separated.
2. **Principle of Least Privilege (RBAC):** Never use root Tenancy Admin credentials for daily work. Group users into **IAM Groups** and grant granular **IAM Policies** (`inspect`, `read`, `use`, `manage`) scoped strictly to specific compartments.
3. **Mandatory MFA & SSO Federation:** Enforce **Multi-Factor Authentication (MFA)** for all IAM users and integrate with corporate Identity Providers (IDCS / IAM Identity Domains) for centralized onboarding/offboarding.
4. **No Hardcoded Secrets (Dynamic Groups & Instance Principals):** Use **Dynamic Groups** with matching rules so Compute instances and scripts authenticate to Object Storage or Vault automatically without storing API keys on disk.

### Layer 2: Network Security & Perimeter Isolation
1. **Private-by-Default Architecture (Hub-and-Spoke / 3-Tier):** Keep backend application VMs and databases strictly inside **Private Subnets** with zero public IPs; allow outbound updates only via **NAT Gateway** and private OCI service access via **Service Gateway**.
2. **Controlled Administrative Entry:** Block direct internet SSH (`0.0.0.0/0` on Port `22`). Route all admin access through **OCI Bastion Service** or a hardened **Jump Server** inside a central Hub VCN.
3. **Fine-Grained Micro-Segmentation (NSGs & Security Lists):** Use **Network Security Groups (NSGs)** at the VNIC level (referencing source NSGs rather than broad CIDRs) alongside baseline **Security Lists** to enforce strict port-level ingress/egress rules.
4. **Edge Protection (WAF & DDoS):** Place **OCI Web Application Firewall (WAF)** and **DDoS Protection** in front of public Load Balancers to block OWASP Top 10 attacks and malicious traffic before it reaches backend VMs.


### Layer 3: Data Protection & Encryption (At Rest & In Transit)
1. **Encryption at Rest with Customer-Managed Keys (CMKs):** Encrypt all Block Volumes, Boot Volumes, Object Storage buckets, and Databases using **OCI Vault** with **Customer-Managed Keys (CMKs)** and enforce automated key rotation.
2. **Encryption in Transit:** Enforce **TLS 1.2/1.3 (HTTPS)** on Load Balancers and applications, and use **IPsec VPN** or **MACsec** when transmitting sensitive data over hybrid links.
3. **Private Object Storage & Pre-Authenticated Requests (PAR):** Keep all Object Storage buckets **Private** by default and use time-bound, read-only **PAR URLs** for temporary external file sharing.
4. **Immutable Backups & Cross-Region DR:** Protect data against accidental deletion or ransomware using automated **Backup Policies**, **Object Storage Retention Rules (WORM)**, and **Cross-Region Replication**.

### Layer 4: Compute & Database Hardening
1. **Hardened Custom Images & OS Patching:** Provision VMs from CIS-hardened **Custom Images**, keep host firewalls (`firewalld`) active, and automate security patches using **OCI OS Management Hub**.
2. **Database Security (Oracle Data Safe):** Use **Oracle Data Safe** to run security/user assessments, mask sensitive PII data in non-prod clones, and monitor database audit trails.


### Layer 5: Continuous Security Posture, Auditing & Incident Response
1. **OCI Cloud Guard (CSPM & Threat Detection):** Enable **OCI Cloud Guard** across the tenancy to continuously detect misconfigurations (e.g., public buckets, open port `22`, unencrypted volumes) and trigger automated remediation responders.
2. **Centralized Logging & VCN Flow Logs:** Enable **OCI Audit Logs** (tracking every API call) and **VCN Flow Logs** (capturing accepted/rejected network packets) to detect anomalies and investigate incidents.
3. **Real-Time Alerting (OCI Events & Notifications):** Configure **OCI Events** and **Monitoring Alarms** linked to **OCI Notifications** so security-relevant changes (like Security List edits or IAM policy modifications) alert the team immediately.



## 2. Can you walk me through your Standard Terraform Workflow & which Commands do you use at Each Stage


### Stage 1: Write & Configure Code (Configuration-Driven Setup)
* **What I Do:**
  * Keep core infrastructure logic modular inside reusable `.tf` files (`main.tf`, `variables.tf`, `outputs.tf`, `providers.tf`) and supply environment-specific values (CIDR blocks, compartment OCIDs, shapes, instance counts) strictly inside `.tfvars` files (`dev.tfvars`, `prod.tfvars`).
  * Ensure sensitive files (`*.tfvars`, `.terraform/`, `*.tfstate`) are listed in `.gitignore`.

### Stage 2: Initialize the Working Directory (`terraform init`)
* **Command Used:**
  ```bash
  terraform init
  ```
  *(Or `terraform init -upgrade` when updating provider/module versions)*
* **What Happens:**
  * Downloads the required **OCI Provider plugin** (`hashicorp/oci`), initializes all local/remote **modules**, and connects to the **Remote State Backend** (such as an OCI Object Storage S3-compatible bucket with state locking).

### Stage 3: Format & Validate Syntax (`terraform fmt` & `terraform validate`)
* **Commands Used:**
  ```bash
  terraform fmt -recursive
  terraform validate
  ```
* **What Happens:**
  * `terraform fmt -recursive` formats all `.tf` and `.tfvars` files to canonical HCL style across root and child modules.
  * `terraform validate` checks syntax, variable types, and internal resource references locally before making any API calls to OCI.

### Stage 4: Preview & Review Execution Plan (`terraform plan`)
* **Command Used:**
  ```bash
  terraform plan -var-file="dev.tfvars" -out="tfplan.out"
  ```
* **What Happens:**
  * Refreshes current OCI resource state, compares desired `.tf` configuration against existing infrastructure, and outputs a color-coded execution plan:
    * **`+` (Create):** New resources to be provisioned.
    * **`~` (Update in-place):** Non-destructive updates (e.g., adding a Security List rule or tag).
    * **`-/+` (Destroy & Recreate):** Destructive replacement (checked carefully so running VMs or volumes aren't wiped accidentally!).
  * Saving `-out="tfplan.out"` guarantees the exact reviewed plan is what gets executed next.

### Stage 5: Provision / Apply Changes (`terraform apply`)
* **Command Used:**
  ```bash
  terraform apply "tfplan.out"
  ```
  *(Or `terraform apply -var-file="dev.tfvars"` with interactive `yes` approval)*
* **What Happens:**
  * Acquires a state lock, calls the OCI APIs in dependency order (e.g., VCN -> Subnet -> Compute -> Block Volume Attachment), provisions the resources, and updates `terraform.tfstate` along with `terraform output` values (like Private/Public IPs and OCIDs).

### Stage 6: Verify & Clean Up (`terraform destroy`)
* **Commands Used:**
  ```bash
  terraform output
  terraform state list
  terraform destroy -var-file="dev.tfvars"   # Used only when tearing down test/lab environments
  ```
* **What Happens:**
  * `terraform output` and `terraform state list` confirm all expected resources are tracked cleanly in state (paired with verification in the OCI Console).
  * `terraform destroy -var-file="dev.tfvars"` cleanly tears down temporary dev/lab environments in reverse dependency order to prevent idle cloud costs.



## 3. What Is a 3-Tier Architecture in OCI, and How Does Traffic Flow Through It?

### 1. Visual Traffic Flow (End-to-End)
```text
User (Browser)
   │  HTTPS (Port 443)
   ▼
Internet Gateway (IGW)
   │
   ▼
[Tier 1: Presentation Tier — Public Subnet (10.0.1.0/24)]
  └─► OCI Public Load Balancer
        │  HTTP (Port 8080) — Allowed via NSG / Security List
        ▼
[Tier 2: Application Tier — Private Subnet (10.0.2.0/24)]
  └─► Backend App Servers (Java / Spring Boot Compute VMs)
        │  DB Port (MySQL 3306 / Oracle 1521) — Allowed via NSG / Security List
        ▼
[Tier 3: Data Tier — Private Subnet (10.0.3.0/24)]
  └─► Database Server (MySQL HeatWave / OCI Autonomous DB)
```

### 2. Step-by-Step Request & Response Flow

1. **Step 1 — User to Tier 1 (Presentation Tier / Public Subnet):**
   * A user opens the website (`https://company.com`).
   * Traffic enters the VCN through the **Internet Gateway (IGW)** and reaches the **OCI Public Load Balancer** sitting in **Tier 1 (Public Subnet)**.
   * **Security:** Tier 1's **NSG / Security List** allows inbound **Ports `80` and `443`** from `0.0.0.0/0` (Internet). The Load Balancer terminates SSL/TLS and picks a healthy backend server.

2. **Step 2 — Tier 1 to Tier 2 (Application Tier / Private Subnet):**
   * The Load Balancer forwards the request privately to a **Backend Compute Instance** (running Java / Spring Boot / Node.js business logic) in **Tier 2 (Private Subnet)**.
   * **Security:** Tier 2 blocks all direct internet traffic and **only** allows inbound app port traffic (e.g., **Port `8080`**) from **Tier 1 (Load Balancer NSG / Subnet CIDR)**.
   * *(Outbound OS updates from Tier 2 route safely through a **NAT Gateway**).*

3. **Step 3 — Tier 2 to Tier 3 (Data Tier / Isolated Private Subnet):**
   * The App Server executes the business logic and sends a query to the **Database** inside **Tier 3 (Private Subnet)**.
   * **Security:** Tier 3 **only** allows inbound database port traffic (e.g., **Port `3306`** or **`1521`**) from **Tier 2**—having zero internet access.

4. **Step 4 — Response Returns to the User:**
   * **Tier 3 (Database)** returns the data -> **Tier 2 (App Server)** formats the response -> **Tier 1 (Load Balancer)** sends it back through the **Internet Gateway** -> **User's browser**.

### 3. Why Companies Use 3-Tier Architecture
* **Defense-in-Depth Security:** The database is hidden two private network layers deep and cannot be reached directly from the internet.
* **Independent Scaling:** You can scale **Tier 2** Compute instances up or down during traffic spikes without affecting Tier 1 or Tier 3.
* **Easy Maintenance:** Application updates in Tier 2 can be deployed independently without touching the database in Tier 3.




## 4. What Is the Difference Between a Dynamic Routing Gateway (DRG) and Local VCN Peering (LPG) in OCI, and When Would You Choose One Over the Other?

### 1. Side-by-Side Comparison: DRG vs. Local VCN Peering (LPG)

| Feature | Local VCN Peering (LPG) | Dynamic Routing Gateway (DRG v2) |
| :--- | :--- | :--- |
| **Architecture Model** | **1-to-1 Point-to-Point Bridge** — requires creating one LPG in VCN-A and another LPG in VCN-B and peering them together. | **Centralized Hub Router (Many-to-Many)** — a single DRG attaches up to **300 VCNs** plus hybrid links in one place. |
| **Geographic Scope** | **Same Region Only** — can only peer two VCNs located inside the exact same OCI region. | **Same Region + Cross-Region + Hybrid** — connects local VCNs, remote regions (via RPC), and on-premises/Azure (via FastConnect/VPN). |
| **Transit Routing Support** | **No Transit Routing (`Non-Transitive`):**<br>• `VCN-A` can **only** reach `VCN-B` (`VCN-B`'s CIDR).<br>• `VCN-A` **cannot** pass through `VCN-B` to reach `VCN-C`.<br>• `VCN-A` **cannot** use `VCN-B`'s **NAT Gateway** or **Internet Gateway** (each VCN needs its own NAT/IGW).<br>• `VCN-A` **cannot** pass through `VCN-B` to reach **On-Premises / Azure (VPN/FastConnect)** or another region. | **Full Transit Routing (`Transitive Central Hub`):**<br>• `Spoke-1` **can** pass through the DRG to reach `Spoke-2` and `Spoke-3`.<br>• `Spoke-1` **can** pass through the DRG and `Hub VCN` to share a single **NAT Gateway**, **Service Gateway**, or **Network Firewall**.<br>• `Spoke-1` **can** pass through the DRG to reach **On-Premises / Azure (VPN/FastConnect)** or a **Remote DR Region (RPC)**. |
| **Scalability (Multiple VCNs)** | **Poor at scale (Full Mesh)** — connecting 5 VCNs requires **20 separate LPGs** (10 peering pairs) and complex route tables. | **Scales effortlessly** — connecting 5 or 50 VCNs requires just **1 central DRG** with VCN attachments. |
| **Cost** | **Free** (no hourly or data transfer charge within the same region). | **Free for VCN-to-VCN attachments** in the same region (charges apply only for FastConnect ports or cross-region RPC data transfer). |

#### How LPG Fails at Transit Routing (Non-Transitive)

In OCI, a **Local Peering Gateway (LPG)** is strictly a **1-to-1 private tunnel**. It does **not** forward traffic that didn't originate inside its own VCN.

* **Scenario 1:** You connect VCN-A <-> Hub-VCN and Hub-VCN <-> VCN-B
```txt
+-------------+       LPG-1       +-------------+       LPG-2       +-------------+
|    VCN-A    | <===============> |   Hub-VCN   | <===============> |    VCN-B    |
| 10.1.0.0/16 |   (Works fine)    | 10.0.0.0/16 |   (Works fine)    | 10.2.0.0/16 |
+-------------+                   +-------------+                   +-------------+
       |                                                                   ^
       +----------------------- X  BLOCKED  X -----------------------------+
              VCN-A CANNOT pass through Hub-VCN to reach VCN-B
```
###### What happens step-by-step:
1. VCN-A sends a packet destined for VCN-B (10.2.0.10) into LPG-1.
2. It arrives at Hub-VCN.
3. Hub-VCN sees that the destination is not inside Hub-VCN (10.0.0.0/16).
4. Result: The packet is dropped immediately. Because LPG is non-transitive, Hub-VCN will not hand it off to LPG-2.

> The only way to fix this with LPG: Create a third direct pair of LPGs between VCN-A and VCN-B. As you add more VCNs, this becomes a messy spiderweb (full mesh).

* **Scenario 2:** Shared Hub NAT / Firewall Transit with LPG (Why It Fails)

You have a private `VCN-A` with **no** Internet Gateway or NAT Gateway of its own, and one centralized `Hub-VCN` that holds the Firewall / NAT Gateway / Internet Gateway, connected via an **LPG**.
```txt
+-------------+       LPG-1       +-------------+     IGW / NAT     +------------+
|    VCN-A    | <===============> |   Hub-VCN   | <==============> |  Internet  |
| 10.1.0.0/16 |   (Peered only)   | 10.0.0.0/16 |   (Public Exit) |            |
| (Private)   |        X          | (Firewall)  |                 |            |
+-------------+    BLOCKED FOR    +-------------+                 +------------+
                   TRANSIT EXIT
```
###### What happens step-by-step:
1. **Configure `VCN-A` Subnet Route Table:** Add a default route `0.0.0.0/0` pointing to `LPG-1` (the LPG inside `VCN-A`).
2. **Send Packet from `VCN-A`:** A workload in `VCN-A` (`10.1.0.15`) tries to reach an external endpoint (`0.0.0.0/0`) and sends the packet into `LPG-1`.
3. **Receive at `Hub-VCN`:** The packet arrives at `Hub-VCN`'s paired LPG (`LPG-1` peer).
4. **Check `Hub-VCN` Route Table:** `Hub-VCN` has a route for `0.0.0.0/0` pointing to its Firewall / NAT Gateway / Internet Gateway.
5. **Enforce LPG Non-Transitive Rule:** OCI's LPG data plane **does not** forward transit traffic from a peered VCN (`10.1.0.0/16`) into `Hub-VCN`'s shared egress gateways (NAT Gateway, Internet Gateway, or another LPG).
6. **Outcome:** The packet is dropped / egress fails. Even if route tables look configured, LPG only supports direct VCN-to-VCN traffic between the two peered VCNs.


#### How DRG v2 Solves It (Full Transit Routing)

A **DRG v2** acts like a real **virtual router**. Every VCN, on-premises network, or remote region plugs into it like spokes on a wheel.

* **Scenario:** You attach VCN-A, VCN-B, Hub-VCN, and On-Prem to one DRG
```tzt
                     +-------------+
                     |    VCN-A    |
                     | 10.1.0.0/16 |
                     +------+------+
                            | (VCN Attachment)
                            v
+-------------+      +-------------+      +-------------+
|   On-Prem   | <--> |             | <--> |    VCN-B    |
| (VPN / FC)  |      |   DRG v2    |      | 10.2.0.0/16 |
+-------------+      | (Hub Router)|      +-------------+
                     +------+------+
                            ^
                            | (VCN Attachment)
                     +------+------+
                     |   Hub-VCN   |
                     | (Firewall/  |
                     |   NAT GW)   |
                     +-------------+
```
What happens step-by-step:
1. VCN-A sends a packet destined for VCN-B (10.2.0.10) to the DRG.
2. The DRG checks its DRG Route Table.
3. It sees that 10.2.0.0/16 lives on the VCN-B attachment and forwards it right through.
4. Result: Success. Traffic flows seamlessly between them.


### 2. When to Choose Local VCN Peering (LPG) vs. DRG

#### Choose Local VCN Peering (LPG) When:
* You only have **two isolated VCNs** in the **exact same OCI region** (e.g., an App VCN talking to a Shared DB VCN) that need direct, private 1-to-1 communication.
* You have **no need for transit routing**, no on-premises VPN/FastConnect links, and no plans to expand into a multi-VCN Hub-and-Spoke network.

#### Choose a Dynamic Routing Gateway (DRG) When:
* You are building a **Hub-and-Spoke network** with **3 or more VCNs** (like my training architecture with a Hub VCN and multiple Spoke VCNs) and want centralized routing without managing dozens of LPG pairs.
* You need **Transit Routing** (for example, allowing private Spoke VMs to share a central **NAT Gateway**, **Service Gateway**, or **Network Firewall** inside the Hub VCN).
* You need **Cross-Region VCN Peering** (via Remote Peering Connection) or **Hybrid / Multi-Cloud Connectivity** (connecting OCI to on-premises via Site-to-Site VPN or to Azure via **FastConnect**).



## 5. What Are Symmetric Routing and Asymmetric Routing, and Why Does Asymmetric Routing Break Connections in OCI?

### 1. Symmetric Routing (Normal / Healthy Two-Way Path)
* **Definition:** Both the outgoing **Request** (from client to server) and the incoming **ACK / Response** (from server back to client) travel through the **exact same router or gateway path** in both directions.
* **Visual Flow:**
  ```text
  Laptop ---> Router A ---> Server   (Outgoing Request)
  Laptop <--- Router A <--- Server   (Returning ACK / Response)
  ```
* **Why It Works Smoothly:**
  * Because `Router A` sees both the outgoing request and the returning reply, connection tracking works cleanly and traffic flows normally.

### 2. Asymmetric Routing (Broken / Mismatched Path)
* **Definition:** The outgoing **Request** travels through one router/path (`Router A`), while the returning **ACK / Response** comes back through a **completely different router/path (`Router B`)**.
* **Visual Flow:**
  ```text
  Request:        Laptop ---> Router A ---> Server
  ACK / Response: Laptop <--- Router B <--- Server
  ```
  *Different forward and return paths = **Asymmetric Routing**.*

* **Why It Breaks Connections:**
  * Because `Router B` (or a second firewall/NAT device) **never saw the original outgoing request** that went through `Router A`, it has no record of the session in its connection tracking table—so it treats the returning reply as invalid/unauthorized and drops it.

  
### 3. Why Asymmetric Routing Is a Major Problem (3 Key Issues Explained Clearly)

1. **Firewall & NAT Devices Drop Return Packets:**
   * Suppose a firewall or NAT device sits on the first path (`10.0.0.1` -> `10.0.0.2`):
   ```text
   Request:  10.0.0.1 ---> Firewall / NAT ---> 10.0.0.2   ✓ (Allowed & Recorded)
   Response: 10.0.0.2 ---> Router B       ---> 10.0.0.1   ✗ (Dropped!)
                             ▲
             (Router B / Firewall-2 never saw the initial request)
   ```
   * When the server sends the reply back through a different router (`Router B` or a second firewall/NAT gateway), that return device has **no record of the outgoing connection**. Even if the initial request succeeded, the return packet is blocked—causing your SSH, ping, or web request to hang and time out.

2. **Stateful Inspection Fails (Security Lists, NSGs & Firewalls):**
   * Modern cloud firewalls—including **OCI Stateful Security Lists, NSGs, NAT Gateways, and OCI Network Firewalls**—use **Stateful Inspection**. This means they keep a live **session/state table** remembering every outgoing request (`SYN`) so they can automatically allow the matching reply (`SYN-ACK`) back in.
   * When the response takes a different path (`Router B`), that second firewall checks its state table, finds **zero record** of the initial request, assumes the returning packet is **unsolicited or unauthorized spoofed traffic**, and **silently drops it**.

3. **Troubleshooting & Debugging Becomes Very Hard:**
   * When diagnosing a timeout, **VCN Flow Logs** or packet captures on `Router A` will show the outgoing request leaving normally (`ACCEPT`), while the return traffic never shows up on `Router A` (because it went to `Router B` and got dropped there).
   * Splitting logs across two different paths makes it much harder and slower for engineers to trace where packets are actually disappearing.



## 6.What Is the Difference Between Internet Gateway (IGW), NAT Gateway (NAT), and Service Gateway (SGW) in OCI?

| Feature | Internet Gateway (IGW) | NAT Gateway (NAT) | Service Gateway (SGW) |
| :--- | :--- | :--- | :--- |
| **Traffic Direction** | **Bidirectional (Inbound + Outbound)** — users on the internet can reach the VM, and the VM can reach the internet. | **Outbound-Only (Egress Only)** — private VMs can initiate outbound connections to the internet, but **blocks all unsolicited inbound traffic**. | **Private Internal Access** — bidirectional communication strictly between your VCN and Oracle Cloud Services. |
| **Subnet Type Used** | **Public Subnet** (resources must also have a **Public IP**). | **Private Subnet** (resources only have **Private IPs**). | **Private Subnet** (or Public Subnet — uses **Private IPs** only). |
| **Network Path Used** | Public Internet. | Public Internet (translating private VM IPs to the NAT Gateway's single Public IP). | **Oracle Services Network (OSN)** — travels privately over Oracle's internal backbone (never traverses the public internet). |
| **Primary Use Cases** | • Public Load Balancers<br>• Bastion / Jump Servers<br>• Public-facing web servers | • Private VMs downloading OS updates/patches (`dnf update`) or calling external APIs safely | • Private VMs uploading backups/CSV logs to **OCI Object Storage** or pulling Oracle Linux YUM updates privately |



## 7. What Happens When You Type `amazon.com` in a Browser and Press Enter?

### Step 1: DNS Resolution (Domain Name -> IP Address)
* Computers communicate using IP addresses, not domain names. Your browser finds the IP address for `amazon.com` by checking caches in this exact order:
  1. **Browser Cache** -> **OS Cache (`/etc/hosts`)** -> **Home Router Cache** -> **ISP Recursive DNS Resolver**.
  2. If not cached, the Recursive Resolver queries the **Root DNS Server (`.`)** -> **Top-Level Domain Server (`.com`)** -> **Amazon's Authoritative Name Server**, which returns the IP address (often pointing to the nearest **CDN / Edge Location** for low latency).

### Step 2: TCP 3-Way Handshake (Establishing a Reliable Connection)
* Using the resolved IP address and **Port `443` (HTTPS)**, your browser establishes a reliable **TCP connection** with Amazon's server (or Load Balancer) via the **3-Way Handshake**:
  1. **`SYN`:** Your browser sends a Synchronize packet to the server.
  2. **`SYN-ACK`:** The server acknowledges and sends its own Synchronize packet back.
  3. **`ACK`:** Your browser acknowledges—the TCP connection is now open.
  4. **Ongoing delivery receipts:** After the connection is successfully established through the 3-way handshake, whenever data is sent from either side—whether a request or a response—the receiver sends back `ACK`s to confirm those chunks arrived in order, and if any chunk goes missing, the sender knows to resend it.

### Step 3: TLS / SSL Handshake (Encrypting the Connection for HTTPS)
* A **TLS Handshake** is the setup conversation between your browser and the server before any page data is sent—negotiating encryption parameters, authenticating the server, and establishing a shared session key.
* Because `amazon.com` uses **HTTPS**, your browser and the server perform a **TLS Handshake**(which exchanges the server's certificate, and key-exchange parameters) before any page data is sent:
  1. The server sends its **SSL/TLS Digital Certificate** (which contains the **domain name**, **issuer details**, **validity dates**, and the **public key**).
  2. Your browser verifies the certificate locally against the pre-installed trusted **Certificate Authority (CA)** root store already present in your **OS or browser** (no live call to the CA during the handshake).
  3. After confirming the asymmetric certificate check, both sides derive the same **symmetric session key** during the handshake (via key exchange), and all traffic is sent encrypted with that symmetric key.
  
### Step 4: HTTP Request Sent to Load Balancer & Backend Servers
* Your browser sends an encrypted **HTTP `GET /` request** over the secure connection.
* On Amazon's cloud infrastructure:
  * **Akamai WAF & DDoS Protection** inspect the request for malicious traffic.
  * A **Load Balancer** routes the request to a healthy **Web / Application Server** (which fetches product/cart data from backend microservices and databases).

### Step 5: HTTP Response & Browser Rendering
* The server sends back an **HTTP `200 OK` response** containing the **HTML** structure (plus links to CSS, JavaScript, and images).
* Your browser parses the HTML, builds the **DOM tree**, fetches additional assets (images/scripts) from the **CDN**, and renders the complete Amazon homepage on your screen.



## 8. What Is the Difference Between an OCI Event and an OCI Monitoring Alarm (Alert)?

### Side-by-Side Comparison Table

| Feature | OCI Events Service (Event Rules) | OCI Monitoring Alarms (Alerts) |
| :--- | :--- | :--- |
| **What It Tracks** | **Control-Plane / State Changes** — lifecycle or configuration actions happening to an OCI resource. | **Data-Plane / Performance Metrics** — continuous numeric measurements emitted by a resource over time. |
| **How It Triggers** | Triggers **immediately (instantaneous)** the exact second a specific API or lifecycle event occurs (no waiting period). | Triggers **only when a metric breaches a numeric threshold** for a defined **Pending Duration** (e.g., `CpuUtilization > 85%` for `5 minutes`). |
| **Query / Rule Logic** | Matches **JSON Event Attributes** (Service Name, Event Type, Compartment ID, Resource Tags). | Uses **MQL (Monitoring Query Language)** with time windows and aggregations (`.mean()`, `.max()`, `.rate()`). |
| **Supported Actions / Targets** | Can trigger **OCI Notifications** (Email/Slack), **OCI Functions** (serverless automation), or **OCI Streaming**. | Primarily sends notifications to **OCI Notifications Topics** (Email, SMS, Slack, PagerDuty, Webhooks) when state changes (`OK` -> `FIRING` -> `OK`). |
| **Real-World Examples** | • A Compute instance is **Stopped, Rebooted, or Terminated**<br>• A **Block Volume Backup** finishes or fails<br>• A **Security List** or **IAM Policy** is modified<br>• An Object is uploaded to **Object Storage** | • **CPU Utilization > 85%** for 5 minutes<br>• **Memory Utilization > 90%** for 5 minutes<br>• **Disk IOPS / Throughput** hits throttling ceiling<br>• **Load Balancer `5xx` errors** spike |

