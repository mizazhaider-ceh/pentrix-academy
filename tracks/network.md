![banner](https://capsule-render.vercel.app/api?type=rect&color=0:2E8B57,100:1C5A37&height=100&section=header&text=Network%20Pentesting&fontSize=34&fontColor=ffffff)

[← Back to Academy home](../README.md)

Scanning, service enumeration, traffic analysis, and the credential-relay attacks that turn "I'm on the network" into "I have a shell."

> ⚠️ Scan and attack only networks you own or are authorized to test. Scanning is noisy and, against systems you don't own, often illegal regardless of intent.

## 🧠 The Mindset

A network pentest is enumeration-driven: every open port is a service, every service is a potential door, and the version string on that service is what tells you whether the door is locked. You don't "hack the network" — you enumerate it exhaustively, then exploit the one service that's misconfigured or unpatched.

## 🛰️ Scanning — Nmap Beyond `-sV`

```bash
# fast full-port sweep first, then deep-scan only what's open
nmap -p- --min-rate 1000 -oG allports.txt 10.10.10.10
nmap -sCV -p 22,80,445 -oN deep.txt 10.10.10.10   # -sC runs default NSE scripts, -V grabs versions

# NSE is the part most beginners skip — e.g. enumerate SMB shares & vulns
nmap --script "smb-enum-shares,smb-vuln-*" -p445 10.10.10.10
```

The two-stage pattern (fast all-ports → deep scan the open ones) is how you stay both thorough and fast. Reading NSE script output properly is where most of the real findings are.

## 🔌 Per-Service Enumeration

Every port has its own playbook. [HackTricks — Pentesting Network](https://book.hacktricks.xyz/generic-methodologies-and-resources/pentesting-network) has a page per port; the ones you'll hit constantly:

| Port | Service | First move |
| --- | --- | --- |
| 445 | SMB | `netexec smb <ip>` — null-session enum, share listing |
| 21 | FTP | Check for anonymous login |
| 80/443 | HTTP(S) | Hand off to the [Web track](web-pentesting.md) |
| 161 | SNMP | `snmpwalk` with `public` community string |
| 3389 | RDP | Check for weak creds / BlueKeep-era patch level |

## ⚡ The Attack Every Internal Engagement Uses

```bash
# 1. poison LLMNR/NBT-NS and capture a hash from a mistyped request
responder -I eth0 -wd

# 2. relay that captured hash live to a target that accepts it — shell without cracking
impacket-ntlmrelayx -tf targets.txt -smb2support
```

Understand *why* this works, don't just run it: Windows hosts broadcast name-resolution requests when DNS fails; Responder answers "that's me," collects the authentication, and ntlmrelayx forwards it to a host where that account is valid. It's the single most reliable foothold technique on a corporate LAN — which is why it flows straight into the [Active Directory track](active-directory.md).

## 📡 Traffic Analysis

```bash
# capture, then analyze — learn Wireshark display filters, they're the whole skill
tcpdump -i eth0 -w capture.pcap
```

In Wireshark, master `http.request`, `tcp.port == 445`, and `Follow TCP Stream` first — those three cover most of what you'll need to pull credentials or understand a protocol from a capture.

## 🛠️ Tools

| Tool | What it does |
| --- | --- |
| [Nmap](https://nmap.org/book/man.html) | Scanning + the NSE script engine most people underuse |
| [Wireshark](https://www.wireshark.org/) | Traffic analysis — learn display filters properly |
| [Responder](https://github.com/lgandx/Responder) | Poisons LLMNR/NBT-NS/mDNS, captures hashes |
| [Impacket](https://github.com/fortra/impacket) | `ntlmrelayx.py`, `secretsdump.py`, `psexec.py` |
| [NetExec](https://github.com/Pennyw0rth/NetExec) | SMB/WinRM/MSSQL enum and credential spraying at scale |
| [SecLists](https://github.com/danielmiessler/SecLists) | Every wordlist a password attack needs |

## 🧪 Labs

[Metasploitable2/3](https://sourceforge.net/projects/metasploitable/) for classic service exploitation; [HackTheBox](https://www.hackthebox.com/) free-tier machines for realistic network chains end to end.

---
[← Back to Academy home](../README.md) · [Next: Active Directory track →](active-directory.md)
