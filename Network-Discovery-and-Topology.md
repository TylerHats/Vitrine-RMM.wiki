# Network Discovery, SNMP Probes & Topology

Vitrine RMM transforms ordinary managed endpoints into intelligent network probes to monitor unmanaged network appliances and map Layer-2 switch ports.

---

## 1. Managed Agents as Local Probes

Rather than requiring dedicated hardware appliances at each branch office, Vitrine RMM designates existing managed agents (such as domain controllers or servers) as **Local Network Probes**:
*   **Subnet ARP & IP Sweeps**: Automatically scans local subnets (e.g. `10.200.10.0/24`) to detect unmanaged hardware, rogue IoT devices, and printers.
*   **SNMP v2c / v3 Polling**: Polls network devices for:
    *   Switch port status, bandwidth utilization, and error drops.
    *   UPS battery runtime and load levels.
    *   NAS storage pool capacity and RAID health.
    *   Firewall interface throughput.

---

## 2. Layer-2 Switch Port Mapping & LLDP/CDP

Vitrine RMM correlates SNMP MIB tables and LLDP/CDP neighbor data to construct live switch port visualizations:
*   **Switch Interfaces**: Port number, configured VLAN, duplex speed (1 Gbps / 10 Gbps), and admin status.
*   **Neighbor Resolution**: Automatically maps which physical computer or access point is plugged into each switch port based on MAC tables and LLDP frames.

---

## 3. Hypervisor & Virtualization Monitoring

Vitrine RMM provides native agentless API integrations for major virtualization hypervisors:
*   **Proxmox VE**: API monitoring of cluster node CPU/RAM pools, ZFS storage free space, and VM run states.
*   **Microsoft Hyper-V**: WMI/PowerShell integration tracking physical host health, virtual switch allocations, and checkpoint ages.
*   **VMware ESXi**: vCenter / ESXi API monitoring for datastore utilization and snapshot creep.
