<p align="left">
  <a href="https://middle.network/developers/github/">
    <img src="./assets/logo-512.png" alt="middle.network logo" width="64" height="64">
  </a>
</p>

# middle.network Perimeter Guard (GitHub App)

[![GitHub App](https://img.shields.io/badge/GitHub%20App-middle--network--perimeter--guard-222934?logo=github)](https://github.com/apps/middle-network-perimeter-guard)
[![Docs](https://img.shields.io/badge/Docs-middle.network%2Fdevelopers%2Fgithub-222934)](https://middle.network/developers/github/)
[![Zero YAML](https://img.shields.io/badge/Setup-Zero%20YAML%20%7C%20Zero%20Code%20Stored-059669)](https://middle.network/developers/github/#permissions)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

Official zero-YAML native **GitHub App** for **[middle.network](https://middle.network/)** - giving DevSecOps, SRE, and engineering teams automated outside-in **Cyber Security, Resilience, and Availability verification on Pull Requests and Deployments** covering **domain age & expiry (typosquatting & drop-catch prevention), unregistered/hijackable domains, punycode/IDN homograph spoofing, public IP screening (with explicit excluded private/reserved range callouts), edge security header & CORS diff checks, RFC 9116 `security.txt` validation, dangling CNAME subdomain takeovers, DNSBL & 100+ DNS threat blocklists, BIND/DNS zone linting, authoritative DNS & DNSSEC health, SPF/DMARC email auth drift, `robots.txt` crawlability guards, global reachability, 6-continent regional WAF geo-blocking, redirect chains, TLS certificate expiry, CSP/HSTS security headers, live crawler files, HTTP/2 & HTTP/3 protocol checks, and 18-family hostile payload checks**.

- **Install GitHub App (1-Click):** [github.com/apps/middle-network-perimeter-guard](https://github.com/apps/middle-network-perimeter-guard)
- **Link Your Account / Quotas:** [middle.network/account/api-keys/#apps](https://middle.network/account/api-keys/#apps)
- **Documentation:** [middle.network/developers/github/](https://middle.network/developers/github/)
- **Live Webhook Status:** [api.middle.network/api/integrations/github/status](https://api.middle.network/api/integrations/github/status)
- **Hosted MCP Server:** [middle-dot-network/mcp](https://github.com/middle-dot-network/mcp) ([Docs](https://middle.network/developers/mcp/))
- **Agent Plugin & 11 Skills:** [middle-dot-network/agent-plugin](https://github.com/middle-dot-network/agent-plugin)
- **Verified n8n Community Node:** [`n8n-nodes-middle-network`](https://github.com/middle-dot-network/n8n-nodes-middle-network) ([Docs](https://middle.network/developers/n8n/))

No GitHub Actions workflow YAML, CI secrets, or self-hosted probe infrastructure required. Install once across your organization to publish native **GitHub Check Runs**, **1-click "Run Deep Scan"** actions, and **inline line-level PR annotations** with Plain-English impact summaries and copy-ready technical fixes.

## Product Screenshots

| Pull Request Guard & Per-Element Accordions | Post-Deploy 10-Check Outside-In Matrix |
| :---: | :---: |
| ![Pull Request Cyber & Resilience Guard](./assets/screenshot-1-pr-annotations.png) | ![Post-Deploy Outside-In Verification](./assets/screenshot-2-post-deploy-matrix.png) |

![Zero-YAML Presets, Silent Green & Free Quotas](./assets/screenshot-3-zero-yaml-config.png)

## Safety & Design

- **Zero stored source code:** On pull requests, Perimeter Guard reads only added diff lines from relevant infrastructure, DNS, web, and config files (`*.tf`, `*.bicep`, `*.zone`, `.env*`, `nginx*.conf`, `Caddyfile`, `staticwebapp.config.json`, `vercel.json`, `netlify.toml`, `_headers`, `robots.txt`, `.well-known/security.txt`, YAML/JSON) in memory, extracts public hostnames and public IPs (explicitly excluding `localhost`, RFC 1918/private/documentation IP ranges, boilerplate spec/badge hosts, lockfiles, and template placeholders), and discards the diff immediately.
- **Silent green, loud red:** Passing pull requests receive a clean green Check Run with zero comment spam. Inline line-level annotations appear only when a real security, resilience, or availability issue is caught.
- **Plain-English + structured output:** Every extracted element gets its own expandable scorecard accordion linking directly to its saved outside-in test result.
- **Global outside-in perspective:** Post-deploy checks run from worldwide vantage points outside your cloud VPC and corporate NAT so regional WAF blocks, stale DNS caches, and stripped edge headers never slip through.

## What It Checks

### 1. Pull Request Diff Screening (`pull_request`)

| Check | Pillar | What It Catches |
| :--- | :--- | :--- |
| **Domain Age & Expiry** | Cyber + Availability | Newly registered domains (`< 30d` typosquats) and expiring domains (`< 30d` outage/drop-catch hazard). |
| **Unregistered Domain Check** | Cyber Security | Mistyped or unresolved domains that are unregistered and open for anyone to buy/hijack. |
| **Punycode / IDN Spoof Guard** | Cyber Security | `xn--` punycode and mixed-script homograph lookalike domains in URLs, webhooks, and configs. |
| **TLS Certificate & Expiry** | Resilience & Cyber | Verifies HTTPS certificate trust chain, TLS version, and warns before short-lived certificates expire. |
| **Security Headers (CSP / HSTS)** | Cyber Security | Grades browser security headers (HSTS, Content-Security-Policy, Frame/Referrer protections). |
| **Edge Header & CORS Diff Guard** | Cyber Security | Catches wildcard CORS + credentials, disabled/removed HSTS, and weakened CSP in edge/server config diffs. |
| **Public IP Screening & Exclusions** | Cyber + Network | Screens hardcoded public IPs via ASN/RPKI and DNSBLs while explicitly calling out RFC 1918/private/doc ranges as excluded. |
| **Subdomain Takeovers** | Cyber Security | Claimable dangling cloud CNAMEs left behind after resource teardowns. |
| **MX & IP Spam Blacklists** | Cyber & Deliverability | Checks domain mail servers and IPs against active spam DNSBLs. |
| **100+ DNS Threat Lists** | Cyber Security | Newly added public hostnames listed on active malware, phishing, or threat blocklists. |
| **Authoritative DNS & DNSSEC** | Availability | Single-nameserver SPOFs, SOA serial drift, and broken DNSSEC chains (`SERVFAIL` hazard). |
| **MX, SPF & DMARC Auth** | Email Resilience | Verifies MX routing, guards SPF against RFC 7208's 10-lookup limit, and checks DMARC enforcement. |
| **BGP Origin ASN & RPKI** | Network Security | Validates origin ASN ownership and RPKI ROA route integrity to flag RPKI-invalid routes. |
| **BIND / DNS Zone Linting** | DNS Resilience | Missing trailing dots, apex CNAME collisions, and invalid TTLs before cutover. |
| **`robots.txt` Crawl Guard** | Availability & SEO | Accidental blanket `Disallow: /` or `Disallow: /*?` rules blocking cache-busted assets and favicons. |
| **RFC 9116 `security.txt` Guard** | Cyber + Compliance | Expired timestamps, missing contacts, or invalid directives in modified `.well-known/security.txt` files. |

### 2. Post-Deploy Outside-In Verification (`deployment_status`)

Triggers automatically whenever Vercel, Netlify, GitHub Pages, Cloudflare Pages, or GitHub Actions marks a deployment `success` with an `environment_url`:

| Check | Pillar | What It Catches |
| :--- | :--- | :--- |
| **Global Reachability** | Availability | Confirms the deployed URL responds cleanly from outside your network. |
| **6-Continent WAF Geoblock** | Availability | Catches accidental country-level HTTP 403/429 WAF blocks while home regions stay 200 OK. |
| **Redirect Chain & Loops** | Resilience | Detects redirect loops, broken HTTP-to-HTTPS hops, or unexpected destination hosts. |
| **TLS Certificate & Expiry** | Resilience & Cyber | Verifies chain validity and warns when short-lived certificates drop below 14 days remaining. |
| **Security Headers (CSP / HSTS)** | Cyber Security | Flags stripped `Content-Security-Policy` or HSTS headers immediately after deploy. |
| **Hostile Payload Scan** | Cyber Security | Scans 18 families of hostile headers, hidden IP iframes, and page injections safely. |
| **Crawler Files** | Availability + Compliance | Confirms live `robots.txt`, `sitemap.xml`, `llms.txt`, and `security.txt` stay valid after deploy. |
| **HTTP/2, HTTP/3 & IPv6 Protocols** | Resilience + Speed | Verifies modern transport protocols and IPv6 reachability did not regress. |
| **DNS Health & DNSSEC** | Resilience | Confirms live authoritative DNS and DNSSEC integrity on the deployed domain. |

## Quotas & Account Linking

Installations start immediately with zero sign-up required. If a quota cap is reached, Perimeter Guard posts a polite `neutral` Check Run and **never blocks your PR merge**.

| Tier | Hourly Cap | Daily Cap | How to Unlock |
| :--- | ---: | ---: | :--- |
| **Signed-out trial (unlinked)** | `5/hr` | `10/day` | Default immediately on install |
| **Free account (linked)** | `30/hr` | `50/day` | [Register free & link installation](https://middle.network/account/api-keys/#apps) (no credit card) |
| **Pro plan** | `300/hr` | `2,500/day` | Linked to a Pro middle.network account |
| **Team plan** | `1,000/hr` | `10,000/day` | Linked to a Team middle.network account |

## Optional Configuration (`.middle-network.yml`)

Zero configuration is required (defaults to `preset: standard`). To choose a depth preset (`fast`, `standard`, or `deep`), customize domain allowlists, tune thresholds, or toggle any individual check in a repository, copy [`.middle-network.example.yml`](./.middle-network.example.yml) to `.middle-network.yml` at your repository root:

- `preset: fast` - passive DNS, domain age/expiry, takeover, and threat-list checks only
- `preset: standard` *(default)* - full domain health posture (`fast` + TLS certificate, Security Headers, MX/SPF/DMARC, and BGP Origin ASN & RPKI)
- `preset: deep` - complete outside-in sweep (`standard` + Redirect Chain, Hostile Payload Scan, MTA-STS, and Post-Quantum TLS readiness) - also runnable on demand via the 1-click **"Run Deep Scan"** button on any PR Check Run

## Least-Privilege Permissions

| Permission | Access | Purpose |
| :--- | :--- | :--- |
| `checks` | Read & write | Publish native GitHub Check Runs, 1-click Deep Scan actions, and inline line-level PR annotations. |
| `pull_requests` | Read-only | Inspect added lines in changed config, IaC, DNS zone, `robots.txt`, and `security.txt` diffs in memory. |
| `deployments` | Read-only | Receive `deployment_status` events and read the deployed environment URL. |
| `statuses` | Read & write | Publish optional commit status indicators alongside Check Runs. |
| `contents` | Read-only | Read optional `.middle-network.yml`, BIND `.zone` files, `robots.txt`, `security.txt`, and edge header configs. |

No write access to source code or branches is ever requested. All webhooks are verified with timing-safe `HMAC-SHA256` (`X-Hub-Signature-256`) and deduplicated by delivery ID.

## License

MIT - see [LICENSE](./LICENSE).
