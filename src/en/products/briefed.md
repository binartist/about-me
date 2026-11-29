# Briefed — Your tech job search, briefed

**Period:** August 2026–Present  
**Ownership:** Founder-led  
**Role:** Founder / full-stack AI engineer  
**Live:** [briefed.cv](https://briefed.cv)

Your tech job search, briefed. Briefed is an AI assistant for tech job seekers: briefings from real applicants on the tech job ads you face, and CVs and cover letters built only from your own record. You chat with it to read a job ad, check it before applying, track the application and write a tailored CV, and every record it offers waits for your confirmation.

What the landing page at briefed.cv promises:

- **Sound familiar?** Ghost ads that keep coming back with no reply, applications you lose track of, and interviews you walk into blind.  
- **What Briefed offers** — job ads shared and marked by real applicants (reposts and warning signs); an assistant that does the legwork (saves ads, tailors CVs, tracks every application); and interview briefings from real applicants, coming soon.  
- **What Briefed guards** — your truth (CVs built only from your own record), your identity (contact details reach the AI only as placeholders) and your say (nothing added to your record or shared without your yes).  


<figure class="product-loop"><img src="../icons/loop_briefed.svg" width="400" height="400" alt="" style="display:block;width:100%;max-width:22rem;height:auto;margin:0 auto" /><figcaption style="text-align:center;font-size:.85em;color:#5b6270">How Briefed works, around your own record.</figcaption></figure>

## Platform

```mermaid
flowchart LR
  User[User] --> Web[SvelteKit app]
  Web --> API[Fastify API]
  Apps[Connected AI apps] -->|MCP, OAuth| API
  API --> Auth[Better Auth]
  API --> Chat[Chat agent]
  Chat --> Fetch[SSRF-guarded job ad reader]
  Chat --> Postings[Job postings and shared ads]
  Chat --> Applications[Applications]
  Chat --> Docs[CVs and cover letters]
  Chat --> Lib[Career profile and Library]
  API --> Surveys[Surveys]
  API --> DB[(PostgreSQL)]
```

- **Job ads** — reads an ad from a link, PDF or pasted text, including script-rendered career sites. Posting checks flag requirements that could rule you out, and shared ads carry marks from real applicants such as reposts and warning signs.  
- **Applications** — tracked from an ad or by hand, with a progress timeline of real dates, notes per posting and application, and a Submitted mark on the CV that was sent.  
- **CVs and cover letters** — tailored per posting as reviewable drafts that follow your own CV templates, editable by hand, with a draft panel beside the chat.  
- **Chat agent** — reads every card it put on screen, lets you correct a proposal before saving it, adapts its reasoning effort per turn with a "Think harder" rerun, and loads built-in skills.  
- **Grounding checks** — titles, years and the key technologies line are checked against your own record, so the agent cannot invent experience.  
- **Connected AI apps** — an MCP server with OAuth lets your own AI apps read your job postings, applications, career profile, CVs and Library, and, with your permission, save job postings, record applications and their status, save tailored CVs and cover letters, and write Library notes; each app is revocable under Settings.  
- **Surveys** — branching questions, public answer pages that need no account, and results shared with respondents.  
- **Security** — multi-account isolation, Better Auth sign-in with email or Google, and an SSRF-guarded link fetcher.  

## My contribution

- Product, agent and platform design end to end.  
- Over 5,000 automated tests covering the grounding guards, SSRF rules and cross-account isolation.

**Key technologies:** TypeScript, SvelteKit 2 / Svelte 5, Tailwind CSS 4, Fastify 5, Drizzle ORM, PostgreSQL (Supabase), Better Auth, Vercel AI SDK, MCP, OAuth, Zod 4, Vitest, Vercel
