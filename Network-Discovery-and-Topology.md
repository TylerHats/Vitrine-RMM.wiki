# Network Appliances, Discovery, Topology & Hypervisors (`v2.8.0`)

Vitrine RMM leverages online managed endpoints as subnet probes to monitor agentless network gear over SNMPv2c/v3, ICMP, and vendor-native APIs alongside hypervisor cluster orchestration.

---

## 1. Agent-Relayed SNMP, ICMP & Specialty Appliance Adapters

*   **Appliance Inventory (`GET` & `POST /api/discovery/appliances`)**: Monitors agentless infrastructure across client sites via designated same-company online probes:
    *   **Firewalls / Gateways** (FortiGate, SonicWall, Meraki, UniFi / EdgeOS): Tracks WAN link status, IPSec/WireGuard VPN tunnels, session counts, and throughput.
    *   **Managed Switches & Access Points** (Cisco Catalyst, UniFi, Aruba): Tracks link state, PoE watt draw, VLAN trunks, STP root, and connected SSIDs.
    *   **UPS & Smart PDUs** (APC Smart-UPS, Eaton): Tracks battery charge %, runtime remaining, load %, and input/output voltage.
    *   **NAS / Storage & BMC / Printers** (Synology DSM, TrueNAS, iDRAC/iLO/Redfish, HP LaserJet): Tracks RAID pool/SMART health, toner %, page counts, and thermal sensors.
*   **On-Demand Poll (`POST /api/discovery/appliances/:id/poll`)**: Dispatches an immediate SNMPv3 + ICMP / vendor-native poll via the local site agent probe.

---

## 2. Layer-2 Switch Port Mapping & Subnet Sweeps

*   **LLDP/CDP Topology (`GET /api/discovery/topology`)**: Visualizes switch uplink/downlink neighbors, VLAN IDs, port speeds, and endpoint MAC correlations.
*   **Subnet Sweep (`POST /api/discovery/scan`)**: Runs ARP and ICMP discovery across client site CIDRs to uncover rogue or unmanaged IP devices.

---

## 3. Agentless Hypervisor & VM Management

*   **Hypervisor Clusters (`GET` & `POST /api/virtualization/hosts`)**: Monitor **Proxmox VE**, **VMware ESXi / vSphere**, and **Microsoft Hyper-V** hosts, cluster memory/CPU headroom, and guest inventories.
*   **Guest VM Lifecycle (`POST /api/virtualization/hosts/:hostId/vms/:vmid/action`)**: Start, stop, reboot, or snapshot VMs directly from **Hypervisors & VMs** with SSRF-protected outbound calls.
