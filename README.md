### Hardware partitioning between 5G Vs 6G run on real deployment

Hardware partitioning between 5G and 6G splits physical compute and radio resources across shared baseband and radio units.

When deploying Multi-RAT Spectrum Sharing (MRSS) on 6G-capable RAN hardware at site, __hardware partitioning__ between 5G and 
6G splits physical compute and radio resources across shared baseband and radio units. Instead of requiring separate physical 
networks, modern RAN architectures partition resources dynamically across three primary layers.

The anchor __MRSS Arbitrator__ which can split radio resources between 5G and 6G which sits in 6G RAN SW.

multi-vendor split.

What is architectural trade-off here, 6G Hardware vs. Legacy 5G Hardware?

* DU/Baseband partitioning: Running MRSS on new 6G-ready baseband hardware means a single high-capacity compute pool handles both 5G New Radio (NR) and 6G signal processing simultaneously. Today, cloud RAN solution is capable of running both 5G SA and MRSS. 

* Radio Unit (RU) & RF Front-End Sharing: When MRSS runs on new 6G-capable Radio Units (such as FR1 or upper mid-band FR3 hardware), the physical transceiver chain is shared across both radio access technologies.

### Layout description for deployment
  
```text

+---------------------------------------------------------------------------------------------------+
|                                   6G SUSTAINABLE DEPLOYMENT TOPOLOGY                              |
+---------------------------------------------------------------------------------------------------+

[1. CELL SITE / ANTENNA TIER]  (Power Envelope: High RF Efficiency + Passive Reflection)
+-------------------------------------------------------+     +-------------------------------------+
|                                                       |     |                                     |
| Active Giga-MIMO Radio & ISAC Array (FR3: 7-24 GHz)   |     | Passive / Semi-Passive RIS Panels   |
| - 256T256R GaN/CMOS RFICs                             |     | - Metamaterial Beam Steering        |
| - Integrated Monostatic/Bistatic Sensing Transceivers |     | - Near-Zero Watt Coverage Extension |
| - On-Tower DFE (Digital Front-End) Beamforming ASIC   |     +-------------------------------------+
+---------------------------+---------------------------+
                            |  High-Speed Optical eCPRI / RoCEv2 (400G/800G Deterministic Link)
                            v
[2. FAR-EDGE CONVERGED NODE]  (Unified Heterogeneous Server - Deterministic Real-Time Partition)
+---------------------------------------------------------------------------------------------------+
|                                                                                                   |
|  +-----------------------------+      PCIe Gen6 / CXL 3.0       +------------------------------+  |
|  | DPU / SmartNIC Subsystem    |<==============================>| Unified HBM / DDR5 Memory    |  |
|  | - IEEE 1588 PTP Sync        |      (Zero-Copy GPUDirect)     +---------------+--------------+  |
|  | - Hardware QoS & Crypto     |                                                ^                 |
|  | - L2 MAC Real-Time Sched.   |                                                |                 |
|  +-----------------------------+                                                v                 |
|  +---------------------------------------------------------------------------------------------+  |
|  | Hardware-Partitioned Compute Fabric (Dynamic Time/Space Slicing)                            |  |
|  |                                                                                             |  |
|  |  [Partition A: Deterministic RAN & ISAC]        [Partition B: Multi-Tenant Edge AI]         |  |
|  |  - AI-Native L1 PHY (Neural Rx, Channel Est.)   - Enterprise AI Inference / Local Agents    |  |
|  |  - Radar/Sensing Point-Cloud Extraction         - Real-Time Digital Twin Telemetry          |  |
|  |  - Executed on: Tensor/Vector Baseband + GPU    - Executed on: Reclaimed GPU/NPU Slices     |  |
|  +---------------------------------------------------------------------------------------------+  |
|  | Host Control CPU (ARM / RISC-V Low-Power Cores): L3 RRC, Local Telemetry, Thermal Governor  |  |
|  +---------------------------------------------------------------------------------------------+  |
+-------------------------------------------------+-------------------------------------------------+
                                                  |  Optical Transport (Deterministic Segment Routing)
                                                  v
[3. REGIONAL / CENTRAL CLOUD CORE]  (Evolutionary 5G SA + 6G AI/Sensing Domains)
+---------------------------------------------------------------------------------------------------+
|                                                                                                   |
|  +---------------------------------+   +-------------------------------------------------------+  |
|  | DPU-Accelerated User Plane      |   | Heterogeneous Compute Pool (CPU + Regional GPU)       |  |
|  | - Converged 5G/6G UPF           |   | - PS Domain (5G SBA Evolved: AMF/SMF/PCF)             |  |
|  | - Line-Rate Packet Forwarding   |   | - 6G AI Domain (Intent Engine, Model Lifecycle)       |  |
|  | - Sensing Data Offload Filter   |   | - 6G Sensing Core (Multi-Cell Object Fusion)          |  |
|  +---------------------------------+   +-------------------------------------------------------+  |
+---------------------------------------------------------------------------------------------------+
```
