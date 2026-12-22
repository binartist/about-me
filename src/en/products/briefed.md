# Briefed — Tailored job applications, written from your real record

**Period:** August 2026–Present  
**Ownership:** Founder-led  
**Role:** Founder / full-stack AI engineer  
**Live:** [briefed.cv](https://briefed.cv) · app at [app.briefed.cv](https://app.briefed.cv)

Tailored job applications, written from your real record. Paste a job ad: Briefed saves it, writes a CV and cover letter from your career profile, scores the CV out of 100 and keeps track of the application. Its agent saves nothing until you approve it.

What the landing page at briefed.cv promises:

- **From job ad to application in five steps** — paste the ad, a link or a PDF; save it, with any warning signs quoted (no employer named, pay below the minimum wage, a request for money or ID, a messaging app as the only contact); get a CV and cover letter written from your profile and a CV template; get a score out of 100 with each line to fix; then download the CV as a PDF and track the application from Draft to Offer.  
- **What its AI can and cannot do** — it sees your contact details only as placeholders, writes only from your career profile (a line your profile doesn't back up counts against the score), saves nothing without your yes, and an assistant you connect gets only the permissions you tick.  
- **Also in Briefed** — interview rehearsal from your notes with a mock interview in chat, and a Library of notes and files that the chat can read.  

<figure class="product-loop"><img src="../icons/loop_briefed.svg" width="400" height="400" alt="" style="display:block;width:100%;max-width:22rem;height:auto;margin:0 auto" /><figcaption style="text-align:center;font-size:.85em;color:#5b6270">How Briefed works, around your own record.</figcaption></figure>

## Platform

```mermaid
flowchart LR
  User[User] --> App[SvelteKit app, served by Go]
  Apps[Connected AI apps] -->|MCP, OAuth| MCP[MCP server]
  App --> API[Go API]
  MCP --> API
  API --> Chat[Chat agent on Claude]
  Chat --> Fetch[SSRF-guarded job ad reader]
  Chat --> Postings[Job postings]
  Chat --> Docs[CVs, cover letters and templates]
  Chat --> Lib[Career profile and Library]
  API --> Review[CV score and review]
  API --> Approvals[Approvals for assistant changes]
  API --> DB[(PostgreSQL)]
  Site[Landing site on Cloudflare Pages] -.-> App
```

- **One Go server** — in December 2026 the Node (Fastify) API was rewritten in Go, route by route, against a contract suite that recorded the old server's answers, then switched over with no change for users. The same server now serves the SvelteKit app as a static build, and the public landing site runs separately on Cloudflare Pages.  
- **Chat agent** — runs on Claude: Haiku on the Free plan, Sonnet or Opus on Pro. It reads every card it put on screen, offers each record on a card you correct and approve, and loads built-in skills such as interview rehearsal. It can now add and change your CV templates too, saved only when you press Save.  
- **Job ads** — read from a link, PDF or pasted text, including script-rendered career sites; saving one quotes its warning signs.  
- **CVs and cover letters** — written per posting from your career profile and your own CV templates. Each saved CV gets a score out of 100 for accuracy, fit, coverage, and length and format, with each line to fix quoted, and downloads as a PDF named after you, the role and the date.  
- **Grounding checks** — titles, years and the key technologies line are checked against your own record, so the agent cannot invent experience.  
- **Applications** — tracked from an ad or by hand, with a timeline of real dates, notes, and a Submitted mark on the CV that was sent.  
- **Connected AI apps** — an MCP server with its own OAuth sign-in lets your AI assistant read your postings, applications, profile, CVs and Library and, with the permissions you tick, save postings and CVs, track applications, review a CV with its own model, export a PDF or talk to Briefed's agent. By default an assistant's edits and deletes wait for you to approve them on a page in Briefed.  
- **Usage and plans** — a monthly AI allowance per plan, shown as a meter, with what's new in each release readable in the app and over MCP.  
- **Security** — multi-account isolation, email or Google sign-in on the shared product kit's sessions, contact details kept out of every AI prompt, and an SSRF-guarded link fetcher.  

## My contribution

- Product, agent and platform design end to end, and the Node-to-Go rewrite.  
- 2,500+ automated tests across the Go server and the web app, plus a contract suite that checks every route over HTTP.

**Key technologies:** Go, PostgreSQL (Supabase), Claude (Anthropic API), MCP, OAuth, SvelteKit 2 / Svelte 5, TypeScript, Tailwind CSS 4, Vitest, Vercel, Cloudflare Pages
