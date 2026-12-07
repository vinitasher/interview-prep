# General Interview Questions

## Contents

- [General Interview Questions and Answers](#general-interview-questions-and-answers)
  - [How to use this document](#how-to-use-this-document)
  - [Introduction and background](#introduction-and-background)
  - [Motivation and fit](#motivation-and-fit)
  - [Self-evaluation](#self-evaluation)
  - [Behavioral: failures, conflict and decisions](#behavioral-failures-conflict-and-decisions)
  - [Behavioral: delivery and priorities](#behavioral-delivery-and-priorities)
  - [Behavioral: people and communication](#behavioral-people-and-communication)
  - [Staff and principal scope](#staff-and-principal-scope)
  - [Technical judgment](#technical-judgment)
  - [AI and agent roles](#ai-and-agent-roles)
  - [Closing the interview](#closing-the-interview)
  - [Fill in before relying on this document](#fill-in-before-relying-on-this-document)
  - [Public product references](#public-product-references)

Vinit Asher · For senior, staff and principal engineering roles · Not specific to any company

## How to use this document

This is the question bank to rehearse from for any employer. Use `Core_Interview_Prep.md` for positioning and your story bank, and `Initial Recruiter Screen Questions and Answers.docx` for logistics. Company documents sit on top of all three.

**How to read an answer:**

- **Highlighted words** are the ones to work into your reply. Use them as prompts rather than memorizing every sentence.
- **\[Square brackets\]** mark facts only you can supply. Fill them in before you use the answer.
- **Approach** means the answer describes how you would work, not something that happened. If asked “tell me about a time,” attach a real event or say you haven’t faced that exact situation.

**Rules that apply to every answer:**

- Say “I” for what you did and “we” for team results.
- Give the headline in about a minute, then stop and let them ask for more.
- Use a number only if you can state its source, time window and your share of it.
- Keep what shipped separate from what you measured, and both separate from what you proposed.
- If you don’t know a detail, say so. A confident detail that a reference contradicts does more harm than a gap.

**Answer shape for most questions:** situation, your decision, what you did, the result, what you do differently now.

------------------------------------------------------------------------

## Introduction and background

### Tell me about yourself

> Most recently, I was a **Principal Software Engineer at Expedia**, where I led architecture and development across our **agentic AI and engineering platforms**.
>
> My role spanned setting **technical strategy**, designing **scalable distributed systems**, staying **hands-on in the code**, and driving **alignment across multiple engineering and product teams**.
>
> One of my major initiatives was building a **suite of AI agents across Expedia, Hotels.com and Vrbo**, covering trip planning, search and customer service. Together, those agents contributed **over 50 million dollars in top-line impact** and **15 million dollars in cost savings**.
>
> Beyond customer-facing products, a big part of my role was building **reusable foundations**. For example, I led the **AI evaluation platform** that's now used by **more than 10 engineering teams** to test and ship agents with confidence.
>
> What I enjoy most is spotting problems that several teams are solving on their own, and turning them into **platform capabilities** that speed everyone up while making systems more reliable and consistent. That's exactly the kind of work I'm looking to do next.

**Tailor it:** for AI roles, stay on agents and evaluation. For backend roles, lead with the Configuration Service and Oracle’s Java and Spring work. For platform roles, lead with adoption and developer experience.

### Walk me through your career

> I started with a **master’s in computer science** at UT Arlington, then joined **Oracle** in 2010. I worked on Service Bus tooling in Java and Spring, then the Mobile Backend-as-a-Service product, then **Oracle Digital Assistant**, where I built end-to-end testing tools for skills and assistants.
>
> I moved to **Expedia in 2020** because **\[your real reason\]**. I started on the **conversation platform**: Conversation Studio, the debugger, the Configuration Service and a micro-frontend platform. Then I moved into **generative AI**, including the WhatsApp assistant, and most recently **agent architecture and evaluation**.
>
> Each move took me closer to **production AI** while keeping the same theme: **reusable platforms and systems you can test**.

**Be ready for:** why you joined each company, your hardest decision there, and why you left. Prepare this oldest to newest as well as newest to oldest.

### Tell me about a recent project you’re proud of

> The evaluation SDK, partly because it started with my own mistake. I first built on **Kubernetes jobs and Spark**, the familiar pattern at Expedia. It worked for one agent, but as more squads came on, **setup friction and local development** became real problems.
>
> I **reversed my own decision** and designed a Python-native SDK that teams use in their own repositories. The platform provides **shared capabilities**, and teams **own their evaluation criteria**. Another team later got its whole suite running **from the documentation, without help from my team**. That’s when a platform **stops depending on its author**.

**Be ready for:** what specific friction engineers hit, and what you’d validate earlier.

### What did you personally own, and what did the team own?

> On the agent, **I implemented** the model-driven tool-selection workflow and **built the comparison pipeline**, and I **took part in** the gradual rollout. On the platform, **I designed** the Python SDK and implemented reusable evaluators, runners and typed configuration.
>
> **Other teams owned** the domain services and their own product-specific quality criteria. I keep **my implementation** separate from **the broader product outcome**.

### What impact did your work have?

> I’d separate three things. **What shipped:** shared evaluation in a production itinerary agent, with **eight scheduled suites and twelve online evaluators**. **What changed for other engineers:** another team could **onboard from the documentation**. **What we observed:** clear improvement in **conversation success and task completion** in comparison runs.
>
> I don’t attribute a business number to my change unless **a controlled comparison** supports it. On my next platform, I’d **define outcome metrics before the first commit**.

**Be ready for:** every number on your résumé. Know the source, window and your share, or don’t raise it.

------------------------------------------------------------------------

## Motivation and fit

### Why are you looking to leave?

> I’ve valued the work on **production AI and shared platforms** at Expedia. I’m exploring a change because **\[your real reason\]**. Next I want **\[the scope you want\]**, where I can **own a meaningful problem** and **stay hands-on**.

**Keep it:** forward-looking, one or two sentences, and never critical of Expedia.

### What are you looking for in your next role?

> Three things: **hands-on technical ownership**, a problem **important enough to justify a strong foundation**, and **close feedback from the people using the system**. I also want clarity on **what success looks like in the first six months**.

### Why do you want to work here?

> What interests me is **\[one concrete product or customer problem from the job description\]**. It connects to my work on **\[one relevant achievement\]**, because **\[the specific link\]**. I’d want to understand **where the team most needs ownership**.

**Fill in before every call.** A generic answer to this question is easy to spot.

### Do you want to be an individual contributor or a manager?

> My strongest fit is a **senior individual contributor** role where I **shape technical direction** and **stay close to implementation**. I enjoy helping engineers through design decisions. How does your organization **separate technical leadership from people management**?

### You’ve been a Principal. Why consider a Staff or Senior title?

> Titles don’t map directly between companies. I care more about **scope, ownership and expected influence**. I’d like to understand **how you level this role** and what it’s accountable for.

### You don’t have experience in our domain. Why should we consider you?

> I’d need to **learn the domain**, and I won’t pretend otherwise. What transfers is **building shared infrastructure**, **handling partial failure** and **making system behavior visible**. I’ve moved domains before, from enterprise middleware to consumer travel. I’d start with **the customer journey and the failures that matter most**, and validate designs with people who know the domain.

### Why should we hire you?

> Three things that don’t always come together. I’m **hands-on at the code level**. I think in **contracts and failure modes** across teams. And I’m **disciplined about evidence**: what shipped, what was measured and what actually caused a result. You’d get someone who can **take an ambiguous problem to a working system** that others can own.

### What would you do in your first 90 days?

*Approach.*

> **First month:** learn the domain, **trace one core flow end to end**, study **incidents and support patterns**, and **ship a small change** with the team.
>
> **Second month:** pick **one recurring problem** with product and engineering, **establish a baseline**, and agree on **a bounded improvement**.
>
> **Third month:** **ship it with clear operational ownership**, and help another engineer own part of it. I’d **understand the system before proposing a redesign**.

------------------------------------------------------------------------

## Self-evaluation

Some interviewers walk through your career and ask how you and others would rate you, then check the answers with references. Keep these consistent with each other. See `Companies/C3 AI/C3_AI_Self_Evaluation_Prep.md` for the longer version.

### What are your strengths?

> First, I build **shared platforms other teams adopt**. At Oracle, a console framework I built was adopted by other engineering groups, and at Expedia, another team onboarded to my evaluation SDK from the documentation.
>
> Second, I **make conversational systems testable**. I built testing tools for Oracle Digital Assistant before LLMs and evaluation infrastructure for LLM agents at Expedia.
>
> Third, I **debug from evidence**. When a recommendation used a stale hotel, I followed **traces, dependency behavior and API failures** to find where the old context was reused.

**Be ready for:** a second example of each.

### What are your weaknesses?

> I can **lean on familiar infrastructure**. I chose Kubernetes and Spark for our evaluation platform because I knew the pattern, and I **underweighted developer friction**. It cost us a redesign. Now I **validate early choices against the adopter experience** and **set a point to revisit them**.
>
> I’m also working on **making proposals easier for a mixed audience**. I **lead with the decision needed** and keep detail for those who want it. **\[Confirm this is true, and add a real example.\]**

**Be ready for:** when it last happened and what it cost.

### How would your manager describe you?

> They’d say **\[real wording from a review\]**. I expect they’d mention **ownership on ambiguous cross-team problems** and **care about correctness**. On what to improve, they’d say **\[real feedback\]**, and I’ve addressed that by **\[what you changed\]**.

**Don’t improvise this.** Ask your references beforehand.

### How would your colleagues describe you?

> **\[Use real feedback from peer reviews or messages.\]** I’d expect them to say my reviews focus on **semantics, failure modes and data integrity** rather than style, and that I’m **direct but focused on the system**.

### What feedback have you heard more than once?

> **\[Use the real pattern from your reviews.\]** Then say what you changed and how you know it’s working.

### Rate yourself from 1 to 10 as an engineer.

> **\[Your number\]**. I’m strong on **platform design, correctness and hands-on execution**. It isn’t a 10 because **\[a real gap, such as growing other engineers or working in a stack you haven’t used\]**.

### How have you grown in the last few years?

> I’ve moved from **building tools myself** toward **building platforms others can own**. The SDK redesign is the clearest example: success stopped meaning that my code worked and started meaning **another team could succeed without me**.

### What kind of work don’t you enjoy?

> Work measured by **activity instead of outcomes**, and **purely advisory roles** where I can’t build or be accountable for a result.

### What motivates you?

> Seeing **other teams depend on something I built**, and **making a system trustworthy** when it’s easy to make it merely impressive.

### What kind of manager brings out your best?

> One who gives me **a clear outcome, real autonomy and early pushback**, and shares **business context I can’t see from my seat**. In return, I **raise risks early** and I’m clear about what’s verified and what isn’t.

------------------------------------------------------------------------

## Behavioral: failures, conflict and decisions

### Tell me about a mistake you made.

> I chose **Kubernetes jobs and Spark** for our evaluation platform because it was an established pattern at Expedia. That was **my decision**. It worked for one agent, but I’d **underestimated setup friction and local execution** once more squads worked in parallel.
>
> I **revisited the requirements** and designed a Python-native SDK. My lesson: **validate familiar infrastructure against the developer’s actual workflow**, and revisit the decision as adoption grows.

### Tell me about a time you failed.

> I prototyped online evaluation and feedback correlation for a multi-agent trip-planning runtime, across three substantial pull requests. **None of them merged.** **\[Confirm why, for example the team’s priorities or an operational dependency.\]**
>
> The lesson I took: **get an adopter’s commitment and an owner before building**. A correct prototype that nobody adopts **isn’t an outcome**. With the itinerary planner, the integration reached production.

### Walk me through a production incident.

> Recommendations were using an earlier hotel after the traveler changed their selection. Slow adjustments were also reported, but the **correctness problem we confirmed** was **stale context**.
>
> I investigated **agent traces, dependency behavior and API failures** to find where the old hotel was reused. The fix moved context handling to **the latest confirmed selection**, with **a regression test for that transition**, and it went out through **a gradual rollout**.
>
> **\[State which steps you owned.\]** The lasting value was turning a real failure into **an explicit test**.

**Be ready for:** which trace exposed it, and what evidence allowed the rollout to continue.

### Tell me about a disagreement.

> Data and ML teams disagreed on whether to retrieve personalization **every turn** or **load it at conversation start**. I brought it back to **a customer scenario**: someone who usually likes museums but asks for outdoor activities today.
>
> That **separated two requirements**: **respecting current intent** and **how fresh stored preferences need to be**. We aligned on loading at conversation start with periodic refresh, and shipped **without per-turn retrieval**. I learned that **a shared customer scenario resolves disagreement** better than debating implementations.

**Be ready for:** the agreed freshness target and who owned the decision. Don’t guess if you can’t recall them.

### Tell me about a time you influenced people without authority.

> I make the right path **the easiest path**. Teams had their own evaluation runners, and I had no authority to mandate anything. So I built **a working reference**: I **migrated a production agent myself**, then provided documentation and a clear integration boundary.
>
> That moved the discussion from opinions to **what worked for an adopter**. When adoption is **cheaper than doing it your own way**, you don’t need a mandate.

### Tell me about working in ambiguity.

> “Is our agent quality good?” had no shared answer, because teams used different metrics. I started by **defining what we’d measure and at which layer**: requests, turns, tool calls and handoffs **have different denominators**.
>
> For the release question, I built **a comparison on the same simulated conversations**, scored on **conversation success and task completion**. **Making the criteria explicit** is usually the first real step. **\[Add your own detail from the cross-team measurement work if you can back it up.\]**

### Tell me about a difficult technical decision.

> Whether to build a **central evaluation service** or share **a library and contracts**. A service could centralize scheduling, but it brought **deployment, availability and on-call obligations**, and would pull product-specific logic into one place.
>
> I chose **shared contracts**. The tradeoff was **accepting some integration work per team** in exchange for **a smaller operational footprint**. I’d revisit that only if we **truly needed central scheduling or storage**.

### How do you decide with incomplete information?

> I ask **how reversible the decision is**. If it’s cheap to undo, I decide and **write down what would change my mind**. If it’s expensive to undo, I **gather more evidence first**.
>
> Choosing an SDK over a central service was **the cheaper, reversible bet**. My earlier Kubernetes and Spark choice taught me to also **set a point to revisit** early decisions.

### Tell me about a time you changed your mind.

> I started out thinking the evaluation platform needed **a heavyweight processing stack**. Real usage showed the bigger problem was **the developer’s workflow**. **The evidence from adopters changed my mind**, and I redesigned it. I also now **standardize contracts before frameworks**.

------------------------------------------------------------------------

## Behavioral: delivery and priorities

### How do you prioritize when everything is urgent?

> I rank by **customer and correctness risk**, then **what unblocks other teams**, then the roadmap. I make **the tradeoff visible**, so **nothing gets dropped silently**.
>
> For example, evaluation traffic was competing with production for shared model capacity, and a full platform solution had no committed date. I **shipped a client-side concurrency gate** as **an immediate mitigation** and kept the proper fix as a separate milestone.

**Be ready for:** the result. Your notes don’t include a measured reduction in rate-limit errors, so don’t claim one.

### Tell me about a tight deadline.

*Approach. Attach a real event if you have one.*

> I **align on the user outcome**, then **validate the remaining work and dependencies** with the engineers. I **identify the critical path** and propose **a meaningful smaller release** with checkpoints. If the commitment isn’t feasible, I **say so early** and name **the constraint that must change**.

### Tell me about a time you cut scope.

> On the release gate, I separated **the comparison contract** from **the privileged pull-request workflow**, which depended on security and CI infrastructure. The contract **shipped and was tested on its own**. The workflow became **a staged milestone with explicit acceptance criteria**. That let us deliver value **without pretending the whole system was finished**.

### How do you balance speed and quality?

> I separate **the correctness properties we must protect** from **the improvements we can stage**. Then I look for **the smallest complete outcome** that preserves those properties, and agree on **rollout criteria and stop conditions** before launch.

### How do you handle technical debt?

> I pay it down when it’s **slowing delivery, causing incidents or blocking the next feature**, and **attach it to feature work** where I can. I want **a measurable problem, an incremental path and a rollback**. Without those, it’s a rewrite with a nicer name.
>
> A cross-agent review once showed **duplicated identifiers and incompatible conventions**. I turned that into **a four-wave, reversible migration plan** rather than a rewrite. That plan is **a proposal, not a completed migration**.

### Tell me about delaying a release for the right reason.

> We delayed a release by about two weeks to migrate part of the stack to LangGraph, for **observability, tracing, state management and clearer workflow transitions**. **\[Add the original limitation, the alternative, your role and who accepted the tradeoff. Without those, choose another story.\]**

### How do you roll out a risky change?

> I agree on **compatibility and acceptance criteria**, start with **a representative adopter**, and expand only when **the evidence supports it**. For the agent workflow, that meant **a common-dataset comparison** before **a gradual production rollout**. I also check **what can actually be reverted**, because state and data changes can make a code rollback insufficient.

------------------------------------------------------------------------

## Behavioral: people and communication

### How do you mentor engineers?

> **Standard answer:** use [Mentorship](Mentorship.md): how you think about it (five principles), the time it didn't go well, and what helped. If they ask what else you do for the team, follow with [Improving the Team Day to Day](Improving%20the%20Team%20Day%20to%20Day.md#recommended-consolidated-answer).

> I **transfer decision-making, not just tasks**. I start with **a bounded piece of ownership**, explain **constraints and alternatives**, pair early, then move **from author to reviewer**. Growth means they can **make and explain the next decision independently**.
>
> For example, on the evaluation platform I gave a mid-level engineer ownership of releases, paired on their first evaluator and moved from author to reviewer; within about three months they ran releases and judge calibration reviews on their own.

The full answers, including the time it didn't go well, are in [Mentorship](Mentorship.md).

### Tell me about giving difficult feedback.

> In design reviews, I keep it about **the system, not the person**. Instead of “this is wrong,” I **walk through a concrete failure scenario**: two requests, this order, this bad state. I also **separate blocking issues from preferences**. **\[Add a real instance: the person’s role, what you raised and what changed.\]**

### Tell me about critical feedback you received.

> **\[Use a real instance.\]** Structure it as: what I heard, why it stung or surprised me, what I changed, and how I know it worked.

### Tell me about working with a difficult colleague.

> **\[Use a real event, or say you can’t recall a serious conflict and use the personalization disagreement.\]** My approach is to **assume they’re solving a real constraint** and **ask what it would cost them to agree**. That’s usually where the real issue is. I don’t speak badly of the person.

### How do you explain technical work to non-technical people?

> I **lead with the user problem and the decision needed**. For example: “An AI travel assistant can sound confident and still do the wrong thing. My work helps the team **check what it actually did**, and **find where it went wrong**.” Detail is there for those who ask.

### How do you communicate bad news or uncertainty?

> I **lead with user impact and the decision needed**, then **separate confirmed facts from hypotheses**. During an incident, I share **affected behavior, current mitigation, owner and next checkpoint**. When evidence changes an estimate, I **correct it early**.

### Tell me about going beyond your role.

> **\[Choose an example you can back up.\]** One option is the cross-agent review: nobody asked me to compare how the runtimes consumed shared data, but I noticed the same work being repeated, and I **turned a vague concern into specific findings** and a staged plan.

### How do you learn a new technology quickly?

> I **build something real with it right away** and **read the source when the docs run out**. I learned agent protocols and graph orchestration by building against real agents, which **forced me to understand each framework’s actual contract**. Then I **write it down for the next person**.

### How do you use AI coding tools?

> I use **\[the tools you actually use\]** for **\[real tasks\]**. I treat the output as **a draft I’m accountable for**: I **give it bounded context**, **run and review the result**, and **verify against tests**. **\[Add one real example.\]**

------------------------------------------------------------------------

## Staff and principal scope

### What makes someone effective at Staff or Principal level?

> They **find a recurring problem across teams**, **define a clear boundary for the shared part**, and **stay involved until there’s a working integration**. For our evaluation platform, the key decision was **sharing contracts without forcing every agent into one runtime**, while I still contributed directly to the implementation.

### How do you stay hands-on while leading across teams?

> I write **the riskiest pieces and the first working integration** myself, and I **hand off the rest with clear contracts**. I stay close to code because **I make better decisions from there**. I know I’ve done it well when **others can change the system without me**.

### How do you set technical direction across teams?

> I start from **a shared problem** and **make the competing constraints explicit**. I write down **the boundary and the rejected alternatives**, then **prove it with a working reference**. Direction sticks when teams **can see why, and can adopt it incrementally**.

### How do you build shared infrastructure without taking ownership from teams?

> I **share contracts before services**. On the evaluation SDK, the platform provided reusable evaluators, runners and typed configuration, while teams **kept their product-specific criteria**. A mandatory service would have become **a bottleneck** and forced **one runtime** on everyone.

### When should something become a shared platform?

> When **the need repeats**, **the interface is stable** and **someone can own its operation**. Otherwise a small local solution is better. Domain criteria should **stay with the teams that understand them**.

### How do you know a platform is working?

*Approach.*

> **A first successful run**, then **sustained use**, **decisions informed by its results**, and **support burden**. A team’s trial **isn’t the same as repeat use**, so I’d measure them separately.

### How do you raise engineering standards?

> Through **working examples, not memos**. I focus reviews on **semantics, concurrency, data integrity and failure isolation**, and **back standards with reference implementations** so they’re adoptable, not just advisory.

------------------------------------------------------------------------

## Technical judgment

These usually come up as follow-ups in hiring manager and design rounds.

### How do you approach a system design question?

*Approach.*

> I **clarify requirements and invariants** first, then **entities, keys and access patterns**, **APIs and idempotency**, **transactions and concurrency**, and **failure handling**. I address **scale last**, once the core model is right. I also **state the failure modes** and **the unknown-outcome case** before I’m asked.

### How do you handle a timeout on a write?

> **A timeout is an unknown outcome**, not a failure. I persist **a request identity**, use **an idempotency key** bound to the caller and request, and **reconcile before retrying** something that may have committed. If needed, I return **a clear pending status**. A local record alone **can’t make an external operation exactly once**.

### How do you design retries?

> I have **one retry owner**, because layered retries multiply load. I use **capped backoff with jitter**, **deadline budgets** and **retries only for operations that are safe to repeat**. I also **distinguish failure classes**, since a validation error shouldn’t be retried at all.

### How do you handle duplicate and out-of-order events?

> **Stable event identity** for deduplication, **versions or sequence numbers** for ordering, and **idempotent consumers**. An older event **must not overwrite newer state**, and a timestamp alone may not establish order. I also **quarantine invalid payloads**, **alert on lag** and **reconcile with the source of truth**.

### How do you publish an event reliably after a database write?

> I avoid **write-then-publish**, because a crash between the two loses the event. I’d use **an outbox or change data capture**, so the event is tied to the commit, and consumers **handle duplicates**.

### How do you ship a breaking change to a shared library?

> First I **find who’s affected and which versions they run**. I found **version skew** across teams using a shared AI gateway library and defined **an incremental rollout contract**, so changes didn’t need **synchronized releases**. I add new behavior **alongside the old**, **deprecate with a timeline**, and provide **a migration guide and contract tests**. I retire the old path once **usage shows it’s safe**.

### When would you choose a service over a library?

> A library when you can **share behavior without runtime ownership**. A service when you need **one authoritative owner of state or semantics**, or a fix must reach everyone **without waiting for upgrades**. The cost of a service is **availability, deployment and on-call**.

### How do you find a performance problem?

> **Measure before changing anything.** I find **which dependency saturates**, and look at **tail latency per layer** rather than a service average. I **remove repeated work first**, then address **concurrency and capacity**. Per-node instrumentation has turned one vague latency number into a specific target for me.

### What do you monitor in production?

> **User-visible outcomes first**, then **latency percentiles, error classes, saturation and dependency health**, with **correlation IDs across layers**. Every number needs **a clear denominator**, and **missing data is unknown, not zero**. I tie alerts to **SLOs and error budgets**.

### How do you test a system beyond the happy path?

> I build **a scenario matrix** covering **conflicts, stale reads, duplicates and timeouts after commit**, and add **concurrency and fault-injection tests**. Every real incident becomes **a regression test for that transition**.

------------------------------------------------------------------------

## AI and agent roles

Use these only when the role involves AI. `Companies/C3 AI/C3_AI_Agent_Architecture_Prep.md` and your Expedia guide go much deeper.

### When would you use an agent instead of a workflow?

> **Start deterministic.** I add a bounded model-tool loop only where **results change the next action**, and it has to **earn its extra latency, cost and debugging complexity**. On our travel agent, fixed workflows struggled with **open-ended requests and references across turns**, which justified the change.

### How do you know an agent improved?

> I run **both versions on the same conversations**, score **conversation success and task completion**, and **inspect failure categories** rather than trusting an average. **A missing result is never a pass.** I treat offline results and production feedback as **separate kinds of evidence**.

### How do you evaluate with LLM judges?

> I **calibrate against human labels**, using **a confusion matrix, precision and recall**, and **pin judge versions**. A judge stays **report-only** until it earns the right to block. Where possible, I prefer **deterministic checks**.

### How do you manage agent memory?

> I keep three classes separate: **conversation state**, **optional preferences** and **system-of-record facts**. Preferences can **fail independently and time out**, so a memory problem **degrades the answer without breaking it**. Current intent **overrides stored preferences**.

### How do you keep an agent safe?

> **Controls in code, not just prompts**: **scoped tool permissions**, **authorization at the receiving service**, and **human approval for irreversible actions**. I treat tool output as **untrusted input**, because of prompt injection.

------------------------------------------------------------------------

## Closing the interview

### Do you have any questions for us?

Pick three, and always have at least one about the actual work:

1.  What is the most important problem this person should solve in the first six months?
2.  How much of the role is hands-on implementation versus architecture and coordination?
3.  How are technical decisions made across teams, and who owns the final call?
4.  How is level determined, and how does this scope compare with your staff or principal expectations?
5.  Where have recent incidents or delivery problems come from?
6.  What will the next interview stage assess?

### What are your compensation expectations?

> I’d like to **understand the scope and level first**. Could you share **the range for this role**, and **how bonus and equity are structured**?

**If pressed:** “For this scope, I’m targeting **\[your researched range\]**.” Decide your real target and minimum beforehand.

### Are you interviewing elsewhere? What’s your timeline?

> I’m **\[your real status\]**, and my timeline is **\[your real timeline\]**. This role interests me because **\[specific reason\]**.

**Don’t invent** competing offers or deadlines.

### Is there anything else we should know?

> I’d summarize my fit this way: **\[one sentence linking your strongest story to their biggest need\]**. Is there anything in my background you’d like me to clarify?

------------------------------------------------------------------------

## Fill in before relying on this document

These blanks recur throughout. Filling each one once fixes every answer that uses it.

| Item                                                     | Used in                        |
|----------------------------------------------------------|--------------------------------|
| A real mentoring example                                 | Mentoring, growth, staff scope |
| Your real reason for leaving and why you joined Expedia  | Why leave, career walkthrough  |
| Real review wording from your manager and peers          | Self-evaluation                |
| One real instance of giving and receiving hard feedback  | People and communication       |
| What you personally owned in the stale-hotel incident    | Production incident            |
| Why the unmerged trip-planning pull requests didn’t land | Failure                        |
| The AI tools you actually use, with one example          | AI coding tools                |
| Your compensation target, minimum, timeline and status   | Closing                        |
| Source, time window and your share of each résumé number | Impact and all follow-ups      |

## Public product references

- [Expedia trip planning — public product context](https://www.expedia.com/why/trip-planning). Related product context for the itinerary-planning story; not proof of the agent backend or evaluation SDK.
- [Expedia Ask Filter — related Expedia product context](https://www.expedia.com/product/ask-filter/). AI Filters and Property Q&A; no claim of personal ownership or contribution.

These pages provide public product context. They do not establish personal authorship, evaluation SDK implementation, backend architecture or performance results. The shared evaluation SDK was built in private repositories; direct contribution evidence remains separate.
