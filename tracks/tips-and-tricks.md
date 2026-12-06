![banner](https://capsule-render.vercel.app/api?type=rect&color=0:20B2AA,100:12736D&height=100&section=header&text=Tips%20%26%20Tricks&fontSize=34&fontColor=ffffff)

[← Back to Academy home](../README.md)

The habits that separate someone who's done ten TryHackMe rooms from someone who can actually operate on an engagement. None of these are tools — they're discipline.

## 📝 Document As You Go, Not After

Keep running notes from the *first* command you run, not after you find something. Free tools: [Obsidian](https://obsidian.md/) or [CherryTree](https://www.giuspen.net/cherrytree/) — both free, both let you paste screenshots inline. A report written from memory after the fact is always worse than one assembled from real-time notes.

## 🔁 Enumerate Twice

The first enumeration pass tells you what's obviously there. The second pass — after you understand the target's stack — finds what you missed the first time because you didn't know what to look for yet. Most missed findings are enumeration gaps, not exploit-skill gaps.

## 🖥️ One `tmux` Session, One Engagement

Split panes by phase (recon / scanning / active exploitation / notes) instead of juggling terminal windows. If your SSH session drops, `tmux` keeps the session alive — you reattach instead of losing everything.

## 🎯 Read The Error Message Fully

The single most common beginner habit to break: seeing a stack trace or an error and skimming past it. Half of real-world findings (and debugging your own payloads) come from actually reading what the application told you.

## 🧠 Build A Payload Library You Understand

Don't just copy-paste from PayloadsAllTheThings — know *why* each payload works for the context it targets. A payload you understand, you can modify when the obvious one gets filtered. A payload you don't, you're stuck when it doesn't fire.

## 🗣️ Write The Report For The Reader, Not For Yourself

A finding needs: what it is, exactly how to reproduce it, what an attacker could actually do with it, and a fix. Severity should reflect real business impact, not just a CVSS number — this is the skill the [Reporting & Career](../README.md) side of this Academy exists to build.

---
[← Back to Academy home](../README.md)
