![banner](https://capsule-render.vercel.app/api?type=rect&color=0:1A5276,100:0E2F44&height=100&section=header&text=Threat%20Hunting%20%26%20Blue%20Team&fontSize=26&fontColor=ffffff)

[← Back to Academy home](../README.md)

The defenders' craft: proactively hunting for attackers already inside the network, building the detections that catch them, and running the SOC that watches it all. Every red teamer should understand it; every blue teamer lives it.

## 🧠 Assume Breach

Threat hunting starts from a different premise than prevention: assume the attacker is *already in*, and go looking for them, rather than waiting for an alert. It's hypothesis-driven — "if an attacker were doing X, what trace would it leave?" — then you go query the data for that trace.

## 🔭 The Detection Stack

| Layer | What it does | Free tool |
| --- | --- | --- |
| **Endpoint telemetry** | Records process/file/network activity | [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) (+ [SwiftOnSecurity config](https://github.com/SwiftOnSecurity/sysmon-config)) |
| **SIEM** | Aggregates & queries all logs | [Elastic / ELK](https://www.elastic.co/elastic-stack), [Wazuh](https://wazuh.com/) |
| **Detection rules** | Codify attacker behavior | [Sigma](https://github.com/SigmaHQ/sigma) (vendor-neutral rules) |
| **Network detection** | Flags malicious traffic | [Zeek](https://zeek.org/), [Suricata](https://suricata.io/) |
| **Threat intel** | Known-bad indicators | [MISP](https://www.misp-project.org/), [OpenCTI](https://www.opencti.io/) |

## 🎯 How A Hunt Actually Works

1. **Form a hypothesis** from [MITRE ATT&CK](https://attack.mitre.org/) — e.g. "an attacker used `rundll32` to execute code (T1218)"
2. **Query the telemetry** for that behavior in your SIEM
3. **Triage hits** — separate legitimate admin activity from malicious
4. **Write a detection** so next time it's automatic — a [Sigma rule](https://github.com/SigmaHQ/sigma)
5. **Feed it back** into the SOC's alerting

```
# the shape of a Sigma detection rule (YAML, converts to any SIEM's query language)
detection:
  selection:
    Image|endswith: '\rundll32.exe'
    CommandLine|contains: 'javascript:'
  condition: selection
```

## 📚 Free Learning & Labs

| Resource | Why it matters |
| --- | --- |
| [Blue Team Labs Online](https://blueteamlabs.online/) | Free-tier hands-on defensive challenges |
| [LetsDefend](https://letsdefend.io/) | Free-tier — a simulated SOC analyst experience |
| [DetectionLab](https://github.com/clong/DetectionLab) | Free — spins up a full detection/telemetry lab |
| [The DFIR Report](https://thedfirreport.com/) | Free — real intrusion walkthroughs, attacker-to-detection |
| [MITRE ATT&CK](https://attack.mitre.org/) + [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) | Test your own detections against real techniques |

## 💎 Pairs With Everything Offensive

This track is where the [Malware Analysis](malware-analysis.md), [Digital Forensics](digital-forensics.md), and [Red Teaming](red-teaming.md) tracks converge. Doing both offense and defense — attack in a lab, then detect your own attack — is the single best way to master either. That's the purple-team path, and it's the most future-proof skill set in security.

---
[← Back to Academy home](../README.md)
