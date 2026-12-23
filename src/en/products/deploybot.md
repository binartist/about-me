# Deploybot

<p class="tagline">Let AI run your servers, without the keys.</p>

<p class="lead">A service that lets an AI assistant release and run a company’s software on its own servers, without being handed the keys. I designed it, built it and run it.</p>

<ul class="facts">
<li><span>My role</span>Founder and platform engineer</li>
<li><span>When</span>January 2024 to today</li>
<li><span>Status</span>Live at <a href="https://deploybot.dev">deploybot.dev</a></li>
<li><span>Code</span>Open source</li>
</ul>

<figure class="film"><video controls playsinline preload="none" width="1920" height="1080" poster="../icons/video_deploybot.jpg?v=2" aria-label="Why let AI release software with Deploybot, in about a minute, with sound"><source src="https://deploybot.dev/video/pitch-1.mp4" type="video/mp4" /></video><figcaption>One minute, with sound. The screens in it are illustrative.</figcaption></figure>

## The problem

AI assistants already write software, but a person still has to release it. Giving the assistant the keys to a server opens everything on it, and a password pasted into a chat stays there. So people keep doing the work by hand, and a release that goes wrong at night waits until morning.

## What Deploybot does

<ul class="tiles">
<li><strong>Releases when asked</strong>A person asks in chat. The assistant shows its plan, waits for a yes, then releases and reports back.</li>
<li><strong>Keeps passwords private</strong>People type a password on a private page. The AI never sees it.</li>
<li><strong>Undoes a bad release</strong>If a new version fails its health check, the last good one comes back.</li>
<li><strong>Runs only what is allowed</strong>Every server keeps its own list of what may run, and the AI can’t change it.</li>
</ul>

<figure class="ring"><img src="../icons/card_deploybot.svg?v=3" width="400" height="400" alt="How Deploybot works: an AI assistant asks, Deploybot plans with approved apps only, a person approves, it releases to your servers, and it checks the result with an automatic undo." loading="lazy" /></figure>

It suits one person with a server at home, or a small team sharing several. Every change is recorded.

## What I did

- **Designed and built all of it:** the part on each server, the central service, the web console and the connection for AI assistants.
- **Worked out how to give AI access safely:** it acts as the person who asked, with that person’s rights and no more.
- **Made it public:** the code is open source, with numbered releases and notes on what changed.
- **Use it every day:** it runs my own products, including Defect Drainer.

## What it shows

- **Judgement about risk.** AI gets the useful part of the job, and people keep the keys.
- **Care over quality.** More than 3,800 automated tests check it.

<details class="technical">
<summary>Technical details, for engineers</summary>

- **System:** a Go server with a SvelteKit console, and a small Go agent on each server that only connects outwards.
- **Safety:** plan and confirm on every change made by an AI, a list of allowed images and commands kept on each server, encrypted secrets and an audit log.
- **Operations:** health checks with automatic rollback, metrics and alerts, optional HTTPS addresses, and signed releases for the server agent.
- **Source:** [server](https://github.com/more-than-code/bot-control-plane) (AGPL-3.0) and [agent](https://github.com/more-than-code/bot-agent) (Apache-2.0).

**Technologies:** Go, PostgreSQL, TimescaleDB, SvelteKit, TypeScript, Docker, systemd, Caddy, MCP, OAuth, passkeys

</details>
