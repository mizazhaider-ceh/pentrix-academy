![banner](https://capsule-render.vercel.app/api?type=rect&color=0:7D6608,100:4D3F02&height=100&section=header&text=IoT%20%26%20Hardware%20Hacking&fontSize=28&fontColor=ffffff)

[← Back to Academy home](../README.md)

Where software security meets the physical world: routers, cameras, smart devices, and the chips inside them. A growing, under-served niche — most hackers never touch it, which is exactly why it's valuable.

> ⚠️ Hack only hardware you own. Opening and probing a device you don't own (or that's leased/under warranty) can be illegal and will void warranties. Buy cheap second-hand IoT devices to practice.

## 🧠 Why Hardware Is Different

An IoT device is a tiny computer you can hold. Its security often lags years behind the web — default credentials, unencrypted firmware, debug ports left enabled, secrets baked into the chip. The attack surface spans **firmware** (software), **network** (its services), and **physical** (the board itself). Mastering all three is rare and well-paid.

## 🔬 The Three Attack Surfaces

### 1. Firmware analysis (start here — no special hardware needed)

```bash
# extract a firmware image's filesystem — secrets and configs often sit in plaintext
binwalk -e firmware.bin

# then grep the extracted filesystem for the usual treasure
grep -rniE "password|api_key|private" _firmware.bin.extracted/
```

### 2. Network services

The device runs a web admin panel, telnet/SSH, UPnP, MQTT — enumerate exactly like the [Network](network.md) and [Web](web-pentesting.md) tracks, but expect worse security and more default creds.

### 3. Physical / chip level (needs cheap hardware)

- **UART** — a serial debug console, often an open root shell on four unlabeled pads
- **JTAG/SWD** — chip debug interface; dump firmware straight off the flash
- **SPI flash dumping** — clip onto the memory chip and read it directly

## 🛠️ Tools

| Tool | Role |
| --- | --- |
| [binwalk](https://github.com/ReFirmLabs/binwalk) | Firmware extraction & analysis — free, the starting point |
| [Firmware Analysis Toolkit / FAT](https://github.com/attify/firmware-analysis-toolkit) | Emulate firmware without the physical device |
| [Ghidra](https://ghidra-sre.org/) | Reverse-engineer extracted binaries (see [RE track](reverse-engineering.md)) |
| Bus Pirate / cheap USB-UART adapter | ~$10–30 hardware for serial/SPI/JTAG |
| [flashrom](https://www.flashrom.org/) | Read/write SPI flash chips directly |

## 📚 Free Learning

| Resource | Why it matters |
| --- | --- |
| [OWASP IoT Top 10](https://owasp.org/www-project-internet-of-things-top-10/) | Free — the vocabulary of IoT weaknesses |
| [OWASP Firmware Security Testing Methodology (FSTM)](https://github.com/scriptingxss/owasp-fstm) | Free, structured firmware-testing methodology |
| [IoTGoat](https://github.com/OWASP/IoTGoat) | Free deliberately-vulnerable IoT firmware to practice on |
| [Hardware Hacking resources on Hacker101](https://www.hacker101.com/) | Free intro material |

## 💎 Why It's Worth It

IoT/hardware is where web security was 15 years ago — low-hanging fruit everywhere, and far fewer researchers competing. Firmware analysis alone (no hardware purchase) can find real CVEs, making it one of the most accessible paths to a published vulnerability.

---
[← Back to Academy home](../README.md)
