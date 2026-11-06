# Network Discovery, SNMP Probes & Virtualization

Vitrine RMM uses managed endpoints as local network probes to map Layer-2 switch ports, sweep subnets, and manage virtualization clusters.

---

## 1. Layer-2 Switch Port Mapping & Subnet Discovery

*   **SNMP v3 & LLDP/CDP Topology (`GET /api/discovery/topology`)**: Displays core switch interfaces, VLAN tags, link speeds, and discovered LLDP/CDP neighbors.
*   **Interactive Subnet Sweep (`POST /api/discovery/scan`)**: Triggers ARP and IP discovery sweeps across designated branch subnets to identify new or unmanaged devices.
*   **Switch Port Mapping (`POST /api/discovery/ports`)**: Map additional switch port interfaces and LLDP neighbors directly in the topology database.

---

## 2. Agentless Hypervisor & VM Lifecycle Management

*   **Cluster Monitoring (`GET` & `POST /api/virtualization/hosts`)**: Connect **Proxmox VE**, **VMware ESXi**, and **Microsoft Hyper-V** hosts to monitor CPU utilization, memory allocation, and datastore capacity.
*   **Direct VM Power & Snapshot Controls (`POST /api/virtualization/hosts/:hostId/vms/:vmid/action`)**: Start, stop, reboot, or snapshot individual guest virtual machines directly from the **Virtualization** view.
