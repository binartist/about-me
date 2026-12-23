# MapGenie

<p class="tagline">Connecting shipping partners faster, with AI.</p>

<p class="lead">A system for the shipping company Maersk that uses AI to connect new business partners. I designed its AI core and helped build it, as part of an IBM team.</p>

<ul class="facts">
<li><span>My role</span>Senior Application Architect and AI Engineer</li>
<li><span>When</span>April 2025 to June 2026</li>
<li><span>Client</span>A.P. Moller - Maersk, through IBM</li>
</ul>

## The problem

Every shipping partner sends its orders and documents in its own format. Matching each one to the company’s own standard took skilled people many hours.

## What MapGenie does

It reads the partner’s format, suggests how each part matches, and explains how sure it is. An expert reviews and approves the result, and each decision helps with the next partner.

## Results

<ul class="tiles">
<li><strong>23 hours to 30 minutes</strong>The effort to change a partner’s set-up, after the February 2026 launch.</li>
<li><strong>About 46 times more</strong>The amount of work it can handle.</li>
<li><strong>No live incidents</strong>None caused by the AI since launch.</li>
<li><strong>Three award categories</strong>Danish Digital Award: Best in Digital Business Solutions, Best in Innovative Use of Technology, and Best Use Of Data.</li>
</ul>

See the [Danish Digital Award site](https://danishdigitalaward.dk/).

## What I did

- **Designed the AI core:** the part that suggests matches, and the knowledge base it learns from.
- **Built the review step:** experts see how sure the AI is and what would change, then approve it.
- **Set the safety rules for the AI,** so that text planted in a document can’t easily mislead it.
- **Helped put it into service** on the client’s cloud.

<details class="technical">
<summary>Technical details, for engineers</summary>

- **AI:** retrieval over message standards and past mapping decisions, LLM-assisted field mapping, and agentic workflows for validation and transformation.
- **Review:** confidence scores and approval based on differences.
- **Security:** defences against prompt injection, path validation and workspace isolation.
- **Platform:** Azure (AKS, PostgreSQL, Blob, Entra ID, Monitor), working with the Seeburger integration platform.

**Technologies:** Python, FastAPI, React, TypeScript, PostgreSQL, pgvector, LLM APIs, EDIFACT and ANSI X12, Azure, GitHub Actions

</details>
