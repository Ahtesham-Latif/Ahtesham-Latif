# Ahtesham Latif

**Backend & AI systems · Practical AI applications · BBIT student · Lahore, Pakistan**

I like the parts of software that don't fit in a screenshot: the request you reject, the database rule that prevents two bookings, the AI response you don't trust until its shape is checked. I build backends and practical AI applications around those details.

![Blueprint showing a request passing through validation and data or an AI agent to a response, with a separate failure-handling path.](assets/system-dossier.svg)

[Portfolio](https://ahteshamlatif.netlify.app) · [LinkedIn](https://linkedin.com/in/ahtesham-latif) · [Résumé](https://ahteshamlatif.netlify.app/Ahtesham_Latif_CV.pdf) · [Email](mailto:ahteshamlatif22@gmail.com)

## A few systems, and the decisions inside them

### SignalLead — an embeddable lead-capture platform

Built during my AI Engineering internship at **FlyRank AI** (July–September 2026). A widget can be embedded on a website the API doesn't control, so submissions cross an untrusted boundary. SignalLead checks origins, validates payloads with Zod, rate-limits requests, catches bots with a honeypot, falls back between Geo-IP providers, and sends n8n notifications outside the response path.

`Node.js` · `Express` · `TypeScript` · `PostgreSQL` · `Docker Compose` · `Nginx`

[Code](https://github.com/Ahtesham-Latif/flyrank-capstone-widgetplatform-) · [Walkthrough](https://www.youtube.com/watch?v=xPVfMLXpwUc)

### MARTA — structured AI Knowledge Builder

A topic goes in; a source-linked learning artifact comes out. The Azure AI Foundry agent grounds research with Bing, returns structured content for different personas, streams partial JSON over SSE, and exports a PDF through Puppeteer. I wanted the interface to show usable knowledge as it arrives—not a spinner followed by a wall of text.

`Azure AI Foundry` · `Bing grounding` · `React` · `TypeScript` · `Node.js` · `SSE` · `Puppeteer`

Built for Microsoft Agents League 2026. [Code](https://github.com/Ahtesham-Latif/AI_KNOWLEDGE_BUILDER_BACKED_BY_MARTA) · [Demo](https://www.youtube.com/watch?v=XnnfZWsPxfo)

### The TieBreaker — an AI decision app

Turns an “A or B?” question into comparison matrices, SWOT profiles, and a contextual verdict. I connected Azure AI Foundry to a streaming backend and used Supabase to keep past decisions. I deployed it and tested it with around 20 users; its public Azure deployment is now offline.

`Node.js` · `TypeScript` · `Azure AI Foundry` · `Supabase` · `SSE`

[Code](https://github.com/Ahtesham-Latif/Tie-Breaker-App) · [Demo post](https://www.linkedin.com/posts/ahtesham-latif_25s-5s-watching-activity-7478183892768792577-REqn)

### Medical appointment booking in C++17

A booking form is not enough to prevent a race. A composite SQLite uniqueness constraint protects each doctor/slot/date combination; session-based navigation keeps database IDs out of URLs, and n8n notifications run asynchronously after booking or cancellation.

`C++17` · `Crow` · `SQLite` · `OpenSSL` · `n8n`

[Code](https://github.com/Ahtesham-Latif/crow_server)

## How I approach the work

Define the API contract before the UI depends on it. Treat external input and model output as untrusted. Keep important invariants close to the data. Know what happens when an upstream service fails. These are not rules on a poster; they're decisions I had to make in the projects above.

## The toolkit

**Backend & APIs** — Node.js, Express, C++/Crow, REST, OpenAPI, SSE, webhooks  
**AI & agents** — Azure AI Foundry, grounded search, structured outputs, agent workflows  
**Data** — PostgreSQL, SQLite, Supabase  
**Cloud & security** — Azure App Service, Docker Compose, GitHub Actions, TLS/OpenSSL, origin validation, rate limiting  
**Frontend & integration** — React, TypeScript, Vite, Tailwind CSS, Puppeteer, n8n

## Search, product, and the person using it

A product can work perfectly and still be hard to find. I care about that last mile: how search visibility, useful content, and product decisions bring the right person to the right solution. My own portfolio uses canonical and social metadata, Person JSON-LD, a sitemap, `robots.txt`, and `llms.txt`.

## Outside the code

I'm studying **BBIT** at the Institute of Business & Information Technology, University of the Punjab; before that, I studied **ICS at Government College University, Lahore**. I completed the **McKinsey.org Forward 10-week program** ([verified badge](https://www.credly.com/badges/50d9c184-bd68-45e5-8961-1c1b48f0b1c0/public_url)) and earned the **Google AI Essentials Professional Certificate** ([Coursera credential](https://www.coursera.org/account/accomplishments/professional-cert/YPG8YYP8PWWW)). I played regional U-19 cricket, with one regional-level match appearance.

## What I'm working toward

Backend architecture for AI systems that are grounded, integrated into useful products, and honest about failure—not just impressive in a demo. I'm also learning how technical SEO and product thinking affect whether those systems get discovered and used.

## Contact

[Portfolio](https://ahteshamlatif.netlify.app) · [LinkedIn](https://linkedin.com/in/ahtesham-latif) · [Email](mailto:ahteshamlatif22@gmail.com) · [Credly](https://www.credly.com/users/f23ba044-ahtesham-latif)

> **GitHub is just storage. You are the system.**
