![banner](https://capsule-render.vercel.app/api?type=rect&color=0:D35400,100:873600&height=100&section=header&text=Linux%20Server%20Security&fontSize=30&fontColor=ffffff)

[← Back to Academy home](../README.md)

The defensive mirror of the [Linux track](linux.md): hardening a server so the privilege-escalation paths you learned to exploit simply aren't there. Every pentester should know this — you can't advise a client on fixes you don't understand.

## 🧠 Defense Is Just Offense, Inverted

Every finding in the Linux privesc track has a corresponding hardening control. A SUID binary you'd abuse? The admin should have removed the SUID bit. A world-writable cron script? Should never have existed. Learning both sides makes you better at each.

## 🔒 The Hardening Checklist

### Accounts & access

```bash
# enforce SSH key auth, disable root login and passwords
# /etc/ssh/sshd_config:
PermitRootLogin no
PasswordAuthentication no

# audit who can sudo, and to what
getent group sudo
```

### Attack-surface reduction

```bash
# what's listening? close/firewall anything not needed
ss -tulpn

# minimal default-deny firewall
ufw default deny incoming
ufw allow 22/tcp
ufw enable
```

### The controls that close privesc paths

- **Remove unnecessary SUID/SGID bits** — `find / -perm -4000` (the same command you'd run as an attacker, now used to clean up)
- **Keep the kernel & packages patched** — closes kernel-exploit and service-CVE paths
- **Least privilege everywhere** — service accounts with no shell, no unnecessary group membership
- **Enable auditing** — `auditd` logs the activity a forensic analyst (or you) would later need

### Mandatory access control

**SELinux** (RHEL/Fedora) or **AppArmor** (Debian/Ubuntu) confine processes so even a compromised service can't reach the rest of the system — the control that turns "RCE in nginx" into "RCE in a tightly boxed nginx."

## 🛠️ Free Tools

| Tool | What it does |
| --- | --- |
| [Lynis](https://cisofy.com/lynis/) | Free, excellent automated hardening audit — run it, fix what it flags |
| [OpenSCAP](https://www.open-scap.org/) | Free compliance/hardening scanning against published baselines |
| [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) | Free (PDF) consensus hardening standards for every major OS |
| [fail2ban](https://github.com/fail2ban/fail2ban) | Free — auto-ban brute-force sources from your logs |

## 📚 Free Learning

| Resource | Why it matters |
| --- | --- |
| [ArchWiki — Security](https://wiki.archlinux.org/title/Security) | Free, genuinely one of the best Linux-hardening references anywhere |
| [Linux Foundation security intro courses](https://training.linuxfoundation.org/resources/free-courses/) | Free introductory courses |
| [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) | The checklist real organizations actually harden against |

## 💎 The Report-Writing Payoff

When you hand a client a finding, the "Remediation" section is what they actually pay for. Knowing this track lets you write *specific, correct* fixes ("remove the SUID bit on `/usr/bin/foo`, it's not required") instead of vague ones ("apply least privilege") — and that's what separates a junior report from a senior one.

---
[← Back to Academy home](../README.md)
