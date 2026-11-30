# Huawei HCIP-Datacom-Core: OSPF Labs

Hands-on OSPF lab configurations and network topologies based on the official **Huawei HCIP-Datacom-Core Technology Lab Guide**.

> **Important Requirement:** To open, run, and test the topology files (`.topo`) included in this repository, you must have the **Huawei eNSP (Enterprise Network Simulation Platform)** simulator installed and properly configured on your system.

## What You Will Learn

Through these labs, you will learn how to design, configure, and troubleshoot enterprise multi-area OSPF networks on Huawei VRP devices—mastering neighbor adjacencies, LSA types, special areas (Stub/NSSA), route summarization, authentication, and path manipulation.

## Covered Topics & Scenarios

* **Basic & Multi-Area OSPF:** Neighbor adjacency establishment, DR/BDR election, and inter-area routing.
* **LSA Analysis:** Detailed inspection of Type 1, Type 2, Type 3, Type 4, Type 5, and Type 7 LSAs in the LSDB.
* **Special Areas:** Configuration and verification of Stub, Totally Stub, NSSA, and Totally NSSA areas.
* **Route Control & Optimization:** Inter-area and external route summarization, route filtering, default route advertisement, and cost/path manipulation.
* **Security:** Area and interface-level OSPF authentication.

## How to Use This Repository

1. Clone or download this repository to your local machine.
2. Launch **Huawei eNSP** (along with VirtualBox/WinPcap/Wireshark dependencies).
3. Open the desired `.topo` file from the corresponding lab folder.
4. Start all network devices and review the configuration files or verify routing tables (`display ospf peer`, `display ospf lsdb`, `display ip routing-table`).
