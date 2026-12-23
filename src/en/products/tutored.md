# Tutored

<p class="tagline">Bring your own material. Speak your language. Learn your way.</p>

<p class="lead">A language coach, not just a chatbot. Learners bring what they already study or enjoy, and Pip, the AI coach, turns it into practice. I designed it, built it and run it.</p>

<ul class="facts">
<li><span>My role</span>Founder and platform owner</li>
<li><span>When</span>July 2026 to today</li>
<li><span>Status</span>Live at <a href="https://tutored.app">tutored.app</a></li>
</ul>

## The problem

A general AI chat gives a quick answer, but learning a language needs what comes after it. New words scroll away, mistakes are forgotten, and nobody keeps track.

## What Tutored does

<ul class="tiles">
<li><strong>Uses your own material</strong>Photograph a word list or a textbook page, and it becomes an exercise.</li>
<li><strong>Explains in your language</strong>Pip answers in the language the learner knows best.</li>
<li><strong>Offers several ways to practise</strong>Reading aloud, dictation (typed, or on paper with one photo) and translation.</li>
<li><strong>Remembers</strong>Words are kept in a personal dictionary, and mistakes come back for review.</li>
</ul>

The app is available in five languages, and learners can practise more than 20.

## What I did

- **Designed and built the whole service:** the website, the coach, and everything that runs behind them.
- **Replaced its engine** in December 2026, checking each part of the new one against the old.
- **Built tools for the people behind it:** see Tutored Ops below.

## Tutored Ops, the tools behind it

Tutored Ops is for tutors, content creators and administrators, who use it to turn a textbook into an illustrated course. AI helps read the pages, draw the pictures and check them. A person makes the final choice before a course is published.

<span id="sticker-studio"></span>It includes a sticker studio: an iPad app for reviewing and approving the stickers used in the lessons.

## What it shows

- **Building for people everywhere.** One product that works across languages.
- **Seeing the whole operation.** Not only the app, but the tools and steps the staff need.

<details class="technical">
<summary>Technical details, for engineers</summary>

- **System:** a SvelteKit web app in front of a Go API with PostgreSQL. The API covers sign-in, plans and credits, the coach, speech and media.
- **AI:** language models, speech-to-text and text-to-speech, with use metered per learner.
- **Connections:** an MCP server with OAuth lets learners link their own AI assistant to their dictionary and practice records.
- **Tutored Ops:** a React console over a TypeScript API, with a publishing pipeline and AI inspection of each picture. The sticker studio is a native iPad app in Swift.

**Technologies:** Go, SvelteKit, TypeScript, PostgreSQL (Supabase), React, Swift, SwiftUI, MCP, OAuth, Vercel

</details>
