![banner](https://capsule-render.vercel.app/api?type=rect&color=0:3DDC84,100:1E8449&height=100&section=header&text=Mobile%20Pentesting&fontSize=34&fontColor=ffffff)

[← Back to Academy home](../README.md)

Android and iOS security testing — static analysis, dynamic instrumentation, and the one methodology document that covers both properly for free.

## 📚 The Core Free Methodology

| Resource | Why it matters |
| --- | --- |
| [OWASP MASTG (Mobile App Security Testing Guide)](https://mas.owasp.org/MASTG/) | Free, official, the mobile equivalent of the WSTG — maps to the MASVS standard |
| [OWASP MASTG's own Crackmes](https://mas.owasp.org/MASTG/tools/) | Free, built-in practice targets matched to the guide's own chapters |

## 🛠️ Tools

| Tool | What it does |
| --- | --- |
| [MobSF (Mobile Security Framework)](https://github.com/MobSF/Mobile-Security-Framework-MobSF) | Free — automated static + dynamic analysis for Android and iOS, with full reports |
| [APKTool](https://apktool.org/) | Free — decompiles/rebuilds Android APKs |
| [Frida](https://frida.re/) | Free — dynamic instrumentation; hook functions at runtime on a real device or emulator |
| [AndroL4b](https://github.com/sh4hin/Androl4b) | Free — a prebuilt Android pentesting VM |

## 🧪 Practice

[Hacker101's Mobile Hacking course](https://www.hacker101.com/) (free) is a solid guided start; after that, run MobSF against deliberately vulnerable sample apps (many are linked from the MASTG tools page) before touching a real authorized target.

## 💎 My Own Tool

[apk-security-pipeline](https://github.com/mizazhaider-ceh/apk-security-pipeline) — one command that security-checks an Android app and explains every step, built as a companion to this track.

---
[← Back to Academy home](../README.md) · [Next: Cloud & API track →](cloud-and-api-security.md)
