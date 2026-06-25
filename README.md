# D02 - Linux Network

Practical study of Linux networking. The project covers static and dynamic routing, firewall configuration, NAT, and SSH tunneling.

## About the Project

As part of this project, a small network consisting of several virtual machines was built and configured. The main goal was to gain hands-on experience with basic and advanced Linux network administration tools: from manually adding routes to configuring Network Address Translation (NAT) and SSH tunnels.

All work was carried out on virtual machines running **Ubuntu Server 20.04 LTS**.

## Key Skills

The following technologies and tools were learned and applied during the project:

- **Addressing:** Working with the `ipcalc` utility, calculating masks and network ranges
- **Static Routing:** Configuring routes via `netplan`, adding them manually and persistently
- **Dynamic Addressing:** Setting up and configuring a `DHCP` server (`isc-dhcp-server`), MAC address binding
- **Network Diagnostics:** `iperf3`, `ping`, `traceroute`, `tcpdump`
- **Firewall:** Writing `iptables` rules, traffic filtering strategies
- **NAT:** Configuring `SNAT` and `DNAT` for internet access and publishing internal services
- **Tunneling:** Port forwarding via `SSH Tunnels` (Local and Remote Forwarding)
- **Virtualization:** Creating complex network topologies in VirtualBox

## Completed Tasks

All tasks were completed according to the technical specification. Brief summary of the work stages:

1.  **ipcalc Utility:** Calculating addresses, masks, and network ranges, determining IP type (public/private).
2.  **Static Routing:** Setting up two machines and configuring communication between them via manual and persistent route addition.
3.  **iperf3 Utility:** Measuring network bandwidth between a server and a client.
4.  **Firewall:** Configuring `iptables` on two machines using different ICMP traffic filtering strategies.
5.  **Static Network Routing:** Building a network of 5 machines (routers and workstations), configuring default gateways and static routes.
6.  **Dynamic IP Configuration (DHCP):** Deploying a DHCP server on routers and setting up automatic address assignment with MAC binding.
7.  **NAT:** Configuring Network Address Translation (SNAT and DNAT) on a router to provide internet access and external access to a web server.
8.  **SSH Tunnels:** Port forwarding using Local and Remote TCP Forwarding to access a web server bypassing the firewall.

## Network Structure

The final network topology implemented in the project:

- **Routers:** r1, r2
- **Workstations:** ws11, ws21, ws22
- **Networks:** 10.10.0.0/18, 10.20.0.0/26, 10.100.0.0/16
