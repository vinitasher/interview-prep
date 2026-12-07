# Core Interview Preparation

## Contents

- [Core Interview Prep: Vinit Asher](#core-interview-prep-vinit-asher)
  - [How to use this doc](#how-to-use-this-doc)
  - [Positioning](#positioning)
  - [Core story bank](#core-story-bank)
  - [Likely questions](#likely-questions)
  - [Areas to review](#areas-to-review)
  - [Gaps to close and questions to ask](#gaps-to-close-and-questions-to-ask)
  - [Public product references](#public-product-references)

October 28, 2026 · Live doc: https://claude.ai/artifact/TMraLUNsvn7SFtQgsfsZvK

## How to use this doc

This is your base layer for any senior IC interview in AI engineering, backend systems or developer platforms. Company-specific prep (C3 AI, Coinbase, Adyen, GEICO, Retell AI) should sit on top of it, not replace it.

It pulls from your résumé, the Initial Recruiter Screen Q&A, the Expedia agent project deep dive and its diagrams, and your existing company prep.

**Evidence rules, carried over from your recruiter prep:**

- Say “I” for what you built and “we” for team outcomes. Interviewers at principal level probe this split hard.
- Use résumé numbers (\$50M+ revenue, \$15M cost, 70% MTTR, 3M+ page views) only when you can name the source, time window and your share of it. Otherwise lead with the mechanism and the adopter story.
- Keep “inspected current design” separate from “proposed design”. Your Expedia deep dive already marks which is which; keep that line when you speak.
- Never present a hypothetical incident or disagreement as something that happened.

## Positioning

Your one-line identity: **a hands-on principal engineer who turns repeated engineering work into dependable platforms, most recently for production AI agents and their evaluation.** Everything else is evidence for that line.

**60-second intro (newest to oldest):**

> Most recently, I was a Principal Software Engineer at Expedia Group on the agentic AI team. I worked on production AI agents for trip planning and discovery, built on LangGraph with multi-agent orchestration, streaming, multi-turn elicitation and memory. I also built the shared evaluation platform behind them: typed evaluators, LLM judges calibrated against human labels, and candidate-versus-baseline release gates, which I proved out by migrating a production itinerary agent myself. Earlier at Expedia I built conversation-platform tooling like Conversation Studio and a live conversation debugger, and led the WhatsApp travel assistant. Before that I spent ten years at Oracle, finishing as an architect on Oracle Digital Assistant. The common thread is making AI systems testable, observable and safe to ship.

Stop there and let them pull. Have a 30-second version ready for AI voice screens and recruiters.

**Tailor the emphasis to the role:**

| Role type                     | Lead with                                                                                        | Back it up with                                                 |
|-------------------------------|--------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| AI / agent platform           | Agent architecture, evaluation platform, judge calibration                                       | Memory design, tool contracts, prompt-injection controls        |
| Backend / distributed systems | Configuration Service (100+ rps, 10+ TB), idempotent feedback writes, retries and timeouts       | Observability work, Oracle Java/Spring, Kafka and eventing      |
| Developer platform            | Micro-frontend platform (50+ teams, 3M+ monthly views), Conversation Studio, shared eval library | Adoption tactics: scaffolding, tutorials, reference integration |
| Staff / principal leadership  | “Share contracts before services” decision, cross-agent measurement taxonomy                     | Gateway-fairness pushback, raising review standards             |

**Why you’re looking (use only if true):** you’ve built the evaluation and release foundation and seen it adopted, and you want hands-on ownership of a platform or AI systems problem where it is core to the product. Stay forward-looking and never criticize Expedia.

## Core story bank

Eight stories cover almost every behavioral and project question. Rehearse each as a 60–90 second headline, with the depth held back for follow-ups.

| \#  | Story                             | Use it for                                                | Ownership to state                                                         |
|-----|-----------------------------------|-----------------------------------------------------------|----------------------------------------------------------------------------|
| 1   | Shared evaluation platform        | Proudest project, technical leadership, staff-level scope | You built the toolkit, evaluator library and the itinerary-agent migration |
| 2   | Multi-agent trip-planning runtime | Architecture deep dive, AI experience                     | Architecture and observability design; online-eval PRs were a prototype    |
| 3   | Lost evaluation feedback writes   | Production failure, debugging, reliability                | Root cause and redesign of the write path                                  |
| 4   | Gateway fairness pushback         | Disagreement, simplicity, judgment                        | Your analysis and recommendation; frame the result as a decision           |
| 5   | Portfolio health measurement      | Ambiguity, data rigor, influence                          | Measurement taxonomy and dashboard reconciliation                          |
| 6   | Conversation Studio and debugger  | Developer productivity, platform impact                   | Designed and built both                                                    |
| 7   | WhatsApp travel assistant         | Early GenAI product, shipping under uncertainty           | Led development                                                            |
| 8   | Oracle Digital Assistant testing  | Career depth, Java, platform architecture                 | Architect for E2E testing tools                                            |

### 1. Shared evaluation platform

- **Situation:** Agent teams each had bespoke eval scripts with incompatible score names, thresholds and metadata, so nobody could compare releases.
- **Decision:** A typed library and contracts, not a central service. It avoided new on-call, tenancy and availability obligations and left agent-specific behavior with agent owners.
- **Action:** Evaluator protocol with an explicit “could not score” result, versioned run-output contract with preflight, pinned judge assets, stable metric IDs separate from per-run policy, calibration against human labels. Then you migrated a production itinerary agent yourself to find real friction.
- **Result:** Org-wide launch with versioned releases. The adopter ran 8 scheduled suites and 12 online evaluators. 1,600+ tests behind a 95% coverage gate.
- **Lesson:** Share contracts before you share services.

### 2. Multi-agent trip-planning runtime

- The host owns continuity, routing, elicitation, composition and streaming. Specialists own domain prompts, tools, memory and evals. They talk through a typed task/result envelope, never shared graph state.
- Remote agent for independently owned, context-heavy work. Local tool for bounded deterministic work.
- Handoffs pass **references, not payloads**, so specialists fetch authoritative data.
- Memory has three classes: thread checkpoints, optional preference memory that can fail independently, and trip facts that stay with the system of record.
- Failure classes (timeout, unavailable, malformed, domain) stay distinct. Missing telemetry is “unknown”, never success.

### 3. Lost evaluation feedback writes

- During a platform transition, about half of one window’s production feedback writes silently went missing.
- Root cause: writes had no deterministic ownership or exact accounting.
- Fix: allowlisted publication, deterministic IDs so retries replace only platform-owned feedback, bounded retry, and intended/written/failed/skipped counts that must reconcile. A partial batch can’t report success. Backfilled through reconciliation.
- Say “about half” unless you’ve verified the primary figures.

### 4. Gateway fairness pushback

- Offline evals and production agents shared one LLM gateway quota; the proposal was a durable priority-queue scheduler.
- You argued for static sub-quotas, bounded concurrency with backpressure and batching for wait-tolerant judge calls, with a scheduler only if measured contention justified it.
- You also caught a dropped traffic stream (the agent-under-test’s own calls) and version skew in the shared gateway client.

### 5. Portfolio health measurement

- 7+ team dashboards with different denominators, filters and latency stats.
- You defined layer, scope, window, unit, aggregation and denominator for every number, reconciled dashboards against emitting code, and treated no-data as unknown.
- It surfaced a tool-selection suite scoring 0 of ~300 for two days and an exhausted SLO error budget, ahead of alerting. Externally say “hundreds of thousands of daily requests”.

### 6–8. Earlier career stories

- **Conversation Studio:** cut virtual-agent launch time from over a week to under a day. **Debugger:** cut MTTD/MTTR about 70%. Know the before and after numbers.
- **WhatsApp assistant:** GenAI plus real-time travel restrictions and inventory APIs. Know how the \$30M was attributed before using it.
- **Oracle Digital Assistant:** E2E testing for skills, assistants and connectors, skill store, translation layer. Earlier: Oracle MBaaS and Service Bus tooling in Java/Spring.

## Likely questions

These questions recur across your C3 AI, GEICO, Adyen and Coinbase prep, so expect them anywhere. Story numbers point to the story bank above.

### Recruiter and hiring manager

| Question                                        | Answer pointer                                                                                                |
|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Tell me about yourself                          | Standard 90-second intro in [Tell Me About Yourself](Tell%20Me%20About%20Yourself.md); stop and let them pull |
| Recent project you’re proud of                  | Story 1                                                                                                       |
| What did you own versus the team?               | Story 1 ownership line; “I” for implementation, “we” for portfolio outcomes                                   |
| Why are you leaving Expedia?                    | Forward-looking reason from Positioning                                                                       |
| Why this company?                               | One concrete product problem from the job post + one matching achievement                                     |
| IC or management?                               | Senior IC who shapes direction and stays close to code                                                        |
| Strongest technologies?                         | Python for AI infrastructure now; Java/Spring depth from Oracle; React for dev tools                          |
| Compensation, location, sponsorship, start date | Fill your real numbers before every call (see Gaps)                                                           |

### Behavioral

| Question                       | Answer pointer                                                                                               |
|--------------------------------|--------------------------------------------------------------------------------------------------------------|
| Disagreement                   | Story 4                                                                                                      |
| Failure or production incident | Story 3                                                                                                      |
| Ambiguity                      | Story 5                                                                                                      |
| Influence without authority    | Story 1: working code and a reference integration, not a mandate                                             |
| Difficult technical decision   | Story 1: library versus central service                                                                      |
| Mentoring                      | Gap: needs a real, named example                                                                             |
| Mistake or difficult feedback  | Gap: needs a true event in situation, assumption, impact, change, lesson form                                |
| Speed versus quality           | Ship the smallest complete outcome, then expand from observed gaps (Expedia prioritization diagram)          |
| Strengths                      | Turning ambiguity into contracts; rigor about evidence; hands-on leadership                                  |
| Growth areas                   | Over-investing in proof before sharing progress; building the reference myself instead of scaffolding others |

### Project deep dive (Expedia agent)

Interviewers will drill a single project for 30–45 minutes. Expect these, all covered by your Expedia deep-dive diagrams:

1.  Why an agent rather than a workflow? Start deterministic; add a bounded model-tool loop only where results change the next action, and justify it on task success, latency and cost.
2.  What exactly did you write? Name one decision that was yours.
3.  How does memory work, and what happens when it fails? Preferences are optional and time out to “continue without”; trip facts are authoritative.
4.  How do adjustments work today, and what would you change? Today: one tool turn, then a JSON turn with tools unbound. Proposed: a typed constraint and evidence ledger with budgeted re-search.
5.  How are timeouts and retries handled? Today: a wrapper retry plus a per-tool timeout. Proposed: one retry owner, normalized outcome classes, deadline budgets.
6.  How do you defend against prompt injection from supplier content? An independent execution-policy gate, scoped capabilities and receiving-service ownership checks.
7.  How do you stream structured results safely? Never claim validated completion before final validation; add a correction event.
8.  How would you scale it 10×? Measure which dependency saturates, remove repeated work, share concurrency and retry budgets, shed by product policy.
9.  Walk me through an incident. Contain first (rollback or bypass optional context), diagnose from traces, reproduce, fix, restore gradually.

### Agentic AI technical

- Intent accuracy versus tool correctness versus task success: separate layers, separate evaluators.
- Multi-turn evaluation and judge calibration: simulated plus replayed conversations; human-labeled set, confusion matrix, version-pinned judges.
- Production traces to regression tests: sample, score online, route failures to a labeled queue, promote with provenance.
- Which actions need human approval: classify by reversibility and blast radius; track override rate per action type.
- Quality, latency, throughput and cost: measure per node and tool, route easy turns to cheaper models, trim payloads, report cost per delivered artifact.

## Areas to review

Your agent and evaluation depth is strong; the biggest review payoff is timed coding and classic system design, where your prep folders show the most open items.

| Area                                  | What to review                                                                                                                                                                                                                                               | Priority            |
|---------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|
| Coding (Java or Python, blank editor) | Iterators (round-robin, nested flatten), stateful in-memory systems (KV store with TTL, banking, file system), heaps and streams (moving average, leaderboard, task cooldown, order book), graphs (currency conversion and best rate). Write your own tests. | High                |
| System design                         | Seat or flight booking with concurrent reservations, search and comparison with evolving requirements, cursor-paginated search API, messaging schema. Cover schema, classes, concurrency and consistency.                                                    | High                |
| Distributed systems                   | Idempotency keys and reconciliation for unknown write outcomes, retry ownership with capped backoff and jitter, backpressure and load shedding, caching with freshness, Kafka eventing.                                                                      | Medium              |
| Agent architecture                    | Host versus specialist, A2A handoffs, MCP tool contracts and drift, memory classes, streaming validation, injection defenses. Re-read your Expedia diagrams 09–20.                                                                                           | Medium              |
| Evaluation                            | Judge calibration metrics, deterministic versus LLM evaluators, release gates with absolute floors and allowed baseline drop, slice reporting.                                                                                                               | Low (your strength) |
| Observability                         | SLOs and error budgets, OTEL tracing, correlation IDs across request, node, tool and model call.                                                                                                                                                             | Low                 |

**Design-round differentiator:** state failure modes and the unknown-outcome case before they ask. Your Expedia reliable-writes and retry diagrams show exactly this habit.

Coding practice detail, including a 10-day plan, lives in your Coinbase coding prep (Companies/Coinbase/Coinbase_Coding_Interview_Prep.md).

## Gaps to close and questions to ask

These gaps show up across your company prep; closing them once fixes all of them.

- Write one true mentoring story: who, what they came to own, and the outcome.
- Write one true mistake or difficult-feedback story using the situation, assumption, impact, change, lesson structure.
- For each résumé number (\$50M+, \$15M, +10 CSAT, \$30M, 70%, 3M+), note the source, time window and your share, or decide not to use it.
- Verify the feedback-write loss figures, or keep saying “about half”.
- Write a 90-second walkthrough for each job (why joined, owned, hardest decision, outcome, lesson, why moved on), oldest to newest as well as newest to oldest.
- Fill your logistics: compensation target and minimum, work authorization, start date, onsite and on-call limits.
- Pick two references and brief them on stories 1 and 2 so their account matches yours.
- Do timed coding practice in a blank editor three times a week.

**Questions to ask (pick three):**

1.  What is the most important problem this person should solve in the first six months?
2.  How much of the role is hands-on implementation versus architecture and coordination?
3.  How do you decide when an AI feature is good enough to ship, and who owns that bar?
4.  How is level determined, and how does this scope compare with your staff or principal expectations?
5.  What will the next interview stage assess?

## Public product references

- [Expedia trip planning — public product context](https://www.expedia.com/why/trip-planning). Related product context for the itinerary-planning story; not proof of the agent backend or evaluation SDK.
- [Expedia Ask Filter — related Expedia product context](https://www.expedia.com/product/ask-filter/). AI Filters and Property Q&A; no claim of personal ownership or contribution.

These pages provide public product context. They do not establish personal authorship, evaluation SDK implementation, backend architecture or performance results. The shared evaluation SDK was built in private repositories; direct contribution evidence remains separate.
