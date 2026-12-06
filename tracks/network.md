![banner](https://capsule-render.vercel.app/api?type=rect&color=0:2E8B57,100:1C5A37&height=100&section=header&text=Network%20Pentesting&fontSize=34&fontColor=ffffff)

[← Back to Academy home](../README.md)

Scanning, traffic analysis, and the credential-relay attacks that turn "I'm on the network" into "I have a shell."

## 📚 Free Resources

| Resource | Why it matters |
| --- | --- |
| [Nmap official docs](https://nmap.org/book/man.html) | Free, authoritative — go past `-sV` and learn NSE scripting |
| [Wireshark](https://www.wireshark.org/) | Free, the standard for traffic analysis — learn display filters properly |
| [HackTricks — Pentesting Network](https://book.hacktricks.xyz/generic-methodologies-and-resources/pentesting-network) | Free, per-protocol/per-port enumeration cheat sheets |
| [TryHackMe: Nmap room](https://tryhackme.com/room/furthernmap) | Free guided practice |

## 🛠️ Tools

| Tool | What it does |
| --- | --- |
| [Responder](https://github.com/lgandx/Responder) | Free — poisons LLMNR/NBT-NS/mDNS, captures hashes |
| [Impacket](https://github.com/fortra/impacket) | Free — `ntlmrelayx.py` relays what Responder captures; `secretsdump.py`, `smbclient.py`, `psexec.py` |
| [NetExec (formerly CrackMapExec)](https://github.com/Pennyw0rth/NetExec) | Free — SMB/WinRM/MSSQL enumeration and credential spraying at scale |
| [SecLists](https://github.com/danielmiessler/SecLists) | Free — every wordlist a password attack needs |

A classic chain worth understanding, not just running: **Responder** captures an NTLM hash → **ntlmrelayx.py** relays it live to a target that accepts it → you land a shell without ever cracking the hash.

## 🧪 Labs

[Metasploitable2/3](https://sourceforge.net/projects/metasploitable/) for classic service exploitation; [HackTheBox](https://www.hackthebox.com/) free-tier machines for realistic network chains end to end.

---
[← Back to Academy home](../README.md) · [Next: Active Directory track →](active-directory.md)
