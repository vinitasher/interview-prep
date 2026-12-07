# Expedia Configuration Service

[← All projects](Project%20Documents%20Index.md)

Vinit Asher · Project deep dive · Expedia Group · 2020 to 2022

Use this project for **backend and distributed systems**, **API design**, **data modeling**, **eventing** and **"design a configuration or metadata service"** questions.

[Details to verify](#details-filled-in) lists assumptions in the draft. Check those details before using them in an interview.

[Architecture interview prep](Expedia%20Configuration%20Service%20Architecture%20Preparation.md)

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

|                    |                                                                                                                                                                                                                           |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **What it is**     | A centralized service for **design-time data** (virtual agents, skills, connectors, message templates, routing rules, queue settings) across Expedia's **conversation, communication and contact-center (CCaaS)** domains |
| **My role**        | Architect and lead engineer                                                                                                                                                                                               |
| **Team**           | Me plus 4 engineers; consumers in about 12 services across three domains                                                                                                                                                  |
| **Stack**          | Java 11, Spring Boot, PostgreSQL (metadata and versions), Cassandra (large documents and history), Kafka (change events), Redis (read cache), S3 (bulk import and export), OpenAPI                                        |
| **Scale**          | **100+ requests per second** sustained, peaks around 1,500 reads per second; **10+ TB** of data; p99 read latency under **20 ms** from cache                                                                              |
| **Outcomes**       | One API and event model for three domains; config changes live in **seconds** without deploys; enabled Conversation Studio                                                                                                |
| **Signature idea** | **Immutable versions plus change events**: every change creates a new version, and consumers react to events instead of polling                                                                                           |

------------------------------------------------------------------------

## 30-second version

At Expedia I built a **centralized Configuration Service** for the **design-time data** of three domains: conversation, communication and contact center. Before that, each domain stored its configuration differently, so a single customer journey, like a chat that hands off to a phone agent, was configured in **three places with three formats**. I standardized **APIs, eventing and data ingestion** across them, with **immutable versions** and **Kafka change events**, so changes go live in **seconds** without deploys. It serves **more than a hundred requests per second** over **more than ten terabytes** of data.

------------------------------------------------------------------------

## Two-minute walkthrough

**Design-time data** is everything that describes how a system should behave, as opposed to runtime data about individual traveler conversations. For us, that meant **virtual agents and skills**, **connectors**, **message templates** for email, SMS and WhatsApp, **routing rules**, and **contact-center queue settings**.

Three domains each managed this differently: one used **JSON files in Git**, one a **shared database** that several services wrote to directly, and one a **vendor admin console**. A journey that crossed domains had to be configured in three places, changes needed **deploys**, and nobody could answer "what was the configuration at 3 p.m. yesterday?"

I designed one service with a **common model**: every piece of configuration is a **typed resource** with a **namespace**, a **schema version** and an **immutable version history**. Writes go through **one API** with **schema validation** and **optimistic concurrency**, so two editors can't silently overwrite each other. Every change produces a **Kafka event**, and consumers **cache** the configuration they need and **refresh on the event**, so changes go live in **seconds** and the service isn't in their request path.

For **data ingestion**, I built **bulk import** pipelines from the old stores, with **validation and reconciliation reports**, so each domain could migrate one resource type at a time.

Today it handles **more than a hundred requests per second** over **more than ten terabytes** of data, and it's what **Conversation Studio** publishes to.

------------------------------------------------------------------------

## The problem

- **Three stores, three formats** for configuration that described one customer journey.
- **Changes required deploys**, which made simple fixes take days.
- **No history or audit**: nobody could see what changed, when, or roll back cleanly.
- **Direct database sharing** between services, so a schema change in one service broke others.
- **Inconsistent eventing**: some consumers polled, some had no way to learn about changes at all.

------------------------------------------------------------------------

## What I owned and what the team owned

**I owned:** the architecture, the **resource and versioning model**, the **API design** and its standards, the **event contract**, the **storage split** between PostgreSQL and Cassandra, and the **migration and ingestion** approach. I wrote the core write path and the event publisher.

**The team owned:** the client SDK and its caching, the import pipelines for each domain, the admin UI and operations. **Domain teams** owned their schemas and the migration of their services.

------------------------------------------------------------------------

## Architecture

### Diagram 1: System architecture

![Diagram 1](expedia-configuration-service-assets/diagram-1.svg)

### Diagram 2: Write path with transactional outbox

![Diagram 2](expedia-configuration-service-assets/diagram-2.svg)

### Diagram 3: Consumer bootstrap without a gap

![Diagram 3](expedia-configuration-service-assets/diagram-3.svg)

### Diagram 4: Data model

![Diagram 4](expedia-configuration-service-assets/diagram-4.svg)

**Components, in words you can say aloud:**

- **Resource model.** Everything is a **typed resource** in a **namespace**, with a **schema version**. Same API for a skill, a template or a queue.
- **Immutable versions.** Every write creates a **new version**. "Live" and "staging" are **pointers**. Rollback is moving a pointer.
- **Optimistic concurrency.** Writes include the **version they're based on**; if someone else changed it, the write gets a **conflict** instead of overwriting.
- **Transactional outbox.** The version and an **outbox row** are written in **one transaction**, and a relay publishes the outbox to **Kafka**. So an event is **never lost** and **never sent for a write that didn't commit**.
- **Storage split.** **PostgreSQL** for small, relational metadata and pointers; **Cassandra** for large version documents and full history, which is where the **ten terabytes** live.
- **Client SDK.** Consumers keep a **local cache**, refresh on **change events**, poll as a fallback, and keep **last-known-good** configuration if the service is down. The service is **never in a traveler's request path**.

------------------------------------------------------------------------

## Key decisions and trade-offs

### Jump to a decision or story

- [Push via events, with local caches](#1-push-via-events-with-local-caches)
- [Transactional outbox, not dual writes](#2-transactional-outbox-not-dual-writes)
- [PostgreSQL plus Cassandra](#3-postgresql-plus-cassandra)
- [Schema compatibility rules](#4-schema-compatibility-rules)
- [Hardest technical challenge](#hardest-technical-challenge)

### 1. Push via events, with local caches

**Alternative:** consumers read the service on every request. Simple, but it puts the service in **every request path** and makes it a single point of failure. **Events plus local caches** mean the service can be down and **runtime traffic keeps working**. The trade-off is **eventual consistency**, a few seconds, which is fine for configuration.

### 2. Transactional outbox, not dual writes

Writing to the database and then publishing to Kafka can **lose events** or publish events for **rolled-back writes**. The **outbox** makes the write and the event **atomic**. It costs a relay process, which is cheap.

### 3. PostgreSQL plus Cassandra

All history in PostgreSQL would have grown painfully past ten terabytes. All data in Cassandra would have made **pointer updates and concurrency** harder. Splitting by access pattern gave us **transactions where we needed them** and **cheap, scalable history** elsewhere.

### 4. Schema compatibility rules

Each resource type has a **JSON Schema** with **compatibility rules**: new versions can **add optional fields**, but can't remove or change existing ones without a **new major version**. That stopped producers from breaking consumers.

------------------------------------------------------------------------

## Hardest technical challenge

**Situation:** During migration, one domain's consumers sometimes ran with **configuration that was a version behind**, for minutes, after a change. It was rare, but it caused a routing bug where chats went to the **wrong contact-center queue**.

**Task:** Find why some consumers missed updates and make **staleness detectable and bounded**.

**Action:** I traced it to two things. Some consumers **restarted** and rebuilt their cache from a **snapshot** taken before a change, then subscribed to Kafka **from latest**, so they **skipped the event** in between. And one consumer group had **lag spikes** during deploys. I changed the SDK so every cache stores the **Kafka offset it's consistent with**, and on startup it **reads the snapshot and then replays from that offset**, so there's no gap. I added a **staleness metric** per consumer: the version it has versus the live version, with an **alert** if it's behind for more than **thirty seconds**.

**Result:** Missed updates went to **zero**, and staleness became something we **measure** instead of something we discover from bugs.

**Learning:** In eventually consistent systems, the hard part is the **gap between a snapshot and a stream**. Make consumers **prove** they're current.

------------------------------------------------------------------------

## Results and how we measured them

| Metric             | Result                                                                          | How it's measured |
|--------------------|---------------------------------------------------------------------------------|-------------------|
| Throughput         | **100+ requests per second** sustained, peaks around **1,500 reads per second** | Service metrics   |
| Data               | **10+ TB** of versions and history                                              | Cassandra storage |
| Latency            | p99 under **20 ms** from cache, under **80 ms** uncached                        | Service metrics   |
| Change propagation | Typically **under 5 seconds** to all consumers                                  | Staleness metric  |
| Consolidation      | **Three domains**, about **12** consuming services on one API                   | Client registry   |
| Availability       | **99.99%** for reads; runtime unaffected by service outages                     | SLO dashboard     |

------------------------------------------------------------------------

## What I'd do differently

1.  **Offset-consistent caches from day one** instead of after the stale-routing bug.
2.  **Consumer-owned contract tests** for schemas, so producers see breakage in their own CI.
3.  **Stronger typing for references**: a skill referencing a connector by ID should be **validated across resources** at write time, not only at use time.

------------------------------------------------------------------------

## Interviewer follow-up questions

### Browse questions by topic

- **Design**
  - [Why not just use a feature-flag or key-value config tool?](#why-not-just-use-a-feature-flag-or-key-value-config-tool)
  - [How do you handle two people editing the same resource?](#how-do-you-handle-two-people-editing-the-same-resource)
  - [How would you scale it ten times?](#how-would-you-scale-it-ten-times)
- **Quality and reliability**
  - [How do you guarantee an event is published for every change?](#how-do-you-guarantee-an-event-is-published-for-every-change)
  - [What happens if the service goes down?](#what-happens-if-the-service-goes-down)

#### Why not just use a feature-flag or key-value config tool?

Related section · [The problem](#the-problem)

Those are great for **flags and simple values**. Our data was **large, structured and related**: skills reference connectors, routing rules reference queues. We needed **schemas, versioned history, cross-resource validation and audit**, which flag tools don't model.

##### How do you guarantee an event is published for every change?

Related section · [Transactional outbox, not dual writes](#2-transactional-outbox-not-dual-writes)

The **transactional outbox**. The version and the outbox row commit together, and a relay publishes from the outbox with **at-least-once** delivery. Consumers are **idempotent** because events carry the **version number**, so a duplicate or older event is simply ignored.

###### What happens if the service goes down?

Related section · [Push via events, with local caches](#1-push-via-events-with-local-caches)

Runtime traffic doesn't notice. Consumers serve from their **local cache** and keep **last-known-good** configuration. Only **editing** is unavailable until the service recovers.

###### How do you handle two people editing the same resource?

Related section · [Diagram 4: Data model](#diagram-4-data-model)

**Optimistic concurrency.** Each write says which version it's based on. If the live version has moved, the write returns a **conflict**, and the editor sees a **diff** to merge.

###### How would you scale it ten times?

Related section · [PostgreSQL plus Cassandra](#3-postgresql-plus-cassandra)

Reads are already served from **local caches**, so read traffic scales with consumers, not the service. Writes are low volume. The pressure would be **Cassandra history** and **Kafka fan-out**; I'd add **history compaction** for old versions and **partition** events by namespace.

------------------------------------------------------------------------

## Details to verify

These are reasonable assumptions written into the answers. Adjust any that differ: dates, team size, the exact stack (PostgreSQL and Cassandra split, Redis, outbox), the 1,500 peak reads per second, 20 ms p99, 12 consumers, the stale-routing bug and the 99.99% read availability. The 100+ requests per second, 10+ TB, and the three domains come from your resume.

## Updates

Record substantive corrections with the date and a link to the updated section. See [how to maintain the guides](Project%20Documents%20Index.md#maintaining-the-guides).
