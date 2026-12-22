# Day 49 | Microsoft Security Baseline Deployment Using Group Policy (GPO)

## Overview

As part of my Windows Server Administration Practical Learning Journey, I explored and implemented Microsoft Security Baseline in my Windows Server domain environment using Group Policy Management.

Microsoft Security Baseline provides a collection of Microsoft's recommended security configurations designed to improve the security posture of Windows operating systems and server environments.

In this practical session, I downloaded the Microsoft Security Compliance Toolkit and Windows Server Security Baseline package, extracted the necessary files, and imported the baseline configurations into a new Group Policy Object (GPO).

The main objective was to understand how Microsoft's recommended security configurations can be deployed and applied across a domain environment through centralized Group Policy management.

## Objectives

- Understand Microsoft Security Baseline and its purpose.
- Explore Microsoft Security Compliance Toolkit.
- Download the Windows Server Security Baseline package.
- Extract and transfer the baseline files to the Domain Controller.
- Create a dedicated Group Policy Object for Security Baseline.
- Import the Microsoft Security Baseline configurations.
- Review the imported security policy settings.
- Apply the updated Group Policy across the domain environment.
- Verify the applied security configurations.

## Lab Environment

| Component | Description |
|---|---|
| Server 1 | Domain Controller |
| Domain | ABC.com |
| Virtualization | VMware |
| Management Tool | Group Policy Management |
| Security Toolkit | Microsoft Security Compliance Toolkit |
| Baseline Package | Windows Server 2016 Security Baseline |

## Tools & Resources

**1. Microsoft Security Compliance Toolkit**

Used to download and manage Microsoft's recommended security baseline configurations.

**Official Download:**  
https://www.microsoft.com/en-us/download/details.aspx?id=55319

**2. Windows Server Security Baseline**

The downloaded baseline package contained the Group Policy configuration files required for importing the security settings.

**3. Group Policy Management Console (GPMC)**

Used to create a new GPO and import the Microsoft Security Baseline configurations into the domain environment.

## Practical Implementation

### Step 1: Preparing the Server Environment

- Prepared Server 1 in the VMware environment.
- Temporarily disabled Windows Firewall for testing purposes.
- The purpose was to verify whether the imported Microsoft Security Baseline would automatically enforce the firewall configuration.

### Step 2: Downloading Microsoft Security Baseline

- Opened a browser on the physical machine with internet access.
- Searched for Microsoft Security Compliance Toolkit.
- Accessed Microsoft's official download page.
- Downloaded the Windows Server 2016 Security Baseline package (approximately 1.5 GB).
- Extracted the downloaded ZIP package.

### Step 3: Transferring Baseline Files

- Located the extracted baseline folder on the physical machine.
- Copied the extracted folder to Server 1 inside the VMware environment.
- Prepared the baseline files for importing through Group Policy Management.

### Step 4: Creating a New Group Policy Object

- Opened Server Manager on Server 1.
- Navigated to Group Policy Management.
- Created a new GPO with the following name:

`Microsoft Security Baseline - Windows Server 2016`

- Prepared the newly created GPO for importing the Microsoft security configurations.

### Step 5: Importing Microsoft Security Baseline

- Right-clicked the newly created GPO.
- Selected the **Import Settings** option.
- Followed the Import Settings Wizard.
- Specified the extracted baseline folder location.
- Navigated to the `GPOs` directory.
- Selected the `SCM Windows Server 2016 Baseline`.
- Completed the import process.

### Step 6: Reviewing Imported Policy Settings

After importing the baseline configurations:

- Opened the newly configured GPO.
- Reviewed the imported Group Policy settings.
- Observed multiple security-related configuration changes.
- Verified that the baseline settings were successfully imported into the GPO.

### Step 7: Applying and Updating Group Policy

- Updated Group Policy using the following command:

`gpupdate /force`

- Allowed the domain environment to process the updated Group Policy configurations.
- Prepared the environment for security configuration verification.

### Step 8: Verifying Windows Firewall Configuration

Before importing the baseline, Windows Firewall was manually disabled for testing purposes.

After applying the Microsoft Security Baseline:

- Checked the Windows Firewall status again.
- Observed that Windows Firewall had automatically been enabled.
- Confirmed that the imported security configurations were affecting the server's security settings.

This verification demonstrated how the imported baseline could enforce security-related configurations through Group Policy.

## Verification & Results

The practical implementation demonstrated the following results:

- Microsoft Security Baseline was successfully imported into a new GPO.
- Multiple security-related policy settings appeared in the imported GPO.
- Group Policy was updated across the domain environment.
- Windows Firewall, which had previously been disabled for testing, was automatically enabled after applying the baseline.
- The server environment reflected the imported security configurations.

## Key Learning Outcomes

Through this practical session, I gained hands-on experience with:

- Microsoft Security Baseline.
- Microsoft Security Compliance Toolkit.
- Importing security configurations into Group Policy.
- Centralized security policy management.
- Applying Microsoft's recommended security configurations.
- Verifying security settings through practical testing.

## Screenshots & Documentation

All practical steps, configurations, and verification processes are documented with highlighted screenshots.

These screenshots illustrate the workflow, including downloading the baseline package, importing GPO settings, reviewing security configurations, and verifying Windows Firewall status.

## YouTube Video

**Watch the complete practical demonstration:**

[https://youtu.be/l3lSzGvJ9pg]

## Repository

This documentation is part of my ongoing Windows Server Administration Practical Learning Journey.

For more practical configurations and learning activities, explore the complete repository:

[Windows Server Administration Practical Learning Journey](https://github.com/irfan-ahmmed-sayam/Windows-Server-Administration-Practical-Learning-Journey)

---

**Learning by Doing | Documenting Every Practical Step**