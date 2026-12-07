# Rivian Hiring Manager Interview Preparation

Vinit Asher • Prepared November 23, 2026 • 32 read-aloud answers, stories, and questions to ask • Back-to-back with the coding round; see [Rivian Coding Interview Prep](Rivian%20Coding%20Interview%20Preparation.md) and [Rivian Recruiter Screen Preparation](Rivian%20Recruiter%20Screen%20Preparation.md). **Contents**

1.  [Interview brief](#brief)
2.  [Rivian in two minutes](#rivian)
3.  [Fit and gaps](#fit)
4.  [Story map](#stories)
5.  [Opening and motivation](#open)
6.  [Technical depth for Rivian](#tech)
7.  [Leadership and people](#lead)
8.  [Execution, prioritization and working at Rivian](#exec)
9.  [Closing questions](#close)
10. [Questions to ask](#ask)
11. [Night-before checklist](#checklist)
12. [Sources](#sources)

## Interview brief

- **Assumed role:** Staff / Principal AI engineer or AI engineering leader in Rivian's Palo Alto software org, most likely on Rivian Assistant and the agentic framework, Rivian Unified Intelligence, or Enterprise Applied AI. The answers work for a people-leadership or a senior technical-leadership role.
- **What a Rivian hiring manager is testing**, from candidate reports: a deep dive into past projects, failure stories, how you work with others, why Rivian, and how your background maps to the team's current problems. Often "behavioral plus light technical". One report had a short coding problem in the HM round, so keep the coding guide's top five fresh.
- **Still unknown:** the interviewer's name and team. If you can find them on LinkedIn, look for what they've posted about the assistant or autonomy, and mention it once.
- **Pacing for 45 minutes:** 2 minutes intro, 25 on your experience and leadership, 8–10 on technical depth, 8–10 on your questions. Highlighted words are the ones to land.

## Rivian in two minutes

|                  |                                                                                                                                                                                                                                                                                                                                  |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Momentum         | Q3 2026 (Oct 29): record **19,248 deliveries**, revenue **\$2.155B, up 38%**, **R2 is the best seller**. Software and services **\$605M at 42% margin**. 2026 delivery guidance raised to 67K–70K. RJ Scaringe (Nov 10): **2027 is an "inflection year"** for R2 scale and autonomy.                                             |
| Rivian Assistant | Agentic voice assistant ("Hey Rivian") that talks to every vehicle system, keeps context, does multi-step tasks, and calls third-party apps (first: **Google Calendar**) through an **in-house agentic framework**. Mix of in-house edge models and frontier LLMs. On R1 since May 12, 2026; on R2 it can run **fully offline**. |
| AI and autonomy  | In-house chip RAP1 and Gen 3 Autonomy Computer; LiDAR on future R2; **Large Driving Model** trained end to end from a fleet data flywheel; **Universal Hands-Free**; **Autonomy+** (\$2,500 or \$49.99/month); Point-to-Point early access now, eyes-off driving targeted for 2027.                                              |
| Data foundation  | **Rivian Unified Intelligence**: shared multi-modal data behind features, predictive maintenance and an AI diagnostic assistant for technicians, coming to the app.                                                                                                                                                              |
| Partners         | **VW joint venture** (up to \$5.8B), co-led by Chief Software Officer **Wassym Bensaid**; first VW cars on Rivian architecture ~2027. **Uber**: up to \$1.25B for autonomous R2 robotaxis from 2028.                                                                                                                             |
| Culture signals  | Mission "Keep the world adventurous forever". Vertically integrated, fast, cost-conscious while scaling R2 toward profitability. Don't raise layoffs or losses; show you ship efficiently.                                                                                                                                       |

## Fit and gaps

| What they'll want                      | Your position                                                                                     | How to play it                                                                      |
|----------------------------------------|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| Agents in production                   | Strong: multi-agent trip planning, typed tools, memory, streaming                                 | Lead with it; tie to Rivian Assistant's tool calls into vehicle systems.            |
| Quality and safety                     | Differentiator: evaluation platform used by 10+ agents                                            | Your strongest card. In a car, release gating before OTA is essential.              |
| Platforms other teams build on         | Strong: micro-frontends (50+ teams), configuration service, debugger                              | Maps to a capability registry where vehicle and app teams ship tools independently. |
| People leadership                      | Partial: Principal title, led a core platform team, hiring and mentoring mostly through influence | Say it plainly and confidently; use real people stories.                            |
| Automotive, embedded, on-device models | No direct experience                                                                              | Don't bluff. Show how you'd learn, and use the "no automotive experience" answer.   |

## Story map

| Story                                                       | Use it for                                                   |
|-------------------------------------------------------------|--------------------------------------------------------------|
| Evaluation platform: Kubernetes and Spark to a Python SDK   | Failure, changing your mind, building something people adopt |
| Lost feedback writes after the Langfuse to LangSmith switch | Incomplete information, data integrity, prioritization       |
| Observability over features with your manager               | Tech debt vs features, disagreeing with a manager            |
| Tracing schema conflict and contract test                   | Conflict, influence without authority                        |
| Mentee who took over SDK releases                           | Mentoring, delegation                                        |
| Senior engineer dominating design reviews                   | Difficult feedback, inclusive culture                        |
| Engineer missing milestones                                 | Underperformance                                             |
| Stale hotel context                                         | Technical depth, debugging, hardest bug                      |
| Payload projection (two-thirds fewer tokens)                | Cost and latency, testing model inputs                       |
| Personalization loaded at conversation start                | Product partnership, deciding with data                      |

Numbers in these stories (team size, 70% faster detection, 10+ agents, 40+ interviews) come from your earlier prep documents. Say them only if you're comfortable defending them.

## Opening and motivation

The first ten minutes set the frame. Keep each answer under ninety seconds and end on Rivian.

### 01. Tell me about yourself

> Most recently, I was a Principal Software Engineer at Expedia, where I led architecture and development across our agentic AI and engineering platforms.  
>   
> My role spanned setting technical strategy, designing scalable distributed systems, staying hands-on in the code, and driving alignment across multiple engineering and product teams.  
>   
> One of my major initiatives was building a suite of AI agents across Expedia, Hotels.com and Vrbo, covering trip planning, search and customer service. Together, those agents contributed over 50 million dollars in top-line impact and 15 million dollars in cost savings.  
>   
> Beyond customer-facing products, a big part of my role was building reusable foundations. For example, I led the AI evaluation platform that's now used by more than 10 engineering teams to test and ship agents with confidence.  
>   
> What I enjoy most is spotting problems that several teams are solving on their own, and turning them into platform capabilities that speed everyone up while making systems more reliable and consistent. That's exactly where Rivian Assistant is now: it's live on R1, it's on every R2, and it has to be right every time, in a moving car. That's the problem I want to own next.

Likely follow-up

*What does your day look like today?*

> About half my time is hands-on: architecture, code and reviews on the agent runtime and the evaluation platform. The other half is leadership: design reviews, setting evaluation standards with agent teams, unblocking engineers, planning with product, and helping new teams adopt the shared tooling.

#### 02. Why Rivian?

> Three reasons. First, the moment. R2 became Rivian's best seller in its first full quarter and RJ has called 2027 an inflection year, so the software the team builds now reaches far more drivers very quickly. Second, the problem. Rivian Assistant isn't voice commands; it's a real agent that talks to every vehicle system, keeps context, does multi-step tasks and calls apps like Google Calendar through an in-house agentic framework. On R2 it can even run offline. Getting tool selection, latency and safety right inside a car is the hardest version of what I've been doing at Expedia, and I find that exciting. Third, the way Rivian builds. It owns the stack, from its own autonomy chip to Rivian Unified Intelligence, and Volkswagen and Uber are betting on that architecture. I want to build AI where the engineering decisions matter end to end, for a company whose mission I believe in.

##### 03. Why are you leaving Expedia, and why now?

> I've had a great run at Expedia. What I set out to build, the agent runtime patterns and the shared evaluation platform, is in production, documented, and owned by the teams that use it, so the platform doesn't depend on me anymore. That's the right moment to move. What I want next is a place where AI is part of a physical product, where quality, latency and safety really matter, and where I can own a meaningful piece of the system. Rivian is one of very few places doing that at real scale.

###### 04. What are you looking for in your next role and your next manager?

> In the role: ownership of a product-critical AI problem, scope across teams, and a clear line from engineering decisions to what the driver experiences. In a manager: someone who sets a clear goal and gives real ownership, expects me to bring problems with a recommendation, and is direct when something isn't working. I like one-on-ones that are about decisions and risks rather than status, because status should already be visible in our dashboards. And I appreciate a manager who pushes me on growing other leaders.

## Technical depth for Rivian

The hiring manager will go one or two levels deep to check you're real. Describe components, failure modes, and how you'd know.

### 05. Walk me through the architecture of your trip-planning agents

> At the top there's a supervisor agent that understands the traveler's goal and routes work to specialist agents: discovery, lodging, flights and customer service. We built it on LangGraph with explicit state per conversation, so every step is inspectable and resumable. Specialists call tools through typed interfaces: search, availability, pricing and booking. A key choice was to pass references instead of large payloads between agents: a specialist returns an ID and a short summary, and the next agent fetches what it needs. That cut tokens, removed a class of stale-data bugs and reduced how much personal data moved around. Memory is split: short-term for the conversation, long-term for preferences, loaded at conversation start with a periodic refresh. Around all of that is the reliability layer: one correlation ID across every step, guardrails before actions, and the evaluation platform replaying real conversations before every release. The same shape maps well to Rivian Assistant: a planner, vehicle and app capabilities as typed tools, and a policy layer that knows whether the car is parked or moving.

Likely follow-up

*What was the hardest bug?*

> A stale hotel context. When a traveler changed destinations mid-conversation, one specialist kept reasoning over the previous city's hotels. I traced it to state that wasn't invalidated on an intent change, fixed the transition, and added replay tests with mid-conversation changes, because that class of bug only shows up across turns. In a car the same bug would be the assistant acting on an old destination after the driver changed plans.

#### 06. How would you design or evolve Rivian Assistant's agentic framework?

> I'd design it around one principle: the model proposes, the vehicle decides. Every capability, whether it's climate, drive modes, cameras, navigation or a third-party app like Calendar, is a typed tool with a schema, an owner team, and a policy: is it allowed while driving, does it need confirmation, is it reversible. A router validates every call against that policy and the live vehicle state before anything runs. Then three things make it scale. First, a capability registry so vehicle and app teams can ship new tools independently, each with its own contract tests and evaluations, without touching the core agent. Second, hybrid routing: on-device models for vehicle control and anything that must work offline or within tight latency, and frontier models in the cloud for open-ended questions and multi-step planning, with the same tool contracts on both paths. Third, tracing and evaluation built in from day one, so every request, tool call and decision can be replayed. I'd be careful not to arrive with a redesign, though. The first thing I'd do is learn how the current framework works and where it actually fails.

##### 07. How would you evaluate an in-car assistant before an over-the-air release?

> I'd split it into what's objective and what needs judgment. The objective part is large: did it pick the right vehicle function with the right arguments, did it ask for confirmation when it should, did it refuse unsafe actions while driving, did it keep context across turns, and did it respond within the latency budget. Those are deterministic checks on a golden set of multi-turn conversations, including noisy speech transcripts and people changing their minds. The judgment part, like whether an answer was helpful or a recommendation was good, uses model-based judges calibrated against human labels. Then I'd make it release-gating: every model, prompt or tool change replays the golden set, and regressions block the OTA. After release I'd do a staged rollout, starting with the employee fleet, with online scoring on sampled traces and implicit signals like the driver repeating a request or undoing an action. That's what I built at Expedia, and the car raises the bar on the safety checks.

###### 08. How do you make agents safe and reliable in a vehicle?

> In layers, because no single guardrail is enough. Before release: evaluation gates, multi-turn replay, and red-teaming for prompt injection, for example through a calendar invite or a message the assistant reads aloud. At run time: typed tool contracts with validation, vehicle-state policies, confirmation for high-impact actions, least-privilege scopes for third-party apps, and treating everything that comes back from tools or the web as data, never as instructions. Also timeouts, retry budgets, idempotent actions and a graceful fallback, because the driver should never be left waiting. After release: tracing on every step, quality alerts rather than only error alerts, and a fast rollback through feature flags. And a clear boundary: the assistant never touches safety-critical driving functions, which stay with the autonomy and vehicle control systems and their functional-safety process.

###### 09. How do you manage latency and cost for LLM features?

> I track two latency numbers: time to first response and time to a completed action, and one cost number: cost per successful task, because a cheap call that fails is expensive. Then the levers: route by difficulty so simple commands never reach a large model, handle common vehicle commands on-device, trim context by passing references and caching stable prompt prefixes, run independent tool calls in parallel, and stream as soon as something is validated. For voice in a car, latency is the experience: if 'set the cabin to 70' takes three seconds, people stop using it. One concrete example: a payload projection I wrote cut about two-thirds of the tokens on a large flight-offer response. The first version changed the meaning of one field and a reviewer caught it, so now anything that reshapes model input has golden tests.

###### 10. How do multi-agent systems fail, and how do you debug them?

> They fail in the seams: a handoff that loses context, state that isn't invalidated when the user changes their mind, an agent that loops between tools, a tool result that silently truncates, or a judge that rewards the wrong thing. To debug them you need the whole conversation, not one call. At Expedia I built a conversation debugger that shows every agent decision, prompt, tool call, state change and timing, joined by one correlation ID. That cut our time to detect and resolve issues by about seventy percent. Then every bug becomes a replayable test, so over time the suite is the team's memory of everything that ever went wrong.

###### 11. Build or buy: models and agent frameworks?

> I ask three questions: is it core to our differentiation, can we swap it later, and what's the total cost including the people who maintain it. For models, Rivian already does the right thing: in-house edge models plus frontier models where they're stronger. I'd keep that model-agnostic behind a gateway with one interface, routing, quotas and evaluation, because model quality and pricing change every quarter. For frameworks, use open ones where they're good enough but own the contracts: tool schemas, the state model, the trace format and evaluation hooks. At Expedia we built on LangGraph but kept our handoff and memory contracts our own, which let us change patterns without rewriting agents.

## Leadership and people

Every answer should show how you grow people and raise the bar, not only what you built.

### 12. How would you describe your leadership style?

> High clarity, high ownership, and evidence over opinion. Clarity: the team always knows the goal, the constraints and how we'll know we've succeeded, usually in a one-page decision note, so people can make good calls without me. Ownership: I give engineers real problems, not tasks. I pair closely at the start, then step back to reviewer, then step out. My test is whether the work keeps moving when I'm on vacation. Evidence: we settle disagreements with data, an evaluation run or a prototype, not seniority. That matters even more in AI, where intuition about model behavior is often wrong. And I stay close to the technical work, because in agentic AI the important decisions hide in the details.

#### 13. Tell me about a team you built or grew STAR

> **Situation:** When we started the shared evaluation platform it was me and two engineers, and more than ten agent teams were each building their own evaluation scripts with different definitions of quality.
>
> **Task:** Turn that into a small, strong team other teams trusted, and a platform that didn't depend on me.
>
> **Action:** I grew the core group to six engineers over about a year, plus two embedded contributors from agent teams. I hired for judgment over framework familiarity: in interviews I asked people to critique an evaluation, not just write code. Each engineer owned a clear area: runners and replay, judges and calibration, CI gates, and tracing. We set a few norms: every decision gets a short written note, every metric has an owner, and a 'could not score' result is never silently treated as a pass.
>
> **Result:** More than ten agents use the platform, two engineers now lead their own areas and run design reviews without me, and another team got its whole evaluation suite running from our documentation without our help.
>
> **Learning:** A team scales when the reasoning is written down, not when the lead works harder.

##### 14. How do you mentor and grow engineers? STAR

> **Hiring manager version:** widen the answer from one engineer to the whole organization: individual development, team enablement and organizational engineering excellence. Use the consolidated answer in [Mentorship and Team Performance](../../General%20Preparation/Mentorship%20and%20Team%20Performance.md#recommended-consolidated-answer), then tell this story as the individual-level example.

> **Situation:** On the evaluation platform I'd become the bottleneck. A mid-level engineer on the itinerary agent team was using the toolkit and clearly wanted to go deeper.
>
> **Task:** Turn them from a consumer of the platform into an owner of part of it.
>
> **Action:** We paired on their first evaluator. In code review I focused on the why, not the what, for example why a metric's identity is separate from its threshold. I walked them through our decision log, including options we rejected. Once they were comfortable, I handed them the release process with me as reviewer, not author.
>
> **Result:** Within about three months they ran versioned releases, wrote migration notes for adopting teams and ran a judge calibration review on their own. They were promoted to senior the following cycle.
>
> **Learning:** Mentoring works when you hand over the reasoning, not just the code.

###### 15. How do you handle an underperformer? STAR

> My first assumption is that something is in the way, and it's my job to find out quickly, because waiting is unfair to the person and the team.
>
> **Situation:** An engineer on our evaluation integrations kept missing milestones, which was blocking the rollout to two agent teams.
>
> **Task:** Get the work back on track without damaging trust, and be honest if it didn't improve.
>
> **Action:** I asked privately what was getting in the way before I talked about dates. Two things came out: vague expectations and a heavy on-call load. I made expectations concrete with smaller pieces and clear acceptance checks, paired on the hardest part, worked with their manager to rebalance on-call, and said plainly what 'on track' would look like in four weeks.
>
> **Result:** Their next milestones landed on time, and they delivered the following two without help.
>
> **Learning:** Start with clarity and support, and be explicit about the bar. If it hadn't improved, I'd have moved to a written plan with the manager and HR.

###### 16. Tell me about giving someone difficult feedback STAR

> **Situation:** A strong senior engineer was dominating design reviews. Two junior engineers told me privately they'd stopped raising concerns.
>
> **Task:** Change the behavior without losing the engineer's energy.
>
> **Action:** I gave the feedback within a day, one-to-one, with a specific example: in the last review two concerns were dismissed before they were explained, and one turned out to be a real bug. I described the impact, not their intent, and asked how they saw it. We agreed they'd ask questions first and give their view last, and I asked them to co-run the next review with a junior engineer.
>
> **Result:** Within a few weeks reviews were more balanced, the junior engineers were raising issues again, and the senior engineer later said co-running the review was the most useful thing I'd asked of them that year.
>
> **Learning:** Feedback lands when it's fast, specific and about impact, and comes with a way to grow.

###### 17. How do you handle conflict between teams? STAR

> **Situation:** A senior engineer on a partner team pushed back on every change to a shared tracing schema our evaluation platform needed. Meetings were getting tense.
>
> **Task:** Ship the schema change without breaking the partner team or the relationship.
>
> **Action:** I set up a one-to-one and asked what they were actually worried about. Their team had been burned by a schema change that broke their dashboards without warning. So the real problem was trust, not the design. I proposed a compatibility window where old and new fields both work for one release, and a contract test their team owned in our CI, so a breaking change would fail our build, not their weekend.
>
> **Result:** The change shipped a week later with no breakage, and they became one of the strongest reviewers of our schema changes.
>
> **Learning:** Hard pushback usually has a reasonable concern behind it. Finding it is faster than winning the argument.

###### 18. Do you want to manage people, or stay technical?

> Honestly, I want both, and this kind of role needs both. I've led through a mix of direct leadership and influence: I've run a core platform team, set direction across several agent teams, hired, mentored and handled the hard conversations. What I won't do is lose touch with the technical decisions, because in agentic AI the most important calls are technical calls with product consequences. If this is a people-management role, I'm ready to own the team's outcomes, growth and health, and I'd still spend time in design reviews. If it's a senior technical leadership role, I'd still invest heavily in growing people. How do you see the balance for this position?

###### 19. How do you hire? What's your bar?

> I look for judgment, ownership and learning speed. Tools change every few months in AI, so I care less about a specific framework and more about whether someone can reason about failure modes. I make the interview look like the job: for senior engineers, I give them a real but anonymized agent trace that went wrong and ask them to diagnose it and propose how they'd catch it next time. I keep the bar consistent with a written rubric and debriefs where people write feedback before hearing others, and I'd rather leave a role open than hire someone who's only fine. Over the last couple of years I've interviewed more than forty senior and principal candidates, and the biggest lesson is that a bad hire costs far more than a slow one.

## Execution, prioritization and working at Rivian

Rivian is scaling R2 while working toward profitability. Show that you ship, cut scope well and spend carefully.

### 20. Tell me about your most impactful project STAR

> **Situation:** Expedia was launching AI agents, but every team measured quality differently, releases were decided by a few people reading transcripts, and regressions had reached customers.
>
> **Task:** Make agent quality measurable and release-gating across the company.
>
> **Action:** I architected the shared evaluation platform: deterministic and model-based judges, judge calibration against human labels, multi-turn replay of real conversations, evaluation of production traces, and CI quality gates. I designed it as an SDK teams own, with shared contracts for metrics and traces, rather than a central service that would become a bottleneck.
>
> **Result:** More than ten agents use it, with over a hundred metrics covering quality, safety and reliability. Release decisions moved from opinion to evidence.
>
> **Learning:** In AI, the evaluation system is the product's steering wheel. Build it early.

Likely follow-up

*What was your part versus the team's?*

> I owned the architecture and core contracts, wrote the first runner, the replay engine and the CI gate, and led design reviews and the adoption plan. The team built out the evaluator library, calibration tooling and dashboards.

#### 21. Tell me about a time you failed STAR

> **Situation:** I chose Kubernetes jobs and Spark for our first evaluation platform because it was the familiar pattern at Expedia for heavy processing.
>
> **Task:** The platform had to work for many agent teams iterating quickly.
>
> **Action:** It worked for the first adopter, but I underestimated the setup friction: engineers were waiting on cluster jobs to test a prompt change. I owned that, revisited requirements with the adopting teams, and redesigned it as a Python-native SDK teams run in their own repositories, with heavy infrastructure only where truly needed.
>
> **Result:** Onboarding became self-service and the platform grew to more than ten agents.
>
> **Learning:** Validate familiar infrastructure against the adopter's actual experience, and treat the first architecture as a decision to revisit.

##### 22. Tell me about a decision with incomplete information STAR

> **Situation:** Midway through building our evaluation SDK, Expedia switched its default AI observability platform from Langfuse to LangSmith while teams were onboarding.
>
> **Task:** Keep teams moving without betting everything on a platform we didn't fully understand yet.
>
> **Action:** I made a reversible decision: tracing and feedback went behind a small adapter interface, I shipped the path we knew and built the new one behind a flag, and I added reconciliation counts on every write.
>
> **Result:** The migration happened without stopping any team, and the reconciliation caught about half of one window's feedback writes going missing after cutover. We fixed it with deterministic IDs and backfilled before anyone decided anything on bad data.
>
> **Learning:** Make the decision cheap to reverse and loud when it's wrong.

###### 23. How do you prioritize when everything is important? STAR

> I start from the outcome we committed to and sort work into three buckets: things that are irreversible or risky if we get them wrong, which come first; things that move the main metric; and everything else, which waits or gets cut.
>
> **Situation:** I had platform adoption work, a data-integrity incident with lost feedback writes, and new feature requests at once.
>
> **Task:** Decide the order and keep stakeholders with me.
>
> **Action:** Data integrity came first, because every evaluation decision depended on those scores. Adoption came second, since it was our quarterly goal. I told requesting teams plainly, in writing, that features would move two sprints, and why.
>
> **Result:** We fixed and backfilled within the week, hit the adoption goal, and most feature requests turned out to be solvable with configuration we already had.
>
> **Learning:** Say no early and in writing. People handle a clear no better than a vague yes.

###### 24. How do you balance new features with reliability and tech debt? STAR

> **Situation:** My manager wanted the whole next quarter on new agent features. I believed observability was the bigger risk: roughly a third of our incidents were reported by customer support before our own alerts fired.
>
> **Task:** Get reliability work funded without stalling the launch.
>
> **Action:** I brought the incident data and an estimate that about a fifth of sprint capacity was going to firefighting, and proposed a small, reversible bet: two engineers, including me, for six weeks on shared instrumentation and dashboards, with a checkpoint at week three.
>
> **Result:** Detection and resolution time dropped by about seventy percent, the launch hit its date with one lower-priority feature moved a sprint, and the dashboards caught a latency regression in the first week after launch.
>
> **Learning:** Frame reliability in business terms, bring data, and offer a bet with a checkpoint.

###### 25. How do you partner with product, design and hardware teams?

> I treat product and engineering as co-owners of the outcome: product owns the why and the what, engineering owns the how and the cost, and we both own whether the customer got value. I get involved before the roadmap is fixed, because in AI the feasibility, latency and cost change what's worth building. I translate options into customer terms: not 'we need a second model call', but 'this adds a second of delay and catches most wrong actions'. And I push to agree on a quality bar up front, with an evaluation set product helped write. At Rivian I'd add the vehicle teams: the assistant depends on their signals and APIs, so I'd treat them as platform partners with clear contracts and shared tests, the same way I worked with the teams adopting my platforms at Expedia.

###### 26. Rivian is scaling fast while managing costs. How do you work in that environment?

> I'm comfortable with it, and I think it's healthy. I start with the smallest version that proves the value, measure it, and scale what works. I look hard at cost per successful task for AI features, because model spend can grow quietly. And I avoid building platforms before there are at least two real users for them. At Expedia the evaluation SDK replaced heavier cluster infrastructure and made onboarding self-service, which was both cheaper and faster. Doing more with a focused team is how I like to work.

###### 27. You don't have automotive experience. Why would you succeed here?

> That's fair, I haven't shipped car software. But the hard parts of Rivian Assistant are ones I know well: an agent that picks the right tool, keeps context, respects permissions, and is measurably reliable. The vehicle-specific parts, like functional safety, embedded constraints and on-device models, I'd learn from the experts on the team, and I've changed domains before, from enterprise integration at Oracle to consumer travel at Expedia. I'd start by listening, riding along with the test fleet if that's possible, and shipping something small.

###### 28. What would you do in your first 90 days?

> In the first thirty days I'd listen and learn: one-to-ones with every engineer, time with product, the vehicle software teams and the data team, and a read of recent incident reviews and evaluation results. I want to know what drivers struggle with, where the assistant fails today, and how the team knows. I'd also ship something small myself to learn the codebase and the OTA release path. In days thirty to sixty, I'd agree a short list of priorities with you, written down with metrics, usually a quality bar everyone trusts, the top latency or reliability issue, and one gap in the team. In days sixty to ninety, I'd deliver a visible improvement against one of those metrics and put the operating rhythm in place: design reviews, release gates and dashboards. What I wouldn't do is arrive with a rewrite.

## Closing questions

Short, honest and forward-looking. Practise the last one as your closing statement.

### 29. What are your strengths and your biggest weakness?

> My biggest strength is turning an ambiguous, cross-team AI problem into a system other teams rely on, with the reasoning written down so it scales beyond me. My weakness has been an instinct to build the reference implementation myself. It's fast in the moment but can make me a bottleneck. During the evaluation rollout I reviewed every team's integration personally, and within weeks teams were waiting on me. I wrote the checklist down, turned the common issues into automated contract tests and shared reviews with an engineer I was mentoring. Now I review only the unusual cases, and more of my impact comes through other people.

#### 30. Why should we hire you?

> Because I've done the hard middle part of this journey. Plenty of people can build an agent demo, and plenty can run a large team. I've done the part in between: taking agents into production, building the evaluation and observability that tell you whether they actually work, and turning that into platforms many teams adopted without me in the loop. I also bring a long enterprise platform background from Oracle Digital Assistant. Rivian Assistant needs exactly that: shipping new capabilities fast, while every release stays trustworthy in a car.

##### 31. Where do you see yourself in three to five years?

> I'd like to be the person Rivian trusts for how AI in the vehicle gets built well: reliable, measurable and safe. Concretely, I'd want my team to own a part of the assistant platform that many teams build on, to have grown several engineers into leaders, and for our evaluation practices to be the standard other teams copy, maybe even across the Volkswagen joint venture.

###### 32. Closing statement (when they ask if there's anything else)

> Thank you, this was a great conversation. What I heard today makes me more excited: Rivian Assistant is at the point where it has to go from impressive to dependable for every driver, and that's exactly the work I've been doing. I'd love to bring that here. Is there anything in my background you'd like me to clarify before we wrap up?

## Questions to ask

Pick three or four. Ask the first one in any case.

### The role

1.  What's the most important problem this person should solve in the first year, and how will you measure it?
2.  Is this role people management, technical leadership, or both, and how big is the team?
3.  What does the team own today: the assistant's agentic framework, models, evaluation, third-party integrations, or more?

### The product and technology

4.  Where does Rivian Assistant struggle most today: tool accuracy, latency, offline behavior, or something else?
5.  How do you evaluate assistant quality before an OTA release today, and what would you like to be better?
6.  How is work split between on-device models on R2 and cloud models, and between in-house and frontier models?
7.  How does the team work with the Volkswagen joint venture? Will the assistant framework be shared with VW brands?

### The team and you

8.  What do the strongest people on your team have in common?
9.  How would you describe your management style, and what do you expect from someone at this level?
10. What are the next steps and the timeline?

## Night-before checklist

- Read "Tell me about yourself", "Why Rivian" and the closing statement aloud twice.
- Pick your three main stories: evaluation platform, failure (Kubernetes to SDK), and conflict (tracing schema).
- Look up the hiring manager on LinkedIn; note one thing to mention.
- Check Rivian's newsroom for anything new this week.
- Have a glass of water and the questions to ask open in another window.

## Sources

- [RivianTrackr: Q3 2026 earnings](https://riviantrackr.com/news/rivian-q3-2026-earnings/)
- [CNBC: RJ Scaringe on 2027 (Nov 10, 2026)](https://www.cnbc.com/2026/11/10/rivian-r2-autonomy-2027-rj-scaringe.html)
- [Rivian: Autonomy & AI Day](https://rivian.com/stories/rivian-autonomy-ai-day)
- [InsideEVs: Rivian Assistant rollout](https://insideevs.com/news/795539/rivian-assistant-launch-r1-r2-2026/)
- [TechCrunch: Uber and Rivian](https://techcrunch.com/2026/03/19/uber-taps-rivian-to-build-robotaxis-in-deal-worth-up-to-1-25b/)
- [Interview Query: Rivian interview reports](https://www.interviewquery.com/guides/rivian-software-engineer)
- Your stories: General Preparation/Behavioral Questions and Companies/Adobe/Adobe Hiring Manager Interview Preparation.
