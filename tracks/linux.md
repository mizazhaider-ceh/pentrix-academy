![banner](https://capsule-render.vercel.app/api?type=rect&color=0:FCC624,100:B89A1C&height=100&section=header&text=Linux&fontSize=36&fontColor=000000)

[← Back to Academy home](../README.md)

Command-line fluency first, then Linux privilege escalation end to end — the skill that turns "I got a shell" into "I got root."

> ⚠️ Run privilege-escalation techniques only on your own machines, the labs linked here, or an authorized engagement.

## 🧠 The Mindset

Privilege escalation is not magic — it's enumeration plus knowing what each finding means. The box already contains your path to root; your job is to find the one misconfiguration the admin left behind. 90% of "I'm stuck" moments are enumeration you didn't do, not an exploit you don't know.

## 🪜 Privilege Escalation — The Checklist That Actually Matters

### Enumerate first (automated, then read it yourself)

```bash
# download & run linPEAS — then actually read the red/yellow highlights, don't just scroll
curl -L https://github.com/peass-ng/PEASS-ng/releases/latest/download/linpeas.sh | sh
```

### The highest-yield manual checks

```bash
# 1. SUID binaries — a binary running as root you might abuse (cross-check gtfobins.github.io)
find / -perm -4000 -type f 2>/dev/null

# 2. sudo rights — what can you run as root without a password?
sudo -l

# 3. writable files owned by root, cron jobs, and PATH hijacks
find / -writable -type f 2>/dev/null | grep -v /proc
cat /etc/crontab

# 4. kernel version — for a kernel exploit, as a last resort
uname -a
```

**The workflow that matters:** every SUID binary you find → look it up on **[GTFOBins](https://gtfobins.github.io/)**. If it's listed with a "SUID" section, GTFOBins gives you the exact one-liner to escalate. That single habit solves a large share of all Linux privesc.

## 📚 Free Fundamentals

| Resource | Why it matters |
| --- | --- |
| [Linux Journey](https://linuxjourney.com/) | Free, friendly, structured Linux fundamentals |
| [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) | The classic free wargame — where most pros learned the terminal, one SSH level at a time |
| [explainshell.com](https://explainshell.com/) | Paste any command, get every flag explained |

## 🎯 Free Privilege-Escalation Resources

| Resource | Why it matters |
| --- | --- |
| [GTFOBins](https://gtfobins.github.io/) | Privesc and bypass via legitimate Unix binaries — bookmark this permanently |
| [HackTricks — Linux Privilege Escalation](https://book.hacktricks.xyz/linux-hardening/privilege-escalation) | The most exhaustive free checklist that exists |
| [TryHackMe: Linux PrivEsc](https://tryhackme.com/room/linuxprivesc) | Free guided room, hands-on |
| [PEASS-ng (linPEAS)](https://github.com/peass-ng/PEASS-ng) | Free automated enumeration — run it, then understand *why* each finding matters |

## 🧪 Labs (all free)

| Lab | Good for |
| --- | --- |
| [Metasploitable2](https://sourceforge.net/projects/metasploitable/) | Classic intentionally-vulnerable Linux target |
| [VulnHub](https://www.vulnhub.com/) | Hundreds of free downloadable Linux VMs — start with the Kioptrix series |
| [OverTheWire: Bandit → Leviathan → Narnia](https://overthewire.org/wargames/) | A natural difficulty curve once Bandit is done |

## 🛠️ Tools

**tmux** (one pane per phase of an engagement — stop losing context), **linPEAS**, **netcat** (reverse shells + file transfer), and `find` with the right flags (the privesc Swiss army knife above).

---
[← Back to Academy home](../README.md) · [Next: Windows track →](windows.md)
