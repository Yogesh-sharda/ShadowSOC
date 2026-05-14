# 🗺️ Lab Topology & Network Architecture

## Network Overview

Two virtual machines run on a Fedora Linux host via QEMU/KVM using the default virbr0 NAT network.
Wazuh SIEM runs separately on AWS EC2 — isolated from the machines it monitors.

---

## IP Address Table

| Machine | Role | IP Address | Network |
|---|---|---|---|
| Fedora Host | Hypervisor | Physical Wi-Fi IP (redacted) | Physical |
| Ubuntu Desktop | Victim + Detection Node | 192.168.122.80 | virbr0 (NAT) |
| Kali Linux | Attacker | 192.168.122.67 | virbr0 (NAT) |
| KVM Gateway | virbr0 Gateway | 192.168.122.1 | virbr0 (NAT) |
| AWS EC2 Ubuntu | Wazuh SIEM | Public IP (redacted) | Internet |

---

## Full Network Diagram

```
FEDORA HOST (Physical Machine)
└── QEMU/KVM Hypervisor
    └── virbr0 NAT Bridge (192.168.122.0/24)
        │
        ├── Ubuntu Desktop [192.168.122.80]  ← VICTIM + DETECTION NODE
        │     ├── OpenSSH Server (port 22)
        │     ├── Wazuh Agent v4.7.5 → AWS
        │     ├── Suricata IDS
        │     │     └── Custom rules: local.rules
        │     ├── tcpdump → exfiltration.pcap
        │     ├── Wireshark (PCAP analysis)
        │     └── ~/sensitive_data/
        │             ├── company.txt
        │             ├── salaries.txt
        │             └── customers.txt
        │
        └── Kali Linux [192.168.122.67]       ← ATTACKER
              ├── Nmap (reconnaissance)
              ├── SCP (file exfiltration)
              ├── Python HTTP Server (port 8080)
              └── curl (HTTP POST exfiltration)

                          │
                virbr0 → Internet
                          │
                          ▼
                AWS EC2 — Ubuntu 22.04
                ┌──────────────────────────┐
                │     Wazuh v4.7.5         │
                │   ─────────────────      │
                │   Wazuh Manager          │ ← receives logs from Ubuntu agent
                │   Wazuh Indexer          │ ← stores and indexes events
                │   Wazuh Dashboard        │ ← web UI / SIEM console
                └──────────────────────────┘
```

---

## Attack Flow Diagram

```
ATTACKER (Kali)                    VICTIM (Ubuntu)              SIEM (AWS Wazuh)
      │                                  │                             │
      │  1. ping 192.168.122.80          │                             │
      │─────────────────────────────────►│ ICMP detected               │
      │                                  │──────────────────────────── ►│ ICMP Ping Detected
      │                                  │                             │
      │  2. nmap -sV 192.168.122.80      │                             │
      │─────────────────────────────────►│ TCP SYN sweep               │
      │                                  │──────────────────────────── ►│ Port scan logged
      │                                  │                             │
      │  3. SCP company.txt              │                             │
      │◄─────────────────────────────────│ SSH session opened          │
      │  (Ubuntu exfiltrates to Kali)    │──────────────────────────── ►│ SSH Connection Detected
      │                                  │                             │ T1078 logged
      │                                  │                             │
      │  4. Python HTTP Server :8080     │                             │
      │─────────────────────────────────►│ HTTP POST received          │
      │  (Ubuntu POSTs company.txt)      │──────────────────────────── ►│ Possible Data Exfiltration
      │                                  │                             │ (Suricata rule fired)
      │                                  │                             │
                                Suricata fast.log                 Wazuh Dashboard
                                captures everything               403+ events
```

---

## Port Requirements (AWS Security Group)

| Port | Protocol | Purpose |
|---|---|---|
| 443 | TCP | Wazuh Dashboard (HTTPS) |
| 1514 | TCP/UDP | Agent log forwarding |
| 1515 | TCP | Agent registration |
| 22 | TCP | SSH access to EC2 |

---

## Suricata Monitoring Interface

Suricata monitors: `any` (all network interfaces on Ubuntu)

Log files:
- `/var/log/suricata/fast.log` — quick human-readable alert log
- `/var/log/suricata/eve.json` — full structured JSON event log (fed to Wazuh)

---

## Design Decisions

**Why Ubuntu Desktop as both victim and detection node?**
Running Suricata on the same machine as the victim is intentional for a student lab.
In production, Suricata runs on a dedicated sensor or inline. For this lab,
Ubuntu generates the traffic AND detects it, which demonstrates how endpoint-based
IDS works and makes it easier to capture and analyze evidence on one machine.

**Why AWS EC2 for Wazuh?**
Keeps the monitoring plane separate from monitored machines.
Also reduces host RAM pressure — Wazuh's indexer needs 4+ GB on its own.

**Why Python's http.server for HTTP exfiltration?**
It returns HTTP 501 on POST requests (Python's simple server doesn't handle POST).
This is intentional — the important thing is that the HTTP POST traffic is generated,
captured in PCAP, and detected by Suricata. The 501 response is expected and documented.
