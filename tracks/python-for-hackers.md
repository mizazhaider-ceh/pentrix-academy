![banner](https://capsule-render.vercel.app/api?type=rect&color=0:3776AB,100:FFD343&height=100&section=header&text=Python%20for%20Hackers&fontSize=32&fontColor=ffffff)

[← Back to Academy home](../README.md)

Python is the lingua franca of offensive tooling — Impacket, pwntools, most exploits, and most custom automation are Python. This track is about writing it *as a hacker*, not as a web developer.

## 🧠 Why Python Specifically

It's fast to write, has a library for everything security-related, and runs everywhere. When you need a tool that doesn't exist yet, you'll reach for Python — and most of this Academy's own [pentrix-* tools](https://github.com/mizazhaider-ceh?tab=repositories) are written in it.

## 🧰 The Security Standard Library

| Library | What you'll use it for |
| --- | --- |
| `requests` / `httpx` | HTTP — the backbone of every web tool |
| `socket` | Raw network connections — port scanners, banner grabbers, reverse shells |
| `scapy` | Craft and dissect packets at any layer — custom scanning, sniffing, spoofing |
| `pwntools` | Exploit development — see the [Exploitation track](exploitation.md) |
| `impacket` | Windows/AD protocols — see the [AD track](active-directory.md) |
| `BeautifulSoup` / `lxml` | Parse HTML/XML from scraped responses |
| `paramiko` | SSH automation |

## 🔧 Build These, In Order

The classic skill-building ladder — each teaches a core concept:

```python
# 1. a threaded port scanner (teaches sockets + concurrency)
import socket
from concurrent.futures import ThreadPoolExecutor

def scan(port):
    with socket.socket() as s:
        s.settimeout(1)
        if s.connect_ex(("10.10.10.10", port)) == 0:
            print(f"[+] {port} open")

with ThreadPoolExecutor(max_workers=200) as ex:
    ex.map(scan, range(1, 65536))
```

2. **A directory brute-forcer** — teaches HTTP + wordlist handling (then compare yours to `ffuf`)
3. **A subdomain enumerator** — teaches DNS + API consumption (my [pentrix-recon](https://github.com/mizazhaider-ceh/pentrix-recon) is a reference)
4. **A hash cracker** — teaches `hashlib` + the structure of password attacks
5. **A simple reverse shell** — teaches sockets + process I/O (understand what `revshells.com` generates)

Learn by rebuilding tools you already use — you'll understand them far better than you ever would just running them.

## 📚 Free Learning

| Resource | Why it matters |
| --- | --- |
| [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) | Free online book — the best general Python starting point |
| ["Black Hat Python" concepts](https://nostarch.com/black-hat-python2E) | The standard text for offensive Python (buy the book; its concepts are referenced everywhere free) |
| [TryHackMe: Python for pentesters](https://tryhackme.com/) | Free guided rooms applying Python to security |
| [freeCodeCamp Python](https://www.freecodecamp.org/learn/scientific-computing-with-python/) | Free, full, hands-on fundamentals |

## 💡 Tip

Read the source of the Python tools you already run (Impacket, your favorite recon tool, my pentrix-* repos). Reading real security code teaches patterns no tutorial does — and it's how you'll learn to contribute to, and eventually write, tools of your own.

---
[← Back to Academy home](../README.md)
