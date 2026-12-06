# 🛡️ PenTrix 30 — 30 Days of Practical Pentesting

### A free, hands-on, zero-to-job-ready penetration testing roadmap

![GitHub stars](https://img.shields.io/github/stars/mizazhaider-ceh/pentrix-30-days?style=social)
![GitHub forks](https://img.shields.io/github/forks/mizazhaider-ceh/pentrix-30-days?style=social)
![Days Published](https://img.shields.io/badge/days%20published-2%2F30-orange)
![Cost](https://img.shields.io/badge/cost-%240-brightgreen)
![License](https://img.shields.io/badge/license-CC%20BY%204.0-blue)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

Welcome to **The PenTrix** — a practical cybersecurity initiative founded by **Muhammad Izaz Haider** (Ethical Hacker, Penetration Tester, Founder @ The PenTrix) to take anyone from zero to a working penetration-testing skill set through **30 days of real, hands-on exercises** — paired with the best **free** courses, labs, and tools the industry has to offer.

This isn't just a PDF series anymore. It's a curated, opinionated map of the internet's best free pentesting resources, organized around a 30-day methodology, with real labs to practice on at every single step.

---

## 📖 Table of Contents

- [What is this repository?](#-what-is-this-repository)
- [Who this is for](#-who-this-is-for)
- [Prerequisites](#-prerequisites)
- [How to follow along](#%EF%B8%8F-how-to-follow-along)
- [Challenge tracker (Days 1–30)](#-challenge-tracker)
- [Free resource library, by phase](#-free-resource-library-by-phase)
- [Labs & practice grounds](#-labs--practice-grounds)
- [Free tools you'll actually use](#-free-tools-youll-actually-use)
- [Certification path (all free to start)](#-certification-path-all-free-to-start)
- [Contributing](#-contributing)
- [Ethics & legal notice](#%EF%B8%8F-ethics--legal-notice)
- [Stay connected](#-stay-connected)

---

## 🎯 What Is This Repository?

The home of the **30-Day Penetration Testing Challenge** — and now, a living resource hub. It includes:

* 📄 Daily PDFs — short, practical lessons you can finish in one sitting
* 🧠 Expert write-ups and a matching blog post per day
* 📢 LinkedIn posts for quick-scan summaries
* ✅ Practical tasks and real-world scenarios for every day
* 🆓 A hand-picked library of the best **free** courses, labs, and docs for each phase of a real pentest
* 🧪 Direct links to vulnerable labs and VMs so you practice everything you read, immediately

Whether you're a complete beginner, a cybersecurity student, or getting serious about a bug-bounty or pentesting career — **this is built for you, and it will not ask you to pay for anything.**

## 🙋 Who This Is For

- Complete beginners who've never touched Kali Linux
- CS/cybersecurity students who want a practical track alongside their degree
- Self-taught learners aiming at eJPT, PNPT, or OSCP
- Bug bounty hunters who want the fundamentals properly in place
- Anyone tired of "ethical hacking courses" that are 90% theory and 10% practice

## 🧰 Prerequisites

You need, in total, **$0** and a laptop that can run a virtual machine:

- A computer with 8GB+ RAM (VMs need headroom)
- [VirtualBox](https://www.virtualbox.org/) or [VMware Workstation Player](https://www.vmware.com/products/workstation-player.html) (both free)
- [Kali Linux](https://www.kali.org/get-kali/) (free, official, pre-loaded with most tools you'll need)
- Basic comfort with a command line — if you need a refresher first, [Linux Journey](https://linuxjourney.com/) (free) and [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) (free) will get you there in a weekend
- My own step-by-step lab guides: [Pentest-Lab-Setup](https://github.com/mizazhaider-ceh/Pentest-Lab-Setup) and [pentesting-lab-setup](https://github.com/mizazhaider-ceh/pentesting-lab-setup) — Kali + Metasploitable2 on VirtualBox in under an hour

## 🗂️ How To Follow Along

1. **Read** the day's PDF (linked in the tracker below).
2. **Read** the matching blog post for extra context and screenshots.
3. **Open the Free Resource Library** section for that phase and work through at least one linked course/lab — this is where retention actually happens.
4. **Do** the practical task at the end of each PDF, in your own lab.
5. **Practice further** on the matching platform from [Labs & Practice Grounds](#-labs--practice-grounds) before moving to the next day.

> ⚠️ **Ethics first:** only practice on machines you own, on the labs/platforms listed here, or on systems you are explicitly, legally authorized to test. Never target systems without written permission.

---

## 📅 Challenge Tracker

| Day | Title | Resources |
| --- | --- | --- |
| 1 | What is Penetration Testing? | [📄 PDF](pdfs/Day-1-What-is-Penetration-Testing.pdf) / [📝 Blog](https://medium.com/@the-pentrix/welcome-to-the-day-1-of-30-day-practical-pentesting-challenge-ee9aed4ae3e9) / [📢 LinkedIn](https://www.linkedin.com/posts/the-pentrix_day-1-of-30-days-pentesting-challenge-activity-7318852622269005825-jyJH) |
| 2 | Types Of PenTesting | [📄 PDF](pdfs/Day-2-Types-of-pentests.pdf) / [📝 Blog](https://medium.com/@the-pentrix) / [📢 LinkedIn](https://www.linkedin.com/posts/the-pentrix_day-2-types-of-pentesting-activity-7319918456613535744-AIzm) |
| 3–30 | See the [Roadmap](#-roadmap-planned-days-330) below | Published incrementally — ⭐ star this repo to get notified |

> *Currently published: Days 1–2. Every remaining day already has its full free-resource and lab mapping below, so you don't have to wait for the PDF to start practicing that phase.*

### 🗺️ Roadmap (Planned Days 3–30)

| Phase | Days | Topics |
| ----- | ---- | ------ |
| Foundations | 3–5 | Lab setup, Linux basics for pentesters, networking refresher |
| Reconnaissance | 6–9 | Passive vs active recon, OSINT, Google dorking, Shodan |
| Scanning & Enumeration | 10–13 | Nmap mastery, service enumeration, SMB/FTP/SNMP |
| Web Hacking | 14–18 | Burp Suite basics, SQLi, XSS, file inclusion, file upload |
| Exploitation | 19–23 | Metasploit framework, password attacks, reverse shells |
| Post-Exploitation | 24–27 | Linux & Windows privilege escalation, pivoting basics |
| Reporting & Career | 28–30 | Writing a professional pentest report, certifications, next steps |

---

## 🆓 Free Resource Library, By Phase

Every single link below is free to access without a paid tier.

### 🧱 Foundations (Days 3–5)

| Resource | What it gives you |
| --- | --- |
| [Kali Linux](https://www.kali.org/get-kali/) | The official pentest distro — free, documented |
| [Linux Journey](https://linuxjourney.com/) | Free, friendly Linux fundamentals |
| [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) | The classic free wargame for command-line fluency |
| [Cisco Introduction to Cybersecurity (NetAcad)](https://www.netacad.com/) | Free course + badge, ~70 hrs of real fundamentals |
| [Professor Messer's Network+ videos](https://www.professormesser.com/) | Free, excellent networking refresher |

### 🔍 Reconnaissance (Days 6–9)

| Resource | What it gives you |
| --- | --- |
| [OSINT Framework](https://osintframework.com/) | Free, categorized map of every OSINT tool that matters |
| [Shodan](https://www.shodan.io/) | Free-tier internet-device search engine |
| [Google Hacking Database (GHDB)](https://www.exploit-db.com/google-hacking-database) | Free, the canonical Google-dorking reference |
| [theHarvester](https://github.com/laramies/theHarvester) | Free, open-source email/subdomain/host OSINT tool |
| [Recon-ng](https://github.com/lanmaster53/recon-ng) | Free, open-source recon framework |
| [TryHackMe: Pre Security path](https://tryhackme.com/path/outline/presecurity) | Free guided intro path, includes OSINT rooms |

### 🛰️ Scanning & Enumeration (Days 10–13)

| Resource | What it gives you |
| --- | --- |
| [Nmap official docs](https://nmap.org/book/man.html) | Free, authoritative Nmap reference |
| [HackTricks](https://book.hacktricks.xyz/) | Free wiki — per-service enumeration cheat sheets (SMB, FTP, SNMP, and more) |
| [Metasploitable2](https://sourceforge.net/projects/metasploitable/) / [Metasploitable3](https://github.com/rapid7/metasploitable3) | Free, intentionally vulnerable Linux/Windows targets to scan |
| [TryHackMe: Nmap room](https://tryhackme.com/room/furthernmap) | Free, guided Nmap practice |

### 🌐 Web Hacking (Days 14–18)

| Resource | What it gives you |
| --- | --- |
| [PortSwigger Web Security Academy](https://portswigger.net/web-security) | **The single best free web-pentest resource that exists** — free labs for every OWASP Top 10 class |
| [OWASP Top 10](https://owasp.org/www-project-top-ten/) | Free, official — the vocabulary every web pentest report uses |
| [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) | Free, modern, deliberately vulnerable web app |
| [DVWA](https://github.com/digininja/DVWA) | Free, classic PHP/MySQL vuln app with adjustable difficulty |
| [OWASP WebGoat](https://owasp.org/www-project-webgoat/) | Free, lesson-driven vulnerable app |
| [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | Free, enormous payload/technique reference |

### 💥 Exploitation (Days 19–23)

| Resource | What it gives you |
| --- | --- |
| [Metasploit Unleashed](https://www.offsec.com/metasploit-unleashed/) | Free, official, written by Offensive Security |
| [VulnHub](https://www.vulnhub.com/) | Free library of downloadable vulnerable VMs (start with Kioptrix) |
| [Hack The Box](https://www.hackthebox.com/) | Free-tier retired machines + [HTB Academy](https://academy.hackthebox.com/) intro modules |
| [SecLists](https://github.com/danielmiessler/SecLists) | Free, the wordlist collection every password attack uses |
| [revshells.com](https://www.revshells.com/) | Free, generates reverse-shell one-liners for every context |

### 🪜 Post-Exploitation (Days 24–27)

| Resource | What it gives you |
| --- | --- |
| [GTFOBins](https://gtfobins.github.io/) | Free — Linux privilege-escalation via legitimate binaries |
| [LOLBAS](https://lolbas-project.github.io/) | Free — the Windows equivalent of GTFOBins |
| [HackTricks — Privilege Escalation](https://book.hacktricks.xyz/linux-hardening/privilege-escalation) | Free, exhaustive Linux & Windows privesc checklists |
| [TryHackMe: Linux PrivEsc](https://tryhackme.com/room/linuxprivesc) / [Windows PrivEsc](https://tryhackme.com/room/windowsprivesc20) | Free guided rooms |

### 📝 Reporting & Career (Days 28–30)

| Resource | What it gives you |
| --- | --- |
| [PTES (Penetration Testing Execution Standard)](http://www.pentest-standard.org/) | Free methodology and reporting standard |
| [OWASP Testing Guide (WSTG)](https://owasp.org/www-project-web-security-testing-guide/) | Free, the official web-testing methodology reference |
| [picoCTF](https://picoctf.org/) | Free, beginner-friendly CTF to keep sharpening skills after day 30 |
| [CTFtime](https://ctftime.org/) | Free — find live CTFs to keep practicing |

---

## 🧪 Labs & Practice Grounds

A single table to come back to, any time you want to practice instead of read:

| Platform | Type | Best for | Link |
| --- | --- | --- | --- |
| PortSwigger Web Security Academy | Web labs | Every web vuln class, free | [Visit](https://portswigger.net/web-security) |
| OWASP Juice Shop | Web app | Modern full-stack web hacking | [Visit](https://owasp.org/www-project-juice-shop/) |
| DVWA | Web app | OWASP Top 10 fundamentals | [Visit](https://github.com/digininja/DVWA) |
| Metasploitable2 / 3 | VM | Classic network + service exploitation | [Visit](https://sourceforge.net/projects/metasploitable/) |
| VulnHub | VM library | Hundreds of free downloadable boxes | [Visit](https://www.vulnhub.com/) |
| OverTheWire | Wargames | Linux & security fundamentals over SSH | [Visit](https://overthewire.org/wargames/) |
| TryHackMe | Guided platform | Structured free beginner paths | [Visit](https://tryhackme.com/) |
| Hack The Box | Platform | Free-tier machines + Academy modules | [Visit](https://www.hackthebox.com/) |
| picoCTF | CTF | Beginner-friendly capture-the-flag | [Visit](https://picoctf.org/) |

## 🛠️ Free Tools You'll Actually Use

All free, all open-source: **Nmap**, **Burp Suite Community Edition**, **Metasploit Framework**, **Wireshark**, **John the Ripper** / **Hashcat**, **Gobuster** / **ffuf**, **theHarvester**, **Recon-ng**, **SecLists**, **HackTricks**, **PayloadsAllTheThings**, **GTFOBins**, **LOLBAS**.

## 🏆 Certification Path (All Free To Start)

A realistic, lowest-cost-first order, once you've worked through the 30 days:

1. **eJPT** (INE) — the most practical, affordable first cert; INE's intro material is free
2. **PJPT / PNPT** (TCM Security) — strong practical mid-tier cert, reasonably priced
3. **OSCP** (OffSec) — the industry benchmark; practice first on VulnHub/HTB boxes tagged "OSCP-like"

You can prep for all three entirely on the free labs listed above before spending a cent on an exam voucher.

---

## 🤝 Contributing

This project grows faster with more hands. You can help by:

- Opening an issue with a day's topic you'd like written next
- Submitting a PR with a free resource this list is missing
- Fixing a typo, a dead link, or an outdated free-tier claim (platforms change their pricing — flag it if you spot one)
- Translating a day's content into another language

No contribution is too small. Open a PR or an issue — all are welcome.

## ⚖️ Ethics & Legal Notice

Everything in this repository and everything it links to is for **authorized, legal use only**: your own labs, the free platforms listed above, or systems you have explicit written permission to test. Using these techniques against systems you don't own or lack authorization for is illegal in most jurisdictions. The PenTrix and its founder take no responsibility for misuse.

## 💡 Stay Connected

* 💼 [The PenTrix on LinkedIn](https://www.linkedin.com/company/the-pentrix)
* 💼 [Founder LinkedIn Profile](https://www.linkedin.com/in/muhammad-izaz-haider-091639314/)
* 📧 Contact: [mizazhaiderceh@gmail.com](mailto:mizazhaiderceh@gmail.com)

**Feel free to share, fork, star, and contribute. Let's build a safer cyber world, together.**
