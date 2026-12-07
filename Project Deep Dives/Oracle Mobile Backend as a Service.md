# Oracle Mobile Backend as a Service

[← All projects](Project%20Documents%20Index.md)

Vinit Asher · Project deep dive · Oracle · 2013 to 2016

Use this project for **building a cloud product from early stage**, **full-stack ownership**, **API platform design** and **product thinking** (strategic planning, positioning and requirements).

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

|                    |                                                                                                                                                                                                                                                                            |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **What it is**     | Oracle's cloud **mobile backend as a service** (later Oracle Mobile Cloud Service): a platform where enterprise mobile developers get **APIs, auth, push notifications, offline sync, storage, analytics and connectors** to enterprise systems without building a backend |
| **My role**        | Senior developer across **strategic planning, product positioning, requirements**, the **frontend**, the **API layer** and the **backend**                                                                                                                                 |
| **Team**           | About 40 engineers at launch; I led a feature area of about 5                                                                                                                                                                                                              |
| **Stack**          | Java EE and Spring, Node.js for custom API implementations, Oracle Database, Oracle JET and Knockout for the portal, REST and OpenAPI (then Swagger and RAML), OAuth 2.0, APNs and GCM for push, Docker                                                                    |
| **Scale**          | Launched as a public Oracle Cloud service; hundreds of enterprise tenants                                                                                                                                                                                                  |
| **Outcomes**       | Mobile teams went from months building a backend to days; the custom API and connector model became the base for Oracle's later chatbot platform                                                                                                                           |
| **Signature idea** | **Design the API first, implement anywhere**: a mobile developer defines an API contract, gets a **mock immediately**, and backend developers implement it in **Node.js** against **connectors** to enterprise systems                                                     |

------------------------------------------------------------------------

## 30-second version

At Oracle I was a senior developer on the **mobile backend-as-a-service** cloud product. It gave enterprise mobile developers **APIs, authentication, push notifications, offline sync, storage and connectors** to systems like **SAP, Oracle E-Business Suite and SOAP services**, without building a backend. I worked across the whole thing: **strategic planning, positioning and requirements**, the **developer portal**, the **API layer** and the **backend**. My signature piece was **API-first design**: define the contract, get a **mock instantly**, then implement it in **Node.js** over our connectors.

------------------------------------------------------------------------

## Two-minute walkthrough

Around 2013, enterprises wanted mobile apps for their employees and customers, but their data lived in **SAP, Oracle E-Business Suite, Siebel** and old **SOAP services**. Every mobile team ended up building a **custom backend** just to expose that data safely to phones, and it took **months**.

MBaaS was the platform for that. It had **platform APIs** every app needs: **user management and OAuth**, **push notifications** across iOS and Android, **storage**, **offline data sync** and **analytics**. And it had **custom APIs**: a mobile developer could **design an API** in the portal, with resources, methods and example payloads, and immediately get a **working mock**, so the app team could start right away. Then a backend developer **implemented** it in **Node.js**, calling **connectors** that handled the hard parts of **REST, SOAP and ICS integrations**, including auth, transformation and error mapping.

Besides engineering, I was part of **strategic planning and positioning**: I interviewed customers and wrote **requirements** for the custom API and connector features, and I helped position the product against **mobile backend startups** by focusing on what they couldn't do: **secure connectivity to enterprise systems**.

On the engineering side I built parts of the **developer portal**, the **API designer and mock server**, the **API gateway layer** with policies for **auth, rate limits and logging**, and the **connector framework** on the backend.

The result was that a mobile team could go from an idea to a working app on real enterprise data in **days instead of months**, and the **custom API and connector model** later became the foundation for **Oracle's chatbot platform**, which I moved to next.

------------------------------------------------------------------------

## The problem

- **Every mobile project built a custom backend**, mostly glue to enterprise systems.
- **Enterprise systems were hard to reach**: SOAP, custom auth, firewalls and slow responses.
- **Mobile and backend teams blocked each other**: the app couldn't start until the API existed.
- **Security and governance** for mobile access to enterprise data were reinvented each time.

------------------------------------------------------------------------

## What I owned and what the team owned

**I owned:** requirements and design for the **custom API designer and mock server**, the **connector framework** core, parts of the **API gateway policies**, and portal features for API design and testing. I contributed to **positioning and planning** with product management.

**Other teams owned:** push, storage and sync, analytics, identity integration, and cloud operations.

------------------------------------------------------------------------

## Architecture

### Diagram 1: Platform architecture

![Diagram 1](oracle-mobile-backend-as-a-service-assets/diagram-1.svg)

### Diagram 2: API-first lifecycle

![Diagram 2](oracle-mobile-backend-as-a-service-assets/diagram-2.svg)

### Diagram 3: Idempotent writes to a slow backend

![Diagram 3](oracle-mobile-backend-as-a-service-assets/diagram-3.svg)

**Components, in words you can say aloud:**

- **Mobile backend.** A container for one app's APIs, users and policies, with its own **keys and roles**.
- **API designer and mock.** The mobile developer defines the **contract** with examples, and a **mock** serves those examples immediately.
- **Node.js implementations.** Each custom API runs in a **sandboxed Node.js container**, with an SDK for platform APIs and connectors.
- **Connectors.** Wrap enterprise systems: **SOAP to JSON**, auth schemes, **timeouts and retries**, and **error mapping** into clean HTTP errors.
- **Gateway.** One place for **auth, rate limits, logging and analytics**.
- **Lifecycle.** APIs move from **draft to published** with **versioning**, so apps on an old version keep working.

------------------------------------------------------------------------

## Key decisions and trade-offs

### Jump to a decision or story

- [API-first with instant mocks](#1-api-first-with-instant-mocks)
- [Node.js for custom APIs](#2-nodejs-for-custom-apis)
- [Connectors as first-class objects](#3-connectors-as-first-class-objects)
- [Hardest technical challenge](#hardest-technical-challenge)

### 1. API-first with instant mocks

It let **mobile and backend teams work in parallel**, which was the single biggest time saving. The trade-off was keeping mocks and implementations **in sync**, which we handled by **validating responses against the contract** in the test console.

### 2. Node.js for custom APIs

Oracle was a Java company, and Java was the obvious choice. But **mobile developers knew JavaScript**, and Node.js was a better fit for **lightweight, I/O-heavy glue code**. We chose Node.js for implementations and kept the **platform in Java**.

### 3. Connectors as first-class objects

Instead of each API calling enterprise systems directly, **connectors** owned **auth, transformation, timeouts and error mapping**. One connector served **many APIs**, and a credential change was **one update**.

------------------------------------------------------------------------

## Hardest technical challenge

**Situation:** Enterprise SOAP backends were often **slow and unreliable**, sometimes taking **20 seconds or more**, while mobile clients timed out at **10**. Users retried, which sent **duplicate requests**, and some of those were **writes**, like submitting an expense.

**Task:** Make slow enterprise systems usable from mobile, and stop **duplicate writes**.

**Action:** I added **per-connector timeouts** below the client timeout, so the API returned a clear **"pending"** response instead of hanging. For writes, the client SDK sent an **idempotency key**, and the connector layer **stored the key and the result**, so a retry **returned the original outcome** instead of writing again. For slow reads, we added **response caching** with per-resource TTLs, and for long operations, an **async pattern**: return a job ID and send a **push notification** when it finishes.

**Result:** Duplicate writes from retries effectively **stopped**, and timeout errors seen by apps dropped by about **eighty percent**.

**Learning:** **Unknown outcomes** are the hardest part of distributed systems. That's the same lesson behind my later feedback-write and booking-retry designs: **idempotency keys and reconciliation first**.

------------------------------------------------------------------------

## Results and how we measured them

| Metric                    | Result                                                                 | How it's measured              |
|---------------------------|------------------------------------------------------------------------|--------------------------------|
| Time to first working app | **Months to days**                                                     | Customer pilots and onboarding |
| Adoption                  | **Hundreds** of enterprise tenants                                     | Cloud tenant count             |
| Timeouts seen by apps     | About **80% lower** after connector changes                            | Gateway logs                   |
| Reuse                     | Custom API and connector model reused in **Oracle's chatbot platform** | Platform lineage               |

------------------------------------------------------------------------

## What I'd do differently

1.  **Contract tests between mocks and implementations** from the start, run in the deploy pipeline.
2.  **Simpler pricing and onboarding.** Positioning was strong, but the enterprise sales process slowed self-service adoption.
3.  **Observability for connectors**, with per-backend latency dashboards, which customers asked for constantly.

------------------------------------------------------------------------

## Interviewer follow-up questions

### Browse questions by topic

- **Ownership and adoption**
  - [What did "strategic planning and positioning" mean for an engineer?](#what-did-strategic-planning-and-positioning-mean-for-an-engineer)
- **Design**
  - [How did you secure mobile access to enterprise data?](#how-did-you-secure-mobile-access-to-enterprise-data)
- **Quality and reliability**
  - [How did offline sync handle conflicts?](#how-did-offline-sync-handle-conflicts)
- **Reflection**
  - [What carried over to your later work?](#what-carried-over-to-your-later-work)

#### What did "strategic planning and positioning" mean for an engineer?

Related section · [What I owned and what the team owned](#what-i-owned-and-what-the-team-owned)

I joined **customer interviews**, turned them into **requirements** for the API and connector features, and helped write the **positioning** against mobile backend startups. Our message was simple: they were great for consumer apps, but we were the only one with **secure, governed access to your enterprise systems**.

##### How did you secure mobile access to enterprise data?

Related section · [Architecture](#architecture)

**OAuth** for users, a **mobile backend ID** per app, **roles** on each API, and the **gateway** enforcing all of it. Connectors held **backend credentials** server-side, so phones never saw them, and on-premise systems were reached through a **secure tunnel**.

###### How did offline sync handle conflicts?

Related section · [Diagram 3: Idempotent writes to a slow backend](#diagram-3-idempotent-writes-to-a-slow-backend)

The sync layer kept a **local store** on the device with **versions** per object. On reconnect, it pushed changes with the version they were based on, and conflicts were resolved by a **policy per resource**: server wins, client wins, or **ask the user**.

###### What carried over to your later work?

Related section · [What I'd do differently](#what-id-do-differently)

Three things: **API-first contracts**, **connectors as reusable objects**, and **idempotency for unknown outcomes**. The connector model went straight into **Oracle Digital Assistant's custom components**, and the contract-first habit is how I approach agent tools and **MCP** today.

------------------------------------------------------------------------

## Details to verify

These are reasonable assumptions written into the answers. Adjust any that differ: the 2013 to 2016 dates, team sizes, the stack details, the slow-SOAP idempotency challenge and the 80% figure, the offline sync conflict policy, and hundreds of tenants. Your role across planning, positioning, requirements, frontend, API and backend comes from your resume.

## Updates

Record substantive corrections with the date and a link to the updated section. See [how to maintain the guides](Project%20Documents%20Index.md#maintaining-the-guides).
