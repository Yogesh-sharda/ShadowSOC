# 📝 Suricata Custom Rules Guide

How to write, test, and understand Suricata IDS detection rules — explained for beginners.

---

## What is a Suricata Rule?

A Suricata rule is a single line that tells the IDS:
- **What traffic to watch** (protocol, IP, port)
- **What pattern to look for** (content, method, flags)
- **What to do when it matches** (alert, drop, log)
- **What to call the alert** (msg)

---

## Rule Structure

```
ACTION  PROTOCOL  SRC_IP  SRC_PORT  DIRECTION  DST_IP  DST_PORT  (OPTIONS)
```

**Example:**
```
alert   tcp       any     any       ->         any     22        (msg:"SSH Detected"; sid:100001; rev:1;)
```

| Part | Meaning |
|---|---|
| `alert` | Generate an alert (log it) |
| `tcp` | TCP protocol |
| `any any` | Any source IP and port |
| `->` | Traffic direction (one-way) |
| `any 22` | Any destination IP, port 22 |
| `msg:` | Alert message shown in fast.log |
| `sid:` | Unique rule ID (must be unique) |
| `rev:` | Rule revision number |

---

## Actions

| Action | Meaning |
|---|---|
| `alert` | Log the packet and generate alert |
| `drop` | Block the packet (requires IPS mode) |
| `pass` | Whitelist — ignore matching packets |
| `log` | Log without alerting |

For IDS (detection only), always use `alert`.

---

## Protocols

| Protocol | Use For |
|---|---|
| `tcp` | SSH, HTTP, HTTPS, any TCP |
| `udp` | DNS, NTP |
| `icmp` | Ping, ICMP messages |
| `http` | HTTP specifically (needs app layer) |
| `dns` | DNS queries |
| `tls` | TLS/SSL connections |

---

## Direction Operators

| Operator | Meaning |
|---|---|
| `->` | Source to destination (one-way) |
| `<>` | Bidirectional |

---

## Common Options

### `content:` — Match specific string in payload

```
content:"POST"; http_method;
```

### `flow:` — Match traffic direction

```
flow:to_server,established;
```

| Value | Meaning |
|---|---|
| `to_server` | Client → Server direction |
| `to_client` | Server → Client direction |
| `established` | Only on established connections |

### `flags:` — TCP flag matching

```
flags:S;   # SYN only (new connection attempts)
flags:SA;  # SYN-ACK (connection established)
flags:R;   # RST (connection reset)
```

### `threshold:` — Rate-based detection

```
threshold: type threshold, track by_src, count 20, seconds 3;
```
Fires when 20+ packets from same source in 3 seconds.

### `dsize:` — Match by packet size

```
dsize:>5000;   # packets larger than 5000 bytes
```

---

## All Custom Rules Used in This Lab

```bash
# File: /etc/suricata/rules/local.rules

# ICMP detection (ping/host discovery)
alert icmp any any -> any any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)

# HTTP POST exfiltration
alert http any any -> any any (msg:"Possible Data Exfiltration"; flow:to_server,established; content:"POST"; http_method; sid:100001; rev:1;)

# SSH connection detection
alert tcp any any -> any 22 (msg:"SSH Connection Detected"; sid:1000005; rev:1;)

# Outbound SSH (SCP exfiltration)
alert tcp any any -> any 22 (msg:"SSH Exfiltration Attempt - Outbound"; flow:to_server; sid:100002; rev:1;)

# Nmap SYN port scan
alert tcp any any -> $HOME_NET any (msg:"Possible Nmap SYN Port Scan"; flags:S; threshold: type threshold, track by_src, count 20, seconds 3; sid:1000010; rev:1;)

# Large outbound data transfer
alert tcp any any -> !$HOME_NET any (msg:"Large Outbound Data Transfer Detected"; dsize:>5000; sid:1000020; rev:1;)
```

---

## How to Add / Edit Rules

```bash
sudo nano /etc/suricata/rules/local.rules
# Add your rule
# CTRL+O to save, CTRL+X to exit

sudo systemctl restart suricata
```

---

## How to Verify Rules Loaded

```bash
sudo journalctl -u suricata | grep "rules loaded"
# Example: "4 rule files processed. 6 rules successfully loaded"
```

---

## How to Test Each Rule

| Rule | Test Command |
|---|---|
| ICMP detection | `ping <UBUNTU-IP>` from Kali |
| HTTP POST | `curl -X POST -F "file=@company.txt" http://<KALI-IP>:8080` |
| SSH detection | `scp company.txt kali@<KALI-IP>:/home/kali/` |
| Port scan | `nmap -sV <UBUNTU-IP>` from Kali |

---

## Check Alerts

```bash
# Real-time
sudo tail -f /var/log/suricata/fast.log

# Full structured log (for Wazuh)
sudo tail -f /var/log/suricata/eve.json | python3 -m json.tool
```

---

## SID (Rule ID) Numbering Convention

| Range | Purpose |
|---|---|
| 1–999999 | Reserved for official Suricata rules |
| 1000000–1999999 | User-defined local rules (recommended) |
| 100001–199999 | Also commonly used for local rules |

Always use unique SIDs. Duplicate SIDs cause rules to fail silently.

---

## Rule Writing Checklist

Before saving any rule:
- [ ] Unique SID (not used by any other rule)
- [ ] `rev:1;` included
- [ ] Semicolons after every option
- [ ] No typos in `msg:` string
- [ ] Rule ends with `)` closing parenthesis
- [ ] Restarted Suricata after saving
- [ ] Tested with actual traffic
- [ ] Confirmed in `fast.log`
