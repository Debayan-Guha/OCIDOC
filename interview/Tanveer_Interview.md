### 1. My Day-to-Day Activities as an OCI Admin (Detailed Breakdown)
### 2. Difference between Boot Volume Backup vs. Custom Image in OCI
### 3. what are the Points to Take Care of While Setting Up an OCI Load Balancer
### 4. What Are the Types of Load Balancers in OCI?
### 5. Which Type of OCI Load Balancer Did You Use?




---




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


## 2. Difference between Boot Volume Backup vs. Custom Image in OCI

| Feature | Boot Volume Backup | Custom Image |
| :--- | :--- | :--- |
| **Why We Create It** | **For Safety & Recovery** — to restore a crashed, hacked, or deleted VM back to normal. | **For Launching Many New VMs** — to create 5 or 10 identical new VMs quickly without installing software again and again. |
| **Does the VM Stop?** | **No (Zero Downtime)** — OCI takes the backup quietly in the background while your VM keeps running. | **Yes (Brief Reboot)** — OCI temporarily stops/restarts the VM so it can capture a clean, error-free template. |
| **Can It Run Automatically?** | **Yes** — you can set daily, weekly, or monthly schedules (Gold, Silver, Bronze policies). | **No** — you create it manually whenever you finish setting up a template server. |
| **Backup Style** | Copies **only changed data** after the first backup (faster & cheaper). | Always saves a **complete full copy** of the OS + installed apps. |
| **Real-Life Example** | *"Before updating Linux, I took a Boot Volume Backup so if something breaks, I can restore the server."* | *"I installed Nginx and Java on one VM, created a Custom Image, and used it to launch 5 identical web servers."* |



## 3. what are the Points to Take Care of While Setting Up an OCI Load Balancer

### 1. Visibility Type: Public vs. Private Load Balancer
* **Public Load Balancer:** Choose this if users access the app from the **internet**—requires a **Public Subnet** with an **Internet Gateway (IGW)** in its Route Table, and assigns a Public IP.
* **Private Load Balancer:** Choose this for **internal traffic only** (e.g., sitting between your Web Tier and App Tier)—uses a **Private Subnet** and assigns only a Private IP.

### 2. Bandwidth Shape (Minimum & Maximum Mbps)
* In OCI, the **Flexible Load Balancer** lets you set a **Minimum Bandwidth** (e.g., `10 Mbps` for dev/test or `100 Mbps` for prod) and a **Maximum Bandwidth** (up to `8000 Mbps`).
* *Key Check:* Make sure the minimum bandwidth is high enough to handle baseline traffic without throttling, while capping max bandwidth to control cost.

### 3. Subnet & High Availability (Multi-AD / Regional Subnets)
* Always place the Load Balancer in a **Regional Subnet** (or select **two separate AD-specific subnets** in multi-AD regions like Ashburn/Frankfurt) so OCI automatically deploys a **Primary + Standby Load Balancer** for automatic failover.
* Ensure the subnet has enough free IP addresses available.

### 4. Security Lists / NSGs (Automatic vs. Manual in OCI Console)
When adding Backend Servers to a Load Balancer in the OCI Console, OCI gives two options for Security List rules:
* **1. Manually Configure Security List Rules:**
  * OCI makes **no automatic rule changes**—the Load Balancer and Backend VMs simply **use whatever Security List is already attached to their respective subnets** (and you edit those subnet Security List rules yourself if ports need to be opened).
* **2. Automatically Add Security List Rules:**
  * OCI automatically adds the required **Egress rule** on the Load Balancer subnet's Security List and **Ingress rule** on the Backend subnet's Security List for you.
* *(Optional NSGs: You can also check **"Use Network Security Groups"** during setup to attach NSGs directly to the Load Balancer.)*

### 5. Backend Set & Routing Policy (Load Balancing Algorithm)
* Choose the right **Load Balancing Policy** inside the Backend Set:
  * **Weighted Round Robin (Default):** Distributes traffic evenly (or by weight) across VMs.
  * **Least Connections:** Best when some requests take much longer than others.
  * **IP Hash:** Keeps the same user routed to the same backend VM.
* Enable **Session Persistence (Cookie-Based)** if the application requires sticky sessions (like shopping carts or login sessions).

### 6. Health Check Configuration (Crucial So Backends Don't Show `CRITICAL`)
* Configure the exact **Protocol** (`HTTP` or `TCP`), **Port** (e.g., `8080`), **URL Path** (e.g., `/health` or `/`), and **Expected Status Code** (e.g., `200`).
* *Key Check:* Make sure the backend service is actually running and returning `200 OK` on that path, and ensure the OS firewall (`firewalld`) inside the Linux VM allows that port—otherwise the Load Balancer marks the backend `CRITICAL` and stops sending traffic to it.

### 7. Listener & SSL/TLS Certificate (HTTPS Termination)
* Create a **Listener** matching the incoming protocol and port (`HTTP:80` or `HTTPS:443`).
* For **HTTPS (`443`)**, attach a valid **SSL/TLS Certificate** (via **OCI Certificates Service** or uploaded PEM certificate + private key) so the Load Balancer handles SSL termination cleanly, and optionally configure an **HTTP-to-HTTPS redirect rule**.


## 4. What Are the Types of Load Balancers in OCI?

### The 2 Core Load Balancer Types (Layer 7 vs. Layer 4)

| Feature | Application Load Balancer (ALB) | Network Load Balancer (NLB) |
| :--- | :--- | :--- |
| **OSI Layer** | **Layer 7 (Application Layer)** — understands HTTP, HTTPS, HTTP/2, WebSockets, and gRPC. | **Layer 4 (Transport Layer)** — handles raw **TCP, UDP, and ICMP** packets without inspecting application headers. |
| **SSL / TLS Termination** | **Yes** — terminates SSL/TLS certificates at the Load Balancer and can re-encrypt traffic to backends. | **No (SSL Passthrough only)** — passes encrypted packets straight through to the backend VMs. |
| **Smart Routing Features** | Supports **Path-based routing** (`/api` vs. `/images`), **Host-based routing**, HTTP header manipulation, URL redirects (`HTTP -> HTTPS`), and cookie-based **Session Persistence**. | No content inspection — routes purely based on **IP address and Port** (5-tuple hash). |
| **Latency & Throughput** | Slightly higher latency (due to Layer 7 packet inspection); scales flexibly from **`10 Mbps` up to `8,000 Mbps` (8 Gbps)**. | **Ultra-low latency & millions of packets per second**; automatically scales without needing bandwidth shape sizing. |
| **Client IP Preservation** | Replaces client IP with Load Balancer IP (passes original client IP via **`X-Forwarded-For`** HTTP header). | **Preserves the original Client Source IP** directly at the packet level (transparent proxy). |
| **Cost** | Paid hourly + bandwidth shape (`10 Mbps` to `8 Gbps`). | **Free** (no hourly or bandwidth charge in OCI). |
| **Best Use Cases** | Web applications, REST APIs, microservices needing HTTPS termination, path routing, or sticky sessions. | High-throughput TCP/UDP workloads, gaming, streaming, DNS, databases, or firewall appliances needing ultra-low latency. |


## 5. Which Type of OCI Load Balancer Did You Use?

We used the **OCI Application Load Balancer (Layer 7 — Flexible Shape)**, deployed as a **Public Load Balancer** inside a Public Subnet. It handles HTTP/HTTPS traffic (`Ports 80/443`), supports SSL/TLS termination and HTTP health checks, and distributes requests across our backend Compute instances using the **Weighted Round Robin** routing policy.









