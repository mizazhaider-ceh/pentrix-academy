![banner](https://capsule-render.vercel.app/api?type=rect&color=0:138D75,100:0B5345&height=100&section=header&text=DevSecOps%20%26%20CI%2FCD&fontSize=30&fontColor=ffffff)

[← Back to Academy home](../README.md)

Building security *into* the development pipeline instead of bolting it on at the end — and attacking the pipeline itself, which has become a prime target.

## 🧠 Two Things At Once

DevSecOps is both a **defensive practice** (automated security checks in CI/CD so bugs never ship) and an **attack surface** (CI/CD pipelines run code with powerful credentials — compromise the pipeline and you often own production). This track covers both, because understanding each makes you better at the other.

## 🛡️ Shifting Security Left (defensive)

The idea: catch issues at commit time, not in production. A real pipeline layers these automated gates:

| Gate | Tool type | Free tool |
| --- | --- | --- |
| Secret scanning | Pre-commit | [gitleaks](https://github.com/gitleaks/gitleaks) / my [pentrix-secrets](https://github.com/mizazhaider-ceh/pentrix-secrets) |
| SAST (static analysis) | On push | [Semgrep](https://semgrep.dev/), [CodeQL](https://codeql.github.com/) |
| Dependency scanning (SCA) | On push | [Trivy](https://github.com/aquasecurity/trivy), [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) |
| Container scanning | On build | [Trivy](https://github.com/aquasecurity/trivy), [Grype](https://github.com/anchore/grype) |
| DAST (running-app scan) | On deploy | [OWASP ZAP](https://www.zaproxy.org/) baseline scan |
| IaC scanning | On push | [Checkov](https://www.checkov.io/), [tfsec](https://github.com/aquasecurity/tfsec) |

```yaml
# a Semgrep gate in a GitHub Actions workflow — fails the build on new findings
- name: SAST
  run: semgrep ci --config auto
```

## ⚔️ Attacking The Pipeline (offensive)

CI/CD compromise is a top-tier supply-chain attack. The classes to understand:

- **Poisoned pipeline execution (PPE)** — inject malicious build steps via a pull request
- **Leaked CI secrets** — tokens/keys exposed in logs or accessible to untrusted PRs
- **Dependency confusion / typosquatting** — publish a malicious package the build pulls in
- **Over-permissioned CI tokens** — a build token that can push to prod or read all secrets

## 📚 Free Learning

| Resource | Why it matters |
| --- | --- |
| [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/) | Free, structured practice reference |
| [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/) | Free — the attack classes above, in depth |
| [Semgrep Academy](https://semgrep.dev/learn) | Free SAST learning + rule-writing |
| [SLSA framework](https://slsa.dev/) | Free — the supply-chain integrity standard |

## 💎 The Career Angle

"Security engineer who can build pipelines" is one of the best-paid, most in-demand roles in the field — it blends the [Scripting & Code Analysis](scripting-and-code-analysis.md), [Cloud](cloud-and-api-security.md), and [Container](container-kubernetes.md) tracks into something companies urgently need.

---
[← Back to Academy home](../README.md)
