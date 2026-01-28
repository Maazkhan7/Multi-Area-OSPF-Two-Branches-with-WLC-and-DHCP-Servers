<div align="center">

# Multi-Area OSPF: Two Branches with WLC and DHCP Servers

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-OSPF-2ea44f)

</div>

---

## Overview

Two branches are connected through OSPF area 0, with each branch in its own area. Every branch has a multilayer switch, its own DHCP server, a wireless LAN controller and an access point.

| Item | Detail |
|---|---|
| **Lab date** | 28 January 2026 |
| **Backbone** | Two 2911 routers, area 0, serial link 1.1.1.0/24 |
| **Branch A** | Area 2, VLANs 10 to 40, 110 and 120 |
| **Branch B** | Area 1, VLANs 50 to 80, 130 and 140 |
| **DHCP servers** | 10.1.1.2 for Branch A, 20.1.1.2 for Branch B |
| **Wireless** | One WLC and one access point in each branch |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
! Branch A multilayer switch
interface Vlan10
 ip address 192.168.1.1 255.255.255.0
 ip helper-address 10.1.1.2
!
router ospf 1
 network 192.168.1.0 0.0.0.255 area 2
 network 10.1.1.0 0.0.0.255 area 2
 network 200.100.150.0 0.0.0.255 area 2
```

## Verification

### Route table on router1

Router1 learns Branch A as O IA over the serial link and Branch B as O from its own area.

![Route table on router1](01-route-table-on-router1.png)

### OSPF routes on router1

Only the OSPF routes.

![OSPF routes on router1](02-ospf-routes-on-router1.png)

### VLAN interfaces in branch A

The VLAN interfaces of Branch A, each with a helper address.

![VLAN interfaces in branch A](03-vlan-interfaces-in-branch-a.png)

### OSPF in branch A

All networks of Branch A are advertised in area 2.

![OSPF in branch A](04-ospf-in-branch-a.png)

### VLAN interfaces in branch B

The VLAN interfaces of Branch B use the other DHCP server.

![VLAN interfaces in branch B](05-vlan-interfaces-in-branch-b.png)

### OSPF in branch B

All networks of Branch B are advertised in area 1.

![OSPF in branch B](06-ospf-in-branch-b.png)

### DHCP pools for branch A

The DHCP pools of Branch A.

![DHCP pools for branch A](07-dhcp-pools-for-branch-a.png)

### DHCP pools for branch B

The DHCP pools of Branch B.

![DHCP pools for branch B](08-dhcp-pools-for-branch-b.png)

### Ping from pc5

PC5 in Branch A reaches 192.168.5.11 in Branch B, with only the first packet lost, and its DHCP server with no loss.

![Ping from pc5](09-ping-from-pc5.png)

### Ping from PC8

PC8 reaches 192.168.6.11 in Branch B. The first packet is lost, then 3 replies arrive.

![Ping from PC8](10-ping-from-pc8.png)

> 📝 **Note:** Two DHCP pools have a typing mistake that is visible in the screenshots: the pool for VLAN 70 has gateway 192.168.6.1 (it should be 192.168.7.1), and the pool for VLAN 120 starts at 192.168.11.10 (it should be 192.168.12.10).

## Key Takeaways

- Every area connects to **area 0**, and the routers between them are ABRs.
- The OSPF process ID is local. One switch uses process 1 and the other uses 2, and the routing still works.
- Check the gateway and the start address of every DHCP pool. One wrong digit cuts off a whole VLAN.

## Files

| File | Description |
|---|---|
| `Multi-Area-OSPF-Two-Branches-with-WLC-and-DHCP-Servers.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-route-table-on-router1.png` to `10-ping-from-pc8.png` | Verification screenshots |

*Lab completed on 28 January 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
