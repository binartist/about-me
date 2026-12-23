# Briefed

<p class="tagline">Get briefed for every job.</p>

<p class="lead">An online service for people who are applying for many jobs. It takes on the tiring part, so each application still gets proper care. I designed it, built it and run it.</p>

<ul class="facts">
<li><span>My role</span>Founder and full-stack AI engineer</li>
<li><span>When</span>August 2026 to today</li>
<li><span>Status</span>Live at <a href="https://briefed.cv">briefed.cv</a></li>
</ul>

<figure class="film"><video controls playsinline preload="none" width="1920" height="1080" poster="../icons/video_briefed.jpg?v=2" aria-label="What Briefed does, in about a minute, with sound"><source src="https://briefed.cv/marketing/pitch-2.mp4" type="video/mp4" /></video><figcaption>One minute, with sound. The person, employers and jobs in it are made up.</figcaption></figure>

## The problem

One application is rarely enough, and every role is different. Each one needs its own CV, another status to follow and another interview to prepare for. People run out of time and energy, and start sending the same CV everywhere.

## What Briefed does

<ul class="tiles">
<li><strong>Sums up the job ad</strong>The company, the role and the dates, and what to check before applying, such as a request for money.</li>
<li><strong>Writes a CV and cover letter</strong>From the person's real work record. It points out any line the record doesn't back up.</li>
<li><strong>Tracks every application</strong>One list, from draft to offer, with the CV that was sent.</li>
<li><strong>Helps practise for the interview</strong>A mock interview in chat, with questions made from the person's own notes.</li>
</ul>

It doesn't find jobs or apply for anyone. People choose the jobs and send each application themselves.

## What I did

- **Designed it end to end:** the product, its AI assistant and the system behind them.
- **Built the whole service:** the website, the app and everything that runs behind it.
- **Replaced its engine while it was in use:** in December 2026 I moved the service to a new code base, one piece at a time, with no change for users.
- **Run it:** I release new versions and publish notes that say what changed.

## How I handle AI and people's data

- **People decide.** The AI saves nothing without a yes.
- **Contact details are hidden from the AI.** It never sees a person's saved contact details.
- **Honest by design.** Titles, years and key skills in a CV are checked against the person's own record.
- **Tested before release.** More than 2,500 automated tests check the service.

<details class="technical">
<summary>Technical details, for engineers</summary>

- **System:** one Go server runs the API and serves the web app, with PostgreSQL behind it. The public site is separate.
- **AI:** a chat agent on Claude that proposes each change on a card the user approves, with every CV scored for accuracy, fit, coverage and format.
- **Connections:** an MCP server with its own OAuth sign-in lets a user's own AI assistant work with their record, within the permissions they tick.
- **Quality:** the move from Node to Go was checked route by route against recorded answers from the old server.

**Technologies:** Go, PostgreSQL (Supabase), Claude (Anthropic API), MCP, OAuth, SvelteKit, TypeScript, Tailwind CSS, Vercel, Cloudflare Pages

</details>
