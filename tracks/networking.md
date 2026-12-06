![banner](https://capsule-render.vercel.app/api?type=rect&color=0:2874A6,100:1B4F72&height=100&section=header&text=Networking%20Fundamentals&fontSize=28&fontColor=ffffff)

[← Back to Academy home](../README.md)

You cannot attack or defend what you don't understand. Networking is the foundation under the Network Pentesting, AD, and Cloud tracks — skip it and everything above becomes memorized commands you can't adapt.

## 🧠 Why This Comes Before The Attacks

When Responder "poisons LLMNR," when an Nmap scan "SYN-scans," when SSRF "reaches the metadata endpoint" — every one of those is a networking concept first and a tool second. Understand the protocol and the attack becomes obvious; skip it and you're just typing commands you found online.

## 🪜 The Core Model

**The TCP/IP stack, and what lives at each layer** (this is the mental map everything else hangs on):

| Layer | What it does | What you attack here |
| --- | --- | --- |
| Application | HTTP, DNS, SMB, FTP | Web vulns, DNS attacks, SMB relay |
| Transport | TCP (reliable), UDP (fast) | Port scanning, the TCP 3-way handshake |
| Internet | IP, routing, ICMP | Spoofing, routing attacks |
| Link | Ethernet, ARP, MAC | ARP spoofing, LLMNR poisoning |

## 🔑 The Concepts That Actually Come Up

- **The TCP 3-way handshake** (SYN → SYN-ACK → ACK) — understand it and `nmap -sS` (SYN scan) stops being magic
- **DNS** — how names resolve, and why DNS is both a recon goldmine (subdomains) and an exfiltration/OOB channel (blind SSRF confirmation)
- **Subnetting & CIDR** — `/24`, `/16`, RFC1918 private ranges (the same ranges Vantage's scope gate blocks by default) — you must be able to read these at a glance
- **NAT & ports** — why reverse shells need a reachable listener, why port forwarding exists
- **Common ports by heart** — 22 SSH, 80/443 HTTP(S), 445 SMB, 53 DNS, 3389 RDP, 21 FTP, 25 SMTP

## 🛠️ Learn By Watching Real Traffic

```bash
# capture your own traffic and watch the handshake happen, packet by packet
sudo tcpdump -i eth0 -n 'tcp port 80'

# then open it in Wireshark and follow a full TCP stream — this makes the theory click
```

Nothing teaches networking like *seeing* it. Ping something, scan a port, load a web page — all with Wireshark open — and watch what actually crosses the wire.

## 📚 Free Learning

| Resource | Why it matters |
| --- | --- |
| [Professor Messer's Network+ course](https://www.professormesser.com/) | Free, full, genuinely excellent video course — the best free networking foundation |
| [Computer Networking: A Top-Down Approach (companion site)](https://gaia.cs.umass.edu/kurose_ross/index.php) | Free materials from the standard university textbook |
| [TryHackMe: Pre Security / Network Fundamentals](https://tryhackme.com/path/outline/presecurity) | Free, hands-on, interactive |
| [Wireshark's own sample captures](https://wiki.wireshark.org/SampleCaptures) | Free real captures to dissect |

---
[← Back to Academy home](../README.md)
