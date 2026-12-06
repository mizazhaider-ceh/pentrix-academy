![banner](https://capsule-render.vercel.app/api?type=rect&color=0:1F618D,100:154360&height=100&section=header&text=Digital%20Forensics%20%26%20IR&fontSize=30&fontColor=ffffff)

[← Back to Academy home](../README.md)

The blue-team counterpart to everything else in this Academy: reconstructing what happened on a compromised system from the evidence it left behind — disk, memory, logs, and registry.

> ⚠️ In real investigations, evidence handling matters legally. Work on forensic *copies*, never the original; preserve hashes to prove integrity; document every step (chain of custody). The labs below let you practice this discipline safely.

## 🧠 The Forensic Mindset

An attacker tries to leave no trace. A forensic analyst knows that's nearly impossible — every action touches *something*: a timestamp, a prefetch file, a registry key, a log line, a page in memory. Your job is to find those traces and reconstruct the timeline. Order of volatility matters: capture memory before disk, because RAM disappears on shutdown.

## 🧩 The Four Evidence Domains

### 1. Memory forensics (most volatile, most valuable)

```bash
# Volatility 3 — the standard memory-analysis framework
vol -f memory.raw windows.pslist      # running processes
vol -f memory.raw windows.netscan     # network connections (find the C2)
vol -f memory.raw windows.malfind     # injected / hidden code
```

Memory holds things disk never does: decrypted data, injected code, live network connections, and processes that deleted themselves from disk.

### 2. Disk forensics

File carving (recovering deleted files from unallocated space), timeline analysis, and examining artifacts like `$MFT`, prefetch, and browser history with **Autopsy** / **The Sleuth Kit**.

### 3. Windows Registry forensics

The registry records an enormous amount: USB devices ever plugged in, programs run (UserAssist), recently opened files, persistence mechanisms. My own [windows-registry-forensics lab](https://github.com/mizazhaider-ceh/windows-registry-forensics-incident-response-lab) walks a real example.

### 4. Log & event analysis

Windows Event Logs tell the story of logons, process creation, and service installs. My own [windows-events-forensics lab](https://github.com/mizazhaider-ceh/windows-events-forensics-incident-response-lab) covers this end to end.

## 🛠️ Free Tools

| Tool | Domain |
| --- | --- |
| [Volatility 3](https://github.com/volatilityfoundation/volatility3) | Memory forensics — the standard |
| [Autopsy](https://www.autopsy.com/) / [The Sleuth Kit](https://www.sleuthkit.org/) | Disk forensics, free GUI + CLI |
| [Eric Zimmerman's Tools](https://ericzimmerman.github.io/) | Free, best-in-class Windows artifact parsers (registry, prefetch, MFT) |
| [Wireshark](https://www.wireshark.org/) | Network forensics from packet captures |
| [CyberChef](https://gchq.github.io/CyberChef/) | Decode/deobfuscate recovered artifacts |

## 📚 Free Learning & Labs

| Resource | Why it matters |
| --- | --- |
| [DFIR.training](https://www.dfir.training/) | Free hub of DFIR challenges, tools, and resources |
| [Digital Corpora](https://digitalcorpora.org/) | Free realistic disk/memory images for practice |
| [Blue Team Labs Online](https://blueteamlabs.online/) | Free-tier defensive/forensics challenges |
| My Howest labs: [registry](https://github.com/mizazhaider-ceh/windows-registry-forensics-incident-response-lab) · [events](https://github.com/mizazhaider-ceh/windows-events-forensics-incident-response-lab) | Real walkthroughs I wrote |

## 💎 Why This Pairs With Offense

Doing forensics makes you a *far* better attacker, because you learn exactly what traces each technique leaves — and vice versa. The best red teamers understand blue, and this track is how you get there. It connects directly to [Malware Analysis](malware-analysis.md).

---
[← Back to Academy home](../README.md)
