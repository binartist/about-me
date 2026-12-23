# Defect Drainer

<p class="tagline">Agents say it’s fixed. Defect Drainer makes them show you.</p>

<p class="lead">One list for a product’s problems, where AI assistants (“agents”) do the fixing and have to show the result. I designed it, built it and run it.</p>

<ul class="facts">
<li><span>My role</span>Founder and platform engineer</li>
<li><span>When</span>August 2026 to today</li>
<li><span>Status</span>Live at <a href="https://defectdrainer.com">defectdrainer.com</a></li>
<li><span>Code</span>Partly open source</li>
</ul>

<figure class="film"><video controls playsinline preload="none" width="1920" height="1080" poster="../icons/video_defect_drainer.jpg?v=2" aria-label="Why Defect Drainer asks to see the fix, in about a minute, with sound"><source src="https://defectdrainer.com/video/pitch-2.mp4" type="video/mp4" /></video><figcaption>One minute, with sound. The shop, problems and names in it are made up.</figcaption></figure>

## The problem

An AI assistant says a problem is fixed. Is it? Someone has to open the product and check, then do it again for the next one. Two assistants pick up the same problem, and a tester’s report gets lost in a chat.

## What Defect Drainer does

<ul class="tiles">
<li><strong>Asks for the result</strong>A fix comes with a screenshot, or a note saying why nothing changed on screen. Without either, it is refused.</li>
<li><strong>Keeps every report in one list</strong>Testers write in plain words, and need no access to the company’s code.</li>
<li><strong>Prevents double work</strong>While one assistant works on a problem, others are turned away.</li>
<li><strong>Leaves the decision to people</strong>The team reviews each fix and decides what goes live.</li>
</ul>

<figure class="ring"><img src="../icons/card_defect_drainer.svg?v=3" width="400" height="400" alt="How Defect Drainer works: someone reports a bug, one AI assistant takes it, fixes it and shows the result, then the team reviews the fix and the bug is closed." loading="lazy" /></figure>

## What I did

- **Designed the process:** from a report, to a fix, to a result that a person can check.
- **Built the whole service:** the online service, the console people use, and the connection for AI assistants.
- **Built the optional helper** that runs the AI on a company’s own machine, inside limits the company sets. Its code is open source.

## What it shows

- **Healthy doubt about AI.** The assistant’s word alone is not enough.
- **Thinking about the whole team.** Testers and developers work from the same list, each with the access they need.
- **Care over quality.** About 1,650 automated tests check it.

<details class="technical">
<summary>Technical details, for engineers</summary>

- **System:** a Go server with a SvelteKit console and PostgreSQL. Each customer organization has its own members, roles and audit log.
- **AI connection:** an MCP server with OAuth sign-in. An agent claims a bug, posts progress, attaches evidence and hands in a branch or pull request.
- **Optional checks:** a project can add its own check commands, which run again on the submitted fix, followed by a separate reviewer.
- **Worker:** connects outwards only, follows a policy file on its own machine, and runs each job in a sandbox. [Source](https://github.com/more-than-code/defect-drainer-worker) (Apache-2.0).

**Technologies:** Go, SvelteKit, TypeScript, PostgreSQL, GitHub Apps, MCP, OAuth, WebSocket, systemd, containers

</details>
