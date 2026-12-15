# Day 46 | Customize Windows Server Installation Image Using DISM

## Overview

In Day 46 of my Windows Server Administration Practical Learning Journey, I demonstrated how to customize a Windows Server installation image using **DISM (Deployment Image Servicing and Management)**.

The main objective was to integrate the **DNS Server and DHCP Server roles** directly into the Windows Server `install.wim` file. This allows us to install Windows Server with these roles already integrated, without installing them separately after the operating system setup.

## What I Covered

- Introduction to DISM and its purpose.
- Locating and preparing the `install.wim` file.
- Mounting the Windows Server installation image.
- Checking available Windows Server features.
- Integrating the DNS Server role.
- Integrating the DHCP Server role.
- Saving changes and unmounting the image.
- Replacing the original `install.wim` using AnyBurn.
- Creating a new Virtual Machine using the customized ISO.
- Verifying the pre-integrated DNS and DHCP roles.

## DISM Commands

**1. Remove the Read-Only Attribute**
```cmd
attrib -R C:\install.wim
```

**2. Mount the Windows Server Image**
```cmd
Dism /Mount-Image /ImageFile:C:\install.wim /index:4 /MountDir:G:\MOUNT
```

**3. Check DNS Server Feature Information**
```cmd
Dism /Image:G:\MOUNT /Get-FeatureInfo /FeatureName:DNS-Server-Full-Role
```

**4. Enable DNS Server Role**
```cmd
DISM /Image:G:\MOUNT /Enable-Feature /FeatureName:DNS-Server-Full-Role
```

**5. Enable DHCP Server Role**
```cmd
DISM /Image:G:\MOUNT /Enable-Feature /FeatureName:Dhcpserver
```

**6. Save Changes and Unmount the Image**
```cmd
DISM /Unmount-Image /MountDir:G:\MOUNT /Commit
```

## Drive Locations

| Item | Location |
|---|---|
| Original install.wim | `C:\install.wim` |
| Mount Directory | `G:\MOUNT` |
| Image Index | `4` |

## Practical Implementation

1. Prepared the original Windows Server installation image.
2. Mounted the `install.wim` file using DISM.
3. Integrated DNS Server and DHCP Server roles.
4. Committed the changes and unmounted the image.
5. Used AnyBurn to replace the original `install.wim` inside the Windows Server ISO.
6. Created a new Virtual Machine using the customized ISO.
7. Verified that DNS Server and DHCP Server roles were already installed.

## Expected Outcome

Successfully customized the Windows Server installation image with pre-integrated DNS Server and DHCP Server roles.

This approach helps reduce post-installation configuration tasks when deploying new Windows Server machines.

## YouTube Video Tutorial

**Watch the Practical Demonstration:**

[YouTube Video Link – Add Your Video URL Here](https://youtu.be/VzI4MVwtdLo)

---

**Part of my Windows Server Administration Practical Learning Journey – Day 46.**

#WindowsServer #DISM #DNS #DHCP #SystemAdministration #ServerManagement