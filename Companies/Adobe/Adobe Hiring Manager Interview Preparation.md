# Adobe Hiring Manager Interview Preparation

Vinit Asher · Prepared November 6, 2026 · 37 read-aloud answers, Adobe context, and questions to ask

[Interview brief](#interview-brief) [Adobe in two minutes](#adobe-in-two-minutes) [Fit and gaps](#fit-and-gaps) [Story map](#story-map) [Agent design to remember](#agent-design-to-remember) [Opening and motivation](#opening-and-motivation)[Leadership and people](#leadership-and-people)[Execution, strategy and product partnership](#execution-strategy-and-product-partnership)[Technical depth: agentic AI at Adobe](#technical-depth-agentic-ai-at-adobe)[Closing questions](#closing-questions) [Questions to ask](#questions-to-ask) [Night-before checklist](#night-before-checklist) [Details filled in](#details-filled-in) [Sources](#sources)

## Interview brief

**Assumed role:** an engineering leadership role (Principal, Senior Manager or Director level) on one of Adobe's agentic AI products: Firefly AI Assistant across Creative Cloud, the CX Enterprise agents in the experience cloud, or Acrobat's AI Assistant. The answers are written to work for a people-leadership role and a senior technical-leadership role.

**What a hiring manager or director at Adobe is probably testing:** can you lead people and raise the bar, can you set technical direction for agents in production, do you partner well with product and research, can you connect engineering to business outcomes, and why Adobe, why now.

**Format reports:** Adobe's director and engineering-manager loops usually have separate conversations on technical vision, people leadership, product and business alignment, and an executive review. Some candidates report a short coding problem even in hiring-manager rounds, so skim the top five in the [Adobe Coding Interview Preparation](Adobe%20Coding%20Interview%20Preparation.md) (LRU cache, merge intervals, search a 2D matrix, reverse nodes in k-group, sliding window).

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

> **Answer:** use the general answer, [1. Tell me about yourself (90 seconds, standard)](../../General%20Preparation/Behavioral%20Questions.md#1-tell-me-about-yourself-90-seconds-standard).
>
> **For Adobe, add:** That's exactly the shift Adobe is in right now, with Firefly AI Assistant and the CX Enterprise agents moving from impressive launches to systems that millions of people rely on every day.

### 02 Why Adobe?

Three reasons.

The first is the problem. Adobe is turning professional tools that people have trusted for decades into an agentic system. Firefly AI Assistant takes a goal in plain language and carries it out across Photoshop, Premiere, Illustrator and Express, and the CX Enterprise co-worker does the same for marketers across Experience Platform, GenStudio and AEM. That's multi-agent orchestration with real tools, real files and real users, and the hard part isn't the demo. It's making it reliable, editable and trustworthy at Adobe's scale of more than a billion monthly users.

The second is Adobe's position. Most companies building agents have a model and are looking for workflows. Adobe has the workflows, the native file formats, the professional user base and commercially safe models, and it's opening up to third-party models and protocols like MCP. That's the strongest place to build agents from.

The third is fit. I've spent the last few years building exactly the layers this needs: orchestration, evaluation that gates releases, memory, and guardrails on actions. I'd bring that on day one, and I'd learn Adobe's creative and enterprise failure modes quickly, because that's always where I start.

Likely follow-up: What do you know about our recent results?

Adobe's AI-first ARR grew more than 150 percent year over year last quarter, to above six hundred and fifty million dollars, and the platform passed a billion monthly active users, with creative freemium users above a hundred million. Anil Chakravarthy takes over as CEO on December first, and the message from the earnings call was that Adobe wants to be the leader in agentic software for creativity, productivity and customer experience. MAX in Miami Beach next week will probably show the next step. For an engineering leader, that says the agents are now a growth engine, not an experiment, which raises the bar on reliability and cost.

### 03 Why are you leaving Expedia, and why now?

> **Answer:** use the general answer, [3. Why are you looking to leave?](../../General%20Preparation/Behavioral%20Questions.md#3-why-are-you-looking-to-leave).
>
> **For Adobe, add:** Adobe is at exactly that point, with agents moving into the core of Creative Cloud, Acrobat and the experience cloud.

### 04 What are you looking for in your next role, and in your next manager?

> **Answer:** use the general answers, [4. What are you looking for in your next role?](../../General%20Preparation/Behavioral%20Questions.md#4-what-are-you-looking-for-in-your-next-role) and [9. Where do you see yourself in three to five years? What are your short-term and long-term goals?](../../General%20Preparation/Behavioral%20Questions.md#9-where-do-you-see-yourself-in-three-to-five-years-what-are-your-short-term-and-long-term-goals).

### 05 Why should we hire you over other candidates?

> **Answer:** use the general answer, [90. Why should we hire you?](../../General%20Preparation/Behavioral%20Questions.md#90-why-should-we-hire-you).
>
> **For Adobe, add:** So I understand both sides Adobe has to balance: shipping new AI experiences fast, and keeping an enterprise-grade platform trustworthy.

## Leadership and people

Directors spend the most time here. Every answer should show how you grow people and raise the bar, not only what you built.

### 06 How would you describe your leadership style?

> **Answer:** use the general answer, [81. How would you describe your leadership style?](../../General%20Preparation/Behavioral%20Questions.md#81-how-would-you-describe-your-leadership-style).

### 07 Tell me about a team you built or grew STAR story

> **Answer:** use the general answer, [82. Tell me about a team you built or grew](../../General%20Preparation/Behavioral%20Questions.md#82-tell-me-about-a-team-you-built-or-grew).

### 08 How do you hire? What's your bar?

> **Answer:** use the general answer, [53. How do you hire and assess engineers?](../../General%20Preparation/Behavioral%20Questions.md#53-how-do-you-hire-and-assess-engineers).

### 09 How do you mentor and grow engineers? STAR story

> **Standard answer:** use [Mentorship](../../General%20Preparation/Mentorship.md): how you think about it (five principles), the time it didn't go well, and what helped. If they ask what else you do for the team, follow with [Improving the Team Day to Day](../../General%20Preparation/Improving%20the%20Team%20Day%20to%20Day.md#recommended-consolidated-answer).

### 10 How do you handle an underperformer? STAR story

> **Answer:** use the general answer, [30. How do you handle a teammate who is underperforming?](../../General%20Preparation/Behavioral%20Questions.md#30-how-do-you-handle-a-teammate-who-is-underperforming).

### 11 Tell me about giving someone difficult feedback STAR story

> **Answer:** use the general answer, [34. Tell me about difficult feedback you gave](../../General%20Preparation/Behavioral%20Questions.md#34-tell-me-about-difficult-feedback-you-gave).

### 12 How do you handle conflict between engineers or teams? STAR story

> **Answer:** use the general answer, [29. Tell me about a conflict with a teammate or a difficult colleague. How did you resolve it?](../../General%20Preparation/Behavioral%20Questions.md#29-tell-me-about-a-conflict-with-a-teammate-or-a-difficult-colleague-how-did-you-resolve-it).

### 13 Do you want to manage people, or stay technical?

> **Answer:** use the general answer, [8. Do you want to stay an individual contributor or move into management?](../../General%20Preparation/Behavioral%20Questions.md#8-do-you-want-to-stay-an-individual-contributor-or-move-into-management).

### 14 How do you build a healthy, high-performing team culture?

I focus on three habits.

First, blameless learning. When something breaks, we write a short review about the system, not the person, and we always end with one change that makes the failure impossible or obvious next time. People raise risks early when they know they won't be punished for them.

Second, visible standards. Code review norms, a definition of done that includes tests, evaluation and dashboards, and decision notes for anything hard to reverse. That raises the bar without me having to police it.

Third, sustainable pace. I watch on-call load, after-hours pages and how often we're in crunch, and I treat those as signals of a planning problem. A team that's always firefighting can't do its best work, and it won't stay.

Adobe's values say it well: own the outcome and raise the bar, but be genuine. I'd want my team to feel all three.

### 15 How do you lead a team spread across locations and time zones?

> **Answer:** use the general answer, [85. How do you work in a remote-first team?](../../General%20Preparation/Behavioral%20Questions.md#85-how-do-you-work-in-a-remote-first-team).
>
> **For Adobe, add:** Adobe has big engineering centers in the US and in India, so I'd expect that.

## Execution, strategy and product partnership

Expect a product or business leader to probe how you choose, cut and measure. Name the trade-off and the metric every time.

### 16 How do you prioritize when everything is important? STAR story

> **Answer:** use the general answer, [40. How do you prioritize when everything is urgent?](../../General%20Preparation/Behavioral%20Questions.md#40-how-do-you-prioritize-when-everything-is-urgent).

### 17 How do you balance new features with tech debt and reliability? STAR story

I don't treat it as a separate budget fight. I tie reliability work to customer or business risk, the same way features are tied to customer value.

Situation My manager wanted the whole next quarter on new agent features for a launch. I believed our observability was the bigger risk: every service emitted metrics differently, and roughly a third of our incidents in the previous two quarters were reported by customer support before our own alerts fired.

Action I brought the incident data and an estimate that about a fifth of our sprint capacity was going to firefighting, and I proposed a small, reversible bet: two engineers, including me, would spend six weeks on a shared observability context, standard instrumentation and Grafana dashboards, with a checkpoint at week three. Everyone else stayed on features.

Result Incident detection and resolution time dropped by about seventy percent, the launch still hit its date with one lower-priority feature moved by a sprint, and the dashboards caught a latency regression in the first week after launch.

Learning Frame reliability in business terms, bring data, and offer a bet with a checkpoint.

### 18 How do you partner with product management?

> **Answer:** use the general answer, [51. How do you work with product managers?](../../General%20Preparation/Behavioral%20Questions.md#51-how-do-you-work-with-product-managers).

### 19 How do you measure your team's success?

> **Answer:** use the general answer, [86. How do you measure your team’s success?](../../General%20Preparation/Behavioral%20Questions.md#86-how-do-you-measure-your-teams-success).

### 20 Tell me about a decision you made with incomplete information STAR story

> **Answer:** use the general answer, [43. Tell me about a decision you made with incomplete information](../../General%20Preparation/Behavioral%20Questions.md#43-tell-me-about-a-decision-you-made-with-incomplete-information).

### 21 Tell me about a time you failed STAR story

> **Answer:** use the general answer, [32. Tell me about a project that failed or didn’t ship](../../General%20Preparation/Behavioral%20Questions.md#32-tell-me-about-a-project-that-failed-or-didnt-ship).

### 22 Tell me about your most impactful project STAR story

> **Answer:** use the general answer, [15. Walk me through a recent project you’re proud of](../../General%20Preparation/Behavioral%20Questions.md#15-walk-me-through-a-recent-project-youre-proud-of).

### 23 What would you do in your first 90 days?

> **Answer:** use the general answer, [52. What would you do in your first 90 days?](../../General%20Preparation/Behavioral%20Questions.md#52-what-would-you-do-in-your-first-90-days).

### 24 How do you make build-versus-buy decisions, for example on models or agent frameworks?

I ask three questions. Is it core to our differentiation? Can we swap it later if the market moves? And what's the total cost, including operations and the people who must maintain it?

For models, I'd keep the system model-agnostic behind a gateway with a common interface, routing, quotas and evaluation, because model quality and pricing change every quarter. Adobe already does this: Firefly models for commercially safe generation, and partner models like Claude or Gemini where they're stronger. The thing to own is the evaluation, the context and the tools, not necessarily every model.

For agent frameworks, I'd use an open framework where it's good enough, but own the contracts: the tool schemas, the state model, the trace format and the evaluation hooks. At Expedia we built on LangGraph but kept our handoff and memory contracts our own, which let us change patterns without rewriting agents.

## Technical depth: agentic AI at Adobe

A director will go one or two levels deep to check you're real. Draw the picture in words: components, failure modes, how you'd know.

### 25 Walk me through the architecture of your trip-planning agents

> **Answer:** use the general answer, [57. How do you structure a multi-agent system?](../../General%20Preparation/Behavioral%20Questions.md#57-how-do-you-structure-a-multi-agent-system).

### 26 How would you evaluate a creative agent like Firefly AI Assistant, where 'good' is subjective?

I'd split quality into what's objective and what's taste, and measure each the right way.

The objective part is larger than people think. Did the agent do what was asked: the right crop, the right sizes for each social platform, the brand colors, text that's spelled correctly? Did it keep the file editable, with layers intact, instead of flattening it? Did it stay within safety and IP policy? Those can be checked with deterministic evaluators and vision-model judges calibrated against human labels.

The taste part needs people and signals. I'd use expert raters from Adobe's design community on a calibrated golden set, and then the strongest signals in production: did the user keep the result, undo it, edit it heavily, or regenerate? Those behaviors are the real ground truth for a creative tool.

Then I'd make it release-gating: every model, prompt or tool change replays the golden tasks across apps, and we block on regressions in the objective checks and watch the taste metrics in a controlled rollout. I'd also evaluate the multi-step plan, not just the final image, because a wrong step early in a Photoshop-to-Premiere workflow is expensive for the user to undo.

### 27 How would you design an agent that works across Photoshop, Premiere, Illustrator and Express?

I'd design it as an orchestrator with app-specific skills, where each app exposes its capabilities as well-typed tools, ideally through a standard like MCP, rather than the agent driving the user interface.

The orchestrator turns the user's goal into a plan, shows that plan when the work is expensive or hard to undo, and then calls skills: crop and extend in Photoshop, reframe in Premiere, resize in Express. Each skill returns a reference to a native, editable document and a short description, not a flattened image, so the next step and the user can keep working with it.

The important design points are: a shared session state that moves with the user between apps, so the conversation follows them into Photoshop; checkpoints after each step so the user can undo or redirect; human-in-the-loop for anything that publishes or spends money or credits; and traceability, so every action carries who asked, which model and which tool did it. Content Credentials should be attached to the output automatically.

For reliability, each skill has its own contract tests and evaluations, and the orchestrator has end-to-end evaluations on real multi-app tasks. That way app teams can ship skills independently without breaking the agent, which is how you scale this across many teams.

### 28 How do you make agents reliable and safe in production?

I think of it as layers, because no single guardrail is enough.

Before release: evaluation gates on a calibrated golden set, multi-turn replay of real conversations, and red-teaming for prompt injection and unsafe actions.

At run time: typed tool contracts with validation, so the model can't call a tool with nonsense; policy checks before any action that changes data, spends money or publishes; least-privilege access, so an agent only has the scopes its task needs; treating everything from tools and documents as untrusted data, never as instructions; timeouts, retry budgets and idempotent writes; and graceful fallback to a simpler path or a human.

After release: tracing on every step, online evaluation on sampled production traces, alerting on quality and not only on errors, and a fast rollback path through feature flags.

For Adobe specifically, I'd add IP and brand safety checks and Content Credentials on generated content, because trust is part of Adobe's brand promise.

### 29 How do you manage cost and latency for LLM features at Adobe's scale?

> **Answer:** use the general answer, [70. How do you manage cost for an AI agent?](../../General%20Preparation/Behavioral%20Questions.md#70-how-do-you-manage-cost-for-an-ai-agent) and [69. What’s your latency budget for a streamed agent response, and where does the time go?](../../General%20Preparation/Behavioral%20Questions.md#69-whats-your-latency-budget-for-a-streamed-agent-response-and-where-does-the-time-go).

### 30 How do multi-agent systems fail, and how do you debug them?

> **Answer:** use the general answer, [87. How do multi-agent systems fail, and how do you debug them?](../../General%20Preparation/Behavioral%20Questions.md#87-how-do-multi-agent-systems-fail-and-how-do-you-debug-them).

### 31 What's your view on open protocols like MCP and agent-to-agent communication?

I'm strongly in favor, with discipline. MCP is a good way to expose tools and context to agents in a standard way, and Adobe is already using it in CX Enterprise and to bring its marketing agent into Claude, ChatGPT and Copilot. That openness matters, because customers want Adobe's capabilities wherever they work.

Agent-to-agent handoffs, which I've built in production, are powerful but need contracts: what context moves, who owns the user's state, what the receiving agent is allowed to do, and how the trace continues across the boundary.

The risks are security and quality. Every external tool or agent is an injection surface and a new failure mode, so I'd require scoped permissions, signed and versioned tool definitions, and evaluation of the end-to-end task, not just each agent alone.

### 32 How do you stay current in AI, and how do you decide what's worth adopting?

> **Answer:** use the general answer, [47. How do you stay current in a field that changes as fast as AI?](../../General%20Preparation/Behavioral%20Questions.md#47-how-do-you-stay-current-in-a-field-that-changes-as-fast-as-ai).

## Closing questions

Short, honest, and forward-looking. Practise the last one as your closing statement.

### 33 What are your strengths and your biggest weakness?

> **Answer:** use the general answers, [11. What is your biggest weakness?](../../General%20Preparation/Behavioral%20Questions.md#11-what-is-your-biggest-weakness) and [10. What is your biggest strength?](../../General%20Preparation/Behavioral%20Questions.md#10-what-is-your-biggest-strength).

### 34 Where do you see yourself in three to five years?

> **Answer:** use the general answer, [9. Where do you see yourself in three to five years? What are your short-term and long-term goals?](../../General%20Preparation/Behavioral%20Questions.md#9-where-do-you-see-yourself-in-three-to-five-years-what-are-your-short-term-and-long-term-goals).
>
> **For Adobe, add:** I'd like to be the leader people at Adobe trust for how agentic products get built well: reliable, measurable and safe.

### 35 What are your compensation expectations?

> **Answer:** use the general answer, [13. What are your compensation expectations?](../../General%20Preparation/Behavioral%20Questions.md#13-what-are-your-compensation-expectations).

### 36 Logistics: location, work authorization and start date

I'm based in California. I'm authorized to work in the US and don't need visa sponsorship. I'm comfortable with Adobe's hybrid model in San Jose or San Francisco; I'd just like to know the expected office days. I'd give my current team a few weeks to hand over properly, so I could start about three to four weeks after an offer.

### 37 Is there anything else you'd like us to know? (closing statement)

> **Answer:** use the general answer, [97. Is there anything else we should know?](../../General%20Preparation/Behavioral%20Questions.md#97-is-there-anything-else-we-should-know).
>
> **For Adobe, add:** Adobe is at the moment where agents move from impressive launches to something millions of creative and enterprise users depend on every day, and that's exactly the problem I've spent the last few years solving: orchestration, evaluation and safety, built as platforms other teams adopt.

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
- Skim the five most common problems in the Adobe Coding Interview Preparation in case a short coding question comes up.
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
- Your résumé, Behavioral Questions, the Project Deep Dives and the Adobe Coding Interview Preparation in this folder.
