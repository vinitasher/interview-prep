# Expedia Conversation Studio

[← All projects](Project%20Documents%20Index.md)

Vinit Asher · Project deep dive · Expedia Group, Conversation Platform · 2020 to 2022

Use this project for **developer productivity**, **low-code platform design**, **"something you built from scratch"** and **conversational AI before LLMs**.

[Details to verify](#details-filled-in) lists assumptions in the draft. Check those details before using them in an interview.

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

|                    |                                                                                                                                                                  |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **What it is**     | A visual builder where developers and conversation designers create virtual agents, skills and connectors through graphical UIs instead of code and config files |
| **My role**        | Designed and built it; led the work as tech lead                                                                                                                 |
| **Team**           | Me plus 3 engineers (2 frontend, 1 backend), a UX designer, and a product manager                                                                                |
| **Stack**          | React, TypeScript, React Flow for the canvas, Java Spring Boot APIs, the Configuration Service for storage, Kafka for change events, JSON Schema for validation  |
| **Scale**          | 40+ virtual agents and 300+ skills built in it; about 150 monthly active builders                                                                                |
| **Outcomes**       | Virtual-agent launch time **from over a week to under a day**; config-related production defects down by about **60%**                                           |
| **Signature idea** | The visual flow is just a **view over a typed, versioned definition**, so everything you draw can be **validated, diffed, tested and rolled back**               |

------------------------------------------------------------------------

## 30-second version

When I joined Expedia, launching a customer-service **virtual agent** meant hand-editing **configuration files** across several services, and it took **more than a week**. I designed and built **Conversation Studio**, a visual builder where developers and conversation designers create **virtual agents, skills and connectors** on a canvas. Underneath, every drawing is a **typed, versioned definition** that gets **validated, tested and promoted** like code. Launch time went from **over a week to under a day**.

------------------------------------------------------------------------

## Two-minute walkthrough

Expedia's customer-service virtual agent handled things like **cancellations, refunds and changes**. Each capability was a **skill**: a conversation flow with intents, prompts, slots and calls to backend **connectors** like the booking or refund APIs. When I joined, all of that lived in **hand-written configuration files** spread across several services. A new agent or skill meant editing JSON in multiple repos, waiting for deploys, and testing by chatting with a staging bot. It took **over a week**, and **typos in config** were a leading cause of production defects.

I designed **Conversation Studio** around one idea: the visual canvas is **only a view**. The real thing is a **typed, versioned definition** of the agent, its skills and connectors, defined by a **JSON Schema**. Because of that, everything you draw can be **validated as you build**, **diffed** between versions, **tested** automatically, and **promoted or rolled back** like code.

Builders drag **nodes** for messages, questions, conditions, connector calls and handoffs onto a canvas. **Connectors** are defined once, with an endpoint, an auth method and request and response mappings, and reused across skills. There's a built-in **test console** that runs the draft version, and **saved test conversations** that run on every change. Definitions are stored in the **Configuration Service**, and a **promotion** from draft to staging to production publishes a **change event on Kafka**, so the runtime picks it up **without a deploy**.

The result was that a virtual agent went from **more than a week to under a day** to launch, and configuration defects dropped by about **sixty percent**, because the schema caught them before they shipped.

------------------------------------------------------------------------

## The problem

- **Slow launches.** Over a week per agent: edits across repos, multiple deploys, manual testing.
- **Fragile config.** Hand-edited JSON with no validation; typos and broken references reached production.
- **Engineer bottleneck.** Conversation designers who understood the flows couldn't make changes themselves.
- **No history.** Hard to see what changed between versions, and rollback meant reverting files in several repos.

------------------------------------------------------------------------

## What I owned and what the team owned

**I owned:** the architecture, the **definition schema** and versioning model, the **validation engine**, the **promotion pipeline** and event publishing, and the **test console**. I wrote most of the backend and the canvas-to-definition layer.

**The team owned:** most of the canvas UI and node editors, the connector wizard, and the UX research with conversation designers. The **runtime** that executes agents was owned by the conversation platform runtime team; I worked with them on the contract.

------------------------------------------------------------------------

## Architecture

### Diagram 1: System architecture

![Diagram 1](expedia-conversation-studio-assets/diagram-1.svg)

### Diagram 2: From drawing to production

![Diagram 2](expedia-conversation-studio-assets/diagram-2.svg)

### Diagram 3: Version pinning for in-flight conversations

![Diagram 3](expedia-conversation-studio-assets/diagram-3.svg)

**Components, in words you can say aloud:**

- **Definition schema.** One **JSON Schema** for agents, skills, nodes and connectors. The canvas reads and writes it; the runtime executes it. It's the **contract between Studio and the runtime**.
- **Validation engine.** Two layers: **schema validation** for shape, and **semantic rules**, like unreachable nodes, slots used before they're filled, connectors that don't exist, and loops with no exit.
- **Immutable versions.** Every promotion creates a **new immutable version**. Rollback is choosing the previous version.
- **Test console and saved tests.** Builders chat with the **draft** in a sandbox, and can **save** a conversation as a test. Saved tests run on every promotion and **block it** if they fail.
- **Promotion and hot reload.** Publishing writes to the Configuration Service and emits a **Kafka event**; the runtime reloads the definition **without a deploy**.
- **Roles.** Builders edit, **reviewers approve**, publishers promote to production. Two people are involved in every production change.

------------------------------------------------------------------------

## Key decisions and trade-offs

### Jump to a decision or story

- [Canvas as a view over a definition](#1-canvas-as-a-view-over-a-definition)
- [Hot reload instead of deploys](#2-hot-reload-instead-of-deploys)
- [Validation as you build, not at publish](#3-validation-as-you-build-not-at-publish)
- [Two-person rule for production](#4-two-person-rule-for-production)
- [Hardest technical challenge](#hardest-technical-challenge)
- [A failure or incident](#a-failure-or-incident)

### 1. Canvas as a view over a definition

**Alternative:** store the canvas layout itself as the source of truth. That's faster to build but you can't **validate, diff or test** a drawing. Making the **definition** primary meant extra work mapping between canvas and schema, but every engineering practice we wanted came for free.

### 2. Hot reload instead of deploys

Shipping a definition change through a service deploy was the main source of the week-long delay. Publishing through the **Configuration Service with Kafka events** made promotion take **seconds**. The trade-off was that the runtime had to handle **versioned definitions safely mid-conversation**, so in-flight conversations **finish on the version they started** with.

### 3. Validation as you build, not at publish

Showing errors **on the node, as you type**, changed behavior: designers fixed problems immediately instead of discovering them at the end. It cost us a fast, incremental validator, which was worth it.

### 4. Two-person rule for production

Low-code makes changes **easy**, which also makes **mistakes easy**. A **reviewer approval** for production promotion added minutes, not days, and prevented risky changes.

------------------------------------------------------------------------

## Hardest technical challenge

**Situation:** After launch, conversation designers started building **large skills**, some with more than **two hundred nodes**. The canvas got slow, and worse, **in-flight conversations broke** when a new version was published, because a traveler could be halfway through a flow whose nodes had just changed.

**Task:** Make big skills usable, and make publishing **safe for conversations already in progress**.

**Action:** For performance, I made validation **incremental**, so only the changed node and its neighbors are revalidated, and we **virtualized** canvas rendering. For safety, I changed the runtime contract: every conversation is **pinned to the definition version** it started with, and only **new** conversations pick up the new version. For urgent fixes, a publisher can mark a version as **"migrate in-flight"**, which requires a **node mapping** from old to new, checked by the validator.

**Result:** Canvas edits stayed under **100 milliseconds** even on the largest skills, and we had **zero** broken in-flight conversations from publishes after the change.

**Learning:** When you make changes easy, you have to make them **safe by default**, especially for users already in the middle of something.

------------------------------------------------------------------------

## A failure or incident

**Situation:** During a **major weather disruption**, a configuration change in that week's release broke the **handoff to human agents**. Travelers who asked for a person got a confirmation, but the handoff never reached the queue. About **three thousand travelers** were stuck over about a day.

**Task:** I owned the conversation platform, so I owned the fix, and I wanted to fix the travelers' situation too, not just the bug.

**Action:** I **rolled back the handoff configuration** that evening through Studio's version history. Then I wrote a **read-only script over the conversation logs** to find every affected traveler with an open intent, removed those already resolved, and pushed the rest into a **priority human-agent queue** with full context. I worked with the support operations lead on **proactive outreach**. Afterwards, I added a **saved-test requirement for every handoff node**, and a monitor for **"handoff requested but not completed"**.

**Result:** Within about **four hours** every affected traveler was contacted or queued, most were resolved the same day, and this incident led directly to the **conversation debugger**.

**Learning:** Fixing the bug is the minimum. **Fix the customer's situation**, then make the next failure **visible in minutes**.

------------------------------------------------------------------------

## Results and how we measured them

| Metric         | Result                                                                      | How it's measured                                                         |
|----------------|-----------------------------------------------------------------------------|---------------------------------------------------------------------------|
| Launch time    | **Over a week to under a day**                                              | Time from agent creation to first production promotion                    |
| Config defects | **About 60% fewer**                                                         | Production incidents tagged as configuration, six months before and after |
| Adoption       | **40+ virtual agents**, **300+ skills**, about **150** monthly builders     | Studio usage data                                                         |
| Self-service   | About **70%** of changes made by conversation designers without an engineer | Promotion log by role                                                     |

------------------------------------------------------------------------

## What I'd do differently

1.  **Required saved tests for critical nodes from day one**, especially handoffs and payments, instead of after the incident.
2.  **A staged rollout of definitions**, like ten percent of conversations first, instead of all new conversations at once.
3.  **Analytics in the builder**, so designers see where travelers drop off on each node. That became part of the debugger later.

------------------------------------------------------------------------

## Interviewer follow-up questions

### Browse questions by topic

- **Design**
  - [Why build it instead of buying a bot-building tool?](#why-build-it-instead-of-buying-a-bot-building-tool)
  - [How does versioning work?](#how-does-versioning-work)
  - [How do connectors handle secrets?](#how-do-connectors-handle-secrets)
- **Quality and reliability**
  - [How do you stop non-engineers from breaking production?](#how-do-you-stop-non-engineers-from-breaking-production)
- **Reflection**
  - [How would you build this today with LLMs?](#how-would-you-build-this-today-with-llms)

#### Why build it instead of buying a bot-building tool?

Related section · [The problem](#the-problem)

The runtime, connectors and channels were already Expedia's own, and vendor tools wanted to own the **runtime** too. We needed a builder for **our** runtime and **our** connectors, with our auth and promotion rules. The build was small because the **schema** and **Configuration Service** already existed.

##### How does versioning work?

Related section · [Diagram 3: Version pinning for in-flight conversations](#diagram-3-version-pinning-for-in-flight-conversations)

Every promotion creates an **immutable version**. Conversations are **pinned** to the version they started with. Rollback is promoting the previous version. The **diff view** shows exactly which nodes and connectors changed.

###### How do you stop non-engineers from breaking production?

Related section · [Two-person rule for production](#4-two-person-rule-for-production)

**Validation as you build**, **saved tests that block promotion**, a **reviewer approval** for production, and **pinned versions** so a mistake only affects new conversations and is **one click to roll back**.

###### How do connectors handle secrets?

Related section · [Architecture](#architecture)

Connector definitions **reference** a secret by name; the secret itself lives in the **secrets manager** and is resolved by the runtime. Studio never sees or stores secret values.

###### How would you build this today with LLMs?

Related section · [What I'd do differently](#what-id-do-differently)

The schema and safety model stay the same. I'd add **LLM-assisted authoring**, like generating a draft flow from a description, and **LLM nodes** for open-ended steps, but every generated flow still goes through **validation, saved tests and review**. And I'd add **evaluation suites** like the ones in our agent evaluation platform, because LLM steps aren't deterministic.

------------------------------------------------------------------------

## Details to verify

These are reasonable assumptions written into the answers. Adjust any that differ: dates, team size, React Flow, the 40+ agents, 300+ skills and 150 builders, the 60% defect drop, the 70% self-service share, the 200-node skills and 100 ms target, and version pinning. The weather-disruption story comes from your Behavioral Questions file.

## Updates

Record substantive corrections with the date and a link to the updated section. See [how to maintain the guides](Project%20Documents%20Index.md#maintaining-the-guides).
