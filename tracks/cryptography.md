![banner](https://capsule-render.vercel.app/api?type=rect&color=0:2C3E50,100:1A242F&height=100&section=header&text=Cryptography%20for%20Hackers&fontSize=28&fontColor=ffffff)

[← Back to Academy home](../README.md)

You don't need to invent cryptography — you need to recognize when it's used *wrong*, because broken crypto is everywhere and it's exploitable.

## 🧠 The Attacker's Angle On Crypto

Real-world crypto is almost never broken by attacking the math — it's broken by *misuse*: a weak mode, a reused nonce, a predictable key, a secret in the source, an "encryption" that's really just encoding. Your job isn't to be a cryptographer; it's to spot the implementation mistakes that make strong algorithms useless.

## 🔑 The Mistakes You'll Actually Find

| Mistake | Why it's exploitable |
| --- | --- |
| **ECB mode** | Identical plaintext blocks → identical ciphertext blocks (patterns leak) |
| **Reused IV/nonce** | Breaks stream ciphers and GCM entirely |
| **Weak/predictable keys** | Hardcoded, derived from a timestamp, or too short |
| **Padding oracle** | Error messages leak enough to decrypt without the key |
| **"Encryption" that's encoding** | Base64/hex/ROT13 mistaken for security |
| **Weak hashing for passwords** | MD5/SHA1 unsalted → instant rainbow-table/GPU cracking |
| **JWT `alg:none` or weak secret** | Forge tokens — see my [pentrix-jwt](https://github.com/mizazhaider-ceh/pentrix-jwt) |

## 🔍 First Moves When You See "Encrypted" Data

```bash
# is it actually encrypted, or just encoded? CyberChef's "Magic" detects most encodings instantly
# https://gchq.github.io/CyberChef/

# identify an unknown hash by length & charset — my own tool
# https://github.com/mizazhaider-ceh/pentrix-hashid

# crack a weak/unsalted hash
hashcat -m 0 hashes.txt rockyou.txt      # MD5
john --format=raw-sha1 hashes.txt        # SHA1 via John
```

## 🛠️ Tools

**[CyberChef](https://gchq.github.io/CyberChef/)** (the universal decode/analyze tool), **hashcat** / **John the Ripper** (cracking), **[pentrix-hashid](https://github.com/mizazhaider-ceh/pentrix-hashid)** (my hash identifier), **openssl** (inspect certs/keys from the CLI), **[pentrix-jwt](https://github.com/mizazhaider-ceh/pentrix-jwt)** (JWT weakness checking).

## 📚 Free Learning

| Resource | Why it matters |
| --- | --- |
| [CryptoHack](https://cryptohack.org/) | **The best free way to learn crypto by breaking it** — gamified, hands-on |
| [Cryptopals Challenges](https://cryptopals.com/) | Free, legendary set of "break real crypto" exercises |
| [The Cryptopals via Python](python-for-hackers.md) | Pairs perfectly with the Python track |
| [Dan Boneh's Crypto I (Coursera)](https://www.coursera.org/learn/crypto) | Free to audit — the theory, from Stanford |

## 💡 Tip

Whenever you see random-looking data in an engagement, your first question is "encoding or encryption?" CyberChef's Magic mode answers it in seconds — and more often than people expect, "encrypted" data is just base64 hiding something in plain sight.

---
[← Back to Academy home](../README.md)
