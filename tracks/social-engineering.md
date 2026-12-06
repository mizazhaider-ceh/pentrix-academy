![banner](https://capsule-render.vercel.app/api?type=rect&color=0:A04000,100:6E2C00&height=100&section=header&text=Social%20Engineering&fontSize=32&fontColor=ffffff)

[← Back to Academy home](../README.md)

The human attack surface. Technology can be hardened; people are harder. Most real breaches start not with an exploit but with someone being convinced to click, call back, or hand over a code.

> ⚠️ **This is the most legally and ethically sensitive track in the Academy.** Social engineering a real person without explicit, written authorization (a signed engagement scope) is illegal and harmful. Everything here is for authorized awareness-training, red-team engagements with a signed SOW, and **defense** — teaching people to recognize these attacks. Never target individuals without consent.

## 🧠 Why People Are The Weakest Link

Firewalls don't get tired, rushed, or want to be helpful. People do. Social engineering exploits trust, authority, urgency, and fear — cognitive shortcuts everyone has. Understanding it is essential for defenders (to build awareness programs) and for authorized red teamers (who must test it realistically because real attackers will).

## 🎭 The Core Techniques (for recognition & authorized testing)

| Technique | How it works | The defense |
| --- | --- | --- |
| **Phishing** | Mass deceptive emails → credentials/malware | Awareness training, email filtering, MFA |
| **Spear phishing** | Targeted, personalized (uses [OSINT](dorks.md)) | Verify unexpected requests out-of-band |
| **Pretexting** | A fabricated scenario to build trust | Callback verification, "trust but verify" |
| **Vishing** | Phone-based deception | Never give codes/creds over inbound calls |
| **Baiting** | A tempting lure (a "lost" USB drive) | Don't plug in unknown devices |
| **MFA fatigue** | Spam push-prompts until someone approves | Number-matching MFA, train users to deny |

## 🛡️ The Defensive Program (where most of your value is)

The point of learning offense here is to **build better defense**:

- Run **authorized** phishing simulations and measure click rates over time
- Train with real recent examples (QR-code phishing, callback phishing, MFA fatigue)
- Build a reporting culture — reporting a suspicious email should be praised, never punished
- My own [Rhombix internship phishing-awareness work](https://github.com/mizazhaider-ceh/Intern-Rhombix-Technologies) is an example of this applied

## 🛠️ Tools (authorized engagements / awareness labs only)

| Tool | Purpose |
| --- | --- |
| [GoPhish](https://getgophish.com/) | Free, open-source authorized phishing-simulation framework |
| [SET (Social-Engineer Toolkit)](https://github.com/trustedsec/social-engineer-toolkit) | Free — classic SE testing toolkit, authorized use only |
| [theHarvester](https://github.com/laramies/theHarvester) | OSINT for *authorized* spear-phishing simulations |

## 📚 Free Learning

| Resource | Why it matters |
| --- | --- |
| [social-engineer.org](https://www.social-engineer.org/) | Free framework and podcast, the field's main hub |
| [SANS security-awareness resources](https://www.sans.org/security-awareness-training/) | Free posters and guidance for defenders |
| [CISA phishing guidance](https://www.cisa.gov/) | Free, official defensive material |

## 💎 The Real Lesson

The best social engineers are also the best teachers of defense. Framing this skill as "helping people not get fooled" is both the ethical use and, frankly, the more employable one — awareness-program design is a genuine career.

---
[← Back to Academy home](../README.md)
