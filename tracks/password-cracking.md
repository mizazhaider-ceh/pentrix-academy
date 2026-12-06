![banner](https://capsule-render.vercel.app/api?type=rect&color=0:784212,100:4A280B&height=100&section=header&text=Password%20%26%20Credential%20Attacks&fontSize=24&fontColor=ffffff)

[← Back to Academy home](../README.md)

Credentials are the keys to everything. This track covers cracking captured hashes, attacking login systems, and — crucially — why it all works, so you can defend against it too.

> ⚠️ Crack only hashes you captured in an authorized engagement, your own lab, or a CTF. Online brute-forcing a login you don't own is unauthorized access.

## 🧠 Two Different Problems

- **Offline cracking** — you have a *hash* (from a dump, a capture, an engagement) and you crack it on your own hardware, as fast as your GPU allows. No rate limits.
- **Online attacks** — you're attacking a *live* login. Slow, noisy, rate-limited, lockout-prone — a completely different discipline.

Knowing which situation you're in dictates the whole approach.

## ⚡ Offline Cracking

```bash
# 1. identify the hash type first (my own tool, or hashid)
# https://github.com/mizazhaider-ceh/pentrix-hashid

# 2. straight dictionary attack
hashcat -m 0 hashes.txt rockyou.txt                    # -m 0 = MD5

# 3. dictionary + rules — the highest-value technique (mutates each word)
hashcat -m 1000 ntlm.txt rockyou.txt -r best64.rule    # -m 1000 = NTLM

# 4. mask attack for known patterns (e.g. 8 chars, ends in digits)
hashcat -m 0 hashes.txt -a 3 ?u?l?l?l?l?l?d?d
```

**The key insight:** raw brute force rarely works; **wordlists + rules** do. Real people pick `Summer2024!`, not `xK9#mP2$` — rule-based attacks model human password habits, which is why they crack most real hashes.

## 🔐 Online / Credential Attacks

| Attack | What it is |
| --- | --- |
| **Password spraying** | *One* common password against *many* accounts (avoids lockout) |
| **Credential stuffing** | Reusing creds leaked from other breaches |
| **Brute force** | Many passwords, one account (noisy, lockout-prone) |

My own tools here: [Auth-Hunter](https://github.com/mizazhaider-ceh/Auth-Hunter) and [Fast-Brute](https://github.com/mizazhaider-ceh/Fast-Brute) (HTTP login attacks), and [NetExec](https://github.com/Pennyw0rth/NetExec) for spraying across a domain ([AD track](active-directory.md)).

## 🛠️ Tools & Wordlists

| Resource | Role |
| --- | --- |
| [hashcat](https://hashcat.net/hashcat/) | GPU cracking — the standard |
| [John the Ripper](https://www.openwall.com/john/) | CPU cracking, huge format support |
| [SecLists](https://github.com/danielmiessler/SecLists) | `rockyou.txt` and every other wordlist |
| [hashcat rules](https://github.com/hashcat/hashcat/tree/master/rules) | `best64`, `OneRuleToRuleThemAll` — force-multipliers |
| [Hashes.com](https://hashes.com/) | Identify & look up already-cracked hashes |

## 🛡️ The Defensive Half

Everything above is why defenders must: use **slow** password hashes (bcrypt/argon2, not MD5/SHA1), enforce length over complexity, **salt** every hash, deploy MFA (kills credential stuffing), and ban known-breached passwords. You can only recommend these credibly once you've seen how fast the attacks are.

---
[← Back to Academy home](../README.md)
