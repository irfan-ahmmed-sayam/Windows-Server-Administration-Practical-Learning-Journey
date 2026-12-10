# Day 39 | File Server Resource Manager (FSRM) | Quota Management & File Screening

## Overview

This practical lab focuses on understanding and implementing **File Server Resource Manager (FSRM)** in a Windows Server environment.

The lab covers the theoretical concepts of FSRM, its main functionalities, and its integration with SMB. After completing the theoretical overview, the practical implementation demonstrates how to manage storage consumption using Quota Management and control specific file types using File Screening.

Additionally, this lab demonstrates how File Screening affects child folders and how File Screening Exceptions can be configured to allow previously restricted file types in specific locations.

The entire implementation is performed using a domain-based environment consisting of Server 1 and Client 1 under the `ABC.com` domain.

## Lab Objectives

- Understand File Server Resource Manager (FSRM) and its main functionalities.
- Understand File Screening, File Groups, file extensions, and wildcard patterns.
- Understand how SMB and FSRM work together.
- Configure shared folders with Share Permissions and NTFS Security Permissions.
- Install and configure the FSRM role.
- Create and apply Quota Templates.
- Configure Hard Quotas to control storage consumption.
- Create custom File Groups to identify restricted file types.
- Configure Active File Screening.
- Understand how File Screening affects parent and child folders.
- Configure File Screening Exceptions.
- Verify all configurations from a domain-joined client.

## Lab Environment

The practical implementation uses two devices within a domain-based environment.

| Device | Configuration |
|---|---|
| Server 1 | Domain Controller |
| Client 1 | Domain-joined Client |
| Domain Name | ABC.com |
| Storage Drive | G: Drive |
| Shared Folder | FSRM |

### Environment Details

**Server 1**
- A domain named `ABC.com` is already configured.
- A shared folder named `FSRM` is created on the G: drive.
- The FSRM role is installed and configured on this server.
- Quota Management and File Screening configurations are performed here.

**Client 1**
- Joined to the `ABC.com` domain.
- Used to access the shared folder through a mapped Network Drive.
- Used to verify storage limitations and File Screening restrictions.
- Used to test File Screening Exceptions.

---

## Part 1: FSRM Theoretical Overview

Before starting the practical implementation, I explored the fundamental concepts and main functionalities of File Server Resource Manager.

### Topics Discussed

- What is File Server Resource Manager (FSRM)?
- Why do we use FSRM in a Windows Server environment?
- Main features and functionalities of FSRM.
- Introduction to Quota Management.
- Introduction to File Screening.
- Understanding File Groups.
- Understanding file extensions and wildcard patterns.
- How SMB and FSRM work together.
- How FSRM helps manage shared storage resources.

## Part 2: Shared Folder Creation and Permission Configuration

Before installing and configuring FSRM, I prepared the shared folder environment.

### Step 1: Create a Shared Folder

- Opened Server 1.
- Navigated to the G: drive.
- Created a new folder named `FSRM`.

### Step 2: Create a Domain User

- Opened Server Manager.
- Navigated to Tools.
- Opened Active Directory Users and Computers.
- Accessed the Users section.
- Created a new domain user named `FSRM`.

### Step 3: Configure Advanced Sharing Permissions

- Opened the Properties of the `FSRM` folder.
- Navigated to the Sharing tab.
- Opened Advanced Sharing.
- Accessed the Permissions section.
- Removed the default Everyone entry.
- Added the newly created `FSRM` domain user.
- Granted Full Control permission.

### Step 4: Configure NTFS Security Permissions

- Navigated to the Security tab of the folder properties.
- Added the `FSRM` domain user.
- Granted Full Control permission.

### Step 5: Access the Shared Folder from Client 1

- Logged in to Client 1.
- Mapped the shared folder as a Network Drive.
- Provided the `FSRM` domain user's credentials.
- Successfully connected to the shared folder.
- Created folders and uploaded different types of files.
- Verified that the client could access the shared resources according to the configured permissions.

**Observation:** At this stage, the client could use the shared folder without any storage quota or file-type restrictions.

## Part 3: FSRM Role Installation

After preparing the shared folder and verifying network access, I installed the FSRM role on Server 1.

### Installation Steps

1. Opened Server Manager on Server 1.
2. Selected Add Roles and Features.
3. Navigated through the installation wizard.
4. Selected the File Server Resource Manager role service under File and Storage Services.
5. Completed the installation.
6. Opened Tools from Server Manager.
7. Launched File Server Resource Manager.

The FSRM management console was now available for configuring Quota Management and File Screening.

## Part 4: Quota Management Configuration

Quota Management allows us to control how much storage space can be used within a particular folder or volume.

In this practical implementation, I created a custom Quota Template and applied it to the shared `FSRM` folder.

### Step 1: Create a Quota Template

- Opened File Server Resource Manager.
- Navigated to Quota Management.
- Selected Quota Templates.
- Created a new Quota Template.
- Configured the storage limit to **3 MB**.
- Selected Hard Quota as the quota type.
- Saved the custom template.

### Step 2: Create and Apply a Quota

- Navigated to Quotas.
- Selected Create Quota.
- Browsed and selected the shared folder path.
- Selected the option to derive properties from an existing Quota Template.
- Selected the previously created 3 MB Hard Quota Template.
- Completed the wizard and created the quota.

### Step 3: Verify Quota from Client 1

- Switched to Client 1.
- Refreshed the mapped Network Drive.
- Checked the available storage space.
- Verified that the shared folder was now limited according to the configured 3 MB quota.

**Observation:** Previously, the client could use the available shared storage without a configured quota. After applying the Hard Quota, the storage usage was restricted to the configured limit.

## Part 5: File Screening Configuration

File Screening allows administrators to control which file types can be stored in specific folders.

In this practical implementation, I configured File Screening to block `.mp3` and `.txt` files within the shared folder.

### Step 1: Create a Custom File Group

- Navigated to File Screening Management.
- Opened File Groups.
- Selected Create File Group.
- Assigned the name `Block MP3 and TXT`.
- Added the following wildcard patterns under Files to include:

```text
*.mp3
*.txt
```

- Saved the custom File Group.

### Step 2: Create a File Screen Template

- Navigated to File Screen Templates.
- Selected Create File Screen Template.
- Assigned the name `Block Audio and TXT`.
- Selected Active Screening as the screening type.
- Added the previously created `Block MP3 and TXT` File Group.
- Saved the File Screen Template.

### Step 3: Create and Apply a File Screen

- Navigated to File Screens.
- Selected Create File Screen.
- Browsed and selected the shared folder path:

```text
G:\FSRM
```

- Selected the option to derive properties from an existing File Screen Template.
- Selected the `Block Audio and TXT` template.
- Completed the wizard and created the File Screen.

### Step 4: Verify File Screening from Client 1

Switched to Client 1 and tested the configured restrictions.

The following tests were performed:

| File Type | Result |
|---|---|
| `.mp3` | Blocked |
| `.txt` | Blocked |
| Other permitted file types | Allowed |

**Observation:** Client 1 could no longer create `.mp3` and `.txt` files inside the shared FSRM folder. However, other permitted file types could still be created.

### Step 5: Verify File Screening on Child Folders

- Opened the existing child folder inside the shared FSRM folder.
- Attempted to create a `.txt` file.
- Attempted to create an `.mp3` file.
- Verified that both file types were also blocked inside the child folder.

**Observation:** The File Screening restriction also affected the child folders within the configured parent folder.

## Part 6: File Screening Exception Configuration

After verifying the File Screening restrictions, I configured a File Screening Exception to allow previously blocked file types inside a specific child folder.

### Step 1: Create a New Child Folder

- Accessed the shared FSRM folder from Client 1.
- Created a new child folder named:

```text
Audio and Text
```

### Step 2: Create a File Screening Exception

- Returned to Server 1.
- Opened File Server Resource Manager.
- Navigated to File Screening Management.
- Selected File Screen Exceptions.
- Selected Create File Screen Exception.
- Browsed and selected the newly created folder:

```text
G:\FSRM\Audio and Text
```

- Selected the previously created File Group:

```text
Block MP3 and TXT
```

- Completed the wizard and created the exception.

### Step 3: Verify the Exception from Client 1

Returned to Client 1 and tested the new exception.

The following tests were performed inside the `Audio and Text` folder:

- Created a new `.txt` file successfully.
- Created a new `.mp3` file successfully.
- Verified that both previously restricted file types were now allowed inside this folder.

**Observation:** The File Screening Exception allowed the previously blocked file types inside the specified folder, while the original File Screening restrictions remained applicable to the other locations.

## Final Lab Verification

The following table summarizes the practical results of this lab.

| Configuration | Expected Result | Status |
|---|---|---|
| Shared Folder Configuration | Client 1 can access the shared folder | Completed |
| Share Permissions | Configured Full Control access | Completed |
| NTFS Security Permissions | Configured Full Control access | Completed |
| FSRM Role Installation | FSRM installed on Server 1 | Completed |
| Hard Quota | Storage limited to 3 MB | Verified |
| File Group | `.mp3` and `.txt` identified | Verified |
| Active File Screening | `.mp3` and `.txt` blocked | Verified |
| Child Folder Screening | Restrictions inherited by child folders | Verified |
| File Screening Exception | `.mp3` and `.txt` allowed in the exception folder | Verified |

## Key Learning Outcomes

Through this practical implementation, I gained hands-on experience with:

- Understanding the purpose and functionalities of File Server Resource Manager.
- Managing shared folder access through Share Permissions and NTFS Security Permissions.
- Controlling storage consumption using Hard Quotas.
- Creating custom File Groups using file extensions and wildcard patterns.
- Restricting specific file types using Active File Screening.
- Understanding how File Screening affects child folders.
- Configuring File Screening Exceptions for specific folder locations.
- Verifying FSRM configurations from a domain-joined client.

## YouTube Video Reference

[WATCH THE FULL PRACTICAL LAB](https://youtu.be/SmnasYh6iTw)

## Repository Information

This documentation is part of my **Windows Server Administration Practical Learning Journey**.

The purpose of this repository is to maintain practical documentation, configuration steps, and highlighted screenshots for future reference.

**Note:** All configurations and verification steps documented here are based on my practical lab implementation.