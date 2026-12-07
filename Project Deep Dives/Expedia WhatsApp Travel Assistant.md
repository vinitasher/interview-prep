# Expedia WhatsApp Travel Assistant

[← All projects](Project%20Documents%20Index.md)

Vinit Asher · Project deep dive · Expedia Group · 2022 to 2023

Use this project for **early generative AI in production**, **shipping under uncertainty**, **third-party dependencies**, **a missed deadline** and **customer-facing product impact**.

[Details to verify](#details-filled-in) lists assumptions in the draft. Check those details before using them in an interview.

**Contents**

1.  [At a glance](#at-a-glance)
2.  [30-second version](#30-second-version)
3.  [Two-minute walkthrough](#two-minute-walkthrough)
4.  [The problem](#the-problem)
5.  [What I owned and what the team owned](#what-i-owned-and-what-the-team-owned)
6.  [Architecture](#architecture)
7.  [Key decisions and trade-offs](#key-decisions-and-trade-offs)
8.  [A missed deadline](#a-missed-deadline)
9.  [Hardest technical challenge](#hardest-technical-challenge)
10. [Results and how we measured them](#results-and-how-we-measured-them)
11. [What I'd do differently](#what-id-do-differently)
12. [Interviewer follow-up questions](#interviewer-follow-up-questions)
13. [Details to verify](#details-filled-in)
14. [Updates](#project-guide-updates)

------------------------------------------------------------------------

## At a glance

|                    |                                                                                                                                                                                                                                                                             |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **What it is**     | Expedia's travel assistant on WhatsApp: travelers ask questions, get trip help and travel-restriction answers, and find and book inventory inside a chat                                                                                                                    |
| **My role**        | Technical lead for development; owned architecture, the generative AI integration and the travel-restrictions capability                                                                                                                                                    |
| **Team**           | 6 engineers, a product manager, a conversation designer, and partners on the WhatsApp Business Platform side                                                                                                                                                                |
| **Stack**          | Java Spring Boot, Python for the LLM service, WhatsApp Business Cloud API, Kafka, Redis, the Expedia conversation runtime, Expedia inventory APIs (lodging, flights, activities), a third-party travel-restrictions provider, OpenAI GPT models through an internal gateway |
| **Scale**          | Several markets; at peak about **150,000** conversations a week                                                                                                                                                                                                             |
| **Outcomes**       | About **\$30M incremental revenue** (team result); restrictions became one of the most-used features                                                                                                                                                                        |
| **Signature idea** | **Generative AI for language, Expedia data for facts**: the model writes the answer, but every price, availability and entry rule comes from an **authoritative source**                                                                                                    |

------------------------------------------------------------------------

## 30-second version

I led development of Expedia's **WhatsApp travel assistant**. Travelers could ask trip questions, check **travel restrictions** for a destination, and **search and book** Expedia inventory without leaving WhatsApp. It was one of our first **generative AI** products in production, so the core rule was: the model handles **language**, but every **price, availability and entry rule** comes from an **authoritative API**. It drove about **thirty million dollars** in incremental revenue.

------------------------------------------------------------------------

## Two-minute walkthrough

WhatsApp is the main messaging app in many of Expedia's markets, and travelers were already messaging us there with questions. The goal was an assistant that could answer **"can I travel there"**, help them find a hotel or flight, and **hand them into booking**, all in chat.

The architecture had four layers. A **channel adapter** for the **WhatsApp Business API** handled webhooks, message templates, the **24-hour session window** and delivery receipts. The **conversation runtime**, the same one our virtual agents ran on, managed state and routing. A **generative AI service** handled open-ended questions and turned structured results into natural replies. And **domain connectors** called **Expedia inventory APIs** and a **third-party travel-restrictions provider**.

The key design decision was **grounding**. This was early generative AI, and models would happily invent a price or an entry rule. So the model never answered factual questions from memory. We **retrieved** the facts first, from inventory or the restrictions provider, put them in the prompt as **the only allowed source**, and **validated** the reply: any price or date in the answer had to match the source data, or we fell back to a **templated answer**. For entry rules, we always added a link to the **official source**, because a wrong answer could leave someone unable to board.

The restrictions feature taught me the biggest lesson. Two weeks before launch, the provider **changed their data model** from rules per country to rules per **route and traveler type**. We launched **two sprints late**, first for the highest-traffic routes. I put an **adapter layer** in front of the provider and **contract tests against their sandbox** in CI, so the next change was a **one-day fix**.

The assistant drove about **thirty million dollars** in incremental revenue, and restrictions became one of its **most-used features**.

------------------------------------------------------------------------

## The problem

- **Travelers were already on WhatsApp**, but Expedia had no real presence there, so those questions went unanswered or to expensive human agents.
- **Travel restrictions were changing weekly** and were confusing; travelers needed answers they could trust before booking.
- **Early LLMs hallucinated** prices, dates and rules, which is unacceptable for travel.
- **Channel constraints**: WhatsApp's session window, template approval, rich-message limits and delivery semantics.

------------------------------------------------------------------------

## What I owned and what the team owned

**I owned:** the architecture, the **grounding and validation** approach for generative replies, the **travel-restrictions integration** and its launch plan, the **channel adapter** design, and the **handoff to booking**. I was the technical point of contact for the provider and the WhatsApp platform team.

**The team owned:** the inventory connectors, the message templates and conversation design, the analytics, and market-by-market launch operations. **Revenue is a team result**, measured by the analytics team.

------------------------------------------------------------------------

## Architecture

### Diagram 1: System architecture

![Diagram 1](expedia-whatsapp-travel-assistant-assets/diagram-1.svg)

### Diagram 2: A grounded answer

![Diagram 2](expedia-whatsapp-travel-assistant-assets/diagram-2.svg)

### Diagram 3: The restrictions adapter

![Diagram 3](expedia-whatsapp-travel-assistant-assets/diagram-3.svg)

**Components, in words you can say aloud:**

- **Channel adapter.** Verifies **webhook signatures**, **deduplicates** by message ID because WhatsApp can redeliver, respects the **24-hour session window**, and renders **lists and buttons**.
- **Kafka queues per traveler.** Messages are keyed by traveler, so replies stay **in order** even when processing is uneven.
- **Generative AI service.** Retrieval first, generation second, **validation third**. Facts come only from retrieved data.
- **Restrictions adapter.** Translates the provider's model into **our own stable model**: origin, destination, traveler nationality and vaccination status, rule, effective date and source link. Results are **cached for an hour** with **provenance**.
- **Booking handoff.** The assistant never takes payment in chat. It sends a **deep link** into Expedia checkout with the search pre-filled.

------------------------------------------------------------------------

## Key decisions and trade-offs

### Jump to a decision or story

- [Ground everything, validate the output](#1-ground-everything-validate-the-output)
- [Deep links instead of in-chat payment](#2-deep-links-instead-of-in-chat-payment)
- [An adapter around the provider](#3-an-adapter-around-the-provider)
- [Hybrid: structured skills plus generative](#4-hybrid-structured-skills-plus-generative)
- [Hardest technical challenge](#hardest-technical-challenge)
- [A missed deadline](#a-missed-deadline)

### 1. Ground everything, validate the output

**Alternative:** let the model answer directly and filter obviously bad answers. That was faster but not safe. **Retrieve, generate, validate** added latency, about half a second, but it meant **no invented prices or rules** reached travelers.

### 2. Deep links instead of in-chat payment

In-chat payment would have shortened the funnel but brought **PCI scope**, fraud risk and a much longer launch. A **pre-filled deep link** into checkout kept conversion high and got us to market **months sooner**.

### 3. An adapter around the provider

After the provider changed its model, I put an **adapter** between the provider and our logic, with **our own model** of a restriction. Provider changes now touch **one place**.

### 4. Hybrid: structured skills plus generative

Booking lookups, changes and cancellations stayed as **structured skills**, because they're transactional and must be exact. **Generative AI** handled open questions. Using the model only where it adds value kept risk and cost down.

------------------------------------------------------------------------

## A missed deadline

**Situation:** We committed a launch date for **travel-restriction answers** combined with **Expedia inventory**, so travelers could book right after. Two weeks before launch, our **third-party restrictions provider changed their data model**, from rules per country to rules per **route and traveler type**. That broke our integration and our answer logic.

**Task:** I was the **technical lead** and owned the launch plan, so the miss was mine to own and communicate.

**Action:** I **told stakeholders the same day**, with the reason, the impact and a **new date**. I **cut scope**: we launched first for the **highest-traffic routes**, with a clear fallback that linked to the official source for everything else. I put an **adapter layer** between the provider and our logic, added **contract tests against the provider's sandbox in CI**, and set up a **weekly sync** with the provider.

**Result:** We launched **two sprints late**, and I said so plainly. But the feature worked well, became one of the most-used, and when the provider changed their model again a few months later, it was a **one-day change instead of a re-plan**.

**Learning:** Most missed deadlines come from **dependencies, not effort**. Find external dependencies **on day one** and test against them **continuously**.

------------------------------------------------------------------------

## Hardest technical challenge

**Situation:** In the first beta, about **one in twenty** generated answers about hotels included a **price that didn't match** the inventory API, usually a stale or rounded number from earlier in the conversation.

**Task:** Get price errors to effectively zero without losing the natural replies that made the assistant useful.

**Action:** I added an **output validator**: every number that looks like a price, date or count in the reply is **extracted and matched** against the retrieved source data. If anything doesn't match, the reply is **regenerated once** with a stricter instruction, and if it still fails, we send a **templated reply** built directly from the data. I also stopped passing **earlier prices** from the conversation history into the prompt, and re-fetched prices every time a traveler asked.

**Result:** Price mismatches went from about **five percent to under 0.1 percent**, and the templated fallback fired on fewer than **two percent** of replies.

**Learning:** With generative AI, the **model writes, code checks**. That idea carried directly into my later agent and evaluation work.

------------------------------------------------------------------------

## Results and how we measured them

| Metric              | Result                                                      | How it's measured                                                       |
|---------------------|-------------------------------------------------------------|-------------------------------------------------------------------------|
| Incremental revenue | **About \$30M** (team result)                               | Bookings from assistant deep links, against a holdout market comparison |
| Volume              | About **150,000** conversations a week at peak              | Channel adapter metrics                                                 |
| Accuracy            | Price mismatches **from about 5% to under 0.1%**            | Validator logs and sampled human review                                 |
| Containment         | About **65%** of service questions answered without a human | Conversation outcomes                                                   |
| Restrictions        | One of the **most-used features**                           | Intent analytics                                                        |

------------------------------------------------------------------------

## What I'd do differently

1.  **Contract tests on external providers before building**, not after the first break.
2.  **An evaluation set from day one.** We relied on human review of samples; a versioned evaluation set with judges, like our later platform, would have made model upgrades much faster.
3.  **Per-market rollout flags** designed in from the start; we added them partway through.

------------------------------------------------------------------------

## Interviewer follow-up questions

### Browse questions by topic

- **Quality and reliability**
  - [How did you stop the model from hallucinating?](#how-did-you-stop-the-model-from-hallucinating)
  - [WhatsApp redelivers webhooks. How do you avoid double replies?](#whatsapp-redelivers-webhooks-how-do-you-avoid-double-replies)
- **Design**
  - [How do you handle WhatsApp's 24-hour window?](#how-do-you-handle-whatsapps-24-hour-window)
- **Results**
  - [How was the thirty million measured?](#how-was-the-thirty-million-measured)
- **Reflection**
  - [How would you build it today?](#how-would-you-build-it-today)

#### How did you stop the model from hallucinating?

Related section · [Ground everything, validate the output](#1-ground-everything-validate-the-output)

Three layers. **Retrieve facts first** from authoritative APIs. Tell the model those facts are **the only allowed source**. Then **validate the output** in code: every price, date and rule must match the source, or we regenerate once and then fall back to a **template**. For entry rules, we **always link the official source**.

##### How do you handle WhatsApp's 24-hour window?

Related section · [Architecture](#architecture)

Inside the window we can reply freely. Outside it, we can only send **pre-approved templates**, like a booking reminder, and only if the traveler **opted in**. The adapter tracks the window per traveler and picks the right path automatically.

###### WhatsApp redelivers webhooks. How do you avoid double replies?

Related section · [Hardest technical challenge](#hardest-technical-challenge)

We **deduplicate by message ID** in Redis before processing, and outbound messages carry an **idempotency key** per turn, so a retry never sends the same reply twice.

###### How was the thirty million measured?

Related section · [Results and how we measured them](#results-and-how-we-measured-them)

By the analytics team: bookings that came through the assistant's **deep links**, compared against a **holdout of markets** where the assistant launched later. It's a **team result**; my part was the architecture, grounding, and the restrictions capability.

###### How would you build it today?

Related section · [What I'd do differently](#what-id-do-differently)

As an **agent** with tools for inventory, restrictions and bookings, on the same platform as our trip-planning agents, with **evaluation gates** on every release and **MCP** tools for the domain services. The grounding and validation rules would stay exactly the same.

------------------------------------------------------------------------

## Details to verify

These are reasonable assumptions written into the answers. Adjust any that differ: dates, team size, the specific model provider, 150,000 conversations a week, the 5% to 0.1% price-mismatch fix, the 65% containment, the 1-hour cache, and how revenue was attributed. The provider schema change and two-sprint delay come from your Behavioral Questions file; the \$30M is from your resume.

## Updates

Record substantive corrections with the date and a link to the updated section. See [how to maintain the guides](Project%20Documents%20Index.md#maintaining-the-guides).
