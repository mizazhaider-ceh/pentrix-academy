![banner](https://capsule-render.vercel.app/api?type=rect&color=0:E67E22,100:9C4A0E&height=100&section=header&text=Bug%20Bounty%20Hunting&fontSize=32&fontColor=ffffff)

[← Back to Academy home](../README.md)

Turning the offensive skills in this Academy into actual reports, reputation, and payouts — legally, on programs that invite you to test.

> ⚠️ Only test targets that are **in scope** on a program you're enrolled in. "I found it on the internet" is never authorization. Reading a program's scope and rules of engagement is the first skill, not an afterthought.

## 🧠 What Bug Bounty Actually Is

Companies run programs that pay external researchers for responsibly-disclosed vulnerabilities, within a defined scope. It's legal hacking with a paycheck — but it's a long game: most beginners earn nothing for months, then everything clicks. The ones who make it treat it as a craft (methodology, note-taking, patience), not a lottery.

## 🗺️ The Hunter's Workflow

1. **Pick a program & read its scope** — what domains, what's out of scope, what's rewardable
2. **Recon wide** — enumerate the *full* attack surface (see [Dorks & OSINT](dorks.md) + [Network](network.md) recon)
3. **Pick one target & go deep** — read its [JavaScript](javascript-for-hackers.md), map every endpoint
4. **Test the high-value classes first** — IDOR/BOLA, auth flaws, SSRF (see [Web](web-pentesting.md))
5. **Confirm with a clean proof-of-concept** — reproducible, minimal, no collateral damage
6. **Write the report** — clear repro steps, real impact, a suggested fix

```bash
# a typical recon pipeline that finds what others miss
subfinder -d target.com -silent | httpx -silent | nuclei -t ~/nuclei-templates/
```

## 🏆 Where To Hunt (all free to join)

| Platform | Notes |
| --- | --- |
| [HackerOne](https://www.hackerone.com/) | The largest; start with its [Hacktivity](https://hackerone.com/hacktivity) to read disclosed reports |
| [Bugcrowd](https://www.bugcrowd.com/) | Second largest, plus free Bugcrowd University training |
| [Intigriti](https://www.intigriti.com/) | Strong in Europe, beginner-friendly |
| [YesWeHack](https://www.yeswehack.com/) | Global, free Dojo training |
| [Hacker101](https://www.hacker101.com/) | HackerOne's free course + CTF — **CTF points earn private program invites** |

## 📚 Free Learning

| Resource | Why it matters |
| --- | --- |
| [HackerOne Hacktivity](https://hackerone.com/hacktivity) | Read real disclosed reports — the fastest way to learn what actually pays |
| [Jason Haddix — Bug Hunter's Methodology](https://www.youtube.com/results?search_query=bug+hunters+methodology) | Free talks; the canonical recon/methodology mindset |
| [Bugcrowd University](https://www.bugcrowd.com/resources/levelup/) | Free, structured bug-bounty training |
| [NahamSec's content](https://www.youtube.com/@NahamSec) | Free, practical live hunting & recon |
| My [pentrix-arsenal](https://github.com/mizazhaider-ceh/pentrix-arsenal) | My own all-in-one bug bounty / recon automation framework |

## 💎 The Habits That Separate Earners

- **Automate recon, hunt manually.** Scanners find what everyone finds. The paydirt is in logic flaws only a human spots.
- **Specialize.** Pick one or two vuln classes and become genuinely excellent — a world-class IDOR hunter out-earns a jack-of-all-trades.
- **Read every disclosed report** on your target's program. Patterns repeat.

---
[← Back to Academy home](../README.md)
