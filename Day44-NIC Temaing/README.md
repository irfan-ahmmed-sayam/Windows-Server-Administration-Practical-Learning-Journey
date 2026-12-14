# Day 44: NIC Teaming Configuration in Windows Server

## Overview
This documentation covers the practical configuration of **NIC Teaming** in Windows Server using VMware. Three physical network adapters are combined into a single logical network adapter to demonstrate Load Balancing and Network Failover.

## Topics Covered
- Introduction to NIC Teaming and Its Purpose
- Three NIC Teaming Modes (Theoretical Overview)
- Three Load Balancing Modes (Theoretical Overview)
- Adding Physical Network Adapters in VMware
- Creating a NIC Team with Three Physical Adapters
- Configuring Load Balancing Mode (Address Hash)
- Creating Team: Test NIC 1
- Configuring IPv4 on the Logical Network Adapter
- Verifying Network Speed (3 Gbps)
- Testing Connectivity Using Continuous Ping (`ping -t`)
- Testing Network Failover by Disabling Physical Adapters
- Observing Network Speed Changes During Adapter Failure
- Verifying Automatic Recovery After Enabling Adapters

## Lab Environment
- **Virtualization Platform:** VMware
- **Server 1:** Connectivity Testing
- **Server 2:** NIC Teaming Configuration
- **Physical Network Adapters:** 3
- **NIC Team Name:** Test NIC 1
- **Load Balancing Mode:** Address Hash
- **Logical Adapter IP:** 192.168.10.2

## Practical Demonstration
This lab demonstrates how three physical network adapters can work together as a single logical network adapter. It also covers connectivity testing and failover behavior when individual physical adapters are disabled.

## Documentation
Detailed theoretical notes, practical configuration steps, and highlighted screenshots are included in this repository.

## YouTube Video
[Watch the Full Practical Demonstration](https://youtu.be/s7Tnj6988QY)