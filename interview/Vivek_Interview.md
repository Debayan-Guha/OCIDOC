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
