# Security Skills

Skills for auditing code, finding leaked secrets, pentesting and reverse engineering.

[Back to all categories](README.md)

**Start here:** `trufflehog` for leaked keys, `security-audit-skill` for a review of your code.

> **Important:** the pentesting and offensive tools are only for systems you own or have written permission to test.

## Protecting your own code

| Skill | What it does | Use it when | Link | Status |
|---|---|---|---|---|
| security-audit-skill | Cloudflare's multi-phase security audit, with independently verified findings | Before you launch an app | [GitHub](https://github.com/cloudflare/security-audit-skill) | Saved |
| trufflehog | Finds and verifies leaked passwords, keys and tokens | Before you make a repo public | [GitHub](https://github.com/trufflesecurity/trufflehog) | Saved |
| bla | Hardens your shipped build against AI reverse-engineering | You're releasing an app and want to protect its code | [GitHub](https://github.com/qybaihe/bla) | Saved |

## Auditing AI agents

| Skill | What it does | Use it when | Link | Status |
|---|---|---|---|---|
| iFixAi | Tests whether an AI agent does what it's supposed to do (runs cost API usage) | You built an agent and want it checked | [GitHub](https://github.com/ifixai-ai/iFixAi) | Saved |

## Pentesting and offensive security

Authorised targets only.

| Skill | What it does | Use it when | Link | Status |
|---|---|---|---|---|
| anthropic-cybersecurity-skills | 800+ cybersecurity procedures mapped to MITRE, NIST and others. Community-made, **not** by Anthropic | You need the method for a specific security task | [GitHub](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | Saved |
| claude-red | 79 offensive-security skills, each for a specific attack surface | An authorised pentest or a CTF | [GitHub](https://github.com/SnailSploit/Claude-Red) | Saved |
| strix | AI pentesting tool that finds vulnerabilities in your app (needs Docker and an API key) | Testing your own app for holes | [GitHub](https://github.com/usestrix/strix) | Saved |
| PentAGI | Autonomous multi-agent pentesting platform (needs Docker and an API key) | A larger authorised pentest | [GitHub](https://github.com/vxcontrol/pentagi) | Saved |

## Reverse engineering and stealth tooling

| Skill | What it does | Use it when | Link | Status |
|---|---|---|---|---|
| REA | Reverse-engineers apps, from behaviour down to native binaries | Analysing a build you own | [GitHub](https://github.com/morluto/rea) | Saved |
| obscura | Headless (stealth) browser for AI agents and scraping | Automated browsing on sites you're allowed to test or scrape | [GitHub](https://github.com/h4ckf0r0day/obscura) | Saved |

## Security parts inside bigger packs

You already have these if you have the pack.

| Pack | Security part | Link |
|---|---|---|
| gstack | `/cso`, a security officer review | [GitHub](https://github.com/garrytan/gstack) |
| addy-agent-skills | `security-and-hardening` skill | [GitHub](https://github.com/addyosmani/agent-skills) |
| agency-agents | 12 security personas (architect, appsec, pentester, secops and more) | [GitHub](https://github.com/msitarzewski/agency-agents) |
| ECC | Security skills and rules, e.g. `rails-security` | [GitHub](https://github.com/affaan-m/ECC) |
| agentic-awesome-skills | Community security skills in the catalog (on hold) | [GitHub](https://github.com/sickn33/agentic-awesome-skills) |

## See also

- Understanding a codebase before auditing it: [planning-and-ideas-skills.md](planning-and-ideas-skills.md)
- Scraping: [backend-and-devtools-skills.md](backend-and-devtools-skills.md)
