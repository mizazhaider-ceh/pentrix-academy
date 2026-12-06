![banner](https://capsule-render.vercel.app/api?type=rect&color=0:FF9900,100:C97400&height=100&section=header&text=Cloud%20%26%20API%20Security&fontSize=32&fontColor=ffffff)

[← Back to Academy home](../README.md)

Modern attack surface increasingly lives here: misconfigured cloud buckets and IAM, and APIs with logic flaws classic scanners don't see.

## ☁️ Cloud Security — Free CTFs

| Resource | Why it matters |
| --- | --- |
| [flAWS.cloud](http://flaws.cloud/) | Free — the original AWS misconfiguration CTF, by Scott Piper. Levels teach real S3/IAM mistakes |
| [flAWS2.cloud](http://flaws2.cloud/) | Free — the sequel, with both an attacker and a defender track |
| [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) | Free tool, "Vulnerable by Design" AWS deployment — **note: the AWS resources it deploys are billed to you**, use a dedicated low-spend account |
| [CloudFoxable](https://github.com/BishopFox/cloudfoxable) | Free — a gamified sandbox combining CloudGoat/flaws-style scenarios |

## 🔌 API Security — Free Methodology & Labs

| Resource | Why it matters |
| --- | --- |
| [OWASP API Security Top 10](https://owasp.org/www-project-api-security/) | Free, official — the vulnerability classes specific to APIs (BOLA, mass assignment, broken function-level auth) |
| [OWASP crAPI](https://owasp.org/projects/crapi/) | Free — "Completely Ridiculous API," built to hit every class above |
| [vAPI](https://github.com/roottusk/vapi) | Free — another vulnerable API to practice against, OWASP API Top 10-aligned |

## 💎 Underrated Pick

Most people treat cloud and API security as separate from "real" pentesting — they're not. A huge share of current bug bounty payouts are IDOR/BOLA in an API, or an S3 bucket a classic web scanner never even requests. This is where the money and the CVEs increasingly are.

---
[← Back to Academy home](../README.md) · [Next: AI Security track →](ai-security.md)
