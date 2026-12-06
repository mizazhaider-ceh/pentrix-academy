![banner](https://capsule-render.vercel.app/api?type=rect&color=0:633974,100:3B2248&height=100&section=header&text=Web3%20%26%20Smart%20Contract%20Security&fontSize=24&fontColor=ffffff)

[← Back to Academy home](../README.md)

Security auditing for blockchain — smart contracts and DeFi, where a single bug can mean millions lost instantly and irreversibly, and where bug bounties are the largest in the entire industry.

> ⚠️ Audit code on testnets, in the labs below, or in authorized engagements/bounty programs. Exploiting a live contract to drain funds is theft, full stop — regardless of whether the bug was "their fault."

## 🧠 Why Web3 Security Is Extreme

Smart contracts are immutable once deployed, public (anyone can read and probe them), and directly control money. There's no "patch it tomorrow" — a bug is permanent and instantly exploitable by anyone. This makes auditing both incredibly high-stakes and incredibly well-paid: platforms like Immunefi list bounties up to **seven figures** for critical DeFi bugs.

## 🔑 The Signature Vulnerability Classes

| Class | What it is |
| --- | --- |
| **Reentrancy** | A contract calls out to another, which calls back in before state updates — the classic "The DAO" hack |
| **Integer overflow/underflow** | Arithmetic wrapping around (mitigated in modern Solidity, still appears) |
| **Access control flaws** | Missing `onlyOwner`-style checks on sensitive functions |
| **Oracle manipulation** | Feeding a contract a fake price to drain it |
| **Flash-loan attacks** | Borrowing huge uncollateralized sums within one transaction to manipulate markets |
| **Front-running / MEV** | Exploiting transaction ordering in the mempool |

## 🛠️ Tools

| Tool | Role |
| --- | --- |
| [Foundry](https://github.com/foundry-rs/foundry) | Free — the modern Solidity dev/test/fuzzing framework |
| [Slither](https://github.com/crytic/slither) | Free — static analysis for Solidity (Trail of Bits) |
| [Echidna](https://github.com/crytic/echidna) | Free — smart-contract fuzzer |
| [Mythril](https://github.com/Consensys/mythril) | Free — symbolic-execution security analyzer |
| [Remix IDE](https://remix.ethereum.org/) | Free, browser-based Solidity IDE for quick testing |

## 📚 Free Learning & Labs

| Resource | Why it matters |
| --- | --- |
| [Ethernaut](https://ethernaut.openzeppelin.com/) | **The best free way to learn smart-contract hacking** — a gamified wargame by OpenZeppelin |
| [Damn Vulnerable DeFi](https://www.damnvulnerabledefi.xyz/) | Free — DeFi-specific attack challenges |
| [Capture the Ether](https://capturetheether.com/) | Free Ethereum security challenges |
| [secureum.xyz / Secureum Mind Maps](https://secureum.xyz/) | Free, deep audit-focused study material |
| [Immunefi](https://immunefi.com/) | The largest Web3 bug-bounty platform — industry-leading payouts |

## 💎 The Opportunity

Web3 security has the widest gap between demand and skilled auditors of anywhere in this Academy, and the highest bounties. If you already have the [Code Analysis](scripting-and-code-analysis.md) mindset, learning Solidity auditing is one of the highest-leverage moves available — pure skill, no credentials gatekeeping, bounties paid on merit.

---
[← Back to Academy home](../README.md)
