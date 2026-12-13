# middle.network Perimeter Guard

Official zero-YAML native GitHub App published by **middle.network** (`middle-dot-network`) for outside-in **Cyber Security**, **Resilience**, and **Availability** verification on Pull Requests and Deployments.

- **Install GitHub App:** https://github.com/apps/middle-network-perimeter-guard
- **Official Documentation:** https://middle.network/developers/github/
- **API & Health Check Suite:** https://middle.network/developers/

---

## Why Perimeter Guard?

Internal code scanners (SAST, SCA, CSPM) check your code and declared cloud templates, but real breaches and outages regularly happen at the **public internet boundary**: typosquatted webhook domains, dangling cloud CNAMEs after teardowns, missing trailing dots in BIND zones, expiring domains, dropped CSP/HSTS headers, and continent-specific WAF geo-blocks.

**Perimeter Guard** catches those regressions automatically with:
- **Zero workflow YAML** across repositories
- **Zero CI secrets or runner minutes**
- **Zero stored source code** (only public hostnames and relevant config diffs are inspected in memory)
- **Silent green Check Runs** (inline PR annotations only when a real warning or failure is found)

---

## What It Checks

### 1. Pull Request Diff Screening (`pull_request`)

Inspects added lines in relevant infrastructure, DNS, web, and config files (`*.tf`, `*.bicep`, `*.zone`, `.env*`, `nginx*.conf`, `Caddyfile`, `vercel.json`, `netlify.toml`, `robots.txt`, YAML/JSON manifests):

| Check | Pillar | What It Catches |
| :--- | :--- | :--- |
| **Domain Age** | Cyber Security | Newly registered domains (`< 30d` default) indicating typosquats, lookalike SaaS domains, or unvetted vendors. |
| **Domain Expiry** | Resilience & Availability | Hardcoded domains expiring within 30 days (production outage and drop-catch hijack risk). |
| **Subdomain Takeovers** | Cyber Security | Claimable dangling cloud CNAMEs left behind after teardowns. |
| **DNSBL & 100+ Threat Lists** | Cyber Security | Newly added public hostnames listed on active malware, phishing, or spam blocklists. |
| **BIND / DNS Zone Linting** | DNS Resilience | Missing trailing dots, apex CNAME collisions, and invalid TTLs before cutover. |
| **Authoritative DNS & DNSSEC** | Availability | Single-nameserver SPOFs, SOA serial drift, and broken DNSSEC chains (`SERVFAIL` hazard). |
| **SPF & DMARC Drift** | Email Resilience | Mail-config changes pushing SPF past RFC 7208's 10-lookup ceiling or weakening DMARC. |
| **`robots.txt` Crawl Guard** | Availability & SEO | Accidental blanket `Disallow: /` or `Disallow: /*?` rules blocking cache-busted assets and favicons. |

### 2. Post-Deploy Outside-In Verification (`deployment_status`)

Automatically triggers whenever Vercel, Netlify, GitHub Pages, Cloudflare Pages, or GitHub Actions marks a deployment `success` with an `environment_url`:

| Check | Pillar | What It Catches |
| :--- | :--- | :--- |
| **Global Reachability** | Availability | Confirms the deployed URL responds cleanly from outside your network. |
| **6-Continent WAF Geoblock** | Availability | Catches accidental country-level HTTP 403/429 WAF blocks while home regions stay 200 OK. |
| **Redirect Chain & Loops** | Resilience | Detects redirect loops, broken HTTP-to-HTTPS hops, or unexpected destination hosts. |
| **TLS Certificate & Expiry** | Resilience & Cyber | Verifies chain validity and warns when short-lived certificates drop below 14 days remaining. |
| **Security Headers (CSP / HSTS)** | Cyber Security | Flags stripped `Content-Security-Policy` or HSTS headers immediately after deploy. |
| **Hostile Payload Scan** | Cyber Security | Scans 18 families of hostile headers, hidden IP iframes, and page injections safely. |
| **DNS Health & DNSSEC** | Resilience | Confirms live authoritative DNS and DNSSEC integrity on the deployed domain. |

---

## Optional Configuration (`.middle-network.yml`)

Zero configuration is required. To customize thresholds, domain allowlists, or check toggles in any repository, copy [`.middle-network.example.yml`](./.middle-network.example.yml) to `.middle-network.yml` at the repository root.

---

## Least-Privilege Permissions & Privacy

| Permission | Access | Purpose |
| :--- | :--- | :--- |
| `checks` | Read & write | Publish native GitHub Check Runs and inline line-level PR annotations. |
| `pull_requests` | Read-only | Inspect added lines in changed config, IaC, DNS zone, and `robots.txt` diffs in memory. |
| `deployments` | Read-only | Receive `deployment_status` events and read the deployed environment URL. |
| `statuses` | Read & write | Publish optional commit status indicators alongside Check Runs. |
| `contents` | Read-only | Read optional `.middle-network.yml`, BIND `.zone` files, and `robots.txt`. |

- **No write access to source code or branches** is ever requested.
- Private IPs, `localhost`, `.local`, `.internal`, template placeholders (`${HOST}`), and lockfiles are ignored automatically.
- All webhooks are verified with timing-safe `HMAC-SHA256` (`X-Hub-Signature-256`) and deduplicated by delivery ID.

---

## Official `middle-dot-network` Ecosystem

- **GitHub App:** [middle-dot-network/perimeter-guard](https://github.com/middle-dot-network/perimeter-guard) ([Docs](https://middle.network/developers/github/))
- **Hosted MCP Server:** [middle-dot-network/mcp](https://github.com/middle-dot-network/mcp) ([Docs](https://middle.network/developers/mcp/))
- **Agent Plugin & Skills:** [middle-dot-network/agent-plugin](https://github.com/middle-dot-network/agent-plugin)
- **Verified n8n Community Node:** [middle-dot-network/n8n-nodes-middle-network](https://github.com/middle-dot-network/n8n-nodes-middle-network) ([Docs](https://middle.network/developers/n8n/))

## License

MIT - see [LICENSE](./LICENSE).
