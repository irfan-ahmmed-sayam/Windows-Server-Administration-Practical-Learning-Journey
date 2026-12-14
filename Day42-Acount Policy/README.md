# Day 42 | Account Policies in Windows Server

## Overview

In this practical session, I explored **Account Policies** in a Windows Server environment. The main focus was to understand how password security, account lockout mechanisms, and Kerberos authentication work in both local and domain environments.

I explored the configuration process through Local Security Policy and Group Policy Management (GPMC), along with the different settings available under Account Policies.

## Topics Covered

### 1. Understanding Account Policies

Account Policies help manage password security, account lockout behavior, and authentication within a Windows environment.

There are two ways to configure Account Policies:

- **Local Account Policy:** Configured using Local Security Policy (`secpol.msc`).
- **Domain Account Policy:** Configured through Group Policy Management (GPMC).

### 2. Local Account Policy Configuration

Accessed Local Security Policy using the following command:

```cmd
secpol.msc
```

Navigated to:

`Security Settings → Account Policies`

Explored the three main policy categories:

- Password Policy
- Account Lockout Policy
- Kerberos Policy

### 3. Domain Account Policy Configuration (GPO)

Accessed Group Policy Management through Server Manager → Tools → Group Policy Management.

Navigated through the following path:

`Forest → Domains → ABC.com → Default Domain Policy → Edit`

Then accessed:

`Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies`

Explored the available Password, Account Lockout, and Kerberos policies.

### 4. Password Policy

Explored the following Password Policy settings:

| Policy | Description |
|---|---|
| Enforce Password History | Prevents users from reusing previous passwords. |
| Maximum Password Age | Requires users to change passwords after a specified period. |
| Minimum Password Age | Prevents users from changing passwords before a specified period. |
| Minimum Password Length | Defines the minimum number of characters required for a password. |
| Password Must Meet Complexity Requirements | Enforces password complexity requirements. |
| Store Password Using Reversible Encryption | Stores passwords in a decryptable format. |

**Note:** Reversible Encryption is generally recommended to remain disabled because it reduces password security.

### 5. Account Lockout Policy

Explored the following three settings:

| Policy | Configuration | Description |
|---|---|---|
| Account Lockout Threshold | 5 attempts | Locks the account after the configured number of unsuccessful login attempts. |
| Account Lockout Duration | 30 minutes | Determines how long the account remains locked. |
| Reset Account Lockout Counter After | 5 minutes | Defines when the unsuccessful login attempt counter resets. |

### 6. Kerberos Authentication

Explored Kerberos as the default authentication protocol in a Microsoft Active Directory domain environment.

Key concepts covered:

- Kerberos Authentication and its purpose.
- Ticket-Based Authentication.
- How Kerberos verifies a user's identity.
- Communication between the Client and Domain Controller.
- Authentication Service (AS).
- Ticket Granting Service (TGS).
- Ticket-based access to different network services.
- Single Sign-On (SSO).

**Kerberos Authentication Flow:**

1. The client requests authentication from the Authentication Service (AS).
2. The AS provides a Ticket Granting Ticket (TGT) after successful authentication.
3. The client uses the TGT to request a service ticket from the Ticket Granting Service (TGS).
4. The TGS provides a service ticket.
5. The client uses the service ticket to access the requested service.

This ticket-based authentication mechanism allows users to access multiple domain services without repeatedly entering their passwords.

## Practical Documentation

This repository contains the practical notes and highlighted screenshots related to the Account Policy configuration process.

The documentation covers:

- Local Security Policy navigation.
- Domain Group Policy configuration.
- Password Policy settings.
- Account Lockout Policy settings.
- Kerberos Authentication concepts and communication flow.

All screenshots and notes are organized for future reference and review.

## YouTube Video

Watch the complete practical session:

**Day 42 – Account Policies in Windows Server**

[https://youtu.be/8whkwEsUrXI]

## Learning Outcome

Through this session, I gained practical experience in navigating and understanding Account Policies in both local and domain environments. I also explored how Password Policy, Account Lockout Policy, and Kerberos Authentication contribute to security and authentication in an Active Directory environment.

---

**Part of my Windows Server Administration Practical Learning Journey.**