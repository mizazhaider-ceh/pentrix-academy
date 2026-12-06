![banner](https://capsule-render.vercel.app/api?type=rect&color=0:4285F4,100:1A56C4&height=100&section=header&text=Dorks%20%26%20OSINT&fontSize=34&fontColor=ffffff)

[← Back to Academy home](../README.md)

Dorking is just advanced search-operator usage — across five different search engines, each indexing a different slice of the internet. A few operators get deprecated every year (Google retired `cache:` and `related:`), so treat any static list, including this one, as a starting point, not gospel — the live collections linked below are updated far more often than a markdown file can be.

## 🔍 Google Dorking — Operators Still Working

| Operator | Finds |
| --- | --- |
| `site:` | Results limited to one domain |
| `filetype:` / `ext:` | Specific file types (`filetype:pdf`, `filetype:env`) |
| `intitle:` | Pages with a word in the `<title>` |
| `inurl:` | Pages with a word in the URL path |
| `intext:` | Pages containing a word in the body |
| `"index of"` | Exposed open directory listings |

**Free references:** [Google Hacking Database (GHDB)](https://www.exploit-db.com/google-hacking-database) (exploit-db's canonical, actively maintained dork database), [SANS Google Hacking and Defense Cheat Sheet](https://www.sans.org/posters/google-hacking-and-defense-cheat-sheet/) (free PDF, covers both attack and defense).

## 🛰️ Shodan Dorking

Free tier gets you an API key and real search. Favorite filters: `product:`, `port:`, `org:`, `country:`, `vuln:` (CVE-tagged results). Official, authoritative reference: [Shodan's own filter documentation](https://www.shodan.io/search/filters).

## 🌐 Censys & GitHub Dorking

| Resource | Why it matters |
| --- | --- |
| [awesome-censys-queries](https://github.com/Simpleyyt/awesome-censys-queries) | Free, community-maintained Censys query collection |
| GitHub's own [code search syntax](https://docs.github.com/en/search-github/searching-on-github/searching-code) | Official docs — searching for leaked keys/secrets in public repos the legal way |

## 🧭 The Meta-List

[cipher387/Dorks-collections-list](https://github.com/cipher387/Dorks-collections-list) — a free, actively maintained index of dork collections across Google, Shodan, Censys, GitHub, VirusTotal, BinaryEdge, and more. This is the one link in this whole file worth bookmarking over everything else.

## 🕵️ OSINT, Beyond Dorking

| Resource | Why it matters |
| --- | --- |
| [OSINT Framework](https://osintframework.com/) | Free, categorized map of every OSINT tool that matters |
| [theHarvester](https://github.com/laramies/theHarvester) | Free, open-source email/subdomain/host OSINT |
| [Recon-ng](https://github.com/lanmaster53/recon-ng) | Free, open-source recon framework |

> ⚠️ Dorking and OSINT are passive by nature, but what you do with the result (accessing a system you find) is not automatically authorized just because Google indexed it. The same scope rules apply.

---
[← Back to Academy home](../README.md) · [Next: Free Certifications →](free-certifications.md)
