# Day 41 | Dynamic Access Control (DAC) – Windows Server

## Overview

This practical lab focuses on configuring and implementing **Dynamic Access Control (DAC)** in a Windows Server Active Directory environment.

The main objective was to understand how Dynamic Access Control uses user attributes, resource properties, file classification, Central Access Rules, and Central Access Policies to manage access to confidential files.

The lab also demonstrates how changing a user's Job Title attribute can dynamically affect their access permissions without manually modifying the existing folder permissions.

## Lab Environment

| Device | Configuration |
|---|---|
| Server 1 | Domain Controller (ABC.com) |
| Server 2 | Member Server / File Server |
| Client 1 | Domain-Joined Client |

**Domain Name:** ABC.com

## Topics Covered

- Introduction to Dynamic Access Control (DAC)
- Core Concepts of Dynamic Access Control
- KDC Support for Claims
- Claim Types and Claim Values
- Resource Properties
- Central Access Rules
- Central Access Policies
- Group Policy (GPO) Configuration
- File Server Resource Manager (FSRM)
- File Classification Rules
- Dynamic File Access Based on User Attributes

## Practical Implementation

### Step 1: Active Directory User Configuration

- Created an OU named `IT`.
- Created three domain users:
  - IT User 1
  - IT User 2
  - IT Admin
- Configured the Job Title attribute under the Organization section of each user's properties.
- Assigned the following attribute values:

| User Account | Job Title |
|---|---|
| IT User 1 | user |
| IT User 2 | user |
| IT Admin | admin |

- Created an IT security group.
- Added the three users as members of the IT group.

### Step 2: Enable KDC Support for Claims

Enabled KDC Support for Claims through Group Policy.

**Policy Location:**

`Computer Configuration → Policies → Administrative Templates → System → KDC`

Enabled the **KDC support for claims** policy.

### Step 3: DAC Folder and File Configuration

- Created a folder named `DAC` on Server 1.
- Created four test files inside the DAC folder.
- Added the keyword `Money` to File 1 and File 4.
- File 2 and File 3 did not contain the keyword `Money`.
- Configured the folder sharing settings on Server 2.
- Added Everyone with Full Control under the Sharing permissions.
- Configured NTFS permissions under the Security tab.
- Added the IT group with Modify permissions.
- Removed Everyone from the NTFS permissions.

### Step 4: Dynamic Access Control Configuration

Completed the following five configuration tasks:

**Task 1: Create Claim Type**

- Opened Dynamic Access Control from Active Directory Administrative Center.
- Created a new Claim Type using the `Title` attribute.

**Task 2: Configure Claim Values**

Configured two claim values:

| Value | Display Name |
|---|---|
| user | For User |
| admin | For Admin |

**Task 3: Enable Resource Property**

- Enabled the `Confidentiality` Resource Property.

**Task 4: Create Central Access Rule**

Created a Central Access Rule named `Confidential Info`.

Configured the following conditions:

- Resource Condition: Confidentiality equals High.
- User Condition: Title equals Admin.

Added the IT group under the Selective Permissions section and assigned Modify permissions.

**Task 5: Create Central Access Policy**

Created a Central Access Policy named:

`Money Confidential Policy`

Added the `Confidential Info` Central Access Rule to this policy.

### Step 5: Group Policy Configuration

Created a new GPO named:

`DAC Policy`

**Policy Location:**

`Computer Configuration → Policies → Windows Settings → Security Settings → File System → Central Access Policy`

- Added the `Money Confidential Policy`.
- Updated Group Policy on Server 1 and Server 2.

### Step 6: Apply Central Access Policy to DAC Folder

On Server 2:

- Opened the DAC folder properties.
- Navigated to the Security tab.
- Opened Advanced Security Settings.
- Changed the Central Access Policy to `Money Confidential Policy`.

### Step 7: File Classification Using FSRM

Opened File Server Resource Manager (FSRM) on Server 2.

**Classification Configuration:**

- Navigated to Classification Management.
- Refreshed Classification Properties.
- Verified the Confidentiality property.
- Created a new Classification Rule named `Conf`.
- Selected the DAC folder under the Scope section.
- Configured the following property conditions:

| Setting | Value |
|---|---|
| Property | Confidentiality |
| Property Value | High |
| Classification Method | Content Classifier |
| Keyword | Money |
| Evaluation Type | Re-evaluate |
| Override | Enabled |

- Saved the classification rule.
- Selected **Run Classification with All Rules and Wait** to execute the classification process.

## Testing and Verification

After completing all configurations, tested Dynamic Access Control using different domain accounts.

### Test 1: Login with IT User 1

Logged in to Client 1 using IT User 1.

**Observation:**

- File 1 – Access Denied
- File 2 – Access Granted
- File 3 – Access Granted
- File 4 – Access Denied

Files containing the keyword `Money` were classified as High Confidentiality and were inaccessible to IT User 1 because its Job Title attribute was `user`.

### Test 2: Login with IT Admin

Logged in to Client 1 using IT Admin.

**Observation:**

- File 1 – Access Granted
- File 2 – Access Granted
- File 3 – Access Granted
- File 4 – Access Granted

IT Admin could access all four files because its Job Title attribute was `admin`.

### Test 3: Change IT User 1 Attribute

- Returned to Server 1.
- Opened IT User 1's properties.
- Changed the Job Title attribute from `user` to `admin`.
- Returned to Client 1 and accessed the DAC folder again.

**Final Observation:**

After changing the Job Title attribute, IT User 1 could access all four files, including the confidential files, without manually changing the existing folder permissions.

## Final Outcome

Successfully implemented and tested Dynamic Access Control in an Active Directory domain environment.

This practical exercise demonstrated how user attributes and file classification can work together through Central Access Rules and Central Access Policies to dynamically control access to confidential resources.

## Screenshots and Documentation

All important configuration steps, policy settings, classification rules, and testing results are documented with screenshots.

The screenshots highlight the relevant configuration sections and verification results for future reference.

## YouTube Video

**Watch the complete practical demonstration:**

[https://youtu.be/r0ahbYJeY0E]

## Repository

Part of my Windows Server Administration Practical Learning Journey.

**GitHub Repository:**  
https://github.com/irfan-ahmmed-sayam/Windows-Server-Administration-Practical-Learning-Journey