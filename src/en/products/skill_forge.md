# Skill Forge — Bring your own skills: a registry for agent engineering

**Period:** June 2026–Present  
**Ownership:** Founder-led · part of the Agentic SDLC Suite (develop) · open source (Apache 2.0)  
**Role:** Founder / platform engineer  
**Live:** [skillforgecloud.com](https://skillforgecloud.com) (public skill catalog and Skill Forge Cloud) · **Source:** [github.com/more-than-code/skill-forge](https://github.com/more-than-code/skill-forge)  

Skill Forge is an open-source Node.js CLI and registry for the artifacts that steer AI coding agents: skills, managed instructions, subagents and hooks. It distributes them to Claude Code, Codex, Copilot CLI and Grok as SHA-256 integrity-locked, versioned packages. Each repository declares the skills it needs in a profile, and `skf sync` vendors exact copies into it, or, in cloud agent sessions, installs them from a pinned registry commit so the repository commits only its manifest. The registry is the source of truth; tool runtime folders are install targets.

Its public catalog at skillforgecloud.com lists 80 public skills, 108 tags, 4 subagent sets and 2 instruction variants (registry 1.4.0, 30 November 2026). Most skills began as workflows run on real projects and were revised as they met real work; others are imported from trusted upstream sources with their licence and notice kept. The registry's git history shows each change.

Skill Forge Cloud is live at the same address: sign in with GitHub, create a token for each environment, and see which skills your agents load.

Alongside the distribution mechanism is the content: an engineering process, written as instructions and skills, that agents actually follow: risk tiers, explore → spec → implement, mandatory gate evidence, independent review lenses and git safety.

## The forge loop

<figure class="product-loop"><img src="../icons/loop_skill_forge.svg" width="400" height="400" alt="The forge loop: Bring (from your workflow), Use (pinned), Evaluate (measured, partly live), Evolve (new versions), Share (PR or fork), around your workflow." style="display:block;width:100%;max-width:22rem;height:auto;margin:0 auto" /><figcaption style="text-align:center;font-size:.85em;color:#5b6270">The forge loop (from skillforgecloud.com). The dashed stage is partly live.</figcaption></figure>

- **Bring** — write the skills a team uses to review, test, ship and operate, as plain SKILL.md files in a git registry it owns.  
- **Use** — pin them in each repository; `skf sync` vendors exact, hash-locked copies, and Claude cloud sessions install the same ones at start-up.  
- **Evaluate (partly live)** — usage tracking is live in Skill Forge Cloud: agents report which skills they load. Next, each new version runs against no skill and against the previous version.  
- **Evolve** — ship a revision as a new version through a reviewed pull request; repositories on a version range pick it up on their next sync.  
- **Share** — propose what works to the public registry by pull request; others install it as it is or fork it.  

## Platform

```mermaid
flowchart LR
  Registry[Registry and integrity lock] --> Inventory[Skills, instructions, subagents, hooks]
  Inventory -->|skf sync| Repos[Project and home profiles]
  Inventory -->|install| Tools[Claude Code, Codex, Copilot CLI, Grok]
  Inventory -->|skf-cloud| Cloud[Cloud sessions and Project threads]
  Tools --> Stats[Usage-stats hook]
  Stats --> Otel[Local OpenTelemetry stack]
  Stats --> SFC[Skill Forge Cloud usage]
```

- **Registry** — every artifact tracked with a SHA-256 integrity lock, like a package-lock; a stale lock is a validation error.  
- **Skills** — 80 public skills, from coding discipline and security to frontend, testing, product parity and multi-session workflow roles. Activation is metadata-first, so a large library costs almost nothing until a skill is used.  
- **Subagents and instructions** — 16 managed subagent definitions across the four tools, and managed instructions composed from a shared core plus one overlay per tool.  
- **Profiles and sync** — project and home profiles; `skf sync` vendors exact copies, and `sync --check` detects drift. A local overlay covers a single checkout such as a git worktree.  
- **Cloud delivery** — `skf-cloud`, one dependency-free Node file that a cloud environment's setup script fetches at a pinned registry commit. It installs the rules, subagents and every skill each cloned repository's manifest names, and a read-only `doctor` checks the setup, the repositories and the Project instructions, saying who fixes each finding.  
- **Per-project instructions** — opt-in variants rendered into a repo's own agent instruction files inside marked blocks, including a compact cloud variant.  
- **Skill Forge Cloud** — sign in with GitHub, per-environment tokens, and a usage view of which skills agents load. Usage records are metadata only, never prompts or code.  
- **Trusted imports** — third-party skills come in from an allowlist of upstream sources with their licence kept, and a weekly job opens a pull request when an upstream skill changes.  
- **Hooks** — enforcement hooks for Claude Code (a git guard and a skill-profile staleness check) and a metadata-only usage-stats hook.  

## My contribution

- Registry and integrity-lock model, and the profile sync CLI.  
- Multi-tool instruction composition, subagent and hook installs, and cloud delivery with its doctor.  
- Skill Forge Cloud: GitHub sign-in, environment tokens and usage tracking.  
- The shared engineering process and the 80-skill public library, written and revised from real multi-session agent work.  
- An automated test suite of over 400 tests.  

**Key technologies:** Node.js, CLI, registry and lock JSON, skill frontmatter, GitHub sign-in, OpenTelemetry, Prometheus, Grafana
