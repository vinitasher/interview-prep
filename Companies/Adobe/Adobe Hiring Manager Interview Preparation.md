# Adobe Hiring Manager Interview Preparation

Vinit Asher · Prepared November 6, 2026 · 37 read-aloud answers, Adobe context, and questions to ask

[Interview brief](#brief) [Adobe in two minutes](#adobe) [Fit and gaps](#fit) [Story map](#stories) [Agent design to remember](#model) [Opening and motivation](#open)[Leadership and people](#lead)[Execution, strategy and product partnership](#exec)[Technical depth: agentic AI at Adobe](#tech)[Closing questions](#close) [Questions to ask](#ask) [Night-before checklist](#checklist) [Details filled in](#filled) [Sources](#sources)

## Interview brief

**Assumed role:** an engineering leadership role (Principal, Senior Manager or Director level) on one of Adobe's agentic AI products: Firefly AI Assistant across Creative Cloud, the CX Enterprise agents in the experience cloud, or Acrobat's AI Assistant. The answers are written to work for a people-leadership role and a senior technical-leadership role.

**What a hiring manager or director at Adobe is probably testing:** can you lead people and raise the bar, can you set technical direction for agents in production, do you partner well with product and research, can you connect engineering to business outcomes, and why Adobe, why now.

**Format reports:** Adobe's director and engineering-manager loops usually have separate conversations on technical vision, people leadership, product and business alignment, and an executive review. Some candidates report a short coding problem even in hiring-manager rounds, so skim the top five in the [Adobe Coding Interview Prep](Adobe%20Coding%20Interview%20Preparation.md) (LRU cache, merge intervals, search a 2D matrix, reverse nodes in k-group, sliding window).

**Still needed:** the job description, the interviewer's name and title, and the date. Once you send them, the role-specific answers (Why Adobe, 90 days, the design questions) can be tuned to the exact team.

Highlighted words are the ones to land in your reply. Suggested pacing for 45–60 minutes: 2 minutes intro, 25–30 on leadership and projects, 10 on technical depth, 8–10 on your questions.

## Adobe in two minutes

|                            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Scale and results          | Fiscal Q3 2026 (reported September 10): revenue \$6.76B, up 13%; total ending ARR \$27.5B; **AI-first ARR above \$650M, up more than 150%**; more than **1 billion monthly active users**; creative freemium MAU above 100 million, up more than 70%. FY26 revenue guidance \$26.58–26.63B.                                                                                                                                                                                                                                                                                                           |
| Leadership                 | **Anil Chakravarthy becomes CEO on December 1, 2026**; Shantanu Narayen moves to executive chair. Anil's line on the call: Adobe is positioned to be "the global leader in agentic software for creativity, productivity and customer experience."                                                                                                                                                                                                                                                                                                                                                    |
| Creative agents            | **Firefly AI Assistant** (announced April 15, public beta April 27, 2026; grew out of Project Moonlight). You describe an outcome and it carries out multi-step work across Firefly, Photoshop, Premiere, Illustrator, Lightroom and Express. Creative Skills are reusable one-prompt workflows; context follows you between apps; outputs stay in native, editable formats; review through Frame.io. June 2026: public beta inside Photoshop, Premiere, Illustrator, InDesign and Frame.io; private beta in After Effects; Adobe says it is extending access to third-party models including Claude. |
| Customer experience agents | **Adobe CX Enterprise** (Summit 2026): an agentic system across AEM, the customer experience platform and GenStudio, with a persistent **CX co-worker** that orchestrates other agents. Named agents include Experience Modernization, Experience Production, Audience and Data Insights. Adobe Marketing Agent now works inside Microsoft 365 Copilot, ChatGPT Enterprise, Claude, Gemini Enterprise and Amazon Q. Open ecosystem through **MCP and Skills**; zero-copy data with Snowflake, BigQuery and Databricks.                                                                                |
| Brand and content          | GenStudio content supply chain, Brand Intelligence (learns brand guidelines; "Simulate" skill), Firefly Custom Models and **Firefly Foundry** (custom models, for example for Disney Imagineering), Brand Visibility built on the acquired **Semrush** business to track brands in AI answers.                                                                                                                                                                                                                                                                                                        |
| Coming up                  | **Adobe MAX, Miami Beach, around November 10–12, 2026.** Management said MAX will show more agentic features. Check the keynote news before your interview if it falls after.                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Values                     | **Create the future. Own the outcome. Raise the bar. Be genuine.** Adobe replaced annual reviews with **Check-in**: ongoing expectations, feedback and growth conversations. Use the phrases naturally, once or twice.                                                                                                                                                                                                                                                                                                                                                                                |
| Model posture              | Firefly models are positioned as commercially safe (trained on licensed content); Content Credentials mark AI-generated content. Adobe now mixes its own models with partner models (OpenAI, Google, Anthropic and others).                                                                                                                                                                                                                                                                                                                                                                           |

Figures are Adobe's own reported numbers or press coverage of them; attribute them ("you reported…").

## Fit and gaps

| What they'll want                   | Your position                                                                                             | How to play it                                                             |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| Agents in production at scale       | Strong. Multi-agent trip planning on LangGraph, A2A handoffs, streaming, memory.                          | Lead with it (Q25). Tie to Firefly AI Assistant's cross-app orchestration. |
| Quality, evaluation, responsible AI | Differentiator. Evaluation platform used by 10+ agents, 100+ metrics, CI gates.                           | Your strongest card for a creative agent where quality is subjective.      |
| People leadership                   | Partial. Principal title; led a core platform team, hiring loops and mentoring, mostly through influence. | Say it plainly and confidently (Q13). Use real people stories, not theory. |
| Platforms other teams adopt         | Strong. Micro-frontend platform (50+ teams), Conversation Studio, Configuration Service.                  | Maps onto Creative Skills and app teams shipping skills independently.     |
| Creative or marketing domain        | No direct experience.                                                                                     | Don't bluff. Show how you'd learn: users, failure modes, telemetry first.  |
| Enterprise platform credibility     | Strong. Oracle Digital Assistant architect (100M+ ARR), MBaaS.                                            | Use it for CX Enterprise or Acrobat enterprise roles.                      |
| Business impact                     | Résumé: \$50M+ revenue, \$15M cost reduction, +10 CSAT across the agent portfolio; \$30M WhatsApp.        | Say these are portfolio results and name your part (Q22 follow-up).        |

## Story map

| Story                                                            | Use it for                                                                 |
|------------------------------------------------------------------|----------------------------------------------------------------------------|
| Evaluation platform: Kubernetes and Spark to a Python-native SDK | Failure, changing your mind, building a platform people adopt, team growth |
| Lost feedback writes after the Langfuse to LangSmith switch      | Decision with incomplete information, data integrity, prioritization       |
| Observability over features with your manager                    | Tech debt vs features, disagreeing with your manager, business framing     |
| Tracing schema conflict and contract test                        | Conflict, influence without authority, cross-team trust                    |
| Mentee who took over SDK releases                                | Mentoring, delegation, growing leaders                                     |
| Senior engineer dominating design reviews                        | Difficult feedback, inclusive culture                                      |
| Partner engineer missing milestones                              | Underperformance, support then clarity                                     |
| Gateway scheduler pushback                                       | Saying no, measure before you build                                        |
| Stale hotel context, payload projection                          | Technical depth, debugging, testing model inputs                           |
| Personalization load-at-start decision                           | Product partnership, customer scenario over opinion                        |

## Agent design to remember

If they ask any "how would you build it" question for Adobe, use this shape:

User goal**→**Orchestrator plans**→**App skills as typed tools (MCP)**→**Native editable document refs**→**Checkpoint, undo, human approval**→**Content Credentials + trace

Then add the three things that make it real: evaluation that gates releases (objective checks plus calibrated human taste plus keep, undo and edit signals), shared session state that follows the user between apps, and cost per successful task on the same dashboard as quality.

## Opening and motivation

The first ten minutes decide the frame. Keep each answer under ninety seconds and end on Adobe, not on Expedia.

### 01 Tell me about yourself

Most recently, I was a Principal Software Engineer at Expedia, where I led architecture and development across our agentic AI and engineering platforms.

My role spanned setting technical strategy, designing scalable distributed systems, staying hands-on in the code, and driving alignment across multiple engineering and product teams.

One of my major initiatives was building a suite of AI agents across Expedia, Hotels.com and Vrbo, covering trip planning, search and customer service. Together, those agents contributed over 50 million dollars in top-line impact and 15 million dollars in cost savings.

Beyond customer-facing products, a big part of my role was building reusable foundations. For example, I led the AI evaluation platform that's now used by more than 10 engineering teams to test and ship agents with confidence.

What I enjoy most is spotting problems that several teams are solving on their own, and turning them into platform capabilities that speed everyone up while making systems more reliable and consistent. That's exactly the shift Adobe is in right now, with Firefly AI Assistant and the CX Enterprise agents moving from impressive launches to systems that millions of people rely on every day. That's the problem I want to own next.

Likely follow-up: What does your day look like today?

About half my time is hands-on: architecture, code and reviews on the agent runtime and the evaluation platform. The other half is leadership work: design reviews, setting evaluation standards with agent teams, unblocking engineers, planning with product, and helping new teams adopt the shared tooling.

#### 02 Why Adobe?

Three reasons.

The first is the problem. Adobe is turning professional tools that people have trusted for decades into an agentic system. Firefly AI Assistant takes a goal in plain language and carries it out across Photoshop, Premiere, Illustrator and Express, and the CX Enterprise co-worker does the same for marketers across Experience Platform, GenStudio and AEM. That's multi-agent orchestration with real tools, real files and real users, and the hard part isn't the demo. It's making it reliable, editable and trustworthy at Adobe's scale of more than a billion monthly users.

The second is Adobe's position. Most companies building agents have a model and are looking for workflows. Adobe has the workflows, the native file formats, the professional user base and commercially safe models, and it's opening up to third-party models and protocols like MCP. That's the strongest place to build agents from.

The third is fit. I've spent the last few years building exactly the layers this needs: orchestration, evaluation that gates releases, memory, and guardrails on actions. I'd bring that on day one, and I'd learn Adobe's creative and enterprise failure modes quickly, because that's always where I start.

Likely follow-up: What do you know about our recent results?

Adobe's AI-first ARR grew more than 150 percent year over year last quarter, to above six hundred and fifty million dollars, and the platform passed a billion monthly active users, with creative freemium users above a hundred million. Anil Chakravarthy takes over as CEO on December first, and the message from the earnings call was that Adobe wants to be the leader in agentic software for creativity, productivity and customer experience. MAX in Miami Beach next week will probably show the next step. For an engineering leader, that says the agents are now a growth engine, not an experiment, which raises the bar on reliability and cost.

##### 03 Why are you leaving Expedia, and why now?

I've had a great run at Expedia. What I set out to build, the agent runtime patterns and the shared evaluation platform, is in production, documented, and owned by the teams that use it. That's the right moment to move, because the platform no longer depends on me.

What I want next is a place where the AI system is the product, where the scale and the stakes are bigger, and where I can lead a larger group of engineers toward one ambitious outcome. Adobe is at exactly that point, with agents moving into the core of Creative Cloud, Acrobat and the experience cloud. So it isn't about leaving something. It's about taking what I've learned to where it will have the most impact.

###### 04 What are you looking for in your next role, and in your next manager?

In the role, I'm looking for ownership of a product-critical AI problem, scope across teams, and a clear line from engineering decisions to a customer or business outcome.

In a manager, I do best with someone who gives me a clear goal and real ownership, expects me to bring problems with a recommendation, and is direct when something isn't working. I like a regular one-on-one that's about decisions and risks rather than status, because the status should already be visible in our dashboards and docs. And I appreciate a manager who pushes me on growing other leaders, because that's where I want to keep getting better.

###### 05 Why should we hire you over other candidates?

Because I've already done the hard middle part of this journey. Plenty of people can build an agent demo, and plenty of people can run a large engineering team. I've done the part in between: taking agents into production, building the evaluation and observability that tell you whether they actually work, and turning that into shared platforms that more than ten agent teams and more than fifty product teams adopted without me in the loop.

I also bring a long platform background from Oracle, where I was architect on a digital assistant platform with more than a hundred million dollars in ARR. So I understand both sides Adobe has to balance: shipping new AI experiences fast, and keeping an enterprise-grade platform trustworthy.

## Leadership and people

Directors spend the most time here. Every answer should show how you grow people and raise the bar, not only what you built.

### 06 How would you describe your leadership style?

I'd describe it as high clarity, high ownership, and evidence over opinion.

Clarity means the team always knows the goal, the constraints and how we'll know we've succeeded. I write that down early, usually as a one-page decision note, so people can make good calls without me.

Ownership means I give engineers real problems, not tasks. I'll pair closely at the start, then step back to reviewer, and then step out. My test of whether I've done it well is whether the work keeps moving when I'm on vacation.

Evidence means we settle disagreements with data, an evaluation run or a prototype, not with seniority. That matters even more in AI, where intuition about model behavior is often wrong.

And I stay close to the technical work, because in agentic AI the important decisions are often hidden in the details, like how memory is scoped or what a judge is actually measuring.

Likely follow-up: How does that change under pressure?

I get more directive on priorities and less directive on how. In an incident or a hard deadline, I'll make the call on what we drop, and say it clearly, but I still let the owners decide how to solve their part.

#### 07 Tell me about a team you built or grew STAR story

Situation When we started the shared evaluation platform, it was me and two engineers, and more than ten agent teams were each building their own evaluation scripts with different definitions of quality.

Task I needed to turn that into a small, strong team that other teams trusted, and into a platform that didn't depend on me.

Action I grew the core group to six engineers over about a year, plus two embedded contributors from agent teams. I hired for judgment over familiarity with a framework: in interviews, I asked people to critique an evaluation, not just write code. I gave each engineer a clear area: runners and replay, judges and calibration, CI gates, and tracing integration. We set a few team norms: every decision gets a short written note, every metric has an owner, and a "could not score" result is never silently treated as a pass.

Result The platform is used by more than ten agents, two of the engineers now lead their own areas and run design reviews without me, and another team got its whole evaluation suite running from our documentation without our help.

Learning The team scales when the reasoning is written down, not when the lead works harder.

##### 08 How do you hire? What's your bar?

I look for three things: judgment, ownership and learning speed. In agentic AI, the tools change every few months, so I care less about whether someone knows a specific framework and more about whether they can reason about failure modes and trade-offs.

I make the interview look like the job. For senior engineers, I give them a real but anonymized agent trace that went wrong and ask them to diagnose it and propose how they'd catch it next time. That shows debugging skill, product thinking and evaluation sense in forty-five minutes.

I keep the bar consistent with a written rubric, calibrated debriefs where people write their feedback before they hear others, and I'm willing to leave a role open rather than hire someone who's only "fine". Over the last couple of years I've interviewed more than forty senior and principal candidates at Expedia, and the biggest lesson is that a bad hire costs far more than a slow hire.

I also hire for the team, not just the role: if the team is all builders, I'll look for someone strong at reliability or evaluation, and I actively look for different backgrounds, because a team that thinks alike misses the same failure modes.

###### 09 How do you mentor and grow engineers? STAR story

> **Hiring manager version:** widen the answer from one engineer to the whole organization: individual development, team enablement and organizational engineering excellence. Use the consolidated answer in [Mentorship and Team Performance](../../General%20Preparation/Mentorship%20and%20Team%20Performance.md#recommended-consolidated-answer), then tell this story as the individual-level example.

Situation On the evaluation platform, I'd become the bottleneck: every release and most design questions came through me. A mid-level engineer on the itinerary agent team was using the toolkit and clearly wanted to go deeper.

Task Turn them from a consumer of the platform into an owner of part of it.

Action We paired on their first evaluator. In code review I focused on the why, not the what: why a "could not score" result has to be explicit, and why a metric's identity is separate from its threshold. I walked them through our decision log, including the options we rejected. Once they were comfortable, I handed them the release process, with me as reviewer, not author.

Result Over about three months, they took over versioned releases, wrote the migration notes for adopting teams and ran a judge calibration review on their own. They were promoted to senior the following cycle.

Learning Mentoring works when you hand over the reasoning, not just the code.

###### 10 How do you handle an underperformer? STAR story

My first assumption is that something is in the way, and my second is that it's my job to find out quickly, because waiting is unfair to both the person and the team.

Situation An engineer working on our evaluation integrations kept missing milestones, and it was blocking the rollout to two agent teams.

Task Get the work back on track without damaging trust, and be honest if it didn't improve.

Action I talked with them privately and asked what was getting in the way before I talked about dates. Two things came out: the expectations were vague, and they were carrying a heavy on-call load. I made the expectations concrete, with smaller pieces and clear acceptance checks, paired on the hardest part, and worked with their manager to rebalance on-call. I also told them plainly what "on track" would look like in four weeks, so there were no surprises.

Result Their next milestones landed on time, and they delivered the following two without help, which told me it was real ownership.

Learning Start with clarity and support, and be explicit about the bar. If it hadn't improved, I'd have moved to a written performance plan with the manager and HR, with specific examples, because being kind also means being clear.

###### 11 Tell me about giving someone difficult feedback STAR story

Situation A strong senior engineer on my team was technically excellent but was dominating design reviews. Two junior engineers told me privately they'd stopped raising concerns.

Task Give feedback that changed the behavior without losing the engineer's energy, which the team needed.

Action I gave the feedback within a day, one-to-one, and used a specific example: in the last review, two concerns were dismissed before they were explained, and one of them turned out to be a real bug later. I described the impact, not their intent. Then I asked how they saw it. They hadn't noticed, and they were a bit defensive at first. We agreed on a concrete change: in reviews they would ask questions first and give their own view last, and I asked them to co-run the next review with one of the junior engineers.

Result Within a few weeks the reviews were noticeably more balanced, the junior engineers were raising issues again, and the senior engineer told me later that co-running the review was the most useful thing I'd asked of them that year.

Learning Feedback lands when it's fast, specific and about impact, and when it comes with a way to grow, not just a correction.

###### 12 How do you handle conflict between engineers or teams? STAR story

Situation A senior engineer on a partner team pushed back hard on every change we proposed to a shared tracing schema. Our evaluation platform needed new fields on the traces, and meetings were getting tense. We were close to escalating it to our managers.

Task Get the schema change done in a way that kept the relationship and didn't break the partner team.

Action Instead of arguing the design again in a group meeting, I set up a one-to-one and asked what they were actually worried about. It turned out their team had been burned by a schema change that broke their dashboards without warning, and they'd spent a weekend fixing it. So the real problem was trust, not the design. I proposed a compatibility window, where old and new fields both work for one release, and a contract test their team owned in our CI, so any change that broke their dashboards would fail our build, not their weekend.

Result The change shipped a week later with no breakage, and they became one of the strongest reviewers of our schema changes.

Learning Hard pushback usually has a reasonable concern behind it. Finding that concern is faster than winning the argument.

###### 13 Do you want to manage people, or stay technical?

Honestly, I want both, and I think this kind of role needs both. Over the last few years I've led through a mix of direct leadership and influence: I've run a core platform team, set direction for engineers across several agent teams, hired, mentored and handled the hard conversations.

What I won't do is lose touch with the technical decisions. In agentic AI, the most important calls, like how an agent's memory is scoped or whether an evaluation actually measures what customers care about, are technical calls with product consequences. A leader who can't engage with them ends up managing by schedule.

So if this role is a people-management role, I'm ready to own the team's outcomes, its growth and its health, and I'd still spend part of my time in design reviews and code. If it's a senior technical leadership role, I'd still invest heavily in growing people. I'd love to hear how you see the balance for this position.

###### 14 How do you build a healthy, high-performing team culture?

I focus on three habits.

First, blameless learning. When something breaks, we write a short review about the system, not the person, and we always end with one change that makes the failure impossible or obvious next time. People raise risks early when they know they won't be punished for them.

Second, visible standards. Code review norms, a definition of done that includes tests, evaluation and dashboards, and decision notes for anything hard to reverse. That raises the bar without me having to police it.

Third, sustainable pace. I watch on-call load, after-hours pages and how often we're in crunch, and I treat those as signals of a planning problem. A team that's always firefighting can't do its best work, and it won't stay.

Adobe's values say it well: own the outcome and raise the bar, but be genuine. I'd want my team to feel all three.

###### 15 How do you lead a team spread across locations and time zones?

Adobe has big engineering centers in the US and in India, so I'd expect that. What's worked for me is to make the written record the source of truth: decisions, designs and status live in documents and dashboards, not in meetings that half the team can't attend.

I give each location real ownership of complete areas rather than splitting one feature across time zones, because handoffs are where things get lost. I rotate meeting times so the same people aren't always on late calls, and I make sure people in every location get visible, high-impact work and credit, because otherwise the most interesting problems drift to whoever is closest to the leader. And I visit in person when I can, because trust builds faster face to face.

## Execution, strategy and product partnership

Expect a product or business leader to probe how you choose, cut and measure. Name the trade-off and the metric every time.

### 16 How do you prioritize when everything is important? STAR story

I start from the outcome we committed to and ask which work moves it and which work protects it. Then I sort into three buckets: things that are irreversible or risky if we get them wrong, which get attention first; things that move the main metric; and everything else, which waits or gets cut.

Situation At one point I had platform adoption work, the lost feedback writes incident and new feature requests all at once.

Action Data integrity came first, because every evaluation decision depended on those scores being right. Adoption came second, because that was our quarterly goal. I told the requesting teams plainly that new features would move by two sprints, and why.

Result We fixed and backfilled the data within the week, hit the adoption goal, and most of the feature requests turned out to be solvable with configuration we already had.

Learning Say no early and in writing. People handle a clear no much better than a vague yes.

#### 17 How do you balance new features with tech debt and reliability? STAR story

I don't treat it as a separate budget fight. I tie reliability work to customer or business risk, the same way features are tied to customer value.

Situation My manager wanted the whole next quarter on new agent features for a launch. I believed our observability was the bigger risk: every service emitted metrics differently, and roughly a third of our incidents in the previous two quarters were reported by customer support before our own alerts fired.

Action I brought the incident data and an estimate that about a fifth of our sprint capacity was going to firefighting, and I proposed a small, reversible bet: two engineers, including me, would spend six weeks on a shared observability context, standard instrumentation and Grafana dashboards, with a checkpoint at week three. Everyone else stayed on features.

Result Incident detection and resolution time dropped by about seventy percent, the launch still hit its date with one lower-priority feature moved by a sprint, and the dashboards caught a latency regression in the first week after launch.

Learning Frame reliability in business terms, bring data, and offer a bet with a checkpoint.

##### 18 How do you partner with product management?

I see product and engineering as co-owners of the outcome. Product owns the why and the what, engineering owns the how and the cost, and we both own whether customers actually got value.

In practice that means three things. I get involved before the roadmap is fixed, because in AI the feasibility, the cost per request and the quality we can reach change what's worth building. I translate technical options into customer terms: not "we need a second model call", but "this makes the answer two seconds slower and catches most of the wrong bookings". And I push to agree on a quality bar up front, with an evaluation set the product manager helped write, so the launch decision isn't a debate about vibes.

At Expedia that's how we handled personalization in the trip planner. Product wanted the freshest preferences on every turn, engineering worried about latency, and we settled it with a customer scenario and data: load at the start of the conversation with a periodic refresh, which met the product need at a fraction of the cost.

###### 19 How do you measure your team's success?

At three levels.

Customer and business outcomes first: for an agent, task success rate, how often users accept or edit what the agent did, retention, conversion or support contacts avoided, depending on the product.

Quality and reliability second: evaluation scores on a calibrated golden set, regression rate per release, latency to first token and to a complete answer, cost per successful task, and incident time to detect and resolve.

Team health third: delivery predictability, on-call load, and whether people are growing and staying.

I'm careful with one trap in AI: offline scores can look great while users struggle. So I always tie the offline evaluation back to production traces and real user behavior, and if the two disagree, I trust production.

###### 20 Tell me about a decision you made with incomplete information STAR story

Situation Midway through building our evaluation SDK, Expedia's ML platform switched its default GenAI observability platform from Langfuse to LangSmith. We had teams onboarding in parallel, and we didn't know yet how complete the new platform's APIs would be.

Task Keep teams moving without betting the SDK on a platform we didn't fully understand.

Action I made a reversible decision: I put tracing and feedback behind a small adapter interface, shipped the Langfuse path we knew, and built the LangSmith path behind a flag. I also added reconciliation counts on every write, so we'd know immediately if scores weren't landing.

Result The migration happened without stopping any team, and that reconciliation is what caught about half of one window's feedback writes going missing right after cutover. We fixed it with deterministic IDs and backfilled before anyone made a decision on bad data.

Learning When information is incomplete, make the decision cheap to reverse and loud when it's wrong.

###### 21 Tell me about a time you failed STAR story

Situation I chose Kubernetes jobs and Spark for our first evaluation platform, because it was the familiar pattern at Expedia for heavy processing.

Task The platform had to work for many agent teams iterating quickly.

Action It worked for the first adopter, but I underestimated the setup friction and how hard local development was once more teams joined. Engineers were waiting on cluster jobs to test a prompt change. I owned that, revisited the requirements with the adopting teams, and redesigned it as a Python-native SDK that teams run in their own repositories, with the heavy infrastructure only where it was truly needed.

Result Onboarding became self-service: another team got its whole evaluation suite running from the documentation without our help, and the platform grew to more than ten agents.

Learning Validate familiar infrastructure against the adopter's actual experience, and treat the first architecture as a decision to revisit, not a monument.

###### 22 Tell me about your most impactful project STAR story

Situation Expedia was launching AI agents for trip planning and lodging recommendations, but every team was measuring quality differently, releases were decided by a few people reading transcripts, and we'd had regressions reach customers.

Task I set out to make agent quality measurable and release-gating across the company.

Action I architected the shared evaluation platform: deterministic and LLM-based judges, judge calibration against human labels, multi-turn replay of real conversations, evaluation of production traces, and automated CI quality gates. I designed it as an SDK teams own, with shared contracts for metrics and traces, rather than a central service that would become a bottleneck.

Result More than ten agents use it, with over a hundred metrics covering quality, safety, provenance and reliability. Release decisions moved from opinion to evidence, and it's one of the reasons our agent work could scale to the business results we've seen, more than fifty million dollars in incremental revenue across the agent portfolio.

Learning In AI, the evaluation system is the product's steering wheel. Build it early.

Likely follow-up: What was your personal contribution versus the team's?

I owned the architecture and the core contracts, I wrote the first runner, the replay engine and the CI gate, and I led the design reviews and the adoption plan. The team built out the evaluator library, the calibration tooling and the dashboards. The revenue number is a portfolio result that many teams contributed to; my part was making it safe to ship and improve the agents quickly.

###### 23 What would you do in your first 90 days?

In the first thirty days, I'd listen and learn. I'd meet every engineer one-to-one, sit with product, research and design, and read the last few incident reviews and evaluation results. I'd want to understand three things: what users actually struggle with, where the agents fail today, and how the team knows. I'd also ship something small myself, to learn the codebase and the release path.

In days thirty to sixty, I'd agree on a short list of priorities with you and the product lead, written down with metrics. Often that's a quality bar and evaluation set everyone trusts, the top reliability or latency issue, and one gap in the team.

In days sixty to ninety, I'd deliver a visible improvement against one of those metrics, put the operating rhythm in place, like design reviews, release gates and dashboards, and have a plan for hiring and growth.

What I wouldn't do is arrive with a reorganization or a rewrite. I'd earn the right to change things by understanding them first.

###### 24 How do you make build-versus-buy decisions, for example on models or agent frameworks?

I ask three questions. Is it core to our differentiation? Can we swap it later if the market moves? And what's the total cost, including operations and the people who must maintain it?

For models, I'd keep the system model-agnostic behind a gateway with a common interface, routing, quotas and evaluation, because model quality and pricing change every quarter. Adobe already does this: Firefly models for commercially safe generation, and partner models like Claude or Gemini where they're stronger. The thing to own is the evaluation, the context and the tools, not necessarily every model.

For agent frameworks, I'd use an open framework where it's good enough, but own the contracts: the tool schemas, the state model, the trace format and the evaluation hooks. At Expedia we built on LangGraph but kept our handoff and memory contracts our own, which let us change patterns without rewriting agents.

## Technical depth: agentic AI at Adobe

A director will go one or two levels deep to check you're real. Draw the picture in words: components, failure modes, how you'd know.

### 25 Walk me through the architecture of your trip-planning agents

At the top there's a supervisor agent that understands the traveler's goal and routes work to specialist agents: discovery, lodging, flights and customer service. We built it on LangGraph, with explicit state for each conversation, so every step is inspectable and resumable.

Specialists call tools through typed interfaces: search, availability, pricing and booking APIs. A key design choice was to pass references instead of large payloads between agents. A specialist returns an ID and a short summary, and the next agent fetches the details it needs. That cut tokens, removed a class of stale-data bugs and reduced how much personal data moved between services.

Memory is split in two: short-term memory for the conversation and long-term memory for preferences, loaded at the start of the conversation with a periodic refresh. Responses stream to the client, and when a request is ambiguous the agent elicits the missing details over several turns instead of guessing.

Around all that is the reliability layer: every node, tool and model call shares a correlation ID, guardrails check actions before they're taken, and the evaluation platform replays real conversations before every release.

Likely follow-up: What was the hardest bug?

A stale hotel context: when a traveler changed destinations mid-conversation, one specialist kept reasoning over the previous city's hotels. I traced it to state that wasn't invalidated on an intent change. We fixed the transition, and I added a regression test that replays conversations with mid-stream changes, because that class of bug only shows up across turns.

#### 26 How would you evaluate a creative agent like Firefly AI Assistant, where 'good' is subjective?

I'd split quality into what's objective and what's taste, and measure each the right way.

The objective part is larger than people think. Did the agent do what was asked: the right crop, the right sizes for each social platform, the brand colors, text that's spelled correctly? Did it keep the file editable, with layers intact, instead of flattening it? Did it stay within safety and IP policy? Those can be checked with deterministic evaluators and vision-model judges calibrated against human labels.

The taste part needs people and signals. I'd use expert raters from Adobe's design community on a calibrated golden set, and then the strongest signals in production: did the user keep the result, undo it, edit it heavily, or regenerate? Those behaviors are the real ground truth for a creative tool.

Then I'd make it release-gating: every model, prompt or tool change replays the golden tasks across apps, and we block on regressions in the objective checks and watch the taste metrics in a controlled rollout. I'd also evaluate the multi-step plan, not just the final image, because a wrong step early in a Photoshop-to-Premiere workflow is expensive for the user to undo.

##### 27 How would you design an agent that works across Photoshop, Premiere, Illustrator and Express?

I'd design it as an orchestrator with app-specific skills, where each app exposes its capabilities as well-typed tools, ideally through a standard like MCP, rather than the agent driving the user interface.

The orchestrator turns the user's goal into a plan, shows that plan when the work is expensive or hard to undo, and then calls skills: crop and extend in Photoshop, reframe in Premiere, resize in Express. Each skill returns a reference to a native, editable document and a short description, not a flattened image, so the next step and the user can keep working with it.

The important design points are: a shared session state that moves with the user between apps, so the conversation follows them into Photoshop; checkpoints after each step so the user can undo or redirect; human-in-the-loop for anything that publishes or spends money or credits; and traceability, so every action carries who asked, which model and which tool did it. Content Credentials should be attached to the output automatically.

For reliability, each skill has its own contract tests and evaluations, and the orchestrator has end-to-end evaluations on real multi-app tasks. That way app teams can ship skills independently without breaking the agent, which is how you scale this across many teams.

###### 28 How do you make agents reliable and safe in production?

I think of it as layers, because no single guardrail is enough.

Before release: evaluation gates on a calibrated golden set, multi-turn replay of real conversations, and red-teaming for prompt injection and unsafe actions.

At run time: typed tool contracts with validation, so the model can't call a tool with nonsense; policy checks before any action that changes data, spends money or publishes; least-privilege access, so an agent only has the scopes its task needs; treating everything from tools and documents as untrusted data, never as instructions; timeouts, retry budgets and idempotent writes; and graceful fallback to a simpler path or a human.

After release: tracing on every step, online evaluation on sampled production traces, alerting on quality and not only on errors, and a fast rollback path through feature flags.

For Adobe specifically, I'd add IP and brand safety checks and Content Credentials on generated content, because trust is part of Adobe's brand promise.

###### 29 How do you manage cost and latency for LLM features at Adobe's scale?

I measure two latency numbers, time to first meaningful token and time to a complete, validated result, and one cost number, cost per successful task, not cost per call, because a cheap call that fails is expensive.

Then I use a standard set of levers. Route by difficulty, so simple steps go to smaller, faster models and only hard reasoning goes to the largest ones. Trim context: pass references, project large payloads and cache stable prompt prefixes. Parallelize independent tool calls and stream as soon as something is validated. Cache repeated work, like embeddings or common retrieval. And protect the platform with quotas, backpressure and shared retry budgets, so retries don't amplify an overload.

One concrete example: a payload projection I wrote cut about two-thirds of the tokens on a large flight-offer response. It also taught me a lesson, because the first version changed the meaning of one field, and a reviewer caught it. Now anything that reshapes model input has golden tests, because it's behavior, not plumbing.

With freemium funnels bringing in a hundred million new creative users, cost per task becomes a product decision, so I'd make it visible on the same dashboard as quality.

###### 30 How do multi-agent systems fail, and how do you debug them?

They fail in the seams: a handoff that loses context, state that isn't invalidated when the user changes their mind, an agent that loops between tools, a tool result that silently truncates, or a judge that rewards the wrong thing.

To debug them you need to see the whole conversation, not just one call. At Expedia I built a conversation debugger that showed live conversations step by step: each agent decision, the prompt and tool calls, state changes and timings, all joined by one correlation ID. That reduced our time to detect and resolve issues by about seventy percent.

Then every bug becomes a replayable test. When we found the stale hotel context bug, we didn't just fix it, we added conversations with mid-stream intent changes to the replay suite. Over time that suite is the team's memory of everything that ever went wrong.

###### 31 What's your view on open protocols like MCP and agent-to-agent communication?

I'm strongly in favor, with discipline. MCP is a good way to expose tools and context to agents in a standard way, and Adobe is already using it in CX Enterprise and to bring its marketing agent into Claude, ChatGPT and Copilot. That openness matters, because customers want Adobe's capabilities wherever they work.

Agent-to-agent handoffs, which I've built in production, are powerful but need contracts: what context moves, who owns the user's state, what the receiving agent is allowed to do, and how the trace continues across the boundary.

The risks are security and quality. Every external tool or agent is an injection surface and a new failure mode, so I'd require scoped permissions, signed and versioned tool definitions, and evaluation of the end-to-end task, not just each agent alone.

###### 32 How do you stay current in AI, and how do you decide what's worth adopting?

I read papers and release notes every week, but the habit that matters most is trying things on our own evaluation set. Every new model or technique gets a small, time-boxed comparison against our golden tasks before anyone argues about it.

I adopt when it's measurably better on something we care about, like quality, latency or cost, and when we can roll it back. I'm skeptical of anything that only looks good on public benchmarks. For example, we tried using synthetic conversations to grow our test sets, and the agents scored noticeably higher on them than on real traffic, so it overstated quality. We kept synthetic data only for generating variations of real scenarios, with human review.

## Closing questions

Short, honest, and forward-looking. Practise the last one as your closing statement.

### 33 What are your strengths and your biggest weakness?

My biggest strength is turning an ambiguous, cross-team AI problem into a system other teams can rely on, with the reasoning written down so it scales beyond me. A second is rigor: I don't claim a result I can't support.

My biggest weakness has been an instinct to build the reference implementation myself. It's fast in the moment, but it can make me a bottleneck. During the evaluation platform rollout, I reviewed every team's integration personally, and within a few weeks teams were waiting on me. I wrote the checklist down, turned the common issues into automated contract tests and shared reviews with an engineer I was mentoring. Now I review only the unusual cases, and more of my impact comes through other people, which is the shift I keep investing in as a leader.

#### 34 Where do you see yourself in three to five years?

I'd like to be the leader people at Adobe trust for how agentic products get built well: reliable, measurable and safe. Concretely, I'd want the team I lead to own a part of the agent platform that many product teams build on, I'd want to have grown several engineers into leaders, and I'd want our quality and evaluation practices to be the standard other teams copy. Whether that's in a larger people-leadership role or a senior technical one, the measure is the same: more impact through other people.

##### 35 What are your compensation expectations?

I'm focused on finding the right role first, and I'm confident we can get to a fair number if it's the right match. I'd like to understand the level and the full package for this position. If it helps, I can share that I'm looking at senior leadership roles in AI, and I'd expect the offer to be competitive with that market, including equity.

###### 36 Logistics: location, work authorization and start date

I'm based in California. I'm authorized to work in the US and don't need visa sponsorship. I'm comfortable with Adobe's hybrid model in San Jose or San Francisco; I'd just like to know the expected office days. I'd give my current team a few weeks to hand over properly, so I could start about three to four weeks after an offer.

###### 37 Is there anything else you'd like us to know? (closing statement)

Just that I'm genuinely excited about this. Adobe is at the moment where agents move from impressive launches to something millions of creative and enterprise users depend on every day, and that's exactly the problem I've spent the last few years solving: orchestration, evaluation and safety, built as platforms other teams adopt.

I'd bring that experience, a habit of making quality measurable, and real care for growing the people around me. Thank you for the time. I'd love to keep going in the process.

## Questions to ask

Pick three or four. Ask the last one if you have time; it surfaces doubts while you can still answer them.

### The role

1.  What does success look like for this role at six and twelve months, and what's the first problem you'd want me to take on?
2.  Is this role mainly people leadership, technical leadership, or both? How many engineers, and how is the team split across locations?
3.  What's the biggest gap on the team today: skills, capacity, or clarity of direction?

### The product and the technology

1.  Where do the agents fail most often today, and how does the team find out: evaluations, user signals, or support tickets?
2.  How do you decide an agent change is ready to ship? Is there a shared evaluation and release gate across teams, or does each team own its own?
3.  How are you thinking about third-party models and MCP alongside Firefly models, from an engineering point of view?
4.  How do you balance cost per task with quality as freemium brings in many more AI users?

### The organization and you

1.  How does your team work with Adobe Research and the Firefly model teams, and with the app teams that own Photoshop or Premiere?
2.  With the CEO transition in December and MAX next week, what's changing in priorities for your organization next year?
3.  How would you describe your own leadership style, and how do you like the people who report to you to work with you?
4.  Is there anything in my background that gives you pause for this role? I'd rather address it now.

## Night-before checklist

- Read Q1, Q2, Q13 and the closing statement (Q37) out loud twice. Time the intro at about 90 seconds.
- Look up the interviewer on LinkedIn: their product area, how long at Adobe, whether they came from research, apps or the experience cloud.
- Skim the MAX 2026 keynote news if it has happened, and pick one announcement to mention.
- Try Firefly AI Assistant for ten minutes, so you can say what you liked and where it struggled.
- Have the numbers ready: 10+ agents, 100+ metrics, 50+ teams, 3M+ monthly page views, 70% MTTD and MTTR, 100+ rps and 10+ TB.
- Skim the five most common problems in the Adobe Coding Interview Prep in case a short coding question comes up.
- Prepare your setup: camera, quiet room, water, this page open in one window.

## Details filled in

These details make the answers complete but are reasonable assumptions, not confirmed facts. Read them once and change anything that doesn't match, because a director may dig in or check references.

- The evaluation platform core team grew from three to six engineers plus two embedded contributors, and two engineers now lead their own areas (Q7).
- More than forty senior and principal candidates interviewed at Expedia; the agent-trace diagnosis interview exercise (Q8).
- The mentee was promoted to senior the following cycle (Q9).
- The senior engineer dominating design reviews, and the co-run review fix (Q11).
- The underperformance example is set on your evaluation integrations and mentions a written plan as the next step; in Behavioral Questions it was a partner-team engineer (Q10).
- Hybrid in San Jose or San Francisco, and a start three to four weeks after an offer (logistics).
- Revenue figures are résumé claims across the agent portfolio; be ready to name the time window and your share.

## Sources

- [Constellation Research: Adobe Q3 FY26 results, 1 billion MAU, CEO transition](https://www.constellationr.com/insights/news/adobe-reports-solid-q3-tops-1-billion-monthly-active-users)
- [Zacks: Q3 call on agentic AI and freemium (AI-first ARR, freemium MAU)](https://www.zacks.com/stock/news/2988442/adobe-q3-earnings-call-centers-on-agentic-ai-and-freemium)
- [Adobe Blog: Introducing Firefly AI Assistant](https://blog.adobe.com/en/publish/2026/04/15/introducing-firefly-ai-assistant-new-way-create-with-our-creative-agent)
- [The Next Web: Adobe's June 2026 AI week (Firefly in apps, Disney, Semrush, GenStudio)](https://thenextweb.com/news/adobe-ai-week-firefly-agent-disney-semrush-genstudio-linkedin)
- [Constellation Research: Adobe Summit 2026, CX Enterprise and agents](https://www.constellationr.com/insights/news/adobe-summit-2026-agentic-orchestration-cx-creative-workflows)
- [Adobe Blog: Evolving Adobe's values and culture](https://blog.adobe.com/en/publish/2023/03/07/evolving-adobes-values-culture)
- [Adobe: Check-in](https://www.adobe.com/check-in.html)
- [Scale Engineer: Adobe Director / Software Engineering Manager interview process](https://scaleengineer.com/interviews/adobe/director-software-engineering-manager)
- [RedShark News: Adobe MAX 2026 preview, Miami Beach](https://www.redsharknews.com/adobe-max-2026-preview-miami-beach)
- Your résumé, Behavioral Questions, the Project Deep Dives and the Adobe Coding Interview Prep in this folder.
