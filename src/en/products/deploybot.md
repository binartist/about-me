# Deploybot — Let AI run your servers, without the keys

**Period:** January 2024–Present  
**Ownership:** Founder-led · part of the Agentic SDLC Suite (ship) · open source (AGPL-3.0 server, Apache-2.0 agent)  
**Role:** Founder / platform engineer  
**Live:** [deploybot.dev](https://deploybot.dev) · **Source:** [bot-control-plane](https://github.com/more-than-code/bot-control-plane) (AGPL-3.0) · [bot-agent](https://github.com/more-than-code/bot-agent) (Apache-2.0)  

Deploybot lets any AI agent that speaks MCP run your own servers, without handing it SSH keys or a cloud token. It can only deploy what your catalog allows, acts as the signed-in user, and every change shows a plan first and waits for a confirm step. A bad deploy rolls back on its own. People use the same controls through a web console. It is a control plane for your own hosts (Raspberry Pis, mini PCs, VPSs, cloud VMs): a small agent on each host dials out, so hosts open no inbound ports. It runs as a hosted service or self-hosted, and was rewritten in October 2026 on Go and SvelteKit.

<figure class="product-loop"><img src="../icons/loop_deploybot.svg" width="400" height="400" alt="Deploybot loop: Ask (any MCP client), Plan (catalog only), Confirm (you say yes), Deploy (on your hosts), Check (health-gated). In the centre: acts as you, no keys for the AI; unhealthy, rolled back." style="display:block;width:100%;max-width:22rem;height:auto;margin:0 auto" /><figcaption style="text-align:center;font-size:.85em;color:#5b6270">A deploy from an AI agent goes round this loop (from deploybot.dev).</figcaption></figure>

## Platform

```mermaid
flowchart LR
  Agents[AI agents] -->|OAuth| MCP[MCP gateway]
  People[People] --> Console[SvelteKit console]
  Console --> API[Go API]
  MCP --> API
  API --> PG[(PostgreSQL and TimescaleDB)]
  HostAgent[Go host agent] -->|outbound only| API
  HostAgent --> Runner[Root runner and host allowlist]
  Runner --> Deploy[Containers and systemd units]
  Registry[Container registry] -->|image| HostAgent
  Edge[Optional edge: HTTPS routes] --> Deploy
```

- **Control plane** — one Go server, released as a single image: the API, an OAuth-secured MCP gateway with over 50 tools, and the SvelteKit console served from the same binary. The console works on a phone, and its building blocks come from a product kit shared with Defect Drainer and Skill Forge. Google sign-in, organizations, projects and roles, a catalog, encrypted secrets and an audit log.  
- **Host agent** — one static Go binary under systemd, running unprivileged and dialing out. A root runner checks the host's own allowlist of images, projects and program commands before it runs Docker containers or systemd units.  
- **Safe deploys** — a readiness check before each deploy, a per-service health policy with automatic restart or rollback (using the image's own HEALTHCHECK when the entry sets no check command), and container log limits. Persistent programs run as systemd units with secrets.  
- **Secrets people handle, not AI** — encrypted environment sets with generated values and paste import. An agent can ask for a password, token or file, and a person fills it in on a one-time console page, so the secret never passes through the AI; Deploybot can also generate a value, such as a webhook secret. Registry credentials work the same way. Owners can show a saved value again after a passkey check (Face ID, fingerprint or screen lock), and each reveal is audited.  
- **Public addresses** — verify a domain with a DNS record, and an optional Caddy edge on a host serves HTTPS routes with automatic certificates. Routes go through plan and confirm.  
- **Organizations and hosts** — organizations own hosts, with owner, admin and member roles and per-project host access at metrics or deploy level. Projects on one host can share a network when the host's admin offers it.  
- **Monitoring and alerts** — host metrics ingested into TimescaleDB, processes and services, health history and live logs. A problems bell (host offline, failed deploys, registry logins, agent upgrades) and host resource alerts for low memory or disk and sustained CPU or load, with per-host thresholds; a failed deploy keeps its reason and log tail, and the console shows what fills a host's disk.  
- **Image versions and upgrades** — the console and MCP list registry tags newest first, move an entry to a new version and prune stale versions while keeping running and rollback targets. A host's agent upgrades from the server to the latest signed release.  
- **Enrolment and upkeep** — a host joins by running one enrol command and printing a link that an org owner opens to check and approve it, so no join token is handed around; an AI agent can prepare the host from a short runbook. An agent can also propose a whole new project's setup (project, host access, host policy and a domain) as one link that a person reviews and approves. Entries can be cloned, and removing one can remove its containers too. A What's new feed in the console and over MCP, update notices for hosts, and a device-code CLI sign-in.  

## My contribution

- Designed and built the platform: host agent, control plane, MCP gateway and operator console.  
- The safety model for AI access: acts as the signed-in user, plan and confirm on every change, host-side allowlist, and secrets entered by people.  
- Versioned releases with a changelog and frozen contracts for the API and the agent protocol. Releases are tagged, tested, built and published by a GitHub workflow as reproducible multi-architecture images listed by digest, and host-agent releases are signed.  
- 3,800+ automated tests across the control plane, console and agent.  
- Runs my own products' services, including Defect Drainer's releases with backup and migrate jobs. Defect Drainer's open-source worker also runs on a Deploybot host, with its policy and key managed from the console.  

**Key technologies:** Go, PostgreSQL, TimescaleDB, SvelteKit, TypeScript, Caddy, Docker, systemd, MCP, OAuth, Google sign-in, passkeys (WebAuthn)
