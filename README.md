<p align="center">
  <img src="assets/system-dossier.svg" alt="Midnight-blue systems schematic: GitHub is just storage; you are the system. Request, contract, state, response, and failure paths." />
</p>

# Ahtesham Latif

**Backend & AI systems · BBIT student · Lahore, Pakistan**

I build around the part between request and response: what a system accepts, what it trusts, and what it does when a dependency lets it down. My aim is practical backend engineering and AI applications—not AI for its own sake.

[Portfolio](https://ahteshamlatif.netlify.app) · [LinkedIn](https://linkedin.com/in/ahtesham-latif) · [Résumé](https://ahteshamlatif.netlify.app/Ahtesham_Latif_CV.pdf) · [Email](mailto:ahteshamlatif22@gmail.com)

> **GitHub is just storage. You are the system.**

## How I Think About Systems

Start with the boundaries. Validate input before side effects. Give APIs and AI outputs an explicit contract. Put data invariants where the data lives. Keep optional work—like notifications—out of the critical response path. Those choices show up in the systems below: a public widget, a knowledge agent, a decision app, and a booking service.

## Selected Systems

### 01 / SignalLead — embeddable lead-capture platform

A widget can run on a site its backend does not control. SignalLead lets an owner create a form, embed it with one script tag, and collect submissions in a tenant-isolated service. I handled that boundary with origin checks, Zod validation, IP rate limits, a honeypot, Geo-IP fallbacks, and asynchronous n8n notifications; Docker Compose connects the Node API, PostgreSQL, Nginx, and React dashboard.

`Node.js` · `Express` · `TypeScript` · `PostgreSQL` · `Docker Compose` · `Nginx` · `n8n`

[Repository](https://github.com/Ahtesham-Latif/flyrank-capstone-widgetplatform-) · [Architecture walkthrough](https://www.youtube.com/watch?v=xPVfMLXpwUc)

### 02 / MARTA — structured AI Knowledge Builder

A topic should become something a person can learn from, not another wall of chat text. MARTA uses an Azure AI Foundry agent with Bing grounding to produce persona-based, source-linked learning modules. The app streams partial JSON over SSE, validates the structure, and exports the finished dashboard through Puppeteer.

`Azure AI Foundry` · `Bing grounding` · `React` · `TypeScript` · `Node.js` · `SSE` · `Puppeteer`

Built for Microsoft Agents League 2026. [Repository](https://github.com/Ahtesham-Latif/AI_KNOWLEDGE_BUILDER_BACKED_BY_MARTA) · [Demo](https://www.youtube.com/watch?v=XnnfZWsPxfo)

### 03 / The TieBreaker — AI decision app

For an “A or B?” decision, it returns comparison matrices, SWOT profiles, and a context-aware verdict. I built a streaming backend around Azure AI Foundry, persisted saved decisions with Supabase, and deployed the app for early users. The public Azure deployment is offline now; the code and demo post remain available.

`Node.js` · `TypeScript` · `Azure AI Foundry` · `Supabase` · `SSE` · `GitHub Actions`

[Repository](https://github.com/Ahtesham-Latif/Tie-Breaker-App) · [Demo post](https://www.linkedin.com/posts/ahtesham-latif_25s-5s-watching-activity-7478183892768792577-REqn)

### 04 / C++17 medical appointment system

Concurrent bookings should not be able to claim the same slot. A composite SQLite uniqueness constraint enforces that invariant; session-based navigation keeps database IDs out of URLs, while HTTPS and background n8n webhooks handle transport and notifications.

`C++17` · `Crow` · `SQLite` · `OpenSSL` · `n8n`

[Repository](https://github.com/Ahtesham-Latif/crow_server)

## Technical Toolkit

- **Backend & APIs:** Node.js, Express, C++17/Crow, REST, SSE, OpenAPI/Swagger, webhooks
- **AI & agents:** Azure AI Foundry, grounded search, structured output, agent workflows
- **Data:** PostgreSQL, SQLite, Supabase
- **Cloud & security:** Azure App Service, Docker Compose, GitHub Actions, TLS/OpenSSL, origin validation, rate limiting
- **Frontend & integration:** React, TypeScript, Vite, Tailwind CSS, Puppeteer, n8n

## Search Is Part of the Product

A useful product still has to be found. I care about technical SEO and the path from search result to a page that answers the user's question. My portfolio uses canonical and social metadata, Person JSON-LD, a sitemap, `robots.txt`, and `llms.txt`—discoverability treated as part of the build, not a last-minute badge.

## Beyond the Code

I'm studying for a **BBIT** at the Institute of Business & Information Technology, University of the Punjab. Before that, I studied **ICS at Government College University, Lahore**.

I completed the **McKinsey.org Forward 10-week program** ([verified badge](https://www.credly.com/badges/50d9c184-bd68-45e5-8961-1c1b48f0b1c0/public_url)) and earned the **Google AI Essentials Professional Certificate** ([Coursera credential](https://www.coursera.org/account/accomplishments/professional-cert/YPG8YYP8PWWW)). These are learning credentials, not employment at McKinsey.

Before software, I played regional U-19 cricket: **one regional-level match appearance**. That is the whole stat line; the discipline stuck around longer than the scorecard.

## Current Direction

Grounded AI workflows, dependable backend architecture, and the product decisions that help useful software reach the right people. I want AI features to behave like part of a system—with defined inputs, useful outputs, and deliberate failure paths.

---

[Portfolio](https://ahteshamlatif.netlify.app) · [LinkedIn](https://linkedin.com/in/ahtesham-latif) · [Credly](https://www.credly.com/users/f23ba044-ahtesham-latif) · [Say hello](mailto:ahteshamlatif22@gmail.com)

*I care about the bit after `git push`: whether it works for someone.*
