# Brett Buskirk

**Applied AI & platform engineer.** I build AI apps and agent systems, then keep them running in production: the work that starts after the demo works.

Self-taught, 6+ years running production systems on AWS, GCP and DigitalOcean. I came up through the app layer (MERN), moved into platform and DevOps, and now work where the two meet. Independent through Brett Buskirk LLC, available for contract work → **[brett-buskirk.dev](https://brett-buskirk.dev)**

🎓 [Claude Certified Architect – Foundations](https://www.credly.com/badges/29822aac-f02a-469f-9cb8-e52c08c1ee7c) (Anthropic, 2026)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-D97757?logo=anthropic&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?logo=googlecloud&logoColor=white)
![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?logo=digitalocean&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)

## What I do

- **Build:** AI-powered apps, agent systems and LLM features, from first prototype to something you can ship.
- **Run:** the platform underneath. Cloud foundations and migrations, Terraform + Ansible, CI/CD, LLMOps (evals, tracing, token cost), and Prometheus · Grafana · Loki observability.
- **Govern:** AI risk assessments and guardrails, mapped to the NIST AI RMF and the OWASP Top 10 for LLM Applications.
- **Agentic dev workflows:** the context, guardrails and CI discipline that turn AI coding agents into mergeable work instead of chaos.

## Selected work

| Project | What it is | Stack |
|---|---|---|
| **[AgentGate](https://github.com/brett-buskirk/agent-gate)** | CI guardrails for AI-agent pull requests: secrets, scope, missing tests, plus an opt-in LLM intent check. On the [GitHub Marketplace](https://github.com/marketplace/actions/agentgate-ai-pr-guardrails) and npm. | TypeScript · GitHub Action |
| **[ai-discovery-context](https://github.com/brett-buskirk/ai-discovery-context)** | See what an agent really sends: every Claude API call, the history resent each time, and what it costs as context grows. Part of the AI Discovery series. | TypeScript · Claude API |
| **[debrief](https://github.com/brett-buskirk/debrief)** | Turns Plaud voice recordings into repo-aware briefs and GitHub issues, with rules for what an agent is allowed to write down. | MCP · Claude Code skills |
| **[heimdall](https://github.com/brett-buskirk/heimdall)** | Drop-in observability for DigitalOcean: Prometheus · Grafana · Loki · Alertmanager on a Tailscale-secured VPC. | Terraform · Ansible · Docker |
| **[huginn](https://github.com/brett-buskirk/huginn) + [muninn](https://github.com/brett-buskirk/muninn)** | Terminal tools that run my GitHub estate: one standard for every repo, and a record of what shipped. | Bash · gh |
| **[Day One](https://github.com/brett-buskirk/day-one)** | Reentry simulator PWA: the first 90 days after release, one week at a time. Built by a returning citizen, for returning citizens. | React · TypeScript · CI/CD |

Also in the toolbox: [Ansible Galaxy roles](https://galaxy.ansible.com/ui/standalone/roles/brett-buskirk/do_network_routing/) for DigitalOcean networking and host hardening, and a small pantheon of single-file Bash CLIs ([edda](https://github.com/brett-buskirk/edda), [skuld](https://github.com/brett-buskirk/skuld), [vegtam](https://github.com/brett-buskirk/vegtam), [sleipnir](https://github.com/brett-buskirk/sleipnir)). Yes, they're all Norse. No, I won't stop.

## How I build with AI

AI coding agents work in my repos inside guardrails: no direct commits to `main`, every change gated by AgentGate **plus** a human sign-off, secret scanning, and signed commits. The policy → [AI-DEVELOPMENT.md](https://github.com/brett-buskirk/brett-buskirk/blob/main/AI-DEVELOPMENT.md) · the portable version for repos I don't own → [AI Agent Working Agreement](https://github.com/brett-buskirk/brett-buskirk/blob/main/AI-AGENT-WORKING-AGREEMENT.md) · the method underneath → [Agentic Engineering Practices](https://github.com/brett-buskirk/brett-buskirk/blob/main/AGENTIC-ENGINEERING-PRACTICES.md).

## Recent writing

- [The Model Forgets. The Meter Doesn't.](https://brett-buskirk.dev/blog/the-model-forgets-the-meter-doesnt/)
- [Terraform Makes the Box. Ansible Configures It.](https://brett-buskirk.dev/blog/terraform-makes-the-box-ansible-configures-it/)
- [Subagents vs. Agent Teams: Two Ways to Split a Job](https://brett-buskirk.dev/blog/subagents-vs-agent-teams/)
- [The Tokens I Don't Have](https://brett-buskirk.dev/blog/the-tokens-i-dont-have/)
- [What Should an AI Agent Be Allowed to Write Down?](https://brett-buskirk.dev/blog/what-should-an-ai-agent-be-allowed-to-write-down/)

More at [brett-buskirk.dev/blog](https://brett-buskirk.dev/blog). I also co-host **Approaching Singularity**, a podcast with Joe Stocker about building with AI without the hype or the doom.

---
<sub>Usually shipping from somewhere off the grid. Remote wilderness, good coffee, reliable internet. ☕</sub>
