# Day 30 | Tree Domain Creation in Active Directory

## Project Overview
This project demonstrates how to create a **Tree Domain in Active Directory** within an existing Forest using VMware Workstation.

The lab includes an existing Root Domain (`abc.com`) and a newly created Tree Domain (`xyz.com`). The complete configuration process and verification are documented with practical screenshots.

## Network Topology

[**Tree Domain Network Topology**](Topology%20Infographic.png)

## Lab Environment

- Virtualization Platform: VMware Workstation
- Server 1: Domain Controller (abc.com)
- Server 2: Domain Controller (xyz.com)
- Root Domain: `abc.com`
- Tree Domain: `xyz.com`

## Network Configuration

| Configuration | Server 1 | Server 2 |
|---|---|---|
| IPv4 Address | 192.168.10.1 | 192.168.20.1 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |
| Default Gateway | 192.168.10.254 | 192.168.20.254 |
| Preferred DNS | 192.168.10.1 | 192.168.20.1 |
| Alternate DNS | 192.168.20.1 | 192.168.10.1 |

## Topics Covered

- VMware Lab Setup
- Network Connectivity and DNS Configuration
- AD DS Role Installation
- Tree Domain Creation
- Tree Domain Configuration
- Active Directory Domains and Trusts Verification

## YouTube Video Tutorial

Watch the complete practical demonstration:

[**Click Here to Watch the YouTube Video**](https://youtu.be/LZ0qURuTWIg)

## Technologies Used

- Windows Server
- Active Directory Domain Services (AD DS)
- DNS
- VMware Workstation

---

**Learning Journey:** Windows Server Administration Practical Learning Journey

