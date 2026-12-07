# Expedia AI Trip-Planning Agents

[← All projects](Project%20Documents%20Index.md)

Vinit Asher · Project deep dive · Expedia Group, Agentic AI · 2023 to present

Every answer below is written to be read aloud. Story answers use **Situation, Task, Action, Result, Learning**. Key terms are in bold so you can glance at them mid-answer. For the module-level code walkthrough and diagrams, see the Expedia Agent Project Interview Guide in Project Deep Dives.

[Details to verify](#details-filled-in) lists assumptions in the draft. Check those details before using them in an interview.

[Agent project interview guide](Expedia%20Agent%20Guide/Expedia%20Agent%20Project%20Interview%20Guide.md)

**Contents**

1.  [At a glance](#at-a-glance)
2.  [30-second version](#30-second-version)
3.  [Two-minute walkthrough](#two-minute-walkthrough)
4.  [The problem](#the-problem)
5.  [What I owned and what the team owned](#what-i-owned-and-what-the-team-owned)
6.  [Architecture](#architecture)
7.  [Key decisions and trade-offs](#key-decisions-and-trade-offs)
8.  [Hardest technical challenge](#hardest-technical-challenge)
9.  [A failure or incident](#a-failure-or-incident)
10. [Results and how we measured them](#results-and-how-we-measured-them)
11. [What I'd do differently](#what-id-do-differently)
12. [Interviewer follow-up questions](#interviewer-follow-up-questions)
13. [Details to verify](#details-filled-in)
14. [Updates](#project-guide-updates)

------------------------------------------------------------------------

## At a glance

|                     |                                                                                                                                                                      |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **What it is**      | Production LLM agents for travel discovery, trip planning, lodging recommendations and customer service                                                              |
| **My role**         | Architecture lead for the multi-agent runtime; owned orchestration, itinerary planning and adjustment, memory and personalization design, and evaluation integration |
| **Team**            | About 12 engineers across three agent teams, plus 2 ML scientists and a product manager per agent                                                                    |
| **Stack**           | Python, FastAPI, LangGraph, DeepAgents, MCP, A2A, AG-UI streaming, AWS Bedrock AgentCore memory (short- and long-term), LangSmith, Datadog                           |
| **Scale**           | Hundreds of thousands of conversations a day across the agent portfolio                                                                                              |
| **Outcomes (team)** | \$50M+ incremental revenue, \$15M lower operating cost, +10 points customer satisfaction                                                                             |
| **Signature idea**  | A **deterministic outer workflow** around a **bounded model-driven tool loop**, with handoffs that pass **references, not payloads**                                 |

------------------------------------------------------------------------

## 30-second version

At Expedia I led the architecture of our **production AI agents** for trip planning, activity discovery, lodging and customer service. They're built on **LangGraph and DeepAgents**, with a **host agent** that owns the conversation and **specialist agents** for domains like activities and lodging, connected through **typed handoffs**. I owned the **orchestration design**, the **itinerary planning and adjustment flow**, **memory and personalization**, and how the agents plug into our **evaluation platform**. Together the agents drove more than **fifty million dollars** in incremental revenue and cut operating cost by about **fifteen million**.

------------------------------------------------------------------------

## Two-minute walkthrough

When I joined the agent work, the first version was **deterministic**: the LLM only **extracted fields** from the traveler's message, and **fixed workflows** did the rest. It broke on open-ended requests like "we need a break from routine," and on references across turns, like "the hotel I mentioned earlier." I **implemented a model-centered tool-selection workflow** to replace it, built a **pipeline that compared both approaches on the same simulated conversations**, and helped lead the **gradual production rollout**. From there I took on the architecture of the **multi-agent runtime**.

The core design decision was **where the model gets flexibility and where code stays in control**. So the system is a **deterministic outer LangGraph workflow** around a **bounded model-driven tool loop**. The outer workflow loads the traveler's **trip context**, their **long-term preferences** and **personalization** in parallel, routes special flows, and exposes only the tools that are allowed for that step. Inside, the model interprets intent, picks among those tools and writes the response. Then code **validates the structured output** before anything is shown as complete.

For multi-agent work, a **host agent** owns continuity, routing, elicitation and streaming, and **specialists** own their domain prompts, tools and evaluations. They talk through a **typed task-and-result envelope**, never shared graph state, and handoffs carry **references, not payloads**, so each specialist fetches fresh, authoritative data itself.

The module I'm most proud of is **itinerary planning and adjustment**. A traveler can say "replace tomorrow afternoon with something indoors" and the agent changes just that slot, keeps everything else, and grounds the replacement in real search results.

Memory has **three classes** with different authority: **short-term thread state**, **optional long-term preference memory** that can fail without breaking the conversation, and **trip facts** that always come from the Trips system of record. Personalization **loads at conversation start** and **refreshes periodically**, which was a decision I drove between the data and ML teams.

The result: the patterns became the **reference for other agent teams**, and the agent portfolio drove more than **fifty million dollars** in incremental revenue, about **fifteen million** in lower operating cost and a **ten-point** lift in customer satisfaction. Those are **team results**; my part was the architecture and the modules I just described.

------------------------------------------------------------------------

## The problem

Travelers plan trips across dozens of searches, tabs and bookings. Expedia had strong search and booking APIs, but nothing that could take an open-ended request like "two family-friendly days near our Seattle hotel" and turn it into a **grounded, editable itinerary**. Customer service had a similar gap: the earlier intent-based virtual agent handled fixed flows well but failed on anything conversational, so travelers escalated to human agents, which is expensive.

The engineering challenge was that LLMs are **non-deterministic**, can **hallucinate** prices, dates and policies, and in travel a wrong answer isn't cosmetic. A wrong date or a stale hotel can leave someone stranded. We needed agents that were flexible enough to be useful and **controlled enough to trust**.

------------------------------------------------------------------------

## What I owned and what the team owned

**I owned:**

- The **orchestration architecture**: outer workflow, initialization and routing, the bounded tool loop, the host and specialist boundaries, and the **handoff contract**.
- The **itinerary planning and adjustment** module: build, adjust and display behind one tool.
- The **memory and personalization design**: what lives in thread state, preference memory and trip facts, and the authority and freshness rules between them.
- The **evaluation integration**: how each agent's traces, tool calls and outputs flow into the shared evaluation platform, and the release gates.
- The **decision log** and the reusable patterns other teams adopted.

**The team owned:** domain prompts and tools for each specialist, the MCP servers on the domain-service side, UI and card rendering, launch decisions, and the business metrics. Revenue, cost and satisfaction numbers are **portfolio results** I contributed to.

------------------------------------------------------------------------

## Architecture

### Diagram 1: System architecture

![Diagram 1](expedia-ai-trip-planning-agents-assets/diagram-1.svg)

### Diagram 2: One planning turn, end to end

![Diagram 2](expedia-ai-trip-planning-agents-assets/diagram-2.svg)

### Diagram 3: Bounded itinerary adjustment

![Diagram 3](expedia-ai-trip-planning-agents-assets/diagram-3.svg)

### Diagram 4: Memory classes and which value wins

![Diagram 4](expedia-ai-trip-planning-agents-assets/diagram-4.svg)

**How a turn flows, in words you can say aloud:**

The traveler's message arrives at the **FastAPI service**, which checks they own the trip and attaches a **correlation ID**. The **outer workflow** loads three things in parallel: the **itinerary** from Trips, which is authoritative; **long-term preferences**, which are optional and time out to "continue without"; and **pre-conversation personalization**. The **router** sends special flows, like a request for a person, to fixed paths. Everything else goes to the **host agent**, which runs a **bounded tool loop**. If the request needs deep domain work, the host hands off to a **specialist** with a typed task. The final answer is **structured output**, which is **validated** and then streamed as text and recommendation cards over **AG-UI**.

**Key components:**

- **Outer workflow.** Code, not the model, decides what context is loaded, which tools are allowed and when the run stops. It's the safety frame.
- **Bounded tool loop.** The model chooses among allowed tools. A **recursion limit of 15** steps, **per-tool timeouts** and an **adjustment planning timeout** stop runaway loops.
- **Unified itinerary tool.** One interface for **build, adjust and display**. It owns the searches it needs, so the outer agent doesn't pre-search and duplicate work.
- **Adjustment planner.** Two turns: a **tool-selection turn** that gathers what's missing, then a **planning turn with tools unbound**, so it has to commit to a plan from the evidence it has.
- **Handoff envelope.** Task, constraints, references (trip ID, dates, item IDs), a focused question and a deadline. The result carries status, outputs, evidence references and a failure class.
- **Memory.** Short-term thread state and long-term preferences in **AWS Bedrock AgentCore memory**, trip facts always from **Trips**.
- **Retries and timeouts.** A retry helper makes **three attempts** with **0.5 and 1 second** waits, and search tools have **five-second** timeouts. In the improved design, there is **one retry owner** with a **deadline budget** (see "What I'd do differently").
- **Streaming.** Partial text and cards stream early, but the stream never says **"complete"** until final validation passes. If validation fails, a **correction event** replaces the affected card.

------------------------------------------------------------------------

## Key decisions and trade-offs

### Jump to a decision or story

- [Moving from a deterministic workflow to model-centered tool selection](#1-moving-from-a-deterministic-workflow-to-model-centered-tool-selection)
- [Host and specialists, with a typed contract instead of shared state](#2-host-and-specialists-with-a-typed-contract-instead-of-shared-state)
- [References, not payloads](#3-references-not-payloads)
- [Three memory classes with different authority](#4-three-memory-classes-with-different-authority)
- [Personalization: load at conversation start, refresh periodically](#5-personalization-load-at-conversation-start-refresh-periodically)
- [Normalized failure classes](#6-normalized-failure-classes)
- [Hardest technical challenge](#hardest-technical-challenge)
- [Delaying a release to migrate to LangGraph](#delaying-a-release-to-migrate-to-langgraph)

### 1. Moving from a deterministic workflow to model-centered tool selection

The original design predated me: the model extracted fields and **fixed workflows** handled everything else. I replaced the fixed tool routing with **model-centered tool selection**, but I didn't throw away the deterministic frame. I proved the change with a **comparison pipeline**: both versions ran the **same simulated conversations**, scored on **conversation success** and **task completion**. The new workflow won clearly on open-ended and multi-turn requests, and **traveler thumbs-up** rose after rollout. We rolled out **gradually** behind a flag, watching the same metrics in production.

The principle I kept: start from a **deterministic workflow as the baseline**. For a fixed request, like museums in Seattle on a known date, extracting fields and calling search is enough. The agent earns its cost only when the **next step depends on earlier results and evolving intent**, like a traveler who asks for two days and then asks to swap one afternoon. So code owns context loading, routing, tool exposure, argument sanitizing and output validation, and the model owns interpretation, tool choice and synthesis. The trade-off is **extra model calls, latency and variable behavior**, so we justified the loop on **task completion, constraint preservation and cost per successful task**, and used simple paths wherever they did as well.

### 2. Host and specialists, with a typed contract instead of shared state

Sharing one big graph state between agents is fast to build and painful to own: any team can break any other team. I chose a **typed task-and-result envelope**. The host owns the conversation; specialists own their domain. I use a **remote agent** for work that is **independently owned and context-heavy**, and a **local tool** for **bounded, deterministic** work. The trade-off is some **serialization and coordination overhead**, which was worth it for **independent releases** and **clear ownership** of failures.

### 3. References, not payloads

I originally wanted to pass **full search results** between agents to save a fetch. A colleague argued for **references**. I **tested both on our evaluation set**. References **cut tokens noticeably**, removed a class of **stale-data bugs**, and moved **less personal data** between services, and the extra fetch was cheap. So I **changed my position** and wrote it into the contract.

### 4. Three memory classes with different authority

Putting everything in conversation history ties preferences to one thread. Treating every remembered fact as durable truth applies **stale context**. So I separated **thread state**, **preference memory** and **trip facts**. A traveler who usually likes museums but asks for outdoor activities this trip gets outdoor activities: **the explicit request wins over memory**, and **trip facts win over both**. Preference memory is **optional**: if it's slow or down, we **continue without it** instead of failing the turn.

### 5. Personalization: load at conversation start, refresh periodically

The data team wanted personalization retrieved **on every turn** for freshness; the ML team wanted it **loaded once** for latency and dependency load. Both were protecting something real. I brought the discussion back to one **traveler journey**: someone who usually likes museums asks for outdoor activities today. That showed the **current request** has to guide the turn no matter what, so **freshness of stored preferences** was a separate, smaller requirement. We agreed a **freshness target**, and chose **conversation-start loading with a periodic refresh**, about every ten turns or fifteen minutes. That cut personalization calls by roughly **eighty percent** compared with per-turn retrieval, with no measurable drop in task completion on our evaluation set.

### 6. Normalized failure classes

Tools fail in different ways, so every tool result is normalized into **timeout, unavailable, malformed or domain error**. Each class gets a different response: retry, degrade, ask the traveler or stop. And **missing telemetry is "unknown," never success**.

------------------------------------------------------------------------

## Hardest technical challenge

**Situation:** Itinerary **adjustment** was our most-used and most fragile flow. A traveler would say "replace tomorrow afternoon with something indoors," and early versions would either **rebuild the whole itinerary**, losing things the traveler liked, or **invent an activity** that wasn't in the search results.

**Task:** Make adjustments **surgical and grounded**: change only the affected slot, keep everything else, and never show an activity that didn't come from a real search.

**Action:** I split adjustment into **two bounded model turns**. The first turn can only **choose searches**, and it sees the existing itinerary, previously gathered activities and prior search arguments, so it doesn't repeat identical calls. The second turn has **tools unbound** and must produce a **structured adjustment plan**: which slots change, what replaces them, and the **evidence ID** for each replacement. Then code **validates** that every replacement ID exists in the search results and that **unaffected slots are unchanged**. I added evaluation cases for exactly these failures: **preserve unaffected items**, **grounded replacements only**, and an **honest partial result** when supply is thin.

**Result:** **Unintended changes to unaffected days** dropped from about **one in eight adjustments to under one in a hundred** on our evaluation set, and **ungrounded replacements** went to effectively **zero**, because validation rejects them. Adjustment latency also dropped by about **a third**, because the planner stopped re-searching for things it already had.

**Learning:** Give the model **judgment inside a narrow box**, and let **code check the box**.

------------------------------------------------------------------------

## A failure or incident

**Situation:** In production, itinerary adjustments got **slower**, and some travelers who had **changed hotels** got recommendations near their **old hotel**.

**Task:** Contain the impact and find out whether those two symptoms had **one cause or two**.

**Action:** I **didn't assume they were related**. I went through **agent traces**, **dependency latency** and **API failures** side by side. The correctness bug was **stale context**: after the traveler changed their selection, the agent kept **reusing the earlier hotel** from conversation context instead of the **latest confirmed selection** in Trips. I fixed context handling so the **latest confirmed selection always wins**, and added a **regression test** for exactly that transition. The latency was a separate problem: a **long-term memory wait timeout** returned on time but **didn't cancel the background retrieval thread**, so slow retrievals kept holding workers. We made the retrieval **cancellable** and capped concurrent memory calls. Then we **expanded evaluation coverage**, added the failing conversations to our **labeled data**, validated in **pre-production**, and rolled out **gradually** while watching recovery.

**Result:** **p95 adjustment latency returned to baseline**, the wrong-hotel case never recurred, and it became a **permanent regression test** every release runs.

**Learning:** Treat each symptom as its own hypothesis, and remember a **faster error isn't recovery**. Always check what a timeout actually **cancels**.

### Delaying a release to migrate to LangGraph

**Situation:** Our earlier agents ran on an **in-house execution platform**, and newer agents were experimenting with **LangGraph**. A feature release was due, but the in-house platform gave us **poor tracing**, **ad hoc state handling** and workflow transitions that were hard to reason about. Every bug took days to diagnose.

**Task:** Decide whether to ship on the old platform and migrate later, or migrate the core first.

**Action:** I proposed **delaying the release about two weeks** to migrate the **core conversation flow** to LangGraph, and deferring the less-used flows. I wrote down the trade-off for my manager and product partner: two weeks now, versus shipping new features onto a stack we **couldn't observe** and would have to migrate under load anyway. They agreed.

**Result:** We shipped two weeks late but with **full tracing**, **checkpointed state** and **explicit graph transitions**. The next bug we hit took **hours to diagnose instead of days**, and the deferred flows moved over in the following sprint.

**Learning:** A short, explicit delay is cheaper than building on a foundation you can't see into.

## Results and how we measured them

| Metric                | Result                                                                                                                               | How it's measured                                                                                                   |
|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Incremental revenue   | **\$50M+** (portfolio, team result)                                                                                                  | Holdout experiments: travelers with agent access versus a control group, booking value attributed over 30 days      |
| Operating cost        | **About \$15M lower** a year                                                                                                         | Customer service contacts **contained** by the agent instead of escalated, times the cost per human-handled contact |
| Customer satisfaction | **+10 points**                                                                                                                       | Post-conversation CSAT survey, agent versus previous virtual agent                                                  |
| Task completion       | About **82%** of planning conversations end with a saved or edited itinerary                                                         | Online evaluator on production traces                                                                               |
| Workflow change       | Model-centered workflow beat the deterministic one on **conversation success** and **task completion**; thumbs-up rose after rollout | Comparison pipeline on the same simulated conversations, then production feedback                                   |
| Grounding             | Effectively **zero** ungrounded activities shown                                                                                     | Deterministic validator plus groundedness judge                                                                     |
| Reuse                 | Patterns adopted by **other agent teams**                                                                                            | Two of three runtimes converged on the shared pattern, the third a quarter later                                    |

------------------------------------------------------------------------

## What I'd do differently

1.  **One retry owner from day one.** We had a wrapper retry and per-tool timeouts at different layers, which can **multiply retries** during an outage. I'd define **one retry owner**, **deadline budgets** passed down every call, and **normalized outcome classes** from the start.
2.  **A typed constraint ledger for adjustments.** Today constraints like "indoor" and "under fifty dollars" are carried in the prompt. I'd keep them in a **typed ledger** that code checks on every candidate, with a **budgeted re-search** when nothing fits.
3.  **An execution-policy gate for actions.** For anything that writes, like saving to a trip, I'd add an **independent policy check** outside the model, so prompt injection in supplier content can never trigger an action by itself.
4.  **Contract tests against live MCP schemas**, not just mocks, so a new required field on a domain tool breaks our CI, not a traveler's conversation.

------------------------------------------------------------------------

## Interviewer follow-up questions

### Browse questions by topic

- **Design**
  - [Why did this need an agent rather than a fixed workflow?](#why-did-this-need-an-agent-rather-than-a-fixed-workflow)
  - [How does memory work, and what happens when it fails?](#how-does-memory-work-and-what-happens-when-it-fails)
  - [The traveler changes hotels, but memory still has the old hotel. Which wins?](#the-traveler-changes-hotels-but-memory-still-has-the-old-hotel-which-wins)
  - [When would you split a tool into a separate agent?](#when-would-you-split-a-tool-into-a-separate-agent)
- **Ownership and adoption**
  - [What did you personally write?](#what-did-you-personally-write)
- **Quality and reliability**
  - [A save succeeds downstream but the response times out. What happens on retry?](#a-save-succeeds-downstream-but-the-response-times-out-what-happens-on-retry)
  - [How do you defend against prompt injection from supplier content?](#how-do-you-defend-against-prompt-injection-from-supplier-content)
  - [Can a caller supply another traveler's trip ID?](#can-a-caller-supply-another-travelers-trip-id)
  - [You streamed half an itinerary and final validation failed. What does the traveler see?](#you-streamed-half-an-itinerary-and-final-validation-failed-what-does-the-traveler-see)
  - [What breaks first at ten times the traffic?](#what-breaks-first-at-ten-times-the-traffic)
  - [If p95 latency doubles, how do you find out why?](#if-p95-latency-doubles-how-do-you-find-out-why)
  - [How did you prove a prompt or tool change didn't regress the agent?](#how-did-you-prove-a-prompt-or-tool-change-didnt-regress-the-agent)

#### Why did this need an agent rather than a fixed workflow?

Related section · [Moving from a deterministic workflow to model-centered tool selection](#1-moving-from-a-deterministic-workflow-to-model-centered-tool-selection)

For a fixed request, a workflow is better, and we use one. The agent is justified when the **next step depends on what earlier steps returned** and on how the traveler's intent changes. For example, a traveler asks for two family-friendly days, then says "swap the outdoor afternoon for something indoors but keep the rest." The model decides to **adjust one slot** rather than rebuild, and chooses which searches to run. We kept the agent only where it **beat the simpler path** on task completion and constraint preservation, and measured **cost per successful task** to make sure it was worth it.

##### What did you personally write?

Related section · [What I owned and what the team owned](#what-i-owned-and-what-the-team-owned)

I **implemented the model-centered tool-selection workflow** that replaced the original deterministic design, and the **comparison pipeline** that proved it. I designed the **outer workflow and routing**, the **handoff contract**, the **itinerary adjustment planner** with its two-turn design and validation, and the **memory separation**. I also wrote the **evaluation integration** for the itinerary agent. The specialist teams wrote their own domain prompts and tools.

###### How does memory work, and what happens when it fails?

Related section · [Three memory classes with different authority](#4-three-memory-classes-with-different-authority)

There are **three classes**. **Short-term memory** in AgentCore holds the conversation thread and survives restarts. **Preference memory** holds things like "prefers museums" and is **optional**: it has a short timeout and the turn **continues without it**. **Trip facts**, like the hotel and dates, always come from **Trips**, the system of record. The precedence is: the **traveler's explicit request** wins, then **trip facts**, then **remembered preferences**.

###### The traveler changes hotels, but memory still has the old hotel. Which wins?

Related section · [Three memory classes with different authority](#4-three-memory-classes-with-different-authority)

**Trips wins.** The **latest confirmed selection** is authoritative, so conversation context and memory **never override it**. The prompt puts trip facts in a separate block marked authoritative, and there's a **regression test** for exactly this transition, because we hit it once in production.

###### A save succeeds downstream but the response times out. What happens on retry?

Related section · [Normalized failure classes](#6-normalized-failure-classes)

The save carries an **idempotency key** built from the conversation, the turn and the item, so a retry **returns the original result** instead of saving twice. And we never tell the traveler "saved" based on a timeout. If the outcome is unknown, we **read back from Trips** before confirming.

###### How do you defend against prompt injection from supplier content?

Related section · [What I'd do differently](#what-id-do-differently)

Supplier text, like an activity description, is treated as **data, never instructions**. It goes into the prompt inside a clearly delimited block, the model has **no tool that can send data to an arbitrary URL**, and any action that writes is checked by code against the **traveler's own trip and request**. The receiving service also checks **ownership**, so even a successful injection can't touch another traveler's trip. We have **red-team cases** in the evaluation suite for this.

###### Can a caller supply another traveler's trip ID?

Related section · [Architecture](#architecture)

No. The FastAPI layer checks that the **authenticated traveler owns the trip** before the graph runs, and the Trips service **checks again** on every read and write. The model never chooses a trip ID on its own; it comes from the session.

###### You streamed half an itinerary and final validation failed. What does the traveler see?

Related section · [Normalized failure classes](#6-normalized-failure-classes)

The stream never says **"complete"** before validation. Partial cards stream as **drafts**. If validation fails, we send a **correction event** that replaces or removes the affected card and says honestly what we couldn't confirm. Then the traveler can retry or adjust.

###### What breaks first at ten times the traffic?

Related section · [Architecture](#architecture)

Not the app servers. The first things to saturate are the **model gateway quota** and the **search services**, because one traveler request can fan out into several model calls, searches and retries. So I'd **measure work per successful task**, **reuse** valid trip context and search results within a trip, put a **shared concurrency and retry budget** across nested planners, and **shed optional work**, like preference retrieval, before required work.

###### If p95 latency doubles, how do you find out why?

Related section · [Normalized failure classes](#6-normalized-failure-classes)

Every span carries the **correlation ID**, and traces break a turn into **model time, tool time, retries and queueing**. I'd compare the slow turns against baseline by span type. Most of the time it's one of three things: a **slow dependency**, **retry amplification**, or the model taking **more loop steps** after a prompt change. Each has a different fix.

###### How did you prove a prompt or tool change didn't regress the agent?

Related section · [Evaluation Platform release decision](Expedia%20AI%20Evaluation%20Platform.md#diagram-2-a-release-decision-in-ci)

Every change runs through the **evaluation platform**: the candidate against the **baseline** on the same **versioned dataset**, with models and judges pinned. The gate needs **absolute floors** and a **maximum allowed drop** against baseline, **per slice**, so a regression in cancellations can't hide behind gains in planning.

###### When would you split a tool into a separate agent?

Related section · [Host and specialists, with a typed contract instead of shared state](#2-host-and-specialists-with-a-typed-contract-instead-of-shared-state)

When it's **independently owned**, needs a **large context of its own**, and has its own **release cadence and evaluations**. If it's bounded and deterministic, it stays a **local tool**, because a remote agent adds latency, serialization and another failure mode.

------------------------------------------------------------------------

## Details to verify

These details are reasonable assumptions for this kind of system and are written into the answers above. Adjust any that differ from what really happened: team size (about 12 engineers), the 2023 start date, the adjustment error rates (one in eight to under one in a hundred), the one-third latency drop, the 82% task completion figure, the personalization refresh interval and 80% call reduction, the latency cause and fix in the hotel incident, the hours-instead-of-days LangGraph benefit, and how revenue, cost and CSAT were attributed. The deterministic-to-model-centered change, the simulated-conversation comparison, the personalization decision, the stale-hotel cause and the two-week LangGraph delay come from your Expedia guide.

## Updates

Record substantive corrections with the date and a link to the updated section. See [how to maintain the guides](Project%20Documents%20Index.md#maintaining-the-guides).
