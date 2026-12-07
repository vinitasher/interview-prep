# Rippling Staff Engineer System Design Interview Preparation

Vinit Asher · Role: **Staff Software Engineer, Workflows Platform** (Automation Platform team: Workflow Studio, triggers and execution infrastructure), from your [recruiter prep](Rippling%20Staff%20Workflows%20Platform%20Recruiter%20Preparation.md). Because of that, the workflow engine is design 1 here · Prepared 25 Nov 2026. Built on the 8 steps in [System Design Master Template](../../General%20Preparation/System%20Design%20Master%20Template.md), in the same format as the [Adyen Staff system design prep](../Adyen/Adyen%20Staff%20Engineer%20System%20Design%20Interview%20Preparation.md). Everything in a shaded quote block is written to be read aloud. Purple blocks are where to bring up AI and agents without being asked. **Contents**

1.  [One-page quick reference (read this first)](#1-one-page-quick-reference)
2.  [How the round runs, and what they score](#2-how-the-round-runs-and-what-they-score)
3.  [Rippling context: compound startup, employee graph, one platform](#3-rippling-context-what-to-know-and-lines-to-drop)
4.  [Your opening and the 60-minute plan](#4-your-opening-and-the-60-minute-plan)
5.  [Design 1: Workflow automation, Workflow Studio and the offboarding cascade (most likely for your team)](#5-design-1-workflow-automation-workflow-studio-and-the-offboarding-cascade)
6.  [Design 2: Permissions across every app, on the employee graph](#6-design-2-permissions-across-every-app-on-the-employee-graph)
7.  [Design 3: Global payroll run](#7-design-3-global-payroll-run)
8.  [Design 4: Event aggregation and enrichment (monitoring, user activity)](#8-design-4-event-aggregation-and-enrichment-monitoring-user-activity)
9.  [Shorter prompts: delivery billing, rate limiter, notifications, news feed, card authorization](#9-shorter-prompts-what-to-say-in-two-minutes-each)
10. [The AI layer: agents on the employee graph](#10-the-ai-layer-agents-on-the-employee-graph)
11. [Expedia proof points, mapped to Rippling](#11-expedia-proof-points-mapped-to-rippling)
12. [Questions to ask](#12-questions-to-ask-pick-two-or-three)
13. [Research: what candidates report, and sources](#13-research-what-candidates-report-and-sources)
14. [Assumptions to check](#14-assumptions-to-check)

## 1. One-page quick reference

The one idea to carry into the room

Rippling is **one database of employees** (the employee graph) with many products on top: payroll, benefits, identity and SSO, device management, spend, and more. Almost every Rippling design question is really: "An attribute of an employee changed. Which permissions, workflows, payments and devices must change too, correctly, once, and in what order?" Say that sentence early, and every design below falls out of it.

| If they ask…                                                          | Your core shape (30 seconds)                                                                                                                                                                                                                                                                      | The invariant you say out loud                                                                      |
|-----------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| [**Workflow automation / offboarding (your team, most likely)**](#5-design-1-workflow-automation-workflow-studio-and-the-offboarding-cascade) | Transactional outbox on the HR write, event bus, trigger matcher, durable workflow instances, idempotent per-connector actions with retries, approvals and compensation.                                                                                                                          | Every triggered action runs effectively once, and a terminated person loses access by the deadline. |
| [Permissions / RBAC across apps](#6-design-2-permissions-across-every-app-on-the-employee-graph)                                 | Policies are rules over graph attributes ("managers in Engineering can see salaries of people in their reporting chain"). Compile rules to dynamic groups, maintain membership incrementally from graph change events, check with O(1) lookups, filter lists by pushing group IDs into the query. | No one ever sees a field they lost access to, after the change is acknowledged.                     |
| [Payroll](#7-design-3-global-payroll-run)                                                        | Effective-dated inputs, frozen snapshot per pay run, deterministic gross-to-net calculator, double-entry ledger, funding then disbursement through a payments rail, state machine with idempotency keys.                                                                                          | Every employee is paid exactly once, the right amount, on payday, and the ledger always balances.   |
| [Event aggregation / monitoring / user activity](#8-design-4-event-aggregation-and-enrichment-monitoring-user-activity)                 | SDK and collectors into Kafka, stream job that dedupes, enriches from a versioned employee-graph cache, windows by event time with watermarks, writes to an OLAP store; raw events to a lake for offline recompute.                                                                               | An event is counted once, against the attributes that were true when it happened.                   |
| [Delivery billing (in-memory, OOD)](#9a-delivery-billing-and-payouts-reported-onsite-in-memory-with-concurrency)                             | Driver and Delivery classes, money in long cents or BigDecimal, rate times duration, running totals, thread safety with a lock per driver or atomic counters.                                                                                                                                     | Never use double for money.                                                                         |
| [Rate limiter](#9b-rate-limiter-for-the-public-api)                                                  | Token bucket per tenant plus per API key, atomic in Redis with a Lua script, local fallback if Redis is down.                                                                                                                                                                                     | One noisy tenant can't starve the others.                                                           |

Five phrases that signal Staff

- "Let me name the invariant first, then design to protect it."
- "This is a **fan-out of consequences** from one change to the employee graph."
- "I'd make every step **idempotent** and the workflow **durable**, so retries are boring."
- "Effective dating matters here: a change can be entered today but take effect last Monday or next Friday."
- "Here's what I'd build first, and what I'd defer until we hit ten times the load."

Numbers to have ready

- Assume **about 20,000 customer companies** and **a few million employees** on the graph (estimate, say so)
- Payroll: **1M paychecks** on a busy payday, concentrated on the 15th and the last day of the month
- Graph change events: **a few hundred a second** average, **thousands** at peak (bulk imports)
- Permission checks: **tens of thousands a second**, p99 under 10 ms
- Offboarding: access revoked across all apps in **under 5 minutes**

Timing for a 60-minute round

5 min clarify and invariant · 3 min numbers · 5 min API · 5 min data model · 10 min diagram · 18 min deep dives · 6 min failure modes · 5 min trade-offs and 10x · leave 3 minutes for questions. If it's 45 minutes, cut the API to two endpoints and do one deep dive.

## 2. How the round runs, and what they score

Reported loop (from candidate posts and prep guides, not confirmed for your role): recruiter screen, a technical phone screen that is sometimes coding and sometimes system design, then an onsite with coding, one system design, a hiring manager or project deep dive, and a values round. A Blind thread for Staff says the first two rounds can be elimination rounds (one system design, one manager and project), and results often come the same day. Design rounds are usually around 60 minutes.

Prompts candidates have actually reported are a mix of generic and Rippling-flavored: a monitoring system with real-time and offline processing, a user behavior data collection system (Staff phone screen), event aggregation and enrichment, a delivery billing and payout system with concurrency, and a news feed with personalization and scraping. Prep guides add the domain prompts: employee graph with access control, global payroll, the offboarding workflow engine, and spend management with real-time card authorization. This doc covers the domain ones in full and maps the generic ones onto them, because the same patterns apply.

What Staff is graded on, in my read of the reports: you drive the conversation, you pick the hard part yourself, you name correctness rules for money and access, you make clear trade-offs, and you talk about operating the thing (rollout, migration, on-call), not just drawing it. Rippling is known for moving fast with a big Python codebase, so pragmatic "what I'd ship first" answers land better than a perfect diagram.

## 3. Rippling context: what to know and lines to drop

**ELI5:** Most companies buy one app for payroll, one for laptops, one for logins, one for expense cards, and then spend forever keeping them in sync. Rippling keeps **one notebook about every employee** and builds all the apps on that notebook. When you write "Sam moved to Engineering in London" in the notebook once, Sam's pay, taxes, laptop, app logins and card limits all update by themselves.

- **Compound startup.** Parker Conrad's thesis: build many products at once on a shared platform, instead of one product and then bolt-ons. The products are better because they share data, permissions, workflows, reporting and policies. The cost is a huge, tightly coupled platform, which is exactly what system design rounds probe.
- **The employee graph.** The system of record: people, their role, department, manager, location, employment type, compensation, start and end dates, plus their devices, apps, cards and documents. Payroll is the "hook": because companies have to keep payroll accurate to pay people, the graph is accurate up to the minute, and everything else can trust it.
- **Shared platform primitives.** One permissions model that cascades across all products, one workflow engine, one reporting layer, one policy engine, a common data model and public API. Rippling's own engineering post says a single change to permissions can cascade across the whole product portfolio.
- **Custom objects and App Studio.** Customers can add their own objects, fields and apps on the same graph, and pull in data through connectors. The CTO, Albert Strasheim, describes the platform as a system of triggers, record, work, compute and action, with AI agents reading a unified catalog of objects. He names evals and observability for agents as open problems, which is your sweet spot.
- **Product lines:** HR Cloud (HRIS, payroll, benefits, time, recruiting), IT Cloud (identity, SSO, device management, app provisioning), Spend (corporate cards, expenses, bill pay), and Global (EOR, global payroll).
- **Your team.** The Workflows Platform posting (verified 3 Nov) says the Automation Platform team owns **Workflow Studio, triggers and execution infrastructure**, with visual, code and AI-assisted workflow creation that combines **deterministic execution with AI**. Workflow Studio lets customers define triggers, conditions, routing and actions across connected data, including creating a workflow in natural language and reviewing it before it's published.
- **Stack.** The posting lists **Python, Go, React, MongoDB, Temporal, Kafka and AWS** as preferred. So in the design round, it's natural to build on Temporal for durable execution and Kafka for events, and to say "a document store like MongoDB" for definitions and run metadata. Code in Java if they let you choose, and say why: it's what you interview in.

> One thing I find compelling about Rippling is that most of the hard problems are really one problem: **a change to the employee graph has consequences** across payroll, access, devices and spend, and those consequences have to be correct, ordered, and happen once. That's the kind of platform problem I like, because if you solve it well once, every product team gets it for free.

## 4. Your opening and the 60-minute plan

### Intro (40 seconds, if they ask)

> I'm a software engineer at Expedia, where my recent work combines production agent development with shared platform engineering. I implemented a model-centered tool-selection workflow for our trip-planning agent, and built a pipeline that compares versions on the same simulated conversations. Separately, I redesigned our evaluation platform from Kubernetes jobs and Spark into a Python-native pipeline and SDK that teams run in their own repositories, and another team got its whole evaluation suite running from the docs without our help. Before Expedia, I worked on platform services at Oracle, including the Digital Assistant. The common thread is **reliable orchestration other teams can build on**, which is exactly what a workflow platform is.

### How you'll run it (say right after the prompt)

> Before I draw anything, I'd like about five minutes to clarify the problem and agree on the one rule this system must never break. Then I'll do quick numbers, sketch the API and data model, and draw the main write path and read path. I'd like to spend most of the time going deep on the two hardest parts, then finish with failure modes, how I'd roll it out, and what changes at ten times the scale. If you want me to spend more time anywhere, steer me.

Write the invariant in a box at the top of the whiteboard. Point back at it in the deep dive and in failure modes. That's the move from the master template that most candidates never make.

## 5. Design 1: Workflow automation (Workflow Studio and the offboarding cascade)

Most likely for the Workflows Platform team If the prompt is anything about workflows, automation, triggers, job scheduling or "when X happens in HR, do Y in IT," this is your design. Learn it first.

**ELI5:** HR clicks "terminate Sam, last day Friday 5 pm." That one click has to cause twenty things in other systems: lock Sam's laptop, remove Sam from Slack, Google, GitHub and Salesforce, hand Sam's files to the manager, cancel Sam's company card, compute the final paycheck, and start COBRA paperwork. Some of those apps will be slow or down. The workflow engine is the **reliable to-do list** that keeps trying each job until it's done, does each job only once, and tells a human when something truly fails.

Likely prompt: "Design Workflow Studio," "Design the workflow engine that terminates IT access and recovers devices when HR terminates an employee," "Design Rippling Workflow Studio," or the generic "Design a workflow or job orchestration system." The same answer covers onboarding (create accounts, ship laptop, enroll benefits).

### 1a. Clarifying questions

> Are workflows defined by Rippling, by customers, or both? I'm assuming both: built-in onboarding and offboarding, plus customer-defined workflows with a trigger, conditions and actions, like "when someone's department changes to Sales, add them to Salesforce and notify their manager."
>
> What triggers exist? I'd assume graph changes, scheduled dates like "30 days before visa expiry," and external events from connected apps.
>
> Timing: is termination immediate or effective dated? I'll assume both, including "at 5 pm in the employee's time zone on their last day," and an urgent "revoke now" for involuntary terminations.
>
> Do steps need human approval or human tasks, like "manager confirms laptop returned"? I'm assuming yes.
>
> What's the deadline? I'd say access to identity and SSO must be gone within five minutes of the effective time, and everything else within an hour, with an alert if not.

### 1b. Requirements

Functional

- Workflow definitions: trigger, conditions, ordered or parallel steps, waits, approvals, branches
- Triggers: graph change events, schedules and effective dates, webhooks
- Actions across products and 600+ third-party apps (revoke, deprovision, transfer data, lock or wipe device, notify)
- Run history per employee, with status of every step, retry and skip by admins
- Versioned definitions: running instances keep the version they started with

Non-functional

- Durable: no workflow lost across deploys or crashes
- Effectively once per action (at-least-once delivery plus idempotent actions)
- Identity revocation within 5 minutes of effective time, p99
- Per-app rate limits respected; one slow app never blocks others
- Tenant isolation and fairness: one company's 5,000-person layoff can't stall everyone
- Full audit trail

> The invariant: **every triggered action runs effectively once, and a terminated person's access is gone by the deadline**. If those two hold, everything else is a feature.

### 1c. Numbers

> Five million employees, with maybe fifteen percent annual turnover, is about **750 thousand offboardings a year**, and the same number of onboardings, so a few thousand a day. Each has about twenty steps, so **a hundred thousand step executions a day** for these two alone. Customer workflows might be ten times that, so call it a **million steps a day**, around twelve a second average.
>
> The steps are cheap. The peaks are what matter: a layoff of five thousand people at one company at 9 am means a hundred thousand steps in minutes, mostly calls to the same few apps like Google and Slack, which have strict rate limits. So the hard part isn't throughput, it's **fairness, rate limits and retries** against slow external APIs.

### 1d. API

#### API sketch (collapsed when printed)

```text
POST /v1/workflows                     {name, trigger:{type, filter}, steps:[...], version}
POST /v1/workflows/{id}/publish        → {version}
POST /v1/events                        {companyId, type:"employee.terminated", employeeId, effectiveAt, eventId}
GET  /v1/runs?employeeId=..            → [{runId, workflowId, version, status, steps:[{name, status, attempts, lastError}]}]
POST /v1/runs/{runId}/steps/{stepId}/retry | /skip | /approve      (audited, permissioned)
```

### 1e. Data model

| Entity             | Key fields                                                               | Notes                                                                       |
|--------------------|--------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| WorkflowDefinition | workflowId, version, companyId, trigger, steps DAG                       | Immutable once published.                                                   |
| WorkflowRun        | runId, workflowId, version, companyId, subjectId, triggerEventId, status | Unique on (workflowId, triggerEventId), which dedupes triggers.             |
| StepExecution      | runId, stepId, status, attempt, idempotencyKey, nextAttemptAt, result    | The idempotency key is runId plus stepId, sent to every connector.          |
| Timer              | runId, fireAt                                                            | Effective-dated starts, waits, retries with backoff.                        |
| ConnectorCall      | idempotencyKey, app, request hash, response                              | Lets us return the saved result if we retry a call that actually succeeded. |

### 1f. High-level design

![Workflow engine architecture](rippling-staff-engineer-system-design-interview-preparation-assets/diagram-1.svg)

> HR terminates Sam. The termination and an outbox event commit together. The **trigger matcher** reads the event, finds every workflow definition whose trigger matches, and creates a run for each, with a unique key on workflow plus event ID, so a duplicate event creates nothing.
>
> If the termination is effective Friday at 5 pm, the run starts by setting a **durable timer**. The scheduler fires it, and the orchestrator advances the run. The orchestrator is a **state machine** that persists every transition before acting, which is exactly what Temporal gives us, so I'd build the execution layer on Temporal rather than write one, and I'll come back to how.
>
> Each step is put on a **task queue for its app**. Workers take tasks, call the app with an idempotency key, and report the result. Failures are retried with exponential backoff and jitter. After the retry budget, the step goes to a human task, and the run shows exactly what's stuck.
>
> For offboarding, the steps are ordered on purpose: first **kill sessions and disable SSO**, which in one call cuts off every app that uses Rippling as the identity provider. Then the slower per-app deprovisioning and data transfer. Then device lock, card cancel and payroll. So even if GitHub's API is down, Sam can't log in, because SSO is already off.

### 1g. Deep dives to offer

#### Deep dive 1: Exactly-once effects from at-least-once delivery

> Events will be delivered twice, workers will crash after calling Slack but before recording success, and we'll retry. So I design for at-least-once everywhere and make **effects idempotent**.
>
> Three layers. One, runs are unique on workflow plus trigger event, so a duplicate event is a no-op. Two, every step execution has a stable **idempotency key**, run ID plus step ID, that's the same on every retry. Three, connectors use it. If the app supports idempotency keys, we pass it. If not, we make the action **naturally idempotent**: "ensure user is suspended" rather than "toggle," and "remove from group" checks membership first. And we log every connector call by key, so a retry of a call that actually succeeded returns the saved response.

#### Deep dive 2: Fairness and third-party rate limits during a layoff

> A five-thousand-person layoff generates a hundred thousand tasks, and Google's admin API might allow a few hundred calls a minute per customer domain. If tasks went into one FIFO queue, every other company's onboarding would wait behind it.
>
> So I queue by **app and company**, and the dispatcher does weighted fair scheduling across companies. Each app has a token bucket per customer credential, since the limit is on the customer's OAuth token, and a global one for our own quotas. Identity revocation steps get a **priority lane**, because they carry the security deadline. And when an app returns 429, we honor its Retry-After for that credential only.

#### Deep dive 3: Building it on Temporal

> Your posting lists Temporal, so I'd say plainly: I'd build execution on Temporal rather than write a durable engine, because durable timers, replay, retries and history are exactly what it does, and they're easy to get subtly wrong.
>
> The design choice that matters is how customer workflows map onto it. Customers never write Temporal code. I'd have one generic **interpreter workflow**: its input is a pinned, validated definition version and the trigger event, and it walks the definition's steps, calling one **activity per action**. Activities are where side effects live, so they carry the idempotency key, the retry policy and the per-app rate limiting. The interpreter itself stays deterministic, which is Temporal's main rule.
>
> Three Temporal-specific things I'd mention. One, **versioning**: when we change the interpreter itself, running workflows must replay on the old logic, so we use worker versioning or patch markers, and we test replay against recorded histories in CI. Two, **history size**: a workflow that loops or waits for months, like "every year on their anniversary," uses continue-as-new so its history doesn't grow forever. Three, **multi-tenancy**: task queues by workload class and tenant tier, so a big layoff at one customer can't starve the workers for everyone else, plus per-tenant limits on concurrent workflows.

#### Deep dive 4: Triggers at scale (matching millions of events against thousands of definitions)

> Every graph change is a candidate trigger, and every company can have hundreds of active workflows. Evaluating every definition against every event doesn't scale. So the trigger matcher keeps an **index per company**: event type, and which fields the trigger watches, like "department changed." An event only evaluates definitions indexed under its type and changed fields, and then their conditions, which are compiled from the same rule language as permissions.
>
> Scheduled triggers, like "thirty days before a visa expires," aren't polled. When the date field is written, we compute the fire time and create a durable timer, and if the date changes, we cancel and recreate it. Events come off Kafka partitioned by company, so triggers for one employee fire in order, and run creation is unique on definition plus event ID, so a redelivered event doesn't double-start anything.

#### Deep dive 5: Natural-language workflow creation, deterministic execution

> The posting talks about combining deterministic execution with AI, and Workflow Studio already lets customers describe a workflow in words. The way I'd keep that safe is a hard line: **AI writes the definition; it never executes it**. The model turns "when someone moves to Sales, give them Salesforce and tell their manager" into the same typed definition a human would build in the visual editor. Then the same validator runs: are the trigger, fields and actions real, does the author have permission for each action, does it touch anything destructive.
>
> Then a **dry run** against the last thirty days of real events shows "this would have run for 14 people and done these 42 actions," and the admin reviews and publishes. Execution is then fully deterministic. Where a step genuinely needs judgment, like routing a request to the right approver from free text, it's an explicit "AI decision" step with typed outputs, a fallback path, and its inputs and output recorded in the run history, so it can be evaluated offline on recorded cases, the way I evaluated agent changes on simulated conversations at Expedia.

#### Deep dive 6: Rehires, cancellations and changing definitions

> HR often cancels a termination or rehires someone a week later. So a run listens for a **cancel signal**: if the termination is reversed before the effective time, the timer is cancelled and nothing happens. After it has run, we don't blindly undo; we trigger the onboarding workflow, because re-creating access is itself a set of idempotent "ensure" actions. And a definition change never touches running instances: each run pins its version, and admins can opt to migrate.

### 1h. Code you can sketch: an idempotent step executor

#### Java code (collapsed when printed)

```java
// Runs one workflow step safely under at-least-once delivery.
public final class StepExecutor {

    private final StepStore steps;          // durable store of StepExecution rows
    private final ConnectorRegistry apps;   // per-app clients (Google, Slack, GitHub, internal services)
    private final RateLimiter limiter;      // token bucket per (app, customer credential)

    public StepExecutor(StepStore steps, ConnectorRegistry apps, RateLimiter limiter) {
        this.steps = steps; this.apps = apps; this.limiter = limiter;
    }

    public void execute(StepTask task) {
        // Stable key: the same on every retry of this step, so the app can dedupe.
        String key = task.runId() + ":" + task.stepId();

        // Claim the step with a conditional update (status PENDING -> RUNNING, attempt = attempt + 1).
        // If another worker already claimed or finished it, this returns false and we stop.
        if (!steps.tryClaim(task.runId(), task.stepId(), task.expectedAttempt())) return;

        // Respect the customer's API quota for this app; if empty, reschedule without burning an attempt.
        if (!limiter.tryAcquire(task.app(), task.credentialId())) {
            steps.reschedule(task, Duration.ofSeconds(limiter.secondsUntilToken(task.app(), task.credentialId())));
            return;
        }

        try {
            // "Ensure" semantics: ensureSuspended, ensureRemovedFromGroup. Safe to repeat.
            ActionResult result = apps.get(task.app()).perform(task.action(), task.params(), key);
            steps.markSucceeded(task.runId(), task.stepId(), result);   // orchestrator advances the run
        } catch (RetryableException e) {
            // 429, 5xx, timeouts: exponential backoff with jitter, capped.
            if (task.expectedAttempt() + 1 >= task.maxAttempts()) {
                steps.escalateToHuman(task, e.getMessage());           // shows up in the admin inbox
            } else {
                long base = (long) Math.min(3600, Math.pow(2, task.expectedAttempt()) * 5);
                long jitter = ThreadLocalRandom.current().nextLong(base / 2 + 1);
                steps.reschedule(task, Duration.ofSeconds(base / 2 + jitter));
            }
        } catch (PermanentException e) {
            // 4xx like "user not found": for a deprovision step that's actually success.
            if (task.action().isRemoval() && e.isNotFound()) {
                steps.markSucceeded(task.runId(), task.stepId(), ActionResult.alreadyDone());
            } else {
                steps.escalateToHuman(task, e.getMessage());
            }
        }
    }
}
```

### 1i. Failure modes

| What breaks                                              | Effect                             | Mitigation                                                                                                                                    |
|----------------------------------------------------------|------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| Third-party app down for hours                           | Steps for that app pile up         | Per-app queues isolate it; SSO already revoked so no access risk; SLA alert to the admin with the exact step                                  |
| Orchestrator crash mid-run                               | Run paused                         | State persisted before every action; another worker resumes from the last transition                                                          |
| Bug in a definition (wipes laptops on department change) | Destructive mass action            | Destructive actions need an explicit confirm or approval step; blast-radius cap (pause if over N wipes per hour per company); dry-run preview |
| Clock and time zone errors                               | Access revoked a day early or late | Store effective time as an instant plus the zone used; show "revokes at 5:00 pm PT Friday" to HR before confirming                            |

> AI angle
>
> Two places AI helps here. First, **authoring**: an admin types "when someone moves to Sales, give them Salesforce and Gong and tell their manager," and an agent drafts the workflow definition, which goes through the same validator and a dry run on real recent events before publishing. Second, **remediation**: when a step escalates, an agent reads the error, the app's docs and similar past failures, and proposes a fix, like "the admin's Google token lost the directory scope, reconnect it." It proposes; a human approves anything destructive. It's the same discipline I used at Expedia: compare a change on the same set of recorded or simulated cases before rolling it out gradually.

## 6. Design 2: Permissions across every app, on the employee graph

**ELI5:** A permission at Rippling isn't "Alice can see Bob." It's a **rule**: "anyone who is a manager can see the salaries of the people who report to them." When Bob gets a new manager, nobody edits a permission. The rule simply gives the new manager access and takes it from the old one, everywhere: in payroll, in reports, in the IT app. The hard part is making that fast and never wrong.

Likely prompt: "Design the permissions system for Rippling," "Design role-based access control that works across all our products," or "Design the employee graph with strict access control." This is the most Rippling-specific design, so it's the one to know cold.

### 2a. Clarifying questions

> A few questions first. Who are the principals? I'm assuming employees, admins, managers, and also API keys and third-party apps, and now AI agents acting for a user.
>
> What does a permission grant? I'd model it as three parts: **who** gets it, **what** they can do, like view or edit a field or run payroll, and **on whom**, the set of employees it applies to. Is that the right shape?
>
> Are the "who" and "on whom" sets defined by rules over employee attributes, like department, location, or reporting chain, rather than lists of names? I'm assuming yes, and that they update automatically as the graph changes.
>
> How fine-grained? I'm assuming field level, so a manager might see title and start date but not salary or SSN.
>
> How fresh must a change be? If someone is demoted or terminated, I'd say access must be gone within seconds for checks, and within a few minutes in downstream apps.
>
> And is it per company, fully tenant-isolated, with customers able to define custom roles and custom objects? I'm assuming yes.

### 2b. Requirements

Functional

- Admins define roles (permission profiles): subject rule, actions and fields, target rule
- Rules over graph attributes: department, location, level, employment type, custom fields, reporting chain ("all reports, direct and indirect")
- `check(principal, action, resource)` for single objects
- `filter`: list or report "every employee I can see," with field masking
- "Why can I see this?" and "who can see Bob's salary?" explanations for admins and audits
- Cascade to external apps: group and role membership pushed to SSO and SCIM apps

Non-functional

- Correctness over availability: fail closed on sensitive fields
- Check p99 under 10 ms; filtered list adds under 50 ms
- Revocation visible to checks within 5 seconds of the change committing
- Absolute tenant isolation
- Every grant, change and sensitive read is audited
- Works for a 5-person company and a 50,000-person company

> The invariant I'll protect: **once a change that removes access is acknowledged, no check or list returns that data again**. Slightly late grants are an annoyance. Late revocations are a security incident. So the design leans toward revocations being fast and checks failing closed.

### 2c. Numbers

> Let me assume about twenty thousand companies and five million employees on the graph. Most companies are small, but a few have tens of thousands of employees, and those drive the worst case.
>
> Permission checks: every page load and API call does several, so I'll assume **thirty thousand checks a second** at peak. Graph changes are much rarer: a few hundred a second on average, but a bulk import or reorg can change **fifty thousand employees at once**.
>
> The expensive case is a reorg in a big company. If a VP's org of ten thousand people moves, every "reporting chain" rule touching them needs recomputing. So reads dominate, ten thousand to one, and that says: **precompute on write, keep checks cheap on read**, and make the write side handle bursts asynchronously.

### 2d. API

#### API sketch (collapsed when printed)

```text
POST /v1/roles                                  {name, subjectRule, grants:[{action, fields[], objectType}], targetRule}
POST /v1/roles/{roleId}/assignments             {principalId | subjectRule}
POST /v1/authz/check                            {principal, action, objectType, objectId, field?}  → {allow, reasonId, version}
POST /v1/authz/filter                           {principal, action, objectType}  → {predicate | groupIds[], maskedFields[]}
GET  /v1/authz/explain?principal=..&object=..   → {path: role → rule → matched attributes}
GET  /v1/authz/who-can?action=view&field=salary&object=emp_123   → {principals[]}
```

> The important one is `filter`. Most real traffic is "show me a list" or "run this report," and you can't call check ten thousand times. So filter returns something the data layer can push into the query, like a set of group IDs the target must belong to, plus the fields to mask. Every response carries a **version**, so a caller can say "evaluate at least as fresh as version N," which is how we avoid showing stale access right after a change.

### 2e. Data model

| Entity                | Key fields                                                              | Notes                                                                                                             |
|-----------------------|-------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| Employee (graph node) | companyId, employeeId, attributes (effective-dated), managerId, version | Source of truth. Changes emitted through an outbox.                                                               |
| ReportingClosure      | companyId, ancestorId, descendantId, depth                              | Closure table so "is X in Y's chain" is one indexed lookup. Rebuilt for a subtree when a manager changes.         |
| Role                  | roleId, companyId, subjectRule, targetRule, grants\[\], version         | Rules stored as an AST, not code.                                                                                 |
| DynamicGroup          | groupId, companyId, ruleHash, ruleAst                                   | Every distinct rule compiles to one group. Shared across roles that use the same rule.                            |
| GroupMembership       | companyId, groupId, employeeId, sinceVersion                            | Materialized. Also kept as a bitmap per group for fast filters.                                                   |
| RelativeGrant         | roleId, relation (e.g. "reports of subject")                            | Targets relative to the viewer are resolved through the closure table at check time, not materialized per viewer. |
| AuthzChangelog        | companyId, version, change                                              | Monotonic per company. Drives cache invalidation and downstream SCIM pushes.                                      |

> I'd keep the graph and the permission tables in a relational store, sharded by **company ID**, because every query is scoped to one tenant and we need transactions when a role changes. The materialized memberships live next to them, and a cache of compiled roles and group bitmaps sits in memory in the authorization service, keyed by company and version.

### 2f. High-level design

![Permissions architecture](rippling-staff-engineer-system-design-interview-preparation-assets/diagram-2.svg)

> Let me walk through it. On the **write side**, an admin edits a role, or HR changes an employee. That write commits to the graph with an **outbox row** in the same transaction, so the change event can never be lost. The event bus delivers changes ordered per company.
>
> The **membership materializer** is the heart of it. Every rule compiles into a dynamic group. When an employee's department changes, it doesn't re-evaluate every rule. It looks up which rules reference "department," evaluates only those for that one employee, and adds or removes memberships. When a role's rule changes, it re-evaluates that one rule for the whole company, in the background, and swaps the result in atomically. Every batch bumps the company's **authz version**.
>
> On the **read side**, the authorization service holds compiled roles and group bitmaps in memory per company. A check is: which roles does the principal have, does the action and field match a grant, and is the target in the target group, or for relative rules, is the target in the principal's reporting chain via the closure table. That's a handful of in-memory lookups, so single-digit milliseconds.
>
> For **lists and reports**, the service returns the allowed group IDs, and the search index stores each employee's group IDs, so the query becomes "and group in these IDs." That's how a 50,000-person report stays fast.
>
> Finally, the same changelog drives **downstream provisioning**: if a rule now puts Sam in the "Engineering" group, the SCIM worker adds Sam to GitHub and removes him from Salesforce. That's the cascade across products.

### 2g. Deep dives to offer

#### Deep dive 1: Reporting-chain rules and reorgs

> "Managers can see their reports, direct and indirect" is the most common rule and the most expensive. I wouldn't materialize "viewer can see target" pairs, because a CEO has fifty thousand and that's quadratic in the org size.
>
> Instead I keep a **closure table**: one row per ancestor and descendant. The check becomes "is there a row with ancestor equals viewer and descendant equals target," which is one indexed lookup. For lists, I add "descendant of viewer" as a query filter.
>
> When someone's manager changes, the subtree under them moves. I delete the rows linking the subtree to its old ancestors and insert rows to the new ones, in one transaction. For a ten-thousand-person subtree under a five-level chain that's about fifty thousand rows, which is fine as a background job. During that job, I either block the change until it's done for revocations, or I keep the old version readable until the new one commits, using the version number. And reorgs are usually **scheduled with an effective date**, so we can precompute the new closure before the date and flip it at midnight.

#### Deep dive 2: Freshness and the "new enemy" problem

> The classic bug: you remove Bob's access, then upload a document Bob shouldn't see, and a stale cache lets Bob see it. Google's Zanzibar solves it with consistency tokens, and I'd do the same, simplified.
>
> Every company has a **monotonic authz version**. Any write that changes access returns the new version. Callers that just changed access, or that are writing sensitive content, pass "at least version N" on the next check. The authorization service, if its cache is older than N, refreshes from the changelog before answering, or fails closed.
>
> For **revocations** specifically, I'd also push an invalidation to every authz replica and to active sessions, so a terminated employee's session is killed, not just their next check. Grants can lag a few seconds. Revocations can't.

#### Deep dive 3: Field-level masking and sensitive data

> Grants are per field group: basic profile, compensation, tax and bank details, government IDs. The filter call returns the masked fields along with the row predicate, and the data access layer strips them before anything leaves the service, so no product team can forget to mask.
>
> The most sensitive fields, like SSN and bank accounts, I'd keep in a separate encrypted store with their own key per company, and reads require both a permission and a **reason** that's logged. That limits blast radius if a permission bug ever slips through.

#### Deep dive 4: Explainability and "who can see salaries?"

> Admins need to answer "why can Priya see Bob's salary?" and auditors ask "who can see salary data at all?" Because every grant is role, then rule, then matched attributes, explain is just walking that chain and returning it. Who-can is the reverse: for each role granting salary, take the subject group's members. I'd precompute that as an admin report, because it's asked rarely but must be exact. This also helps **sell** the product: it's a compliance feature.

### 2h. Code you can sketch: the check path

#### Java code (collapsed when printed)

```java
// Evaluates one permission check entirely from an in-memory, versioned snapshot.
// Snapshot = compiled roles + group membership bitmaps + reporting closure for ONE company.
public final class AuthzEvaluator {

    private final SnapshotCache cache;   // companyId -> latest CompanySnapshot, refreshed from the changelog

    public AuthzEvaluator(SnapshotCache cache) { this.cache = cache; }

    public Decision check(String companyId, String principalId, Action action,
                          String targetId, FieldGroup field, long minVersion) {
        // Freshness guard: the caller may have just revoked access and passes the version it got back.
        CompanySnapshot snap = cache.get(companyId);
        if (snap.version() < minVersion) {
            snap = cache.refreshAtLeast(companyId, minVersion);   // pull missing changelog entries
            if (snap == null || snap.version() < minVersion) {
                return Decision.deny("STALE_SNAPSHOT");            // fail closed, never guess
            }
        }

        // 1. Which roles does this principal hold? Precomputed from subject-rule memberships.
        for (CompiledRole role : snap.rolesFor(principalId)) {

            // 2. Does any grant in the role cover this action on this field group?
            if (!role.grants(action, field)) continue;

            // 3. Is the target inside the role's target set?
            boolean inScope = switch (role.targetKind()) {
                // Static rule, e.g. "department = Engineering": membership bitmap lookup, O(1).
                case GROUP -> snap.groupBitmap(role.targetGroupId()).contains(snap.index(targetId));
                // Relative rule, e.g. "my reports": closure table lookup keyed by the viewer.
                case REPORTS_OF_SUBJECT -> snap.closure().isAncestor(principalId, targetId);
                // Self only, e.g. "view my own pay stubs".
                case SELF -> principalId.equals(targetId);
            };

            // 4. First matching grant wins; record WHY so explain() and the audit log are free.
            if (inScope) return Decision.allow(role.roleId(), snap.version());
        }
        // Default deny: no role, no access.
        return Decision.deny("NO_MATCHING_GRANT");
    }
}
```

### 2i. Failure modes

| What breaks                                       | What happens                                               | Mitigation                                                                                                                                            |
|---------------------------------------------------|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| Materializer lags during a huge reorg             | New managers can't see their teams yet; old ones still can | Revocation-first ordering: process removals before additions; precompute scheduled reorgs; alert on lag per company                                   |
| Authz service can't load a snapshot               | Checks can't be answered                                   | Fail closed for sensitive field groups; serve last good snapshot for basic profile reads with a short max age                                         |
| Bad rule from an admin ("everyone sees salaries") | Mass over-exposure                                         | Preview: "this change grants 4,200 people access to compensation," require confirmation for sensitive fields, versioned roles with one-click rollback |
| Event lost between graph and materializer         | Silent wrong permission                                    | Outbox in the same transaction; nightly full recompute per company that diffs against materialized state and alerts on any drift                      |

### 2j. Trade-offs and 10x

> The main trade-off is **precompute versus evaluate at read time**. I precompute static groups because reads dwarf writes, and evaluate relative rules like reporting chains at read time through the closure table because materializing them is quadratic. At ten times the scale, the first thing to break is reorgs in the very largest companies, so I'd shard the materializer by company and give big tenants their own lane. The second is the in-memory snapshot size for a hundred-thousand-person company, which is still only tens of megabytes in bitmaps, so I'd route those companies to dedicated authz replicas rather than redesign.

> AI angle (say after the diagram)
>
> The same model is what makes **AI agents** safe on this data. An agent never gets its own permissions. It acts with the user's principal, intersected with the agent's scopes, so the most it can ever see is what the user could see. Every tool the agent calls goes through filter and check, and the explain record goes into the agent's trace. That gives us a clean answer to "can the HR assistant leak salaries?": only if the asking user could already see them, and we can prove it from the audit log.

## 7. Design 3: Global payroll run

**ELI5:** Payroll is a **very precise calculator with a deadline**. Every two weeks, for each person, it takes hours, salary, bonuses and benefits, subtracts the right taxes for where they live and work, and sends money so it arrives on payday. You can't pay someone twice, you can't pay late, and every dollar has to be accounted for in a ledger that always adds up to zero.

Likely prompts: "Design a payroll system," "Design global payroll for a million employees across 100 countries," or a smaller slice: "Design the pay run," "Design the payroll ledger," "Design off-cycle and retroactive pay." The reported "delivery billing and payouts" prompt is a small cousin of this (see [section 9](#9a-delivery-billing-and-payouts-reported-onsite-in-memory-with-concurrency)).

### 3a. Clarifying questions

> Is Rippling calculating taxes and moving the money, or just calculating? I'll assume both: we compute gross to net, debit the employer, pay employees, and remit taxes to agencies, which is what a full-service payroll provider does.
>
> Which countries? I'll design the US in depth, with federal, state and local taxes, and show how other countries plug in through a jurisdiction engine, since global payroll often runs through local partners.
>
> What pay frequencies and run types? I'm assuming weekly, biweekly, semi-monthly and monthly, plus off-cycle runs for bonuses and final paychecks, and corrections for past periods.
>
> What's the deadline? In the US, direct deposit through ACH has a funding cutoff, typically two banking days before payday, so the run has to be approved and funded by then.
>
> Inputs: salary from the employee graph, hours from time tracking, deductions from benefits, reimbursements from spend. I'm assuming all of those are Rippling products feeding one run.

### 3b. Requirements

Functional

- Create a pay run per company per pay schedule; preview, edit, approve
- Gross-to-net per employee: earnings, pre-tax deductions, taxes, post-tax deductions, net
- Fund: debit employer; disburse: pay employees; remit: pay tax agencies and benefit carriers
- Pay stubs, tax filings (quarterly, year-end W-2), general ledger export to the customer's accounting system
- Off-cycle, reversals, voids, retroactive corrections

Non-functional

- Exactly once payment per employee per run
- Deterministic and reproducible: re-running the same inputs gives the same cents
- Ledger balances at all times; every cent traceable to an input
- Meets bank cutoffs: a 50,000-employee run previews in minutes
- Audit trail, PII encryption, SOC 2, data residency for global

> The invariant: **each employee is paid exactly once, the correct amount, on payday, and the ledger always balances**. I'll design every piece to protect that, and accept slower previews if needed.

### 3c. Numbers

> Say a million paychecks on a peak payday, the 15th or the last business day. Each paycheck calculation touches maybe fifty line items and five to fifteen tax jurisdictions, and takes a few milliseconds of compute. A million times ten milliseconds is about three hours of CPU, which spreads across a hundred workers in **under two minutes**. So compute isn't the problem.
>
> The real constraints are elsewhere: **bank cutoffs**, because everyone approves late the day before; **correctness**, because a tax table change mid-year affects millions of calculations; and **money movement**, a million ACH entries generated into a few hundred files that must go out once.
>
> Storage is modest: a million paychecks times fifty line items times a hundred bytes is about five gigabytes per payday, kept for seven years or more for tax audits.

### 3d. API

#### API sketch (collapsed when printed)

```text
POST /v1/pay-runs                         {companyId, payScheduleId, periodStart, periodEnd, payDate, type:REGULAR|OFF_CYCLE}
                                          Idempotency-Key  → {payRunId, status: DRAFT}
POST /v1/pay-runs/{id}/calculate          → {status: CALCULATED, totals, warnings[]}
POST /v1/pay-runs/{id}/approve            {approverId, expectedTotalsHash}  → {status: APPROVED, fundingDeadline}
GET  /v1/pay-runs/{id}/paychecks?cursor=..   → [{employeeId, gross, taxes[], deductions[], net}]
POST /v1/pay-runs/{id}/paychecks/{pid}/void  {reason}  → reversal entries
```

> Approve takes the **hash of the totals the admin saw**. If anything changed between preview and approve, like a late salary edit, approval fails and they review again. That's how we make sure what's approved is exactly what's paid.

### 3e. Data model

| Entity                 | Key fields                                                                               | Notes                                                                            |
|------------------------|------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| Effective-dated inputs | employeeId, field, value, effectiveFrom, effectiveTo, recordedAt                         | Bitemporal: what was true, and when we knew it. Needed for retro pay.            |
| PayRun                 | payRunId, companyId, period, payDate, status, inputSnapshotId, rulesVersion              | State machine: DRAFT → CALCULATED → APPROVED → FUNDED → DISBURSED → COMPLETED.   |
| InputSnapshot          | snapshotId, frozen inputs for every employee in the run                                  | Calculation reads only this, never live data. That's what makes it reproducible. |
| Paycheck + LineItem    | paycheckId, payRunId, employeeId (unique per run), type, code, jurisdiction, amountCents | Unique (payRunId, employeeId) prevents double pay at the data layer.             |
| LedgerEntry            | txnId, account, debitCents, creditCents, payRunId                                        | Double entry, append only; corrections are reversing entries, never updates.     |
| Payment                | paymentId, paycheckId, rail, idempotencyKey, status, bankTraceId                         | One row per money movement; reconciled against bank returns.                     |

### 3f. High-level design

![Payroll architecture](rippling-staff-engineer-system-design-interview-preparation-assets/diagram-3.svg)

> A pay run starts as a draft. The first thing it does is **freeze a snapshot** of every input for the period: salary as of each day, hours, deductions, reimbursements. From that point the calculation never reads live data, so a late edit can't change a run halfway through, and we can reproduce any paycheck years later.
>
> The orchestrator fans out by employee to **gross-to-net workers**. Each one is a pure function: snapshot plus a pinned version of the tax and rules engine in, paycheck out. The rules engine is versioned per jurisdiction, so when California changes a rate on July 1st, a run uses the tables effective for its pay date, and we can replay old runs with old tables.
>
> The admin previews totals and approves. On approval, we write the **ledger entries**: employer owes gross plus employer taxes, employees are owed net, agencies are owed withholdings. Every transaction balances to zero.
>
> Then money moves in a fixed order. **Fund** first: debit the employer, and either wait for it to settle or extend credit based on risk. Then **disburse**: generate the ACH files with one entry per paycheck, each with an idempotency key. Then **remit** taxes on each agency's schedule. Bank returns come back over the next days and are reconciled against payments automatically.

### 3g. Deep dives to offer

#### Deep dive 1: Never paying twice

> There are four places a double payment can sneak in, and I'd close each one. One, two pay runs for the same period: a unique constraint on company, pay schedule and period for regular runs. Two, two paychecks for one person in a run: unique on pay run and employee. Three, the disbursement job crashes after sending the file and retries: every payment row has an **idempotency key**, and a file is only generated from rows in a "ready" state, which flip to "submitted" in the same transaction that records the file ID. Four, the bank rail itself retries: we pass our key to the payments partner and dedupe on their side too.
>
> And then I'd still **reconcile** daily: the sum of payments per run must equal net pay in the ledger. If it ever doesn't, we page someone, because detection is the last line of defense.

#### Deep dive 2: Retroactive changes

> HR enters a raise today that was effective three pay periods ago. Because inputs are **bitemporal**, we can ask: "what would those three paychecks have been with what we know now?" The next regular run computes those three periods again with current knowledge, diffs them against what was actually paid, and adds the difference as a retro earnings line, with taxes computed correctly for the period it belongs to. We never edit a past paycheck. Corrections are new line items and reversing ledger entries, which is what auditors want.

#### Deep dive 3: The cutoff crunch

> Most admins approve the afternoon before the deadline, so load is spiky and the cost of being slow is people not getting paid. I'd run calculation **continuously in the background** during the period: every time an input changes, recompute that employee's draft paycheck. By approval time, the run is already calculated, and approval just freezes and verifies. I'd also reserve capacity per payday, show admins a countdown to their funding cutoff, and alert our support team about large companies that haven't approved two hours before.

#### Deep dive 4: Going global

> For other countries, the structure stays the same, snapshot, calculate, ledger, move money, but the **calculator and rail plug in per country**. Each country module implements one interface: earnings and deductions rules, statutory filings, and the payment rail. Some countries we calculate in-house; others go through a local partner, where our side becomes "send inputs, receive results, reconcile." Currency is always stored as integer minor units plus currency code, and FX is a ledger transaction of its own with the rate recorded.

### 3h. Code you can sketch: deterministic gross-to-net

#### Java code (collapsed when printed)

```java
// Pure function: same snapshot + same rules version => same cents, every time.
// Money is ALWAYS long minor units (cents). Never double.
public final class GrossToNetCalculator {

    private final TaxRulesRepository rules;   // versioned tax tables per jurisdiction

    public GrossToNetCalculator(TaxRulesRepository rules) { this.rules = rules; }

    public Paycheck calculate(EmployeePayInput in, LocalDate payDate, String rulesVersion) {
        List<LineItem> lines = new ArrayList<>();

        // 1. Earnings: salary for the period, plus hourly and overtime from the frozen time snapshot.
        long gross = 0;
        for (Earning e : in.earnings()) {            // already prorated for mid-period start or raise
            lines.add(LineItem.earning(e.code(), e.amountCents()));
            gross = Math.addExact(gross, e.amountCents());   // addExact throws on overflow instead of wrapping
        }

        // 2. Pre-tax deductions (401k, health premiums) reduce taxable wages.
        long preTax = 0;
        for (Deduction d : in.preTaxDeductions()) {
            lines.add(LineItem.deduction(d.code(), d.amountCents()));
            preTax = Math.addExact(preTax, d.amountCents());
        }
        long taxableWages = gross - preTax;

        // 3. Taxes: resolve every jurisdiction for this employee (work + home location) at the pay date.
        long taxes = 0;
        for (Jurisdiction j : in.jurisdictions()) {
            TaxTable table = rules.tableFor(j, payDate, rulesVersion);   // pinned version, reproducible
            // Year-to-date matters: e.g. Social Security stops at the annual wage base.
            long withheld = table.withholding(taxableWages, in.ytdFor(j), in.filingStatus(j));
            lines.add(LineItem.tax(j.code(), withheld));
            taxes = Math.addExact(taxes, withheld);
        }

        // 4. Post-tax deductions (garnishments, Roth) come out last; garnishment caps use disposable pay.
        long postTax = 0;
        for (Deduction d : in.postTaxDeductions()) {
            long amount = d.capAgainst(taxableWages - taxes);          // never exceed legal limits
            lines.add(LineItem.deduction(d.code(), amount));
            postTax = Math.addExact(postTax, amount);
        }

        long net = gross - preTax - taxes - postTax;
        // Guardrail: negative net means bad inputs. Block the paycheck, don't send it.
        if (net < 0) throw new PayrollValidationException(in.employeeId(), "NEGATIVE_NET");

        return new Paycheck(in.employeeId(), gross, net, lines, rulesVersion);
    }
}
```

### 3i. Failure modes

| What breaks                       | Effect                          | Mitigation                                                                                                                                               |
|-----------------------------------|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Employer debit bounces (R01)      | We paid employees without funds | Risk-based funding: new or risky customers must settle before disbursement; others get credit limits; collections workflow                               |
| Wrong tax table shipped           | Millions of wrong withholdings  | Tax tables are versioned releases with golden test suites from agency examples; shadow-calculate the next run with the new table and diff before rollout |
| Disbursement job crash            | File sent or not, unknown       | Query partner by file ID before regenerating; payment state transitions are idempotent                                                                   |
| Employee bank account wrong (R03) | Payment returns                 | Return reconciled to the paycheck; employee notified; reissue as off-cycle with a new key                                                                |

> Trade-off to name: **freeze early versus late**. Freezing the snapshot at approval means late changes miss this run and go into the next as corrections. That's less friendly, but it's what makes approval meaningful and the run reproducible. I'd rather be correct and explain it in the UI than be flexible and occasionally wrong with money.

> AI angle
>
> The best AI use in payroll is **anomaly review before approval**, not calculation. The calculator stays deterministic. An agent compares this run to the last few: "Sam's net pay dropped 40 percent because a garnishment started," "three people in Texas have California tax because their work location changed." It explains each warning in plain language with the input that caused it, and the admin decides. Calculation must be reproducible; explanation is where a language model adds value without touching the money.

## 8. Design 4: Event aggregation and enrichment (monitoring, user activity)

**ELI5:** Millions of little signals arrive every minute: "Sam logged into Slack," "laptop 42 is missing an update," "card declined at a hotel." On their own they're noise. The system **staples a name tag** onto each one (Sam is in Sales, in London, reports to Priya) and **counts them in buckets** (logins per department per minute), so a dashboard or alert can say "40 laptops in the London office are out of date."

This is the shape of several prompts candidates actually reported: "monitoring system with real-time and offline processing," "user behavior data collection" (Staff phone screen), and "event aggregation and enrichment." At Rippling, the natural instance is IT device and login telemetry, or product analytics, enriched with the employee graph. Ask which one they mean, then use this design.

### 4a. Clarifying questions

> What are the events and who sends them? I'll assume a client SDK in web and mobile apps, an agent on managed laptops, and server-side services, all sending small JSON events.
>
> What questions must the output answer, and how fast? I'm assuming two kinds: **real-time** dashboards and alerts within about a minute, and **offline** analysis and reports that can be hours old but must be exact.
>
> What does enrichment mean here? I'm assuming we join each event to the employee graph, department, location, manager, device, so analysis can slice by org. Should enrichment use attributes as of the event time, or the current ones? I'd default to as of event time.
>
> Is it okay to drop or sample? For product analytics, maybe. For security and audit events, no. I'll treat it as no loss, deduplicated.
>
> Privacy: these are employees' activities, so I'm assuming tenant isolation, retention limits, and that the customer controls what's collected.

### 4b. Requirements

Functional

- Ingest events from SDKs, device agents and services; batch and single
- Validate against schemas; dedupe by event ID
- Enrich with employee and device attributes as of event time
- Windowed aggregates (counts, distinct users, p95) by any graph attribute
- Alert rules on aggregates ("over 20 failed logins per user in 5 minutes")
- Raw history queryable offline; backfill and recompute

Non-functional

- Ingest 99.99% available; clients buffer and retry
- Real-time aggregates under 60 seconds end to end
- No loss for audit and security events; counted once
- Handles late events (devices offline for days)
- Tenant isolation, retention per tenant, PII controls

> The invariant: **an event is counted once, against the attributes that were true when it happened**. Duplicates and late arrivals are normal; double counting and misattribution are bugs.

### 4c. Numbers

> Five million employees, each generating maybe two thousand events a day across apps and devices, is **ten billion events a day**, about **120 thousand a second** average and maybe **400 thousand** at the start of the US workday. At half a kilobyte each that's **five terabytes a day** raw, compressed maybe five to one in columnar format, so about a petabyte over three years of retention.
>
> So the ingest path has to be horizontally scalable and dumb, the stream processing must be partitioned, and the offline store must be a cheap columnar lake. And enrichment can't call the employee service per event: 400 thousand lookups a second would take it down. It needs a local cache fed by the graph's change stream.

### 4d. API and event shape

#### API sketch (collapsed when printed)

```text
POST /v1/events/batch        (SDK, gzip, up to 500 events)   → 202 {accepted, rejected:[{eventId, reason}]}
{ "eventId": "uuid-v7",  "type": "auth.login.failed",  "companyId": "...", "actorId": "emp_123",
  "deviceId": "dev_9", "occurredAt": "2026-11-25T14:03:11.120Z", "schemaVersion": 3, "props": {...} }

GET /v1/metrics?metric=failed_logins&groupBy=department&window=5m&from=..&to=..
POST /v1/alerts              {metric, filter, condition, window, notify}
```

> The event ID is generated on the client, so a retry from a phone with bad signal sends the same ID and we dedupe. **occurredAt** is client time, and we also stamp **receivedAt**, so we can measure lateness and handle clock skew.

### 4e. High-level design

![Event pipeline architecture](rippling-staff-engineer-system-design-interview-preparation-assets/diagram-4.svg)

> Collectors are deliberately **dumb and stateless**: authenticate, validate the schema, stamp the received time, write to Kafka, then acknowledge. If Kafka has the event, we've got it. Clients buffer and retry until they get a 202.
>
> Kafka is partitioned by company and actor, so all of one person's events land in order on one partition, which makes dedupe and per-user windows local.
>
> Enrichment is the interesting part. The employee graph publishes every attribute change to a **compacted topic**, with effective times. The stream processor consumes it into local state, so each worker has the attribute history for the companies on its partitions. Enriching an event is a local lookup: "what was this person's department at occurredAt," no network call.
>
> Then windowing by **event time**, not arrival time, with watermarks. A window closes when the watermark passes, and results go to the OLAP store for dashboards and to the alert evaluator. Events that arrive later than the allowed lateness go to the lake and get fixed by the nightly batch job.
>
> That's a **lambda-style** split on purpose: the stream is fast and almost always right; the batch job over the lake is slower and always right, and it overwrites the day's rollups. If they push back on running two code paths, I'd use the same Flink job in batch mode over the lake, which is basically kappa with a replay.

### 4f. Deep dives to offer

#### Deep dive 1: Dedupe and counting once

> Dedupe is keyed state: for each company and actor, keep the event IDs seen in the last day, in RocksDB-backed state with a TTL, or a Bloom filter for the very hot keys with an exact check on hit. Because partitioning is by actor, every duplicate of an event lands on the same worker. Output to the OLAP store is **idempotent upserts** keyed by window and dimensions, and Flink's checkpoints with a transactional sink give us exactly-once results end to end. For the lake, files are written per checkpoint with deterministic names, so a replay overwrites rather than appends.

#### Deep dive 2: Late data and laptops that were offline for three days

> The watermark is "event time minus the allowed lateness," say five minutes for real-time windows. Events within that update the window. Events later than that are still enriched and written to the lake, and tagged late. The nightly batch recompute picks them up and corrects the rollups for those days. For alerts, we don't fire on stale windows; we can fire a separate "late signals" alert for security events, like "this laptop reported a malware detection from three days ago."

#### Deep dive 3: Enrichment as of event time

> Sam moved from Sales to Engineering at noon. A login at 11:59 should count for Sales. So the enrichment state stores **attribute history** per employee, not just current values, and lookup is "latest version effective at or before occurredAt." If the graph change itself arrives after the event, which happens, the stream result is briefly wrong, and the batch recompute, which joins against the full history, corrects it. I'd surface that as a known freshness limit rather than slow down the stream.

#### Deep dive 4: Hot tenants and hot keys

> One huge customer can produce a third of the traffic. Partitioning by company plus actor already spreads them across partitions. For aggregates where the key is just the company, I'd do two-stage aggregation: partial counts per partition, then a combine step. And I'd put per-tenant quotas at the collectors, so a buggy SDK loop at one customer is throttled before it reaches Kafka.

### 4g. Code you can sketch: event-time window with dedupe

#### Java code (collapsed when printed)

```java
// Simplified single-partition aggregator: dedupe, enrich as-of event time, count per 1-minute window.
public final class WindowedCounter {

    private static final long WINDOW_MS = 60_000;          // 1-minute tumbling windows
    private static final long ALLOWED_LATENESS_MS = 300_000; // 5 minutes

    private final Map<String, Long> seen = new HashMap<>();              // eventId -> occurredAt, TTL-pruned
    private final Map<WindowKey, Long> counts = new HashMap<>();         // open windows
    private final AttributeHistory graph;                                 // fed by the graph change topic
    private final RollupSink sink;                                        // idempotent upsert to OLAP
    private final LateEventSink lateSink;                                 // lake, fixed by batch recompute
    private long watermark = Long.MIN_VALUE;                              // max event time seen - lateness

    public WindowedCounter(AttributeHistory graph, RollupSink sink, LateEventSink lateSink) {
        this.graph = graph; this.sink = sink; this.lateSink = lateSink;
    }

    public void onEvent(Event e) {
        // 1. Dedupe: client retries reuse the same eventId.
        if (seen.putIfAbsent(e.eventId(), e.occurredAt()) != null) return;

        // 2. Too late for real time? Send to the lake; nightly batch will count it.
        if (e.occurredAt() < watermark) { lateSink.write(e); return; }

        // 3. Enrich with the department that was true WHEN it happened, not now.
        String dept = graph.valueAsOf(e.companyId(), e.actorId(), "department", e.occurredAt());

        // 4. Assign to its event-time window and count.
        long windowStart = e.occurredAt() - Math.floorMod(e.occurredAt(), WINDOW_MS);
        counts.merge(new WindowKey(e.companyId(), e.type(), dept, windowStart), 1L, Long::sum);

        // 5. Advance the watermark and flush windows that can no longer change.
        watermark = Math.max(watermark, e.occurredAt() - ALLOWED_LATENESS_MS);
        flushClosedWindows();
    }

    private void flushClosedWindows() {
        Iterator<Map.Entry<WindowKey, Long>> it = counts.entrySet().iterator();
        while (it.hasNext()) {
            Map.Entry<WindowKey, Long> entry = it.next();
            // A window is final once the watermark passes its end.
            if (entry.getKey().windowStart() + WINDOW_MS <= watermark) {
                sink.upsert(entry.getKey(), entry.getValue());   // upsert, so a replay can't double count
                it.remove();
            }
        }
        // Prune dedupe state older than the lateness horizon plus a safety margin.
        seen.values().removeIf(t -> t < watermark - 86_400_000L);
    }
}
```

### 4h. Failure modes and trade-offs

| What breaks                       | Effect                       | Mitigation                                                                                                       |
|-----------------------------------|------------------------------|------------------------------------------------------------------------------------------------------------------|
| Kafka cluster degraded            | Collectors can't acknowledge | Return 503; SDKs and agents keep buffering locally with exponential backoff; multi-AZ brokers                    |
| Stream job falls behind           | Dashboards stale             | Show "data as of" on every chart; autoscale on consumer lag; alerts on lag, not only on errors                   |
| Bad schema from a new SDK release | Events rejected              | Schema registry with compatibility checks in CI; rejected events go to a dead-letter topic, replayable after fix |
| Graph change topic lags           | Wrong enrichment             | Batch recompute fixes it; metric for "events enriched with stale version"                                        |

> The key trade-off is **latency versus exactness**, and I'm resolving it by having both: a stream that's fast and nearly exact, and a batch path that's exact and overwrites. The cost is two paths to operate. If the team is small, I'd start with only the stream plus replay from the lake, and add the batch job when someone needs audited numbers.

## 9. Shorter prompts: what to say in two minutes each

### 9a. Delivery billing and payouts (reported onsite, in-memory, with concurrency)

Reported as "an in-memory delivery billing system, payouts, and concurrency analytics for food delivery." This is closer to object-oriented design plus coding. Typical shape: add drivers with an hourly rate, record deliveries with start and end times, return the total cost of all deliveries, then pay up to a time and report the unpaid amount, then make it thread-safe.

> I'll keep money as **long cents**, never double, and rates as cents per hour. A delivery's cost is rate times duration, rounded once at the end. I'll keep a running total so total cost is O(1), and for "pay up to time T," I'll keep deliveries sorted by end time so I can pay everything that ended by T and move it from unpaid to paid. For concurrency, a **lock per driver** is enough for adding deliveries, with atomic counters for the global totals, so the read path never blocks.

#### Java code (collapsed when printed)

```java
// In-memory delivery billing. Money is long cents; durations are seconds.
public final class DeliveryBilling {

    private record Delivery(String driverId, long startSec, long endSec, long costCents) {}

    private final Map<String, Long> ratePerHourCents = new ConcurrentHashMap<>();
    // Deliveries ordered by end time, so "pay up to T" is a range scan.
    private final ConcurrentSkipListMap<Long, List<Delivery>> unpaidByEnd = new ConcurrentSkipListMap<>();
    private final AtomicLong totalCostCents = new AtomicLong();   // O(1) totals for the analytics call
    private final AtomicLong unpaidCents = new AtomicLong();
    private final Object payLock = new Object();                  // one payout at a time

    public void addDriver(String driverId, long hourlyRateCents) {
        // putIfAbsent: adding the same driver twice is an error, not a silent overwrite.
        if (ratePerHourCents.putIfAbsent(driverId, hourlyRateCents) != null)
            throw new IllegalArgumentException("driver exists: " + driverId);
    }

    public void recordDelivery(String driverId, long startSec, long endSec) {
        Long rate = ratePerHourCents.get(driverId);
        if (rate == null) throw new IllegalArgumentException("unknown driver");
        if (endSec <= startSec) throw new IllegalArgumentException("end must be after start");

        // Multiply first, divide once, to keep precision; round half up to the nearest cent.
        long cost = Math.floorDiv(Math.multiplyExact(rate, endSec - startSec) + 1800, 3600);
        Delivery d = new Delivery(driverId, startSec, endSec, cost);

        // computeIfAbsent + synchronized list keeps concurrent adds for the same end time safe.
        unpaidByEnd.computeIfAbsent(endSec, k -> Collections.synchronizedList(new ArrayList<>())).add(d);
        totalCostCents.addAndGet(cost);
        unpaidCents.addAndGet(cost);
    }

    public long totalCostCents() { return totalCostCents.get(); }

    public long payUpTo(long timeSec) {
        synchronized (payLock) {                       // two payouts must not pay the same delivery
            long paid = 0;
            // headMap(timeSec, true): every delivery that ENDED at or before timeSec.
            var due = unpaidByEnd.headMap(timeSec, true);
            for (List<Delivery> batch : due.values()) {
                synchronized (batch) { for (Delivery d : batch) paid += d.costCents(); }
            }
            due.clear();                               // remove from unpaid in one step
            unpaidCents.addAndGet(-paid);
            return paid;
        }
    }

    public long unpaidCents() { return unpaidCents.get(); }
}
```

Follow-ups to expect: "deliveries can be recorded late, after a payout" (then pay by recorded-before-T plus ended-before-T, or keep a paid flag per delivery); "max concurrent drivers in the last 24 hours" (sweep line over start and end events, sorted, running counter).

### 9b. Rate limiter for the public API

> I'd use a **token bucket** per API key and per company, so a customer's integrations share a company budget but one runaway script can't burn all of it. State lives in Redis, and the take-a-token operation is one Lua script, so it's atomic without locks. If Redis is unreachable, each gateway node falls back to a local bucket at its fair share of the limit, so we degrade to approximate rather than fail open or closed. Responses carry **RateLimit-Remaining** and **Retry-After**. And internal callers like the workflow engine get their own budget class, so customer traffic and offboarding never compete.

#### Java code (collapsed when printed)

```java
// Token bucket refill math (the same logic runs inside the Redis Lua script for atomicity).
public final class TokenBucket {
    private final long capacity;          // burst size
    private final double refillPerMs;     // steady rate
    private double tokens;                // current tokens, may be fractional
    private long lastRefillMs;

    public TokenBucket(long capacity, double refillPerSecond, long nowMs) {
        this.capacity = capacity; this.refillPerMs = refillPerSecond / 1000.0;
        this.tokens = capacity; this.lastRefillMs = nowMs;
    }

    public synchronized boolean tryTake(long nowMs) {
        // Lazy refill: add tokens for the time elapsed since the last call, capped at capacity.
        tokens = Math.min(capacity, tokens + (nowMs - lastRefillMs) * refillPerMs);
        lastRefillMs = nowMs;
        if (tokens >= 1) { tokens -= 1; return true; }   // allowed
        return false;                                     // caller returns 429 with Retry-After
    }
}
```

### 9c. Notifications

> Producers publish a notification intent, like "pay stub ready for Sam," never a rendered email. A notification service resolves the recipient's preferences and channels, email, push, Slack, SMS, renders from versioned templates in the recipient's language, and sends through per-channel workers with retries and provider failover. Each intent has an idempotency key, so a retried producer doesn't send twice. Quiet hours and digests are per user, and **sensitive content** like salary is never put in the message body; the message links back into the app, where permissions apply. Delivery status feeds back so a failed critical notice, like an I-9 deadline, escalates to the admin.

### 9d. News feed with personalization and scraping (reported for Senior)

> Two halves. Ingestion: a scheduler crawls sources politely, respecting robots and per-domain rate limits, dedupes articles by URL and a content hash like SimHash for near-duplicates, extracts text, and tags topics and entities. Serving: for each user, candidate generation pulls recent articles from followed topics and popular ones, a ranker scores them by relevance, freshness and diversity, and we cache the top page per user. I'd precompute feeds for active users, the push model, and compute on read for inactive users, the pull model. Celebrity-style hot sources are pulled at read time, not fanned out.

### 9e. Spend: real-time card authorization with custom policies

> The card network gives us about a **second** to approve or decline. So the auth path can't call the employee graph, policy service and ledger synchronously over the network. I'd precompute a per-card **policy snapshot**: the employee's limits, allowed merchant categories and remaining budget, refreshed from graph and policy changes, held in memory or Redis next to the auth service. The decision is local, a balance hold is written with an idempotency key on the network's transaction ID, and the full receipt, memo and approval workflows happen after. If the employee is terminated, the offboarding workflow freezes the card, and the snapshot update makes declines immediate.

## 10. The AI layer: agents on the employee graph

Rippling is pushing AI hard (Rippling AI, agents reading the unified object catalog, App Studio). The CTO publicly names evals and observability for agents as open problems. Bring this up once, around the middle, as an extension of whichever design you're doing.

> Your general paragraph (use anywhere)
>
> The way I'd put agents on the employee graph is: the graph is the **context**, the permissions system is the **guardrail**, and the workflow engine is the **hands**. An agent reads through the same filter and check calls as the user it acts for, so it can never see more than that user. It never calls an app directly. It proposes an action, which becomes a workflow step with the same idempotency, rate limits and audit as everything else, and anything destructive or sensitive, like wiping a device or changing pay, requires a human approval.
>
> And before any agent ships, it goes through an **evaluation harness**: replay of recent real cases and simulated ones, scored on task success and on policy violations, like "did it ever return a field the user couldn't see." That's close to what I did at Expedia: I built a pipeline that compares agent versions on the same simulated conversations, and I redesigned our evaluation platform into a Python-native SDK teams run in their own repositories.

| Design      | Where an agent fits                                                                     | Guardrail                                                                 |
|-------------|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| Permissions | "Why can Priya see salaries?" explained in plain language; draft a role from a sentence | Agent acts as the user; previews show the blast radius before saving      |
| Workflows   | Author workflows from a sentence; diagnose and propose fixes for failed steps           | Validator plus dry run on recent events; human approves destructive steps |
| Payroll     | Pre-approval anomaly review with explanations                                           | Calculator stays deterministic; agent never edits amounts                 |
| Events      | "Why did failed logins spike in London?" root-cause triage across signals               | Read-only, tenant-scoped queries; cites the data it used                  |

## 11. Expedia proof points, mapped to Rippling

| Rippling problem                                        | Your story                                                            | One line to say                                                                                                                                                                                                                       |
|---------------------------------------------------------|-----------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| One change, many consumers (graph cascade)              | Expedia Configuration Service                                         | "I built a config service where one change fans out to dozens of services, with versioning, staged rollout and instant rollback, which is the same shape as a permission or policy change cascading across products."                 |
| Workflows: deterministic execution plus model decisions | AI Trip-Planning Agents (your model-centered tool-selection workflow) | "I implemented the model-centered tool-selection workflow for our trip-planning agent. The lesson I'd bring is that the model can choose, but the tools it calls need clear contracts, persisted state and safe retries around them." |
| Agent safety and evals                                  | AI Evaluation Platform                                                | "I built a pipeline that compares agent versions on the same simulated conversations, and redesigned our evaluation platform as an SDK teams adopted on their own. That's how I'd gate any AI step that touches HR or pay data."      |
| Event pipeline and observability                        | Observability Standardization, Conversation Debugger                  | "I standardized tracing across teams and built a debugger that reconstructs one conversation from events, which is the enrichment and as-of-time problem in miniature."                                                               |
| Multi-tenant platform                                   | Oracle Mobile Backend as a Service, Digital Assistant                 | "At Oracle I built multi-tenant platform services where tenant isolation and noisy neighbors were the daily problems."                                                                                                                |

Keep "I" versus "we" honest, as in your other prep: say what you personally designed or drove.

## 12. Questions to ask (pick two or three)

- "How much of Workflow Studio's execution runs on Temporal today, and what's been hardest about running it multi-tenant?"
- "Where does the team draw the line between deterministic steps and AI decisions inside a workflow, and how do you evaluate the AI ones?"
- "How is the permissions model shared across products today? Is it one service every team calls, or a library, and where does it hurt most?"
- "When a product team adds a new object, like something built in App Studio, how much of permissions, workflows and reporting do they get for free?"
- "How do you test changes that cascade across products, like a change to how terminations propagate, before they reach customers?"
- "For Rippling AI, how are you evaluating agents that act on HR and IT data, and what does the team I'd join own there?"
- "What does a Staff engineer on this team spend their time on in the first six months?"

## 13. Research: what candidates report, and sources

| Reported prompt                                                                                           | Round, level        | Source                                                                                                | Covered in                       |
|-----------------------------------------------------------------------------------------------------------|---------------------|-------------------------------------------------------------------------------------------------------|----------------------------------|
| Monitoring system with real-time and offline data processing                                              | Onsite, SWE         | 1Point3Acres thread 1158885 (summary only, body is login-gated)                                       | [Design 4](#8-design-4-event-aggregation-and-enrichment-monitoring-user-activity)                  |
| User behavior data collection system                                                                      | Phone screen, Staff | 1Point3Acres thread 1003893                                                                           | [Design 4](#8-design-4-event-aggregation-and-enrichment-monitoring-user-activity)                  |
| Event aggregation and enrichment                                                                          | Phone screen, SWE   | 1Point3Acres thread 1153452                                                                           | [Design 4](#8-design-4-event-aggregation-and-enrichment-monitoring-user-activity)                  |
| Delivery billing, payouts, concurrency analytics                                                          | Onsite, SWE         | 1Point3Acres thread 1157149; also "Delivery Fee System OOD" (2026)                                    | [9a](#9a-delivery-billing-and-payouts-reported-onsite-in-memory-with-concurrency)                       |
| News feed: personalized homepage plus scraping sources                                                    | Senior SWE (India)  | Blind, "upcoming staff engineer interview at rippling"; 1Point3Acres "Google News Feed Design" (2026) | 9d                               |
| Employee graph with access control; global payroll; offboarding workflow engine; spend card authorization | Not attributed      | techinterview.org Rippling guide; designgurus.io                                                      | Designs 1 to 3, 9e               |
| "AI Coding and Task Scheduler"; "AI Coding and System Design" onsite                                      | 2026                | 1Point3Acres company index titles                                                                     | Design 1 (scheduler), section 10 |

Sources: [1Point3Acres Rippling index](https://www.1point3acres.com/interview/company/rippling) · [Blind Staff thread](https://www.teamblind.com/post/upcoming-staff-engineer-interview-at-rippling-eryc28cj) · [techinterview.org guide](https://www.techinterview.org/companies/rippling/) · [Design Gurus](https://www.designgurus.io/answers/detail/what-to-expect-in-the-rippling-system-design-interview) · [Meet Rippling Engineering](https://rippling.com/blog/meet-rippling-engineering) · [LinearB interview with CTO Albert Strasheim (Jul 2026)](https://linearb.io/blog/rippling-albert-strasheim-employee-graph-agentic-ai) · [Rippling role-based permissions](https://www.rippling.com/blog/introducing-role-based-permissions-get-complete-control-over-the-data-and-apps-that-your-team-can-manage).

## 14. Assumptions to check

- **Level and team.** Staff SWE, Workflows Platform, from the posting in your recruiter prep. Ask whether the round is 45 or 60 minutes, and whether the prompt is usually workflow-specific or generic.
- **All scale numbers are estimates** (20,000 companies, 5 million employees, 1 million paychecks on payday, 30,000 checks a second). Say "I'll assume" each time.
- **Stack.** Python, Go, React, MongoDB, Temporal, Kafka and AWS are the posting's preferred technologies, not a confirmed description of how Workflow Studio is built. Say "I'd build on Temporal" rather than "you use Temporal."
- **Internal design.** How Rippling actually stores the graph or evaluates permissions isn't public. The designs here are plausible approaches, not descriptions of Rippling's systems. Frame them as "here's how I'd do it."
- **Candidate prompts** come from thread titles and summaries; the full write-ups are behind a login.
