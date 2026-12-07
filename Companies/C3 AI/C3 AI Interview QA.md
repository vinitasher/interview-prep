# C3 AI Interview QA

## Contents

- [C3 AI — Likely Questions and Your Answers](#c3-ai-likely-questions-and-your-answers)
  - [0. Ground rules (read before every round)](#ground-rules-read-before-every-round)
  - [1. Screening / recruiter / hiring manager](#screening-recruiter-hiring-manager)
  - [2. Six behavioral stories (STAR)](#six-behavioral-stories-star)
  - [2b. Other common behavioral questions](#b.-other-common-behavioral-questions)
  - [3. Project deep dive \#1: Evaluation and release platform](#project-deep-dive-1-evaluation-and-release-platform)
  - [4. Project deep dive \#2: Multi-agent trip-planning runtime](#project-deep-dive-2-multi-agent-trip-planning-runtime)
  - [5. Agentic AI questions (Agentic AI Platform role)](#agentic-ai-questions-agentic-ai-platform-role)
  - [6. System design (expect architecture + schema + Java classes + concurrency)](#system-design-expect-architecture-schema-java-classes-concurrency)
  - [7. Coding (Java, blank editor, write your own tests)](#coding-java-blank-editor-write-your-own-tests)
  - [8. Questions to ask them](#questions-to-ask-them)
  - [9. Gaps to close before the loop](#gaps-to-close-before-the-loop)
  - [Public product references](#public-product-references)

> Built from `Interview/C3_AI_Interview_Research_Guide.docx` and the Expedia folder (`resume-support/external/*`, `Expedia-Resume-Draft.md`, `interview-agent-impact-metrics.md`, `claim-evidence-register.md`). All wording below uses the **externally safe** versions of the claims. Don’t say internal product names, exact internal KPIs, or internal tool names (GAP, RCP, EGDL, LangSmith) out loud. Say “shared LLM gateway”, “internal CI platform”, and “governed analytics export” instead.

------------------------------------------------------------------------

## 0. Ground rules (read before every round)

C3 reportedly runs **chronological career reviews (“WHO” interviews)** and **reference calls**. That means every claim may be cross-checked with a former manager, so precise attribution is a real advantage:

| Say confidently (“I built / I designed”)                                                                               | Say as “I helped / platform enablement”                                                    | Say as “prototyped” or “proposed”                                                                             |
|------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| The shared evaluation toolkit (66 merged PRs) and evaluator library (35 PRs).                                          | Property Expert / AI Compare evaluation (you built the platform they use, not the agents). | Trip Expert online evals (the PRs were closed without merging).                                               |
| Migrating the itinerary/activity-planning agent onto the shared platform: 8 scheduled suites and 12 online evaluators. | Deep Research per-report cost measurement (another engineer wrote the span-eval module).   | The PR-eval CI control plane end to end (the comparison contract shipped; the privileged workflow is staged). |
| The candidate-vs-baseline CI gate contract; provenance; idempotent production feedback; trace correlation.             | Business outcomes: conversion is *correlation*, not causal lift.                           | The destination-capability consolidation (a 4-wave plan, not completed).                                      |
| The cross-agent operational audit and measurement taxonomy.                                                            |                                                                                            | The LLM-gateway fairness / priority-queue designs.                                                            |

**Never claim:** “improved accuracy by X%”, “increased conversion by X%”, “onboarded five agents”, or mentoring numbers. You don’t have verified evidence for these yet (see the open items in §9).

**Answer shape:** give a 60–90 second headline, then stop and let them pull. Keep the depth ready for follow-ups.

------------------------------------------------------------------------

## 1. Screening / recruiter / hiring manager

### “Tell me about yourself.”

> Based on `VinitAsherResume2.pdf`, and told **newest to oldest**. The order of the Expedia phases is **\[assumed\]**: platform tooling (2020–22), then the GenAI WhatsApp assistant, then agentic AI and evaluation (2024–now). Adjust if the dates differ.

**Standard version (~90 seconds), for hiring managers and engineers:** Most recently, I was a Principal Software Engineer at Expedia, where I led architecture and development across our agentic AI and engineering platforms.

My role spanned setting technical strategy, designing scalable distributed systems, staying hands-on in the code, and driving alignment across multiple engineering and product teams.

One of my major initiatives was building a suite of AI agents across Expedia, Hotels.com and Vrbo, covering trip planning, search and customer service. Together, those agents contributed over 50 million dollars in top-line impact and 15 million dollars in cost savings.

Beyond customer-facing products, a big part of my role was building reusable foundations. For example, I led the AI evaluation platform that's now used by more than 10 engineering teams to test and ship agents with confidence.

What I enjoy most is spotting problems that several teams are solving on their own, and turning them into platform capabilities that speed everyone up while making systems more reliable and consistent. That’s why C3 interests me: in enterprise agentic AI, evaluation, governance and reliability are core to the product, not extras.

**Short version (~30 seconds), for the recruiter or the AI voice screen:** Most recently, I was a Principal Software Engineer at Expedia, leading architecture for our agentic AI and engineering platforms. I built a suite of AI agents across Expedia, Hotels.com and Vrbo that contributed over 50 million dollars in top-line impact and 15 million dollars in cost savings, and I led the AI evaluation platform that's now used by more than 10 engineering teams. I want to bring that experience to enterprise agentic AI at C3.

**How to tailor it:** - **Agentic AI Platform team:** spend longer on the first part: agents, evaluation and calibration. - **Platform team:** spend longer on the configuration service, the micro-frontend platform, observability, and the Oracle Java and Spring work. - **Career-history interviewer:** use the short version. They’ll walk each job in detail anyway, and that walk usually goes oldest to newest, so prepare both directions.

**Every number on your resume will be drilled.** Know how each was measured: - **\$50M+ revenue, \$15M cost reduction, +10 CSAT:** what was the control group, over what period, and what was your share versus the team’s? - **\$30M from the WhatsApp assistant:** how was the revenue attributed? - **10+ agents and 100+ metrics:** name them, and say how many you onboarded yourself. - **70% faster detection and resolution, launch time from a week to a day:** what were the before and after numbers?

The revenue figures are deliberately left out of the spoken introduction. Raise them only if asked.

### “Why C3 AI?” / “Why this role?”

> Three reasons. First, C3 sells AI into enterprises and government, where the bar isn’t “the demo works”. The bar is approvals, auditability, rollback and measurable quality. That’s exactly the problem I’ve been solving. Second, the Agentic AI Platform role explicitly lists evaluation, grounding, feedback loops, latency, inference cost, human approvals and auditability, which is close to a description of my last two years. Third, your MCP Gateway work on publishing, discovering and governing tools across teams is the next layer of a problem I hit directly: three agent runtimes each re-implementing the same tool integrations with incompatible conventions. I’d like to work on that problem as a platform, at scale.

*(Confirm the team first. For the **Platform** role, lead with Java services, CI/CD gates, developer tooling and reliability. For **GenAI**, lead with evaluation, calibration and LLM pipelines.)*

### “Why are you leaving Expedia?”

> I’ve built the evaluation and release foundation and seen it adopted. The remaining work there is incremental rollout. I want to apply the same discipline in a company where agentic AI is the core product rather than a feature inside a travel funnel, and where enterprise governance is central.

(Stay forward-looking. Don’t criticize Expedia.)

### “What are your strengths?”

1.  **Turning ambiguity into contracts.** Example: I turned “every team scores agents differently” into one versioned run-output contract, stable metric identities, and a typed evaluator protocol.
2.  **Rigor about evidence.** Example: I found a tool-selection eval suite passing 0 of ~300 items for two days, a discrepancy no dashboard showed, by reconciling live eval data against published scorecards.
3.  **Hands-on leadership.** I set direction *and* ship the reference implementation, so standards get adopted rather than just recommended.

### “What are your areas for growth?” (they may ask for several)

- **I over-invest in proof before I claim a result.** It makes my narratives defensible, but early on it slowed how fast I shared progress. Now I separate “here’s what’s shipped” from “here’s what’s measured” and share both early.
- **I default to building the reference implementation myself.** It’s fast in the moment, but it doesn’t scale. I’ve shifted to scaffolding, self-guided tutorials and contract-test fixtures, so teams adopt without me in the loop.
- **I’m less comfortable promoting my own work.** Teammates often announced the launches of things I built. I now write short impact summaries for leadership myself. *(Don’t use “my Java is rusty”. You wrote Java for years at Oracle. See `C3_AI_Self_Evaluation_Prep.md` §2 for the consistent set of weaknesses.)*

### “How would your manager describe you?”

> Someone who raises the bar on correctness. I’m the person who asks “what’s the denominator?” and “what happens on retry?”. I’m hands-on, I’m dependable on hard cross-team problems, and sometimes I’m too thorough when a quicker answer would do.

*(Make sure this matches what your reference will actually say. Ask them beforehand.)*

### “What kind of work would you *not* enjoy?”

> Work where success is measured by output volume rather than outcomes, or roles that are purely advisory with no ability to build. I’m also not energized by maintaining something with no mandate to improve it.

### “Where do you see yourself in a year?”

> Owning a meaningful piece of the agent platform, such as evaluation, governance or tool infrastructure, end to end, with multiple product teams depending on it, and developing other engineers to own sub-areas of it.

### “Describe a time you worked with customers to build something.” (FDE-flavoured)

Your “customers” were the internal agent teams: \> The agent teams were my customers. Each had its own runner, schema and judge \> prompts. I didn’t mandate a service. I built a shared library, then migrated one \> production agent myself so I could find the real friction. That produced \> configuration-driven execution, project scaffolding, an 11-lesson self-guided \> tutorial on a real agent, and deterministic tool fixtures so teams could test \> without live dependencies. The platform was launched org-wide and had versioned \> releases that adopter teams consumed.

### Career walkthrough template (prepare this for every role)

For each job: **why you joined → what you owned → hardest decision → outcome → what you learned → why you moved on.** Keep each to ~90 seconds. *\[The Expedia folder doesn’t contain your pre-Expedia history or education. Fill those in.\]*

------------------------------------------------------------------------

## 2. Six behavioral stories (STAR)

### A. Technical leadership: the shared evaluation platform

- **S:** Five agent teams each had bespoke eval scripts, with incompatible score names, thresholds and metadata. Nobody could compare results across releases or products.
- **T:** Create shared infrastructure *without* forcing one runtime or adding a new service to the request path.
- **A:** I chose a **typed library over a central service**, which avoided new on-call, tenancy and availability obligations. I defined an evaluator protocol with an explicit “could-not-score” result, a versioned run-output contract with a required-field preflight, pinned prompt and judge assets, stable metric identities kept separate from per-run policy, and calibration against human labels. Then I migrated a production itinerary agent myself.
- **R:** Org-wide launch with versioned releases. One production adopter ran 8 scheduled suites and 12 online evaluators across thousands of cases. The library ran 1,600+ tests with a 95% coverage gate, strict typing and lint.
- **Learning:** Share contracts before you share services.

### B. Production failure: lost evaluation feedback

- **S:** During a platform transition, a large share of production feedback writes silently went missing (internal figure: about half of one window’s writes).
- **A:** I root-caused it to feedback writes with no deterministic ownership or exact accounting. I redesigned the path: allowlisted publication, deterministic identifiers so retries replace only platform-owned feedback, bounded retry, and intended/written/failed/skipped counts that must reconcile exactly. A partial batch can’t be reported as success. Then I backfilled through a reconciliation.
- **R:** Silent loss became structurally impossible to report as success.
- ⚠️ The register marks the 371/729 and 25,000-row figures as **secondary evidence only**. Say “about half” and “a large reconciliation” unless you’ve verified the primary source.

### C. Disagreement / pushback: model-gateway fairness

- **S:** Offline evaluations and production agents shared one LLM gateway quota. The proposed fix was a durable shared priority-queue scheduler.
- **A:** I argued for the **simplest mechanism that met the requirements**: static sub-quotas for evaluation traffic, bounded client concurrency with backpressure, and in-process batching for wait-tolerant judge calls. A durable scheduler would only be justified if measured contention required it. I also spotted that the design dropped a traffic stream: the agent-under-test’s own calls during offline runs, which can’t use submit-now/read-later because the next turn depends on the result. While mapping the integration point, I also found three-way version skew in the shared gateway client library across production runtimes, and proposed an incremental rollout contract.
- **R:** We avoided building an unnecessary distributed subsystem. *(This is design and analysis, so frame the outcome as a decision.)*
- Second disagreement option: pushing back on presenting **self-selected engagement as causal revenue lift** (§2F).

### D. Ambiguity: “Is the portfolio healthy?”

- **S:** There were 7+ team-built dashboards (80+ widgets) with different denominators, filters and latency statistics.
- **A:** I built a measurement taxonomy first: layer, scope, window, unit, aggregation and denominator for every number. I reconciled dashboards against the emitting code, and I treated no-data as *unknown*, never as zero.
- **R:** A single reference covering roughly 586K daily requests and about 1.7B tokens per day. It surfaced an unreported tool-selection eval collapse and an SLO breach whose error budget was exhausted, ahead of standard alerting. *(Externally, say “hundreds of thousands” and “billion-scale”.)*

### E. Mentoring / raising the bar

> **Hiring manager version:** widen the answer from one engineer to the whole organization: individual development, team enablement and organizational engineering excellence. Use the consolidated answer in [Mentorship and Team Performance](../../General%20Preparation/Mentorship%20and%20Team%20Performance.md#recommended-consolidated-answer), then tell this story as the individual-level example.

> I raised review standards from syntax to semantics, concurrency, data integrity and failure isolation. On one architecture review, half my findings were confirmed real defects. I made standards adoptable through tutorials, scaffolding and reference implementations.

⚠️ **There’s no verified mentoring evidence in the folder.** Add a real, named example: who you mentored, what they came to own, and the outcome.

### F. Reliability / cost improvement

- **Cost:** For the long-form research agent, the team established per-unit cost tied to a business denominator: about \$1 of model spend per *delivered report*, rather than raw token counts. Note that this is marginal model cost and excludes labor and infrastructure. *(This was a team result. Describe your part as the measurement framework.)*
- **Reliability:** Per-node and per-tool latency instrumentation on the comparison agent showed the core comparison flow was 6–40× slower than the other flows. That turned one opaque p75 into a targeted optimization.

------------------------------------------------------------------------

## 2b. Other common behavioral questions

> These are the standard senior and lead behavioral questions most tech companies ask. They weren’t specifically reported for C3. Each answer reuses one of your real stories where possible. **\[assumed\]** marks a detail I filled in to complete the story. Verify or replace it before your interview, because C3 calls references.
>
> **Reuse map:** you don’t need 25 stories. Most of these come from about 8 core stories. Know the 8 cold and adapt the angle to each question.

| Core story                                    | Questions it answers                                            |
|-----------------------------------------------|-----------------------------------------------------------------|
| Shared eval platform (library, not a service) | Most challenging, proudest, initiative, influence, why hire you |
| Lost feedback writes / fail-closed accounting | Mistake, incident, decision with incomplete data                |
| 0% tool-selection result                      | Using data, raising an issue no one asked about                 |
| Revenue causality pushback                    | Saying no, explaining to non-technical people, disagreement     |
| Payload projection that lost meaning          | Critical feedback, mistake                                      |
| Gateway capacity / client gate (#117)         | Tight deadline, cutting scope, simplicity                       |
| Operational audit across 7 dashboards         | Ambiguity, initiative, prioritization                           |
| Framework convergence / destination migration | Tech debt, driving change, disagree and commit                  |

### Achievement and depth

**“What’s the most technically challenging thing you’ve built?”** \> *Why they’re asking: to calibrate depth. They’ll keep asking “why” until you hit the edge of what you know.*

The candidate-vs-baseline evaluation gate and its provenance model. The hard part wasn’t the comparison itself. It was making it trustworthy: - Separating metric *identity* from per-run *policy*, so historical results stay meaningful when thresholds change. - Requiring complete, equal populations, so a candidate can’t “win” by scoring fewer or easier items. - Treating could-not-score as explicit data. - Pinning every artifact (prompt, schema, dataset, judge, model) so any verdict can be reproduced months later.

Be ready to go three “whys” deep on any of these.

**“What are you proudest of?”** \> *Why they’re asking: your values. What you choose shows what you think good engineering is.*

> That other teams could adopt the evaluation platform without me. Shipping the library was one thing. The point I’m proudest of is when teammates were announcing releases and running an 11-lesson tutorial on a real agent while I wasn’t in the room. That’s when a platform becomes an organizational capability rather than one person’s project.

**“Why should we hire you? / What makes you different?”** \> *Why they’re asking: a test of whether you can summarize your fit in 30 seconds.*

> Three things that rarely come together. I’m hands-on at the code level. I’ve built evaluation and governance for production agents, which is exactly what enterprise agentic AI needs. And I’m disciplined about evidence: I separate what shipped, what was measured, and what caused what. That last one matters when your customers are energy companies and government agencies.

### Mistakes, failure and feedback

**“Tell me about a mistake you made.”** \> *Why they’re asking: accountability. They want “I”, a real consequence, and a changed behavior. Blaming others or describing a trivial mistake both score badly.*

**Story: the payload projection.** While consolidating the agents’ destination data, I wrote a projection that trimmed a large flight-offer payload to the fields the model actually used, removing roughly two-thirds of it. In review, a teammate found that one field had been reinterpreted in a way that lost meaning. The output looked right but meant something subtly different. I’d treated payload reduction as serialization when it was really domain logic. I fixed it, added golden tests comparing projected and full payloads on real examples, and now treat any data reshaping that feeds a model as behavior that needs tests.

**“Tell me about a time you failed.”** \> *Why they’re asking: resilience and learning. It should be a real failure with a real cost, not a disguised success.*

**Story: Trip Expert online evaluations.** I prototyped online evaluation and cross-trace feedback correlation for the multi-agent trip planner, three substantial PRs, and none of them merged. I’d built ahead of the agent team’s priorities and of an operational dependency (a configuration on the internal CI platform) that wasn’t ready. The lesson: get the adopter team to commit to the integration *before* building it. With the itinerary planner I did exactly that, and it went to production. *(This one is true and makes a strong, honest failure story.)*

**“Tell me about critical feedback you received.”** \> *Why they’re asking: coachability. Senior engineers who can’t take feedback are a big risk.*

> My manager told me my design docs were thorough but buried the decision. Readers had to get through five pages to find what I was asking them to approve **\[assumed\]**. I now open every doc with the decision, the options and my recommendation in three lines, and I write a separate short explainer for wider audiences. I did that for the async LLM queue design.

**“Tell me about a time you gave someone difficult feedback.”** \> *Why they’re asking: whether you raise the bar for others, and do it kindly.*

> In an architecture review of a cross-team design, I found 8 issues, and 4 turned out to be real defects in concurrency, validation and data integrity. The author was senior to me in tenure **\[assumed\]**. I didn’t post eight blocking comments. I went through the four serious ones live, with a failing scenario for each, and marked the rest as optional. They fixed all four before merge. Showing the failure scenario made it about the system, not the person.

### Execution under pressure

**“Tell me about a tight deadline.”** \> *Why they’re asking: how you trade scope for time without trading away correctness.*

> Offline judging for one team took over 10 hours for 166 conversations on a single metric, and they needed results for a launch review that week **\[assumed: timing\]**. The full async LLM API had no delivery date. I shipped a client-side concurrency gate with rate-limit-header pacing in a few days (#117). It stopped the storms of rate-limit errors and was enough to make the review. I wrote down the proper fix, server-side priority admission, as a separate milestone rather than rushing it.

**“Tell me about a time you had to cut scope or missed a deadline.”** \> *Why they’re asking: honesty about tradeoffs, and how you communicate bad news early.*

> For the release gate, the full design needed a privileged PR workflow: a trusted trigger, an isolated deployment of the candidate, and an exact-commit check. That depended on security approval and CI infrastructure we didn’t control. Rather than slip the whole thing, I split it. The comparison contract shipped and was tested on its own. The privileged workflow became a staged milestone with explicit acceptance criteria. I told stakeholders early which part would land and which wouldn’t, so nobody discovered it at the deadline.

**“Walk me through a production incident you handled.”** \> *Why they’re asking: calm under pressure, systematic diagnosis, communication, and follow-through after the incident.*

Use the lost-feedback-writes story (`C3_AI_Grill_Answers.md` Q4), framed in phases: - **Detect:** a reconciliation showed about half the writes were missing. - **Contain:** pause the scheduled publishing **\[assumed\]**. - **Root-cause:** asynchronous writes with no acknowledgment, plus mismatched projects after the cutover. - **Fix:** acknowledged writes, strict trace correlation, deterministic IDs, exact accounting. - **Recover:** backfill through a reconciliation. - **Prevent:** tests for each rejection path.

### Judgment and decisions

**“Tell me about a decision you made with incomplete information.”** \> *Why they’re asking: whether you can act without certainty and limit the risk of being wrong.*

> Choosing a library over a central evaluation service. I didn’t know how many teams would adopt it, or whether we’d eventually need central scheduling. A service would have been a big commitment: on-call, multi-tenancy, availability. A library was the cheaper, reversible bet, and we could build a service on top later if usage showed we needed one. I wrote down the trigger that would make me revisit it: real need for central scheduling or a shared result store.

**“Tell me about a time you used data to change a decision.”** \> *Why they’re asking: whether you’re evidence-driven or opinion-driven.*

> The cross-agent architecture review. “The agents duplicate integration work” was a vague feeling. I made it concrete: three separate implementations of the same image-ID scheme, two incompatible coordinate conventions, two incompatible review scales, and one agent carrying about 400 lines of compression code because most of a shared tool’s response was never used. That turned a complaint into a prioritized, four-wave migration plan.

**“Tell me about a time you disagreed but committed.”** \> *Why they’re asking: whether you can lose an argument gracefully and still execute fully.*

> I argued for standardizing all three agent runtimes on one orchestration framework at once. The team decided to converge two of them and leave the third, because it was mid-launch **\[assumed: who decided and why\]**. I disagreed, because it meant keeping two mental models. But the launch risk was real, so I committed: I made sure the evaluation and observability contracts worked the same across both frameworks, so the split cost as little as possible.

**“Tell me about a time you said no to something.”** \> *Why they’re asking: whether you protect quality and focus, and how you say no without damaging relationships.*

> A request to publish every evaluator’s scores back onto production traces by default. It sounded convenient, but it would have turned “add an evaluator” into “change production data”. I said no to the default and offered the alternative: an explicit allowlist per scheduled run. Teams still got the feature, with deliberate permission.

### Influence and collaboration

**“How do you influence a team you don’t manage?”** \> *Why they’re asking: the core lead-level skill.*

> I make the right path the easiest path. For the evaluation standards, I didn’t send a policy memo. I shipped a reference implementation, migrated one production agent myself, then gave teams scaffolding, a tutorial and contract-test fixtures. When adoption is cheaper than doing it your own way, you don’t need authority.

**“Tell me about working with a difficult colleague.”** \> *Why they’re asking: emotional maturity. Don’t badmouth anyone, and show you looked for their underlying concern.*

> An agent-team lead kept rejecting the shared dataset contract and wanted to keep their own format **\[assumed\]**. I asked what it would cost them. Their real concern was that migrating would freeze their evaluation work during a launch. So I wrote a normalizer that read their existing format into the shared one, and they migrated after the launch on their own schedule. The resistance wasn’t to the idea, it was to the timing.

**“How do you explain complex technical work to non-technical stakeholders?”** \> *Why they’re asking: C3’s customer-facing culture, and senior engineers presenting to executives.*

> I write two versions. For the async LLM queue I wrote a detailed design and a separate plain-language explainer. For leadership I lead with the decision and the risk, not the mechanism. In the revenue discussion, I explained causality as “the people who clicked were already more likely to book, so we need a control group to know what the assistant itself added.” That landed better than any statistics.

**“Tell me about a time you went beyond your role.”** \> *Why they’re asking: ownership. Do you only do assigned tickets?*

> Nobody asked me to audit the portfolio’s operational health. I noticed the dashboards disagreed with each other, so I reconciled seven of them, more than 80 widgets built by six teams. I even reverse-engineered an undocumented eval-results API from a frontend’s network calls. That’s how the 0% tool-selection result and an exhausted SLO error budget surfaced before standard alerting caught them.

### Prioritization, tech debt and change

**“How do you prioritize when everything is urgent?”** \> *Why they’re asking: judgment about impact, and whether you can say “not now”.*

> I rank by user and production risk first, then by unblocking others, then by my own roadmap. Concretely: silent data loss in production feedback beat new evaluator features. A blocked adopter team beat my refactors. I make the tradeoff visible to my manager, rather than quietly working 60 hours to do it all.

**“How do you balance tech debt against new features?”** \> *Why they’re asking: whether you’re pragmatic or a purist.*

> I pay down debt when it’s actively slowing delivery or causing incidents, and I attach it to feature work where I can. The destination consolidation is the example. Rather than a “rewrite everything” project, it was four reversible waves, each consumer migrating with shadow comparison and a real rollback. Debt reduction that can’t be rolled back is a feature launch in disguise.

**“Tell me about a process change you drove.”** \> *Why they’re asking: impact beyond code.*

> I changed what code review meant on the team, from syntax and style to semantics: concurrency, data integrity, failure isolation, reproducibility. I backed it with examples of real bugs caught that way, so it read as useful rather than pedantic.

**“How do you learn a new technology quickly?”** \> *Why they’re asking: AI tooling changes monthly, and they need people who keep up.*

> I build something real with it right away and read the source when the docs run out. For agent-to-agent protocols, MCP and graph orchestration, I learned by building evaluation adapters against real agents, which forced me to understand each framework’s actual contract. Then I write it down so the next person learns faster.

### Culture fit (C3-specific)

**“C3 is intense and in the office five days a week. How do you feel about that?”** \> *Why they’re asking: C3 is known for a demanding, in-office culture, and the Platform job application asks about five days a week in Redwood City. They’re screening out people who’ll leave in six months.*

Answer honestly, because this decides whether you’d be happy there. If yes: \> I do my best work close to the team, especially on platform work where decisions \> happen in hallway conversations. The Fremont–Redwood City commute is real, and I’ve \> planned for it **\[assumed: confirm you’re OK with this\]**.

**“What would you do in your first 90 days?”** \> *Why they’re asking: whether you’ll learn before you change things.*

> First 30 days: learn the type system and the agent platform hands-on, and ship something small. Days 30–60: meet the teams that consume the platform and find the top three problems they share. Days 60–90: propose and start one improvement with a measurable success criterion, probably around evaluation or tool governance.

**“What’s your biggest professional regret?”** \> *Why they’re asking: self-reflection without self-pity.*

> Not measuring impact from day one. I built the evaluation platform without instrumenting adopter onboarding time or regressions caught, so today I can describe what it does better than I can quantify what it changed. On my next platform I’ll define the outcome metrics before the first commit.

**“What are your salary expectations?”** (recruiter) \> *Why they’re asking: to check you’re in their band, and to anchor you early.*

> I’d like to understand the level and full scope first. I’m targeting total compensation in line with senior or lead roles in the Bay Area AI market, and I’m flexible on the mix of base and equity. What’s the range for this level?

Research the C3 bands on levels.fyi beforehand. Remember that equity is in a public company, so judge the value by the stock’s volatility.

------------------------------------------------------------------------

## 3. Project deep dive \#1: Evaluation and release platform

(Full narrative: `resume-support/external/03-ai-evaluation-platform.md`)

Likely follow-ups and your answers:

| Question                                        | Answer                                                                                                                                                                                                                                                                                                                                            |
|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Why a library instead of a service?             | A service adds availability, deployment, tenancy and on-call obligations, and it centralizes product-specific logic. Contracts plus reference implementations were enough. Targets and datasets stay with their owners.                                                                                                                           |
| How does the CI gate work?                      | It asks two independent questions: is the candidate acceptable at all (absolute floor), and did it regress too far from the pinned baseline (allowed drop)? Effective floor = max(absolute min, baseline − allowed drop). Report-only metrics are visible but never block. Missing, NaN, errored or count-mismatched populations **fail closed**. |
| Why not just compare means?                     | A better mean on a smaller or easier population is misleading. Blocking metrics require complete, equal populations.                                                                                                                                                                                                                              |
| How do you make results reproducible?           | Commit-pinned prompts, schemas, agent version, dataset, evaluator and model, recorded as typed, schema-versioned metadata with conflict-rejecting merges. Free-form tags don’t work because they can be silently mutated.                                                                                                                         |
| How do you trust LLM judges?                    | Calibrate against human-labeled traces: confusion matrix, precision, recall, F1, specificity. Judges stay **report-only** until calibration and variance justify letting them block.                                                                                                                                                              |
| How do you link offline results to prod traces? | Direct root identity is preferred. A correlation lookup must find exactly one completed terminal root in the expected project. Ambiguity fails closed; never pick the nearest trace by time.                                                                                                                                                      |
| What would you change?                          | Build the privileged PR-gate control plane (trusted trigger, isolated candidate deployment, exact-head check) earlier, and measure adopter onboarding time from day one. I don’t have that number and I wish I did.                                                                                                                               |

## 4. Project deep dive \#2: Multi-agent trip-planning runtime

(Full narrative: `resume-support/external/02-multi-agent-systems.md`)

| Question                                        | Answer                                                                                                                                                                                                                                                                                  |
|-------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Host vs specialist split?                       | The host owns continuity, routing, elicitation, final composition and streaming. Specialists own domain prompts, tools, memory, evals and UI artifacts. They communicate through a typed task/result envelope, never shared graph state.                                                |
| When is something a remote agent versus a tool? | Use a remote agent for independently owned, context-heavy work. Keep bounded deterministic work as a local tool, so trivial calls don’t pay for network, auth, timeout and retry handling.                                                                                              |
| What goes in a handoff?                         | The task, correlation context, IDs, dates and a focused question. Pass **references, not payloads**, and let the specialist fetch authoritative data. Copied payloads go stale and increase token and privacy exposure.                                                                 |
| How is memory designed?                         | Three state classes: per-thread graph checkpoints (to resume), optional personalization memory (enriches the prompt and can fail independently), and transactional trip data (stays with its system of record). A memory failure degrades the answer but can’t corrupt or terminate it. |
| Failure handling?                               | Timeout, unavailable, malformed envelope and domain failure stay distinct classes. The host degrades the traveler-facing reply but preserves the class for diagnosis. Missing telemetry is reported as “unknown”, not 100% success.                                                     |
| Scale?                                          | Tens of thousands of service requests a day, thousands of routed turns and tool calls, dozens of handoffs. The handoff error rate was zero on the measured day, and the tool error rate was about 1.5%. These counts are different layers, so never sum them.                           |
| Your ownership?                                 | Be precise: architecture and observability design. Your trip-expert online-eval PRs were a **prototype** (not merged).                                                                                                                                                                  |

------------------------------------------------------------------------

## 5. Agentic AI questions (Agentic AI Platform role)

**Intent accuracy vs. tool correctness vs. end-to-end task success?** \> They’re separate layers with separate evaluators. Routing or intent is a \> classification against labeled intents. Tool correctness covers selection, \> arguments and handling the result, checked deterministically where possible against \> fixtures. Task success is a trajectory or outcome judgment over the whole \> conversation. A correct tool call can still produce a failed task, and an aggregate \> score hides which layer broke.

**How do you evaluate multi-turn agents and calibrate judges?** \> I use simulated-traveler conversations plus replayed real conversations, scored per \> turn and per conversation, for things like preference retention and elicitation \> quality. For judges, I build a human-labeled set, report the confusion matrix, \> precision, recall and F1 against it, and track attribution agreement. A judge only \> gates releases once it’s calibrated. I also watch for judge drift when the judge \> model or prompt changes, which is why judge assets are version-pinned.

**How do production traces become regression tests? How do you catch failures hidden by aggregate scores?** \> Sample production traces, have the scheduled online evaluators score them, and route \> failures and human overrides into a labeled queue. Promote confirmed failures into \> versioned datasets with their provenance. Hidden failures show up through \> per-slice reporting (by brand, intent and suite) and by completeness checks. A suite \> silently scoring 0% can be masked in a combined pass rate. I’ve caught exactly that.

**Simulation vs. offline eval vs. online experiments?** \> Offline eval with deterministic tool fixtures for fast PR gating. Simulation for \> multi-turn behavior and edge cases you can’t wait for in production. Sampled online \> eval for drift and real distribution. Randomized experiments for the \> business-outcome question. Only those support causal claims; engagement cohorts \> are self-selected.

**Which actions need approval? How do you measure overrides?** \> Classify actions by reversibility and blast radius. Reads are autonomous. \> Reversible writes are autonomous with an audit trail. Irreversible, financial or \> external actions need human approval. Track the override rate per action type: a \> high rate means the agent isn’t ready for autonomy, and a near-zero rate on a \> stable sample is evidence to relax the gate. Autonomy should be earned from \> calibrated evaluation evidence, with escalation triggers on low confidence or \> policy hits.

**Quality vs. latency vs. throughput vs. cost?** \> Measure each at node or tool granularity, not service averages. Then apply \> targeted fixes: route easy turns to cheaper models, cache, trim payloads to the \> fields the model actually needs (one projection removed about two-thirds of a \> payload), and stream partial results. Report cost against a business denominator \> such as cost per delivered artifact. For shared capacity, start with quotas and \> bounded concurrency before building a scheduler.

**How do you make agent actions auditable and recover from failed tool calls?** \> Use typed envelopes with correlation IDs spanning request, node, tool, handoff and \> model call. Record exact provenance: agent, prompt, model and policy versions. Use \> idempotency keys on mutating tools so retries are safe. Use explicit failure \> classes, compensating actions or rollback for multi-step workflows, and a durable \> checkpoint to resume from. Use bounded identifiers in metrics, never raw traveler \> text.

**MCP Gateway angle (ask *them* about this too):** \> My consolidation audit found three runtimes with three implementations of the same \> image-ID scheme, plus incompatible coordinate and review-scale conventions. Shared \> upstream access doesn’t guarantee shared semantics. A governed gateway needs \> versioned tool contracts, ownership, provenance and per-consumer migration with \> shadow comparison.

------------------------------------------------------------------------

## 6. System design (expect architecture + schema + Java classes + concurrency)

**Order to follow every time:** requirements and invariants → entities, keys and indexes → APIs (verbs + idempotency) → Java classes → transactions and concurrency → failure handling → then scale.

### Seat / flight booking: two users reserve the same seat

- **Schema:** `seat(id, flight_id, seat_no, status, version)`, `hold(id, seat_id, user_id, expires_at)`, `booking(id, seat_id, user_id, status, payment_id, idempotency_key UNIQUE)`.
- **Exclusivity:** use a conditional update, `UPDATE seat SET status='HELD', version=version+1 WHERE id=? AND status='AVAILABLE' AND version=?`. If 0 rows change, the other user lost. You can also add a unique constraint on active holds per seat.
- **Expiring holds:** set a TTL on `hold`. A sweeper (or a lazy check on read) returns expired holds to AVAILABLE.
- **Payment failure:** release the hold, or allow a retry within the TTL.
- **Lost success response:** the client retries with the same `Idempotency-Key`, and the server returns the stored result instead of charging twice. Use a `POST /bookings` idempotency table keyed on (user, key).
- **Java:** `SeatService.hold(seatId, userId)` with `@Transactional` and optimistic locking; `BookingService.confirm(holdId, paymentToken, idemKey)`.

### Bookshop / library (reported with Elasticsearch, DynamoDB streams, fines)

- **Entities:** Book (ISBN), Copy, Member, Loan(copy, member, due_at, returned_at), Fine(loan, amount, status), Reservation.
- **Search:** Elasticsearch fed by change-data-capture or DynamoDB streams. The primary store stays the source of truth.
- **Concurrency:** checkout uses a conditional update on copy status. Calculate fines on return, or with a nightly job. Fines go in a separate table so policy can change.
- **Class sketch:** `LoanService`, `FinePolicy` (strategy interface, so fine rules can evolve), `InventoryRepository`.

### Car search and comparison (evolving requirements, ACID)

- Use normalized `vehicle`, `listing(price, location, availability)` and `dealer` tables, plus a search index. Store comparison sets per user.
- Be ready for “now add X”. Show that the schema can extend without migrating everything (attribute table or JSONB for specs).

### Messaging app (SQL relationships)

- `user`, `conversation`, `conversation_member(conv_id, user_id, last_read_msg_id)`, `message(id, conv_id, sender_id, created_at, body)` with index (conv_id, created_at).
- Discuss ordering per conversation, read receipts via `last_read_msg_id`, fan-out on write vs read, and idempotent client message IDs.

### Your differentiator in design rounds

Bring in your instincts: **fail closed on incomplete data, idempotency keys, deterministic ownership on retries, separate metric/state classes, and instrument each boundary with its own denominator.**

------------------------------------------------------------------------

## 7. Coding (Java, blank editor, write your own tests)

Practice compiling and running `main` with your own asserts. Always state complexity and edge cases.

| Problem                                | Key insight                                                                                                                                    | Complexity  |
|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|-------------|
| Browser history                        | ArrayList + `cur` + `last` index. `visit` sets `last = cur` (truncating forward history).                                                      | O(1) per op |
| Remove k digits (min, LC 402)          | Monotonic increasing stack: pop while top \> d and k \> 0. Strip leading zeros; return “0” if empty. **If asked for max**, pop while top \< d. | O(n)        |
| Reaching points (LC 780)               | Work backwards with modulo: `tx %= ty` when tx \> ty, and so on. Handle the case where one side equals the source.                             | O(log max)  |
| Remove k adjacent duplicates (LC 1209) | Stack of (char, count). Pop when count hits k.                                                                                                 | O(n)        |
| Path between two tree nodes            | Find the LCA, then path(LCA→a) reversed + path(LCA→b).                                                                                         | O(n)        |
| Two Sum, O(1) space                    | Ask: can I sort? Do I need original indices? Sort plus two pointers, or sort an index array.                                                   | O(n log n)  |
| Reverse linked list m..n (LC 92)       | Dummy head. Walk to node m−1, then head-insert n−m times.                                                                                      | O(n)        |
| Perfect squares (LC 279)               | DP: `dp[i] = min(dp[i - j*j] + 1)`, or BFS.                                                                                                    | O(n√n)      |
| RLE compress/decompress                | Emit (count, value) pairs. Round-trip test: `decode(encode(x)).equals(x)`. Cover empty input, single run and multi-digit counts.               | O(n)        |
| Course schedule                        | Kahn’s topological sort; a cycle means processed count \< n.                                                                                   | O(V+E)      |
| Daily temperatures                     | Monotonic decreasing stack of indices.                                                                                                         | O(n)        |
| Valid / min-remove parentheses         | Stack of indices.                                                                                                                              | O(n)        |

```java
class BrowserHistory {
    private final List<String> pages = new ArrayList<>();
    private int cur = 0, last = 0;
    BrowserHistory(String home) { pages.add(home); }
    void visit(String url) {
        cur++;
        if (cur < pages.size()) pages.set(cur, url); else pages.add(url);
        last = cur;                      // discards forward history
    }
    String back(int steps)    { cur = Math.max(0, cur - steps); return pages.get(cur); }
    String forward(int steps) { cur = Math.min(last, cur + steps); return pages.get(cur); }
}
```

```java
static String removeKdigits(String num, int k) {   // smallest result
    Deque<Character> st = new ArrayDeque<>();
    for (char c : num.toCharArray()) {
        while (k > 0 && !st.isEmpty() && st.peekLast() > c) { st.pollLast(); k--; }
        st.addLast(c);
    }
    while (k-- > 0 && !st.isEmpty()) st.pollLast();
    StringBuilder sb = new StringBuilder();
    for (char c : st) if (!(sb.length() == 0 && c == '0')) sb.append(c);
    return sb.length() == 0 ? "0" : sb.toString();
}
```

```java
static boolean reachingPoints(int sx, int sy, int tx, int ty) {
    while (tx >= sx && ty >= sy) {
        if (tx == sx && ty == sy) return true;
        if (tx > ty) { if (ty == sy) return (tx - sx) % ty == 0; tx %= ty; }
        else         { if (tx == sx) return (ty - sy) % tx == 0; ty %= tx; }
    }
    return false;
}
```

------------------------------------------------------------------------

## 8. Questions to ask them

**Recruiter (ask early):** Which exact team and level? How many coding, design and behavioral rounds remain? Does design include OO code, a DB schema, or both? Java allowed, and which environment (CoderPad)? Are AI tools allowed? How many references, and must one be a former manager? What are the in-office expectations? (Redwood City 5 days a week vs. your Fremont commute.)

**Hiring manager / team:** - How does the agent platform decide when an agent may act autonomously versus require approval? - How are agent evaluations run today: offline gates, online sampling, human review? What’s missing? - How does the MCP Gateway handle tool versioning, ownership and breaking changes across teams? - What does success look like for this role in 6 and 12 months? - How do you trade off customer-specific (FDE) work against platform generality?

**Leadership:** Where is C3’s agentic platform headed relative to customers building on frontier-model vendors directly? How is engineering investment split between platform and applications?

------------------------------------------------------------------------

## 9. Gaps to close before the loop

1.  **Pre-Expedia career history and education.** Not in the Expedia folder. Write the WHO-style walkthrough for each role.
2.  **Mentoring evidence.** The register marks it *unsupported*. Get 1–2 real, named examples.
3.  **Verify the feedback-gap figures** (only secondary evidence so far) or use approximate language.
4.  **Pick references** and brief them on the two deep-dive projects so their account matches yours.
5.  **Java fluency.** Do timed practice in a blank editor with your own tests.
6.  **Read C3’s MCP Gateway article** (April 30, 2026) and prepare one sharp question.

## Public product references

- [Expedia trip planning — public product context](https://www.expedia.com/why/trip-planning). Related product context for the itinerary-planning story; not proof of the agent backend or evaluation SDK.
- [Expedia Ask Filter — related Expedia product context](https://www.expedia.com/product/ask-filter/). AI Filters and Property Q&A; no claim of personal ownership or contribution.

These pages provide public product context. They do not establish personal authorship, evaluation SDK implementation, backend architecture or performance results. The shared evaluation SDK was built in private repositories; direct contribution evidence remains separate.
