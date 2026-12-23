# Skill Forge — Bring your own skills: a registry for agent engineering

**Period:** June 2026–Present  
**Ownership:** Founder-led · part of the Agentic SDLC Suite (develop) · open source (Apache 2.0)  
**Role:** Founder / platform engineer  
**Live:** [skillforgecloud.com](https://skillforgecloud.com) (public skill catalog and Skill Forge Cloud) · **Source:** [github.com/more-than-code/skill-forge](https://github.com/more-than-code/skill-forge)  

Skill Forge is an open-source Node.js CLI and registry for the artifacts that steer AI coding agents: skills, managed instructions, subagents and hooks. It distributes them to Claude Code, Codex, Copilot CLI and Grok Build as SHA-256 integrity-locked, versioned packages. Each repository declares the skills it needs in a profile, and `skf sync` vendors exact copies into it, or, in cloud agent sessions, installs them from a pinned registry commit so the repository commits only its manifest. The registry is the source of truth; tool runtime folders are install targets.

Its public catalog at skillforgecloud.com lists more than 80 public skills (registry 1.4.0, December 2026). Most skills began as workflows run on real projects and were revised as they met real work; others are imported from trusted upstream sources with their licence and notice kept. The registry's git history shows each change.

Skill Forge Cloud is live at the same address: sign in with GitHub, create a token for each environment, and see which skills your agents load and how a skill's versions compare in real use. Its MCP server suggests the skills that fit a task before work starts, so a session can load a skill it does not have installed, and a shared catalog lists official and third-party skills, each pinned to a commit with its licence checked and reviewed before it goes live.

Alongside the distribution mechanism is the content: an engineering process, written as instructions and skills, that agents actually follow: risk tiers, explore → spec → implement, mandatory gate evidence, independent review lenses and git safety.

## The forge loop

<figure class="product-loop"><img src="../icons/loop_skill_forge.svg?v=2" width="400" height="400" alt="The forge loop: Bring (from your workflow), Use (pinned), Evaluate (measured), Evolve (new versions), Share (PR or fork), around your workflow." style="display:block;width:100%;max-width:22rem;height:auto;margin:0 auto" /><figcaption style="text-align:center;font-size:.85em;color:#5b6270">The forge loop (from skillforgecloud.com).</figcaption></figure>

- **Bring** — write the skills a team uses to review, test, ship and operate, as plain SKILL.md files in a git registry it owns.  
- **Use** — pin them in each repository; `skf sync` vendors exact, hash-locked copies, and Claude cloud sessions install the same ones at start-up.  
- **Evaluate** — compare set-ups on the same real task: a skill against no skill, its previous version or a similar skill, or two models or tech stacks. Skill Forge Cloud shows which one passes, what it cost and how long it took, and tracks which skills agents load in real use.  
- **Evolve** — ship a revision as a new version through a reviewed pull request; repositories on a version range pick it up on their next sync.  
- **Share** — propose what works to the public registry by pull request; others install it as it is or fork it.  

## Platform

```mermaid
flowchart LR
  Registry[Registry and integrity lock] --> Inventory[Skills, instructions, subagents, hooks]
  Inventory -->|skf sync| Repos[Project and home profiles]
  Inventory -->|install| Tools[Claude Code, Codex, Copilot CLI, Grok Build]
  Inventory -->|skf-cloud| Cloud[Cloud sessions and Project threads]
  Tools --> Stats[Usage-stats hook]
  Stats --> Otel[Local OpenTelemetry stack]
  Stats --> SFC[Skill Forge Cloud]
  Cloud --> SFC
  Agents[AI agents] -->|MCP, OAuth| SFC
  SFC --> Catalog[Skill catalog, official and third-party]
```

- **Registry** — every artifact tracked with a SHA-256 integrity lock, like a package-lock; a stale lock is a validation error.  
- **Skills** — more than 80 public skills, from coding discipline and security to frontend, testing, product parity and multi-session workflow roles. Activation is metadata-first, so a large library costs almost nothing until a skill is used.  
- **Subagents and instructions** — 16 managed subagent definitions across the four tools, and managed instructions composed from a shared core plus one overlay per tool.  
- **Profiles and sync** — project and home profiles; `skf sync` vendors exact copies, and `sync --check` detects drift. A local overlay covers a single checkout such as a git worktree.  
- **Cloud delivery** — `skf-cloud`, one dependency-free Node file that a cloud environment's setup script fetches at a pinned registry commit. It installs the rules, subagents and every skill each cloned repository's manifest names, and a read-only `doctor` checks the setup, the repositories and the Project instructions, saying who fixes each finding.  
- **Per-project instructions** — opt-in variants rendered into a repo's own agent instruction files inside marked blocks, including a compact cloud variant.  
- **Skill Forge Cloud** — sign in with GitHub, organizations and members, per-environment tokens that warn before they expire, and a usage view of which skills agents load, what they cost and how versions compare. Per project, an owner picks extra skills and switches each rule on or off, and a monthly check lists idle skills. Usage records are metadata only, never prompts or code.  
- **MCP server** — OAuth-scoped, acting as the signed-in person: skill suggestions for a task, a skill's current text for sessions without it installed, usage reads, and project, rule and member changes when the person allows them.  
- **Skill catalog** — one list of every skill Skill Forge offers. Anyone signed in can propose a third-party skill from its author's repository, pinned to a commit; its files are hashed and its licence checked, and it goes live only after review. A weekly check proposes new upstream versions the same way.  
- **Hooks and CI** — enforcement hooks for Claude Code (a git guard and a skill-profile staleness check), a metadata-only usage-stats hook, and rules that check, per repository, whether a repo has adopted them, such as path-based CI gates.  
- **Evals** — the first eval suites test three always-on skills against no skill on small fixture projects; a runner on a Defect Drainer worker comes next.  

## My contribution

- Registry and integrity-lock model, and the profile sync CLI.  
- Multi-tool instruction composition, subagent and hook installs, and cloud delivery with its doctor.  
- Skill Forge Cloud: GitHub sign-in, environment tokens, usage tracking and version comparison, the MCP server with skill suggestions, per-project rules and skills, and the skill catalog with reviewed third-party skills.  
- The shared engineering process and the public library of more than 80 skills, written and revised from real multi-session agent work.  
- An automated test suite of over 600 tests for the CLI and registry.  

**Key technologies:** Node.js, CLI, registry and lock JSON, skill frontmatter, Go, PostgreSQL, MCP, OAuth, GitHub sign-in, OpenTelemetry, Prometheus, Grafana
