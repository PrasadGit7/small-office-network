# Small Office Network Command Cheat Sheet

Enter router commands in **Router0 → CLI**. If the initial setup dialog appears, type `no` and press Enter. The example uses `GigabitEthernet0/0/0`. Use the router port that actually connects to Switch0.

## Router setup

```text
enable
configure terminal
interface GigabitEthernet0/0/0
description Link to Switch0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
ip dhcp excluded-address 192.168.10.1 192.168.10.99
ip dhcp excluded-address 192.168.10.150 192.168.10.254
ip dhcp pool OFFICE
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
end
copy running-config startup-config
```

Press Enter to accept the default destination filename when prompted. Then save the Packet Tracer project itself as a `.pkt` file.

| Command | What it does |
|---|---|
| `enable` | Enters privileged EXEC mode, where the prompt ends in `#`. |
| `configure terminal` | Enters global configuration mode so you can change router settings. |
| `interface GigabitEthernet0/0/0` | Selects the Ethernet port connected to Switch0 for configuration. |
| `description Link to Switch0` | Adds a readable label to that interface in the router configuration. |
| `ip address 192.168.10.1 255.255.255.0` | Sets the interface IPv4 address and subnet mask. The PCs use this address as their gateway. |
| `no shutdown` | Enables the selected interface. |
| `exit` | Returns one level. Here it takes you from interface mode back to global configuration mode. |
| `ip dhcp excluded-address 192.168.10.1 192.168.10.99` | Keeps the lower address range, including the gateway and printer addresses, out of DHCP assignments. |
| `ip dhcp excluded-address 192.168.10.150 192.168.10.254` | Keeps the upper address range out of DHCP assignments, leaving `.100` through `.149` available. |
| `ip dhcp pool OFFICE` | Creates or opens the DHCP pool named `OFFICE` and enters its configuration mode. |
| `network 192.168.10.0 255.255.255.0` | Sets the subnet the DHCP pool serves. The exclusions determine the usable lease range within it. |
| `default-router 192.168.10.1` | Tells DHCP clients which IP address to use as their default gateway. |
| `end` | Leaves configuration mode and returns to the privileged EXEC prompt. |
| `copy running-config startup-config` | Saves the active router configuration for the next startup. |

## Router checks

Run these at the `Router#` prompt.

| Command | What it does |
|---|---|
| `show ip interface brief` | Lists interface IP addresses and link state. The connected interface should show `192.168.10.1` and both Status and Protocol should read `up`. |
| `show ip dhcp binding` | Lists DHCP leases and their client identifiers. The lab showed four automatic leases from `192.168.10.100` through `192.168.10.103`. |

## PC commands

Open **Desktop → Command Prompt** on a PC.

| Command | What it does |
|---|---|
| `ipconfig` | Displays the PC's IP settings. Check the IPv4 address, subnet mask, and gateway under FastEthernet0. |
| `ipconfig /all` | Requests more adapter details where supported. Use a forward slash. Plain `ipconfig` is enough for this lab. |
| `ping 192.168.10.1` | Tests whether the router's LAN interface responds. |
| `ping 192.168.10.10` | Tests whether the printer responds. |
| `ping 192.168.10.100` | Tests reachability to the PC holding that address. Run it from a different PC and use the target's current address if its lease changes. |
