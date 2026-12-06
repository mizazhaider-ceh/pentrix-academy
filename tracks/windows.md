![banner](https://capsule-render.vercel.app/api?type=rect&color=0:0078D6,100:00457C&height=100&section=header&text=Windows&fontSize=36&fontColor=ffffff)

[← Back to Academy home](../README.md)

Windows internals for attackers: privilege escalation, living-off-the-land, and the tools that let you move without dropping new binaries on disk.

## 🪜 Privilege Escalation

| Resource | Why it matters |
| --- | --- |
| [LOLBAS](https://lolbas-project.github.io/) | Free — the Windows equivalent of GTFOBins: abusing binaries already on the box |
| [HackTricks — Windows Local Privilege Escalation](https://book.hacktricks.xyz/windows-hardening/windows-local-privilege-escalation) | Free, exhaustive checklist |
| [TryHackMe: Windows PrivEsc](https://tryhackme.com/room/windowsprivesc20) | Free guided room |
| winPEAS (part of [PEASS-ng](https://github.com/peass-ng/PEASS-ng)) | Free automated enumeration for Windows |

## 🧪 Labs (all free)

| Lab | Good for |
| --- | --- |
| [Metasploitable3 (Windows branch)](https://github.com/rapid7/metasploitable3) | Free, intentionally vulnerable Windows Server target |
| [VulnHub](https://www.vulnhub.com/) | A smaller but real set of Windows-flavored boxes |

## 🛠️ Tools You'll Actually Use

**[Evil-WinRM](https://github.com/Hackplayers/evil-winrm)** (free, the standard WinRM shell), **PowerShell** itself (learn it as an attacker reads it, not just as an admin would), **Mimikatz** (credential extraction — lab/authorized use only), **[Impacket](https://github.com/fortra/impacket)**'s `psexec.py` / `wmiexec.py` / `secretsdump.py`.

> These tools dump credentials and move laterally — exactly the capability that makes them dual-use. Run them only in your own labs or an explicitly authorized engagement.

## 💎 Underrated Pick

**Learning PowerShell as a defender first** (my own [powershell-academy](https://github.com/mizazhaider-ceh/powershell-academy)) makes the offensive side click faster — you can't abuse what you don't understand.

---
[← Back to Academy home](../README.md) · [Next: Network track →](network.md)
