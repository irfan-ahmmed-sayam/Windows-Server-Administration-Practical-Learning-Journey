# Day 34: Windows Firewall Management Using Group Policy (GPO)

## 📌 Overview

In this lab, I practiced centralized Windows Firewall management using Group Policy (GPO) in my **ABC.com Active Directory domain environment**.

The main objective was to enforce Windows Firewall across all domain members, prevent users from manually changing firewall settings, and allow ICMPv4 (Ping) traffic within a specific network range while keeping the firewall enabled.

## 🎯 Lab Objectives

- Enforce Windows Firewall across all domain members.
- Prevent domain users from turning Windows Firewall ON or OFF.
- Manage firewall settings centrally using Group Policy.
- Create an Inbound Firewall Rule to allow ICMPv4 traffic.
- Restrict ICMP traffic to the `192.168.10.0/24` network.
- Apply and verify Group Policy using `gpupdate /force`.
- Test network connectivity while Windows Firewall is enabled.

## 🖥️ Lab Environment

| Component | Configuration |
|---|---|
| Domain Name | ABC.com |
| Server 1 | Domain Controller |
| Client / Domain Members | Joined to ABC.com |
| Management Tool | Group Policy Management |
| Firewall | Windows Defender Firewall |
| Protocol | ICMPv4 |
| Network Scope | 192.168.10.0/24 |

## ⚙️ Practical Implementation

### 1. Identifying the Initial Problem

- Checked Windows Firewall status across domain members.
- Found that domain members could manually turn the firewall ON or OFF.
- Tested connectivity using the `ping` command.
- Observed that ICMP ping requests were blocked when the firewall was enabled.

### 2. Configuring Windows Firewall Through GPO

- Opened Group Policy Management on the Domain Controller.
- Created and configured the required Group Policy settings.
- Enforced Windows Firewall across domain members.
- Prevented users from manually disabling or changing firewall settings.

### 3. Creating an Inbound Firewall Rule for ICMP

- Created a new Inbound Firewall Rule through Group Policy.
- Selected ICMPv4 as the protocol.
- Selected the option to allow all ICMP services.
- Configured the remote IP address scope as:

`192.168.10.0/24`

- Applied the rule to allow ICMP traffic within the specified network.

### 4. Applying Group Policy

Executed the following command on domain members:

```cmd
gpupdate /force
```

This command forced the Group Policy update and applied the configured firewall policies.

### 5. Verification and Testing

After applying the Group Policy, I performed the following verification steps:

- Verified that Windows Firewall was automatically enabled.
- Confirmed that domain members could no longer manually turn OFF the firewall.
- Checked the administrator restriction notification when attempting to change firewall settings.
- Verified that the ICMPv4 Inbound Rule was applied.
- Tested ping connectivity while Windows Firewall remained enabled.
- Confirmed successful ping connectivity within the configured network scope.

## 📸 Practical Screenshots

This section contains the screenshots highlighting the configurations and verification steps performed during this lab.

<!-- Add your practical screenshots here if needed -->

## 🎥 YouTube Video Reference

Watch the complete practical demonstration:

**[Day 34 - Windows Firewall Management Using GPO](https://youtu.be/O8p45Jvhos8)**

## 📚 Key Learning Outcomes

Through this practical lab, I gained hands-on experience with:

- Centralized Windows Firewall Management.
- Group Policy Configuration and Deployment.
- Restricting User Access to Firewall Settings.
- Creating Inbound Firewall Rules.
- ICMPv4 Traffic Management.
- IP Address Scope Configuration.
- Group Policy Update and Verification.
- Network Connectivity Testing.

## 📝 Conclusion

This lab helped me understand how to manage Windows Firewall centrally using Group Policy, enforce firewall settings across domain members, and maintain network connectivity through properly configured ICMP firewall rules.

This documentation is part of my ongoing Windows Server Administration Practical Learning Journey.

---

**Learning by Doing | Practicing | Documenting | Improving**