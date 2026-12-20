# Day 47 – RAID Configuration (RAID 0, RAID 1 & RAID 5)

## Overview

This lab focuses on understanding RAID (Redundant Array of Independent Disks), its different levels, and practical RAID configuration using Software RAID.

The documentation covers the fundamental concepts of RAID, the differences between Software RAID and Hardware RAID, and the working mechanisms of RAID 0, RAID 1, and RAID 5.

After completing the theoretical discussion, I performed practical configurations of all three RAID levels on my PC. I also tested different disk failure scenarios to observe how each RAID configuration behaves when a disk goes offline.

All configuration steps are documented with screenshots, including important settings, changes, and verification results.

## Topics Covered

### 1. Introduction to RAID
- What is RAID?
- Why RAID is used.
- Basic RAID concepts.
- Understanding data distribution across multiple disks.
- RAID performance and redundancy.

### 2. Types of RAID Implementation
- Software RAID.
- Hardware RAID.
- Differences between Software RAID and Hardware RAID.

### 3. RAID 0 – Striping
- Understanding the RAID 0 mechanism.
- How data is distributed across multiple disks.
- Storage capacity calculation.
- Practical RAID 0 configuration.
- Testing disk failure scenarios.
- Observing RAID 0 behavior when a disk fails.

### 4. RAID 1 – Mirroring
- Understanding the RAID 1 mechanism.
- How data is mirrored between two disks.
- Primary and backup disk concepts.
- Storage capacity calculation.
- Practical RAID 1 configuration.
- Testing disk failure scenarios.
- Verifying data availability after disk failure.
- Reactivating disks.

### 5. RAID 5 – Striping with Distributed Parity
- Understanding the RAID 5 mechanism.
- Data striping and distributed parity.
- How parity helps recover data.
- Storage capacity calculation.
- Practical RAID 5 configuration.
- Testing disk failure scenarios.
- Observing RAID behavior after a disk failure.
- Understanding disk reactivation and recovery.

## Practical Implementation

During this lab, I performed the following practical tasks:

1. Added additional virtual disks to the existing system.
2. Initialized and prepared the disks for RAID configuration.
3. Configured RAID 0 using two disks.
4. Configured RAID 1 using two disks.
5. Configured RAID 5 using three disks.
6. Verified the resulting storage capacity of each RAID configuration.
7. Took individual disks offline to simulate disk failure.
8. Observed how each RAID level responded to disk failures.
9. Brought the offline disks back online.
10. Reactivated disks and observed the RAID recovery behavior.

## RAID Comparison

| RAID Level | Technique | Minimum Disks | Fault Tolerance |
|---|---|---:|---|
| RAID 0 | Striping | 2 | No |
| RAID 1 | Mirroring | 2 | Yes, 1 disk |
| RAID 5 | Striping with Distributed Parity | 3 | Yes, 1 disk |

## Documentation Contents

This repository contains:

- Step-by-step configuration screenshots.
- Important configuration settings and highlighted changes.
- Theoretical notes explaining RAID mechanisms.
- Disk failure testing screenshots.
- RAID verification and recovery observations.

Each screenshot highlights the important steps and settings involved in the practical implementation.

## Learning Outcomes

Through this practical lab, I gained hands-on experience with:

- Understanding different RAID levels and their working mechanisms.
- Identifying the differences between RAID 0, RAID 1, and RAID 5.
- Understanding Software RAID and Hardware RAID.
- Configuring multiple RAID levels in a practical environment.
- Observing how disk failures affect different RAID configurations.
- Understanding data redundancy, parity, and fault tolerance.
- Reactivating disks after bringing them back online.

## Video Demonstration

The complete practical demonstration and configuration process is available on YouTube.

**YouTube Video:** [https://youtu.be/s7IAwGPhAc4]

---

**Lab:** Day 47  
**Topic:** RAID Configuration  
**RAID Levels:** RAID 0, RAID 1 & RAID 5  
**Focus:** Theory, Practical Configuration, Disk Failure Testing and Recovery

*This documentation is part of my ongoing IT Infrastructure and System Administration practical learning journey.*