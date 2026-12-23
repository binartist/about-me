# Tutored

<p class="tagline">Your own words. Your own mistakes. Get tutored.</p>

<p class="lead">A language coach that learns from each person’s own writing and practice. It shows them the mistakes they keep making and turns those into exercises. I designed it, built it and run it.</p>

<ul class="facts">
<li><span>My role</span>Founder and platform owner</li>
<li><span>When</span>July 2026 to today</li>
<li><span>Status</span>Live at <a href="https://tutored.app">tutored.app</a></li>
</ul>

<figure class="film"><video controls playsinline preload="none" width="1280" height="720" poster="../icons/video_tutored.jpg" aria-label="What Tutored does, in about a minute, with sound"><source src="https://tutored.app/_app/immutable/assets/tutored-pitch.50bDWqcO.mp4" type="video/mp4" /></video><figcaption>One minute, with sound. The learner and her messages are made up.</figcaption></figure>

## The problem

Most language courses teach from somebody else’s sentences. People already write plenty of their own, in chats and in practice, and repeat the same few mistakes without noticing. A general AI chat can answer a question, but it doesn’t keep a record of every word and mistake.

## What Tutored does

<ul class="tiles">
<li><strong>Finds the mistakes you repeat</strong>From your practice, and from the AI chats you choose to save. They become exercises made from your own sentences.</li>
<li><strong>Shows what to work on</strong>A progress page shows where you slip most and what is going well.</li>
<li><strong>Uses your own material</strong>Photograph a textbook page, and it becomes an exercise.</li>
<li><strong>Explains in your language</strong>Pip, the AI coach, answers in the language you know best.</li>
<li><strong>Offers several ways to practise</strong>Reading aloud, dictation (typed, or on paper with one photo), translation and correction.</li>
<li><strong>Brings back what you missed</strong>Saved words and missed questions return for review.</li>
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
