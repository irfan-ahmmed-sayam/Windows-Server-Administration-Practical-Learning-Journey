# Day 26: Core Server Domain Creation | Windows Server Active Directory

## 🎯 Lab Overview

In this practical lab, I created a new Active Directory domain directly on a Windows Server Core machine using PowerShell commands.

I also joined both CLI-based and GUI-based computers to the newly created domain and verified their domain membership.

**Domain Name:** `ias.com`

**DNS Server IP:** `192.168.10.50`

## 🎥 YouTube Video Tutorial

**Watch the complete practical session:**

[https://youtu.be/E_KTYGvIIT4]

## 🖥️ Practical Tasks Completed

1. **Configure DNS Server:** Removed the previous DNS configuration and configured the correct DNS server IP address (`192.168.10.50`).

2. **Install AD DS:** Installed Active Directory Domain Services and the required management tools on Windows Server Core.

3. **Create a New Domain:** Promoted the Core Server to a Domain Controller by creating a new Active Directory Forest named `ias.com`.

4. **Configure Domain Administrator:** Logged in using the Domain Administrator account and verified the domain information.

5. **Configure CLI 2 DNS:** Updated the DNS server configuration on CLI 2 using PowerShell and tested connectivity using ping commands.

6. **Join CLI 2 to the Domain:** Joined CLI 2 to the newly created `ias.com` domain using PowerShell and restarted the server.

7. **Join Client 1 to the Domain:** Configured DNS on the graphical Windows Client, joined it to the domain through System Properties, and restarted the computer.

8. **Verify Domain Membership:** Logged in using the Domain Administrator account and verified connectivity using `whoami` and `ping`.

9. **Verify Domain Computers:** Used the `Get-ADComputer` command from CLI 1 to confirm that CLI 2 and Client 1 were successfully added to Active Directory.

## 💻 PowerShell Commands Used

### 1. Configure DNS on CLI 2

```powershell
netsh interface ipv4 set dnsservers name=3 static 192.168.10.50
```

### 2. Install Active Directory Domain Services

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

### 3. Create a New Active Directory Forest

```powershell
Install-ADDSForest -DomainName "ias.com"
```

### 4. Join CLI 2 to the Domain

```powershell
Add-Computer -DomainName "ias.com" -Credential "ias\Administrator" -Restart
```

### 5. Verify Domain Computers

```powershell
Get-ADComputer -Filter *
```

## ✅ Lab Verification

- Successfully installed Active Directory Domain Services on Windows Server Core.
- Successfully created the new Active Directory Forest (`ias.com`).
- Successfully joined CLI 2 to the domain using PowerShell.
- Successfully joined Client 1 to the domain using the GUI.
- Verified domain connectivity and computer membership.
- Confirmed domain computers using `Get-ADComputer`.

## 📚 Learning Resources

**GitHub Repository:**  
[Windows Server Administration Practical Learning Journey](https://github.com/irfan-ahmmed-sayam/Windows-Server-Administration-Practical-Learning-Journey)

**YouTube Playlist:**  
[Windows Server Learning Journey](https://youtube.com/playlist?list=PLIEgi_iIRtLI&si=_ZNz737lzJe94scf)

---

*This documentation is part of my Windows Server Administration Practical Learning Journey.*