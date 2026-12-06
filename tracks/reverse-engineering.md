![banner](https://capsule-render.vercel.app/api?type=rect&color=0:515A5A,100:2C3333&height=100&section=header&text=Reverse%20Engineering&fontSize=32&fontColor=ffffff)

[← Back to Academy home](../README.md)

Reading compiled programs you don't have source for — understanding their logic, finding their bugs, and defeating their protections. The deepest technical skill in this Academy.

> ⚠️ Reverse-engineer only software you're licensed to analyze, open-source binaries, the free crackmes below, or targets in an authorized engagement. RE of commercial software can violate its license.

## 🧠 What RE Actually Is

A compiler turns human-readable source into machine code. Reverse engineering runs that backwards — enough to understand what the program does — using a **disassembler** (machine code → assembly) and a **decompiler** (assembly → approximate C). You'll never recover the original source exactly, but you can recover the *logic*, and that's enough to find vulnerabilities, understand malware, or write an exploit.

## 🪜 The Learning Ladder

1. **x86-64 assembly basics** — registers, the stack, calling conventions, control flow
2. **Static RE** — read a binary in a disassembler without running it
3. **Dynamic RE** — step through it live in a debugger, watching registers and memory
4. **Crackmes** — purpose-built RE puzzles (find the password, bypass the check)
5. **Real targets** — malware (see [Malware Analysis](malware-analysis.md)) or vuln research on open-source binaries

## 🔬 Static vs Dynamic

```bash
# Static: open in Ghidra, let its decompiler reconstruct C-like pseudocode,
# then rename variables/functions as you understand them (this is 80% of RE work)

# Dynamic: step through live
gdb ./binary
break main
run
info registers        # watch what's in the CPU at each step
x/20x $rsp            # examine the stack
```

Static shows you the *whole* structure; dynamic shows you what *actually* happens with real input (crucial when code is obfuscated or self-modifying). Real RE flips between both constantly.

## 🛠️ Free Tools

| Tool | Role |
| --- | --- |
| [Ghidra](https://ghidra-sre.org/) | **Free NSA disassembler + decompiler — the best free RE suite in existence**, rivals paid IDA Pro |
| [Cutter](https://cutter.re/) + [Rizin](https://rizin.re/) | Free, modern open-source RE platform |
| [x64dbg](https://x64dbg.com/) | Free Windows debugger built for RE |
| [GDB + GEF/pwndbg](https://github.com/hugsy/gef) | Free Linux debugging, exploit-dev-friendly |
| [dogbolt.org](https://dogbolt.org/) | Free — compare several decompilers' output side by side in the browser |

## 📚 Free Learning & Practice

| Resource | Why it matters |
| --- | --- |
| [crackmes.one](https://crackmes.one/) | A huge free library of RE puzzles by difficulty |
| [Microcorruption](https://microcorruption.com/) | Free, in-browser embedded-RE CTF — brilliant and addictive |
| [pwn.college](https://pwn.college/) | Its RE dojos are university-grade and free |
| [OpenSecurityTraining2](https://ost2.fyi/) | Free, deep courses on assembly, architecture, and RE |
| [RPISEC Modern Binary Exploitation](https://github.com/RPISEC/MBE) | Free, full university course materials |

## 💎 Where This Leads

RE is the foundation under malware analysis, exploit development, and vulnerability research. It's the skill that produces CVEs and the one that's hardest to fake — which is exactly why it's so valuable on a CV.

---
[← Back to Academy home](../README.md)
