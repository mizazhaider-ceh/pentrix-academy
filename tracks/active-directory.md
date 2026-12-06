![banner](https://capsule-render.vercel.app/api?type=rect&color=0:00A4EF,100:005A9E&height=100&section=header&text=Active%20Directory&fontSize=34&fontColor=ffffff)

[← Back to Academy home](../README.md)

Most real-world corporate engagements end up here. AD attack paths are the single highest-leverage skill you can build after web and Linux/Windows fundamentals — and almost no free "30 day" course covers it. This one does.

## 📚 Free Methodology

| Resource | Why it matters |
| --- | --- |
| [ired.team](https://www.ired.team/offensive-security-experiments/active-directory-kerberos-abuse) | Free — deep, practitioner-written AD & Kerberos abuse notes |
| [The Hacker Recipes](https://www.thehacker.recipes/) | Free — concise, current attack-technique reference |
| [HackTricks — Active Directory Methodology](https://book.hacktricks.xyz/windows-hardening/active-directory-methodology) | Free, exhaustive |
| [HTB's Active Directory Pentesting Cheatsheet](https://www.hackthebox.com/blog/active-directory-penetration-testing-cheatsheet-and-guide) | Free, a solid end-to-end walkthrough of the kill chain |

## 🏰 The Lab That Makes This Real

**[GOAD — Game of Active Directory](https://orange-cyberdefense.github.io/GOAD/)** (free, by Orange Cyberdefense): a full self-hosted vulnerable AD environment — multiple forests, multiple domains, real misconfigurations to chase. This is, bar none, the best free way to practice AD attacks end to end. Needs real resources to run (~115GB disk, a capable host), but it's the closest free equivalent to a paid AD range.

## 🛠️ Core Tools

| Tool | What it does |
| --- | --- |
| [BloodHound](https://github.com/SpecterOps/BloodHound) | Free — maps AD attack paths visually; this *is* "BloodHound for AD," the thing this whole Academy's sibling project (Vantage) is inspired by, applied to the web |
| [Impacket](https://github.com/fortra/impacket) | Free — Kerberoasting (`GetUserSPNs.py`), AS-REP roasting (`GetNPUsers.py`), `secretsdump.py` |
| [NetExec](https://github.com/Pennyw0rth/NetExec) | Free — SMB/LDAP enumeration, password spraying, relay |
| [Responder](https://github.com/lgandx/Responder) | Free — the entry point into most internal AD engagements |
| Mimikatz | Credential extraction — lab/authorized use only |

## 💎 Underrated Pick

**[adsecurity.org](https://adsecurity.org/)** — Sean Metcalf's blog is older but still one of the deepest free AD-security writing archives that exists; most modern AD attack techniques trace back to a post there.

---
[← Back to Academy home](../README.md) · [Next: Mobile track →](mobile.md)
