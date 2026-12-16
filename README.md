# Task-4-Setup-and-Use-a-Firewall-on-Windows
# Cyber Security Internship – Task 4
## Setup and Use a Firewall on Windows

![Windows](https://img.shields.io/badge/OS-Windows%2011-blue)
![Firewall](https://img.shields.io/badge/Tool-Windows%20Defender%20Firewall-green)
![PowerShell](https://img.shields.io/badge/Shell-PowerShell-blue)

## 📌 Objective

The objective of this task is to configure and manage Windows Defender Firewall, create firewall rules, block specific network traffic, test connectivity, and understand how firewalls protect a computer from unauthorized network access.

## 🛠️ Tools and Technologies

- Windows 11
- Windows Defender Firewall with Advanced Security
- Windows PowerShell 5.1
- TCP/IP Networking

## 📖 Practical Implementation

### 1. Check Firewall Status

Used PowerShell to check the status of Windows Firewall profiles.

```powershell
Get-NetFirewallProfile | Format-Table Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

**Result:** Domain, Private, and Public firewall profiles were enabled.

### 2. View Existing Inbound Rules

Listed the existing inbound firewall rules.

```powershell
Get-NetFirewallRule -Direction Inbound |
Select-Object DisplayName, Enabled, Action |
Format-Table -AutoSize
```

**Result:** Successfully displayed the existing inbound firewall rules.

### 3. Create a Rule to Block Port 23

Created a firewall rule to block incoming TCP traffic on port 23 (Telnet).

```powershell
New-NetFirewallRule -DisplayName "Task4-Block-Telnet-Port23" -Direction Inbound -Protocol TCP -LocalPort 23 -Action Block -Profile Any
```

**Result:** The firewall blocking rule was successfully created.

### 4. Verify the Firewall Rule

Checked whether the newly created rule was enabled and configured correctly.

```powershell
Get-NetFirewallRule -DisplayName "Task4-Block-Telnet-Port23" |
Format-List DisplayName, Enabled, Direction, Action
```

**Verified configuration:**
- Display Name: Task4-Block-Telnet-Port23
- Enabled: True
- Direction: Inbound
- Action: Block

### 5. Verify Port Configuration

Checked the protocol and local port associated with the firewall rule.

```powershell
Get-NetFirewallRule -DisplayName "Task4-Block-Telnet-Port23" |
Get-NetFirewallPortFilter
```

**Result:**
- Protocol: TCP
- Local Port: 23
- Remote Port: Any

### 6. Test Network Connectivity

Tested the connection to port 23 on the local computer.

```powershell
Test-NetConnection -ComputerName localhost -Port 23
```

**Result:** TcpTestSucceeded: False

No application was listening on port 23. Therefore, the failed connection does not independently prove that the firewall caused the connection failure. The blocking rule itself was successfully verified.

### 7. Remove the Temporary Firewall Rule

Removed the temporary test rule after completing the experiment.

```powershell
Remove-NetFirewallRule -DisplayName "Task4-Block-Telnet-Port23"
```

Verified its removal:

```powershell
Get-NetFirewallRule -DisplayName "Task4-Block-Telnet-Port23" -ErrorAction SilentlyContinue
```

**Result:** No matching rule was returned, confirming its removal.

### 8. Final Firewall Status

Checked the firewall profiles again.

```powershell
Get-NetFirewallProfile | Format-Table Name, Enabled
```

**Final Result:**

| Profile | Status |
|---|---|
| Domain | Enabled |
| Private | Enabled |
| Public | Enabled |

All firewall profiles remained enabled after testing.

## 📸 Screenshots

The `screenshots` folder contains evidence of the practical implementation.

| Screenshot | Description |
|---|---|
| 01-firewall-status.webp | Firewall profile status |
| 02-block-port-23.webp | Creating the blocking rule |
| 03-verify-firewall-rule.webp | Verifying the rule and port |
| 04-firewall-test-results.webp | Testing TCP port 23 |
| 05-remove-firewall-rule.webp | Removing the temporary rule |

## 📚 Key Concepts Learned

1. Understanding Windows Defender Firewall.
2. Difference between inbound and outbound traffic.
3. Understanding TCP ports and network connections.
4. Creating and managing firewall rules.
5. Blocking unwanted network traffic.
6. Testing network connectivity using PowerShell.
7. Verifying and removing firewall rules.

## 🎯 Conclusion

Successfully configured and tested Windows Defender Firewall using PowerShell. Created an inbound blocking rule for TCP port 23, verified its configuration, tested network connectivity, and removed the temporary rule after testing.

This practical exercise provided hands-on experience with firewall management and basic network security concepts.

---

**Project:** Cyber Security Internship – Task 4  
**Platform:** Windows 11  
**Tool:** Windows Defender Firewall  
**Language:** PowerShell
