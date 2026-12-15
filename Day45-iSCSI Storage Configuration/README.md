# Day 45 – iSCSI Storage Configuration in Windows Server

## Overview

This lab focuses on understanding and implementing iSCSI (Internet Small Computer System Interface) storage in a Windows Server environment.

Before starting the practical configuration, I explored the theoretical concepts of iSCSI and SAN (Storage Area Network), how they work, and the key differences between them.

After completing the theoretical discussion, I configured an iSCSI Target on Server 1 and connected it to Client 1 to provide network-based storage.

The practical implementation demonstrates how a storage disk can be provisioned from one server and accessed by another device over the network.

## Lab Environment

| Device | Role | IP Address |
|---|---|---|
| Server 1 | iSCSI Target Server | 192.168.10.1 |
| Client 1 | iSCSI Initiator | 192.168.10.101 |

## Storage Configuration Details

| Configuration | Details |
|---|---|
| Storage Provider | Server 1 |
| Storage Drive | E: Drive |
| Allocated Storage | 20 GB |
| Virtual Disk Type | iSCSI Virtual Disk |
| Allocation Type | Fixed Size |
| iSCSI Target Name | iSCSI-iFN-TAR1 |
| Authorized Initiator | Client 1 |
| Initiator IP | 192.168.10.101 |

## Theoretical Concepts

- Introduction to iSCSI (Internet Small Computer System Interface).
- Understanding SAN (Storage Area Network).
- How iSCSI works.
- How SAN works.
- Key differences between iSCSI and SAN.

## Practical Implementation

### 1. Install iSCSI Target Server

- Opened Server Manager on Server 1.
- Navigated to Add Roles and Features.
- Installed the iSCSI Target Server role service.

### 2. Create iSCSI Virtual Disk

- Opened the iSCSI configuration section from Server Manager.
- Selected the E: drive on Server 1.
- Created a new iSCSI Virtual Disk.
- Configured the virtual disk size to 20 GB.
- Selected Fixed Size as the allocation type.

### 3. Configure iSCSI Target

- Created a new iSCSI Target.
- Assigned the target name: `iSCSI-iFN-TAR1`.
- Added Client 1 as an authorized iSCSI Initiator.
- Specified Client 1's IP address: `192.168.10.101`.
- Completed the iSCSI Target configuration.

### 4. Discover iSCSI Target on Client 1

- Opened the iSCSI Initiator on Client 1.
- Discovered the iSCSI Target using Server 1's IP address.
- Entered `192.168.10.1` as the target portal address.
- Used Quick Connect to establish the connection.
- Verified the successful connection.

### 5. Initialize and Configure the iSCSI Disk

- Opened Disk Management on Client 1.
- Verified that the newly connected 20 GB iSCSI disk appeared as Disk 1.
- Initialized the newly connected disk.
- Created a new volume.
- Assigned the required volume settings.

### 6. Format and Verify the Volume

- Formatted the newly created volume on Client 1.
- Verified that the volume was accessible through File Explorer.
- Checked the Sharing and Security tabs.
- Confirmed that the connected iSCSI storage was accessible from Client 1.

## Final Outcome

Successfully configured iSCSI storage between Server 1 and Client 1.

A 20 GB fixed-size iSCSI Virtual Disk was created using the E: drive of Server 1 and connected to Client 1 over the network.

The newly connected disk was initialized, partitioned, formatted, and verified through Disk Management and File Explorer.

This practical exercise provided hands-on experience with iSCSI Target configuration, iSCSI Initiator connectivity, and network-based storage management in Windows Server.

## Documentation

This repository contains step-by-step documentation with highlighted screenshots and notes explaining the configuration process and important changes made during the lab.

## YouTube Video Demonstration

**Watch the complete practical demonstration:**

[https://youtu.be/GLHGUUg8WJc]

---

**Lab Series:** Windows Server Administration Practical Learning Journey  
**Day:** 45  
**Topic:** iSCSI Storage Configuration  
**Environment:** Windows Server