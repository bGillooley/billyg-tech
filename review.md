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








# Ask SITE: questions for SITE before we begin

**Purpose:** Before choosing between an off-the-shelf product and a custom build for Ask SITE, I need a few facts that only SITE has. Your answers decide what we test first, what the first version includes, and what it will cost to run.

**From:** [Your name], **To:** Executive Director, SITE, **How your answers will be used:** to plan a short trial using a handful of SITE reports, and then to prepare the final recommendation, scope and cost estimate for Ask SITE.

## Context

Ask SITE will be a members-only assistant. Members type a question in everyday language, such as "What did US buyers say about South Africa in 2026, and how has that changed since 2024?" They get a plain-English answer with links to the exact report pages it came from.

The reports themselves are the easy part. The hard part is getting numbers out of charts and tables accurately, and comparing years fairly. Before committing to a build, I'll run a small trial: a few real SITE reports and about 30 test questions, comparing two ready-made products with a simple custom version.

Some of these questions are about research data, privacy and responsibilities. Please pass them to colleagues where that makes sense.

## How to answer

Please reply by **[date]**. It should take about 30–45 minutes. Write directly under each question. Short answers are fine. "I don't know" or "need to check with X" is useful too, so flag anything you're unsure of rather than skipping it. If something is easier to talk through, write "call" and we'll cover it when we next speak.

## Research material

### Do you have the underlying data behind the charts in your reports, for example the Excel files used to create them?

_Why this matters: this is the single biggest factor in accuracy. With the data behind the charts, the assistant can quote exact figures; without it, figures have to be read from chart images, which is slower and riskier._

>

### If that data exists, who owns it: SITE, or the research partner who produced the report?

>

### Are the raw survey responses (the individual answers, not the published report) available to SITE?

_Why this matters: version 1 will only use figures SITE has already published, but I need to know whether more detailed analysis is possible later._

>

### Were any reports produced with, or paid for by, partners or sponsors?

_Why this matters: if so, we may need their permission before the reports are processed by an outside AI service._

>

### Which 7–8 documents could you send for the trial?

_Ideally three consecutive years of the Incentive Travel Index, two Pulse surveys, one white paper and one quarterly paper._

>

### When could you send them?

>

## Who can use it

### Should Ask SITE be available to all active members, or only certain membership categories?

>

### Should SITE staff have access too?

>

### Roughly how many people would be eligible to use it?

>

### Roughly how many questions a month would you expect members to ask, once it's established?

_Why this matters: running costs rise with usage, so even a rough guess (e.g. "a few hundred" or "a few thousand") helps._

>

### Would you want a limited public version for non-members, for example headline findings only, to promote membership?

>

## What the assistant should and shouldn't do

### Are there topics or types of question the assistant should refuse to answer?

_The brief already rules out forecasts and advice on specific commercial decisions. Is there anything else?_

>

### What should members be told about the limits of the answers, for example in a disclaimer?

>

### Should members be able to ask questions and get answers in languages other than English?

>

### Who at SITE should handle it if a member reports that an answer is wrong?

>

## People and responsibilities

### Who at SITE could act as the research lead for this project?

_Why this matters: someone familiar with the research needs to approve the "correct answers" we test against and check figures taken from new reports. Probably 3–5 hours during the trial, then about an hour per new publication._

>

### How often is new research published?

>

### Who at SITE would send new reports and approve them before they appear in Ask SITE?

>

### Would SITE want a staff dashboard showing which topics members ask about?

_Why this matters: member questions are useful insight for SITE's research planning, but collecting them affects privacy (see the next section)._

>

### Is there any other feature staff or researchers would want that members don't need?

>

## Privacy and data

### Which SITE organisation is legally responsible for member data (the data controller), and in which country?

>

### Is there a person at SITE responsible for data protection or privacy who should review this project?

>

### How long should members' questions be kept?

_A common approach: keep them identifiable for about 90 days, then keep only anonymous totals._

>

### Who at SITE should be allowed to see members' questions?

>

### Does SITE have a preference for where data is stored, for example within the EU?

>

## Website and membership system

### Is it acceptable for version 1 to be its own page, linked from mySITE and the Learn Hub, rather than built into them?

_Why this matters: building it into those sites depends on what Rhythm and Learn Hub technically allow. A linked page with members-only login can launch sooner, and embedding can follow._

>

### Who is SITE's contact at Rhythm Software?

>

### May I contact Rhythm directly about connecting Ask SITE to member logins?

>

### Who is SITE's contact for the Learn Hub platform?

>

### Do Ask SITE pages need to meet a particular accessibility standard?

>

## Ownership and support

### Are you happy for the hosting and AI service accounts to be set up in SITE's name, with SITE paying for them directly?

_Why this matters: it means SITE owns everything from day one and isn't dependent on me to keep the service running._

>

### What level of ongoing support would SITE expect after launch?

_For example: fixes only, adding new reports, regular check-ups when AI models are updated._

>

## Anything else?

### Is there anything I haven't asked about that I should know, such as concerns from members or the board, deadlines, or events where you'd like to launch Ask SITE?



# Ask SITE: integration questions for Rhythm Software

**Purpose:** SITE plans a members-only AI research assistant, "Ask SITE", that signs members in through their existing Rhythm credentials. Your answers decide how sign-in and membership checks are designed, and whether Ask SITE can appear inside the mySITE portal or must be a separate linked site.

**From:** [Your name], developer working on behalf of SITE, **To:** Rhythm Software (SITE account / technical integration contact), **How your answers will be used:** to design Ask SITE's sign-in and access control, and in the scope and cost estimate presented to SITE.

## Context

Ask SITE is a separate web application, planned at `ask.siteglobal.com`. It will not use WordPress for member authentication, and it does not need write access to Rhythm.

Our understanding is that Rhythm provides Auth0-based OIDC/OAuth 2.0 sign-in and REST APIs. We'd like to use the server-side OIDC Authorization Code flow with PKCE. Ask SITE would store only a stable member/contact identifier and a membership eligibility result. No other member data is needed.

Please correct anything in this description that doesn't match how Rhythm works.

## How to answer

Please reply by **[date]**. Short answers, links to documentation and "this depends on SITE's plan" are all useful. If something needs a call, write "call". If a question doesn't apply to Rhythm's setup, please say so and tell us what we should be asking instead.

## Registering Ask SITE for sign-in

### Can SITE register a new OIDC client application for Ask SITE?

>

### Who carries out the registration: SITE through an admin console, or Rhythm on SITE's behalf?

>

### Is there a separate test/sandbox environment, with test member accounts, that we can integrate against before going live?

>

### Which grant types and settings are supported for a server-side web app (Authorization Code with PKCE, confidential client secret, refresh tokens)?

>

### Which allowed callback and logout URLs can be configured, and are wildcard or subdomain URLs allowed?

>

### Is there a single logout mechanism, so that signing out of mySITE also ends Ask SITE sessions?

>

## Member identity

### Which claim in the ID token holds a stable, unique member/contact identifier?

_Why this matters: Ask SITE stores only this ID, so it must never change for a member, for example on an email change or membership renewal._

>

### Is that identifier the same one used by Rhythm's REST APIs?

>

### Which other claims are included by default in the ID token?

_Why this matters: we want as little personal data as possible; we don't need name or email unless it's unavoidable._

>

### Can company/organisation accounts and individual contacts both sign in, and how would we tell them apart?

>

## Checking membership eligibility

### Can membership status (active, lapsed, category) be included as a claim in the token?

>

### If not, which REST API endpoint returns a contact's current membership status and category?

>

### Can a Rhythm security policy or role be used to decide who may access Ask SITE?

_Why this matters: SITE may limit access to certain membership categories, and a policy managed in Rhythm would let SITE staff control this without code changes._

>

### How quickly does a lapse or cancellation in Rhythm show up in the token or API response?

>

### What API authentication method is used for server-to-server calls (client credentials, API key, other)?

>

### Are there API rate limits or usage caps we should design around?

>

## Commercial and support

### Is API and OIDC client access included in SITE's current Rhythm subscription?

>

### If not, what would it cost, and how is it billed?

>

### Who is our technical contact at Rhythm during development?

>

### Are there terms or approvals required before a third-party application connects to SITE's Rhythm instance?

>

### Is there any notice period for changes to the authentication setup or APIs that would affect Ask SITE?

>

## The mySITE portal

### Can the mySITE portal (`myportal.siteglobal.com`) show an external application inside a page, for example via an iframe?

>

### Does the portal set any headers (such as a Content Security Policy) that would block embedding `ask.siteglobal.com`?

>

### Can SITE add a custom menu item or link in mySITE that points to Ask SITE?

>

### If a member is already signed in to mySITE, will they be signed in to Ask SITE automatically through the shared Auth0 session?

_Why this matters: members shouldn't have to sign in twice._

>

## Learn Hub

### Does SITE's Learn Hub (Cadmium Elevate) currently sign members in through Rhythm/Auth0?

>

### If it does, is that the same Auth0 tenant and session that mySITE uses?

>

## Anything else?

### Is there anything we haven't asked that we should know, such as other SITE integrations, known limitations, or similar projects you've supported?

>


