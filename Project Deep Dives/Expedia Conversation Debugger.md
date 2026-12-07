# Expedia Conversation Debugger

[← All projects](Project%20Documents%20Index.md)

Vinit Asher · Project deep dive · Expedia Group, Conversation Platform · 2021 to 2022

Use this project for **observability**, **debugging and incident response**, **"something you built after an incident"** and **developer tooling**.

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
9.  [Results and how we measured them](#results-and-how-we-measured-them)
10. [What I'd do differently](#what-id-do-differently)
11. [Interviewer follow-up questions](#interviewer-follow-up-questions)
12. [Details to verify](#details-filled-in)
13. [Updates](#project-guide-updates)

------------------------------------------------------------------------

## At a glance

|                    |                                                                                                                                                                     |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **What it is**     | A real-time debugger for live virtual-agent conversations: a turn-by-turn timeline of what the agent understood, decided and called, with alerts on broken journeys |
| **My role**        | Designed and built it; led a small team                                                                                                                             |
| **Team**           | Me plus 2 engineers, with the runtime team adding instrumentation                                                                                                   |
| **Stack**          | Java Spring Boot, Kafka, Kafka Streams, Elasticsearch, Redis, React, WebSockets, OpenTelemetry trace context, Grafana alerts                                        |
| **Scale**          | Every live virtual-agent conversation, about **2 million turns a day**; events searchable within about **two seconds**                                              |
| **Outcomes**       | Mean time to detect and mean time to resolve live conversation issues both down about **70%**                                                                       |
| **Signature idea** | A conversation is a **trace**: every turn emits **structured decision events** with one conversation ID, so you can **replay** exactly what the agent did and why   |

------------------------------------------------------------------------

## 30-second version

After an incident where a broken handoff left about three thousand travelers stuck, I built a **conversation debugger** for our live virtual agents. Every turn emits **structured events**: what the agent understood, which skill and node ran, which connector it called and what came back, all tied to **one conversation ID**. Support and engineers can open any conversation and see a **turn-by-turn timeline** within seconds, and we alert on **journey-level failures** like "handoff requested but not completed." It cut our time to **detect and resolve** live conversation issues by about **seventy percent**.

------------------------------------------------------------------------

## Two-minute walkthrough

Before the debugger, when a traveler complained that the virtual agent did something wrong, an engineer had to **grep logs across four services**, match timestamps by hand, and guess what the agent understood. A single investigation took **hours**, and many issues were only discovered when **customer support** noticed a pattern days later.

The trigger was the **weather-disruption incident**, where a configuration bug meant handoffs to human agents silently failed for about a day. Our services were all **green**, because every request returned success. The failure was at the **journey level**, and we had no way to see it.

So I designed the debugger around one idea: **a conversation is a trace**. The runtime emits a **structured event** at every decision point: the **message received**, the **intent and confidence**, the **slots filled**, the **skill and node** executed, every **connector call** with latency and status, the **response sent**, and any **handoff**. Every event carries the **conversation ID**, the **turn number** and the **definition version**, using **OpenTelemetry trace context** across services.

Events go onto **Kafka**. A **Kafka Streams** job builds each conversation's **timeline** and indexes it in **Elasticsearch**, and also runs **journey rules**, like "handoff requested and no agent joined within five minutes," or "same intent three times in a row," which signals the traveler is stuck. Rule breaches go to **Grafana alerts**.

The **UI** lets you search by conversation, traveler, booking or error, and shows a **timeline** with every decision expanded, in **near real time** over WebSockets. You can also **replay** a conversation against a newer definition in a sandbox to confirm a fix.

Mean time to **detect** and to **resolve** live conversation issues both dropped by about **seventy percent**.

------------------------------------------------------------------------

## The problem

- **Silent journey failures.** Services returned success while travelers were stuck. Nothing alerted.
- **Slow investigation.** Hours of log grepping across services to reconstruct one conversation.
- **No shared view.** Support saw the transcript; engineers saw logs; nobody saw the agent's **decisions**.
- **No way to verify a fix** other than waiting for the next traveler.

------------------------------------------------------------------------

## What I owned and what the team owned

**I owned:** the architecture, the **event schema**, the **stream processing and journey rules**, the **replay** design, and the **privacy controls**. I wrote the stream processor and the rules engine.

**The team owned:** the UI, the search API and the alert integrations. The **runtime team** added the instrumentation using a library I wrote, so every service emitted the same event shape.

------------------------------------------------------------------------

## Architecture

### Diagram 1: Event pipeline architecture

![Diagram 1](expedia-conversation-debugger-assets/diagram-1.svg)

### Diagram 2: One turn as events, and a journey rule firing

![Diagram 2](expedia-conversation-debugger-assets/diagram-2.svg)

### Diagram 3: Completeness and replay

![Diagram 3](expedia-conversation-debugger-assets/diagram-3.svg)

**Components, in words you can say aloud:**

- **Event library.** A small Java library every runtime service uses, so events have **one schema**. It **redacts** sensitive fields before they leave the service.
- **Partitioning by conversation ID.** All events for a conversation land on one **Kafka partition**, so the timeline is **ordered** without extra work.
- **Timeline builder.** Assembles events into turns and indexes them in **Elasticsearch** for search.
- **Journey rules.** Rules over a **window of events per conversation**, not single requests. This is what catches "the service succeeded but the traveler is stuck."
- **Live tail.** Redis pub/sub to WebSockets, so you can watch a conversation as it happens.
- **Replay.** Takes a conversation's recorded inputs and connector responses, and runs them against a **different definition version** in a sandbox, so you can **prove a fix** before you publish it.
- **Privacy.** PII is **masked by default**; unmasking requires a **reason** and is **audited**. Retention is **thirty days**.

------------------------------------------------------------------------

## Key decisions and trade-offs

### Jump to a decision or story

- [Structured decision events, not more logs](#1-structured-decision-events-not-more-logs)
- [Journey-level rules](#2-journey-level-rules)
- [Replay with recorded connector responses](#3-replay-with-recorded-connector-responses)
- [Privacy by default](#4-privacy-by-default)
- [Hardest technical challenge](#hardest-technical-challenge)

### 1. Structured decision events, not more logs

Logs tell you what code ran. We needed **what the agent decided**. A **typed event schema** made timelines, search and rules possible. The trade-off was getting every runtime service to adopt the library, which I made easy by making it **one line** to emit an event.

### 2. Journey-level rules

Request-level metrics were all **green** during the incident. **Journey rules** over a conversation window catch the failures travelers actually feel. They're harder to compute, which is why we used **stateful stream processing** keyed by conversation.

### 3. Replay with recorded connector responses

Replaying against live connectors would be **unsafe** and **non-reproducible**. Recording connector responses and replaying them in a **sandbox** makes replay **safe and deterministic**. That idea came back later in the agent evaluation platform's **multi-turn replay**.

### 4. Privacy by default

Conversation data includes names, bookings and sometimes payment details. **Redaction at the source**, **masking by default** and **audited unmasking** let support use the tool without exposing data unnecessarily.

------------------------------------------------------------------------

## Hardest technical challenge

**Situation:** In the first version, the timeline sometimes showed turns **out of order** or **missing events**, especially during traffic spikes. Engineers stopped trusting it, which defeats the purpose of a debugger.

**Task:** Make the timeline **complete and ordered**, and make it **obvious when it isn't**.

**Action:** I found two causes. Some services published events with **different keys**, so a conversation's events landed on **different partitions** and arrived out of order. And under load, the event library **dropped events** when its buffer was full, **silently**. I fixed the key in the library so every event uses the **conversation ID**. I made the buffer **bounded with backpressure** and a **counter for dropped events**, and every event got a **per-conversation sequence number**. The timeline builder now detects **gaps** and shows **"events missing here"** in the UI instead of pretending the timeline is complete.

**Result:** Ordering errors went to **zero**, dropped events fell to well under **0.01%**, and when a gap does happen, the UI **says so**. Trust came back, and support started using it as their **first stop**.

**Learning:** A debugging tool has to be **honest about its own gaps**. Missing data must look like **missing data**.

------------------------------------------------------------------------

## Results and how we measured them

| Metric               | Result                                                | How it's measured                             |
|----------------------|-------------------------------------------------------|-----------------------------------------------|
| Mean time to detect  | **About 70% lower**                                   | Incident records, six months before and after |
| Mean time to resolve | **About 70% lower**                                   | Same incident records                         |
| Investigation time   | From **hours** to typically **under 15 minutes**      | Engineer survey and support ticket timestamps |
| Freshness            | Events searchable within about **2 seconds**          | End-to-end lag metric                         |
| Usage                | Support's **first stop** for virtual-agent complaints | Ticket workflow                               |

------------------------------------------------------------------------

## What I'd do differently

1.  **Sequence numbers and gap detection from day one.** I'd design for "is this complete?" before "is this fast?"
2.  **Journey rules defined with product.** Engineers wrote the first rules; product and support know better which journeys matter.
3.  **One trace standard across the company.** We used OpenTelemetry context, but our own event schema; today I'd emit **OpenTelemetry spans and events** directly, so the debugger and general tracing are the same thing.

------------------------------------------------------------------------

## Interviewer follow-up questions

### Browse questions by topic

- **Design**
  - [Why not use your existing logging and tracing tools?](#why-not-use-your-existing-logging-and-tracing-tools)
- **Quality and reliability**
  - [How do you keep it cheap at two million turns a day?](#how-do-you-keep-it-cheap-at-two-million-turns-a-day)
  - [How do you avoid alert fatigue?](#how-do-you-avoid-alert-fatigue)
  - [How do you handle PII?](#how-do-you-handle-pii)
- **Reflection**
  - [How does this relate to your later agent work?](#how-does-this-relate-to-your-later-agent-work)

#### Why not use your existing logging and tracing tools?

Related section · [Structured decision events, not more logs](#1-structured-decision-events-not-more-logs)

They answered "which request was slow or failed." We needed "what did the agent **understand and decide**, turn by turn," and **rules across a whole conversation**. Generic tools didn't model a conversation, so we built a thin layer on top of the same infrastructure: Kafka, Elasticsearch and Grafana.

##### How do you keep it cheap at two million turns a day?

Related section · [Architecture](#architecture)

Events are **compact and structured**, payloads are **truncated and redacted**, and retention is **thirty days**, with aggregates kept longer. Elasticsearch indexes are **daily** so old data drops cheaply.

###### How do you avoid alert fatigue?

Related section · [Journey-level rules](#2-journey-level-rules)

Rules alert on **rates and journeys**, not single events, with thresholds tuned per skill. Every alert links straight to **example conversations** in the debugger, so whoever's on call can confirm it in a minute.

###### How do you handle PII?

Related section · [Privacy by default](#4-privacy-by-default)

Redaction **at the source** in the library, **masking by default** in the UI, **audited unmasking** with a reason, role-based access, and **thirty-day retention**.

###### How does this relate to your later agent work?

Related section · [What I'd do differently](#what-id-do-differently)

Directly. The ideas, **a conversation is a trace**, **journey-level failures**, **replay with recorded tool responses**, and **missing data is unknown**, are the same ideas in the **agent evaluation platform** and our **LangSmith** trace design.

------------------------------------------------------------------------

## Details to verify

These are reasonable assumptions written into the answers. Adjust any that differ: dates, team size, the Kafka Streams, Elasticsearch and Redis stack, two million turns a day, the two-second freshness, the ordering and dropped-event bug, the thirty-day retention, and under 15 minutes per investigation. The 70% MTTD and MTTR figure is from your resume, and the incident that led to it is from your Behavioral Questions file.

## Updates

Record substantive corrections with the date and a link to the updated section. See [how to maintain the guides](Project%20Documents%20Index.md#maintaining-the-guides).
