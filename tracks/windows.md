![banner](https://capsule-render.vercel.app/api?type=rect&color=0:0078D6,100:00457C&height=100&section=header&text=Windows&fontSize=36&fontColor=ffffff)

[← Back to Academy home](../README.md)

Windows internals for attackers: enumeration, privilege escalation, and moving without dropping new binaries on disk.

> ⚠️ The tools below dump credentials and move laterally. Lab or authorized use only.

## 🧠 The Mindset

Windows privesc splits into two buckets: **misconfigurations** (weak service permissions, stored credentials, scheduled tasks you can edit) and **missing patches** (a known CVE for this exact build). Enumerate for the first — they're quieter and don't crash things — before reaching for a kernel exploit.

## 🪜 Privilege Escalation — Real Commands

### Enumerate first

```powershell
# run winPEAS, then read the highlights
.\winPEASx64.exe

# quick manual wins
whoami /priv                              # dangerous privileges? (SeImpersonate => potato attacks)
systeminfo                                # OS build => map to known CVEs
reg query HKLM /f password /t REG_SZ /s   # passwords stashed in the registry
```

### The high-yield findings

- **`SeImpersonatePrivilege` enabled** → the "Potato" family of attacks escalates a service account to SYSTEM
- **Unquoted service paths** → a writable directory in the path lets you plant a malicious binary
- **AlwaysInstallElevated** set → any `.msi` runs as SYSTEM
- **Stored credentials** → in the registry, `unattend.xml`, or saved RDP/WiFi profiles

Every one of these is a chapter in HackTricks below, with the exact exploitation steps.

## 🔁 Living Off The Land

The goal is to use what's already on the box, not drop detectable new binaries. **[LOLBAS](https://lolbas-project.github.io/)** catalogs every signed Windows binary that can be abused (download a file with `certutil`, execute code via `mshta`, bypass application allowlists via `regsvr32`). Learning LOLBAS is what separates "I ran an exploit" from "I operated quietly."

## 🛠️ Tools You'll Actually Use

| Tool | What it does |
| --- | --- |
| [Evil-WinRM](https://github.com/Hackplayers/evil-winrm) | The standard interactive WinRM shell once you have creds |
| [Impacket](https://github.com/fortra/impacket) | `psexec.py` / `wmiexec.py` (remote exec), `secretsdump.py` (hash dump) |
| winPEAS ([PEASS-ng](https://github.com/peass-ng/PEASS-ng)) | Automated privesc enumeration |
| Mimikatz | In-memory credential extraction — lab/authorized only |
| PowerShell | Learn to *read* it as an attacker, not just write admin scripts |

## 📚 Free Resources

| Resource | Why it matters |
| --- | --- |
| [LOLBAS](https://lolbas-project.github.io/) | The living-off-the-land binary catalog |
| [HackTricks — Windows Local Privilege Escalation](https://book.hacktricks.xyz/windows-hardening/windows-local-privilege-escalation) | The exhaustive free checklist |
| [TryHackMe: Windows PrivEsc](https://tryhackme.com/room/windowsprivesc20) | Free guided, hands-on room |

## 🧪 Labs (all free)

[Metasploitable3 (Windows branch)](https://github.com/rapid7/metasploitable3) for a vulnerable Windows Server target; [VulnHub](https://www.vulnhub.com/) for Windows-flavored boxes.

## 💎 Underrated Pick

Learning PowerShell as a *defender* first (my own [powershell-academy](https://github.com/mizazhaider-ceh/powershell-academy)) makes the offensive side click faster — you can't abuse what you don't understand.

---
[← Back to Academy home](../README.md) · [Next: Network track →](network.md)
