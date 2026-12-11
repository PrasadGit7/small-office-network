# Small Office Network

I built a simulated office LAN in Cisco Packet Tracer for four workstations and a shared printer. The router serves as the default gateway and assigns addresses to the PCs using DHCP.

## Topology

```text
Router0 (Cisco ISR 4321)
└── Switch0 (Cisco Catalyst 2960)
    ├── PC0
    ├── PC2
    ├── PC3
    ├── PC4
    └── Printer0
```

Every device connects to Switch0 by Ethernet. The PCs and printer share one IPv4 subnet.

## IP addressing

| Device or setting | Address |
|---|---|
| Office subnet | `192.168.10.0/24` |
| Subnet mask | `255.255.255.0` |
| Router LAN interface and default gateway | `192.168.10.1` |
| Printer0, static | `192.168.10.10` |
| DHCP range for PCs | `192.168.10.100–192.168.10.149` |

## Reproduce the lab

1. In Packet Tracer, connect the router, four PCs, and printer to the switch.
2. Set the router's switch-facing interface to `192.168.10.1/24` and enable it with `no shutdown`.
3. Configure the `OFFICE` DHCP pool using the [command cheat sheet](CHEATSHEET.md).
4. Set each PC to DHCP under **Desktop → IP Configuration**. Give Printer0 the static address, mask, and gateway from the table.
5. Run the verification commands below, then save the project as `small-office-network.pkt`.

## Verification

| Check | Result |
|---|---|
| PC network settings with `ipconfig` | IPv4 address `192.168.10.100`, mask `255.255.255.0`, gateway `192.168.10.1` |
| Router DHCP table with `show ip dhcp binding` | Four automatic leases from `192.168.10.100` through `192.168.10.103` |
| PC ping to router at `192.168.10.1` | 4 of 4 replies, 0% packet loss |
| PC ping to Printer0 at `192.168.10.10` | 4 of 4 replies, 0% packet loss |
| PC-to-PC ping | Pending. From a different PC, ping `192.168.10.100` and record the result. |

![Packet Tracer ping results for the router and printer](images/connectivity-test.png)

![Router DHCP binding table with four automatic leases](images/dhcp-bindings.png)

![PC IP configuration showing its IPv4 address, subnet mask, and gateway](images/pc-ipconfig.png)

## What I learned

- The switch connects devices on the LAN. The router provides the default gateway and, in this lab, also serves DHCP.
- DHCP exclusions keep the printer's static address outside the range offered to PCs.
- A DHCP binding confirms an address lease. A successful ping confirms IP reachability at the time of the test.
