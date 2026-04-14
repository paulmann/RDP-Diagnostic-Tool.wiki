# 🚀 Usage Guide

[[Home]] › Usage

> **Operational manual** for the RDP Diagnostic Tool. This page covers diagnostic modes, command-line syntax, practical examples, and reporting.

---

## 📋 Table of Contents

- [Diagnostic Modes](#-diagnostic-modes)
- [Basic Syntax](#-basic-syntax)
- [Practical Examples](#-practical-examples)
- [Remote Diagnostics](#-remote-diagnostics)
- [Interpreting Results](#-interpreting-results)
- [Reporting & Exporting](#-reporting--exporting)

---

## 🎯 Diagnostic Modes

| Mode | Duration | Scope | Best For |
|------|----------|-------|----------|
| `Quick` | ~30s | Core connectivity, basic auth, port 3389 | Instant health checks |
| `Full` | ~3-5m | Licensing, certificates, GPO, GPU, profile | Standard troubleshooting |
| `Deep` | ~15m+ | WPR traces, ETW events, memory, packet captures | Escalated root cause analysis |

---

## ⌨️ Basic Syntax

The primary entry point is the `RDP-Tool.ps1` script.

```powershell
# Set execution policy for the current session
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process

# Standard local check
.\RDP-Tool.ps1

# Target a specific server
.\RDP-Tool.ps1 -Target "RDSH01"

# Specify mode and output format
.\RDP-Tool.ps1 -Mode Full -OutputFormat HTML
```

---

## 💡 Practical Examples

### 1. Daily Health Check

Run a quick scan of your RDS farm and output to a central share.

```powershell
$targets = "rdsh01", "rdsh02", "rdsh03"
foreach ($server in $targets) {
    .\RDP-Tool.ps1 -Target $server -Mode Quick -OutputFormat JSON -ReportPath "\\srv01\reports\"
}
```

### 2. Investigating Performance Lag

Use `Deep` mode to capture performance data when users complain of slowness.

```powershell
.\RDP-Tool.ps1 -Target "rdsh-gpu-01" -Mode Deep -SkipModules "Licensing" -Verbose
```

### 3. Automated Remediation

Attempt to fix common issues (e.g., restarting services, fixing firewall rules) automatically.

```powershell
# Always use -WhatIf first to see what would happen
.\RDP-Tool.ps1 -Target "server01" -Remediate -WhatIf

# Apply fixes
.\RDP-Tool.ps1 -Target "server01" -Remediate
```

---

## 🌐 Remote Diagnostics

The tool leverages **WinRM (PowerShell Remoting)** for cross-server diagnostics.

### Prerequisites

- WinRM enabled on target (`Enable-PSRemoting`)
- Firewall port 5985/5986 open
- User has local administrative rights on target

### Using Alternate Credentials

```powershell
$cred = Get-Credential
.\RDP-Tool.ps1 -Target "remote-srv" -Credential $cred
```

### Troubleshooting Remote Connectivity

If remote diagnostics fail, the tool will automatically suggest running the following on the target:

```powershell
# Run locally on the target to fix remoting
Test-WSMan
winrm quickconfig
```

---

## 🔍 Interpreting Results

The tool uses a color-coded status system:

- 🟢 **PASS**: Component is healthy and following best practices.
- 🟡 **WARN**: Component is functional but suboptimal (e.g., self-signed cert, high latency).
- 🔴 **FAIL**: Critical issue detected (e.g., service stopped, port blocked).
- 🔵 **INFO**: General information (e.g., OS version, uptime).

### Exit Codes

| Code | Meaning |
|------|---------|
| `0` | All checks passed |
| `1` | One or more WARNINGS |
| `2` | One or more FAILURES |
| `3` | Script/Environment error |

---

## 📊 Reporting & Exporting

### HTML Reports

Provides a professional, interactive dashboard for stakeholders.

```powershell
.\RDP-Tool.ps1 -OutputFormat HTML -ReportPath "C:\Docs\Reports"
```

### JSON/CSV Data

Ideal for integration with SIEM (Splunk, Sentinel) or monitoring (Zabbix, PRTG).

```powershell
$data = .\RDP-Tool.ps1 -OutputFormat JSON
$data | ConvertFrom-Json | Select-Object -ExpandProperty Results
```

### Automatic Email Alerts

If configured in your [Configuration Profile](Configuration#📁-configuration-profiles), the tool can email reports on failure.

---

**Navigation:** [[Home]] | [[Installation]] | [[Configuration]] | [[Architecture]] →

---

*RDP Diagnostic Tool — User Guide | [[Home]]*