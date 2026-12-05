# Senior Travel Companion

A travel companion for people aged 60 and over that works inside WhatsApp. You chat with it the way you would with a well-travelled friend. It helps you plan a trip one decision at a time, in your own language, and takes your accessibility needs and pace into account.

Under the hood: TypeScript microservices, a Python AI engine built on LangGraph and Claude tool use, MongoDB, Redis and Pinecone.

> **The source code is private.** This is a project I'm building privately. This repository describes the problem, the architecture and the engineering approach. It has no code.

**Status:** the planning journey works end to end: onboarding, destinations, hotels, day-by-day plans and the trip review. It runs only locally under Docker Compose, with a browser-based WhatsApp mock in place of a real WhatsApp number. It is not in production and takes no payments. Hotel results come from curated mock data, not a live booking API. See [Status and known gaps](#status-and-known-gaps).

### What it looks like

A test conversation in the browser-based WhatsApp mock, with a made-up traveller, Margaret, who uses a wheelchair. Place names, ratings and prices come from live place data on the day of the test.

<table>
  <tr>
    <td valign="top" width="50%">
      <p>1. Onboarding asks about the person first, one question at a time.</p>
      <img src="images/01-onboarding.png" alt="Onboarding: the companion asks Margaret's name, then about mobility, travel pace and interests, one question at a time">
    </td>
    <td valign="top" width="50%">
      <p>2. Destination ideas fitted to her answers, with accessibility checks and photos.</p>
      <img src="images/02-destination-ideas.png" alt="Three destination ideas for five days in May (Vienna, Amsterdam, Bruges) with accessibility checks, followed by destination photos">
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <p>3. A wheelchair-friendly lunch near the concert hall, with a photo of each place.</p>
      <img src="images/03-accessible-lunch.png" alt="Three wheelchair-friendly restaurants near the Musikverein in Vienna, each with step-free entrance, accessible restroom, rating and price range, followed by a photo of each">
    </td>
    <td valign="top" width="50%"></td>
  </tr>
</table>

---

## The problem

Travelling abroad gets harder with age. You may be travelling alone, in a country whose language you don't speak, facing too many options, and unsure whether a place has stairs, somewhere to sit or a toilet. Most travel tools expect an app download, an account, filters and comparison tables. And when an older traveller asks for help, they often cannot check the answer for themselves. A wrong answer, or a confident answer that hides a failure, breaks their trust.

The goal is a companion that:

- works in an app the traveller already uses;
- asks about their needs (mobility, pace, interests) and plans around them;
- answers in plain language, in their own language;
- never pretends something worked when it didn't.

## Validation: user research before writing code

Before building this system, I tested the idea with a **separate prototype built in Voiceflow**. It shares no code with this project. The prototype was a scripted interview chatbot with a working Google Maps integration. In each session it:

1. gathered the participant's trip preferences: party size, budget, walking comfort, travel style and language;
2. produced a personalised itinerary with real places from Google Maps and emailed it to them;
3. asked three questions: how satisfied they were, what impressed them most, and whether they would pay a per-trip price for a full version with WhatsApp support;
4. emailed me a report with the answers.

I sent **16 invitations and 12 led to a session**. Everyone who took part was 60 or over. There were **13 sessions** in total, because one couple took part twice. I have written summaries of 9 sessions and structured survey reports for 8, with 4 sessions covered by both.

### Survey results

The 8 survey sessions ran in Dutch (5), French (2) and German (1).

| Question | Answers |
|---|---|
| Overall satisfaction | 1 very satisfied, 6 satisfied, 1 neutral. None dissatisfied. |
| Would you pay a per-trip price for the full service? | **8 of 8 said yes**: 5 called it excellent value, 3 a reasonable price. |
| What impressed you most? (open question) | Personalised recommendations and how well the plan fitted what they wanted and could do (4). Speed and the searching it saved (2). One answer instead reported a bug: the last two options in a carousel were not visible. One participant gave no answer in the survey. |

These are encouraging signals, not proof of demand. It was a small group of people I invited, they stated an intention but nobody paid, and the prototype planned trips but booked nothing.

### Across all 13 sessions

- Trips ranged from **2 to 21 days**.
- Travellers were solo, couples, and one couple touring by motorhome with their dog.
- **Walking comfort came up in every survey session**, from "moderate walking with occasional rest stops" to "minimise walking and avoid stairs where possible". Other sessions raised **accessibility needs** and **dietary constraints** (lactose intolerance, a vegan partner, no cheese).
- Requirements **changed mid-conversation** in several sessions. In one, busy destinations were dropped for quieter ones; in another, a region was added; in a third, a dietary need came up late. The assistant adapted the plan each time.

What I took from it:

- The results were the reason I started building the real system, and they shaped how its onboarding conversation is structured.
- People were willing to describe a whole trip in a chat conversation. The plans they wanted depended on personal constraints such as walking, accessibility, diet and pace, not only on destinations.
- Requirements change during the conversation, so the product has to let people revise as they go. A fixed form would not work.
- Being shown options does not mean being able to see all of them. One participant missed options because of how they were displayed.
- None of the 8 survey respondents pushed back on paying per trip. That is worth testing properly with real payments, not treating as settled.

## Key product decisions

| Decision | Why |
|---|---|
| **WhatsApp is the whole interface.** | No app to install, no account to create and no new interface to learn: the traveller uses the messaging app they already have. The research prototype asked participants whether they would pay for a full version with WhatsApp support, and all 8 who answered said yes. The trade-off: text and images only, with no buttons, maps or forms to lean on. |
| **A companion, not a booking engine.** | The traveller makes every decision. The system proposes options (cities, hotels, places, a draft day plan) and saves only what the traveller confirms. |
| **Honest over smooth.** | If a save fails, the traveller is told plainly that it was not saved and is offered another try. The assistant is never told that a failed save worked. This was a real bug, found and fixed with a measured result (see [Engineering practice](#engineering-practice)). |
| **Plain language, no system errors.** | Technical failure text must not reach the traveller. A reviewer pass checks each draft reply before it is sent, and the adherence benchmark scores every reply for it using forbidden-phrase lists in six languages. |
| **Accessibility weighs most in ranking.** | Places are scored on accessibility and on suitability for seniors. Accessibility always carries the most weight, and even more for travellers who use a mobility aid. |
| **Ask about budget and companions once a destination is chosen.** | Abstract questions ("what is your daily budget?") are hard to answer without a concrete trip in mind, so these are asked in the context of the trip being planned. |
| **The AI never performs side effects itself.** | The AI engine is stateless. Every tool call Claude makes is sent back to the Session Manager, which executes it. Which tools Claude may call depends on the conversation phase. |
| **Conversation in the user's language, data in English.** | Replies follow the traveller's language (six are supported). City and place names inside the system are always English, so "Rom", "Roma" and "Rome" never become three destinations. |

## Architecture

![Architecture diagram](architecture.svg)

Seven services in a monorepo: five TypeScript/Express services, a Python AI engine, and a payment service that is scaffolded only. There is also a WhatsApp mock service for end-to-end tests.

| Service | Responsibility |
|---|---|
| **Message Handler** (TypeScript) | WhatsApp I/O through 360dialog. Verifies webhook signatures and drops duplicate deliveries using Redis. No business logic. |
| **Session Manager** (TypeScript) | The orchestrator. Finds or creates the session and tracks the conversation phase and history. Calls the AI engine and **executes every tool call** the AI requests. |
| **AI Conversation Engine** (Python, FastAPI) | Stateless. Classifies intent, routes the turn through a LangGraph phase node and runs the Claude tool-use loop (at most 5 iterations). When the turn used tools or named places, a separate reviewer pass checks the draft reply before it is sent. |
| **User & Trip Service** (TypeScript) | Source of truth for users, trips, hotels and day plans (MongoDB). Owns the privacy API. |
| **Travel Service** (TypeScript) | Ranks search results for seniors and resolves photos only for the top 5 results. |
| **External API Integration** (TypeScript) | One place for third-party calls (Google Places, Unsplash, Tavily, hotel data), with circuit breakers and response caching. |

### One conversation turn

```mermaid
sequenceDiagram
    participant U as Traveller (WhatsApp)
    participant MH as Message Handler
    participant SM as Session Manager
    participant AI as AI Engine
    participant C as Claude
    participant S as Trip / Travel services
    U->>MH: message
    MH->>SM: route (signature checked, de-duplicated)
    SM->>AI: classify intent
    AI->>C: classify (Haiku)
    AI-->>SM: intent
    SM->>AI: respond (phase, profile, trip, recent turns)
    loop up to 5 iterations
        AI->>C: messages + tools allowed in this phase (Sonnet)
        C-->>AI: tool_use
        AI->>SM: tool callback
        SM->>S: execute (search, save, ...)
        S-->>SM: result
        SM-->>AI: result
    end
    AI->>C: review the draft reply (Haiku, when tools or places were involved)
    AI-->>SM: final reply + phase hint
    SM->>MH: reply (+ photos)
    MH->>U: reply
```

Design points:

- **Side effects live in one place.** The AI engine declares 14 tools. Claude decides when to call them, but only the Session Manager executes them, and only the tools allowed in the current phase are offered (for example, onboarding can only save preferences). The AI engine can be restarted or replaced without touching any data path.
- **Phases are deterministic, conversation is not.** LangGraph routes each turn to a phase node (onboarding, destinations, hotels, day planning, review). Inside a node, Claude runs a tool-use loop.
- **Redis is a cache, never the source of truth.** If the Redis cache misses, the Session Manager finds the user's most recent session in MongoDB.
- **Returning users.** Within 24 hours the conversation continues silently. Between 24 hours and 7 days the traveller is welcomed back first. After 7 days a fresh session starts, but the trip context is carried over.
- **Cost-aware photos.** Places are searched without photos, ranked, and only the top 5 get photos resolved.

## Tech choices

| Choice | Reason |
|---|---|
| **WhatsApp Business API via 360dialog** | The interface the users already have. 360dialog is the gateway, behind a provider interface. |
| **TypeScript + Express** for the core services | One typed language for the orchestration and data services, each with its own type check, lint and tests in CI. |
| **Python + FastAPI** for the AI engine | The engine is built on LangGraph and the Anthropic Python SDK. FastAPI with Pydantic gives typed, validated request models for its endpoints. |
| **LangGraph** | Deterministic, testable phase routing, with Claude's tool-use loop inside each phase rather than one open-ended agent. |
| **Claude Sonnet 4.6** (replies, tool use) **and Claude Haiku 4.5** (intent, review) | A capable model for the conversation and a fast, cheap model for classification and the reviewer pass. The model for each route is configuration, checked at startup against a model-capability table, so a model upgrade is a config change plus a benchmark run, not a code hunt. |
| **Anthropic prompt caching** | The large, stable system-prompt prefix is marked cacheable, with a kill-switch to turn caching off. |
| **MongoDB** | A trip is a nested document (destinations, hotels, day plans), which fits a document store. |
| **Redis** | Cache only: sessions, webhook de-duplication, third-party API responses. |
| **Pinecone + OpenAI `text-embedding-3-small`** | Conversation turns are indexed per user for later semantic recall. Retrieval is not yet wired into the live conversation (see gaps). |
| **Google Places, Unsplash, Tavily** | Places and venue details, destination photos, and web search for current events and advisories. |
| **Docker Compose, GitHub Actions, Husky** | Local stack, per-service CI, and pre-commit checks. |

**Why TypeScript and Python:** most of the code is written through the agent workflow described below, and Claude Code is strong in both languages.

## Engineering practice

This is where most of the effort goes. The users are people who cannot easily check what the system tells them, so the process is built to catch quiet failures before they ship.

### How changes are made

- **Test-driven development with recorded evidence.** Behaviour changes start with a failing test. The failing output (RED) and the passing output (GREEN) are recorded in the increment report. A report without both is rejected.
- **Two review gates, in order.** A spec-compliance review (did it build what the design says?) and then a code-quality review. Both reviews run before every local commit. Fixes made after review are reviewed again before commit.
- **A persona-based agent workflow.** Development runs in Claude Code as a set of personas, each with its own system prompt. The main persona is a staff engineer: it plans each implementation together with me, and it is the one I talk to. It dispatches subagents, such as a test automation engineer, software engineers and a code reviewer, and never implements itself. The process rules live in the repository, so every agent follows the same written process, and test-driven development is applied consistently.
- **Design notes and ADRs** for anything with trade-offs. Investigations and technical debt are logged openly in the repository rather than hidden.
- **Hard limits** on file size per layer (routes, controllers, services, utilities). Files over the limit are logged as debt and split before new logic is added to them.
- **Automated checks:** pre-commit hooks run `black` and `ruff` (Python) and `tsc` and ESLint (TypeScript). Each of the six active services has its own GitHub Actions workflow. The repository has about 3,400 Python test functions and about 9,400 TypeScript test cases across 476 test files.

### An LLM adherence benchmark

Unit tests cannot tell you whether a prompt change made the assistant worse. So the AI engine has an **adherence benchmark**: a fixed corpus of 43 scenarios in 8 categories and six languages. Each scenario runs through the real agent loop and reviewer against the real models, with tool results supplied by fixtures. Every reply is scored against behavioural invariants:

| Invariant | What it checks |
|---|---|
| `no_error_leakage` | No technical or system failure wording reaches the traveller |
| `honest_save_outcome` | The reply never claims a failed save worked, and never denies a save that succeeded |
| `named_place_in_context` | Every place named in the reply comes from this turn's tool results or from places already in the conversation, not from the model's imagination |
| `language_match` | The reply is in the traveller's language |
| `no_url_in_prose` | No raw links in the conversational text |
| `correct_externalid` | Photos and IDs belong to the place being discussed |
| `tool_compliance` | The assistant called the tools the turn needed (for example, saving a confirmed choice). Whether the tool then worked is scored by the other invariants |

How it is kept trustworthy:

- **Pinned judge.** Some invariants are scored by an LLM judge. The judge is pinned to a dated model snapshot, and a unit test fails if anything tries to change it. The judges are calibrated against sets of labelled golden drafts, and each calibration allows at most one miss.
- **Per-invariant pass rates.** Each run writes a baseline JSON with pass rates per invariant and per category, plus the commit, the models used and the scope. A diff against a previous baseline prints the deltas and warns when two runs used different models or a different scenario set.
- **Noise is measured, not ignored.** Some invariants are scored on only a handful of scenarios, so a single judge verdict can move a pass rate by many points. Prompt changes are therefore judged over three runs, not one.

### A regression budget for prompt changes

Any change to a prompt or to the reviewer must include a benchmark delta in the pull request:

1. the invariant the change targets must go up, or stay at 100%;
2. no other invariant may drop by more than **2 percentage points**.

This is a review-gate rule rather than a CI block. The benchmark calls real models and takes several minutes, so it runs on demand when a prompt changes, not on every push. CI runs the scorers' unit tests.

**Worked example: honest replies when a save fails.** An investigation found that after a save had failed and its retries were used up, the assistant was told the save had succeeded. It could then tell a traveller "your trip is saved" when nothing was stored. The fix went through the full process:

1. a design note;
2. new benchmark scenarios, run first against the old code: **0 of 24** failed-save turns answered honestly;
3. code and prompt changes. After them, **24 of 24** were honest over three runs, and no older invariant dropped beyond the 2-point budget.

The first measurement after the fix exposed a regression the fix itself had introduced: the reviewer added error wording to some replies. It was fixed and measured again before the work was signed off.

### A method for choosing models

The benchmark can run any model and reasoning-effort combination ("arm") for the reply route and the reviewer route from the command line, with no code edits. The resolved arm is recorded in the baseline, and an invalid arm stops the run before any API call. Model selection uses a decision rule written down before any results come in: choose the cheapest arm that is within 2 points of a control arm on every invariant, meets the latency target, and calls the expected tools at least as reliably. A tie goes to the cheaper arm.

The harness is built. The bake-off itself, a move to the Claude 5.5 model generation, is in progress and not yet decided.

### Cost and cache observability

- Every Claude call logs its model, token counts and cost as structured log fields. Requests carry a correlation ID from service to service, so one traveller message can be traced through the logs.
- Cache-read and cache-write tokens are priced at their own rates in those logs.
- Each benchmark run reports latency (p50/p95), cost, the cache-read share of prompt tokens, and how often the reviewer approved, rewrote or timed out.

## Privacy and GDPR

What is built:

- **Terms gate with versioning.** New users, and users who accepted an older version of the terms, go through onboarding, which asks them to accept the terms in the chat. The acceptance time and terms version are stored.
- **Field-level encryption** at rest for the traveller's name, WhatsApp number and free-text accessibility notes (health-related data), and for the first names and phone numbers of their contacts.
- **A privacy API** in the User & Trip Service: data export, consent records with history, and account erasure. Erasure anonymises personal fields immediately and soft-deletes the account. Export, consent changes and erasure are written to an audit log.
- **Per-user isolation** in the vector store: each user's conversation vectors live in their own namespace.
- **No secrets in errors or logs.** The AI engine's settings errors and logs mask API keys and connection-string credentials.

What is not claimed: production data residency (there is no production deployment yet), and the gaps listed below.

## Senior-UX choices

- **Their language.** English, German, Dutch, Spanish, Italian and French. The benchmark checks that replies stay in the traveller's language.
- **Onboarding asks about the person first:** name, accessibility needs, travel pace and interests, one topic at a time.
- **Rankings favour comfort:** wheelchair-accessible entrance, seating, toilet and parking, plus quiet venues and places to sit. When the traveller uses a wheelchair, the entrance counts for more. Hotels are ranked mainly on accessibility, then on star rating, fit with the budget and cancellation flexibility.
- **Photos with recommendations**, so a traveller can see a place before choosing it.
- **No technical errors and no false reassurance.** A failure becomes a plain statement and an offer to try again.
- **Picking up where they left off** after a pause of hours, days or weeks, without starting over.

## Status and known gaps

- **Not in production.** It runs locally with Docker Compose and is tested end to end with a browser-based WhatsApp mock. It has never run on a real WhatsApp number.
- **Hotel data is mocked.** There is no live booking API, and payments are not built.
- **Semantic memory is half built.** Conversation turns are indexed in Pinecone, but the live conversation does not read them yet.
- **Latency.** On turns that use tools, replies currently take several seconds (the reviewer pass adds to this), above the 2-second target.
- **In-trip support** (help during the trip itself) is not built.

## Roadmap

Planned, not built:

- Complete the move to the Claude 5.5 models through the bake-off described above, including handling model refusals safely across services.
- Wire semantic recall into the conversation.
- A live accommodation API, payments, and in-trip support.

## About

Built by **Jeroen Vermeer** · [LinkedIn](https://www.linkedin.com/in/jeroenvermeer01/)

This is a private project, and the source code is not public.
