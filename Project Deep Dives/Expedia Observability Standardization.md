# Expedia Observability Standardization

[← All projects](Project%20Documents%20Index.md)

Vinit Asher · Project deep dive · Expedia Group · 2024

Use this project for **observability and SRE**, **disagreeing with your manager**, **prioritizing reliability against features** and **cross-team standards**.

[Details to verify](#details-filled-in) lists assumptions in the draft. Check those details before using them in an interview.

**Contents**

1.  [At a glance](#at-a-glance)
2.  [30-second version](#30-second-version)
3.  [Two-minute walkthrough](#two-minute-walkthrough)
4.  [The problem](#the-problem)
5.  [What I owned and what the team owned](#what-i-owned-and-what-the-team-owned)
6.  [Architecture](#architecture)
7.  [Key decisions and trade-offs](#key-decisions-and-trade-offs)
8.  [The disagreement with my manager](#the-disagreement-with-my-manager)
9.  [Hardest technical challenge](#hardest-technical-challenge)
10. [Results and how we measured them](#results-and-how-we-measured-them)
11. [What I'd do differently](#what-id-do-differently)
12. [Interviewer follow-up questions](#interviewer-follow-up-questions)
13. [Details to verify](#details-filled-in)
14. [Updates](#project-guide-updates)

------------------------------------------------------------------------

## At a glance

|                    |                                                                                                                                                                                      |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **What it is**     | A shared **observability context** library, standard metrics instrumentation, Grafana dashboards and a unified health-monitoring framework across Expedia Group services in our area |
| **My role**        | Proposed it, led it and built the core library; one other engineer worked with me full-time for six weeks                                                                            |
| **Team**           | Me plus 1 engineer, then service teams onboarding their own services                                                                                                                 |
| **Stack**          | OpenTelemetry (Java and Python SDKs), Micrometer, Prometheus, Grafana, Datadog, Spring Boot and FastAPI middleware, PagerDuty, SLO definitions as code                               |
| **Scale**          | About **40 services** onboarded                                                                                                                                                      |
| **Outcomes**       | Incident **detection and resolution time down about 70%**; incidents first reported by customer support dropped from about a third to under 5%                                       |
| **Signature idea** | **One context, one vocabulary**: every request carries the same correlation and service context, and every service emits the **same named metrics** with the same labels             |

------------------------------------------------------------------------

## 30-second version

About two years ago, every service in our area emitted metrics differently, and roughly **a third of our incidents** were reported by **customer support before our own alerts**. I convinced my manager to fund a **six-week, two-person effort** alongside the feature roadmap. We built a **shared observability context** that every service uses, **standard metrics**, **Grafana dashboards** for health, throughput, latency, SLAs and deployments, and onboarded services onto **one health-monitoring framework**. Incident **detection and resolution time dropped about seventy percent**.

------------------------------------------------------------------------

## Two-minute walkthrough

The problem wasn't a lack of data. Services emitted plenty of metrics, but every team **named them differently**, used **different labels** and **different latency statistics**. Some reported averages, some p95. Some services had dashboards, some didn't. When something broke across services, we couldn't **follow a request** through them, and in the previous two quarters, about **a third of incidents** were found by **customer support first**.

My manager wanted the whole next quarter on **new agent features** for a launch. I disagreed, with **data**: the incident list, detection and resolution times for each, and an estimate that about **a fifth of sprint capacity** was going to firefighting. I proposed a **balanced plan**: two engineers, including me, for **six weeks**, everyone else on features, with a **checkpoint at week three**. My manager agreed.

The core was a **shared observability context**: a small library for **Java and Python** that, at the edge of every service, creates or continues an **OpenTelemetry trace**, attaches a **correlation ID**, **service, version, environment and tenant**, and propagates them into logs, metrics and outbound calls. On top of that, a **standard metrics set**: the **RED metrics**, rate, errors and duration, per endpoint, with **fixed names and labels**, plus **dependency metrics** for every outbound call, and a **deployment marker**.

Because every service emitted the same vocabulary, we could build **one set of Grafana dashboards** that works for **any service**: health, throughput, latency, **endpoint SLAs** and deployments. And we defined **SLOs as code**, with **error-budget alerts** instead of raw threshold alerts.

We onboarded about **forty services**, the launch still **hit its date**, and incident detection and resolution time dropped about **seventy percent**. The dashboards also caught a **latency regression** in the first week after launch, before customers felt it.

------------------------------------------------------------------------

## The problem

- **Inconsistent metrics**: different names, labels and statistics across services.
- **No end-to-end tracing**: a request couldn't be followed across services.
- **Missing dashboards** for many services; the ones that existed weren't comparable.
- **Threshold alerts** that were either noisy or silent.
- **Customers and support found incidents first**, about a third of the time.

------------------------------------------------------------------------

## What I owned and what the team owned

**I owned:** the proposal and the case to my manager, the **observability context library** design and core code, the **metric naming standard**, the **dashboard templates**, and the **SLO-as-code** format. I onboarded the first five services myself.

**The other engineer owned:** the Python middleware, the Grafana provisioning, and the onboarding automation. **Service teams** onboarded their own services with a checklist and a one-line integration, and owned their SLO targets.

------------------------------------------------------------------------

## Architecture

### Diagram 1: Telemetry architecture

![Diagram 1](expedia-observability-standardization-assets/diagram-1.svg)

### Diagram 2: One trace across HTTP and Kafka

![Diagram 2](expedia-observability-standardization-assets/diagram-2.svg)

### Diagram 3: From SLO to page

![Diagram 3](expedia-observability-standardization-assets/diagram-3.svg)

**Components, in words you can say aloud:**

- **Observability context.** One library, two languages. It guarantees that every request has a **trace**, a **correlation ID** and the same **service labels**, and that they flow into **logs, metrics and outbound calls**.
- **Standard metrics.** **Fixed names and labels**, so one query works for every service. **Histograms**, not averages, so we can compute **percentiles** correctly.
- **Dashboard templates.** One template, chosen by service name. New services get dashboards **automatically** when they onboard.
- **SLOs as code.** Each service defines its SLOs in a **YAML file** in its repo. We generate **burn-rate alerts**, which fire when the error budget is being consumed too fast, instead of on single spikes.
- **Health framework.** Standard **liveness and readiness** endpoints, **dependency checks**, and **synthetic probes** for key journeys.
- **Deployment markers.** Every deploy is an **annotation** on every dashboard, which answers "did a deploy cause this?" in seconds.

------------------------------------------------------------------------

## Key decisions and trade-offs

### Jump to a decision or story

- [A library, not just a document](#1-a-library-not-just-a-document)
- [Low-cardinality labels](#2-low-cardinality-labels)
- [Burn-rate alerts instead of thresholds](#3-burn-rate-alerts-instead-of-thresholds)
- [A balanced plan instead of an either-or](#4-a-balanced-plan-instead-of-an-either-or)
- [Hardest technical challenge](#hardest-technical-challenge)
- [The disagreement with my manager](#the-disagreement-with-my-manager)

### 1. A library, not just a document

A naming standard on a wiki would have been ignored. A **library that emits the standard automatically** made compliance the **default**. It cost us maintaining SDKs in two languages, which was worth it.

### 2. Low-cardinality labels

Teams wanted labels like user ID on metrics. That **explodes cardinality** and cost. I kept metric labels to a **fixed, small set**, and put high-cardinality detail in **traces and logs**, linked by trace ID.

### 3. Burn-rate alerts instead of thresholds

Threshold alerts were noisy. **Burn-rate alerts** on SLOs fire on what users feel and how fast the budget is going, which cut pages while catching real problems **sooner**.

### 4. A balanced plan instead of an either-or

I didn't ask for the quarter. I asked for **two people for six weeks**, with a **week-three checkpoint**. A **small, reversible bet** is much easier for a manager to say yes to.

------------------------------------------------------------------------

## The disagreement with my manager

**Situation:** My manager wanted the team to spend the whole next quarter on **new agent features** for a launch. I believed our **observability was the bigger risk**: about **a third of incidents** in the previous two quarters were reported by **customer support before our alerts**.

**Task:** Convince my manager that observability was a **launch risk, not a nice-to-have**, without stalling the roadmap.

**Action:** I brought **data**, not opinion: the incident list, how long each took to **detect and resolve**, and an estimate that about a **fifth of sprint capacity** was going to **firefighting**. I connected it to the launch: we'd be shipping features into a system we **couldn't see into**. Then I proposed a **balanced plan**: two engineers, including me, for **six weeks**, everyone else on features, with a **checkpoint at week three**.

**Result:** My manager agreed. We onboarded the services onto **one health-monitoring framework**, detection and resolution time dropped about **seventy percent**, the launch **hit its date** with one lower-priority feature moved by a sprint, and the dashboards caught a **latency regression** in the first week after launch.

**Learning:** Frame the trade-off in **business terms**, bring **data**, and offer a **small, reversible bet** with a checkpoint.

------------------------------------------------------------------------

## Hardest technical challenge

**Situation:** Traces **broke** at our **Kafka** boundaries and in **async** code. A request that went through a queue showed up as two unrelated traces, which defeated the point.

**Task:** Make one trace follow a request end to end, including through **queues, thread pools and Python async** code.

**Action:** I added **trace context to Kafka message headers** in the producer wrapper and **restored it** in the consumer wrapper, as a **span link** for batch consumers. For Java thread pools, the library **wraps executors** so context moves with the task. For Python, we used **contextvars** and instrumented our async HTTP client. Then I wrote a **trace-completeness check**: a synthetic request through a known multi-service path, verified every hour, alerting if the trace is broken.

**Result:** End-to-end traces worked across the main journeys, including queued work, and the completeness check caught **two regressions** from library upgrades before anyone else noticed.

**Learning:** Observability needs its **own tests**, or it quietly decays.

------------------------------------------------------------------------

## Results and how we measured them

| Metric                           | Result                                          | How it's measured                               |
|----------------------------------|-------------------------------------------------|-------------------------------------------------|
| Detection and resolution time    | **About 70% lower**                             | Incident records, two quarters before and after |
| Incidents found by support first | **About a third to under 5%**                   | Incident source field                           |
| Coverage                         | About **40 services** on the framework          | Onboarding registry                             |
| Alert noise                      | Pages down about **40%**                        | PagerDuty, same period                          |
| Launch                           | **Hit its date**; one feature moved by a sprint | Release plan                                    |

------------------------------------------------------------------------

## What I'd do differently

1.  **Make onboarding part of the service template**, so new services start instrumented instead of onboarding later.
2.  **Agree SLOs with product**, not just engineering, so targets reflect what users care about.
3.  **Add journey-level SLOs** earlier, like "itinerary saved successfully," which is what the conversation debugger taught me.

------------------------------------------------------------------------

## Interviewer follow-up questions

### Browse questions by topic

- **Quality and reliability**
  - [What would you measure first on a new service?](#what-would-you-measure-first-on-a-new-service)
  - [Average or percentile latency?](#average-or-percentile-latency)
  - [How do you avoid alert fatigue?](#how-do-you-avoid-alert-fatigue)
- **Ownership and adoption**
  - [How did you get forty teams to adopt it?](#how-did-you-get-forty-teams-to-adopt-it)
- **Reflection**
  - [How does this connect to your AI agent work?](#how-does-this-connect-to-your-ai-agent-work)

#### What would you measure first on a new service?

Related section · [Diagram 3: From SLO to page](#diagram-3-from-slo-to-page)

The **RED metrics**, rate, errors and duration per endpoint as **histograms**, the **dependency calls** with outcomes, **saturation** like pool and queue usage, and **deployment markers**. Then one **SLO** that reflects what a user experiences.

##### Average or percentile latency?

Related section · [Low-cardinality labels](#2-low-cardinality-labels)

**Percentiles**, from **histograms**. Averages hide the slow tail that users feel. And you can't average percentiles across instances, which is why we standardized on histograms.

###### How do you avoid alert fatigue?

Related section · [Burn-rate alerts instead of thresholds](#3-burn-rate-alerts-instead-of-thresholds)

**Burn-rate alerts on SLOs**, multi-window, so short spikes don't page but a sustained budget burn does. Every alert links to the **dashboard and a runbook**.

###### How did you get forty teams to adopt it?

Related section · [The disagreement with my manager](#the-disagreement-with-my-manager)

The library was a **one-line integration**, dashboards appeared **automatically**, and I onboarded the first five services myself so others could copy them. Once teams saw their own dashboards appear, most onboarded themselves.

###### How does this connect to your AI agent work?

Related section · [What I'd do differently](#what-id-do-differently)

Directly. Agents add new spans, like **model calls, tool calls and graph nodes**, but they're the same idea: one **correlation ID** through every node, tool and model call, **outcome classes**, and **missing telemetry is unknown, not healthy**.

------------------------------------------------------------------------

## Details to verify

These are reasonable assumptions written into the answers. Adjust any that differ: 2024 as the date, the specific stack, about 40 services, the 40% drop in pages, the under-5% support-first figure, and the Kafka trace-propagation challenge. The manager disagreement and six-week plan come from your Behavioral Questions file; the 70% figure and dashboard list are from your resume.

## Updates

Record substantive corrections with the date and a link to the updated section. See [how to maintain the guides](Project%20Documents%20Index.md#maintaining-the-guides).
