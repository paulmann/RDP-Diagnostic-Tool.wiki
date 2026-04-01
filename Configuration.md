<!-- Last Updated: 2026-04-01 | Version: 1.0.0 -->
# ⚙️ Configuration

[[Home]] › Configuration

> **Enterprise configuration reference** for the RDP Diagnostic Tool — parameters, profiles, GPO deployment, and secure credential management.

---

## 📋 Table of Contents

- [Parameters Reference](#-parameters-reference)
- [Configuration Profiles](#-configuration-profiles)
- [GPO Deployment](#-gpo-deployment)
- [Credential Management](#-credential-management)
- [Environment Variables](#-environment-variables)
- [Module-Level Configuration](#-module-level-configuration)

---

## 🔧 Parameters Reference

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `-Target` | `string` | `localhost` | Target hostname or IP address |
| `-Mode` | `string` | `Full` | Diagnostic mode: `Quick`, `Full`, `Deep` |
| `-OutputFormat` | `string` | `Console` | Output format: `Console`, `JSON`, `HTML`, `CSV` |
| `-ReportPath` | `string` | `$PWD` | Directory path for generated report files |
| `-Credential` | `PSCredential` | *(current user)* | Alternate credentials for remote targets |
| `-Remediate` | `switch` | `$false` | Enable automatic remediation (use with caution) |
| `-SkipModules` | `string[]` | `@()` | Modules to skip: `GPU`, `Licensing`, `Audio`, etc. |
| `-Timeout` | `int` | `30` | Per-check timeout in seconds |
| `-Verbose` | `switch` | `$false` | Enable verbose diagnostic output |
| `-WhatIf` | `switch` | `$false` | Preview remediation actions without applying |

### Diagnostic Modes Explained

| Mode | Duration | Scope | Use Case |
|------|----------|-------|----------|
| `Quick` | ~30s | Connectivity + service status | First-pass triage |
| `Full` | ~3 min | All modules, standard depth | Daily operations |
| `Deep` | ~10 min | All modules + packet capture + ETW | Root cause analysis |

---

## 📁 Configuration Profiles

Create a JSON profile to standardize settings across your environment:

```json
{
  "ProfileName": "Enterprise-Standard",
  "DefaultMode": "Full",
  "OutputFormat": "HTML",
  "ReportPath": "\\\\fileserver\\rdp-reports\\",
  "Timeout": 45,
  "SkipModules": ["GPU"],
  "AlertThresholds": {
    "MaxSessionLatencyMs": 150,
    "MaxCPUPercent": 85,
    "MaxMemoryPercent": 90,
    "MaxDiskQueueLength": 2
  },
  "Notifications": {
    "EmailOnCritical": true,
    "SMTPServer": "smtp.domain.corp",
    "AlertRecipient": "rdp-alerts@domain.corp"
  }
}
```

Load the profile:

```powershell
# Load from local path
Invoke-RdpDiagnostic -Target "rdsh01" -Profile "C:\RDPTool\enterprise-standard.json"

# Load from UNC share
Invoke-RdpDiagnostic -Target "rdsh01" -Profile "\\\\fileserver\\configs\\standard.json"

# Override profile parameter at runtime
Invoke-RdpDiagnostic -Target "rdsh01" -Profile "C:\RDPTool\standard.json" -Mode Deep
```

### Profile Locations (Search Order)

1. Path specified via `-Profile` parameter
2. `$env:RDP_DIAG_PROFILE` environment variable
3. `%APPDATA%\RDP-Diagnostic-Tool\default.json`
4. `%ProgramFiles%\RDP-Diagnostic-Tool\default.json`

---

## 🏢 GPO Deployment

### Step-by-Step GPO Setup

**1. Create the GPO**

```powershell
# Create and link GPO to RDS OU
New-GPO -Name "RDP-Diagnostic-Tool-Deploy" | 
    New-GPLink -Target "OU=RDS-SessionHosts,DC=domain,DC=corp"
```

**2. Configure Startup Script Deployment**

Under **Computer Configuration → Windows Settings → Scripts (Startup)**:

```powershell
# startup-deploy.ps1
$dest = "$env:ProgramFiles\RDP-Diagnostic-Tool"
if (-not (Test-Path $dest)) {
    New-Item -ItemType Directory -Path $dest | Out-Null
}

$source = "\\\\domain.corp\\SYSVOL\\domain.corp\\scripts\\RDP-Tool"
Copy-Item "$source\\*" $dest -Force -Recurse

# Set config from GPO preference
$configPath = "$dest\\default.json"
if (-not (Test-Path $configPath)) {
    Copy-Item "$source\\enterprise-standard.json" $configPath
}

Write-EventLog -LogName Application -Source "RDP-Diag-Deploy" \
    -EventId 1000 -Message "RDP Diagnostic Tool deployed successfully"
```

**3. Set PowerShell Execution Policy via GPO**

- Path: `Computer Configuration → Administrative Templates → Windows Components → Windows PowerShell`
- Setting: `Turn on Script Execution` → `Allow only signed scripts` *(recommended)* or `RemoteSigned`

**4. Configure Scheduled Diagnostic Task**

```powershell
# scheduledtask-deploy.ps1 — deploy via GPO preference
$action = New-ScheduledTaskAction \
    -Execute "powershell.exe" \
    -Argument '-NonInteractive -File "C:\Program Files\RDP-Diagnostic-Tool\Invoke-RdpDiagnostic.ps1" -Mode Quick -OutputFormat JSON'

$trigger = New-ScheduledTaskTrigger -Daily -At "06:00AM"
$principal = New-ScheduledTaskPrincipal -UserId "SYSTEM" -RunLevel Highest

Register-ScheduledTask -TaskName "RDP-Daily-Diagnostic" \
    -Action $action -Trigger $trigger -Principal $principal -Force
```

### GPO Architecture

```
Domain Root
└── OU: RDS-SessionHosts
    ├── GPO: RDP-Diagnostic-Tool-Deploy
    │   ├── Computer Config → Scripts (Startup)
    │   │   └── startup-deploy.ps1
    │   ├── Computer Config → PowerShell Execution Policy
    │   └── Computer Config → Scheduled Tasks
    │       └── RDP-Daily-Diagnostic
    └── RDS Session Host Servers
```

---

## 🔐 Credential Management

> [!WARNING]
> Never store plaintext credentials in scripts or configuration files. Use Windows Credential Manager or an enterprise secrets vault.

### Secure Credential Storage

```powershell
# Store credentials securely (interactive)
$cred = Get-Credential -Message "Enter RDP Diagnostic credentials"
$cred | Export-Clixml -Path "$env:APPDATA\rdp-diag-cred.xml"

# Load stored credentials
$cred = Import-Clixml -Path "$env:APPDATA\rdp-diag-cred.xml"
Invoke-RdpDiagnostic -Target "server01" -Credential $cred
```

### Windows Credential Manager Integration

```powershell
# Store in Windows Credential Manager
cmdkey /add:rdp-diag-target /user:domain\svcaccount /pass

# Retrieve in PowerShell
$credObj = Get-StoredCredential -Target "rdp-diag-target"  # Requires CredentialManager module
Invoke-RdpDiagnostic -Target "rdsh01" -Credential $credObj
```

### Azure AD / Entra ID Environments

> [!TIP]
> In Azure AD / Entra ID environments, use Managed Identities for credential-free remote execution. Configure the tool's service account with the minimum required RBAC roles.

```powershell
# Authenticate with Managed Identity (Azure Arc-enabled servers)
Connect-AzAccount -Identity
$token = Get-AzAccessToken -ResourceUrl "https://management.azure.com"
Invoke-RdpDiagnostic -Target "arc-server01" -AuthToken $token.Token
```

### Required Permissions Matrix

| Permission | Local Admin | Domain Admin | Read-Only |
|-----------|-------------|--------------|----------|
| Quick Mode | ✅ | ✅ | ✅ |
| Full Mode | ✅ | ✅ | ⚠️ Limited |
| Deep Mode | ✅ | ✅ | ❌ |
| Remediate | ✅ | ✅ | ❌ |
| Remote Target | ✅* | ✅ | ❌ |

*\*Requires WinRM access and firewall rules on target*

---

## 🌐 Environment Variables

| Variable | Description | Example |
|----------|-------------|----------|
| `RDP_DIAG_PROFILE` | Default profile path | `C:\RDPTool\prod.json` |
| `RDP_DIAG_REPORT_PATH` | Default report output directory | `\\\\srv\\reports` |
| `RDP_DIAG_LOG_LEVEL` | Logging verbosity: `Error`, `Warn`, `Info`, `Debug` | `Info` |
| `RDP_DIAG_SMTP_SERVER` | SMTP server for alert emails | `smtp.corp.com` |
| `RDP_DIAG_NO_TELEMETRY` | Disable telemetry collection | `1` |

```powershell
# Set environment variables via GPO or script
[System.Environment]::SetEnvironmentVariable(
    "RDP_DIAG_PROFILE",
    "C:\RDPTool\enterprise-standard.json",
    "Machine"
)
```

---

## 🧩 Module-Level Configuration

Configure individual diagnostic modules for fine-grained control:

```json
{
  "Modules": {
    "Network": {
      "Enabled": true,
      "LatencyThresholdMs": 100,
      "PacketLossThresholdPct": 0.5
    },
    "GPU": {
      "Enabled": true,
      "CheckRemoteFX": true,
      "CheckvGPU": true
    },
    "Licensing": {
      "Enabled": true,
      "LicenseServer": "lic01.domain.corp"
    },
    "Authentication": {
      "Enabled": true,
      "CheckNLA": true,
      "CheckCredSSP": true,
      "CheckKerberos": true
    }
  }
}
```

---

**Navigation:** [[Home]] | [[Installation]] | [[Usage]] →

---
*RDP Diagnostic Tool — Enterprise Configuration Reference | [[Home]]*