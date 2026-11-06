# Network Appliances, SNMP Probes, Layer-2 Topology & Virtualization

Vitrine RMM uses online managed endpoints in each client site as local network probes to continuously monitor agentless network appliances over SNMP v2c/v3 and ICMP, map Layer-2 switch ports, sweep subnets, and manage virtualization clusters.

---

## 1. Agent-Relayed Network Appliance SNMP & ICMP Monitors

*   **Appliance Inventory (`GET` & `POST /api/discovery/appliances`)**: Monitors agentless infrastructure devices across client sites via designated online Managed Agent Probes in the same company and subnet:
    *   **Firewalls / UTM Gateways** (e.g., FortiGate, SonicWall, Meraki): Tracks WAN1/WAN2 link state, active IPSec VPN tunnels, active session counts, and IPS status.
    *   **Managed Layer-2/3 Switches** (e.g., Cisco Catalyst, Ubiquiti, Aruba): Tracks active ports, PoE watt budget utilization, Spanning Tree root state, and VLAN trunks.
    *   **Smart UPS & PDU Batteries** (e.g., APC Smart-UPS, Eaton): Tracks battery charge %, runtime remaining (minutes), load %, input/output VAC, and battery replacement warnings.
    *   **SAN / NAS Storage Arrays** (e.g., Synology RackStation, TrueNAS): Tracks RAID pool health, used/total capacity, IOPS, and drive S.M.A.R.T. status.
    *   **Network Printers & MFPs** (e.g., HP LaserJet Enterprise): Tracks toner %, maintenance kit / fuser life, paper tray status, and total page count.
*   **On-Demand SNMP Probe Poll (`POST /api/discovery/appliances/:id/poll`)**: Instructs the assigned local agent probe to execute an immediate SNMPv3 + ICMP poll and update RTT latency, CPU/RAM utilization, and uptime.

---

## 2. Layer-2 Switch Port Mapping & Subnet Discovery

*   **SNMP v3 & LLDP/CDP Topology (`GET /api/discovery/topology`)**: Displays core switch interfaces, VLAN tags, link speeds, and discovered LLDP/CDP neighbors.
*   **Interactive Subnet Sweep (`POST /api/discovery/scan`)**: Triggers ARP and IP discovery sweeps across designated branch subnets to identify new or unmanaged devices.
*   **Switch Port Mapping (`POST /api/discovery/ports`)**: Map additional switch port interfaces and LLDP neighbors directly in the topology database.

---

## 3. Agentless Hypervisor & VM Lifecycle Management

*   **Cluster Monitoring (`GET` & `POST /api/virtualization/hosts`)**: Connect **Proxmox VE**, **VMware ESXi**, and **Microsoft Hyper-V** hosts to monitor CPU utilization, memory allocation, and datastore capacity.
*   **Direct VM Power & Snapshot Controls (`POST /api/virtualization/hosts/:hostId/vms/:vmid/action`)**: Start, stop, reboot, or snapshot individual guest virtual machines directly from the **Virtualization** view.
