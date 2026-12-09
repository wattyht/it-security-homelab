# Hybrid IT, SOC & Cybersecurity Portfolio

**Watson Michel** — IT Security A.S. Student (FSCJ, Class of 2027) | CompTIA Security+ (In Progress)  
📍 Jacksonville, FL (Open to Relocation) | [LinkedIn](https://www.linkedin.com/in/wattyht)

This repository documents my end-to-end enterprise homelab and security operations projects across **Systems Administration**, **SOC Monitoring**, and **Cybersecurity Hardening**.

---

## 📂 Repository Index

| Track | Project Folder | Core Technologies | Key Outcomes |
| :--- | :--- | :--- | :--- |
| **1. SysAdmin** | [`01-sysadmin-hybrid-infrastructure`](./01-sysadmin-hybrid-infrastructure) | Windows Server, Active Directory, Ubuntu Linux, VMware, Azure VPN | Built a hybrid on-prem/cloud network with AD domain services, DNS/DHCP, and site-to-site VPN routing. |
| **2. SOC** | [`02-soc-siem-monitoring`](./02-soc-siem-monitoring) | Wazuh / Splunk, Windows Event Logs, Linux Syslog, Wireshark | Configured centralized log forwarding, simulated brute-force/account attacks, and documented Tier 1 alert triage. |
| **3. Cyber** | [`03-cyber-hardening-forensics`](./03-cyber-hardening-forensics) | Group Policy (GPO), PowerShell, Bash, Digital Forensics Tools | Hardened Windows/Linux endpoints against common AD exploits and documented forensic artifact analysis. |

---

## 🏗️ Lab Architecture Overview
- **Hypervisor:** VMware Workstation / ESXi hosting isolated virtual networks and snapshot baselines
- **Identity & Endpoints:** Windows Server Domain Controller (AD DS, DNS, GPO), Windows 10/11 workstations, Ubuntu Linux servers
- **Cloud Integration:** Microsoft Azure Virtual Network connected via Site-to-Site IPSec VPN
- **Visibility & Defense:** Centralized SIEM agent forwarding, host-based firewalls, and packet capture analysis

---

## 🚀 How to Navigate Each Project
Click any folder link in the table above to view that project's dedicated `README.md`, including:
1. **Architecture & Setup** (how the environment was built)
2. **Configuration & Scripts** (sanitized PowerShell, Bash, or SIEM rules)
3. **Verification & Screenshots** (proof of working tunnels, alerts, and hardened settings)
