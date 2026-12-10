# Day 40 | File and Folder Permissions | Windows Server

## Overview

This lab focuses on understanding and implementing File and Folder Permissions in a Windows Server Active Directory domain environment.

The practical work covers NTFS Basic and Advanced Permissions, Permission Inheritance, Active Directory Organizational Units, Security Groups, and Group Policy-based Network Drive Mapping.

The main objective is to configure department-based folder access for IT and HR users while controlling their Read, Write, and administrative permissions through security groups.

## YouTube Video Reference

**Watch the Complete Lab:**

[https://youtu.be/-bLFP39lq-8]

## Lab Objectives

- Understand Basic and Advanced NTFS Permissions.
- Explore File and Folder Permission Inheritance.
- Create and organize Active Directory OUs, Users, and Security Groups.
- Configure department-based folder access.
- Apply NTFS permissions using Security Groups.
- Configure Read, Write, and Full Control permissions.
- Configure automatic Network Drive Mapping through Group Policy.
- Verify folder access using different domain user accounts.

## 1. Theoretical Concepts

### Basic NTFS Permissions

The following six basic permissions were discussed:

| Permission | Description |
|---|---|
| Full Control | Complete control over files and folders. |
| Modify | Allows users to modify, delete, and manage files and folders. |
| Read & Execute | Allows users to view and execute files. |
| List Folder Contents | Allows users to view folder contents. |
| Read | Allows users to view files and folder information. |
| Write | Allows users to create files and folders and make changes. |

### Advanced NTFS Permissions

Explored Advanced Security Settings and Special Permissions to understand more detailed access control.

### Permission Inheritance

Discussed how permissions are inherited from parent folders to child folders.

Two inheritance options were explored:

- **Convert inherited permissions into explicit permissions:** Keeps the existing inherited permissions but converts them into explicit permissions.
- **Remove all inherited permissions:** Removes inherited permissions from the selected folder.

## 2. Active Directory Configuration

Created separate Organizational Units for IT and HR under the ABC.com domain.

### IT Organizational Unit

**Users:**
- IT Admin
- IT User 1
- IT User 2

**Security Groups:**
- IT Group
- IT Junior

**Group Membership:**
- IT Group: IT Admin, IT User 1, IT User 2
- IT Junior: IT User 2

### HR Organizational Unit

**Users:**
- HR Admin
- HR User 1
- HR User 2

**Security Groups:**
- HR Group
- HR Junior

**Group Membership:**
- HR Group: HR Admin, HR User 1, HR User 2
- HR Junior: HR User 2

### Administrative Group

Created a separate security group named **Admin Group**.

**Group Members:**
- IT Admin
- HR Admin

This group was used to manage administrative access to the shared folder structure.

## 3. Shared Folder Structure

Created the following folder structure on Server 1:

```text
C:\
└── Share For All
    ├── Share For HR
    └── Share For IT
```

The main shared folder was configured as the common access point for domain users.

## 4. NTFS Permission Configuration

Configured NTFS permissions through the Security tab and Advanced Security Settings.

### Share For All

- Removed the default Everyone permission entry.
- Added IT Group and HR Group.
- Assigned Full Control permissions to both groups.
- Disabled Permission Inheritance.
- Converted inherited permissions into explicit permissions.
- Removed the unnecessary user permission entry.
- Added Admin Group, HR Group, and IT Group.

### Share For HR

- Removed IT Group from the HR folder permissions.
- Retained HR Group access.
- Added HR Junior.
- Configured Deny Write permission for HR Junior users.

### Share For IT

- Removed HR Group from the IT folder permissions.
- Retained IT Group access.
- Added IT Junior.
- Configured Deny Write permission for IT Junior users.

## 5. Group Policy – Network Drive Mapping

Configured automatic Network Drive Mapping through Group Policy in the ABC.com domain.

**Configuration Highlights:**

- Created a network drive mapping for Share For All.
- Applied the mapping through Group Policy.
- Configured automatic drive access for domain users.

This allows domain users to access the shared folder through an automatically mapped network drive after Group Policy is applied.

## 6. Practical Testing and Verification

Tested the configured permissions by logging in with different Active Directory user accounts.

### IT User 1

- Successfully accessed Share For IT.
- Could read and write files inside the IT folder.
- Could not access Share For HR.

### IT User 2

- Successfully accessed Share For IT.
- Could read folder contents.
- Could not create or modify files due to the Deny Write permission.
- Could not access Share For HR.

### IT Admin

- Successfully accessed both Share For IT and Share For HR.
- Verified administrative access.
- Could perform Read and Write operations.

### HR Users

Verified department-based folder access and the configured permission restrictions using HR user accounts.

## 7. Key Learning Outcomes

Through this practical lab, I explored how NTFS permissions and Active Directory Security Groups work together to control access to shared resources.

Key learning points:

- Managing file and folder access through NTFS permissions.
- Understanding explicit and inherited permissions.
- Organizing users through Organizational Units and Security Groups.
- Applying department-based access control.
- Restricting Write access for junior users.
- Providing administrative access through a dedicated security group.
- Automating network drive mapping through Group Policy.
- Verifying permissions using different domain accounts.

## Lab Environment

- **Platform:** VMware Workstation
- **Operating System:** Windows Server
- **Domain:** ABC.com
- **Server:** Server 1
- **Directory Service:** Active Directory Domain Services
- **File System:** NTFS
- **Management:** Group Policy Management

## Conclusion

This lab provided practical experience in configuring and managing File and Folder Permissions in a Windows Server domain environment.

By combining NTFS permissions, Active Directory Security Groups, Permission Inheritance, and Group Policy, I implemented department-based access control and verified the results using different domain user accounts.

All configuration steps are documented with highlighted screenshots for future reference and review.

---

**Part of my Windows Server Administration Practical Learning Journey.**