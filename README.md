# 🕵️ ShadowSOC — Sensitive Data Leakage Investigation & Threat Detection Lab

> A complete SOC-style cybersecurity lab simulating insider threats, lateral movement,
> and sensitive data exfiltration — with real-time detection using Wazuh SIEM, Suricata IDS,
> and Wireshark packet analysis.

---

## 📌 Project Overview

Built during **Semester 6 — B.Tech (Hons.) in Cybersecurity and Blockchain.**

The scenario: *An attacker has gained access to one internal workstation. Enumerate the internal
network, exfiltrate sensitive company data through multiple channels, and demonstrate how every
step leaves a detectable trace in a properly monitored environment.*

This lab covers:
- Network reconnaissance from a compromised Kali Linux attacker
- SSH/SCP-based file exfiltration (data theft simulation)
- HTTP POST-based exfiltration via Python web server
- Full packet capture and PCAP forensic analysis in Wireshark
- Real-time IDS alerting via Suricata custom rules
- SIEM monitoring and MITRE ATT&CK correlation via Wazuh
- Detection of privilege escalation, sudo abuse, and session activity

> ⚠️ **Disclaimer:** All simulations were performed exclusively inside a private, isolated
> virtual lab environment for educational and defensive cybersecurity research only.
> Never perform these techniques against systems you do not own or have explicit authorization to test.

---

## 🏗️ Lab Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         HOST MACHINE                                │
│                    Fedora Linux (QEMU/KVM)                          │
│                                                                     │
│  ┌──────────────────────────────────┐   ┌──────────────────────┐   │
│  │        Ubuntu Desktop            │   │     Kali Linux       │   │
│  │   (Victim + Detection Node)      │   │     (Attacker)       │   │
│  │                                  │   │                      │   │
│  │  • Wazuh Agent v4.7.5            │   │  • Nmap              │   │
│  │  • Suricata IDS                  │   │  • SCP               │   │
│  │  • Wireshark / tcpdump           │   │  • Python HTTP Server│   │
│  │  • sensitive_data/ (fake files)  │   │  • curl              │   │
│  │  • SSH Server (OpenSSH 8.9p1)    │   │                      │   │
│  │  IP: [REDACTED].80               │   │  IP: [REDACTED].67   │   │
│  └──────────────────────────────────┘   └──────────────────────┘   │
│                      │                                              │
│          virbr0 NAT Network (192.168.122.0/24)                      │
└─────────────────────────────────────────────────────────────────────┘
                        │
              Internet (AWS EC2)
                        │
                        ▼
           ┌────────────────────────────┐
           │       AWS EC2 Ubuntu       │
           │       Wazuh v4.7.5         │
           │  Manager + Dashboard       │
           │       + Indexer            │
           └────────────────────────────┘
```

See full topology → [`architecture/lab-topology.md`](architecture/lab-topology.md)

---

## 🖥️ Virtual Machines

| Machine | Role | OS | RAM | Storage |
|---|---|---|---|---|
| Ubuntu Desktop | Victim Endpoint + Detection Node | Ubuntu 22.04 | 6 GB | 50 GB |
| Kali Linux | Attacker Machine | Kali Linux 2024 | 3 GB | 30 GB |
| AWS EC2 | Wazuh SIEM Server | Ubuntu 22.04 | 4 GB | 50 GB |

---

## 🛠️ Technologies Used

| Category | Tools |
|---|---|
| Virtualization | QEMU/KVM, Virtual Machine Manager (Fedora) |
| SIEM | Wazuh v4.7.5 (Manager + Dashboard + Indexer) |
| IDS | Suricata with custom detection rules |
| Packet Analysis | Wireshark, tcpdump |
| Attack Tools | Nmap, SCP, curl, Python HTTP Server |
| Endpoint | OpenSSH Server, Ubuntu Desktop |
| Cloud | AWS EC2 (Ubuntu 22.04) |
| Framework | MITRE ATT&CK |

---

## 📋 Project Phases

| Phase | Description | Status |
|---|---|---|
| 1 | VM Setup + Network Configuration | ✅ Complete |
| 2 | Wazuh Agent on Ubuntu Desktop | ✅ Complete |
| 3 | Suricata IDS Installation + Custom Rules | ✅ Complete |
| 4 | Sensitive File Creation (Fake Company Data) | ✅ Complete |
| 5 | Nmap Reconnaissance from Kali | ✅ Complete |
| 6 | SSH/SCP Data Exfiltration Simulation | ✅ Complete |
| 7 | HTTP POST Exfiltration via Python Server | ✅ Complete |
| 8 | Packet Capture (tcpdump) + PCAP Analysis (Wireshark) | ✅ Complete |
| 9 | Suricata Alert Detection (fast.log) | ✅ Complete |
| 10 | Wazuh SIEM Dashboard Analysis | ✅ Complete |

---

## 🎯 Detection Summary

| Attack | Tool Used | Detection Method | Suricata Alert | MITRE Technique |
|---|---|---|---|---|
| Network reconnaissance | Nmap `-sV` | Wireshark TCP SYN sweep | — | T1046 |
| SSH/SCP file exfiltration | scp | Suricata fast.log + Wireshark SSH filter | SSH Connection Detected | T1048, T1041 |
| HTTP POST exfiltration | curl + Python server | Wireshark HTTP filter + Suricata | Possible Data Exfiltration | T1048.002 |
| ICMP scanning | ping | Suricata fast.log | ICMP Ping Detected | T1018 |
| Privilege escalation (sudo) | sudo | Wazuh Event 5402 | — | T1548.003 |
| Session authentication | SSH login | Wazuh Event 5501/5502 | — | T1078 |
| Defense evasion | Agent restart | Wazuh Event T1562.001 | — | T1562.001 |

---

## 📊 Wazuh Dashboard Results (Live Data)

From the live lab session — Ubuntu-Agent (004):

| Metric | Value | Meaning |
|---|---|---|
| Total Events | 403 | Agent actively shipping Ubuntu system logs |
| Level 12+ Critical Alerts | 0 (baseline) | Clean before attack simulation |
| Authentication Failures | 1 | SSH failed login captured |
| Authentication Successes | 21 | SSH logins, sudo sessions, PAM events |

**MITRE ATT&CK Techniques Auto-Detected:**
- `T1078` — Valid Accounts (PAM login sessions)
- `T1548.003` — Sudo to ROOT execution
- `T1562.001` — Defense Evasion (Wazuh agent stopped/started)

---

## 📂 Repository Structure

```
shadowsoc/
│
├── README.md                              ← You are here
├── LICENSE                                ← MIT License + disclaimer
├── .gitignore                             ← Prevents sensitive files from uploading
│
├── screenshots/
│   └── README.md                          ← Screenshot index (16 entries, all mapped)
│
├── architecture/
│   └── lab-topology.md                    ← Full network diagram, IP table, attack flow
│
├── configs/
│   ├── suricata-local.rules               ← All 6 custom Suricata IDS rules
│   └── wazuh-ossec-ubuntu.conf            ← Sanitized Wazuh agent config (IPs redacted)
│
├── reports/
│   └── ShadowSOC-Report.md                ← Full formal project report
│
├── attack-simulations/
│   ├── 01-nmap-reconnaissance.md          ← Nmap scanning + Wireshark SYN evidence
│   ├── 02-scp-exfiltration.md             ← SSH/SCP file exfiltration + Suricata detection
│   ├── 03-http-post-exfiltration.md       ← HTTP POST + curl + Python server
│   └── 04-pcap-analysis.md               ← Wireshark forensic analysis (all 4 filters)
│
└── docs/
    ├── setup-guide.md                     ← Full beginner setup (13 phases)
    ├── troubleshooting.md                 ← All 6 real errors faced & fixed
    ├── suricata-rules-guide.md            ← How to write custom IDS rules (beginner)
    ├── MITRE-mapping.md                   ← Full MITRE ATT&CK mapping table + heatmap
    └── resume-entries.md                  ← Copy-paste CV entries for both projects
```

---

## 🚧 Problems Faced & Solutions

| Problem | Root Cause | Fix |
|---|---|---|
| `rpm: command not found` | Downloaded RPM agent on Ubuntu (DEB system) | Downloaded correct `.deb` package instead |
| `curl: (26) Failed to open/read` | Wrong working directory for `file=@company.txt` | `cd ~/sensitive_data` before running curl |
| `ssh: Connection refused` | SSH server not installed on Kali | `sudo apt install openssh-server -y` on Kali |
| Wireshark shows no interfaces | Not rebooted after adding user to wireshark group | Rebooted, then interfaces appeared |
| HTTP POST returns 501 error | Python's `http.server` doesn't handle POST | Expected — the traffic still fires and Suricata detects it |

Full troubleshooting log → [`docs/troubleshooting.md`](docs/troubleshooting.md)

---

## 🔮 Future Improvements

- [ ] DNS tunneling simulation with `dnscat2` or `iodine`
- [ ] Beaconing traffic detection (C2 simulation)
- [ ] Zeek integration for richer network telemetry
- [ ] IOC extraction from PCAP files
- [ ] Sigma rules for custom detections
- [ ] MITRE ATT&CK Navigator heatmap
- [ ] AI-based anomaly detection (scikit-learn baseline)
- [ ] SOAR playbook for automated response
- [ ] Threat intelligence API integration

---

## 🎓 Skills Demonstrated

`SIEM Engineering` `IDS/IPS (Suricata)` `Packet Analysis (Wireshark)` `Threat Detection`
`Network Forensics` `Data Exfiltration Detection` `MITRE ATT&CK` `Linux Administration`
`Cloud Deployment (AWS)` `SSH Security` `Incident Response` `Log Analysis`
`Custom Rule Writing` `SOC Operations` `Kali Linux` `tcpdump`

---

## 📰 Full Write-Up

Read the complete Medium article:
[I Built a Lab to Catch Myself Hacking — Here’s What the Data Looked Like](https://medium.com/@yogesh.sharda2004/i-built-a-lab-to-catch-myself-hacking-heres-what-the-data-looked-like-4a82a690351a)

---

## 👤 Author

**Yogesh Sharda** — B.Tech (Hons.) in Cybersecurity and Blockchain

> *"Attacks are just logs. The question is always whether someone is watching."*

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
