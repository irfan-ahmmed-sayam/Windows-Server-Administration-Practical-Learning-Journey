# Day 43 – FSMO Roles Explained & Transfer Between DC and ADC

## 📌 Overview

This practical session covers **FSMO (Flexible Single Master Operations) Roles** in Active Directory, including their responsibilities, importance, and practical transfer between a Domain Controller (DC) and an Additional Domain Controller (ADC).

The session includes theoretical explanations and practical demonstrations using both GUI and CLI methods.

## 🎥 Video Tutorial

**YouTube Video:** [Watch the Full Tutorial](https://youtu.be/GGesZf33wQs)

## 🖥️ Lab Environment

| Server | Role |
|---|---|
| Server 1 | Domain Controller (DC) |
| Server 2 | Additional Domain Controller (ADC) |

## 📚 Topics Covered

### 1. Introduction to FSMO

- What is FSMO (Flexible Single Master Operations)?
- Why FSMO Roles are required in Active Directory.
- Understanding the importance of Single Master Operations.
- FSMO Requirements and Duplicate SID prevention.

### 2. Forest-Wide FSMO Roles

**Schema Master**
- Controls and updates the Active Directory Schema across the entire Forest.
- Responsible for adding or modifying objects, classes, and attributes.

**Domain Naming Master**
- Controls Domain and Forest addition or removal.
- Ensures new Domain names remain unique.

### 3. Domain-Wide FSMO Roles

**RID Master**
- Allocates unique RID values for new Users, Computers, and Groups.
- Distributes RID Pools to other Domain Controllers.
- Helps prevent Duplicate SID creation.

**PDC Emulator**
- Handles password changes and authentication-related operations.
- Responsible for time synchronization.
- Acts as an important Domain Controller for certain GPO-related tasks.

**Infrastructure Master**
- Keeps references to objects from other Domains updated, including their SID and names.
- Particularly important in a Multi-Domain Environment.

### 4. Understanding SID and RID Generation

- Domain creation and Domain SID generation.
- RID Master allocation of RID Pools to Domain Controllers.
- Creating new Users and Groups.
- Understanding how Domain SID and RID combine to form a Full SID.

## 🛠️ Practical Demonstration

### Method 1: GUI-Based FSMO Role Transfer

**Transfer FSMO Roles from Server 1 to Server 2**

- Server 1 (DC) initially holds all five FSMO Roles.
- Transfer the Schema Master role.
- Transfer the Domain Naming Master role.
- Transfer the RID Master role.
- Transfer the PDC Emulator role.
- Transfer the Infrastructure Master role.
- Verify that all five FSMO Roles are assigned to Server 2 (ADC).

### Method 2: CLI-Based FSMO Role Transfer

**Transfer FSMO Roles Back from Server 2 to Server 1**

- Use the Command Line to transfer FSMO Roles.
- Transfer all five FSMO Roles from Server 2 (ADC) back to Server 1 (DC).
- Verify the final FSMO Role ownership.

## 🔄 FSMO Role Transfer Summary

| Method | Source Server | Destination Server |
|---|---|---|
| GUI | Server 1 (DC) | Server 2 (ADC) |
| CLI | Server 2 (ADC) | Server 1 (DC) |

## 🎯 Learning Outcomes

After completing this lab, you will understand:

- The purpose and responsibilities of all five FSMO Roles.
- The difference between Forest-Wide and Domain-Wide FSMO Roles.
- The relationship between SID and RID.
- How to transfer all five FSMO Roles using the GUI.
- How to transfer all five FSMO Roles using the CLI.

## 🏁 Conclusion

This lab demonstrates the theoretical concepts and practical implementation of FSMO Roles in Active Directory, including transferring all five roles between a Domain Controller and an Additional Domain Controller using two different methods.

**Part of my Windows Server Administration Practical Learning Journey.**