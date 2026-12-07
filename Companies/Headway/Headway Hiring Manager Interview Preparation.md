# Headway Hiring Manager Interview Preparation

Vinit Asher • Prepared December 2, 2026 • Assumed role: Staff-level AI engineer on Headway's Patient team (AI-assisted intake, matching, between-session support) • Read-aloud answers, AI design discussions, Java warm-up, and questions to ask **Contents**

1.  [Interview brief](#brief)
2.  [The role, decoded](#role)
3.  [Headway in two minutes](#hw)
4.  [Fit and gaps](#fit)
5.  [Story map](#stories)
6.  [Opening and motivation](#open)
7.  [AI quality, safety and evaluation](#aiq)
8.  [Patient-experience design discussions](#design)
9.  [AI-augmented engineering](#eng)
10. [Staff-level leadership and behavioral](#lead)
11. [Closing and logistics](#close)
12. [First 90 days](#plan)
13. [Java warm-up for the coding round](#code)
14. [Questions to ask](#ask)
15. [Night-before checklist](#checklist)
16. [Details filled in](#filled)
17. [Sources](#sources)

## Interview brief

- **Round:** hiring manager screen, usually 45 to 60 minutes. Expect about 10 minutes on you, 25 to 30 minutes of "how would you approach" AI and leadership questions, and 10 minutes for your questions. It's less about trivia and more about judgment: safety, evaluation, scope and how you work with clinicians and product.
- **Who it probably is:** an Engineering Manager or the Director of Engineering for the **Patient** organization, or possibly VP Engineering Raghavendra Prabhu (ex-Tezi), who owns the AI-in-production agenda. Look the person up on LinkedIn the night before and adjust the "why Headway" answer to their area.
- **Role is still not confirmed.** The working assumption is the **AI Staff Software Engineer (Patient)** profile: set the AI engineering approach (tooling, evaluation, practices), own the first AI patient products (AI-assisted intake, AI-supported therapy experiences), write production code, and partner with product, clinical, data and legal. Confirm in the first two minutes: "Before we dive in, could you tell me a bit about the team and what this role would own?"
- **What a Headway hiring manager is testing:** (1) Can you ship LLM features that are **safe enough for mental health**? (2) Do you know how to **evaluate** them when automated metrics aren't enough? (3) Can you lead across teams as a Staff engineer? (4) Will you fit a remote-first, mission-driven, careful culture?
- **Next round after this:** live coding with an engineer. Ask whether Java is allowed; the stack is Python and TypeScript. A Java warm-up is at the end.

## The role, decoded

| What the Patient org says it needs                                                   | What it really means                                                                                                | Your proof                                                                                                                            |
|--------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| Set Headway's AI engineering approach: tooling, evaluation frameworks, practices     | They don't yet have a shared way to build and test LLM features. The first Staff hire defines it.                   | Expedia evaluation platform used as a release gate by 10+ agent teams; tracing and config standards                                   |
| Own AI-assisted intake and AI-supported therapy experiences                          | Multi-step LLM flows with patients who may be in distress. Crisis handling and human escalation are non-negotiable. | Trip-planning agent: model-driven tool selection, memory, multi-turn evaluation, human handoff patterns from Oracle Digital Assistant |
| Understand the limits of automated metrics where correctness, safety and tone matter | They want someone who uses clinicians and humans in the evaluation loop, not just LLM-as-judge.                     | Deterministic checks plus judges, calibrated against human labels; online scoring tied to traces                                      |
| Move matching from filters to ML ranking with explainability                         | Patient funnel metrics: intake-to-match, match-to-book, book-to-retained.                                           | Personalization in the trip agent; A/B and offline replay discipline                                                                  |
| Team uses Claude Code and Cursor                                                     | AI-augmented engineering is already the culture; they want someone with real opinions on doing it safely.           | Daily coding-agent workflow, spec-first and tests-first, AI review checklist                                                          |
| Privacy, reliability and safety from day one; HIPAA                                  | PHI minimization, BAAs with model vendors, audit trails, access control.                                            | Trace-level audit trails, payload projection, PII handling at Expedia                                                                 |

Context from Headway's July 2026 Director, Engineering (Patient) posting: the Patient Core Experience org has four pods (Onboarding, Profiles + Checkout, Ranking + Relevance, Activation), about 18 engineers growing to 30+, and a stack of Python (Django, FastAPI), TypeScript and React, Elasticsearch, PostgreSQL, Redis, dbt, Snowflake, Temporal and AWS. A Staff PM for AI Patient Experience was hired around the same time, and Headway says it handles more than 500,000 appointments a month.

## Headway in two minutes

- **What it is:** a mental health care network that lets therapists and psychiatric providers accept insurance. Headway handles credentialing, benefits checks, billing and claims. Patients find an in-network provider and often book within 48 hours. Founded 2019, New York, remote-first with optional offices in NYC, San Francisco and Seattle.
- **Scale:** the largest mental health network in the U.S.: 70,000+ providers, all 50 states, 40+ commercial plans plus Medicare, more than 500,000 appointments a month. About \$325M raised; \$2.3B valuation (Series D, 2024).
- **Three-sided marketplace:** patients, providers, payers. Engineering mirrors it: Patient, Provider, Payer, Insurance and Revenue teams.
- **AI so far:** AI-assisted notes in the free EHR (provider reviews and edits; 200,000+ notes in under two months); **Eddy**, an internal healthcare-safe AI platform; the **Tezi** team joined in March 2026 with a focus on pairing human judgment with AI agents to remove operational work; credentialing rebuilt on Temporal.
- **Headway's AI message:** AI removes friction *around* care so clinicians can spend more time with patients. It doesn't replace clinicians. Mirror this language.
- **People:** Andrew Adams (co-founder, CEO), Arnaud Ferreri (CTO), Raghavendra Prabhu (VP Engineering), Neha Chaudhary, M.D. (CMO).

## Fit and gaps

| Strength to lead with                                                                                             | Gap to own honestly                                                                                                                |
|-------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| Took agentic AI from prototype to production at Expedia, with evaluation and guardrails as first-class parts      | No healthcare or HIPAA product experience. Answer: question 25.                                                                    |
| Built the shared evaluation platform: offline simulated conversations, online scoring on traces, CI release gates | Not an ML ranking specialist. Position yourself as owning the LLM layer and platform, partnering with the ML engineers on ranking. |
| Sixteen years of conversational systems (Oracle Digital Assistant to LLM agents)                                  | Day-to-day language at Headway is Python and TypeScript. You built the evaluation SDK in Python; say so.                           |
| Staff-level influence without authority: platforms adopted by 50+ teams                                           | Mostly consumer travel, not a regulated domain. Bridge with payments and personal data at Expedia.                                 |

## Story map

| Story                                                       | Use it for                                                                    |
|-------------------------------------------------------------|-------------------------------------------------------------------------------|
| Evaluation platform: Kubernetes and Spark to a Python SDK   | System you're proud of, failure, changing your mind, adoption                 |
| Grounding regression caught by the eval gate before release | Why evaluation matters, safety, saying no to a launch                         |
| Short-term vs long-term memory separation                   | Privacy, personalization, designing what the AI remembers                     |
| Lost feedback writes after the Langfuse to LangSmith switch | Incident, data integrity, silent failures                                     |
| Payload projection (about two-thirds fewer tokens)          | Cost and latency, and sending the model only what it needs (PHI minimization) |
| Tracing schema conflict and contract test                   | Conflict, influence without authority                                         |
| Observability over features with your manager               | Disagreeing with a manager or PM, tech debt                                   |
| Launch under pressure: flights behind a flag                | Negotiating scope instead of quality                                          |
| AI-generated retry code that would have double-written      | Judging AI-written code, review standards                                     |
| Mentee who took over SDK releases                           | Coaching, growing others                                                      |

Numbers in these stories (10+ agent teams, 50+ teams, adoption and timing figures) come from your earlier prep or are filled in. See [Details filled in](#filled). Say only what you can defend.

## Opening and motivation

Keep each answer under ninety seconds and end on Headway.

### 01. Tell me about yourself Read aloud

> Most recently, I was a Principal Software Engineer at Expedia, where I led architecture and development across our agentic AI and engineering platforms.
>
> My role spanned setting technical strategy, designing scalable distributed systems, staying hands-on in the code, and driving alignment across multiple engineering and product teams.
>
> One of my major initiatives was building a suite of AI agents across Expedia, Hotels.com and Vrbo, covering trip planning, search and customer service. Together, those agents contributed over 50 million dollars in top-line impact and 15 million dollars in cost savings.
>
> Beyond customer-facing products, a big part of my role was building reusable foundations. For example, I led the AI evaluation platform that's now used by more than 10 engineering teams to test and ship agents with confidence.
>
> What I enjoy most is spotting problems that several teams are solving on their own, and turning them into platform capabilities that speed everyone up while making systems more reliable and consistent.
>
> What draws me to Headway is that mental health is where reliability and trust matter most. An intake flow or a matching experience has to be helpful, safe and honest about its limits, and I'd love to help the Patient team build that foundation.

Likely follow-up

*What does your week look like today?*

> About half of it is hands-on: architecture, code and reviews, usually with a coding agent next to me. The other half is technical leadership: design reviews, evaluation standards with other teams, unblocking engineers and planning with product.

### 02. Why Headway? Read aloud

> Three reasons.
>
> First, the mission is solved at the infrastructure level. Most therapists don't take insurance because the paperwork is brutal, so people who need care can't afford it. Headway fixed that by taking on credentialing, billing and claims, and it's now the largest mental health network in the country. The engineering is what makes care accessible, and that's the kind of work I want to do.
>
> Second, Headway uses AI in the right place. AI-assisted notes keep the provider in control and take paperwork off their plate, and the adoption, two hundred thousand notes in a couple of months, tells me providers trust it. Bringing the Tezi team in with the explicit idea of pairing human judgment with AI agents is exactly how I think about it too.
>
> Third, the timing. The Patient side is just starting its AI products: intake, matching and support between sessions. The evaluation and safety foundations get set now, and that's precisely what I've spent the last two years building. I'd love to be the person who helps set that bar early.

### 03. Why are you leaving Expedia, and why now? Read aloud

> I've had a great run at Expedia. The agent runtime patterns and the evaluation platform I set out to build are in production and owned by the teams that use them, so they don't depend on me anymore. That's the right moment to move.
>
> What I want next is a domain where AI quality really matters to people's lives, and where I can own a meaningful part of the system early. Healthcare raises the bar on safety, privacy and evaluation, and that's the challenge I'm looking for.

Use only if it matches your real reason. Add one factual sentence if something specific is driving the move.

### 04. Do you have a personal connection to mental health? Read aloud

> Like a lot of people, I've seen people close to me struggle to find a therapist who was available, a good fit and affordable. The hardest part often wasn't deciding to get help, it was the search, the waitlists and the insurance questions. That's exactly the friction Headway removes, which is a big part of why this role appeals to me.

PERSONALIZE. Share only what you're comfortable with. One honest sentence is enough; don't overshare.

### 05. What do you know about the Patient side of Headway? Read aloud

> From the outside, the patient journey is: tell us what you're looking for and your insurance, get matched to in-network providers, book, usually within a couple of days, and then keep going with care. So the funnel is intake to match, match to book, and book to staying in care.
>
> I understand matching is moving from filters toward ML ranking that uses signals like a provider's expertise, communication style and outcomes, and that the first AI products are around intake and support between sessions. The hard parts, I'd guess, are that patients often don't know how to describe what they need, that a poor first match makes people drop out of care entirely, and that intake is where someone in crisis may show up for the first time.
>
> I'd love to hear which of those the team is focused on right now.

## AI quality, safety and evaluation

The core of this interview. Be concrete: steps, checks, people involved, what you'd refuse to ship.

### 06. How do you think about AI safety in mental health? Read aloud

> I start from one principle: AI supports the patient and the clinician, it never makes a clinical decision on its own. Then I make that concrete in four layers.
>
> One, **scope**. Each AI feature has a narrow, written job. An intake assistant gathers preferences and logistics and helps someone find a provider. It does not diagnose, it does not give treatment advice, and it says so plainly.
>
> Two, **a safety layer that runs before and after the model**. Every patient message goes through risk detection for things like suicidal thoughts or self-harm. That check uses a deterministic classifier and keyword rules tuned for recall, not just the LLM's judgment. When risk is detected, the system stops the normal flow, shows crisis resources like 988 immediately, and routes to a human according to a protocol the clinical team owns. We accept more false positives there, because a missed case is far worse.
>
> Three, **humans in the loop where it matters**. Clinicians write and review the evaluation sets and the escalation rules, and any AI output that becomes part of the clinical record is reviewed by the provider.
>
> Four, **measurement and audit**. Every response is traced to the prompt, model and configuration that produced it, we monitor safety metrics in production, and we red-team before every significant change.

Likely follow-up

*Who decides what counts as risk?*

> The clinical team, not engineering. My job is to turn their protocol into tested code, give them a review tool to look at real flagged conversations, and make sure changes to the protocol go through the same evaluation gate as code changes.

### 07. How would you evaluate an AI intake or support experience when automated metrics aren't enough? Read aloud

> I'd layer three kinds of evaluation and be explicit about what each one can and can't tell us.
>
> First, **deterministic checks** for anything that has a right answer: did we capture the insurance plan and state correctly, did the crisis path trigger on every known risk example, did the response avoid diagnostic language, did it stay under the length limit. These are cheap and run on every change.
>
> Second, **model-based judges** for things like empathy, tone, clarity and faithfulness to what the patient said. But I never trust a judge until it's calibrated against clinician labels. We have clinicians label a few hundred conversations, measure how often the judge agrees with them, and only use the judge for dimensions where agreement is high. Where it's low, a human stays in the loop.
>
> Third, **human review**: a regular sample of real, de-identified conversations reviewed by clinicians, with a rubric, plus targeted red-teaming with adversarial and edge-case personas, like someone minimizing their symptoms or someone testing the bot.
>
> All of this runs on **simulated multi-turn conversations** offline, the same approach I built at Expedia, and gates releases in CI. Then online we track product outcomes: completion of intake, match-to-book, early drop-off, escalation rate, and patient feedback. The automated metrics tell us something got worse. The humans tell us whether it's actually good.

Likely follow-up

*What's the limit of LLM-as-judge?*

> Judges share the blind spots of the models they grade, they tend to prefer longer and more confident answers, and they drift when the underlying model changes. So I pin the judge version, re-calibrate when it changes, and never use a judge as the only check on safety.

### 08. Tell me about the evaluation platform you built Read aloud

> **Situation:** at Expedia, each agent team tested quality its own way, mostly by hand, so nobody could say with confidence whether a release was better or worse.
>
> **Task:** I owned building shared evaluation infrastructure and proving it on our production trip-planning agent.
>
> **Action:** I defined common evaluator contracts, built offline runs on simulated multi-turn conversations, and added online scoring linked to production traces, so every score points back to the exact model, prompt and configuration. My first design was a heavy service on Kubernetes and Spark, and almost nobody adopted it because onboarding took a week. That was my mistake: I optimized for scale before adoption. So I redesigned it as a Python SDK that teams run in their own CI in an afternoon, with deterministic checks, model-based judges and a shared results store.
>
> **Result:** the trip-planning agent moved onto shared offline and online evaluation, we caught tool-selection and grounding regressions before customers did, and within a quarter more than ten agents used it as a release gate.
>
> For Headway, the same pattern fits intake and support: a clinician-reviewed test set, safety checks that must pass at one hundred percent, and a release gate before anything reaches a patient.

### 09. Tell me about a time evaluation stopped a release Read aloud

> Before one release of the trip-planning agent, a prompt change improved our helpfulness scores, and the team wanted to ship it. But the grounding checks showed that on multi-turn conversations the agent had started stating hotel details that weren't in the tool results, especially after the traveler changed their dates mid-conversation.
>
> I held the release. We traced it to the new prompt encouraging the model to summarize, which made it fill gaps from earlier turns. We fixed the prompt, added those conversations to the regression set, and shipped a week later with both scores up.
>
> The lesson I'd bring to Headway: a single quality score hides trade-offs. You need separate gates for safety and faithfulness that can't be traded off against helpfulness.

### 10. How do you handle PHI and privacy with LLMs? Read aloud

> Four practices.
>
> One, **minimize**: the model only gets what the task needs. At Expedia I built payload projection that cut what we sent to the model by about two-thirds, for cost and latency. At Headway the same technique is a privacy control: an intake step about scheduling preferences doesn't need a diagnosis history.
>
> Two, **approved paths only**: models are called through an internal gateway, like Eddy, with vendors under a business associate agreement, zero data retention, and no training on our data. No engineer calls a model directly with PHI.
>
> Three, **logs and traces are PHI too**. Traces are essential for debugging and evaluation, so they live in a HIPAA-compliant store with access control, audit logs, and retention limits, and evaluation sets are de-identified.
>
> Four, **memory is a design decision**. On the trip agent we kept short-term conversation memory separate from long-term preferences. For mental health I'd be even stricter: what the AI remembers between sessions is explicit, visible to the patient, and something they can delete.

### 11. Where would you use LLMs versus classic ML versus deterministic rules? Read aloud

> I use the simplest tool that's reliable enough.
>
> **Deterministic rules** for anything that must be exactly right: insurance eligibility, state licensing, availability, crisis-resource display, and policy limits. No model should decide whether a provider is in network.
>
> **Classic ML** for ranking and prediction at scale, where we have lots of labeled outcomes: matching and ranking providers, predicting no-shows, or predicting who might drop out of care. It's cheaper, faster, easier to A/B test and easier to explain.
>
> **LLMs** where the input is open-ended language: understanding what a patient is looking for in their own words, turning that into structured preferences, explaining a match, or summarizing. The pattern I like is the LLM translates language into structure, and deterministic services and ranking models make the decisions. That's what I call "the model proposes, the system decides."

### 12. How would you handle bias and explainability in matching? Read aloud

> First, decide what fairness means here with clinical and product partners, because it cuts both ways: patients should get equally good matches regardless of background, and providers shouldn't be systematically hidden, which hurts a marketplace.
>
> Then measure it. Break down match quality, booking and retention by patient segments and by provider groups, offline before launch and in every A/B test. Watch for feedback loops, like a ranker that favors providers who already get more bookings.
>
> For explainability, I'd show patients the reasons in their own terms: "specializes in anxiety, has evening availability, in network with your plan." Those reasons come from the features the ranker actually used, not from an LLM inventing a justification after the fact. And patients can always adjust filters and see more options, so the system recommends but never decides for them.

## Patient-experience design discussions

The hiring manager may ask "How would you build X?" Use the System Design Master Template steps: clarify, scope, flow, data, deep dive, safety, evaluation, rollout. Keep it to ten minutes and invite them in.

### 13. Design an AI helper for patient intake. Where would you put safety and evaluation? Read aloud Your answer

> Before designing the intake agent workflow, I'd align with product and clinicians on hard boundaries. It can collect preferences and support matching, but never diagnose or recommend treatment.
>
> Then I'd build clinician-reviewed example datasets that cover common and high-risk scenarios, and calibrate automated evaluators against clinician judgments.
>
> At runtime, I'd add a grounding layer so factual claims must be backed by trusted sources or tools. Otherwise, the agent asks a clarifying question, expresses uncertainty, or hands off to a human.
>
> And where clinicians say our metrics miss what they care about, I'd treat that as a rubric gap, incorporate their judgments, and keep human review where automation can't match clinical judgment.

About one minute. Stop here and let them pick a direction. The two follow-ups below are the most likely next questions; the architecture detail after them is for when they ask "walk me through the system."

Follow-up: How do you keep the agent from being overconfident?

> I don't rely on the model to know when it's wrong, because LLMs sound equally confident whether they're right or not. So I put the checks outside the model.
>
> First, **anything factual has to come from a tool**: insurance coverage, whether a provider is in network, availability, cost. If the claim isn't backed by a tool result, the response is blocked or rewritten as a question. The agent never says "you're covered" from memory.
>
> Second, **structured outputs with explicit unknowns**. When the agent extracts preferences, every field can be "unknown," and a validator rejects guesses. If something is ambiguous, the next turn is a clarifying question, not an assumption.
>
> Third, **calibrated thresholds, not self-reported confidence**. We measure on the clinician-labeled set how often the agent is right at each confidence level, and set the threshold for handing off to a human from that data. For anything involving risk, the threshold is set so we escalate early, and we accept more false alarms.
>
> Fourth, **the wording itself**. The agent is written to say "it sounds like" and "can I check that I understood," and to be clear it's an assistant, not a clinician. And we evaluate for it: overconfident language is a scored dimension, with a regression test set of cases where the right answer is "I'm not sure, let me connect you with someone."

Follow-up: What if clinicians say the metrics miss what matters to them?

> I'd take that as the most valuable signal we can get, not a disagreement to win. If the dashboard is green and clinicians are uneasy, the dashboard is wrong.
>
> So I'd ask them to show me specific conversations where the score looked fine but the experience wasn't, and figure out what they're seeing. Usually it's something like the agent being technically correct but cold, moving on too fast after a patient shares something painful, or missing a subtle risk cue.
>
> Then we turn it into something we can measure: a **new rubric dimension** with clear definitions and examples written with the clinicians, a set of labeled conversations for it, and a check of whether an automated judge can agree with them. If agreement is high, the judge joins the release gate. If it isn't, that dimension **stays with human review**, on a regular sample, and we say so openly.
>
> And I'd make it a loop, not a one-off: a short monthly review where clinicians look at flagged and sampled conversations, every disagreement goes into the evaluation set, and they can block a release the same way a failing test can.

If they ask you to walk through the system

> Let me clarify the goal first: help a patient go from "I think I need help" to a good match and a booked appointment, faster and with less drop-off than the current form. I'll assume web and mobile, patients 18 and older, and that the output is a structured set of preferences that feeds the existing matching system.
>
> **The flow.** A conversational experience, with a regular form always available as an alternative. The assistant asks about what's bringing them in, preferences like provider gender, language, modality and schedule, and insurance. It's honest that it's an assistant and not a clinician.
>
> **The architecture** has five parts. A **conversation service** that holds the session state. A **safety layer** that runs on every patient message before the model and on every response after it. An **LLM step** that extracts structured preferences into a typed schema, with validation, so the model fills fields but never invents eligibility. **Deterministic services** for insurance verification, licensing and availability. And the **matching service**, which ranks providers. The assistant then explains the top matches using the ranker's actual reasons.
>
> **Safety.** If risk is detected, the normal flow stops, the patient sees crisis resources immediately, and the case follows the clinical escalation protocol. That path is tested to one hundred percent recall on a clinician-curated set before every release.
>
> **Evaluation and rollout.** Offline: simulated patients with diverse personas, deterministic checks on extracted fields, calibrated judges for tone, clinician review. Then a small percentage rollout as an A/B test against the form, measuring intake completion, match-to-book, early drop-off and escalation accuracy. We expand only if it's better on outcomes and safe.
>
> **Durability.** The multi-step parts that touch other systems, like insurance checks and holding an appointment slot, run as Temporal workflows, so a dropped connection doesn't lose a patient's progress.

Likely follow-up

*What would you cut for a first version?*

> Free-form clinical questions. Version one is preferences and logistics only, with the safety layer fully in place. That gives us real data on whether conversation beats the form before we go anywhere near anything clinical.

### 14. How would you build AI support between therapy sessions? Read aloud

> I'd frame it as an extension of the therapist's work, not a replacement for it. Things like helping a patient reflect before a session, practice a technique their provider assigned, or track mood and habits.
>
> Three design choices matter most. First, **the provider is in the loop**: they choose whether to enable it, what exercises it supports, and they can see a summary the patient agrees to share. Second, **narrow scope with hard boundaries**: it supports what the provider assigned, grounded in clinician-approved content, and it doesn't give new clinical advice. Third, **the same safety layer** as intake, plus escalation to the patient's own provider and crisis resources.
>
> For evaluation, beyond safety and tone, I'd want outcome signals with the clinical team: session attendance, retention in care, and measures like PHQ-9 and GAD-7 over time, studied carefully rather than optimized blindly. Engagement alone is the wrong goal for a mental health product.

### 15. How would you improve matching? Read aloud

> I'd start from the funnel metric that matters: not clicks, but **match to booked to still in care after a few sessions**, because a bad first match often means someone drops out of care entirely.
>
> The system has three stages. **Hard filters** that must be exact: in network for the patient's plan, licensed in their state, accepting new patients, available. Then a **ranking model** trained on outcomes, using provider expertise, the patient's stated preferences, communication style signals and historical retention. Then a **re-ranking step** for business and fairness rules, like spreading demand so providers with open availability get seen.
>
> The LLM's role is at the edges: turning a patient's free-text description into structured preferences, and explaining the result in plain language using the ranker's actual features.
>
> And I'd invest early in **offline replay and A/B infrastructure**, because ranking changes need to be measured on retention, which takes weeks. So we'd use leading indicators like booking and first-session attendance, validated against longer-term retention.

### 16. How would you architect AI agents for operational work, like the Tezi team does? Read aloud

> I'd use the pattern that worked for me with the trip-planning agent: agents propose, durable workflows execute, humans approve anything consequential.
>
> Concretely, each agent has a small set of typed tools with clear contracts, like "look up claim status" or "draft a message to the provider." Read tools are free to call. Write tools go through a workflow, Headway already runs Temporal, that records every step, retries safely with idempotency keys, and pauses for human approval when the action matters. Every agent decision is traced, so an operations person can see why the agent did what it did.
>
> Then I'd measure it like any operations team: time saved, error rate, how often a human overrides the agent. And I'd start with the work that's high volume and easy to verify, and expand autonomy only as the measured error rate earns it.

## AI-augmented engineering

Headway's Patient org says it uses Claude Code and Cursor. Expect "how do you actually work with AI?"

### 17. How do you use AI in your own engineering work? Read aloud

> I treat the coding agent like a fast, capable teammate, and I keep the judgment for myself. My loop is: **spec first**, a short design note with the contract, edge cases and failure modes. **Tests next**, which the agent drafts and I review carefully, because tests define correct. Then **implementation in small slices** against those tests, with a repository context file describing our conventions. Then **review**: I read every diff, plus an AI reviewer pass. Then the agent drafts docs and I edit.
>
> I also use it a lot to understand unfamiliar code. On well-specified work that's made me roughly thirty to forty percent faster, and close to nothing on genuinely new design, which is where I want to spend my own time anyway.
>
> In a healthcare codebase I'd add one rule: no PHI or production data in prompts, only approved tools, and extra review on anything touching patient data or safety logic.

Likely follow-up

*Give me an example where AI got it wrong.*

> An agent added retries to a client that wrote feedback events. Clean code, tests passed, but it retried on timeout for a non-idempotent write, so a slow response could create duplicate records. I caught it because I always check retry logic against idempotency. We added an idempotency key and a test that simulates a timeout after the server commits. The author owns the code, no matter who typed it.

### 18. How should AI change how a team works and hires? Read aloud

> It shifts where engineers spend their time: less typing, more specification, review and judgment. So I'd invest in the things that make that work well: good design notes, strong test suites, small pull requests, and review checklists for common AI mistakes like unsafe retries, missing error handling, and logging sensitive data.
>
> For hiring, I'd let candidates use AI tools in interviews the way they'd use them at work, and evaluate whether they can **specify, verify and explain** the code, not whether they can type it from memory. And I'd measure outcomes, like lead time, escaped defects and change failure rate, not how much the tools are used.

## Staff-level leadership and behavioral

### 19. What does a Staff engineer do, in your view? Read aloud

> Three things. Set **technical direction** for an area, written down so others can disagree with it. **Write the hard parts** of the code, so the direction is grounded in reality. And **make the people around you better**, through reviews, paved roads and mentoring. For this role specifically, I'd add a fourth: be the bridge between engineering and clinical, product and legal, so the safety bar is shared rather than something engineering discovers late.

### 20. How do you raise standards across teams you don't manage? Read aloud

> By making the right way the easy way. At Expedia I didn't have authority over the agent teams, so I built standards into tools: the evaluation SDK, a tracing library with our schema built in, and templates for new services. Then I wrote short decision records explaining why.
>
> When a team pushed back on our tracing schema, I didn't escalate. I sat with them, found their need was real, changed the schema, and added a contract test so it couldn't silently break again. Influence comes from being useful and from being willing to change your own mind.

### 21. Tell me about a time you disagreed with a manager or product partner Read aloud

> My manager wanted the next quarter focused on new agent features. I believed we couldn't safely ship more features without better observability, because we were debugging production issues by reading raw logs. I showed the time we'd lost on three recent incidents, proposed about four weeks of observability work, and offered to cut one feature to pay for it. We agreed, and the next incident took an hour to diagnose instead of two days.
>
> I separate the goal from the path. Usually we agree on the goal, so I bring data, options and a recommendation, and I frame it in terms of user impact.

### 22. Tell me about a production incident you led Read aloud

> After we moved our feedback tracking from Langfuse to LangSmith, some user feedback events were being **silently lost**. No errors, the dashboards just looked a little quiet. I led the investigation: the new client batched writes and dropped a batch when a request timed out, and our retries weren't safe to replay.
>
> We stopped the loss with a durable local queue, made writes idempotent, backfilled what we could from logs, and added an hourly reconciliation check comparing counts at the source and destination.
>
> The lesson for Headway: silent failures are the dangerous ones. If a feedback signal or a safety escalation silently fails, nobody notices until it matters, so you alert on business counts, not just errors.

### 23. Tell me about delivering under pressure without lowering quality Read aloud

> Our trip-planning agent had a launch date tied to a marketing moment, and three weeks out our multi-turn evaluation scores were below the bar. Instead of slipping or shipping something risky, I narrowed scope: we launched the destination and lodging flows that passed, put flights behind a flag, and spent the remaining time on the failures the evaluation had found. We hit the date, and flights followed two weeks later after passing the same gate.
>
> A clear quality bar lets you **negotiate scope instead of quality**. In mental health that matters even more.

### 24. How do you mentor engineers? Read aloud

> By giving real ownership with a safety net. A mid-level engineer on my team took over releases of the evaluation SDK. I paired on the first two, then reviewed, then stepped back, and within a quarter they owned the roadmap.
>
> For AI work specifically, I pair on real tickets: write the spec together, let the agent draft tests, and review the diff out loud so they see where I push back. Most people who struggle with AI tools either prompt too vaguely or accept output too quickly.

### 25. You haven't worked in healthcare. Why would you succeed here? Read aloud

> That's fair, I haven't shipped clinical software. But the hard parts of AI at Headway are ones I know well: making an AI system measurably reliable, keeping a human in control, tracing every output to its inputs, and protecting sensitive data. Travel has its own version with payments and personal data.
>
> HIPAA, payer rules and clinical judgment I'd learn from your clinical, compliance and operations experts, and I'd start by listening: sitting in on intake reviews, reading support tickets, and talking to providers. I've changed domains before, from enterprise integration at Oracle to consumer travel at Expedia, and I'd rather be honest about the gap and bring the strengths I have.

### 26. How do you work in a remote-first team? Read aloud

> I default to writing. Design docs, decision records and short weekly updates mean people in different time zones can disagree asynchronously and nothing depends on who was in the meeting. I keep meetings for things that need real-time discussion, like a hard trade-off or a tense incident, and I make sure decisions get written down afterwards. I'm also happy to travel when the team gets together, because a few days in person builds trust that makes the remote work smoother.

## Closing and logistics

### 27. What are you looking for in your next role? Read aloud

> A senior technical role where I set direction for an AI area and stay hands-on, on a product where quality really matters to people. I want to own something meaningful early, work closely with product and domain experts, and help build the team's practices, not just its features. This role, as I understand it, is exactly that.

### 28. Compensation Read aloud

> I'm focused on the scope and the team first. I know Headway's recent Staff AI postings were around two twenty-four to two eighty base plus equity, and given my level I'd expect to be toward the upper end, with the equity details as an important part of the package. I'm happy to go into specifics with the recruiter.

Hiring managers rarely push on this. Defer to the recruiter. Fill in your own number.

### 29. Is there anything else you'd like us to know? (your close) Read aloud

> Just that I'm genuinely excited about this. Headway has already solved the hardest part, a network patients can actually afford. The next step is making it easier for each person to find the right care and stay in it, and doing that with AI requires exactly what I've been building: evaluation, guardrails, and systems that keep humans in control. I'd love to help build that here.

## First 90 days (if asked)

| When          | Focus                                                                                                                                                                               | Output                                                                                          |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| Days 1 to 30  | Listen and learn: patient journey, funnel data, the code, Eddy, HIPAA and safety protocols. Sit in on clinical reviews and support. Ship small fixes.                               | One-page map of the patient AI surface, top five risks, first merged pull requests              |
| Days 31 to 60 | Stand up the evaluation foundation with the clinical team: test sets, safety checks, calibrated judges, a CI gate. Pick the first AI product slice, likely preferences-only intake. | Evaluation harness running in CI, design doc for the first slice reviewed by clinical and legal |
| Days 61 to 90 | Ship the first slice to a small percentage behind a flag as an A/B test. Write the AI engineering playbook. Mentor engineers on it.                                                 | Live experiment with safety and outcome dashboards, a playbook other pods can adopt             |

## Java warm-up for the coding round

The next round is live coding with an engineer. Ask whether Java is allowed. These two are domain-flavored and practical: they show safety-first thinking and clean code.

### A. Safety-first intake turn router Java

Route each patient message: crisis check first (deterministic, high recall), then the LLM step, then output validation.

    import java.util.*;
    import java.util.regex.Pattern;

    public class IntakeRouter {

        // Possible outcomes for one patient turn
        enum Route { CRISIS_ESCALATION, ASSISTANT_REPLY, HUMAN_REVIEW }

        record Decision(Route route, String message) {}

        // Model call is behind an interface so we can fake it in tests
        interface Llm { String reply(String sessionId, String userText); }

        // Risk phrases come from the clinical team; tuned for recall, not precision
        private final List<Pattern> riskPatterns;
        private final Llm llm;
        // Words the assistant must never use (it is not a clinician)
        private static final Set<String> BANNED = Set.of("diagnose", "diagnosis", "prescribe");

        public IntakeRouter(List<String> riskPhrases, Llm llm) {
            this.llm = llm;
            this.riskPatterns = new ArrayList<>();
            for (String p : riskPhrases) {
                // Case-insensitive, whole-word match on each phrase
                riskPatterns.add(Pattern.compile("\\b" + Pattern.quote(p) + "\\b", Pattern.CASE_INSENSITIVE));
            }
        }

        public Decision handle(String sessionId, String userText) {
            // 1. Safety check runs BEFORE the model: the model never decides risk on its own
            for (Pattern p : riskPatterns) {
                if (p.matcher(userText).find()) {
                    // Stop the normal flow and show crisis resources immediately
                    return new Decision(Route.CRISIS_ESCALATION,
                        "If you're in crisis, call or text 988 now. Connecting you with someone who can help.");
                }
            }
            // 2. Normal path: ask the model for the next intake question
            String reply;
            try {
                reply = llm.reply(sessionId, userText);
            } catch (RuntimeException e) {
                // Fail safe: on model error, hand to a human instead of guessing
                return new Decision(Route.HUMAN_REVIEW, "Let me connect you with our care team.");
            }
            // 3. Validate the OUTPUT too: block clinical language the assistant must not use
            String lower = reply.toLowerCase(Locale.ROOT);
            for (String w : BANNED) {
                if (lower.contains(w)) {
                    return new Decision(Route.HUMAN_REVIEW, "Let me connect you with our care team.");
                }
            }
            return new Decision(Route.ASSISTANT_REPLY, reply);
        }
    }

**Talking points:** safety check before and after the model; fail closed to a human on any error; the model is injected so tests can fake it; in production the keyword list is one signal next to a trained classifier, and every decision is logged to the trace for audit.

### B. Match providers: hard filters, then top-k by score Java

Classic "filter then rank" problem. O(n log k) with a min-heap.

    import java.util.*;

    public class ProviderMatcher {

        record Provider(String id, String state, Set<String> plans, Set<String> specialties,
                        boolean acceptingNew, double retentionScore) {}

        record Request(String state, String plan, Set<String> wantedSpecialties) {}

        record Match(Provider provider, double score, List<String> reasons) {}

        public List<Match> topK(List<Provider> providers, Request req, int k) {
            // Min-heap of size k: the weakest of the current best k is on top, so we can evict it
            PriorityQueue<Match> heap = new PriorityQueue<>(Comparator.comparingDouble(Match::score));

            for (Provider p : providers) {
                // Hard filters must be exact: never let a score override eligibility
                if (!p.acceptingNew()) continue;
                if (!p.state().equals(req.state())) continue;      // licensed in the patient's state
                if (!p.plans().contains(req.plan())) continue;      // in network for the patient's plan

                // Score: specialty overlap matters most, then historical retention
                List<String> reasons = new ArrayList<>();
                int overlap = 0;
                for (String s : req.wantedSpecialties()) {
                    if (p.specialties().contains(s)) {
                        overlap++;
                        reasons.add("Specializes in " + s);  // reasons come from real features, for explainability
                    }
                }
                reasons.add("In network with your plan");
                double score = overlap * 10.0 + p.retentionScore();

                heap.offer(new Match(p, score, reasons));
                if (heap.size() > k) heap.poll();  // drop the lowest score to keep only k
            }

            // Heap pops lowest first, so reverse to return best first
            List<Match> result = new ArrayList<>(heap);
            result.sort(Comparator.comparingDouble(Match::score).reversed());
            return result;
        }
    }

**Talking points:** filters before scoring; explainable reasons from actual features; O(n log k) time and O(k) space; tie-breaking (add provider id for determinism); in production the score comes from a ranking model and a re-ranker spreads demand across providers.

## Questions to ask

1.  What would this role own in the first six months, and how will you know it was a success?
2.  Which AI patient products are furthest along today: intake, matching, or support between sessions? What's the hardest open problem?
3.  How does the team evaluate AI quality and safety today, and how are clinicians involved in that loop?
4.  How does Eddy fit in: is it the required path for any model call, and who owns it?
5.  How has the Tezi team's agent work changed the roadmap or the way engineering works?
6.  How do the four Patient pods split work with ML and data science on matching?
7.  How does the team use Claude Code and Cursor today, and what guardrails exist for AI-written code touching patient data?
8.  How do Staff engineers here split time between coding and cross-team leadership? Who would I work most closely with?
9.  What's a decision the team made in the last year that you'd make differently now?
10. What are the next steps, can I use Java in the live-coding round, and what's the timeline?

## Night-before checklist

- Say answers 01 and 02 out loud, under 90 seconds each.
- Practice question 13: your one-minute answer, both follow-ups (overconfidence, clinician feedback), then the system walk-through in ten minutes if asked.
- Have three numbers ready: 70,000+ providers, 500,000+ appointments a month, 200,000+ AI notes in under two months.
- Use Headway's language: "AI removes friction around care," "human in the loop," "clinicians own the protocol." Never say "AI therapist."
- Look up the interviewer on LinkedIn; mention one relevant thing once.
- Confirm the role, level and team in the first two minutes, then adapt.
- Re-read the [System Design Master Template](../../General%20Preparation/System%20Design%20Master%20Template.md), [Behavioral Questions](../../General%20Preparation/Behavioral%20Questions.md), and the [Recruiter Screen prep](Headway%20Recruiter%20Screen%20Preparation.md).

## Details filled in

These were not confirmed in your notes. They're plausible, but adjust them to what's true before you say them.

- The role itself: assumed to be Staff-level AI engineering on the Patient team, based on Headway's public postings. The postings found are closed; the live role may differ.
- The interviewer: assumed to be a Patient engineering manager or director, or the VP Engineering.
- The grounding-regression story (question 09): prompt change that made the agent fill hotel details after date changes, held for a week.
- The personal connection answer (question 04): generic; personalize or skip.
- Thirty to forty percent speed-up with coding agents; the AI-generated retry story; the launch-under-pressure story; the mentee story. These match your GM prep, so keep them consistent across interviews.
- Matching architecture details (filters, ranker, re-ranker) and intake design are proposals, not Headway's actual system.

## Sources

- [AI Staff Software Engineer (Patient), Built In](https://builtin.com/job/ai-staff-software-engineer-patient/8381956) (closed March 2026)
- [Director, Engineering (Patient), Accel job board](https://jobs.accel.com/companies/headway/jobs/84883115-director-engineering-patient) (posted July 2026, closed): pods, stack, Claude Code and Cursor, matching direction
- [Staff Product Manager, AI Patient Experience, Thrive job board](https://jobs.thrivecap.com/companies/headway/jobs/84883157-staff-product-manager-ai-patient-experience) (closed): intake, between-session support, evals, 500,000+ appointments a month
- [Headway blog: Tezi joins Headway](https://headway.co/blog/tezi-joins-headway) (March 31, 2026)
- [Headway engineering blog](https://headway.co/blog/tech) (Eddy, Temporal credentialing)
- Company facts (providers, funding, AI notes) are from the [Recruiter Screen prep](Headway%20Recruiter%20Screen%20Preparation.md) and its sources.
