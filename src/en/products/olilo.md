# Olilo

<p class="tagline">See what the big investors hold.</p>

<p class="lead">Large investment firms in the US must publish what they own. Olilo turns those filings into charts that people can compare. I built all of it.</p>

<ul class="facts">
<li><span>My role</span>Full-stack product engineer</li>
<li><span>When</span>April 2026 to today</li>
<li><span>Type</span>Independent contract</li>
</ul>

## The problem

The filings are public, but they are long data files that are hard to read or compare.

## What Olilo does

<ul class="tiles">
<li><strong>Collects the filings</strong>It downloads and sorts them automatically.</li>
<li><strong>Shows them as charts</strong>By industry, by holding and from quarter to quarter.</li>
<li><strong>Compares investors</strong>See how large firms differ, side by side.</li>
<li><strong>Explains in words</strong>AI writes a report on what the data shows.</li>
</ul>

## What I did

I was the only developer. I designed it, built it and put it into service: the data collection, the website and the hosting.

<details class="technical">
<summary>Technical details, for engineers</summary>

- **Data:** an asynchronous pipeline from SEC EDGAR (Form 13F), with securities matched through OpenFIGI and classified into GICS sectors.
- **API and web:** FastAPI with sign-in through AWS Cognito, and a SvelteKit app with ECharts.
- **Hosting:** Docker behind an Nginx reverse proxy with TLS.

**Technologies:** Python, FastAPI, SQLAlchemy, PostgreSQL, SvelteKit, TypeScript, ECharts, Tailwind CSS, Docker, Nginx, AWS Cognito

</details>
