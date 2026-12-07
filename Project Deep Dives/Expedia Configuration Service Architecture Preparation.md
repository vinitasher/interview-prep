# Expedia Configuration Service Architecture Preparation

[← All projects](Project%20Documents%20Index.md)

[Configuration Service project deep dive](Expedia%20Configuration%20Service.md) · [Details to verify](#details-filled-in)

Vinit Asher · Architecture deep dive · Expedia Group · 2020 to 2022

Use this document when an interviewer says "walk me through the architecture of something you built", "design a configuration or metadata service", or wants to go deep on consistency, eventing, storage or migration. Everything in a quote block is written to be read aloud. The companion summary is the [Configuration Service project deep dive](Expedia%20Configuration%20Service.md).

**Contents**

1.  [The system on one page](#the-system-on-one-page)
2.  [60-second architecture answer](#60-second-architecture-answer)
3.  [Five-minute whiteboard walkthrough](#five-minute-whiteboard-walkthrough)
4.  [Requirements and back-of-the-envelope numbers](#requirements-and-back-of-the-envelope-numbers)
5.  [Architecture diagrams](#architecture-diagrams)
6.  [Component deep dives](#component-deep-dives)
7.  [Key trade-offs at a glance](#key-trade-offs-at-a-glance)
8.  [Failure modes and how the design handles them](#failure-modes-and-how-the-design-handles-them)
9.  [The hardest problem: the stale-routing bug](#the-hardest-problem-the-stale-routing-bug)
10. [Questions: high-level architecture](#questions-high-level-architecture)
11. [Questions: data model and API](#questions-data-model-and-api)
12. [Questions: consistency and eventing](#questions-consistency-and-eventing)
13. [Questions: scale and performance](#questions-scale-and-performance)
14. [Questions: reliability and operations](#questions-reliability-and-operations)
15. [Questions: migration and adoption](#questions-migration-and-adoption)
16. [Questions: leadership and ownership](#questions-leadership-and-ownership)
17. [Questions: curveballs](#questions-curveballs)
18. [Questions to ask the interviewer](#questions-to-ask-the-interviewer)
19. [Details to verify](#details-filled-in)

## The system on one page

|                    |                                                                                                                                                                                                                                                                                         |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Names**          | The **Configuration Service**. Internally most people called it **Resource Manager**, because everything in it is a typed *resource*. Use either name, and say both once so the interviewer isn't confused.                                                                             |
| **What it stores** | *Design-time* data, meaning everything that describes how the systems should behave: virtual agents, skills, connectors, message templates (email, SMS, WhatsApp), routing rules, contact-center queues and business hours. Not *runtime* data about individual traveler conversations. |
| **Who uses it**    | Three domains (conversation, communication, contact center or CCaaS), about 12 consuming services, and producers like Conversation Studio, admin tools and bulk import.                                                                                                                 |
| **My role**        | Architect and lead engineer, me plus 4 engineers. I owned the resource and versioning model, API standards, event contract, storage split and migration approach, and wrote the core write path and the event publisher.                                                                |
| **Scale**          | 100+ requests per second sustained, read peaks around 1,500 per second, 10+ TB of versions and history, p99 read under 20 ms from cache, change propagation typically under 5 seconds.                                                                                                  |
| **Stack**          | Java 11, Spring Boot, PostgreSQL, Cassandra, Kafka, Redis, S3, JSON Schema, OpenAPI, Kubernetes, Grafana.                                                                                                                                                                               |
| **The one idea**   | **Immutable versions plus change events.** Every write creates a new version, "live" is a pointer, and consumers keep a local copy that changes are pushed to. The service is never in a traveler's request path.                                                                       |

### The five sentences to remember

1.  Everything is a **typed, namespaced resource** with a **schema** and an **immutable version history**.
2.  **Writes** are validated, use **optimistic concurrency**, and commit the version pointer and an **outbox row in one transaction**.
3.  An **outbox relay** publishes **change events to Kafka**, keyed by resource, at least once.
4.  Consumers use a **client SDK** that loads a **snapshot plus a Kafka offset**, replays from that offset, and serves from a **local cache** with last-known-good fallback.
5.  **PostgreSQL** holds small relational metadata and pointers, **Cassandra** holds large version documents and history, **Redis** fronts reads, and **S3** carries bulk import and export.

## 60-second architecture answer

> "The Configuration Service, which we called Resource Manager internally, is the single source of truth for design-time configuration across Expedia's conversation, communication and contact-center domains. Think virtual agents, skills, connectors, message templates, routing rules and queues.
>
> The core model is simple. Everything is a typed resource in a namespace, validated by a JSON schema, and every change creates an immutable version. Live and staging are just pointers to versions, so rollback is moving a pointer.
>
> On the write side, a stateless Spring Boot service validates the change, checks the version it was based on for optimistic concurrency, writes the version document to Cassandra, and then in one PostgreSQL transaction moves the pointer and writes an outbox row. A relay publishes that outbox row to Kafka.
>
> On the read side, consumers don't call us per request. They use a client SDK that loads a snapshot, subscribes to the change stream from the exact offset the snapshot was consistent with, and serves from a local cache. So changes go live in seconds without a deploy, and if our service is down, traveler traffic doesn't notice.
>
> It runs at more than a hundred requests per second over more than ten terabytes, and it's what Conversation Studio publishes to."

## Five-minute whiteboard walkthrough

Draw in this order. Each step is one box or arrow on the board, with what to say while drawing it.

### Step 1. Frame the problem (say it before drawing anything)

> "Before this service, each domain kept its configuration differently. Conversation used JSON files in Git, communication used a shared database that several services wrote to directly, and the contact center used a vendor admin console. One customer journey, like a chat that hands off to a phone agent, was configured in three places in three formats. Changes needed deploys, there was no audit history, and a schema change in one service broke others because they shared tables. I was asked to build one service that all three domains could use."

### Step 2. Requirements (write them in the corner)

> "Functionally, I needed create, read, update and promote for many resource types, a full version history with audit and rollback, cross-resource references, like a skill pointing at a connector, and a way to tell consumers that something changed.
>
> Non-functionally, reads matter far more than writes. Writes are a few per second from humans and tools. Reads are hundreds to thousands per second, but they can be served from caches. The big constraint is availability: configuration problems must never take down traveler traffic. Eventual consistency of a few seconds is fine, but lost updates and silent overwrites are not."

### Step 3. Producers and the API (left side of the board)

> "On the left are the producers: Conversation Studio, admin tools and bulk import from S3. They all go through one REST API. The URL shape is namespace, type, name, so for example the refund skill in the travel-support namespace. Every write carries an If-Match header with the version it was based on."

### Step 4. The service and the write path (middle)

> "In the middle is the service itself. It's stateless and autoscaled. A write goes through four steps. First, validate against the schema for that resource type and check that anything it references actually exists. Second, write the full version document to Cassandra, keyed by its content hash, so a retry just writes the same row. Third, in one PostgreSQL transaction, check the live pointer is still the version the editor started from, move the pointer, and insert an outbox row. If the pointer moved, the editor gets a 409 conflict and a diff. Fourth, an outbox relay publishes the event to Kafka and marks it sent."

### Step 5. Storage (bottom)

> "Storage is split by access pattern. PostgreSQL holds small, relational, transactional data: resource metadata, pointers, schema registry, outbox and audit. Cassandra holds the large version documents and the full history, which is where the ten terabytes live. Redis sits in front of reads for anything that isn't already cached in a consumer, and S3 holds import and export files and cold history."

### Step 6. Eventing and consumers (right side)

> "On the right is Kafka, with a config-changes topic partitioned by resource ID, so events for one resource stay in order. Consumers embed our client SDK. On startup, the SDK asks for a snapshot of the namespaces it cares about, and the snapshot comes back with the Kafka offset it's consistent with. It subscribes from that offset, not from latest, so there's no gap. It applies an event only if the version is newer than what it has, which makes duplicates harmless. And it reports its staleness, its version against live, every ten seconds."

### Step 7. Close with reliability and results

> "So the service is in the edit path, but never in the traveler's request path. If it's down, editing stops but runtime keeps serving last-known-good configuration. Changes reach every consumer in under five seconds, reads are under twenty milliseconds at p99, and three domains and about twelve services run on one API."

## Requirements and back-of-the-envelope numbers

Interviewers at staff level often ask you to justify sizes. These are consistent with the resume numbers (100+ RPS, 10+ TB) and are safe to say as approximations.

| Quantity                  | Number                                                                  | How to explain it                                                                                       |
|---------------------------|-------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Resource types            | About 25                                                                | Agents, skills, connectors, templates per channel, routing rules, queues, schedules, locales, and so on |
| Live resources            | About 2 million                                                         | Templates and routing rules multiply by brand, locale and channel, which is where the count comes from  |
| Versions stored           | About 400 million                                                       | Long history, plus bulk-generated versions from imports and automated localization                      |
| Average version document  | About 25 KB, some up to 2 MB                                            | Skills and flows are large JSON graphs, templates are small                                             |
| Total history             | 10+ TB in Cassandra                                                     | 400 million times about 25 KB, plus replication overhead counted separately                             |
| Writes                    | About 5 per second average, bursts of 200 per second during bulk import | Humans edit slowly, imports are batched and rate limited                                                |
| Reads hitting the service | 100+ per second sustained, about 1,500 per second peak                  | Mostly snapshots at consumer startup and during deploys, and cache misses                               |
| Reads served by consumers | Tens of thousands per second                                            | From in-process caches, never touching the service                                                      |
| Kafka events              | About 5 per second average, partitioned 24 ways                         | Low volume, so ordering and durability matter more than throughput                                      |

> "The important ratio is that real configuration reads are tens of thousands per second, but almost all of them are served from in-process caches. The service only sees snapshots and misses, which is why one modest cluster handles it."

## Architecture diagrams

### Diagram 1: System context

![Diagram 1](expedia-configuration-service-architecture-preparation-assets/diagram-1.svg)

### Diagram 2: Inside the service

![Diagram 2](expedia-configuration-service-architecture-preparation-assets/diagram-2.svg)

### Diagram 3: Write path with transactional outbox

![Diagram 3](expedia-configuration-service-architecture-preparation-assets/diagram-3.svg)

### Diagram 4: Promotion and rollback are pointer moves

![Diagram 4](expedia-configuration-service-architecture-preparation-assets/diagram-4.svg)

### Diagram 5: Consumer bootstrap without a gap

![Diagram 5](expedia-configuration-service-architecture-preparation-assets/diagram-5.svg)

### Diagram 6: Data model

![Diagram 6](expedia-configuration-service-architecture-preparation-assets/diagram-6.svg)

### Diagram 7: Migration and bulk ingestion

![Diagram 7](expedia-configuration-service-architecture-preparation-assets/diagram-7.svg)

## Component deep dives

Use these when the interviewer says "go deeper on that box".

### Resource model and namespaces

> "Every piece of configuration is a resource with five things: a namespace, a type, a name, a schema version and a version history. A namespace is an ownership boundary, usually a team or a brand plus a domain, like travel-support or vrbo-messaging. The type says which schema applies, like skill, connector, template or queue. The name is unique within the namespace and type. Making everything look the same was the key decision, because it meant one API, one event format, one permission model and one audit trail for twenty-five different kinds of configuration. Domain teams add a new type by registering a schema, not by asking us to write code."

### API design

| Operation        | Endpoint                                               | Notes                                         |
|------------------|--------------------------------------------------------|-----------------------------------------------|
| Read current     | `GET /v1/ns/{ns}/{type}/{name}?env=live`               | Returns body plus `ETag: v41`                 |
| Read a version   | `GET /v1/ns/{ns}/{type}/{name}/versions/{v}`           | Immutable, cacheable forever                  |
| Write draft      | `PUT /v1/ns/{ns}/{type}/{name}` with `If-Match`        | 409 on conflict, 422 on validation failure    |
| Promote          | `POST /v1/ns/{ns}/{type}/{name}:promote`               | Body names the version and target environment |
| Batch promote    | `POST /v1/changesets/{id}:promote`                     | Several resources move together               |
| History and diff | `GET .../versions?since=` and `GET .../diff?from=&to=` | Powers audit and the Studio diff view         |
| Snapshot         | `GET /v1/snapshots?ns=a,b&env=live`                    | Returns documents plus Kafka offsets          |
| Bulk import      | `POST /v1/imports` with an S3 URI                      | Async job, returns a job ID and a report      |

> "The API is resource-oriented and boring on purpose. Reads of a specific version are immutable, so they're cacheable forever. Writes need If-Match, so nobody can overwrite blindly. Validation errors come back as 422 with a JSON pointer to the failing field, which is what lets Studio show an error on the exact node. And every endpoint is in an OpenAPI spec that generates the Java SDK, so consumers never hand-write clients."

### Schema registry and compatibility

> "Each resource type has a JSON Schema with a major and minor version. Minor versions can only add optional fields. Removing or changing a field needs a new major version, and we run both majors side by side while consumers migrate. The registry checks compatibility when a schema is registered, so a breaking change is rejected in the producing team's CI instead of discovered in production. On top of the schema, we validate references: if a skill points at a connector, that connector must exist in the same environment, and you can't delete a connector that a live skill still uses."

### Versioning, pointers and changesets

> "Versions are immutable and identified by a number plus a content hash. The hash makes writes idempotent: if a retry sends the same content, we return the same version instead of creating a new one. Environments are pointers. Draft, staging and live each point at a version, so promotion and rollback are both just moving a pointer, which takes milliseconds and is fully audited.
>
> Some changes span resources, like a new connector and the skill that uses it. For those we have changesets. A changeset groups versions of several resources, and promoting it moves all the pointers in one PostgreSQL transaction and publishes one event per resource with a shared changeset ID. Consumers can wait until they've seen the whole changeset before applying it, so they never run a skill against a connector that isn't there yet."

### Concurrency control

> "We use optimistic concurrency, because conflicts are rare and editors are humans. Each write says which version it's based on. In the transaction, we lock the pointer row and compare. If it matches, we move it. If it doesn't, we return 409 with a diff, and Studio shows a three-way merge. We chose this over pessimistic locks because locks held by a browser tab that someone closed are a support nightmare."

### Storage split

| Store      | What lives there                                                                                        | Why                                                                        |
|------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| PostgreSQL | Namespaces, types, schema registry, resource metadata, pointers, changesets, outbox, audit, permissions | Small, relational, needs transactions and foreign keys. Tens of gigabytes. |
| Cassandra  | Version documents, keyed by `(resource_id, version)`, plus a content-hash lookup table                  | Large, append-only, read by key. Scales horizontally to 10+ TB.            |
| Redis      | Hot live versions and snapshots per namespace                                                           | Absorbs startup storms and cache misses. Safe to lose.                     |
| S3         | Import and export files, compacted cold history                                                         | Cheap and durable for bulk data.                                           |

> "The rule was: anything that needs a transaction goes in PostgreSQL, anything that's big and append-only goes in Cassandra. The write is ordered so that's safe. We write the version document to Cassandra first. If we then crash before the PostgreSQL commit, there's an orphan document that nothing points to, which is harmless and a sweeper cleans it up. We never have a pointer to a document that doesn't exist."

### Event contract

```json
{
  "eventId": "4f3c9a1e-…",
  "type": "resource.pointer.moved",
  "namespace": "travel-support",
  "resourceType": "skill",
  "name": "refund",
  "resourceId": "r_88123",
  "environment": "live",
  "version": 42,
  "previousVersion": 41,
  "contentHash": "sha256:9b1f…",
  "changesetId": "cs_5521",
  "schemaVersion": "skill/2.3",
  "actor": "user:jdoe",
  "occurredAt": "2021-09-14T15:02:11Z",
  "inline": null
}
```

> "Events are small notifications, not the full document. They carry the resource, the new and previous version, the content hash and the changeset. Small documents are inlined, large ones the consumer fetches by ID and version, which is immutable and cacheable. The topic is partitioned by resource ID, so events for one resource are in order. Delivery is at least once, and because every event has a version number, consumers simply drop anything that isn't newer than what they have. That makes duplicates and reordering across partitions harmless."

### Client SDK

> "The SDK is how we kept the service out of the request path. It does five things. It loads a snapshot with offsets on startup. It subscribes to the change topic from those offsets. It keeps an in-process cache and also writes it to local disk as last-known-good, so a pod can start even if our service is down. It gives application code a typed, read-only view, plus a listener for changes. And it emits two metrics, staleness and cache age. We owned the Java SDK, and other languages used a small sidecar that exposed the same thing over localhost."

### Security and multi-tenancy

> "Permissions are per namespace and per environment. Builders can write drafts, reviewers approve, and only publishers can move a live pointer, so production changes always involve two people. Connectors never store secrets, only a reference to a secret in the vault, and the runtime resolves it. Every pointer move writes an audit entry with who, what, when and a reason, which made compliance questions a query instead of an investigation."

### Observability and SLOs

| Signal             | Target                                                   |
|--------------------|----------------------------------------------------------|
| Read availability  | 99.99%                                                   |
| Write availability | 99.9% (editing can tolerate brief outages)               |
| p99 read latency   | Under 20 ms cached, under 80 ms uncached                 |
| Change propagation | p99 under 5 seconds from commit to every consumer        |
| Outbox lag         | Alert if the oldest unsent row is over 10 seconds old    |
| Consumer staleness | Alert if any consumer is behind live for over 30 seconds |

> "The metric that mattered most wasn't latency, it was propagation. We measured it end to end: commit time on the event, applied time in each consumer, and the difference as a histogram. That's how we could promise 'live in five seconds' and prove it."

### Deployment and disaster recovery

> "The service ran in two AWS regions. PostgreSQL had a primary in one region with a replica in the other, Cassandra replicated across both, and Kafka was mirrored. Writes went to the primary region only, because they're low volume and that kept concurrency simple. Reads and snapshots worked from either region. If the primary region failed, we could promote the replica, but even before that, nothing at runtime broke, because consumers had their caches. Our recovery-point objective for config was effectively zero for committed writes, and the recovery-time objective for editing was about thirty minutes."

## Key trade-offs at a glance

| Decision                 | Chosen                               | Alternative                                   | Why                                                                                                     |
|--------------------------|--------------------------------------|-----------------------------------------------|---------------------------------------------------------------------------------------------------------|
| How consumers get config | Push events plus local cache         | Read the service per request                  | Keeps the service out of the traveler path. Costs a few seconds of eventual consistency.                |
| Event publishing         | Transactional outbox                 | Write to DB then publish (dual write)         | Dual writes can lose events or publish uncommitted changes. The relay is cheap.                         |
| Storage                  | PostgreSQL plus Cassandra            | All PostgreSQL, or all Cassandra              | Transactions where needed, cheap horizontal history elsewhere. Costs two stores to run.                 |
| Concurrency              | Optimistic with If-Match             | Pessimistic locks                             | Conflicts are rare, and abandoned locks are painful.                                                    |
| Versions                 | Immutable, pointers for environments | Mutable rows with an audit log                | Rollback and "what was live at 3 p.m." become trivial. Costs storage, handled by compaction.            |
| Schema evolution         | Compatibility rules in a registry    | Free-form JSON                                | Stops producers breaking consumers. Costs some ceremony for breaking changes.                           |
| Event payload            | Thin notification, inline small docs | Always the full document                      | Keeps Kafka messages small for 2 MB skills. Costs a fetch for big changes.                              |
| Build vs buy             | Build                                | Feature-flag or key-value tools, a vendor CMS | Our data is large, structured and related, with references and promotion rules those tools don't model. |

## Failure modes and how the design handles them

| What fails                                    | What happens                                | Mitigation                                                                                          |
|-----------------------------------------------|---------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Config Service down                           | Editing stops. Runtime keeps working.       | Consumers serve from in-process cache and disk last-known-good.                                     |
| Kafka down or lagging                         | Changes are delayed, not lost.              | Outbox keeps rows until published. SDK polls a version endpoint every 60 seconds as a fallback.     |
| Relay crashes mid-publish                     | Some events published twice.                | At-least-once plus version checks in consumers makes duplicates no-ops.                             |
| Crash between Cassandra and PostgreSQL writes | Orphan version document.                    | Nothing points to it. A sweeper deletes orphans older than a day.                                   |
| Consumer restarts during a change             | Could miss the event (the real bug we had). | Snapshot carries offsets, SDK replays from them, staleness alert at 30 seconds.                     |
| Bad config promoted to live                   | Wrong behavior at runtime.                  | Promotion gates (schema, references, saved tests, approval), one-click rollback, canary namespaces. |
| Thundering herd on deploy                     | 1,500 snapshot reads per second.            | Redis snapshot cache per namespace, jittered startup, disk cache lets pods start without us.        |
| Breaking schema change                        | Consumers fail to parse.                    | Registry rejects incompatible minors, majors run side by side.                                      |
| Huge resource (2 MB skill)                    | Slow events and memory spikes.              | Thin events, fetch by ID, size limits per type, compression in Cassandra.                           |

## The hardest problem: the stale-routing bug

> "The hardest problem was a correctness bug during migration. After a change, some contact-center consumers ran a version behind for minutes, and in one case chats were routed to the wrong queue.
>
> I traced it to the gap between a snapshot and a stream. A consumer would restart, load a snapshot taken a moment before a change, and then subscribe to Kafka from latest. The change event landed in between, so it was skipped. Separately, one consumer group had lag spikes during deploys.
>
> I fixed it in the SDK. The snapshot now returns the Kafka offsets it's consistent with, and the SDK replays from exactly those offsets, so there's no window. I also added a staleness metric per consumer, its version against live, with an alert if it's behind for more than thirty seconds.
>
> Missed updates went to zero, and staleness became something we measure instead of something we find through bugs. The lesson I carry is that in any eventually consistent system, the dangerous part is the seam between the snapshot and the stream, so make consumers prove they're current."

## Questions: high-level architecture

### Walk me through the architecture.

Related section · [Architecture diagrams](#architecture-diagrams)

Use the [60-second answer](#60-second-architecture-answer), then offer: "I can draw it if that helps, or go deep on the write path, the consumer side or storage. Which is most useful?"

#### Why is it called Resource Manager?

Related section · [The system on one page](#the-system-on-one-page)

> "Because the core abstraction is a resource. Whether it's a skill, a template or a queue, it's a typed, namespaced resource with a schema and a version history. The official name was the Configuration Service, but teams called it Resource Manager, and I'll use both."

##### What problem did it actually solve, in business terms?

Related section · [The system on one page](#the-system-on-one-page)

> "Speed and safety of change. Before, a simple fix like a wrong message template or a routing rule needed a deploy and took days, and nobody could say what was live yesterday. After, changes went live in seconds, every change was reviewed and audited, and rollback was one click. That's also what made Conversation Studio possible, which took virtual-agent launches from over a week to under a day."

###### What's the difference between design-time and runtime data, and why does it matter?

Related section · [The system on one page](#the-system-on-one-page)

> "Design-time data describes how the system should behave, like a skill definition or a routing rule. Runtime data is what happens in a specific traveler's conversation. They have opposite shapes. Design-time data is written rarely by humans, read constantly by machines, needs versioning and review, and can be a few seconds stale. Runtime data is written constantly and needs to be fresh. Keeping them separate is why this service could be cache-heavy and eventually consistent without hurting anyone."

###### Where is the service in the request path?

Related section · [Diagram 1: System context](#diagram-1-system-context)

> "It isn't, and that's deliberate. It's in the edit path. Traveler requests hit the conversation runtime, routing or messaging, and those read configuration from their own in-process cache. The service is only called at startup for a snapshot, or for a cache miss on a large document."

###### Why not just use a feature-flag tool, a key-value store like Consul, or a CMS?

Related section · [Key trade-offs at a glance](#key-trade-offs-at-a-glance)

> "Those are great for flags and small values. Our data was large structured documents with relationships: skills reference connectors, routing rules reference queues and schedules. We needed schemas with compatibility rules, cross-resource validation, immutable history, multi-environment promotion with approvals, and change events. Flag tools don't model references or promotion, key-value stores give you no schema or history, and a CMS would have meant putting a vendor in our critical path. We did keep using a flag tool for actual feature flags."

###### If you started again today, what would you change?

Related section · [Key trade-offs at a glance](#key-trade-offs-at-a-glance)

> "Three things. Offset-consistent snapshots from day one, instead of after the stale-routing bug. Consumer-driven contract tests, so a producer's CI fails if they'd break a consumer. And validating references at write time across every type from the start, rather than adding it type by type. If I were building it now, I'd also treat agent configuration, like prompts, tool definitions and model settings, as first-class resource types, with promotion gated on evaluation results."

## Questions: data model and API

### How do you model resources that reference each other?

Related section · [Resource model and namespaces](#resource-model-and-namespaces)

> "A reference is a typed field in the schema, like connectorRef with a namespace, type and name. On write, we check the target exists in the same environment. On delete, we refuse if a live resource still references it. We keep a reverse index in PostgreSQL, so we can answer 'what uses this connector' instantly, which also powers impact analysis in Studio before someone edits a shared connector."

#### Do references pin a version or follow live?

Related section · [Versioning, pointers and changesets](#versioning-pointers-and-changesets)

> "They follow the environment by default, so a skill in live uses the connector that's live. For risky shared resources, you could pin a version explicitly. Changesets cover the common case where two things need to move together."

##### How do you version the schema itself?

Related section · [Schema registry and compatibility](#schema-registry-and-compatibility)

> "Each type has major and minor schema versions. Minor changes are additive and optional. Majors run side by side, the resource records which schema version it was written against, and the SDK can upgrade old documents on read with a registered migration function. We deprecate a major only when the registry shows no live resources and no consumers using it."

###### How do you handle very large resources?

Related section · [Storage split](#storage-split)

> "Some skills were up to two megabytes of JSON. We set size limits per type, compressed documents in Cassandra, kept events thin with a fetch by ID and version, and made those fetches cacheable forever because versions are immutable. We also offered a field projection on reads, so a consumer that only needs a template's SMS body doesn't download every channel."

###### How would you support querying, like "find every template that mentions a refund policy"?

Related section · [API design](#api-design)

> "Not from the primary stores. We'd stream change events into a search index, OpenSearch, and serve queries from there. It's eventually consistent, which is fine for search, and it keeps query load away from the write path."

## Questions: consistency and eventing

### What consistency guarantees does it give?

Related section · [Event contract](#event-contract)

> "Writes are strongly consistent per resource, because the pointer move is a PostgreSQL transaction with optimistic concurrency. Reads through the API are read-your-writes for the editor, because we read pointers from the primary. Consumers are eventually consistent, typically under five seconds, with per-resource ordering from Kafka partitioning and a measured staleness bound."

#### How do you guarantee an event is published for every change?

Related section · [Diagram 3: Write path with transactional outbox](#diagram-3-write-path-with-transactional-outbox)

> "The transactional outbox. The pointer move and the outbox row commit in the same transaction, so either both happen or neither does. A relay reads unsent rows in order, publishes them, and marks them sent. If it crashes after publishing but before marking, it publishes again, which is fine because consumers ignore events that aren't newer."

##### Why not change data capture with Debezium instead of a polling relay?

Related section · [Key trade-offs at a glance](#key-trade-offs-at-a-glance)

> "That's a valid alternative, and I'd consider it today. CDC on the outbox table removes the polling and gives lower latency. We started with a polling relay because it was simple, our write rate was a few per second, and it didn't need another piece of infrastructure the team had to learn. The outbox table is the contract either way, so switching later is cheap."

###### How do you handle ordering?

Related section · [Event contract](#event-contract)

> "Per resource, Kafka gives us order because the topic is keyed by resource ID. Across resources we don't promise order, and we don't need it except for related changes, which is what changesets are for. And because every event carries a version, even an out-of-order event can't move a consumer backwards."

###### Exactly-once?

Related section · [Event contract](#event-contract)

> "We don't try for exactly-once delivery. We do at-least-once delivery with idempotent consumers, which gives exactly-once effect. Version numbers make applying the same event twice a no-op."

###### How do in-flight conversations handle a change mid-conversation?

Related section · [Client SDK](#client-sdk)

> "A conversation is pinned to the version of the agent and skills it started with. New conversations get the new version. That's why the SDK keeps a few recent versions in memory, not just the latest. It avoids a traveler seeing a flow change halfway through."

###### How do you know a consumer is up to date?

Related section · [Diagram 5: Consumer bootstrap without a gap](#diagram-5-consumer-bootstrap-without-a-gap)

> "Every consumer reports its staleness, the live version minus the version it has, every ten seconds, and we alert if it's behind for more than thirty seconds. We also measure end-to-end propagation as a histogram, from commit to applied in each consumer. That turns 'is it current?' from a guess into a dashboard."

## Questions: scale and performance

### How would you scale it ten times?

Related section · [Requirements and back-of-the-envelope numbers](#requirements-and-back-of-the-envelope-numbers)

> "Reads already scale with consumers, not with us, because they're served from local caches. Snapshot load would grow, so I'd make snapshots incremental, a base plus deltas, and serve them from a CDN-style cache. Writes are tiny, but bulk imports would grow, so I'd keep them as rate-limited background jobs. The real pressure is Cassandra history and event fan-out, so I'd add compaction for old versions, keeping every version for ninety days and then only promoted versions, move cold history to S3, and partition topics by domain."

#### Where's the bottleneck today?

Related section · [Failure modes and how the design handles them](#failure-modes-and-how-the-design-handles-them)

> "Deploy storms. When a big consumer fleet redeploys, hundreds of pods ask for snapshots at once, which is where the 1,500 per second peak comes from. We handled it with per-namespace snapshot caching in Redis, jittered startup, and the disk cache, which lets pods start without calling us at all."

##### How did you get p99 under 20 milliseconds?

Related section · [Observability and SLOs](#observability-and-slos)

> "Most reads hit Redis with a precomputed live document. Versions are immutable, so a cache entry for a specific version never needs invalidation, only the pointer does, and the pointer is tiny. Uncached reads were a PostgreSQL pointer lookup plus one Cassandra key read, which was under 80 milliseconds at p99."

###### How did you size the Cassandra cluster?

Related section · [Requirements and back-of-the-envelope numbers](#requirements-and-back-of-the-envelope-numbers)

> "About ten terabytes of documents with a replication factor of three, so roughly thirty terabytes on disk before compression, and compression roughly halved it. We ran around eighteen nodes across two regions, sized for disk and compaction headroom rather than throughput, because the read and write rates were modest. The partition key was resource ID plus a version bucket, so a resource with a long history doesn't create one huge partition."

## Questions: reliability and operations

### What happens if the service goes down?

Related section · [Deployment and disaster recovery](#deployment-and-disaster-recovery)

> "Runtime traffic doesn't notice. Consumers keep serving from their in-process cache, and new pods start from the last-known-good copy on disk. Only editing and promotion are unavailable until we recover. That property was the single most important requirement."

#### What if someone promotes a bad configuration?

Related section · [Diagram 4: Promotion and rollback are pointer moves](#diagram-4-promotion-and-rollback-are-pointer-moves)

> "Prevention first: schema validation, reference checks, saved conversation tests in Studio that block promotion, and two-person approval for live. Then blast radius: we could promote to a canary namespace first. And recovery: rollback is moving the live pointer back, which takes seconds and propagates like any other change."

##### How did you test it?

Related section · [The hardest problem: the stale-routing bug](#the-hardest-problem-the-stale-routing-bug)

> "Unit and contract tests on the API from the OpenAPI spec. Integration tests with real PostgreSQL, Cassandra and Kafka in containers. Chaos tests where we killed the relay, Kafka and the service during writes and checked consumers converged with no missed versions. And a nightly reconciliation job that compared every consumer's view to live and reported any drift."

###### What did you monitor?

Related section · [Observability and SLOs](#observability-and-slos)

> "Outbox lag, propagation time, consumer staleness, API latency and errors by client, Cassandra and PostgreSQL health, and snapshot request rate. The two alerts that paged were outbox lag over ten seconds and any consumer stale for over thirty seconds."

## Questions: migration and adoption

### How did you migrate three domains without a big bang?

Related section · [Diagram 7: Migration and bulk ingestion](#diagram-7-migration-and-bulk-ingestion)

> "One resource type at a time. For each type, we extracted from the old store into S3, transformed it into the resource model, validated it with the same schemas as the API, and wrote it through the API so every rule applied. Anything invalid went into a reconciliation report for the owning team. Then we ran shadow reads, where the consumer read both old and new and logged differences, and only cut over when differences were zero for a week. The old store went read-only, then away."

#### How did you get domain teams to adopt it?

Related section · [Diagram 7: Migration and bulk ingestion](#diagram-7-migration-and-bulk-ingestion)

> "By making the first type a win for them. We started with message templates, where changes needed deploys and the communication team felt the pain most. Once they could change a template in seconds with history and rollback, the other teams asked for it. We also did the integration work for the first consumer in each domain ourselves, and the SDK made it a dependency plus a few lines of code."

##### What pushback did you get?

Related section · [Key trade-offs at a glance](#key-trade-offs-at-a-glance)

> "The contact-center team worried about putting a new service between them and their vendor platform. I showed them it wasn't in their request path, that their runtime would keep working if we were down, and we agreed on a staleness SLO. The stale-routing bug later tested that trust, and how fast we found it, fixed it in the SDK and added the alert is what kept it."

## Questions: leadership and ownership

### What exactly did you do, versus the team?

Related section · [Configuration Service ownership](Expedia%20Configuration%20Service.md#what-i-owned-and-what-the-team-owned)

> "I owned the architecture: the resource and versioning model, API standards, the event contract, the storage split and the migration approach. I wrote the core write path and the event publisher myself, and later the snapshot-offset fix in the SDK. The team owned the SDK's caching, the per-domain import pipelines, the admin UI and operations. Domain teams owned their schemas and moving their services over."

#### How did you make the big decisions?

Related section · [Key trade-offs at a glance](#key-trade-offs-at-a-glance)

> "Through short design docs with the alternatives written down, reviewed with the domain leads. The PostgreSQL plus Cassandra split was the most debated, because two stores means more to operate. I made the case with numbers: history projected past ten terabytes, which would make PostgreSQL painful, and pointer updates needing transactions, which Cassandra doesn't do well. We agreed, and I wrote down what would make us revisit it."

## Questions: curveballs

### Isn't two databases over-engineering for a hundred requests per second?

Related section · [Storage split](#storage-split)

> "For the request rate, yes. But the request rate wasn't the driver, the data volume and the access patterns were. Ten terabytes of append-only history and a few gigabytes of transactional pointers want different stores. If the history had been a hundred gigabytes, I'd have kept everything in PostgreSQL."

#### Why not store configuration in Git, GitOps-style?

Related section · [Key trade-offs at a glance](#key-trade-offs-at-a-glance)

> "One domain already did, and it was part of the problem. Git gives you history and review, but no schema enforcement across repos, no references, no runtime change events, and non-engineers using Studio can't open pull requests. We did support config as code: teams could keep resources in a repo and a CI step applied them through the API, so Git became one producer, not the store."

##### How is this different from a service registry or a secret manager?

Related section · [The system on one page](#the-system-on-one-page)

> "A service registry is about where things are, and a secret manager is about protecting credentials. This is about how things should behave. We integrated with both: connectors reference endpoints and secrets by name, and the runtime resolves them, so we never stored a secret."

###### How would you design this for AI agents today?

Related section · [Key trade-offs at a glance](#key-trade-offs-at-a-glance)

> "I'd keep the same core and add agent resources: prompts, tool definitions, model and parameter settings, guardrail policies, and evaluation suites. The big change is the promotion gate. Instead of only saved test conversations, promoting a new prompt or tool version would require an evaluation run against a golden set, with scores attached to the version. Because versions are immutable, every agent trace can record exactly which prompt and tool versions it used, which makes regressions explainable. That's essentially how I'd connect this service to the evaluation platform I built later."

## Questions to ask the interviewer

- "How does your team manage configuration and design-time data today, and where does it hurt?"
- "Is configuration in your runtime request path, or cached at the edge of each service?"
- "How do you roll back a bad configuration change, and how long does it take?"

## Details to verify

These are plausible details written into the answers. Change any that differ before an interview. **From the resume:** the three domains, standardized APIs, eventing and data ingestion, 100+ requests per second and 10+ TB. **From the existing deep dive:** the stack, PostgreSQL plus Cassandra split, transactional outbox, team of 4, about 12 consumers, 1,500 peak reads per second, 20 ms p99, the stale-routing bug and 99.99% read availability. **New in this document:** the "Resource Manager" explanation, about 25 resource types, 2 million resources, 400 million versions, 25 KB average and 2 MB maximum document size, the endpoint list, changesets, the event payload, the sidecar for non-Java consumers, the two-region deployment and recovery targets, the 18-node Cassandra cluster, history compaction after 90 days, the migration order starting with message templates, shadow reads, and the contact-center pushback.
