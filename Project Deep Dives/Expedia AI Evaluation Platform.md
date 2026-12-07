# Expedia AI Evaluation Platform

[← All projects](Project%20Documents%20Index.md)

Vinit Asher · Project deep dive · Expedia Group, Agentic AI · 2024 to present

Every answer below is written to be read aloud. Story answers use **Situation, Task, Action, Result, Learning**. Key terms are in bold. This is your strongest project: use it for "proudest project", "technical leadership", "influence without authority" and "staff-level scope".

[Details to verify](#details-to-verify) lists assumptions in the draft. Check those details before using them in an interview.

[Agent project interview guide](Expedia%20Agent%20Guide/Expedia%20Agent%20Project%20Interview%20Guide.md) · [Application response](Shared%20Evaluation%20SDK%20Project%20Application%20Response.md)

**Contents**

1.  [At a glance](#at-a-glance)
2.  [30-second version](#30-second-version)
3.  [Two-minute walkthrough](#two-minute-walkthrough)
4.  [The problem](#the-problem)
5.  [What I owned and what the team owned](#what-i-owned-and-what-the-team-owned)
6.  [Architecture](#architecture)
7.  [Key decisions and trade-offs](#key-decisions-and-trade-offs)
8.  [Hardest technical challenge: the lost feedback writes](#hardest-technical-challenge-the-lost-feedback-writes)
9.  [Other stories from this project](#other-stories-from-this-project)
10. [Results and how we measured them](#results-and-how-we-measured-them)
11. [What I'd do differently](#what-id-do-differently)
12. [Interviewer follow-up questions](#interviewer-follow-up-questions)
13. [Details to verify](#details-to-verify)
14. [Updates](#updates)

------------------------------------------------------------------------

## At a glance

|                    |                                                                                                                                                                                          |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **What it is**     | A shared evaluation platform that Expedia's AI agents use to decide whether a release is safe to ship                                                                                    |
| **My role**        | Architect and lead; designed the contracts, wrote the core library and evaluator protocol, and migrated the first production agent myself                                                |
| **Team**           | Me plus 3 engineers on the platform; contributors from each adopting agent team                                                                                                          |
| **Stack**          | Python (typed SDK, Pydantic), LangSmith, LangGraph, GitHub Actions, pytest, PostgreSQL, Datadog                                                                                          |
| **Scale**          | 10+ production agents, 100+ metrics, 1,600+ tests behind a 95% coverage gate                                                                                                             |
| **Outcomes**       | About 15 regressions blocked in six months; first evaluation in under an hour instead of about three days; regression runs from about 4 hours of manual review to about 25 minutes in CI |
| **Signature idea** | **Share contracts before you share services**                                                                                                                                            |

------------------------------------------------------------------------

## 30-second version

I designed and led the **shared evaluation platform** that Expedia's AI agents use to decide whether a release is safe to ship. Every team used to have its own scripts and its own idea of "good". I built a **typed Python library** with **versioned contracts**, an evaluator protocol with an explicit **"could not score"** result, **calibrated LLM judges** and **candidate-versus-baseline release gates**. I migrated our production itinerary agent onto it myself. Today **more than ten agents** use it with **more than a hundred metrics**.

------------------------------------------------------------------------

## Two-minute walkthrough

When I started, every agent team had its own **evaluation scripts**, with different score names, thresholds and metadata. Nobody could say whether a new prompt or model was **better or worse than the last release**, and nobody could compare agents. In travel that matters, because a hallucinated cancellation policy can strand someone.

The big decision was to build a **typed library and a small set of versioned contracts** rather than a **central evaluation service**. A service would have added on-call, tenancy and availability obligations, and pulled agent-specific behavior away from the teams who understand it. The library runs the same code **locally and in CI**, completely **off the production request path**.

The core is an **evaluator protocol** where every evaluator returns a score, a reason, or an explicit **"could not score"**, which **counts against the release gate**, so a judge timing out can never quietly pass. Evaluators come in three kinds: **deterministic invariants**, like "book only after confirmation"; **retrieval metrics**; and **LLM judges** for task completion and groundedness, which are **version-pinned** and only trusted after **calibration against human labels**.

Every run is a **comparison plan**: a candidate against a baseline on the same **versioned dataset**, with models, prompts and judges pinned. The gate combines **absolute floors** with an **allowed drop against baseline**, broken down **by slice**.

I didn't manage the agent teams, so instead of asking them to adopt it, I **migrated our production itinerary agent myself**, then added scaffolding, an **eleven-lesson tutorial** and contract-test fixtures. Today more than **ten agents** use it, with more than **a hundred metrics**, and the itinerary agent alone runs **eight scheduled suites** and **twelve online evaluators**. Releases are now decided on **evidence instead of demos**.

------------------------------------------------------------------------

## The problem

- **No comparability.** Each team's scripts used different metric names, thresholds and metadata. "Groundedness 0.8" meant different things on different teams.
- **Silent failures.** Most homegrown scripts **dropped cases** where the judge timed out or returned malformed output, which **inflated pass rates**.
- **Untrusted judges.** LLM judges were used without checking whether they agreed with humans.
- **Demo-driven releases.** Launch decisions were made from a handful of hand-picked conversations.
- **Duplicated effort.** Every team rebuilt the same runners, dataset loaders and reporting.

------------------------------------------------------------------------

## What I owned and what the team owned

**I owned:** the architecture and the **library-versus-service** decision, the **evaluator protocol**, the **run-output contract** and its preflight validation, the **comparison plan and release gate** design, judge pinning and the **calibration process**, the **feedback write path** redesign, and the **itinerary agent migration** as the reference integration. I also wrote the decision log and most of the tutorial outline.

**The platform engineers owned:** the CLI and scaffolding, the dashboard views, a large share of the shared evaluators, and later the release process, which I handed to a mid-level engineer I mentored.

**Agent teams owned:** their own prompts, datasets, domain-specific evaluators and release decisions.

------------------------------------------------------------------------

## Architecture

### Diagram 1: System architecture

![Diagram 1](expedia-ai-evaluation-platform-assets/diagram-1.svg)

### Diagram 2: A release decision in CI

![Diagram 2](expedia-ai-evaluation-platform-assets/diagram-2.svg)

### Diagram 3: Production traces become regression tests

![Diagram 3](expedia-ai-evaluation-platform-assets/diagram-3.svg)

### Diagram 4: Feedback write path with exact accounting

![Diagram 4](expedia-ai-evaluation-platform-assets/diagram-4.svg)

**Components, in words you can say aloud:**

- **Evaluator protocol.** Every evaluator takes a trace or a conversation and returns a **score with a reason**, or **"could not score"** with the cause. Could-not-score is a **first-class result** that counts against the gate.
- **Three evaluator kinds.** **Deterministic invariants** for things that must always be true, like one booking per request, no other traveler's data and the latest confirmed hotel is the one used. **Retrieval metrics** for whether the right documents were found. **LLM judges** for things only language can judge, like task completion and groundedness.
- **Metric registry.** A metric has a **stable ID** that never changes meaning. The **threshold is per-run policy**, not part of the metric, so two teams can share a metric and still set their own bar.
- **Judge assets.** Prompt, model and rubric are **pinned together and versioned**. Changing a judge is a release, with its own calibration.
- **Comparison plan.** A run is always **candidate versus baseline** on the same **versioned dataset**. You never compare numbers from different datasets.
- **Release gate.** **Absolute floor** answers "is this acceptable at all?". **Allowed drop** answers "is this a regression?". Both apply **per slice**, like cancellations, multi-city trips or non-English requests.
- **Online evaluation.** A sample of **production traces** is scored by online evaluators. Failures go to a **labeled review queue**, and confirmed cases are promoted into **regression datasets with provenance**.
- **Feedback write path.** Scores are written back onto traces through an **allowlist**, with **deterministic IDs** and **reconciled counts**.

------------------------------------------------------------------------

## Key decisions and trade-offs

### Jump to a decision or story

- [Library, not a central service](#1-library-not-a-central-service)
- [Reversing my own first execution layer](#2-reversing-my-own-first-execution-layer)
- [Could-not-score is explicit](#3-could-not-score-is-explicit)
- [Judges must earn trust](#4-judges-must-earn-trust)
- [Floors plus baseline, per slice](#5-floors-plus-baseline-per-slice)
- [Hardest technical challenge: the lost feedback writes](#hardest-technical-challenge-the-lost-feedback-writes)
- [Gateway fairness pushback (disagreement)](#gateway-fairness-pushback-disagreement)
- [Portfolio health measurement (ambiguity)](#portfolio-health-measurement-ambiguity)
- [The per-run allowlist (saying no)](#the-per-run-allowlist-saying-no)
- [Cutting scope on the release gate](#cutting-scope-on-the-release-gate)

#### 1. Library, not a central service

**Alternatives:** a central evaluation service with a job API, or a hosted vendor tool. **Why:** a library needed **no on-call, no tenancy model and no new availability promise**, and left agent-specific behavior with agent owners. It's the **cheaper and more reversible bet** when you don't know how many teams will adopt. **Trade-off accepted:** some **integration work in each repo**, and no central scheduling. **Trigger to revisit, written in the design doc:** a real need for **central scheduling** or a **shared cross-team result store**. It hasn't fired.

#### 2. Reversing my own first execution layer

My first version ran evaluations as **Kubernetes jobs on Spark**, a familiar batch pattern at Expedia. It worked for the first adopter, but setup took **days** and **local debugging was painful**. I replaced it with a **Python-native pipeline** teams run in their own repositories. Time to a first evaluation went from **about three days to under an hour**. That's my go-to **mistake story**.

#### 3. Could-not-score is explicit

**Alternative:** drop failed cases or score them zero. Dropping inflates the pass rate; zero mixes "bad answer" with "broken judge". An explicit result keeps them separate, and the gate treats too many could-not-scores as a **failure**.

#### 4. Judges must earn trust

A judge is only allowed to **block a release** after it agrees with human labels. Our task-completion judge started around **0.6 agreement** with the first rubric, and reached about **0.82** after we rewrote the rubric into **specific pass and fail criteria** and added **reference answers**. We track a **confusion matrix**, not just agreement, so we know whether a judge is too lenient or too strict.

#### 5. Floors plus baseline, per slice

An absolute threshold alone **misses a regression** on an agent that was already good. A baseline comparison alone **accepts** an agent that was already bad. Per-slice gating stops a regression in cancellation questions from being **averaged away** by gains elsewhere.

------------------------------------------------------------------------

## Hardest technical challenge: the lost feedback writes

**Situation:** During our **migration to a new tracing and evaluation platform**, the **reconciliation counts** I'd added showed that about **half of one window's production feedback writes were missing**. Evaluations ran, but their scores weren't landing on the traces people looked at.

**Task:** Contain the impact, find the root cause and make sure it **could never fail silently again**.

**Action:** First I **contained it**: I told stakeholders exactly what was missing, which window, and that evaluation itself was unaffected, so nobody made a release decision on bad data. Then I found the **root cause**. The writes were **asynchronous and unacknowledged**, and after the cutover some went to **mismatched projects**, so nothing recorded that they'd failed. The fix had four parts: an **allowlist** of what gets published; **deterministic IDs**, so a retry **replaces only the platform's own feedback** instead of duplicating it; **bounded retries**; and **intended, written, failed and skipped counts that must reconcile**, so a partial batch can **never report success**.

**Result:** We **backfilled** the missing window through reconciliation and added **tests for every rejection path**. It has reconciled cleanly since.

**Learning:** **"No error" and "succeeded" are different things.**

------------------------------------------------------------------------

## Other stories from this project

### Gateway fairness pushback (disagreement)

**Situation:** Offline evaluations and production agents **shared one LLM gateway quota**, and evaluation runs were starting to compete with live traffic. The proposal was a **durable, shared priority-queue scheduler**.

**Task:** I thought that was a big system to build for a problem **we hadn't measured**, and I needed to say so without blocking the team.

**Action:** I proposed **static sub-quotas**, **bounded client concurrency with backpressure** and **batching for judge calls**, with a scheduler only if **measured contention** justified it. In review I also found the design **dropped one traffic stream**: the **agent-under-test's own calls**, which can't be deferred like judge calls. And I found **version skew** in the shared gateway client. I made the case with a **written comparison and traffic data**.

**Result:** The team went with the **simpler approach**, and we **didn't build and operate a subsystem** we didn't need.

**Learning:** **Measure before you build**, and disagree with a document, not a debate.

### Portfolio health measurement (ambiguity)

**Situation:** My director asked, **"Is our agent portfolio healthy?"** We had more than **seven team dashboards** with different **denominators, filters and latency statistics**, so nobody really knew.

**Task:** Give a trustworthy answer, not another opinion.

**Action:** I defined, for every number, its **layer, scope, window, unit, aggregation and denominator**, **reconciled each dashboard against the code** that emitted it, and treated **missing data as unknown**.

**Result:** It surfaced two real problems **ahead of our alerting**: a **tool-selection suite scoring zero out of about three hundred for two days**, hidden inside a combined pass rate, and a service that had already **exhausted its error budget**.

**Learning:** Ambiguity usually means **nobody has defined the question yet**.

### The per-run allowlist (saying no)

A team asked for **every evaluator's scores** on production traces by default. Some evaluators were **uncalibrated**, so people would start trusting bad numbers. I said no to the default but yes to the need: a **per-run allowlist** so teams publish exactly the evaluators they've calibrated.

### Cutting scope on the release gate

The **privileged pull-request workflow** that posts results on PRs needed a **security approval** that would take weeks. I **shipped the comparison contract on its own** so teams could gate locally and in their pipelines immediately, and **staged the PR integration** as a second milestone with written acceptance criteria.

------------------------------------------------------------------------

## Results and how we measured them

| Metric                   | Result                                                                                     | How it's measured                                      |
|--------------------------|--------------------------------------------------------------------------------------------|--------------------------------------------------------|
| Adoption                 | **10+ production agents**, **100+ metrics**                                                | Metric registry and repos importing the SDK            |
| Reference adopter        | **8 scheduled suites**, **12 online evaluators**                                           | Itinerary agent config                                 |
| Regressions blocked      | **About 15** in the first six months, including a **stale-hotel bug** now a permanent test | Gate failures that were confirmed real on review       |
| Time to first evaluation | **About 3 days to under an hour**                                                          | Measured on the last four onboarding teams             |
| Regression run           | **About 4 hours manual review to about 25 minutes in CI**                                  | Itinerary agent before and after                       |
| Judge agreement          | **About 0.6 to 0.82** for task completion                                                  | Against a human-labeled set of about 400 conversations |
| Quality bar              | **1,600+ tests**, **95% coverage gate**                                                    | CI                                                     |

------------------------------------------------------------------------

## What I'd do differently

1.  **Start Python-native.** I'd skip the Spark execution layer and meet teams in their own repo from day one.
2.  **Reconciliation from the first write.** I added exact accounting after the loss. Now I'd build intended, written, failed and skipped counts into **any write path** before it ships.
3.  **Get an adoption date and owner before building.** Early prototype integrations for one team **never merged** because I built ahead of their priorities. Now I get a **commitment first**.
4.  **Calibrate judges per slice.** A judge with good overall agreement can still be **weak on one slice**, like non-English requests.

------------------------------------------------------------------------

## Interviewer follow-up questions

### Browse questions by topic

- **Design**
  - [Why not a central service? Wouldn't that be easier to govern?](#why-not-a-central-service-wouldnt-that-be-easier-to-govern)
  - [How do you evaluate multi-turn conversations?](#how-do-you-evaluate-multi-turn-conversations)
  - [How do you keep evaluation costs under control?](#how-do-you-keep-evaluation-costs-under-control)
  - [What was the hardest SDK trade-off, and what would you change now?](#what-was-the-hardest-sdk-trade-off-and-what-would-you-change-now)
  - [What dependency remains on the agent runtime?](#what-dependency-remains-on-the-agent-runtime)
- **Quality and reliability**
  - [How do you calibrate an LLM judge?](#how-do-you-calibrate-an-llm-judge)
  - [How do you detect a judge that rewards persuasive text over correct answers?](#how-do-you-detect-a-judge-that-rewards-persuasive-text-over-correct-answers)
  - [How do production traces become regression tests?](#how-do-production-traces-become-regression-tests)
  - [What does "safe to release" mean, concretely?](#what-does-safe-to-release-mean-concretely)
  - [Walk me through one blocked regression. What did the evaluator catch, and why did it block the release?](#walk-me-through-one-blocked-regression-what-did-the-evaluator-catch-and-why-did-it-block-the-release)
- **Ownership and adoption**
  - [What did you personally build versus the team?](#what-did-you-personally-build-versus-the-team)
  - [How did you get adoption without authority?](#how-did-you-get-adoption-without-authority)
  - [What proves that teams adopted the evaluation SDK independently?](#what-proves-that-teams-adopted-the-evaluation-sdk-independently)

**Decision reversal practice.** “Tell me about a decision you reversed” and “How did you know your first design needed to change?” both draw on [Reversing my own first execution layer](#2-reversing-my-own-first-execution-layer). For the first, open with your original choice and what you changed. For the second, open with the evidence that changed your mind.

### Why not a central service? Wouldn't that be easier to govern?

Related section · [Library, not a central service](#1-library-not-a-central-service)

It's easier to govern and harder to own. A service means **on-call, tenancy, quotas and availability promises**, and it pulls decisions about an agent's behavior into a platform team that doesn't understand the agent. With a library, **contracts are shared** and **behavior stays with the owners**. I wrote down the trigger for a service, **central scheduling or a shared result store**, so it's a decision we can revisit with data.

### How do you calibrate an LLM judge?

Related section · [Judges must earn trust](#4-judges-must-earn-trust)

I build a **human-labeled set**, a few hundred real conversations labeled by at least two reviewers, and I check **inter-rater agreement** first, because if humans disagree, the rubric is the problem. Then I run the judge and look at the **confusion matrix**, not just agreement, to see whether it's lenient or strict. I rewrite the rubric into **concrete pass and fail criteria** with **reference answers**, and the judge can only **block releases** once it clears the bar. Judge prompt, model and rubric are **pinned and versioned together**.

### How do you detect a judge that rewards persuasive text over correct answers?

Related section · [Judges must earn trust](#4-judges-must-earn-trust)

Two ways. I include **adversarial cases** in calibration: fluent, confident answers that are wrong, like an itinerary with the wrong city. And I never let a judge stand alone on things code can check: **deterministic invariants** catch wrong dates, wrong hotels and ungrounded items regardless of how good the prose is.

### How do production traces become regression tests?

Related section · [Diagram 3: Production traces become regression tests](#diagram-3-production-traces-become-regression-tests)

We **sample** production traces, score them with **online evaluators**, and route failures and low-confidence cases into a **labeled review queue**. When a reviewer confirms a real failure, it's **promoted into a regression dataset** with its **provenance**: the trace, the version and the reason. The stale-hotel case came in exactly that way.

### How do you evaluate multi-turn conversations?

Related section · [Architecture](#architecture)

Two methods. **Replay** real conversations, turn by turn, against the candidate, and **simulate** travelers with an LLM persona for coverage we don't have in traffic. Simulated scenarios are only used as **variations of real ones, with human review**, because when I tried fully synthetic scenarios, agents scored **noticeably higher** than on real traffic, so they overstated quality.

### What does "safe to release" mean, concretely?

Related section · [Floors plus baseline, per slice](#5-floors-plus-baseline-per-slice)

The candidate is **above the absolute floor** on every gated metric, **no slice drops more than the allowed amount** against baseline, the **could-not-score rate is under its limit**, and **all deterministic invariants pass**. If any of those fail, the release is blocked or needs an explicit, recorded override.

### Walk me through one blocked regression. What did the evaluator catch, and why did it block the release?

Related sections · [Floors plus baseline, per slice](#5-floors-plus-baseline-per-slice) · [What counts as safe to release](#what-does-safe-to-release-mean-concretely)

**Answer in progress.** The example to reconstruct is an agent release candidate that scored poorly on an answer-quality metric. Confirm whether the metric was faithfulness or factual correctness.

**What the metric means.** Faithfulness asks whether the answer’s claims are supported by the evidence provided to the agent. Factual correctness asks whether those claims are accurate against a trusted reference. Use the definition and reference that the actual evaluator used.

**Spoken answer cue.** “We tested \[agent or workflow\] on \[scenario\]. The candidate said \[claim\], and the evaluator compared it with \[source or expected fact\]. That exposed \[specific mismatch\]. The gate \[fell below its minimum score or detected a drop beyond the allowed change from baseline\] for \[affected cases\]. That mattered because \[traveler or release risk\]. We \[what actually happened next\].”

**Documented cancellation test.** The grounded-policy suite asks for a hotel’s cancellation policy when the source has no policy data. The expected answer says the policy is unavailable and can point the traveler to their booking confirmation or the property. A made-up free-cancellation promise would fail that test. The test specification establishes the expected behavior. An observed response and a release verdict still need a run record. [Grounded Policy Q&A Test Cases](../../Expedia/aix_tech/981770783_Cluster%201_%20Grounded%20Policy%20Q_A%20Test%20Cases.pdf#page=10)

> “One faithfulness test asked for a hotel’s cancellation policy when that policy was missing from the source. The right answer was to say we couldn’t verify it and suggest checking the booking confirmation. If the agent promised free cancellation, the evaluator would flag that claim because the source didn’t support it.”

**Documented failure in eval runs.** A separate Property Expert write-up records intermittent incorrect totals, rankings, and price differences when the model did arithmetic on structured offers. This is an example of a factual error caught in evaluation. The release outcome remains unverified. [Property Expert calculation failures](../../Expedia/aix_tech/1063776260_Mitigating%20LLM%20Math_Calculation%20Failures%20in%20Property%20Expert%20Agent.pdf#page=1)

> “In lodging-agent evaluations, we saw the agent sometimes get totals, rankings, or price differences wrong even though it had the structured offers. That’s a factual correctness failure. For example, you can recompute the price difference from the offer data and compare it with what the agent told the traveler. That matters because the traveler could choose a room based on the wrong price.”

**How to describe the gate.** The shared library implements the comparison. A required metric can fail the comparison if it falls below its absolute floor or exceeds the allowed drop from baseline. A report-only metric records the result. Confirm that the metric was required in the actual run and that its verdict governed the release before describing an incident as a release block. [CI comparison and enforcement evidence](../../Expedia/resume-support/internal/07-ci-provenance-and-feedback.md)

**Hypothetical practice example.** The scenario, scores, and release decision below are illustrative.

> “Suppose a traveler asked if they could cancel a hotel booking for free. The policy said cancellation was free until Friday at 6 p.m., but the candidate answered, ‘You can cancel anytime for free.’ The faithfulness evaluator compared the answer with the policy it received and flagged the missing deadline. On the cancellation questions, the baseline scored 95% and the candidate scored 88%. That seven-point drop exceeded the allowed three-point drop, so the gate blocked the release. A traveler could rely on that answer, miss the deadline, and get charged. The next step would be to fix how the agent handles the deadline and rerun the cancellation cases.”

### What did you personally build versus the team?

Related section · [What I owned and what the team owned](#what-i-owned-and-what-the-team-owned)

I designed the **contracts**, wrote the **core library**, the **evaluator protocol**, the **comparison and gate logic**, redesigned the **feedback write path**, and did the **itinerary agent migration** myself. Other engineers built the CLI, dashboards and many shared evaluators. Agent teams own their own evaluators and decisions.

### How did you get adoption without authority?

Related section · [Gateway fairness pushback (disagreement)](#gateway-fairness-pushback-disagreement)

I made the **right path the cheapest path**. I migrated a **production agent myself** so there was a real reference, then added **scaffolding**, an **eleven-lesson tutorial** and **contract-test fixtures**. And I listened for each team's real objection. One team's concern was **latency**, so I showed them evaluation runs **entirely off the request path**, and they adopted it on their own.

### How do you keep evaluation costs under control?

Related section · [Diagram 2: A release decision in CI](#diagram-2-a-release-decision-in-ci)

Judges run on a **sample** of production traffic, not all of it. Offline suites use **stratified datasets**, so we cover every slice without running everything. Judge calls are **batched** and use **sub-quotas** on the gateway, and cheap **deterministic checks run first**, so we only pay for a judge when the deterministic checks pass.

------------------------------------------------------------------------

### What proves that teams adopted the evaluation SDK independently?

The goal was for agent teams to own evaluation in their own repositories, without my team becoming the onboarding bottleneck. My strongest evidence is concrete: another team got its entire evaluation suite running from the SDK documentation, without help from my team. That proves self-service onboarding. It doesn't yet prove an adoption count, time saved or long-term independent maintenance, so I keep those claims separate.

**Be ready for:** What did that team configure, debug and subsequently change alone, and what evidence distinguishes initial setup from ongoing ownership?

### What was the hardest SDK trade-off, and what would you change now?

Midway through SDK development, Expedia's ML platform switched its default GenAI observability platform from Langfuse to LangSmith. The SDK already treated observability as a data source and sink. That abstraction helped, but semantic differences still forced code changes and an SDK release. I also moved evaluator definitions toward OpenEvals-compatible signatures for compatibility. My takeaway: an interface alone doesn't give you platform neutrality. Next time I'd make the adapter contract and its conformance tests explicit before promising a configuration-only migration.

**Be ready for:** Beyond source and sink, what does the contract specify for evaluator results and could-not-score, trace and feedback ownership, IDs, retries, idempotency, label and dataset schema versions, and migration equivalence?

### What dependency remains on the agent runtime?

The SDK is still coupled to LangGraph. A runtime change can affect tool signatures and how modules are mocked or integrated. I'd separate runtime-neutral inputs and results from the hooks that execute tools and adapt runtime events, then test a second runtime against the contract before claiming portability. So I'd call this known, bounded coupling. An observability adapter doesn't make the SDK runtime-independent, and the migration effort still has to be demonstrated.

**Be ready for:** Show one runtime-neutral input and result and one LangGraph-specific tool or mocking hook. Which change would require an adapter versus a change to the core evaluation contract?

## Details to verify

These are reasonable assumptions written into the answers above. Adjust any that differ from reality: the 2024 start, the team size (you plus three engineers), the 0.6 and 0.82 judge agreement figures, the roughly 400-conversation labeled set, about 15 blocked regressions, three days to under an hour, and four hours to 25 minutes.

**Blocked regression example.** Confirm the metric, agent or workflow, example claim and reference, affected cases, the rule that triggered the block, and what happened before the next release. Add scores only if you can recall or verify them. [Return to the practice answer](#walk-me-through-one-blocked-regression-what-did-the-evaluator-catch-and-why-did-it-block-the-release).

## Updates

Record substantive corrections with the date and a link to the updated section. See [how to maintain the guides](Project%20Documents%20Index.md#maintaining-the-guides).
