![banner](https://capsule-render.vercel.app/api?type=rect&color=0:117A65,100:0B5345&height=100&section=header&text=Scripting%20%26%20Code%20Analysis&fontSize=28&fontColor=ffffff)

[← Back to Academy home](../README.md)

Two sides of the same coin: writing code to automate your work, and reading code to find its vulnerabilities (SAST / secure code review).

## 🧠 Why Every Serious Hacker Codes

Tools cover the common cases. The edge — the bug nobody else found, the automation that checks 10,000 endpoints while you sleep — comes from writing your own. And reading code is often *faster* than black-box testing: if you have the source, the vulnerability is right there to be seen, not guessed at.

## 📝 Secure Code Review (SAST)

Reviewing source for vulnerabilities, manually and with tools. The highest-value pattern to internalize: **trace user input from source to sink.**

- **Source** — where untrusted input enters (a request parameter, a file, an env var)
- **Sink** — a dangerous function that input reaches (`eval`, a SQL query, `os.system`, `innerHTML`)
- **The bug** — a source reaching a sink with no sanitization in between

```bash
# Semgrep — free, fast, pattern-based static analysis across 30+ languages
semgrep --config=auto .

# find dangerous sinks manually
grep -rnE "(eval|exec|system|os\.popen|subprocess)" --include=*.py .
```

| Tool | What it does |
| --- | --- |
| [Semgrep](https://semgrep.dev/) | Free, excellent multi-language SAST with a huge community ruleset |
| [CodeQL](https://codeql.github.com/) | Free (for open source) — GitHub's semantic code-analysis engine; query code like a database |
| [Bandit](https://github.com/PyCQA/bandit) | Free Python-specific security linter |
| [gitleaks](https://github.com/gitleaks/gitleaks) / my [pentrix-secrets](https://github.com/mizazhaider-ceh/pentrix-secrets) | Find hardcoded secrets/keys in code |

My own [InternIntelligence-Secure-Code-Review](https://github.com/mizazhaider-ceh/InternIntelligence-Secure-Code-Review) walks a real vulnerable-Python review end to end.

## 🤖 Scripting For Automation

The languages that matter, and what each is for:

- **[Python](python-for-hackers.md)** — the default for tooling, exploits, and automation (full track →)
- **[JavaScript](javascript-for-hackers.md)** — essential for web/client-side work (full track →)
- **Bash** — glue for chaining tools and parsing output on Linux
- **PowerShell** — the same role on Windows, and an attacker's native tooling there

```bash
# the kind of one-liner that saves hours — pull live subdomains and probe them
subfinder -d target.com -silent | httpx -silent | nuclei -silent
```

## 📚 Free Learning

| Resource | Why it matters |
| --- | --- |
| [OWASP Code Review Guide](https://owasp.org/www-project-code-review-guide/) | Free, official methodology for secure code review |
| [Semgrep Academy / playground](https://semgrep.dev/playground) | Free — write and test SAST rules in the browser |
| [PortSwigger — writing Burp extensions](https://portswigger.net/burp/documentation/desktop/extensions) | Free — automate your own web testing |

---
[← Back to Academy home](../README.md)
