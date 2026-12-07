# Rippling Hiring Manager Interview Preparation

Vinit Asher • Prepared December 3, 2026 (interview today) • Staff Software Engineer, Workflows Platform (Automation Platform team: Workflow Studio, triggers, execution infrastructure) • Read-aloud answers, project deep dive, platform judgment questions, Java warm-up and questions to ask **Contents**

1.  [Ten-minute cram](#cram)
2.  [Interview brief](#brief)
3.  [The role, decoded](#role)
4.  [Rippling in two minutes](#rip)
5.  [Fit and gaps](#fit)
6.  [Story map](#stories)
7.  [Opening and motivation](#open)
8.  [Project deep dive](#deep)
9.  [Workflows platform judgment](#plat)
10. [AI inside workflows](#ai)
11. [Staff-level leadership and behavioral](#lead)
12. [Closing and logistics](#close)
13. [First 90 days](#plan)
14. [Java warm-up](#code)
15. [Questions to ask](#ask)
16. [Last-hour checklist](#checklist)
17. [Details filled in](#filled)
18. [Sources](#sources)

## Ten-minute cram (read this if nothing else)

**The one sentence about Rippling:** one system of record for every employee (the employee graph), with payroll, IT, spend and everything else built on top, so one change to a person updates every product correctly.

**The one sentence about the team:** Workflows Platform is the engine that turns "something changed" into "the right things happen, once, in order": triggers, conditions, approvals, actions, now authored visually, in code, or from a sentence with AI.

**Your pitch in one breath:** "I build dependable platforms around flexible decisions. At Expedia I implemented the model-driven tool-selection workflow for our trip-planning agent and redesigned our evaluation platform into a Python SDK teams adopted on their own. Workflows Platform is the same problem with higher stakes: deterministic execution, AI where it helps, and guardrails so customers can trust it with payroll and access."

**Three stories to lead with:** (1) evaluation platform, Kubernetes and Spark to a Python SDK (changed my mind, adoption); (2) model-centered tool selection plus the same-case comparison pipeline (shipping AI safely); (3) personalization alignment between data and ML teams (influence without authority).

**Rippling culture cues:** go see things firsthand, challenge directly and respectfully, change your mind on evidence, high pace and high ownership. Show each one through a story, don't recite them.

**Open with:** "Before we dive in, could you tell me what the team is focused on for the next couple of quarters and what you'd want this person to own?" Then tailor every answer to what you hear.

**Close with:** answer 28, then two questions from the list at the end.

## Interview brief

- **Round:** hiring manager interview, most likely 45 to 60 minutes. At Rippling the manager round for Staff often doubles as a project deep dive: expect them to pick one project and drill for 20 to 30 minutes on architecture, your personal decisions, trade-offs, failures and impact. Candidate reports say this round and the system design round can each be elimination rounds, and feedback is often fast.
- **Who:** most likely the Engineering Manager of the Automation Platform (Workflows) team, or a director over it. Interviewer name not found in your email or notes. Look them up on LinkedIn before the call and note their background (infrastructure or product?).
- **What they're testing:** (1) **Depth**: did you personally build hard things, and can you defend the decisions? (2) **Platform judgment**: multi-tenant reliability, versioning, idempotency, where AI belongs. (3) **Staff behaviors**: direction-setting, influence across teams, raising the bar. (4) **Rippling fit**: pace, ownership, directness, customer focus.
- **Stay honest on attribution.** Your recruiter prep drew the line clearly: say "I" for what you implemented (tool-selection workflow, comparison pipeline, evaluation SDK redesign) and "we" for team outcomes. Target designs for Workflow Studio are "how I'd approach it", never "what I built".
- **Related prep:** [System design prep](Rippling%20Staff%20Engineer%20System%20Design%20Interview%20Preparation.md) (workflow engine on Temporal, permissions, payroll, events) and [Recruiter prep](Rippling%20Staff%20Workflows%20Platform%20Recruiter%20Preparation.md).

## The role, decoded

| What the posting says                                                                     | What it really means                                                                                                                                                                                  | Your proof                                                                                                                           |
|-------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Automation Platform team owns Workflow Studio, triggers and execution infrastructure      | A shared engine every product (HR, IT, Spend) depends on. Outages and double-executions are customer-visible: a missed revocation is a security incident, a duplicate payment is a support nightmare. | Configuration Service: one change fans out to many services, with versioning, staged rollout and rollback                            |
| Visual, code and AI-assisted workflow creation, combining deterministic execution with AI | Natural-language authoring and AI steps are coming in. They need someone who knows where AI belongs and how to evaluate it.                                                                           | Model-centered tool selection with clear tool contracts; evaluation platform used as a release gate                                  |
| Distributed systems and platform experience; cross-team influence; incremental delivery   | Staff means setting direction for the engine across many product teams, and migrating without stopping the world.                                                                                     | Evaluation SDK adopted by other teams from docs alone; observability standards across teams; Oracle MBaaS multi-tenant platform      |
| Preferred: Python, Go, React, MongoDB, Temporal, Kafka, AWS                               | Durable execution on Temporal, events on Kafka, definitions in a document store. Python is the main codebase.                                                                                         | Python evaluation SDK; Java and distributed services at Oracle and Expedia. Be precise about Temporal and Go: state your real level. |

## Rippling in two minutes

- **What it is:** workforce management on one platform. HR Cloud (HRIS, payroll, benefits, time, recruiting), IT Cloud (identity, SSO, device management, app provisioning), Spend (cards, expenses, bill pay) and Global (EOR, global payroll). Founded 2016 by Parker Conrad (CEO) and Prasanna Sankar; headquartered in San Francisco.
- **The thesis, "compound startup":** build many products at once on shared primitives: one employee graph, one permissions model, one workflow engine, one reporting layer, one policy engine. Products are better because they share data. The cost is a large, tightly coupled platform that has to be very reliable.
- **Why workflows matter there:** the classic demo is offboarding. Mark someone terminated once, and Rippling cuts off SSO and apps, locks and wipes the laptop, stops the card, runs final pay, and notifies the right people. That cascade is the Workflows Platform's job.
- **Workflow Studio:** customers define triggers, conditions, routing, approvals and actions across connected data, including drafting a workflow from natural language and reviewing it before it's published. Custom objects and App Studio let customers extend the graph, so workflows run over objects Rippling didn't design.
- **AI:** Rippling AI is positioned as AI "built to do the work, not just talk about it", acting on the unified data. CTO Albert Strasheim has publicly named evaluations and observability for agents as open problems. That's your sweet spot; mention it once.
- **Culture:** famously high intensity and fast. Leadership principles include going and seeing firsthand, direct and respectful challenge, and willingness to change your mind. Expect questions about pace and ownership.

## Fit and gaps

| Strength to lead with                                                                                             | Gap to own honestly                                                                                                                                                                                       |
|-------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Built and shipped orchestration around model decisions: tool contracts, state, retries, comparison before release | Haven't run Temporal in production at scale. Answer: you know the durable-execution model (deterministic workflow code, activities, retries, versioning) and would ramp on their setup fast. Question 25. |
| Platform builder: evaluation SDK adopted self-serve, config service fan-out, observability standards              | No HR or payroll domain experience. Bridge with payments and personal data at Expedia; say you'd learn the domain from support tickets and customer admins.                                               |
| Sixteen years across enterprise platforms (Oracle) and consumer scale (Expedia)                                   | Recent work is AI-heavy. Show you know when *not* to use AI: deterministic execution is the product.                                                                                                      |
| Changed own design when adopters struggled; evidence-driven                                                       | Go: state your actual level rather than imply depth.                                                                                                                                                      |

## Story map

| Story                                                                                                       | Use it for                                                                   |
|-------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| Evaluation platform: Kubernetes and Spark to a Python-native SDK; another team ran its full suite from docs | Deep dive, changing your mind, platform adoption, developer experience       |
| Model-centered tool selection plus same-case comparison pipeline; gradual rollout                           | Deep dive, AI with deterministic guardrails, measuring improvement           |
| Personalization: current intent vs stored-preference freshness; load at start plus periodic refresh         | Influence without authority, resolving disagreement between teams            |
| Langfuse to LangSmith migration and lost feedback writes (idempotent writes, durable queue, reconciliation) | Incident, silent failures, idempotency (very relevant to workflows)          |
| Configuration Service: versioned changes, staged rollout, instant rollback                                  | Multi-consumer change propagation, safe rollout, the "graph cascade" analogy |
| Observability before features (pushback on roadmap, offered to cut a feature)                               | Disagreeing with a manager, prioritization                                   |
| Launch under pressure: narrowed scope, flights behind a flag                                                | Pace without lowering the bar                                                |
| Oracle Mobile Backend as a Service and Digital Assistant                                                    | Multi-tenancy, noisy neighbours, long platform experience                    |

## Opening and motivation

Under ninety seconds each, and end on Rippling.

### 01. Tell me about yourself Read aloud

> Most recently, I was a Principal Software Engineer at Expedia, where I led architecture and development across our agentic AI and engineering platforms.
>
> My role spanned setting technical strategy, designing scalable distributed systems, staying hands-on in the code, and driving alignment across multiple engineering and product teams.
>
> One of my major initiatives was building a suite of AI agents across Expedia, Hotels.com and Vrbo, covering trip planning, search and customer service. Together, those agents contributed over 50 million dollars in top-line impact and 15 million dollars in cost savings.
>
> Beyond customer-facing products, a big part of my role was building reusable foundations. For example, I led the AI evaluation platform that's now used by more than 10 engineering teams to test and ship agents with confidence.
>
> What I enjoy most is spotting problems that several teams are solving on their own, and turning them into platform capabilities that speed everyone up while making systems more reliable and consistent. That's why Workflows Platform caught my attention: a deterministic execution engine that many products rely on, with AI now coming into how workflows are authored and run. I'd love to help make that engine something customers trust with payroll and access.

Likely follow-up

*What does your week look like today?*

> About half hands-on: design, code and reviews, usually with a coding agent beside me. The other half is technical leadership: design reviews, evaluation standards with other teams, unblocking engineers and planning with product.

### 02. Why Rippling? Read aloud

> Three reasons.
>
> First, the architecture is the strategy. Most companies glue payroll, IT and spend tools together and spend forever keeping them in sync. Rippling put one employee graph underneath everything, so a change to a person is made once and flows everywhere. That's a platform engineer's dream problem: solve something well once, and every product gets it for free.
>
> Second, the stakes are real. If a workflow fires twice, someone gets paid twice. If it doesn't fire, a terminated employee keeps access to company systems. I like working where correctness is the product, not a nice-to-have.
>
> Third, the pace and the ownership. Rippling builds many products at once with small teams that own a lot. I do my best work close to the code and close to the customer, with room to set direction, and that seems to be how Rippling works.

### 03. Why the Workflows Platform team specifically? Read aloud

> Because it's the hands of the platform. The graph knows what changed; workflows decide what happens because of it, across every product.
>
> And it's at an interesting moment. The posting talks about combining deterministic execution with AI: drafting workflows from a sentence, maybe AI steps inside them. That's precisely the boundary I've been working on at Expedia: letting a model choose, but surrounding its choices with clear contracts, persisted state, safe retries and evaluation before release.
>
> I'd want to help the team get that boundary right, so AI makes workflows faster to build without making them less predictable to run.

### 04. Why are you leaving Expedia, and why now? Read aloud

> I've had a great run at Expedia. The agent tooling and the evaluation platform I set out to build are in production and other teams are using them without me in the loop, which is the point where a platform builder should look for the next hard problem.
>
> I'm not running away from anything. I'm looking for a place where the platform is central to the business, the pace is high, and I can own a core system end to end. Rippling's workflow engine is that kind of system.

Personalize: keep it positive and true. Don't invent a reorg or dissatisfaction.

## Project deep dive

Expect one project for 20 to 30 minutes. Lead with the evaluation platform (strongest platform story), and keep the agent workflow ready if they want something closer to workflow execution. Structure: context, your role, architecture, the hard decision, what went wrong, results, what you'd do differently.

### 05. Walk me through the project you're most proud of (evaluation platform) Read aloud

> Context. Expedia had several teams building AI agents, and no shared way to answer "is this version better than the last one, and is it safe to ship?" Every team was hand-rolling scripts, and results weren't comparable.
>
> My role. I designed the platform and wrote the core of it: the runner, the evaluator interfaces, and integrations for the first adopting teams.
>
> Version one. I built it on Kubernetes jobs and Spark, because that was the established company pattern for batch processing. It ran simulated multi-turn conversations against an agent, scored them, and stored results linked to the exact model, prompt and configuration.
>
> The hard decision. It worked well for one agent where we collaborated closely. But as more squads adopted it in parallel, setup and local runs became the bottleneck. Engineers couldn't run an evaluation on their laptop, debug a failing case, or add a custom evaluator without us. I'd optimized for processing scale, and the real constraint was developer workflow.
>
> So I changed my own design. I rebuilt it as a Python-native pipeline and SDK: teams compose datasets, runners and evaluators in their own repositories, run locally or in CI, and results still flow to a shared store with full provenance. I kept clear source and sink abstractions so the tracing backend could change.
>
> Results. Adoption became self-serve. The moment I knew it worked was when another team got its entire evaluation suite running from the documentation without asking us anything. Teams used it as a release gate in CI.
>
> What I'd do differently. Validate the adopter journey first. I'd now spend a week watching two teams try to use a prototype before choosing infrastructure.

Likely follow-up

*Why was the original choice reasonable?*

> It matched a well-supported internal pattern, handled large runs, and our first adopter was a close partner who tolerated the setup. The mistake wasn't the technology, it was assuming the first adopter's experience would generalize.

Likely follow-up

*What broke when the tracing platform changed?*

> During SDK development the company default moved from Langfuse to LangSmith. The source and sink abstraction meant we didn't rewrite the pipeline, but the semantics differed, like how runs and feedback were modelled, so the SDK still needed real changes. I'm careful not to claim it was config-only.

Likely follow-up

*How does this apply to Workflows?*

> Workflow Studio has the same two audiences: customers authoring workflows, and internal product teams adding triggers and actions. If adding a new action requires the platform team's help, the platform becomes the bottleneck. I'd want the action and trigger SDK to be as self-serve as the evaluation SDK became.

### 06. Walk me through the agent workflow you implemented (tool selection) Read aloud

> Context. Expedia's trip-planning agent originally used a mostly deterministic design, built before I joined, where code decided which tools to call. It struggled with open-ended and cross-turn requests, like "actually, make it a beach town instead and keep the same dates."
>
> What I did. I implemented a model-centered tool-selection workflow: the model chooses tools, but each tool has a strict contract, typed inputs and outputs, clear errors, and state persisted outside the model, so retries are safe and a later turn can rely on earlier results.
>
> How we knew it was better. I built a comparison pipeline that runs the old and new approaches on the same simulated conversations and scores conversation success and task completion. We saw a clear quality improvement, then rolled it out gradually in production.
>
> The lesson for Rippling. The model can decide, but the execution must be deterministic. That's exactly how I'd think about AI in Workflow Studio: AI can draft or choose, but the engine that executes is boring, durable and idempotent.

Likely follow-up

*What would you measure differently next time?*

> I'd define the scoring rubric with product before building the pipeline, and track regressions per case, not just averages, because an average can hide a category of requests that got worse.

## Workflows platform judgment

"How would you approach" questions. Answer with principles plus one concrete mechanism. These are proposals, not claims about Rippling's internals.

### 07. What makes a workflow platform trustworthy? Read aloud

> Four properties, and I'd say them in this order.
>
> One, effectively once. Every triggered action happens exactly once from the customer's point of view. That means idempotency keys on every action, durable state, and retries that are boring.
>
> Two, on time and in order. A termination has to revoke access by its deadline, and the ordering matters: revoke SSO before you wipe the laptop, not after.
>
> Three, explainable. An admin can see why a workflow fired, what each step did and why one failed, in plain language.
>
> Four, isolated. One customer's bulk import of ten thousand employees can't delay another customer's offboarding.

### 08. How would you handle changing a workflow definition while runs are in flight? Read aloud

> Version definitions and pin each run to the version it started on. Publishing creates a new immutable version; new triggers use it, running instances finish on the old one. That's the safe default.
>
> For the rare case where in-flight runs must change, like a bug in a step, I'd offer an explicit, audited migration path, and on the engine side use the workflow engine's versioning support, such as Temporal's patching, so replay stays deterministic.
>
> And I'd show the admin how many runs are on each version, so nobody is surprised.

### 09. How do you prevent a noisy tenant from hurting others? Read aloud

> Fair scheduling at every shared resource. Per-tenant queues or task-queue partitions with weighted fair dequeueing, per-tenant concurrency caps, and rate limits per tenant and per external connector, because third-party APIs like Google Workspace or Slack have their own quotas.
>
> Then priority classes: security-critical actions like access revocation get reserved capacity, so a large onboarding batch never delays an offboarding.
>
> Finally, observability by tenant: queue age per tenant is the metric I'd alert on, not just global throughput.

### 10. A customer says a workflow didn't fire. How do you debug it, and how would you make that easier? Read aloud

> I'd walk the chain: did the change event get emitted, did the trigger match, did the conditions pass, did the run start, which step failed, and what did the connector return. The usual culprits are a missed or out-of-order event, a condition evaluated against stale data, or a step stuck in retries against a rate-limited API.
>
> To make it easier: one correlation ID from the employee-graph write through every step, a per-run timeline admins and support can read, and a "why didn't this fire?" view that evaluates a trigger against a given change and shows which condition failed. That's basically what my conversation debugger did at Expedia: reconstruct one conversation from events so anyone can see what happened.

Likely follow-up

*How do you guarantee the trigger event isn't lost?*

> Transactional outbox on the graph write, so the change and the event commit together; at-least-once delivery to the bus; idempotent consumers keyed by event ID. Plus a periodic reconciliation that compares graph changes to runs started, because silent loss is the dangerous failure.

### 11. How would you measure the success of the Workflows Platform? Read aloud

> Three layers.
>
> Reliability: percentage of runs that succeed without manual intervention, time from trigger to first action, and stuck or duplicate actions, which should be near zero.
>
> Customer value: workflows created and active per customer, and how many manual admin tasks they replaced. For AI authoring: the share of drafts published with few edits.
>
> Platform leverage: how quickly a product team can add a new trigger or action without the platform team's help. That's the metric that tells you whether you're a platform or a bottleneck.

### 12. How do you make a big migration without stopping feature work? Read aloud

> Incrementally, behind a seam. Put an interface in front of the old engine, run the new path in shadow mode on real traffic and compare outcomes, migrate one workflow type or one customer cohort at a time, and keep a fast way back.
>
> I'd write the migration as a short document with explicit exit criteria for each phase, so product teams know what's changing and when. The comparison pipeline I built at Expedia was the same idea: same inputs, two implementations, compare before you switch.

## AI inside workflows

### 13. Where should AI live in a workflow product, and where shouldn't it? Read aloud

> My rule: AI drafts and decides at the edges; the engine executes deterministically.
>
> Good places for AI: drafting a workflow from a sentence, suggesting conditions and approvers, explaining why a run failed and proposing a fix, and specific judgment steps like classifying a request or summarizing a document, with a confidence threshold and a human fallback.
>
> Places it shouldn't be: deciding whether to execute an action that's already been approved, computing pay, or anything that must replay identically. Those stay code.
>
> And anything destructive or sensitive, like wiping a device, changing compensation or revoking an executive's access, requires a human approval no matter who or what drafted the workflow.

### 14. How would you make natural-language workflow authoring safe? Read aloud

> Treat the model's output as a draft that must pass a validator before it can be published. The model produces a structured workflow definition, not free text. Then deterministic checks: every action exists in the catalog, the author has permission for it, the graph has no cycles or unreachable steps, and destructive steps are flagged for approval.
>
> Next, a dry run on recent real events: "this workflow would have fired 14 times last week, for these people, doing these things." Admins understand that far better than a diagram.
>
> And before we change the authoring model or prompt, an evaluation set of real requests with expected workflows, run in CI, scoring both correctness and policy violations. That's the release gate I built at Expedia, applied to workflows.

Likely follow-up

*Could you code the validator?*

> Yes. The Java warm-up at the end of this doc does exactly that: catalog check, approvals for destructive actions, cycle detection and reachability.

### 15. How would you evaluate an AI step that runs inside customer workflows? Read aloud

> Offline first: a labelled set from real cases, with categories that matter, like ambiguous requests and edge cases. I score accuracy per category, not just on average, and I calibrate any LLM-as-judge against human labels.
>
> Online: log every AI decision with its inputs, version and confidence, sample for human review, and track override rates, because when admins keep overriding a suggestion, that's your quality signal.
>
> And a kill switch per tenant and per model version, so we can fall back to the deterministic path instantly.

## Staff-level leadership and behavioral

### 16. What does a Staff engineer do, in your view? Read aloud

> Three things. Set technical direction for an area, written down so others can disagree with it. Write the hard parts of the code, so the direction is grounded in reality. And make the people around you more effective, through reviews, paved roads and mentoring.
>
> For a platform team I'd add a fourth: be the bridge to the product teams that build on you, so the platform solves their real problems instead of the ones we imagine.

### 17. How do you influence teams you don't manage? Read aloud

> Two examples. At Expedia the data and ML teams disagreed on whether to fetch personalization on every turn or once at the start of a conversation. Instead of arguing about implementations, I made it concrete: a traveler who usually likes museums asks for outdoor activities today. Today's intent must drive that turn; how fresh the stored preferences are is a separate requirement. Once we separated those, we agreed on a freshness target and chose loading at conversation start with a periodic refresh.
>
> More generally, I make the right way the easy way: build the standard into a tool, like the evaluation SDK or our tracing library, then write a short decision record explaining why. Influence comes from being useful and being willing to change your own mind.

Likely follow-up

*Who made the final decision?*

> The teams together, with their leads signing off. My role was framing the decision and implementing the agent-side loading. I'd be precise about that.

### 18. Tell me about a time you changed your mind Read aloud

> The evaluation platform. I chose Kubernetes jobs and Spark because it was the familiar pattern, and I defended it at first. When I sat with adopting teams and watched them try to set it up and debug locally, it was clear I'd optimized for the wrong thing. I rebuilt it as a Python SDK.
>
> What I took away: go and watch someone use your platform before you decide it's right. The evidence was there; I needed to go look at it.

This maps directly to Rippling's go-and-see and change-your-mind principles. Don't name the principles; let the story show it.

### 19. Tell me about a time you disagreed with your manager Read aloud

> My manager wanted the next quarter focused on new agent features. I believed we couldn't safely ship more without better observability, because we were debugging production issues by reading raw logs. I brought the time we'd lost on three recent incidents, proposed about four weeks of observability work, and offered to cut one feature to pay for it. We agreed, and the next incident took about an hour to diagnose instead of two days.
>
> I separate the goal from the path. We usually agree on the goal, so I bring data, options and a recommendation, and then I commit fully to whatever we decide.

### 20. Tell me about a production incident you led Read aloud

> After we moved feedback tracking from Langfuse to LangSmith, some user feedback events were silently lost. No errors, the dashboards just looked a little quiet. I led the investigation: the new client batched writes and dropped a batch when a request timed out, and our retries weren't safe to replay.
>
> We stopped the loss with a durable local queue, made writes idempotent, backfilled what we could from logs, and added an hourly reconciliation comparing counts at the source and destination.
>
> The lesson I'd bring to Workflows: silent failures are the dangerous ones. A workflow that didn't fire throws no error. You have to alert on business counts, like changes that should have triggered runs versus runs started, not just on exceptions.

### 21. How do you handle pace? Rippling moves very fast. Read aloud

> I like it, and I've learned to move fast by being strict about a few things and relaxed about the rest. I'm strict about correctness boundaries, like idempotency, data integrity and rollback, and relaxed about everything that's cheap to change later.
>
> Example: our trip-planning agent had a launch date tied to a marketing moment, and three weeks out our multi-turn evaluation scores were below the bar. Instead of slipping or shipping something risky, I narrowed scope: we launched the destination and lodging flows that passed, put flights behind a flag, and fixed what the evaluation found. We hit the date, and flights followed two weeks later through the same gate.
>
> A clear quality bar lets you negotiate scope instead of quality.

### 22. How do you decide what not to do? Read aloud

> I ask what fails if we don't do it, and for whom. For a platform team, requests come from everywhere, so I'd keep a visible list ranked by customer impact and by how many product teams it unblocks, and say no out loud with a reason and an alternative, like "not this quarter, but here's a workaround."
>
> And I look for the one primitive that solves three requests at once, which is usually the real platform work.

### 23. How do you use AI tools in your own engineering? Read aloud

> Daily. I write the spec and the tests first, let a coding agent draft the implementation, and review the diff as carefully as a colleague's. It makes me noticeably faster on well-specified work, roughly a third on the tasks where it fits.
>
> Where I'm careful is concurrency, retries and data migrations, which are exactly the things a workflow engine is made of. Once an agent-drafted retry loop looked fine but wasn't idempotent, and the test I'd written first caught it. So: AI for speed, tests and review for trust.

### 24. How do you mentor engineers? Read aloud

> By giving real ownership with a safety net. A mid-level engineer took over releases of the evaluation SDK. I paired on the first two, then reviewed, then stepped back, and within a quarter they owned its roadmap.
>
> I also review designs out loud with people, so they see the questions I ask: what's the invariant, what happens on retry, how do we roll back.

### 25. You haven't used Temporal at scale or worked in HR tech. Why would you succeed? Read aloud

> That's fair. What I bring is the underlying model: durable state, idempotent steps, deterministic replay, versioning running work, and fair scheduling across tenants. I've worked through those problems in the agent runtime, the configuration service, and multi-tenant platforms at Oracle. Temporal is a well-designed implementation of ideas I already use, and I'd ramp on your setup quickly by reading the code and taking on-call early.
>
> On the HR domain, I'd learn it the Rippling way: by going and looking. I'd read support tickets about failed workflows, sit with a few customer admins, and build one real workflow end to end in my first weeks.

## Closing and logistics

### 26. What are you looking for in your next role? Read aloud

> A Staff role where I own a core platform end to end, stay hands-on, and set direction across teams. A place where correctness really matters to customers, and where AI is being added carefully rather than for show. As I understand this role, it's exactly that.

### 27. Compensation and location Read aloud

> I'm focused on scope and team first, and I'm happy to go into specifics with the recruiter. I'd expect a package in line with Staff level in the Bay Area, with equity an important part of it.

Hiring managers rarely push on this; defer to the recruiter. Fill in your number and your in-office expectations (Rippling is known for strong in-office expectations; confirm with the recruiter).

### 28. Is there anything else you'd like us to know? (your close) Read aloud

> Just that I'm genuinely excited about this. Rippling has already done the hardest part, getting every employee's data into one accurate graph. The workflow engine is what turns that data into work getting done, correctly, once and on time, and AI is about to make it far easier to build those workflows. Making that safe and dependable is exactly what I've been doing, and I'd love to do it here.

## First 90 days (if asked)

| When          | Focus                                                                                                                                                                                              | Output                                                                                                                         |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Days 1 to 30  | Go and see: read the engine code, join on-call early, read workflow-related support tickets, build a real offboarding workflow end to end, meet the product teams that build triggers and actions. | First merged changes; a one-page map of the engine with the top five reliability and developer-experience risks                |
| Days 31 to 60 | Pick the most painful risk and fix it with the team, likely silent non-firing or tenant isolation. Propose the guardrails and evaluation approach for AI-assisted authoring.                       | A shipped reliability improvement with a metric; a reviewed design doc for AI authoring safety (validator, dry run, eval gate) |
| Days 61 to 90 | Ship the first slice of that design behind a flag. Make adding a new action self-serve for one product team.                                                                                       | Evaluation set in CI for workflow drafting; one product team adding an action without platform help                            |

## Java warm-up: validate an AI-drafted workflow before publishing

Useful if the manager asks you to sketch something, and good practice for the coding round. Compiled and run on Java 21. Output: the offboarding draft is publishable with step s3 (wipe laptop) flagged for approval; the bad draft is rejected for an invented action.

### WorkflowValidator.java Java

    import java.util.*;

    public class WorkflowValidator {

        // One step in a drafted workflow (for example, produced by natural-language authoring)
        record Step(String id, String action, List<String> next) {}

        // Actions the caller is allowed to use, and which of them are destructive
        record ActionSpec(String name, boolean destructive) {}

        record Result(boolean publishable, List<String> errors, List<String> needsApproval) {}

        private final Map<String, ActionSpec> catalog;

        public WorkflowValidator(Map<String, ActionSpec> catalog) {
            this.catalog = catalog;
        }

        // Validate before publish: the model drafts, deterministic code decides
        public Result validate(String startId, List<Step> steps) {
            List<String> errors = new ArrayList<>();
            List<String> approvals = new ArrayList<>();
            Map<String, Step> byId = new HashMap<>();

            // 1. Unique step ids, so references are unambiguous
            for (Step s : steps) {
                if (byId.put(s.id(), s) != null) errors.add("Duplicate step id: " + s.id());
            }
            if (!byId.containsKey(startId)) errors.add("Missing start step: " + startId);

            for (Step s : steps) {
                // 2. Every action must exist in the catalog (no invented actions)
                ActionSpec spec = catalog.get(s.action());
                if (spec == null) errors.add("Unknown action '" + s.action() + "' in " + s.id());
                // 3. Destructive actions (wipe device, change pay) need a human approval
                else if (spec.destructive()) approvals.add(s.id());
                // 4. Every edge must point at a real step
                for (String n : s.next()) {
                    if (!byId.containsKey(n)) errors.add("Step " + s.id() + " points to missing " + n);
                }
            }

            // 5. No cycles: a cycle could run actions forever
            if (errors.isEmpty() && hasCycle(byId)) errors.add("Workflow contains a cycle");

            // 6. No orphans: unreachable steps usually mean the draft is wrong
            if (errors.isEmpty()) {
                Set<String> seen = reachable(startId, byId);
                for (String id : byId.keySet()) {
                    if (!seen.contains(id)) errors.add("Unreachable step: " + id);
                }
            }
            return new Result(errors.isEmpty(), errors, approvals);
        }

        // Iterative DFS with three colors: 0 = unvisited, 1 = on stack, 2 = done
        private boolean hasCycle(Map<String, Step> byId) {
            Map<String, Integer> color = new HashMap<>();
            for (String root : byId.keySet()) {
                if (color.getOrDefault(root, 0) != 0) continue;
                Deque<String> stack = new ArrayDeque<>();
                Deque<Iterator<String>> iters = new ArrayDeque<>();
                stack.push(root);
                iters.push(byId.get(root).next().iterator());
                color.put(root, 1);
                while (!stack.isEmpty()) {
                    Iterator<String> it = iters.peek();
                    if (it.hasNext()) {
                        String n = it.next();
                        int c = color.getOrDefault(n, 0);
                        if (c == 1) return true;          // back edge: cycle found
                        if (c == 0) {                     // descend into unvisited step
                            color.put(n, 1);
                            stack.push(n);
                            iters.push(byId.get(n).next().iterator());
                        }
                    } else {
                        color.put(stack.pop(), 2);        // all children done
                        iters.pop();
                    }
                }
            }
            return false;
        }

        // BFS from the start step
        private Set<String> reachable(String start, Map<String, Step> byId) {
            Set<String> seen = new HashSet<>(List.of(start));
            Deque<String> q = new ArrayDeque<>(List.of(start));
            while (!q.isEmpty()) {
                for (String n : byId.get(q.poll()).next()) {
                    if (seen.add(n)) q.add(n);
                }
            }
            return seen;
        }

        public static void main(String[] args) {
            Map<String, ActionSpec> catalog = Map.of(
                "notify_manager", new ActionSpec("notify_manager", false),
                "revoke_sso", new ActionSpec("revoke_sso", false),
                "wipe_laptop", new ActionSpec("wipe_laptop", true));
            WorkflowValidator v = new WorkflowValidator(catalog);

            // Offboarding draft: notify, revoke access, then wipe the laptop
            List<Step> ok = List.of(
                new Step("s1", "notify_manager", List.of("s2")),
                new Step("s2", "revoke_sso", List.of("s3")),
                new Step("s3", "wipe_laptop", List.of()));
            System.out.println(v.validate("s1", ok));   // publishable, s3 needs approval

            // Bad draft: invented action (the cycle check runs once the basics pass)
            List<Step> bad = List.of(
                new Step("a", "revoke_sso", List.of("b")),
                new Step("b", "delete_payroll", List.of("a")));
            System.out.println(v.validate("a", bad));   // not publishable: unknown action
        }
    }

How to talk through it

> The model drafts, deterministic code decides. I check the catalog first so the model can't invent actions, flag destructive steps for human approval, then check the graph shape: no cycles, no unreachable steps. Cycle detection is a three-color DFS, iterative so a deep workflow can't overflow the stack. Everything is O(steps plus edges). Next I'd add a permission check on the author and a dry run against last week's events.

## Questions to ask (pick two or three)

1.  "What are the team's biggest priorities for the next two quarters, and what would you want this person to own in the first six months?"
2.  "What's the hardest reliability problem in the workflow engine today? Is it fan-out, tenant isolation, connectors, or something else?"
3.  "Where does the team draw the line between deterministic steps and AI inside a workflow, and how are you evaluating the AI-assisted authoring?"
4.  "How do product teams add new triggers and actions today? Is it self-serve, or does it go through your team?"
5.  "How do you test changes that cascade across products, like how terminations propagate, before they reach customers?"
6.  "How does a Staff engineer on this team split time between hands-on work and cross-team direction?"
7.  "What did the strongest person you've hired onto this team do differently in their first ninety days?"

## Last-hour checklist

- Look up the interviewer on LinkedIn; adjust question 1 to their area.
- Re-read answers 01, 05 and 06 out loud once each, timed.
- Fill in: your Temporal and Go level (25), why now (04), compensation and location (27).
- Have the [system design prep](Rippling%20Staff%20Engineer%20System%20Design%20Interview%20Preparation.md) quick reference open in case they go deep on the engine.
- Water, quiet room, camera at eye level, notes in a second window.

## Details filled in

These were not confirmed in your notes. They're plausible, but adjust them to what's true before you say them.

- Round format (project deep dive inside the manager round) and interviewer (Automation Platform EM or director): inferred from candidate reports, not confirmed. No Rippling emails were found in your inbox.
- "Roughly a third" speed-up with coding agents and the non-idempotent retry story (23): same figures as your GM and Headway prep; keep them consistent.
- Observability-over-features disagreement with the "two days to an hour" result (19), launch-under-pressure story (21), and the SDK mentee (24): reused from your Headway and GM prep; not verified in the Expedia evidence.
- Why-now answer (04): generic and positive; replace with your real reason.
- All platform designs (versioning, fair scheduling, outbox, validator, dry run) are proposals, not descriptions of Rippling's systems.
- Rippling's in-office expectations: commonly reported, confirm with the recruiter.

## Sources

- Your [recruiter prep](Rippling%20Staff%20Workflows%20Platform%20Recruiter%20Preparation.md) (posting verified November 3: team scope, stack, leadership principles) and [system design prep](Rippling%20Staff%20Engineer%20System%20Design%20Interview%20Preparation.md) (company context, CTO interview, candidate reports).
- [Rippling AI: Built to Do the Work, Not Just Talk About It](https://rippling.com/blog/introducing-rippling-ai) (Rippling blog).
- Your [Headway](../Headway/Headway%20Hiring%20Manager%20Interview%20Preparation.md) and [GM](../GM/GM%20Hiring%20Manager%20Interview%20Preparation.md) hiring manager prep, for consistent stories.
- [Behavioral Questions](../../General%20Preparation/Behavioral%20Questions.md) and the Expedia project deep dives.
