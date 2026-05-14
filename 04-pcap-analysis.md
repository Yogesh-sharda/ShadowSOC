# Attack 04 — PCAP Forensic Analysis

**Tool:** Wireshark, tcpdump
**File:** `exfiltration.pcap`
**Total Packets Captured:** 2514
**Lab Date:** 12 May 2026

---

## Objective

Capture all network traffic during the attack simulation and perform forensic analysis
to reconstruct the complete attack timeline — the way a real SOC analyst would investigate
a suspected data breach.

---

## Step 1 — Start Packet Capture

On Ubuntu Desktop (victim machine), before running any attacks:

```bash
sudo tcpdump -i any -w exfiltration.pcap
```

Leave this running. It captures everything on all network interfaces.

**Stop capture after all attacks are complete:**
```bash
# Press CTRL + C
```

---

## Step 2 — Open in Wireshark

```bash
wireshark exfiltration.pcap
```

Or open via GUI: File → Open → select `exfiltration.pcap`

**Summary:**
```
Total packets: 2514
Capture duration: ~10 minutes (full attack session)
```

---

## Step 3 — Forensic Filters & Findings

### Filter 1: TCP SYN Packets (Nmap Port Scan)

```
tcp.flags.syn==1
```

**Result:** 1022 packets (40.7% of capture)

**Interpretation:**
- 1022 SYN packets from 192.168.122.67 (Kali) to 192.168.122.80 (Ubuntu)
- Spans destination ports from ~21 to ~8080 and beyond
- All within 0.22 seconds — classic Nmap stealth scan signature
- Destination port 8080 appears in frame 108 → confirms attacker probed the HTTP port

**Captured evidence:**
```
Frame 104: 192.168.122.67:63335 → 192.168.122.80:554   TCP SYN
Frame 106: 192.168.122.67:63335 → 192.168.122.80:21    TCP SYN
Frame 108: 192.168.122.67:63335 → 192.168.122.80:8080  TCP SYN
Frame 110: 192.168.122.67:63335 → 192.168.122.80:111   TCP SYN
Frame 116: 192.168.122.67:63335 → 192.168.122.80:80    TCP SYN
```

---

### Filter 2: SSH Traffic (SCP File Exfiltration)

```
ssh
```

**Result:** 28 packets (1.1% of capture)

**Interpretation:**
- Full SSHv2 handshake captured between Ubuntu and Kali
- Key exchange visible in plaintext before encryption begins
- Server version banner visible: `OpenSSH_8.9p1 Ubuntu-3ubuntu0.15`
- After `New Keys` packet, all subsequent packets are encrypted (expected)
- File content is NOT visible — but connection metadata is fully forensically valuable

**Captured evidence:**
```
Frame 2108: 192.168.122.80:22 → 192.168.122.67   SSH Server: Protocol (SSH-2.0)
Frame 2140: 192.168.122.80    → 192.168.122.67   SSHv2 Client: Protocol
Frame 2145: 192.168.122.80    → 192.168.122.67   SSHv2 Client: Key Exchange Init
Frame 2148: 192.168.122.67    → 192.168.122.80   SSHv2 Server: Key Exchange Init
Frame 2149: 192.168.122.80    → 192.168.122.67   SSHv2 Client: Elliptic Curve DH
Frame 2150: 192.168.122.67    → 192.168.122.80   SSHv2 Server: Elliptic Curve DH
Frame 2151: 192.168.122.80    → 192.168.122.67   SSHv2 Client: New Keys
Frame 2153+: Encrypted packets begin
```

---

### Filter 3: HTTP Traffic (HTTP POST Exfiltration)

```
http
```

**Result:** 7 packets (0.3% of capture)

**Interpretation:**
- HTTP POST from 192.168.122.80 to 192.168.122.67:8080
- POST content partially visible in plaintext (not encrypted)
- `Content-Disposition: form-data` header visible
- Server response: `HTTP/1.0 501 Unsupported method`
- Total transfer: 287 bytes for the POST request

**Captured evidence:**
```
Frame 2280: 192.168.122.80 → 192.168.122.67:8080
  Protocol: HTTP
  Info: POST / HTTP/1.1 (text/plain)
  Length: 287 bytes
  [TCP segment: Src Port 54096, Dst Port 8080]

Frame 2285: 192.168.122.67 → 192.168.122.80
  Protocol: HTTP
  Info: HTTP/1.0 501 Unsupported method
  Length: 429 bytes
```

**Packet content (visible in hex/ASCII panel):**
```
Content-Disposition: form-da...
```

---

### Filter 4: ICMP Traffic (Ping Reconnaissance)

```
icmp
```

**Result:** 8 packets

**Interpretation:**
- ICMP "Destination unreachable" packets from 172.21.164.15 (external gateway)
- Destination: 192.168.122.80 (Ubuntu victim)
- Indicates network boundary traffic generated during attack phase
- Confirms KVM NAT network routing behavior

---

## Attack Timeline Reconstruction

| Time Offset | Event | Evidence |
|---|---|---|
| 0s | tcpdump started | Capture begins |
| ~45s | First ICMP packets | Gateway traffic, probe attempts |
| ~57s | Nmap SYN sweep begins | 1022 SYN packets in 0.22 seconds |
| ~57s | Kali → Ubuntu port scan | Frames 104–120 |
| ~81s | SCP session starts | SSHv2 handshake frames 2140+ |
| ~84s | SSH key exchange complete | New Keys packet |
| ~84s | Encrypted file transfer | Encrypted SSH packets |
| ~170s | HTTP POST exfiltration | Frame 2280 — POST to port 8080 |
| ~170s | Kali logs 501 response | Frame 2285 — response |
| ~254s | External HTTP traffic | Software update checks |

---

## How to Verify in Wireshark

```
# View all captured traffic
(no filter)

# See attack progression in order
Statistics → Conversations → TCP

# Follow specific SSH session
Right-click any SSH packet → Follow → TCP Stream

# Export HTTP objects (if any files transferred over HTTP)
File → Export Objects → HTTP
```

---

## Key Forensic Conclusions

1. **Attacker IP identified:** 192.168.122.67 (Kali) — visible in every attack phase
2. **Victim IP identified:** 192.168.122.80 (Ubuntu)
3. **Attack order confirmed:** Ping → Nmap → SSH/SCP → HTTP POST
4. **SSH version fingerprinted:** OpenSSH 8.9p1 Ubuntu from server banner
5. **HTTP exfiltration content partially visible:** form-data headers in plaintext
6. **Encrypted SSH content not recoverable:** payload is encrypted — metadata is sufficient for SOC
7. **Complete timeline reconstructable:** PCAP timestamps allow minute-by-minute attack reconstruction
