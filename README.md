# Cygnus - Enterprise-Security-Operation-Center
# 🛡️ Cygnus HealthSOC
### Enterprise Security Operation Center For Healthcare

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Wazuh%20SIEM-00D4FF?style=for-the-badge&logo=linux&logoColor=white"/>
  <img src="https://img.shields.io/badge/OS-Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white"/>
  <img src="https://img.shields.io/badge/Agents-Windows%2011-0078D4?style=for-the-badge&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/Status-Active-00C853?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Version-1.0-FF6B35?style=for-the-badge"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-Mapped-red?style=flat-square"/>
  <img src="https://img.shields.io/badge/HIPAA-Compliant-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/PCI%20DSS-Mapped-green?style=flat-square"/>
  <img src="https://img.shields.io/badge/GDPR-Mapped-purple?style=flat-square"/>
</p>

---

## 📌 What is Cygnus HealthSOC?

**Cygnus HealthSOC** is a fully functional, enterprise-grade **Security Information and Event Management (SIEM)** system built specifically for **healthcare environments**. It monitors endpoints 24/7, detects threats in real-time, and generates professional threat intelligence reports — designed to protect sensitive patient data and hospital infrastructure.

> *"Think of it as a smart security guard that never sleeps — watching every computer in the hospital and raising an alarm the moment something suspicious happens."*

---

## ⚡ Key Features

| Feature | Description | Status |
|---|---|---|
| 🖥️ Real-Time Monitoring | 24/7 endpoint surveillance across all agents | ✅ Active |
| 📁 File Integrity Monitoring | Instant alerts on file create/modify/delete | ✅ Active |
| 🔌 USB Device Detection | Catches removable device connections immediately | ✅ Active |
| 🔐 Login Failure Detection | Brute-force and unauthorized access detection | ✅ Active |
| 🦠 VirusTotal Integration | Auto malware scanning with 70+ AV engines | ✅ Active |
| 🔍 Vulnerability Assessment | Auto CVE detection on monitored endpoints | ✅ Active |
| 📋 Custom Detection Rules | MITRE ATT&CK mapped healthcare-specific rules | ✅ Active |
| 📊 Threat Hunting Reports | Professional branded PDF reports | ✅ Active |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  CYGNUS HealthSOC                        │
│                                                          │
│   ┌──────────────────────────────────────┐              │
│   │         Wazuh Manager (Server)        │              │
│   │         Kali Linux                    │              │
│   │         ┌─────────────────────┐       │              │
│   │         │  Custom Rules       │       │              │
│   │         │  local_rules.xml    │       │              │
│   │         └─────────────────────┘       │              │
│   └──────────┬───────────────┬────────────┘              │
│              │               │                           │
│   ┌──────────▼───┐   ┌───────▼──────────┐               │
│   │ DESKTOP-     │   │   NOMAN-PC       │               │
│   │ J47917R      │   │   Windows 11     │               │
│   │ Windows 11   │   │   Agent 003      │               │
│   │ Agent 002    │   └──────────────────┘               │
│   └──────────────┘                                       │
│                                                          │
│         ┌────────────────────────────┐                   │
│         │     Integrations           │                   │
│         │  🦠 VirusTotal API         │                   │
│         │  📧 Email Alerts           │                   │
│         └────────────────────────────┘                   │
└─────────────────────────────────────────────────────────┘
```

---

## 🔴 Custom Detection Rules

All custom rules are written in Wazuh XML format and stored in `local_rules.xml`. These rules are specifically designed for healthcare security scenarios and mapped to the **MITRE ATT&CK** framework.

| Rule ID | Name | Level | MITRE ATT&CK | Trigger |
|---|---|---|---|---|
| 100002 | Logon Failure | 🔴 12 (High) | T1531 | Windows Event 4625/529 |
| 100003 | File Added | 🟡 5 (Medium) | — | New file in monitored folder |
| 100004 | File Deleted | 🟠 7 (Med-High) | T1070.004, T1485 | File deletion detected |
| 100005 | File Modified | 🟠 7 (Med-High) | T1565.001 | File integrity changed |
| 100007 | USB Connected | 🔴 8 (High) | T1092 | Windows Event 6416 |

---

## 📁 Repository Structure

```
cygnus-healthsoc/
│
├── 📄 local_rules.xml       # Custom SIEM detection rules
├── 📄 agent.conf            # Windows agent configuration (FIM, logs)
├── 📄 ossec.conf            # Main Wazuh manager configuration
└── 📄 README.md             # This file
```

---

## 🖥️ Tech Stack

```
Server    →  Kali Linux (Wazuh Manager + Indexer + Dashboard)
Agents    →  Windows 11 Pro (x2 endpoints)
SIEM      →  Wazuh v4.14.5
Network   →  Tailscale VPN (cross-network agent connectivity)
Threat Intel → VirusTotal API
Framework →  MITRE ATT&CK
Compliance → HIPAA | PCI DSS | GDPR | NIST 800-53
```

---

## 📊 Live Stats (During Monitoring Period)

```
Total Alerts Generated    →  2,317+
High Severity Alerts      →  5
Authentication Failures   →  1
Authentication Success    →  4
VirusTotal Scans          →  80+
CVEs Detected             →  20+
Active Agents             →  2
Uptime                    →  24/7
```

---

## 🚀 Deployment Guide

### Prerequisites
- Kali Linux VM (minimum 4GB RAM, 20GB disk)
- Windows 11 machine(s) for agents
- Internet connection

### 1. Install Wazuh Server (Kali Linux)
```bash
curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh
sudo bash ./wazuh-install.sh -a -i
```

### 2. Access Dashboard
```
URL      : https://[KALI-IP]
Username : admin
Password : [generated during install]
```

### 3. Deploy Windows Agent
Run on Windows machine (PowerShell as Admin):
```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.5-1.msi `
  -OutFile wazuh-agent.msi
Start-Process msiexec -ArgumentList `
  '/i wazuh-agent.msi /q WAZUH_MANAGER="[KALI-IP]"' -Wait
NET START WazuhSvc
```

### 4. Apply Custom Rules
```bash
sudo cp local_rules.xml /var/ossec/etc/rules/local_rules.xml
sudo systemctl restart wazuh-manager
```

### 5. Apply Agent Config (FIM + Log Collection)
```bash
sudo cp agent.conf /var/ossec/etc/shared/default/agent.conf
sudo systemctl restart wazuh-manager
```

---

## 🏥 Why Healthcare?

Healthcare is one of the **most targeted sectors** for cyberattacks:
- 🏥 Patient data is highly valuable on the dark web
- 💊 Ransomware attacks on hospitals can cost lives
- 📋 HIPAA compliance requires security monitoring
- 🔌 Medical devices are often connected to hospital networks

Cygnus HealthSOC addresses all these concerns with real-time monitoring, instant alerting, and compliance-mapped detection rules.

---

## 👨‍💻 Author

**Arsalan**
📧 arsalan-cygnus@cygnussecurity.com
🏢 Cygnus Security

---

## 📜 License

```
© 2026 Cygnus Security. All Rights Reserved.
CONFIDENTIAL — For authorized use only.
Unauthorized reproduction or distribution is strictly prohibited.
```

---

<p align="center">
  <b>⭐ If you found this project useful, please star the repository! ⭐</b>
</p>
