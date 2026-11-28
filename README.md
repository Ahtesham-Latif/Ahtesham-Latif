# Ahtesham Latif

**BBIT student at the University of the Punjab · Building toward backend engineering and practical AI systems · Lahore, Pakistan**

I build backend services and AI-powered products with real-world constraints in view: validated data paths, non-blocking integrations, and how useful products get discovered.

[Portfolio](https://ahteshamlatif.netlify.app) · [LinkedIn](https://linkedin.com/in/ahtesham-latif) · [Résumé](https://ahteshamlatif.netlify.app/Ahtesham_Latif_CV.pdf) · [Email](mailto:ahteshamlatif22@gmail.com)

**Core stack:** TypeScript · Node.js · PostgreSQL · C++17 · Azure AI Foundry · Docker

![Midnight-blue system map showing a request passing through validation and data or an agent to a response, with a separate reject, fallback, and report path.](assets/system-dossier.svg)

## Selected work

### [SignalLead — embeddable lead capture](https://github.com/Ahtesham-Latif/flyrank-capstone-widgetplatform-)

A widget platform for collecting leads from websites the backend does not control. The submission path handles widget origin configuration, validates required fields with Zod, applies a honeypot, and stores accepted data before starting optional webhook delivery in the background. Public submissions are limited to **5 per IP per 15 minutes**—an abuse guardrail, not a load-test result.

`Node.js` · `Express` · `PostgreSQL` · `Docker Compose` · [Walkthrough](https://www.youtube.com/watch?v=xPVfMLXpwUc)

### [MARTA — AI Knowledge Builder](https://github.com/Ahtesham-Latif/AI_KNOWLEDGE_BUILDER_BACKED_BY_MARTA)

Turns a topic into structured learning material with sources. The backend streams Azure AI Foundry output over SSE; the client parses partial JSON as it arrives so the interface can build the response incrementally instead of waiting for one large block. The endpoint caps topics at **1,000 words** and checks for required response fields. The project also generates server-rendered PDFs.

`Azure AI Foundry` · `TypeScript` · `React` · `SSE` · `Puppeteer` · [Demo](https://www.youtube.com/watch?v=XnnfZWsPxfo)

### [The TieBreaker — AI decision support](https://github.com/Ahtesham-Latif/Tie-Breaker-App)

Explores an “A or B?” question through comparison, pros and cons, SWOT, or a verdict. The API streams model output and reshapes it for the client; Supabase stores decision history as structured data. The public Azure deployment is currently offline, as noted in the project repository.

`Azure AI Foundry` · `Node.js` · `TypeScript` · `Supabase` · `SSE`

### [Medical appointment booking in C++](https://github.com/Ahtesham-Latif/crow_server)

A Crow and SQLite scheduling app. The booking flow checks slot availability, uses server-side session context for follow-up actions rather than putting record IDs in URLs, and dispatches n8n notifications on a background thread so notification work does not hold up the response.

`C++17` · `Crow` · `SQLite` · `OpenSSL` · `n8n`

## How I approach systems

The interesting work often happens at handoffs: validate visitor input before saving it, turn a stream of model text into data a UI can consume, and keep integrations from blocking the main response. I also try to distinguish responsiveness from reliability: a fire-and-forget webhook makes a request quicker, but without a durable queue it is not a delivery guarantee.

My SEO experience and business studies shape the questions I bring to product work: who needs this, what problem does it solve, and how will the right people discover it? I want to build backend and AI systems with those practical constraints in view.

## A little more context

Studying **BBIT** at the **Institute of Business & Information Technology, University of the Punjab**; earlier studied **ICS at Government College University, Lahore**. I completed the **[Google AI Essentials Professional Certificate](https://www.coursera.org/account/accomplishments/professional-cert/YPG8YYP8PWWW)** and the **[McKinsey.org Forward 10-week program](https://www.credly.com/badges/50d9c184-bd68-45e5-8961-1c1b48f0b1c0/public_url)**. Outside software, I played regional U-19 cricket.
