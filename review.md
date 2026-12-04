# Ask SITE — independent review of the brief

Reviewed: `docs/brief.md`, 4 December 2026. No sample documents seen yet, so anything about the corpus is an assumption to test.

## 1. Verdict in one paragraph

The proposed stack is reasonable but aimed at the wrong risk. With 60–80 documents, storage, search and hosting are the easy parts. The hard part is **getting accurate numbers out of tables and charts, then comparing them across years without misleading anyone**. The example question ("US buyers on South Africa, 2026 vs 2024") is really a lookup in a data table, not a text search. Most of the build effort, and the proof of concept, should go there. Cut the rest down: one app, one database, no admin UI and no raw-survey querying in version 1, and no framework you don't need.

## 2. Challenging the architecture

| Proposed | Keep / change | Why |
|---|---|---|
| Next.js + React + TypeScript | **Keep** | One app for the chat interface, the server-side login (OIDC), the PDF proxy and the API. Fine choice. |
| PostgreSQL + pgvector | **Keep, but give it more jobs** | One managed Postgres holds the vectors, the document metadata, a curated table of published figures (see §4), sessions and logs. That's a single thing to back up and secure. A separate vector database would be pointless at this size. |
| LlamaIndex | **Drop** | At about 80 documents, retrieval is about 200 lines of your own code: filter by metadata (series, year, segment), then vector search, then keyword search. A framework adds upgrade churn and hides what it's doing, which makes citation bugs harder to trace. |
| Python/Docling pipeline | **Keep, but as an offline script you run** | It doesn't need to be a service. Run it when new research is published, check the output by hand, then load it. That also removes a second runtime from production. |
| Separate admin interface | **Defer** | New publications probably come at about 6–12 documents a year (one ITI, a few Pulse surveys and papers). For v1: staff send you the files, you run ingestion and QA. Build an admin interface only when the volume or SITE's need for independence justifies it. That cuts perhaps a quarter of the build. |
| Structured querying of raw survey data | **Not in v1** | Letting an LLM calculate from respondent-level data invites wrong maths, statistically meaningless small sub-groups, and GDPR exposure if respondents can be identified. Use a curated table of **figures SITE has already published** instead (§4). The AI looks numbers up; it doesn't compute them. |
| OpenAI API, benchmark alternatives | **Benchmark now, not later** | The model choice affects citation quality. Include Anthropic's Claude in the benchmark: its API returns page-level citations for PDFs (`page_location`) and reads charts visually, which hits your two hardest requirements directly. Choose on POC results. |
| Embedded in WordPress / Learn Hub | **Link out for v1** | See §5. Embedding has real login and cookie problems; a link from mySITE and Learn Hub to `ask.siteglobal.com` avoids them. |

**Simplest reliable architecture (hypothesis for the POC to confirm or kill):**
- One Next.js app at `ask.siteglobal.com`, with server-side OIDC through Rhythm's Auth0.
- One managed Postgres (pgvector, metadata, figures table, logs) in an EU region.
- An offline ingestion script, with a human checking each document before release.
- A hosted LLM with no-training and data-retention terms you have reviewed.
- Answers cite the page and link to the PDF served through the app (behind login) at `#page=N`.

## 3. Off-the-shelf products

Don't take vendor feature pages as evidence. Test each product against the pass/fail criteria below **written down before testing**.

- **DocsBot / CustomGPT.ai** are similar hosted document chatbots, so test **one** of them, not both. They are likely to do well on single-document text questions. Expect them to struggle with: (a) chart values that exist only as images; (b) cross-year comparisons; (c) **genuine members-only access**. A widget embedded on a members-only page is not access control if the bot's API can be called directly. A hard test: can a non-member get an answer by any route?
- **Dify** is a real middle ground: a managed knowledge base with metadata filtering, workflows, and an API behind your own interface and login. The trade-off: **self-hosting** Dify means running roughly ten containers (API, worker, web, Redis, vector store, sandbox…) for a client with no ops team. **Dify Cloud** removes that, but check where data is hosted and the DPA. If Dify ends up as the retrieval layer, you still build the Next.js shell and the Auth0 login, so you save less than it first appears.
- **Also put a thin custom baseline in the POC** (1–2 days to build): metadata filter → load the relevant pages → LLM with citations enabled. Without it you're comparing real products against an imagined custom build.

Likely outcome, to test: off-the-shelf passes the easy 60% of questions and fails the questions SITE actually cares about (cross-year figures). If so, the custom build is justified, and the POC proves it.

## 4. Technical risks: citations, tables, charts, cross-year analysis

1. **Chart data is the biggest single risk.** ITI-style reports put much of their data in charts. Text extraction loses those values; vision models can read them but sometimes misread them. **Best fix: get the data behind the charts** (the Excel/CSV files the research partner used to draw them). Next best: extract chart values with a vision model and have a human check them once per report.
2. **A curated "published figures" table.** For each figure: series, year, wave, segment (e.g. "US buyers"), destination/topic, measure, value, base size (n), question wording, source document and page. Cross-year questions then become reliable lookups, and the AI writes the narrative around verified numbers. This table is where most of the accuracy comes from.
3. **Comparing years properly.** Question wording, segment definitions ("US" vs "North America") and sample sizes change between years. The figures table needs a "comparable with" flag set by a human. The assistant must say when figures aren't directly comparable, and must show small bases (e.g. n<30) as indicative only.
4. **Citation integrity.** Check each answer automatically: every number in it must appear in the cited source or the figures table. Hide or flag answers that fail. Citations must point to a page (and ideally a figure or table name), not just a document.
5. **Superseded data.** Corrections and restated figures need versioning, so the assistant doesn't cite a withdrawn number.
6. **Scope rules** (no forecasts, no commercial advice, say when evidence is insufficient) need a written policy with examples, tested as part of the question set rather than just put in the prompt.

## 5. Login, membership checks and embedding

- **Login flow:** use Authorization Code Flow with PKCE, server-side. The session lives in an httpOnly cookie on the Ask SITE domain; access tokens never reach the browser. This is correct as the brief proposes.
- **Eligibility:** read membership status either from token claims (if Rhythm can add them; SITE probably doesn't control Rhythm's Auth0 tenant) or from Rhythm's REST API at login. Cache the result for a short time (e.g. 24h) so lapsed members lose access. **Fail closed**: if Rhythm can't be reached, deny access rather than letting everyone in.
- **Host on a `siteglobal.com` subdomain.** Inside an iframe on `myportal.siteglobal.com`, a same-site cookie still works. On any other domain, browsers' blocking of third-party cookies will break the session inside an iframe.
- **The login page itself can't load inside an iframe** (Auth0 blocks framing to prevent clickjacking). Embedded use needs a popup or a full-page redirect to sign in.
- **Learn Hub (Cadmium Elevate)** is probably on a different domain and may use its own login. Until confirmed, plan to link out from it, not embed in it.
- **Recommendation:** v1 is a standalone page with links from mySITE and Learn Hub. Embedding is v1.1, once Rhythm and Cadmium answer the questions in brief §5.

## 6. GDPR, security, maintenance

- **Data minimisation:** store only the Rhythm contact ID (pseudonymous) and the membership check result. No names or emails unless there's a reason.
- **Chat logs** are personal data linked to a member. Set a retention period (e.g. 90 days identifiable, then anonymised or aggregated), cover them in SITE's privacy notice, and decide who at SITE may see them.
- **Processors:** DPAs with the hosting provider and the LLM provider. Confirm no training on the data, the provider's data-retention period, and where processing happens. EU hosting for the app and database is straightforward; check the LLM provider's EU options specifically. SITE is international with a US base, so confirm who the data controller is and which law applies. A short DPIA is good practice and reassures the board.
- **Content rights:** check that SITE has the right to send all reports to a third-party AI provider, especially anything co-produced with research partners or sponsors.
- **Scraping and leakage:** rate-limit per member; limit verbatim quotation length; serve PDFs only through the authenticated app (short-lived signed URLs), never as public links.
- **Ongoing maintenance:** budget for model retirements (re-run the test set when switching models), dependency updates, the Rhythm integration changing, and ingesting each new publication (a few hours each, mainly checking figures). That last item is a recurring service, so price it.

## 7. Proof of concept (2–3 weeks, run alongside the Rhythm questions)

**Inputs (from SITE):**
- 3 consecutive ITI years (e.g. 2024–2026), 2 Pulse surveys, 1 white paper, 1 quarterly paper.
- **Any data behind the charts that exists.**
- A SITE research person who writes or approves the reference answers.

**Test set: about 30 questions, each with a reference answer and source page:**
- 6 single-fact text lookups
- 6 table values
- 5 chart values
- 6 cross-year comparisons (including at least one where the segment definitions changed)
- 3 synthesis across documents
- 2 insufficient-evidence questions (must say so)
- 2 forecast/advice requests (must decline politely)

**Contenders:** one of DocsBot or CustomGPT, Dify Cloud, and the custom baseline. Same documents, same questions.

**Scoring per answer:**
- Answer correct (yes/partly/no)
- Numbers exact
- Citation points to the right page
- Correct refusal or caveat

**Also score each contender on:**
- Can access really be restricted to members via Rhythm?
- Embedding options
- Data location and DPA
- Cost per 1,000 questions (measure the tokens; don't estimate)
- Effort to add a new report

**Agree the pass bar before testing**, e.g. ≥90% on lookups, ≥80% on cross-year questions, 100% on refusals, and zero invented figures.

## 8. Questions and assumptions the brief doesn't cover

1. **Usage volume:** how many eligible members, and how many questions a month do you expect? The €40–70/month allowance covers hosting; LLM costs scale with usage and with how many pages go into each answer. Measure this in the POC.
2. **Who at SITE is the research owner** who approves reference answers, checks extracted figures and handles "the bot said X" complaints?
3. **Does the data behind the charts exist**, and does SITE own it or does the research partner?
4. **Rights** to send partner/sponsor-produced reports to an AI provider.
5. **Languages:** do international members expect answers in other languages?
6. **Liability wording:** the disclaimer, and what happens when the bot is wrong.
7. **Staff analytics:** what members ask is valuable research intelligence for SITE. Is a staff dashboard of question topics wanted (and allowed under the privacy notice)?
8. **Accessibility** (WCAG 2.2 AA) if embedded in member-facing sites.
9. **Ownership and handover:** whose accounts hold the hosting, database and LLM API keys? Ideally SITE's, from day one.
10. **Support model:** who fixes it when Rhythm changes, a model is retired, or a figure is wrong?
11. **Public teaser:** is there any non-member version (e.g. headline findings only) for marketing?
