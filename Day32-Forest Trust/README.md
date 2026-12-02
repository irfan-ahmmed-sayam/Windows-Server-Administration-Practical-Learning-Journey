# Day 32: Two-Way Forest Trust Between ABC.com & IAS.local

## Overview

In this practical lab, I configured a **Two-Way Forest Trust** between two separate Active Directory forests: `ABC.com` and `IAS.local`.

The objective was to establish a trust relationship between both forests and verify cross-forest authentication using a user account from the `IAS.local` domain on a computer joined to the `ABC.com` domain.

## Network Topology

![Network Topology](Topology%20Infographic.png)

### Forest 1: ABC.com

| Configuration | Details |
|---|---|
| Server Name | Server 1 |
| Server Role | Domain Controller |
| Domain Name | ABC.com |
| IPv4 Address | 192.168.10.1 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.254 |
| Preferred DNS | 192.168.10.1 |
| Alternate DNS | 192.168.20.1 |

### Forest 2: IAS.local

| Configuration | Details |
|---|---|
| Server Name | Server 2 |
| Server Role | Domain Controller |
| Domain Name | IAS.local |
| IPv4 Address | 192.168.20.1 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.20.254 |
| Preferred DNS | 192.168.20.1 |
| Alternate DNS | 192.168.10.1 |

## Practical Tasks Completed

### 1. Network Connectivity Configuration
- Configured LAN connectivity between Server 1 and Server 2.
- Configured IP addresses, subnet masks, default gateways, and DNS settings.
- Verified connectivity using the `ping` command.
- Verified domain name resolution for ABC.com and IAS.local.

### 2. Create a New Active Directory Forest
- Installed the Active Directory Domain Services (AD DS) role on Server 2.
- Created a new forest named `IAS.local`.
- Configured Server 2 as the Domain Controller for IAS.local.
- Logged in using the IAS.local administrative account.

### 3. DNS Stub Zone Configuration

**On Server 1 (ABC.com):**
- Created a Stub Zone for `IAS.local`.
- Configured Server 2 (192.168.20.1) as the Master DNS Server.
- Configured DNS Zone Transfer settings.

**On Server 2 (IAS.local):**
- Created a Stub Zone for `ABC.com`.
- Configured Server 1 (192.168.10.1) as the Master DNS Server.
- Configured DNS Zone Transfer settings.

### 4. Two-Way Forest Trust Configuration
- Opened Active Directory Domains and Trusts.
- Accessed the properties of the ABC.com domain.
- Started the New Trust Wizard.
- Entered the remote forest name: `IAS.local`.
- Selected Forest Trust.
- Selected Two-Way Trust.
- Selected This Domain Only.
- Configured Forest-Wide Authentication.
- Set a shared trust password.
- Configured the trust relationship.

### 5. Configure Trust on IAS.local
- Started the New Trust Wizard from the IAS.local domain.
- Entered the remote forest name: `ABC.com`.
- Selected Forest Trust and Two-Way Trust.
- Configured Forest-Wide Authentication.
- Confirmed the outgoing and incoming trust relationships.
- Authenticated using the ABC.com administrative credentials.

### 6. Cross-Forest Authentication Verification
- Created a test user account named `TD User` in the IAS.local domain.
- Used the IAS.local user account to log in to Client 1, which belongs to the ABC.com domain.
- Verified successful authentication.
- Used the `whoami` command to confirm the logged-in user and domain.

## Final Result

Successfully configured a Two-Way Forest Trust between `ABC.com` and `IAS.local`.

Verified cross-forest authentication by logging in to a computer in the ABC.com domain using a user account from the IAS.local domain.

## YouTube Video Reference

**Watch the complete practical demonstration:**

[YouTube Video – Day 32: Two-Way Forest Trust](https://youtu.be/XfDLMz2BXTc)

## Learning Topics
- Active Directory Domain Services (AD DS)
- Multiple Active Directory Forests
- Forest Trust
- Two-Way Trust
- DNS Stub Zone
- DNS Zone Transfer
- Forest-Wide Authentication
- Cross-Forest Authentication
- Domain Controller Configuration
- Trust Relationship Verification

---

**Project:** Windows Server Administration – Practical Learning Journey

**Day:** 32

**Domains:** ABC.com & IAS.local

**Topology Image:** `Topology Infographic.png`