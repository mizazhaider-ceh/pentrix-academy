![banner](https://capsule-render.vercel.app/api?type=rect&color=0:2471A3,100:154360&height=100&section=header&text=Container%20%26%20Kubernetes&fontSize=30&fontColor=ffffff)

[← Back to Academy home](../README.md)

Modern infrastructure runs in containers orchestrated by Kubernetes — and both introduce entirely new attack surfaces that classic pentesting never covered. A fast-growing, high-demand niche.

> ⚠️ Practice on clusters and containers you own or in the free labs below. Attacking shared or production clusters without authorization is the same as any other unauthorized access.

## 🧠 The New Attack Surface

A container is isolation, not a security boundary — and that distinction is where the attacks live. Misconfigure the isolation and a compromised container becomes a compromised *host*, which in a Kubernetes cluster can cascade into the whole environment. The skills: escaping containers, and abusing the orchestrator's own powerful API.

## 🐳 Container (Docker) Attacks

```bash
# the #1 misconfig: the docker socket mounted inside a container = instant host root
ls -la /var/run/docker.sock   # if this exists inside a container, it's game over

# privileged containers can escape to the host
# check your own capabilities
capsh --print

# enumerate an image's layers for secrets baked into the build
# (secrets in a deleted layer are still recoverable)
```

Classic container escapes: a mounted docker socket, `--privileged` mode, dangerous Linux capabilities (`CAP_SYS_ADMIN`), or host paths mounted into the container.

## ☸️ Kubernetes Attacks

```bash
# enumerate what your compromised pod's service account can do
kubectl auth can-i --list

# the crown jewels — can you read secrets or create privileged pods?
kubectl get secrets -A
```

Key classes: over-permissioned service accounts (RBAC), exposed etcd/kubelet/dashboard, secrets stored in plaintext, and pods that can mount the host filesystem or run privileged.

## 🛠️ Tools

| Tool | Role |
| --- | --- |
| [kube-hunter](https://github.com/aquasecurity/kube-hunter) | Free — hunts for Kubernetes weaknesses |
| [kube-bench](https://github.com/aquasecurity/kube-bench) | Free — checks a cluster against CIS benchmarks |
| [Peirates](https://github.com/inguardians/peirates) | Free — Kubernetes penetration-testing toolkit |
| [Trivy](https://github.com/aquasecurity/trivy) | Free — scans images for vulns & misconfigs (great for [DevSecOps](devsecops.md)) |
| [amicontained](https://github.com/genuinetools/amicontained) | Free — "what container am I in, and what can I do?" |

## 📚 Free Learning & Labs

| Resource | Why it matters |
| --- | --- |
| [Kubernetes Goat](https://madhuakula.com/kubernetes-goat/) | **Free, deliberately-vulnerable K8s cluster** — the best hands-on lab for this track |
| [KubeCon talks / Aqua blog](https://www.aquasec.com/blog/) | Free, current container-security research |
| [OWASP Docker Top 10](https://github.com/OWASP/Docker-Security) | Free container-security vocabulary |
| [HackTricks — Cloud/K8s](https://cloud.hacktricks.xyz/) | Free, deep per-attack reference |

## 💎 Why It's Hot

Almost every company is now "cloud-native," and almost none have enough people who can security-test Kubernetes. The supply/demand gap here is one of the widest in security — pairs naturally with the [Cloud & API](cloud-and-api-security.md) and [DevSecOps](devsecops.md) tracks.

---
[← Back to Academy home](../README.md)
