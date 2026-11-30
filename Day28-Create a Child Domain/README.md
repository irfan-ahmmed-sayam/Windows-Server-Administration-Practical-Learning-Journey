# Day 28 | Create a Child Domain in Active Directory

## Overview
In this practical lab, I configured a Child Domain under an existing Active Directory Forest using Windows Server.

The Child Domain `IT.abc.com` was created under the existing Parent Domain `abc.com`. I also explored DNS Delegation, Trust Relationships, and verified the configuration using different Active Directory management tools.

## Lab Topology

![Topology](Topology.png)

## Lab Environment

| Server | Domain | IP Address | Role |
|---|---|---|---|
| Server 1 | abc.com | 192.168.10.1 | Parent Domain Controller |
| Server 2 | IT.abc.com | 192.168.20.1 | Child Domain Controller |

## Topics Covered

- Child Domain vs Tree Domain
- Parent and Child Domain Relationships
- Network Topology and IP Configuration
- DNS Configuration and Name Resolution
- Connectivity Testing using Ping
- Installing Active Directory Domain Services (AD DS)
- Creating a Child Domain in an Existing Forest
- DNS Delegation
- Parent-Child Trust Relationships
- Active Directory Domains and Trusts
- Active Directory Sites and Services
- Domain Controller Verification
- Logging in using a Parent Domain User Account

## Configuration Steps

1. Configure the network topology and IP addresses.
2. Configure DNS settings on both servers.
3. Test connectivity between Server 1 and Server 2.
4. Install the Active Directory Domain Services role on Server 2.
5. Select **Add a new domain to an existing forest**.
6. Select **Child Domain** as the domain type.
7. Enter the Parent Domain name: `abc.com`.
8. Enter the Child Domain name: `IT`.
9. Configure the required credentials and domain settings.
10. Configure DNS Delegation and other required settings.
11. Install and promote Server 2 as a Child Domain Controller.
12. Verify the Child Domain through Active Directory management tools.
13. Test login using a Parent Domain user account.

## Verification

- Verified the Child Domain in Active Directory Domains and Trusts.
- Checked DNS Delegation in the Parent Domain DNS Zone.
- Verified Domain Controllers in Active Directory Sites and Services.
- Checked DNS Zones on the Child Domain Controller.
- Successfully logged in to the Child Domain server using a Parent Domain user account.

## YouTube Video

▶️ **Video Tutorial:** [https://youtu.be/nLys4eEb0OQ]

## Learning Resources

- **Documentation:** This repository contains step-by-step configuration screenshots and practical documentation.
- **YouTube Channel:** TheMeaningofN

---

*Windows Server 2016 Practical Learning Journey*