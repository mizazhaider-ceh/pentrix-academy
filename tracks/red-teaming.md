![banner](https://capsule-render.vercel.app/api?type=rect&color=0:922B21,100:5B1A15&height=100&section=header&text=Red%20Teaming&fontSize=34&fontColor=ffffff)

[← Back to Academy home](../README.md)

Beyond pentesting: emulating a real, persistent adversary end to end — stealth, persistence, and achieving an objective while a defending team tries to catch you.

> ⚠️ Red teaming is **only** ever conducted under a formal, signed engagement with explicit rules of engagement. Every technique below is taught for authorized adversary simulation and for the defenders who must detect it. The evasion concepts here are standard, documented security-education material — they are described to build understanding and detection, not to provide a ready-made weapon.

## 🧠 Pentest vs Red Team

A **pentest** finds as many vulnerabilities as possible in a scope, loudly, in a fixed window. A **red team** emulates a specific threat actor pursuing a specific objective ("reach the crown-jewel database") as quietly as possible, over weeks, specifically to test the **defenders'** detection and response — the blue team is the real subject of the exercise.

## 🔗 The Adversary Lifecycle

Mapped to [MITRE ATT&CK](https://attack.mitre.org/), the framework the whole discipline speaks in:

1. **Initial access** — usually [social engineering](social-engineering.md), not an exploit
2. **Execution & persistence** — survive a reboot without being noticed
3. **Privilege escalation** — ([Linux](linux.md) / [Windows](windows.md) / [AD](active-directory.md))
4. **Defense evasion** — operate without tripping EDR/logging (see OPSEC below)
5. **Credential access & lateral movement** — ([AD track](active-directory.md))
6. **Collection & exfiltration** — reach and extract the objective
7. **Command & Control (C2)** — the channel coordinating it all

## 🛰️ Command & Control

C2 frameworks give an operator a managed channel to agents on compromised hosts. Understanding them is essential for both operators (authorized) and defenders (detecting the traffic patterns):

| Framework | Notes |
| --- | --- |
| [Sliver](https://github.com/BishopFox/sliver) | Free, open-source, modern C2 — the common free teaching choice |
| [Havoc](https://github.com/HavocFramework/Havoc) | Free, open-source C2 framework |
| [Cobalt Strike] | The commercial industry standard (named for awareness; defenders must know its signatures) |

## 🥷 OPSEC & Evasion (concepts, for detection)

The defender's reason to learn this: you can't detect what you don't understand. Core concepts — living-off-the-land ([LOLBAS](windows.md)), in-memory execution, traffic blending with normal HTTPS, and minimizing artifacts. The goal in study is to map each technique to **how you'd catch it** (see [Threat Hunting](threat-hunting.md)).

## 📚 Free Learning & Labs

| Resource | Why it matters |
| --- | --- |
| [MITRE ATT&CK](https://attack.mitre.org/) | **The map of every adversary technique** — learn to speak in ATT&CK IDs |
| [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) | Free — run individual ATT&CK techniques to test detection |
| [ired.team](https://www.ired.team/) | Free, deep red-team technique notes |
| [Vulnerable AD lab: GOAD](active-directory.md) | Practice the full chain in your own lab |
| [TryHackMe Red Teaming path](https://tryhackme.com/) | Free guided introduction |

## 💎 The Purple Team Truth

The most valuable practitioners are **purple**: they run the red-team attack, then sit with the blue team to improve detection. That loop — attack, detect, improve, repeat — is where real security maturity comes from, and it's the most respected place to operate from.

---
[← Back to Academy home](../README.md)
