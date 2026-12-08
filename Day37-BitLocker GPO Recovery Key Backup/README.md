
# BitLocker Recovery Key Backup via GPO

## Overview

In this practical lab, I configured BitLocker Drive Encryption on a Windows Server member server and implemented centralized Recovery Key backup using Group Policy (GPO).

The main purpose of this configuration is to store BitLocker Recovery Keys in Active Directory so that administrators can retrieve them when needed, even if a user forgets their BitLocker password or loses access to the recovery information.

## Lab Environment

- **Domain Name:** ABC.com
- **Server 1:** Domain Controller
- **Server 2:** Member Server
- **Windows Feature:** BitLocker Drive Encryption

## Configuration Steps

### 1. Install BitLocker Drive Encryption
- Installed the BitLocker Drive Encryption feature on Server 1.
- Installed the BitLocker Drive Encryption feature on Server 2.

### 2. Configure Group Policy
- Configured TPM authentication settings through Group Policy.
- Enabled the required Group Policy settings for storing BitLocker Recovery Information in Active Directory.
- Applied the Group Policy across the ABC.com domain.

### 3. Enable BitLocker Encryption
- Configured BitLocker Drive Encryption on Server 2.
- Selected the OS Drive (C:) for encryption.
- Started the BitLocker encryption process.

### 4. Verify Recovery Key Backup
- Checked the BitLocker Recovery Information in Active Directory.
- Verified that the Recovery Key was stored in the domain environment.

## Expected Outcome

BitLocker Recovery Information is backed up to Active Directory through Group Policy, allowing domain administrators to retrieve the Recovery Key when necessary.

## Practical Documentation

This folder contains screenshots with highlighted steps covering the complete configuration and verification process.

## YouTube Video

[Watch the Practical Demonstration](https://youtu.be/SHGnwRcy3RU)
