# Attack 01 — Nmap Network Reconnaissance

**MITRE ATT&CK:** T1046 (Network Service Discovery) | T1018 (Remote System Discovery)
**Tool:** Nmap 7.99
**Performed from:** Kali Linux (192.168.122.67)
**Target:** Ubuntu Desktop (192.168.122.80)

---

## Objective

Simulate an attacker discovering active hosts and open services on the internal network
from a compromised workstation — the first step in any real-world attack chain.

---

## Commands Used

### Step 1 — Host Discovery (Ping Sweep)

```bash
ping 192.168.122.80
```

**Output (from lab):**
```
PING 192.168.122.80 (192.168.122.80) 56(84) bytes of data.
64 bytes from 192.168.122.80: icmp_seq=1 ttl=64 time=0.698 ms
64 bytes from 192.168.122.80: icmp_seq=2 ttl=64 time=0.575 ms
64 bytes from 192.168.122.80: icmp_seq=3 ttl=64 time=0.429 ms
64 bytes from 192.168.122.80: icmp_seq=4 ttl=64 time=0.362 ms
64 bytes from 192.168.122.80: icmp_seq=5 ttl=64 time=0.376 ms
5 packets transmitted, 5 received, 0% packet loss
```

**Suricata detection:** `ICMP Ping Detected` logged in fast.log immediately.

---

### Step 2 — Service Version Scan (No Ports Open — Initial)

```bash
nmap -sV 192.168.122.80
```

**Output (first scan — before SSH installed):**
```
All 1000 scanned ports on illuxion (192.168.122.80) are in ignored states.
Not shown: 1000 closed tcp ports (reset)
MAC Address: 52:54:00:59:DF:9E (QEMU virtual NIC)
```

---

### Step 3 — Service Version Scan (After SSH Installed)

```bash
nmap -sV 192.168.122.80
```

**Output (from lab — actual screenshot):**
```
Starting Nmap 7.99 at 2026-05-12 23:29 +0530
Nmap scan report for illuxion (192.168.122.80)
Host is up (0.00017s latency)
Not shown: 999 closed tcp ports (reset)

PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)

MAC Address: 52:54:00:59:DF:9E (QEMU virtual NIC)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Nmap done: 1 IP address (1 host up) scanned in 0.22 seconds
```

**Key intelligence gathered:**
- SSH is open on port 22
- Service version: OpenSSH 8.9p1
- OS: Ubuntu Linux
- MAC vendor: QEMU (virtual machine)

---

## Wireshark Evidence

**Filter:** `tcp.flags.syn==1`

**Result:** 1022 packets displayed out of 2514 total
- All SYN packets from 192.168.122.67 (Kali) to 192.168.122.80 (Ubuntu)
- Destination ports span the entire scanned range
- Classic port sweep signature visible in packet timeline

**Key captured frames:**
```
104 → 192.168.122.67 → 192.168.122.80  TCP  SYN → port 554
106 → 192.168.122.67 → 192.168.122.80  TCP  SYN → port 21
108 → 192.168.122.67 → 192.168.122.80  TCP  SYN → port 8080
110 → 192.168.122.67 → 192.168.122.80  TCP  SYN → port 111
112 → 192.168.122.67 → 192.168.122.80  TCP  SYN → port 1723
116 → 192.168.122.67 → 192.168.122.80  TCP  SYN → port 80
```

---

## Suricata Detection

The custom port scan rule (if threshold is set) fires when 20+ SYN packets arrive from
the same source within 3 seconds. Nmap completes 1000-port scans in ~0.22 seconds,
easily triggering the threshold.

Verify in fast.log:
```bash
sudo tail -f /var/log/suricata/fast.log
```

---

## Defensive Notes

| Control | Effect |
|---|---|
| Host-based firewall (ufw) | Block all ports except needed ones |
| Network segmentation | Limit attacker's reach to only the compromised subnet |
| IDS threshold rules | Detect port sweeps via SYN packet rate |
| Port knocking | Hide SSH behind a secret port sequence |
| Fail2ban | Auto-block IPs that trigger scan patterns |
