# Day 33 | Windows Defender Firewall – Creating Firewall Rules & Blocking HTTPS Traffic

## 📌 Project Overview

This practical lab focuses on understanding and configuring **Windows Defender Firewall** in a Windows environment. The main objective is to understand how Firewall controls incoming and outgoing network traffic and how we can create custom Firewall rules to manage network access.

In this lab, we first explore the theoretical fundamentals of Firewalls, including Software-Based Firewalls, Windows Defender Firewall, Firewall Traffic Control, different types of Firewalls, and their advantages and limitations.

After completing the theoretical discussion, we move to a practical demonstration where we configure an **Outbound Firewall Rule** to block HTTPS traffic. By creating this rule, we prevent a normal PC from accessing HTTPS websites through a web browser.

This lab demonstrates how Windows Defender Firewall can be used to control application-level network access through protocol-based and port-based traffic filtering.

---

## 🎯 Lab Objectives

The main objectives of this lab are:

- Understand the fundamentals of Firewalls and their importance in network security.
- Understand Software-Based Firewalls and Windows Defender Firewall.
- Learn how Inbound and Outbound Firewall Rules work.
- Explore different types of Firewalls.
- Understand the advantages and limitations of Firewalls.
- Learn how to create custom Firewall rules.
- Configure an Outbound Firewall Rule.
- Block HTTPS traffic using TCP Port 443.
- Test and verify the Firewall rule.
- Modify Firewall Rule Properties and configure network profiles.

---

## 📚 Part 1: Firewall Fundamentals (Theory)

### 1. What is a Firewall?

A Firewall is a network security mechanism that monitors and controls incoming and outgoing network traffic based on predefined security rules.

It helps protect computers and networks by allowing or blocking network connections according to configured policies.

### 2. Software-Based Firewall

A Software-Based Firewall is a security application installed on an operating system or computer that monitors and controls network traffic.

It provides host-level traffic filtering and helps protect individual computers from unauthorized network access.

### 3. Windows Defender Firewall

Windows Defender Firewall is a built-in security feature of Windows that helps protect computers by filtering incoming and outgoing network traffic.

It allows administrators to create custom Firewall rules based on different criteria, such as:

- Program
- Port Number
- Protocol
- IP Address
- Network Profile
- Traffic Direction

### 4. Firewall Traffic Control

Windows Defender Firewall primarily manages network traffic through two types of rules.

**Inbound Rules**

Inbound Rules control network traffic coming from external devices or networks into the local computer.

**Outbound Rules**

Outbound Rules control network traffic initiated by the local computer and sent to external devices or networks.

Both types of rules help administrators control network communication according to security requirements.

### 5. Types of Firewalls

Different types of Firewalls include:

- Packet Filtering Firewall
- Stateful Inspection Firewall
- Proxy Firewall
- Next-Generation Firewall (NGFW)
- Web Application Firewall (WAF)

### 6. Advantages of Firewalls

- Helps prevent unauthorized network access.
- Controls incoming and outgoing network traffic.
- Provides an additional layer of network security.
- Allows administrators to create custom security policies.
- Helps restrict access to specific services and ports.

### 7. Limitations of Firewalls

- Incorrect Firewall configurations may block legitimate traffic.
- A Firewall cannot protect against every type of cyber threat.
- It does not replace antivirus or endpoint protection solutions.
- Misconfigured rules may create security vulnerabilities.
- Advanced threats may bypass traditional Firewall protection.

---

## 🛠️ Part 2: Practical Firewall Configuration

### Practical Lab Overview

In this practical demonstration, we use a normal Windows PC where Windows Defender Firewall is enabled.

Initially, we verify that the PC can access HTTPS websites through a web browser.

After confirming normal HTTPS connectivity, we create a custom Outbound Firewall Rule to block HTTPS traffic.

The objective is to prevent the PC from establishing HTTPS connections to external websites.

### Step 1: Verify Windows Defender Firewall Status

- Open Windows Defender Firewall.
- Verify that the Firewall is enabled.
- Confirm that the PC has normal internet connectivity.
- Open a web browser and access an HTTPS website.
- Verify that HTTPS websites are accessible before applying the Firewall rule.

### Step 2: Understand the HTTPS Protocol

Before creating the Firewall rule, we identify the protocol and port number used by HTTPS communication.

| Parameter | Configuration |
|---|---|
| Service | HTTPS |
| Transport Layer Protocol | TCP |
| Port Number | 443 |
| Traffic Direction | Outbound |
| Rule Type | Port-Based Rule |
| Action | Block the Connection |

**Why TCP Port 443?**

HTTPS uses TCP Port 443 for standard encrypted web communication. Therefore, we use this port number to identify and block HTTPS traffic through the Firewall.

### Step 3: Create an Outbound Firewall Rule

Since the HTTPS connection request is generated from our local PC and sent to an external web server, we need to create an Outbound Rule.

Configuration process:

1. Open Windows Defender Firewall with Advanced Security.
2. Navigate to Outbound Rules.
3. Select New Rule.
4. Choose the Port rule type.
5. Select TCP as the protocol.
6. Specify the remote port as 443.
7. Select Block the Connection.
8. Apply the rule to the required network profiles.
9. Provide a suitable name and finish the configuration.

**Firewall Rule Configuration:**

| Parameter | Value |
|---|---|
| Rule Direction | Outbound |
| Rule Type | Port |
| Protocol | TCP |
| Remote Port | 443 |
| Action | Block the Connection |
| Network Profiles | Domain / Private / Public |
| Rule Status | Enabled |

**Note:** The selected network profiles determine where the rule applies. The actual profile selection should match the configuration used in the practical demonstration.

### Step 4: Understand the Firewall Rule Properties

Windows Defender Firewall allows administrators to modify an existing rule through its Properties.

From the Properties window, we can modify different settings, including:

- General Settings
- Programs and Services
- Protocols and Ports
- Scope
- Advanced Settings
- Network Profiles
- Action and Rule Status

We can also specify whether the Firewall rule applies to the following network profiles:

- Domain Profile
- Private Profile
- Public Profile

This allows us to control where and under which network conditions the Firewall rule will be applied.

### Step 5: Test and Verify the Firewall Rule

After creating and enabling the Outbound Firewall Rule, we test the configuration.

Testing process:

1. Open a web browser.
2. Try accessing an HTTPS website.
3. Verify that the HTTPS connection is blocked.
4. Confirm that the Firewall rule is responsible for blocking the connection.

**Expected Result:**

Before applying the Firewall rule, HTTPS websites are accessible.

After applying the Outbound Firewall Rule, HTTPS connections using TCP Port 443 are blocked.

---

## 🌐 Network Protocol & Port Information

The following table summarizes the network-related information used in this practical lab.

| Network Parameter | Details |
|---|---|
| Application Layer Service | HTTPS |
| Transport Layer Protocol | TCP |
| Destination Port | 443 |
| Traffic Direction | Outbound |
| Firewall Rule Type | Port-Based |
| Firewall Action | Block |
| Source Device | Normal Windows PC |
| Destination | External HTTPS Web Server |
| Destination IP Address | External Server IP (Not specifically restricted in this lab) |

**Important:** This configuration blocks outbound TCP traffic to destination port 443. It does not specifically identify individual websites or domain names. Other network services using the same destination port may also be affected.

---

## 🔍 Practical Verification Summary

| Test Scenario | Expected Result |
|---|---|
| Access HTTPS website before Firewall configuration | Allowed |
| Create Outbound Rule for TCP Port 443 | Successfully configured |
| Enable Block Connection action | HTTPS traffic blocked |
| Access HTTPS website after configuration | Blocked |
| Modify Firewall Rule Properties | Configuration can be modified |

---

## 📖 Key Concepts Learned

Throughout this lab, we explored the following concepts:

- Firewall Fundamentals
- Software-Based Firewall
- Windows Defender Firewall
- Inbound and Outbound Rules
- Firewall Rule Creation
- TCP Protocol
- HTTPS Communication
- TCP Port 443
- Outbound Traffic Filtering
- Firewall Rule Properties
- Domain, Private, and Public Profiles
- Firewall Testing and Verification

---

## 🎥 YouTube Video Reference

Watch the complete practical demonstration of this lab:

**YouTube Video:** [https://youtu.be/mPSEa1Y2SJU]

---

## 🏁 Conclusion

In this practical lab, we explored the fundamentals of Windows Defender Firewall and learned how it controls incoming and outgoing network traffic.

We also created an Outbound Firewall Rule to block HTTPS communication using the TCP protocol and destination port 443.

Through this demonstration, we gained practical experience in creating, configuring, testing, and modifying Windows Defender Firewall rules.

This lab provides a foundation for understanding host-based Firewall management and basic network traffic control in Windows environments.

---