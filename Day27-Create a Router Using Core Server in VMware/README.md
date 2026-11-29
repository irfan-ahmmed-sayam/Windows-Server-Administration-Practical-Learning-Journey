# Day 27 | Create a Router Using Windows Server Core in VMware

This lab demonstrates how to create and configure a Windows Server-based Router using **Windows Server Core 2016** in VMware.

The environment contains two separate LAN networks connected through VMware Logical Switches. Two Clients are connected to the respective LANs.

## Network Topology Lab Diagram

![Network Topology Lab Diagram](./Network%20Topology%20Lab%20Diagram.png)

> **Important:** Upload the topology image to the root of this GitHub repository and keep its filename exactly as `Network Topology Lab Diagram.png` so that it displays correctly above.

## Lab Environment

- **Operating System:** Windows Server 2016 Core
- **Virtualization Platform:** VMware
- **Router:** Windows Server Core
- **Virtual Switches:** SW1 and SW2
- **Network Interfaces:** LAN1 and LAN2

## Network Configuration

### LAN1 Network

| Component | Configuration |
|---|---|
| Network | `192.168.10.0/24` |
| Router IP / Default Gateway | `192.168.10.254` |
| Logical Switch | `SW1` |
| Client | `Client1` |
| Client IP Address | `192.168.10.101` |

### LAN2 Network

| Component | Configuration |
|---|---|
| Network | `192.168.20.0/24` |
| Router IP / Default Gateway | `192.168.20.254` |
| Logical Switch | `SW2` |
| Client | `Client2` |
| Client IP Address | `192.168.20.101` |

## Tasks Covered

- Set up Windows Server Core as a Router in VMware.
- Rename and configure network adapters using PowerShell.
- Configure the LAN1 and LAN2 IP addresses.
- Install the required Routing features.
- Create VMware Logical Switches (SW1 and SW2).
- Connect the router interfaces to their respective Logical Switches.
- Connect and configure two Clients on separate LAN networks.
- Perform ping and network connectivity tests.
- Use the `ping -S` command to test connectivity using a specific source IP address.

## YouTube Video

**Video Link:** [Add your YouTube video link here](https://youtu.be/GFPautR-4Vw)

---

This lab is part of my **Windows Server Administration Practical Learning Journey**.
