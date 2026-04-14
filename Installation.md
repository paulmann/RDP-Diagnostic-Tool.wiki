<!-- Last Updated: 2026-04-01 | Version: 1.0.0 -->

# Installation

[[Home]] › Installation

This page covers all methods to install and deploy the RDP Diagnostic Tool in enterprise environments, including online, offline, and GPO-based deployment.

---

## 📋 Prerequisites

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| PowerShell | 7.0 | 7.4+ |
| OS | Windows Server 2019 | Windows Server 2022/2025 |
| .NET Runtime | 6.0 | 8.0 |
| Privileges | Local Administrator | Domain Administrator |
| WinRM | Enabled | HTTPS listener configured |
| Execution Policy | RemoteSigned | RemoteSigned |

> [!NOTE]
> For diagnosing remote hosts, WinRM must be enabled on target machines. See [WinRM Configuration](#winrm-configuration) below.

---

## 📦 Installation Methods

### Method 1: Direct Download (Recommended)

```powershell
# Download the latest release
$url = "https://github.com/paulmann/RDP-Diagnostic-Tool/releases/latest/download/RDP-Tool.ps1"
Invoke-WebRequest -Uri $url -OutFile "$env:ProgramFiles\RDP-Diagnostic-Tool\RDP-Tool.ps1"

# Unblock downloaded file
Unblock-File -Path "$env:ProgramFiles\RDP-Diagnostic-Tool\RDP-Tool.ps1"
```

### Method 2: Git Clone

```powershell
git clone https://github.com/paulmann/RDP-Diagnostic-Tool.git
cd RDP-Diagnostic-Tool
```

### Method 3: Offline / Air-Gapped Environments

```powershell
# On internet-connected machine: package the tool
Save-Script -Name RDP-Tool -Path C:\Offline\RDPTool\

# Copy to target (USB, share, etc.), then install:
Copy-Item C:\Transfer\RDP-Tool.ps1 "$env:ProgramFiles\RDP-Diagnostic-Tool\"
```

---

## ⚙️ WinRM Configuration

```powershell
# Enable WinRM on target servers (run on each target)
Enable-PSRemoting -Force

# For HTTPS transport (recommended for production)
$cert = New-SelfSignedCertificate -DnsName $env:COMPUTERNAME -CertStoreLocation Cert:\LocalMachine\My
New-Item -Path WSMan:\localhost\Listener -Transport HTTPS -Address * -CertificateThumbprint $cert.Thumbprint -Force

# Open firewall for WinRM HTTPS
New-NetFirewallRule -DisplayName "WinRM HTTPS" -Direction Inbound -Protocol TCP -LocalPort 5986 -Action Allow
```

> [!TIP]
> In Active Directory environments, use Group Policy to enable WinRM across all Session Hosts simultaneously. See [[Configuration#gpo-deployment]].

---

## ✅ Verify Installation

```powershell
# Temporarily relax the execution policy for this session to allow any script to run,
# since the exact location of RDP-Tool.ps1 is not known in advance
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force

# Verify the script loads without errors
. "$env:ProgramFiles\RDP-Diagnostic-Tool\RDP-Tool.ps1"

# Run self-test
Invoke-RdpDiagnostic -Target localhost -Mode Quick -Verbose
```

Expected output:

```
[INFO] RDP Diagnostic Tool v1.0.0 initialized
[INFO] Target: localhost | Mode: Quick
[PASS] TermService: Running
[PASS] RDP Port 3389: Listening
[PASS] Firewall Rule: Enabled
[PASS] NLA: Configured
```

---

## 🔄 Updating

```powershell
# Check current version
Get-Content "$env:ProgramFiles\RDP-Diagnostic-Tool\RDP-Tool.ps1" | Select-String -Pattern "^#\sVersion:"

# Update to latest
Invoke-WebRequest -Uri "https://github.com/paulmann/RDP-Diagnostic-Tool/releases/latest/download/RDP-Tool.ps1" `
  -OutFile "$env:ProgramFiles\RDP-Diagnostic-Tool\RDP-Tool.ps1"
```


## ⚠️ PowerShell 7 Installation (Required)

> **RDP-Tool.ps1** uses Unicode emoji characters in function parameters.
> **Windows PowerShell 5.1** (`powershell.exe`) reads scripts using Windows-1252 (ANSI) encoding by default,
> which causes parse errors on lines containing emoji symbols.
>
> **PowerShell 7** (`pwsh.exe`) must be used to run this tool correctly.

> [!NOTE]
> PowerShell 7 installs **side-by-side** with Windows PowerShell 5.1 and does not replace it.
> Both versions coexist independently. Install path: `$Env:ProgramFiles\PowerShell\7`

---

### Method 1: WinGet — Recommended (Windows 11 / Windows Server 2025)

`winget` is built into Windows 11. Run from any terminal (cmd, PowerShell 5.1, or pwsh):

```powershell
# Search for the latest available version
winget search --id Microsoft.PowerShell

# Install the latest stable release
winget install --id Microsoft.PowerShell --source winget

# Verify installation
pwsh --version
```

> **Latest stable release:** 7.6.0 (March 2026) — [PowerShell Releases](https://github.com/PowerShell/PowerShell/releases/latest)
> **Previous LTS:** 7.4.x (support until November 2026)

To upgrade an existing installation:

```powershell
winget upgrade --id Microsoft.PowerShell
```

> [!NOTE]
> `winget` is not available on Windows Server 2022 or earlier.
> On Windows Server 2025 it requires **Desktop Experience** mode.
> If `winget` returns no results, repair it first (see Method 1a below).

#### Method 1a: Repair outdated WinGet

```powershell
# Run in Windows PowerShell 5.1 as Administrator
Install-Module -Name Microsoft.WinGet.Client -Force -AllowClobber
Repair-WinGetPackageManager -Force -Latest
```

---

### Method 2: MSI Installer (Windows 10 / Windows Server 2019+)

Download and run the MSI package from the official GitHub release page:

| Architecture | Download |
|---|---|
| x64 | [PowerShell-7.6.0-win-x64.msi](https://github.com/PowerShell/PowerShell/releases/download/v7.6.0/PowerShell-7.6.0-win-x64.msi) |
| ARM64 | [PowerShell-7.6.0-win-arm64.msi](https://github.com/PowerShell/PowerShell/releases/download/v7.6.0/PowerShell-7.6.0-win-arm64.msi) |

For always-current links: [https://github.com/PowerShell/PowerShell/releases/latest](https://github.com/PowerShell/PowerShell/releases/latest)

Silent install for enterprise / GPO deployment:

```powershell
msiexec.exe /package PowerShell-7.6.0-win-x64.msi /quiet `
    ADD_EXPLORER_CONTEXT_MENU_OPENPOWERSHELL=1 `
    ADD_FILE_CONTEXT_MENU_RUNPOWERSHELL=1 `
    ENABLE_PSREMOTING=1 `
    REGISTER_MANIFEST=1 `
    USE_MU=1 `
    ENABLE_MU=1 `
    ADD_PATH=1
```

---

### Method 3: One-liner (automatic download and install)

```powershell
# Run in Windows PowerShell 5.1 as Administrator
Invoke-Expression "& { $(Invoke-RestMethod https://aka.ms/install-powershell.ps1) } -UseMSI"
```

---

### Running RDP-Tool with PowerShell 7

After installing PowerShell 7, use `pwsh` instead of `powershell`:

```powershell
# Diagnostic only (read-only, no changes)
pwsh -ExecutionPolicy Bypass -File RDP-Tool.ps1 -DiagnoseOnly

# Enable RDP and fix issues
pwsh -ExecutionPolicy Bypass -File RDP-Tool.ps1 -EnableRDP

# Enable RDP with forced remediation
pwsh -ExecutionPolicy Bypass -File RDP-Tool.ps1 -EnableRDP -Force
```

> [!TIP]
> After installation, PowerShell 7 appears as **PowerShell 7** in the Windows Start Menu.
> You can also set it as the default profile in Windows Terminal.
> 
> **To set PowerShell 7 as default:**
> 
> ```mermaid
> graph LR
>     A[Open Windows Terminal] --> B[Press Ctrl+,]
>     B --> C[Go to Startup section]
>     C --> D[Set Default profile to PowerShell]
>     D --> E[Click Save]
>     E --> F[✓ PowerShell 7 is now default]
>     
>     style A fill:#0078d4,color:#fff
>     style F fill:#107c10,color:#fff
> ```
> 
> **Or use PowerShell 7 command:**
> 
> ```powershell
> $settingsPath = "$env:LOCALAPPDATA\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json"
> $settings = Get-Content $settingsPath | ConvertFrom-Json
> $ps7Profile = $settings.profiles.list | Where-Object { $_.name -eq "PowerShell" }
> $settings.defaultProfile = $ps7Profile.guid
> $settings | ConvertTo-Json -Depth 100 | Set-Content $settingsPath
> ```
---

---

**Next:** [[Configuration]] →
