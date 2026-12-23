# Skill Forge

<p class="tagline">A skill only matters if it works in your workflow.</p>

<p class="lead">A “skill” is a written guide that shows an AI coding assistant how a team works. Skill Forge keeps those guides in order and shows which ones help. I designed it, built it and run it.</p>

<ul class="facts">
<li><span>My role</span>Founder and platform engineer</li>
<li><span>When</span>June 2026 to today</li>
<li><span>Status</span>Live at <a href="https://skillforgecloud.com">skillforgecloud.com</a></li>
<li><span>Code</span>Open source</li>
</ul>

<figure class="film"><video controls playsinline preload="none" width="1920" height="1080" poster="../icons/video_skill_forge.jpg?v=3" aria-label="Is this skill worth it? Skill Forge, in about a minute, with sound"><source src="https://skillforgecloud.com/video/pitch-voice-3.mp4" type="video/mp4" /></video><figcaption>One minute, with sound. The numbers and results in it are illustrative.</figcaption></figure>

## The problem

Teams keep adding guides for their AI assistants, and nobody knows which ones help. Copies drift apart between projects, and each tool sets things up in its own way.

## What Skill Forge does

<ul class="tiles">
<li><strong>Shows what is worth keeping</strong>Give the same real task to two set-ups, and see which one passes, what it cost and how long it took.</li>
<li><strong>Keeps one list per project</strong>Everyone on the team, and every assistant they use, works from the same checked copies.</li>
<li><strong>Reviews a change once</strong>A change is checked in one place, then reaches each project as a new version.</li>
<li><strong>Shares what works</strong>More than 80 public skills, most of them grown from real projects.</li>
</ul>

<figure class="ring"><img src="../icons/card_skill_forge.svg?v=3" width="400" height="400" alt="How Skill Forge works: capture how your team works, apply it everywhere, evaluate whether it helps, improve it and share it." loading="lazy" /></figure>

## What I did

- **Designed and built all of it:** the library, the tool that delivers it to each project, and the online service.
- **Turned my own way of working into guides:** how to plan, check, review and release work done with AI.
- **Opened it to others:** anyone can propose a skill, and it goes public only after a review.

## What it shows

- **Setting clear ground rules for AI.** It spells out how AI does the work, and how people check it.
- **Decisions based on results.** A guide stays because it helped on a real task, not because it sounds good.
- **Care over quality.** More than 600 automated tests check the library and its tool.

<details class="technical">
<summary>Technical details, for engineers</summary>

- **Library:** a Node.js command-line tool and registry. Each project lists the skills it needs and gets exact, checksummed copies, for Claude Code, Codex, Copilot CLI and Grok Build.
- **Online service:** a Go server with GitHub sign-in, usage tracking without prompts or code, side-by-side comparisons, and an MCP server that suggests skills for a task.
- **Catalog:** third-party skills are pinned to a commit, with the licence checked before review.
- **Source:** [github.com/more-than-code/skill-forge](https://github.com/more-than-code/skill-forge) (Apache-2.0).

**Technologies:** Node.js, Go, PostgreSQL, MCP, OAuth, GitHub sign-in, OpenTelemetry, Prometheus, Grafana

</details>
