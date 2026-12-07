
# Day 35 | File Systems (NTFS, FAT32, exFAT) & Virtual Hard Disk (VHD)

## Overview

In this session, I explored different File Systems and learned how to manage disk partitions and Virtual Hard Disks (VHD) using Windows Disk Management.

The session covers the differences between NTFS, FAT32, and exFAT, their file size limitations, disk initialization, and practical VHD configuration.

## Topics Covered

### 1. File Systems

- Introduction to File Systems.
- NTFS, FAT32, and exFAT.
- Differences between NTFS, FAT32, and exFAT.
- File size limitations.
- Understanding the 4 GB file size limitation in FAT32.

### 2. Disk Partition Management

- Shrinking the C Drive.
- Creating unallocated space.
- Creating two new partitions:
  - E Drive – NTFS (10 GB)
  - F Drive – FAT32 (10 GB)
- Testing file copy operations between NTFS and FAT32.
- Understanding why FAT32 cannot store individual files larger than 4 GB.
- Formatting the F Drive from FAT32 to NTFS.
- Verifying large file copy operations after changing the file system.

### 3. Virtual Hard Disk (VHD)

- Introduction to Virtual Hard Disk.
- Why Virtual Hard Disks are used.
- Fixed Size vs Dynamic Expanding VHD.
- Creating a Dynamic Expanding VHD using Disk Management.
- Allocating a 10 GB Virtual Hard Disk inside the E Drive.
- Initializing the VHD.
- Understanding MBR and GPT partition styles.
- Connecting and accessing the VHD.

### 4. VHD Storage Management

- Creating partitions inside the Virtual Hard Disk.
- Copying and pasting files larger than 4 GB into the VHD.
- Observing physical storage consumption.
- Understanding the relationship between VHD capacity and the available physical disk space.
- Testing storage limitations when the host drive runs out of space.

## Practical Observations

| Feature | Observation |
|---|---|
| NTFS | Supports individual files larger than 4 GB. |
| FAT32 | Does not support individual files larger than 4 GB. |
| FAT32 to NTFS | Formatting changes the file system. |
| Dynamic Expanding VHD | Uses physical storage as data is added. |
| VHD Storage | Depends on the available physical storage of the host drive. |

## Learning Outcomes

After completing this practical session, I learned how to:

- Understand and compare different File Systems.
- Create and manage disk partitions.
- Identify file system limitations through practical testing.
- Create and initialize a Virtual Hard Disk.
- Understand MBR and GPT.
- Monitor VHD storage consumption and physical disk limitations.

## YouTube Video Reference

**Day 35 – File Systems & Virtual Hard Disk (VHD)**

[Watch the Practical Demonstration](https://youtu.be/olqvfztpM-o)

---

**Series:** Windows Server Administration Practical Learning Journey  
**Day:** 35
