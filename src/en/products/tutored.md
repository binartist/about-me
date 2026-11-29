# Tutored — Bring your own material. Speak your language. Learn your way.

**Period:** July 2026–Present  
**Ownership:** Founder-led  
**Role:** Founder / platform owner  
**Live:** [tutored.app](https://tutored.app)  

A language coach, not just a chatbot. Learners snap a textbook page, save a clip they like, or ask about a word they just heard. Pip, a kiwi coach, explains it in the language they know best, turns it into practice that suits them, and keeps every word they learn.

- **Bring your own material** — photograph a word list or textbook page and Pip turns it into a drill; keep photos, PDFs, audio clips and videos in a Library, with transcripts for audio and video.  
- **Speak your language** — ask in the language you know best; dictionary meanings and example translations follow your app language. The app runs in English, Simplified and Traditional Chinese, Japanese and French, and you can practise 20+ languages.  
- **Play to your strengths** — Read Aloud, Dictation (typed, or on paper with one photo) and Translation; each session leaves a record of what went well and what to work on, and mistakes come back for review.  
- **Why not just ask a chatbot?** A general AI chat gives a quick answer; Tutored keeps every word in a dictionary, brings saved words and mistakes back, scores every item, and keeps meanings in the language you chose.  

Accounts are for ages 16 and up; parents can set one up for their child.


<figure class="product-loop"><img src="../icons/loop_tutored.svg" width="400" height="400" alt="" style="display:block;width:100%;max-width:22rem;height:auto;margin:0 auto" /><figcaption style="text-align:center;font-size:.85em;color:#5b6270">How Tutored works, around the language you already know.</figcaption></figure>

## Platform

SvelteKit is a same-origin BFF for the **web** (httpOnly cookies, streamed LLM). Fastify is the system of record: auth, plans and credits, speech, and data. **Mobile clients talk to Fastify directly** with bearer tokens, not through the BFF; the mobile app is in internal testing. Hashed web assets sit on a CDN.

```mermaid
flowchart LR
  Browser -->|cookie / same origin| BFF[SvelteKit BFF]
  CDN[CDN static] --> Browser
  Mobile[Mobile, internal testing] -->|bearer| API[Fastify]
  Assistants[AI assistants] -->|MCP, OAuth 2.1| API
  BFF --> API
  API --> PG[(PostgreSQL)]
  API --> Auth[Better Auth]
  API --> Credits[Plans and credits]
  API -->|LLM STT TTS| AI[AI providers]
```

- **Identity:** Better Auth — email sign-up, verification and reset, and Google sign-in; one model for web cookies and mobile bearer tokens.  
- **Plans and credits:** Fastify meters AI use per user against a 30-day credit allowance, enforced as middleware.  
- **Data:** PostgreSQL (Drizzle) for multi-tenant accounts, usage, and learning records.  
- **Ops:** request-correlated logs, product events, metrics; automated backup and restore; CI/CD to Vercel, with data on Supabase.

## Features

- **Coach chat** — chat with Pip in your own language; save a word from a reply to your dictionary with one tap; chats stay in step across devices.  
- **Photo to practice** — a photographed page or word list becomes practice items.  
- **Practice modes** — Read Aloud (answer by voice, graded against the written term), Dictation (typed, or a photo of handwriting) and Translation (typed or voice).  
- **Study log and strategies** — every session records outcomes and weaknesses, feeding mistake re-tests, spaced-repetition review and extended exercises on the same theme.  
- **Dictionary and library** — a personal dictionary with meanings, forms and examples in your language, and a private library of photos, PDFs, audio and video with transcripts.  
- **Accounts and credits** — email or Google sign-in, account security pages, a free plan with a credit allowance and usage meter, and a small daily allowance for guests before they sign up.  
- **Connected AI assistants** — an MCP server with OAuth 2.1 lets a learner connect an AI assistant to their own dictionary and practice records, managed under Settings → Connected apps.  
- **Languages** — interface in English, Japanese, French and Chinese (Simplified and Traditional), practice in 20+ languages, with light, dark and system themes.  

## Content ops (internal)

For internal use for now. Curriculum is a publish pipeline, not an in-app CMS.

```text
author packs  →  validate  →  publish  →  catalog / enroll / study
```

A pack is one enrollable SKU (`pack.json` + assets). Studio: React console, Fastify authoring API, Zod schema and CLI.

## Sticker studio (internal)

For internal use for now. Sketch Forge is the creator tool behind Tutored's stickers: an iPad-first native iOS app (Swift, SwiftUI) for sticker QA and publish. Stickers are imported, reviewed, edited additively, approved, then shipped as a WebP pack that the web and mobile clients consume. The UI is Apple-native, not a web view, and it talks to a registry API over REST.

- **Library** — grid, status and tag filters, search, multi-select approve or flag
- **Review** — master vs checker / light / dark plates, defect tags, comments
- **Compare** — candidate vs revision, enqueue edit jobs, set the official candidate
- **Publish** — approved plates become a market pack for downstream apps

```mermaid
flowchart LR
  iPad[iPad SwiftUI app] --> API[Registry API]
  API --> Store[Sticker registry]
  API --> Plates[Master and result plates]
  API --> Jobs[Edit jobs]
  Jobs --> Pack[WebP pack]
```

## Product design

- The coach **proposes**; the learner **approves** — no silent tool side-effects.  
- Live voice input uses on-device speech recognition; read-aloud grading is a local text diff and TTS is cached, so model spend stays on generation and explanation.  
- Agent tools are allowlisted and owner-scoped. Learner notes are data, not instructions.

## My contribution

- SaaS topology: Fastify API, thin SvelteKit BFF for web, mobile on the same API (not via BFF).  
- Auth, plans and credit metering as middleware — not per-handler special cases.  
- MCP server with OAuth 2.1 so learners can connect their own AI assistants to their data.  
- Content factory: pack model, validate/publish, catalog sync.  
- Speech and agent path designed so cost and data scope stay bounded.  
- Sketch Forge: the Swift / SwiftUI iPad client for sticker library, review, compare and publish, with explicit candidate and approved pointers so review never invents a revision.  

**Key technologies:** TypeScript, Fastify, SvelteKit, Swift, SwiftUI, PostgreSQL, Better Auth, MCP, OAuth 2.1, Vercel, Supabase
