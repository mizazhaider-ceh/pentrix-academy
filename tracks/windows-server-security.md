![banner](https://capsule-render.vercel.app/api?type=rect&color=0:5499C7,100:2E5984&height=100&section=header&text=Windows%20Server%20Security&fontSize=28&fontColor=ffffff)

[← Back to Academy home](../README.md)

The defensive mirror of the [Windows](windows.md) and [Active Directory](active-directory.md) tracks: hardening Windows servers and AD so the attack paths you learned to walk get cut off. This is where offense and defense meet.

## 🧠 Why Attackers Must Learn This

The AD kill chain works because of specific, fixable misconfigurations. Kerberoasting works because a service account has a weak password and an SPN. Responder works because LLMNR is on. Every link in that chain has a defensive counter — and knowing them makes your pentest reports worth paying for.

## 🔒 Cutting The AD Kill Chain

| Attack (from the AD track) | The hardening control that kills it |
| --- | --- |
| LLMNR/NBT-NS poisoning (Responder) | **Disable LLMNR and NBT-NS** via Group Policy |
| NTLM relay (ntlmrelayx) | **Enforce SMB signing**; move off NTLM toward Kerberos |
| Kerberoasting | **Long (25+ char) managed service-account passwords**; use gMSAs |
| AS-REP roasting | **Require Kerberos pre-authentication** on all accounts |
| Credential dumping (Mimikatz) | **Credential Guard**, **LSASS protection (RunAsPPL)**, **tiered admin** |
| Lateral movement / reuse | **LAPS** (unique local-admin password per machine) |

LAPS and the admin-tiering model are the two single highest-impact controls — most real AD compromises die immediately when they're in place.

## 🛡️ Core Server Hardening

- **Patch management** — the unglamorous control that prevents most mass compromise
- **Attack-surface reduction** — uninstall roles/features you don't use; close unneeded ports
- **Windows Defender / ASR rules** — Attack Surface Reduction rules block whole classes of technique (e.g. Office spawning child processes)
- **Logging that matters** — enable **PowerShell Script Block Logging**, **Sysmon**, and command-line process auditing, so the activity from the offense tracks actually gets recorded
- **Least privilege** — no day-to-day accounts in Domain Admins; separate admin workstations

## 🛠️ Free Tools

| Tool | What it does |
| --- | --- |
| [PingCastle](https://www.pingcastle.com/) | **Free AD security audit — scores your domain and maps its risks**, essentially BloodHound from the defender's chair |
| [Microsoft Security Compliance Toolkit](https://www.microsoft.com/en-us/download/details.aspx?id=55319) | Free official hardening baselines + the tool to apply them |
| [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) | Free, deep Windows telemetry for detection |
| [CIS Benchmarks for Windows](https://www.cisecurity.org/cis-benchmarks) | Free consensus hardening standards |
| [LAPS](https://www.microsoft.com/en-us/download/details.aspx?id=46899) | Free — unique, rotated local-admin passwords |

## 📚 Free Learning

| Resource | Why it matters |
| --- | --- |
| [Microsoft Learn — Security](https://learn.microsoft.com/en-us/training/) | Free, official Windows/AD security training paths |
| [adsecurity.org](https://adsecurity.org/) | The defensive side of the same archive the AD track cites for offense |
| [PingCastle docs](https://www.pingcastle.com/documentation/) | Free — learn what a healthy AD actually looks like |

## 💎 The Full-Circle Point

Run the [AD attack chain](active-directory.md) against GOAD, then apply this track's controls to GOAD and watch each attack break. Doing both, on the same lab, is the single most valuable exercise in this entire Academy — it's how you truly understand both offense and defense.

---
[← Back to Academy home](../README.md)
