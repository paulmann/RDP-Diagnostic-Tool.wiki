<!-- Last Updated: 2026-04-01 | Version: 1.0.0 -->
# 🏗️ Architecture

[[Home]] › Architecture

> **Architectural deep-dive** into the Remote Desktop Protocol (RDP) stack, component interactions, and the diagnostic tool's inspection methodology.

---

## 📋 Table of Contents

- [High-Level System Architecture](#-high-level-system-architecture)
- [Protocol Stack Layers](#-protocol-stack-layers)
- [Service Technical Stack](#-service-technical-stack)
  - [Kernel-Mode Components](#-kernel-mode-components)
  - [User-Mode Components](#-user-mode-components)
- [Client-Side Components](#-client-side-components)
- [Diagnostic Inspection Points](#-diagnostic-inspection-points)

---

## 🏗️ High-Level System Architecture

RDP is not a single protocol but a suite of protocols working in orchestration across kernel and user space.

```mermaid
graph TD
    subgraph Client ["Client Side"]
        MSTSC["mstsc.exe / RD Client"]
        CREDSSP_C["CredSSP v6 Provider"]
        VC_C["Virtual Channels"]
    end

    subgraph Network ["Network Layer"]
        TCP["TCP 3389"]
        UDP["UDP 3389 (EDT)"]
        TLS["TLS 1.2/1.3"]
    end

    subgraph Server ["RD Session Host (Server)"]
        TERMDD["termdd.sys (Kernel)"]
        TDTCP["tdtcp.sys (Kernel)"]
        TERMSVC["TermService (User)"]
        LSM["LSM / Winlogon"]
        WDDM["WDDM / Remote Display Driver"]
    end

    Client -- "RDP Encapsulation" --> Network
    Network -- "De-encapsulation" --> Server
    TERMDD -- "I/O Management" --> TERMSVC
    TERMSVC -- "Session Control" --> LSM
```

---

## 📚 Protocol Stack Layers

The RDP stack follows a multi-layer approach for data encapsulation and security.

| Layer | Component | Function |
|-------|-----------|----------|
| **Application** | `mstsc.exe` | UI rendering, user input capture |
| **Presentation** | Virtual Channels | Clipboard, Drive Redirection, Audio |
| **Session** | `TermService` | Connection brokering, session persistence |
| **Security** | TLS / CredSSP | Encryption, NLA authentication |
| **Transport** | TCP / UDP (EDT) | Reliable/Unreliable data delivery |
| **Network** | IP | Addressing and routing |

---

## 🛠️ Service Technical Stack

### 🧠 Kernel-Mode Components
These components operate at the highest privilege level to manage display drivers and network I/O.

- **`termdd.sys` (Terminal Server Device Driver)**: The primary RDP kernel driver. It manages the RDP stack and coordinates between the network and user-mode services.
- **`tdtcp.sys` (RDP Transport Driver)**: Handles the low-level TCP/IP framing for RDP traffic.
- **`RDPWD.sys` (Winstation Driver)**: Manages the keyboard and mouse input data for the session.

### 👤 User-Mode Components
Responsible for authentication, session management, and configuration.

- **`TermService` (Remote Desktop Services)**: The host process for the RDP service. It manages incoming connections and spawns session processes.
- **`lsm.exe` (Local Session Manager)**: Coordinates session creation, reconnection, and disconnection.
- **`rdpinput.exe`**: Manages modern touch and pen input for RDP sessions.

---

## 💻 Client-Side Components

On the client side, RDP is managed by the Remote Desktop Client (`mstsc.exe`) and associated DLLs.

1. **`mstsc.exe`**: The executable that provides the UI and initiates the connection.
2. **`mstscax.dll`**: The ActiveX control that contains the core RDP client logic.
3. **`mstls.dll`**: Handles TLS encryption for the RDP session.
4. **`a_rdp.dll`**: Manages the RDP-over-UDP (EDT) protocol.

---

## 🔍 Diagnostic Inspection Points

The RDP Diagnostic Tool hooks into specific points in the architecture to retrieve health data:

| Component | Inspection Method | Data Retrieved |
|-----------|-------------------|----------------|
| **Registry** | WMI / CIM | GPO settings, Security layers, Certificate thumbprints |
| **Network** | TCP/UDP Probes | Port availability (3389), Packet loss, Latency |
| **Kernel** | Driver Query | `termdd.sys` status, Filter driver interference |
| **Services** | SC Query | `TermService` status, dependent services health |
| **Security** | TLS Probe | Cipher suite support, Certificate validity |

---

**Navigation:** [[Home]] | [[Installation]] | [[Configuration]] | [[Usage]] | [[Troubleshooting]] →

---
*RDP Diagnostic Tool — Architectural Reference | [[Home]]*