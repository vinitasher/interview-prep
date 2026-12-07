# Adyen Staff Engineer: System Design Round

Vinit Asher · Customer Experience (CX) Staff Engineer · Prepared 24 Nov 2026 from the recruiter's interviewer guide. Everything inside a shaded quote block is written to be read aloud. Purple blocks are the places to bring up AI before the interviewer has to ask. Related: [Director prep](Adyen%20Engineering%20Director%20Interview%20Preparation.md) · [System Design Master Template](../../General%20Preparation/System%20Design%20Master%20Template.md) · [Evaluation Platform deep dive](../../Project%20Deep%20Dives/Expedia%20AI%20Evaluation%20Platform.md) · [Trip-Planning Agents deep dive](../../Project%20Deep%20Dives/Expedia%20AI%20Trip-Planning%20Agents.md) **Contents**

1.  [How the round runs, and what they score](#flow)
2.  [Your opening and how you'll run the 45 minutes](#open)
3.  [Scenario A: System Design, Customer Area](#ca)
4.  [Scenario B: System Design, Customer Onboarding](#ob)
5.  [Follow-up 1: AI for terminal fleet health alerts](#f1)
6.  [Follow-up 2: Authorization-rate visibility](#f2)
7.  [Follow-up 3: Making auth-rate features discoverable and safe](#f3)
8.  [Follow-up 4: Scoped ops access to the terminal fleet, and AI agents](#f4)
9.  [The AI milestone: where and how to raise it](#aimap)
10. [Expedia proof points, mapped to Adyen](#proof)
11. [Questions to ask in the Q&A](#qa)
12. [Five-minute cheat sheet](#cheat)
13. [Research: candidate reports and how Adyen builds](#research)
14. [Assumptions to check](#verify)

## 1. How the round runs, and what they score

**ELI5:** Think of this round like a cooking show. First they tell you the dish (the scenario). You ask what the guests like before you start (**clarifying questions**), then you sketch the recipe (**high-level design**). Then the judges throw in **twists** one at a time: “now make it vegan” (**follow-ups**). Somewhere in the middle they want to see you reach for the fancy new tool, AI, without being told. At the end, you get to ask the judges questions.

The interviewer picks one of two scenarios on HackerRank: **System Design, Customer Area** or **System Design, Customer Onboarding**. You see the prompt; they see extra guidance. They are told not to volunteer constraints, to note which requirements you miss, and to hold corrections until later. Prepare both.

| Block                                       | Time            | What they do                                                                                                                            | What you do                                                                                                            |
|---------------------------------------------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| Round 0: Intro                              | 5 min           | Introductions, explain format                                                                                                           | 45-second intro (section 2). Ask whether they want you to drive the board.                                             |
| Round 1: Requirements and high-level design | 20 to 30 min    | Present scenario, stay quiet, note missed requirements                                                                                  | Drive it. Clarifying questions, state assumptions out loud, numbers, APIs, a box diagram. Raise AI by about minute 15. |
| Round 2: Deep dive and follow-ups           | 20 to 30 min    | Feed follow-ups one at a time. For each: "How does this change your architecture? What trade-offs? How would you verify this at scale?" | Answer every follow-up in that same three-part shape. Say "this changes my diagram here" and actually change it.       |
| Round 3: AI milestone                       | By the midpoint | If you haven't raised AI, they hint: "Are there places where intelligence or automation could help?" Then more directly.                | Never let them reach the hint. You'll raise it twice, once in the design and once in a follow-up.                      |
| Round 4: Candidate Q&A                      | 5 to 10 min     | Your questions about the technical work                                                                                                 | Three questions from section 11.                                                                                       |

![Interview timeline](adyen-staff-engineer-system-design-interview-preparation-assets/diagram-1.svg) **Rule that runs the whole round.** Every follow-up gets three beats, in this order, out loud: "Here's how my architecture changes", "Here's the trade-off I'm taking", "Here's how I'd know it works at scale." The guide literally tells them to probe those three; answering before they probe is how you sound Staff.  
  
**If they redirect you** ("That's a good observation, let's also look at..."), it means you spent two minutes in a low-signal area. Say "Sure, I'll park that" and move. Don't finish the thought.

## 2. Your opening and how you'll run the 45 minutes

**ELI5:** Before you start cooking, you tell the judges **your plan**: “First I’ll ask questions, then sketch, then go deep on the tricky part.” People trust a chef who knows where they’re going. Your intro is a 45-second “here’s who I am and why I fit this kitchen.”

### Intro (45 seconds)

> I'm Vinit. For the last few years at Expedia I've been the architecture lead on our production AI agents for trip planning and customer service, and I designed the shared **evaluation platform** that **more than ten** of those agents use to decide whether a release is safe to ship. Before the **agent** work I built platform pieces on the customer-experience side: a **configuration service** for our conversation and contact-center domains, a real-time **conversation debugger**, and an observability standard across about forty services. Before Expedia I was at Oracle on the Digital **Assistant** and Mobile Backend platforms. So the overlap with this team is pretty direct: merchant-facing experiences, where AI is in the loop, and where a wrong action costs real money.

### How you'll run it (say this right after they present the scenario)

> Here's how I'd like to use the time, and stop me if you'd rather go differently. I'll spend about five minutes on **clarifying questions** and pinning down **scope**, two minutes on rough numbers, then sketch the APIs and a **high-level design**. Then I'll pick the one or two parts that are hardest and go deep. I'll call out **trade-offs** as I make them. And since this is a customer-experience team, I'll point out where I think intelligence actually earns its place, and where I'd deliberately keep it out.

## 3. Scenario A: System Design, Customer Area

**ELI5:** The Customer Area is the merchant’s window into their shop’s money. Picture a bakery owner checking: “Did that customer’s card go through? How much did I sell today? Is my card machine working? Who on my staff can give refunds?” The real money lives in Adyen’s **vault** (the payments platform). The Customer Area is a fast, well-organized **photocopy** of the vault’s records, updated **within seconds**, so owners can look things up without touching the vault itself.

Context you should know: the Customer Area is Adyen's merchant portal. Merchants use it to look up and refund payments, see payouts and balances, handle disputes, download reports, manage users and API credentials, configure webhooks, and manage their point-of-sale terminals. Accounts follow a hierarchy: company account, then merchant accounts, then stores, with terminals assigned at any level. The likely prompt is "Design the Customer Area" or a slice of it, such as transaction search and insights for merchants.

### A1. Clarifying questions (ask these, in this order)

> Before I draw anything, a few questions so I solve the right problem.
>
> First, who are the users? I'm assuming a range from a small merchant with one login, to an enterprise with a finance team, a support team and hundreds of store managers, plus Adyen's own support staff acting on a merchant's behalf. Is that right?
>
> Second, which jobs matter most? I'd guess the top ones are finding a specific payment and acting on it, like a refund or capture; understanding performance, like volume and **authorization rate**; managing terminals; and managing users and settings. Should I cover all of those at a high level and go deep on one?
>
> Third, how fresh does data need to be? If a shopper calls the merchant about a payment made thirty seconds ago, does it need to show up **in seconds**, or is a minute fine?
>
> Fourth, is the Customer Area a **read model** over the payments platform, or is it a place where money moves? I'm assuming it reads from the core platform, and the write actions like refunds call the same payments APIs a merchant would call, rather than owning any money logic itself.
>
> Fifth, scale and regions. I'll assume global merchants, **data residency** matters for some regions, and the biggest merchants have hundreds of millions of payments a year.
>
> Sixth, access. Do we need fine-grained roles, scoped to merchant accounts and stores? I'm assuming yes, and that every action is **audited**.
>
> And last, is there an API and **webhook** surface for the same data, or is this purely the UI? I'm assuming merchants want the same insights programmatically.

If they won't answer, say "I'll assume X and write it on the board" and keep going. The guide says they note wrong assumptions but hold corrections, so state assumptions explicitly so they can't be scored as misses.

### A2. Requirements (say, then write on the board)

Functional

- Search and filter payments; open one payment's full lifecycle (authorised, captured, refunded, chargeback)
- Act on a payment: refund, capture, cancel, with permissions and audit
- Insights: volume, authorization rate, refusal reasons, by method, country, issuer, store
- Reports: scheduled and on-demand exports (settlement, payments accounting)
- Terminal fleet: status, assignment, settings, health alerts
- Users, roles, API credentials, webhooks configuration

Non-functional

- Tenant isolation is absolute: no merchant ever sees another's data
- Payment visible within about 5 seconds p95 of the event
- Search p95 under 1 second; dashboards under 2 seconds
- 99.95% availability for read; write actions inherit payments API availability
- Numbers must reconcile with the ledger and settlement reports
- Full audit trail; data residency by region; PCI scope kept minimal (no PAN, only tokens and last four)

> So to summarize: this is a **multi-tenant**, **read-heavy**, **near-real-time** view over the payments platform, with a small set of high-consequence write actions. The two things I'd be most careful about are **tenant isolation** and making sure the numbers merchants see agree with what they get paid. Everything else is a performance problem.

### A3. Back-of-the-envelope numbers

> Let me put rough numbers on it. I'll assume around **thirty billion** payment events a year across the platform. That's roughly a thousand a second on average, and I'll design for **ten thousand a second** at peak, like Black Friday. Each payment generates maybe five lifecycle events, so the **event stream** into the Customer Area is closer to **fifty thousand events a second** at peak.
>
> Storage: if a searchable payment record is about two kilobytes, thirty billion a year is about **sixty terabytes** a year of hot index before replication. So I'd keep **thirteen months** hot for search, and older data in cheaper columnar storage for reports.
>
> Users: tens of thousands of companies, **a few hundred thousand** users, maybe twenty thousand concurrent at peak. Reads are small compared to writes. The ingest side is the hard part, not the query side.

### A4. High-level design

![Customer Area architecture](adyen-staff-engineer-system-design-interview-preparation-assets/diagram-2.svg)

> Here's the shape. The core payments platform and **ledger** stay the **source of truth** for money. The Customer Area is a set of **read models** built from the platform's **event stream**, which is classic **command-query separation**. Payment lifecycle events land on an ordered, replayable event stream. I'll draw it as **Kafka**, though I know Adyen has historically used its own PostgreSQL-backed streaming; the contract is what matters. **Projection consumers** enrich them with the store, payment method and issuer, strip anything in PCI scope so we only keep a token and the last four digits, and write to two read models: a search index, like Elasticsearch, for finding payments, which I understand is the most-used feature in the Customer Area, and a columnar store with minute-level rollups for insights.
>
> The projections are idempotent. Every event carries the payment's reference and a sequence number, and the consumer only applies an event if its sequence is newer than what's stored. That way replays and out-of-order delivery can't corrupt a record, and I can rebuild an entire index from the log if I need to change the schema.
>
> On top of the stores sit small services: payments query, insights, reports, terminal management, and identity and policy. Every request comes through the gateway, which resolves the user and their tenant context once, and every service asks the policy service, or a cached policy decision, whether this user can see this merchant account or store. Tenant filters are applied in the data access layer, never by the UI.
>
> Write actions like refunds don't touch the read model. They call the same payments API a merchant integration would, with an idempotency key, and the result flows back through the event stream. So the Customer Area can never disagree with the platform about money; at worst it's a few seconds behind, and the UI says so.
>
> Reports are asynchronous. A request creates a job, workers query the columnar store, write a file to object storage, and the user gets a signed link and optionally a webhook.

### A5. Core APIs

| API                                                                         | Notes                                                                                                                         |
|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| `GET /payments?merchantAccount=&store=&status=&from=&to=&cursor=`           | Cursor pagination on (createdAt, pspReference). Tenant scope comes from the token, the query only narrows it.                 |
| `GET /payments/{pspReference}`                                              | Full lifecycle timeline, with risk and 3DS outcome, refusal reason, linked refunds and disputes.                              |
| `POST /payments/{pspReference}/refunds` + `Idempotency-Key`                 | Proxied to the payments API. Permission `payments:refund` scoped to that merchant account. Returns 202, final state by event. |
| `GET /insights/authorization-rate?groupBy=issuerCountry,method&interval=1h` | Served from pre-aggregated rollups (see follow-up 2).                                                                         |
| `POST /reports` → `GET /reports/{id}`                                       | Async job; signed URL valid for a short window.                                                                               |
| `GET /terminals?store=&health=`, `PATCH /terminals/{id}/settings`           | Settings inherit company → merchant → store → terminal; writes are versioned.                                                 |

### A6. Data model (read side)

| Entity                  | Key fields                                                                                                                                                                     | Store                                                        |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| PaymentView             | pspReference, companyId, merchantAccount, storeId, amount, currency, method, issuerCountry, status, lastSequence, refusalReason, shopperRef token, last4, createdAt, updatedAt | Search index, partitioned by region then companyId and month |
| AuthRollup              | companyId, merchantAccount, storeId, minute, method, issuerCountry, attempts, authorised, refusedByReason{}                                                                    | Columnar store                                               |
| Principal / RoleBinding | userId or agentId, role, scope (company, merchant account, store set), expiresAt                                                                                               | PostgreSQL                                                   |
| AuditEvent              | actor, onBehalfOf, action, resource, decision, reason, requestId, time                                                                                                         | Append-only log, long retention                              |

### A7. Code you can sketch if they ask "how do you keep the projection correct?"

    // Projection consumer for the Customer Area payment read model.
    // Goal: idempotent and order-safe, so replays and out-of-order events can't corrupt a record.
    public final class PaymentProjectionConsumer {

        private final PaymentViewRepository repo;   // wraps the search index (or a PostgreSQL staging table)
        private final PciScrubber scrubber;          // removes PAN and anything in PCI scope before storage
        private final Enricher enricher;             // adds storeId, method, issuerCountry from reference data

        public PaymentProjectionConsumer(PaymentViewRepository repo, PciScrubber scrubber, Enricher enricher) {
            this.repo = repo;
            this.scrubber = scrubber;
            this.enricher = enricher;
        }

        // Called once per Kafka record. Kafka gives at-least-once delivery, so this must be safe to repeat.
        public void onEvent(PaymentEvent event) {
            PaymentEvent clean = scrubber.scrub(event);            // never store raw card data in a read model
            PaymentView current = repo.find(clean.pspReference()).orElse(PaymentView.empty(clean.pspReference()));

            // Sequence check: ignore anything we've already applied, or anything older than what we have.
            if (clean.sequence() <= current.lastSequence()) {
                return;                                            // duplicate or stale: dropping it is correct
            }

            PaymentView next = current.apply(enricher.enrich(clean)); // pure function: old view + event = new view

            // Conditional write: only succeeds if nobody else advanced the record since we read it.
            boolean written = repo.compareAndSet(clean.pspReference(), current.lastSequence(), next);
            if (!written) {
                onEvent(event);                                    // lost a race with another consumer: re-read and retry
            }
        }
    }

    // Events and views are immutable records, which keeps apply() easy to test.
    record PaymentEvent(String pspReference, long sequence, String type, long amountMinor,
                        String currency, String merchantAccount, String refusalReason) {}

### A8. Deep dives to offer (pick one or two, let them choose)

### Freshness: "a payment from thirty seconds ago isn't showing up"

> The **read model** is **eventually consistent**, so I'd make the lag a first-class metric: for every event, the time from when the platform emitted it to when it's queryable. I'd alert on p99 **consumer lag** per region, and the UI shows "data as of a few seconds ago" when lag crosses a threshold, instead of silently looking wrong. For the single-payment lookup, which is what a merchant does when a shopper is on the phone, I'd add a fallback: if the index misses on an exact reference, the query service reads through to the platform's payment status API. That covers the one case where freshness really matters without making the whole system strongly consistent.

### Tenant isolation

> I'd enforce it in three places so no single bug leaks data. First, the gateway puts the resolved **tenant** **scope** into a signed request context; services never accept a company ID from the client as authority. Second, the **data access layer** adds the scope filter to every query, and there's no code path that queries without one; a query with no scope throws. Third, the index itself is **partitioned** by company, so even a bad filter can only read within a partition. And I'd test it: a contract test suite that tries cross-tenant reads on every endpoint in CI, and a **canary** in production that uses a synthetic tenant and alarms if it ever sees data it shouldn't.

### Numbers that reconcile with the ledger

> The fastest way to lose a merchant's trust is a **dashboard** that says one number and a settlement report that says another. So I'd label what each number means: insights show processing-time data, near real time, and reports show settled data from the **ledger**. Every night a **reconciliation** job compares daily totals per merchant account between the **rollups** and the ledger, and any drift above a tiny threshold pages the owning team and marks that day as "being reconciled" in the UI.

### Scaling the biggest merchants (hot partitions)

> A single enterprise can be a large share of traffic on a peak day, so partitioning by company alone creates a **hot shard**. I'd partition the index by company and month, and split the very largest companies further by merchant account. On the **Kafka** side the key is the payment reference, so ordering per payment holds while load spreads evenly. Large report exports run on a separate worker pool with per-tenant **concurrency** limits so one merchant's year-end export doesn't slow everyone's **dashboard**.

### A9. Raising AI in Customer Area (say this around minute 15, right after the diagram)

> Let me point out where I think intelligence belongs here, because I'd be deliberate about it. I'd keep the **money path** **deterministic**: refunds, captures and settings changes go through the **same APIs**, permissions and **idempotency** whether a human or a model triggers them.
>
> Where AI earns its place is the gap between "the data exists" and "the merchant understands what to do." Three places. One, a merchant **assistant**: someone types "why did my **authorization rate** drop in Germany yesterday?" and an **agent** calls the insights API, the refusal-reason breakdown and the incident feed, and answers with the numbers and links it used. Two, proactive insights: instead of waiting for the merchant to look, we detect an anomaly and explain it. Three, the terminal fleet, where large merchants drown in alerts and AI can group and diagnose them.
>
> The key architectural choice is that the assistant is just another client of the same APIs, acting with the logged-in user's permissions. It gets no special back door. That's how I built our agents at Expedia: a deterministic outer workflow decides which tools are even available at each step, and the model only chooses among those. I'll put it on the diagram as a client next to the web app.

## 4. Scenario B: System Design, Customer Onboarding

**ELI5:** Onboarding is the bank checking you’re a real, honest business before letting you take card payments, like a landlord checking ID and references before handing over **keys**. Some checks are instant, some take days, some need a person to look. The system is a **patient checklist**: it keeps track of what’s done, what’s missing, and tells the merchant exactly what to fix. At the end it doesn’t just say “approved.” It **unlocks specific doors**: “you can now take payments,” “you can now get paid out.”

Context you should know: before a merchant (or a platform's sub-merchant) can take payments or receive payouts, Adyen must verify them under KYC and anti-money-laundering rules. Adyen models this as legal entities (organization, individual, sole proprietor), their owners and signatories, business lines, transfer instruments (bank accounts), and capabilities like "receive payments" or "send to transfer instrument" that are allowed only once the right checks pass. Merchants onboard through a hosted onboarding page, embedded components, or the API, and get status by webhook. The likely prompt is "Design the onboarding experience and system for new merchants."

### B1. Clarifying questions

> A few questions first.
>
> Who is onboarding? I'm assuming two flavors: a merchant signing up directly with Adyen, and a platform or marketplace onboarding thousands of its own sub-merchants through our API. The second one drives most of the volume. Is that right?
>
> What does "done" mean? I'm assuming the merchant is done when they can take their first live payment and get paid out, so the goal is **time to first payment**, not time to fill in a form.
>
> Which checks are in **scope**? I'd assume identity verification of individuals, company registry checks, ultimate **beneficial owner** checks, **sanctions** and politically exposed person screening, bank account verification, and a website or business-line review. Some are instant, some take days, and some need a human analyst.
>
> How many countries? Requirements differ by country, so I'm assuming the rules need to be data, not code.
>
> Is onboarding a one-time event? I'd assume no. A change of owner, a new business line, a new country, or a periodic review can all trigger **re-verification**, and **capabilities** can be suspended. So this is a lifecycle, not a wizard.
>
> And what can a merchant do while verification is pending? I'd assume some countries allow limited processing with payouts held, which changes the design a lot, so I want to confirm.

### B2. Requirements

Functional

- Collect legal entity, owners, documents, bank account, business lines through hosted UI, components and API
- Tell the merchant exactly what's missing or wrong, per capability
- Run checks (automatic and manual), in parallel where possible
- Grant, restrict or suspend capabilities; notify by webhook
- Re-verify on changes and periodic review
- Analyst console for manual review with full evidence

Non-functional

- Correctness over speed: never grant a capability without the required checks
- Durable, long-running workflows (minutes to weeks), survive restarts
- Every decision explainable and auditable for regulators, for years
- PII and identity documents encrypted, access-logged, residency-aware
- Country rules change without deploys
- Platforms onboarding in bulk: API at hundreds of entities a minute

> The headline is: a long-running, regulated workflow where the cost of a false approval is a compliance failure and the cost of a false rejection is a lost merchant. The metrics I'd optimize are **time to first payment** and **first-time-right** rate, meaning the share of merchants who pass without being asked for something again.

### B3. Numbers

> I'll assume a few million legal entities on the platform, with **tens of thousands of new ones a day**, mostly coming from platforms. Each one triggers five to ten checks, so **a few hundred thousand** check executions a day, a few a second on average with big bursts when a platform does a bulk import. Documents are the storage cost: a couple of megabytes each, so **terabytes a month** in **encrypted** object storage. Throughput isn't the hard part here. Durability, correctness and explainability are.

### B4. High-level design

![Customer Onboarding architecture](adyen-staff-engineer-system-design-interview-preparation-assets/diagram-3.svg)

> Here's how I'd structure it. There are three entry points, the hosted page, embeddable components and a bulk API for platforms, and they all go through one onboarding API. That API validates and stores a **versioned** legal entity record. Personal data and documents live in an **encrypted** **vault** with every access logged.
>
> The piece I'd make central is a **requirements engine**. Given a legal entity, its country and the **capabilities** it wants, it returns exactly what's needed and what's missing. The **rules are data**, versioned and reviewed by compliance, so adding a country is a config change. Crucially, the forms are generated from the same rules, so the UI can't drift from what the backend will check. That alone is the biggest lever on **first-time-right**.
>
> Then a verification orchestrator runs a durable workflow per legal entity. Think of it as a state machine with persistent timers: it fans out to check adapters for identity, company registry, sanctions and bank account, in parallel where they're independent, waits for asynchronous results, retries with backoff, and routes anything ambiguous to a manual review queue. Every step writes to an append-only decision log with the input, the rule version and the outcome, so we can explain any decision to a regulator years later.
>
> The output isn't "approved." It's capabilities. The capability service flips receive-payments or payouts to allowed or restricted, and the payments platform reads capabilities, not onboarding state. That decoupling is important: the payments path never waits on the onboarding system. Every status change emits an event that drives webhooks to the merchant or platform, and the Customer Area shows exactly what's missing, in plain language.
>
> Re-verification uses the same workflow. A changed owner, a new business line or a periodic review just starts a new workflow run against the new version of the legal entity.

### B5. Workflow states

![Onboarding workflow states](adyen-staff-engineer-system-design-interview-preparation-assets/diagram-4.svg)

| State                | Meaning                                                     | Exits                                                              |
|----------------------|-------------------------------------------------------------|--------------------------------------------------------------------|
| DATA_REQUIRED        | Requirements engine says something is missing               | Merchant submits → CHECKS_RUNNING                                  |
| CHECKS_RUNNING       | Automatic checks fanned out, waiting on results with timers | All pass → VERIFIED; any fail → REMEDIATION; ambiguous → IN_REVIEW |
| IN_REVIEW            | Analyst queue, with SLA timer                               | Approve → VERIFIED; request info → REMEDIATION; reject → REJECTED  |
| REMEDIATION          | Merchant told precisely what to fix                         | Resubmit → CHECKS_RUNNING (only affected checks re-run)            |
| VERIFIED             | Capabilities granted                                        | Change event or periodic review → CHECKS_RUNNING                   |
| SUSPENDED / REJECTED | Capabilities restricted                                     | Analyst action only, always logged                                 |

### B6. Code: the capability decision (the part that must never be wrong)

    // Decides whether a capability can be granted for a legal entity.
    // Pure and deterministic on purpose: AI can suggest and explain, but this function decides.
    public final class CapabilityDecider {

        private final RequirementsEngine requirements;   // country + capability rules, versioned data
        private final DecisionLog decisionLog;           // append-only, kept for regulators

        public CapabilityDecider(RequirementsEngine requirements, DecisionLog decisionLog) {
            this.requirements = requirements;
            this.decisionLog = decisionLog;
        }

        public CapabilityStatus decide(LegalEntity entity, Capability capability) {
            RuleSet rules = requirements.rulesFor(entity.country(), capability); // e.g. NL + RECEIVE_PAYMENTS
            List<String> missing = new ArrayList<>();
            List<String> failed = new ArrayList<>();

            for (CheckType required : rules.requiredChecks()) {
                CheckResult result = entity.latestResult(required);   // results are tied to an entity version
                if (result == null || result.entityVersion() != entity.version()) {
                    missing.add(required.name());                     // stale results don't count after a change
                } else if (result.outcome() == Outcome.FAILED) {
                    failed.add(required.name());
                } else if (result.outcome() == Outcome.NEEDS_REVIEW) {
                    missing.add(required.name() + ":review");         // a human hasn't decided yet
                }
            }

            CapabilityStatus status = !failed.isEmpty() ? CapabilityStatus.RESTRICTED
                                    : !missing.isEmpty() ? CapabilityStatus.PENDING
                                    : CapabilityStatus.ALLOWED;

            // Log the inputs, rule version and outcome so the decision is explainable years later.
            decisionLog.append(new Decision(entity.id(), entity.version(), capability,
                                            rules.version(), status, missing, failed, Instant.now()));
            return status;
        }
    }

### B7. Deep dives to offer

### Long-running workflows: why a durable orchestrator and not a queue of jobs

> A verification can take two seconds or three weeks, with timers like "remind the merchant after three days" and "escalate the review after the SLA." If I build that from queues and cron jobs, the state is smeared across five places and nobody can answer "where is this merchant stuck?" A **durable workflow** engine, something in the Temporal style or a well-built **state machine** table with an outbox, keeps one record per entity of where it is, what it's waiting for and when it times out. Every check call carries an **idempotency key** made from the entity ID, its version and the check type, so a retry after a crash never double-submits to an external provider, which matters because some of those providers charge per call.

### Bulk onboarding from platforms

> A marketplace might push fifty thousand sub-merchants in a migration. I'd accept them asynchronously with per-platform rate limits and a fair-share scheduler in front of the **check adapters**, so one platform's bulk import doesn't starve everyone else's single sign-ups or blow through an external provider's quota. The platform gets per-entity webhooks plus a batch status endpoint, and we report errors per field so their engineers can fix data in bulk.

### Privacy and data residency

> Identity documents are the most sensitive data we hold. They go to an **encrypted** store in the merchant's region, the onboarding record holds only a reference, and every read is logged with who and why. Analysts see documents through the console with watermarking and no bulk download. Retention follows the regulatory minimum and then deletes. And any AI processing of documents runs in-region with no training on the content unless we have a clear legal basis.

### B8. Raising AI in Onboarding (around minute 15)

> This is a place where AI can move the business metric directly, so let me be specific about where, and where not.
>
> Where not: the decision to grant a **capability** stays **deterministic** and auditable. A model never approves a merchant. Regulators need an explanation that's a rule and **evidence**, not a probability.
>
> Where yes, three places. First, before submission: **document AI** reads the uploaded registry extract or ID, extracts the fields, and compares them to what the merchant typed. If the company name on the document doesn't match the form, we tell them right now, instead of a week later when a check fails. That attacks the **first-time-right** rate, which I'd guess is the biggest driver of **time to first payment**.
>
> Second, a guided onboarding **assistant** that answers "what's a UBO and who counts as one in my case" in the merchant's language, grounded in the requirements engine's own output, so it can't invent a requirement.
>
> Third, for analysts: a review copilot that assembles the evidence, highlights the discrepancy, drafts the request-for-information message, and suggests a disposition with its reasons. The analyst decides. We measure whether the copilot's suggestions agree with final decisions, and whether handling time drops without any increase in decisions that are later overturned.
>
> All three sit off the critical path. If a model is down, onboarding still works; it's just slower.

    // Document pre-check: runs before submission to catch mismatches early.
    // The model extracts; deterministic code compares. Low confidence means "ask a human", never "pass".
    public PreCheckResult preCheck(Document doc, LegalEntityDraft draft) {
        Extraction ex = documentModel.extract(doc);                  // LLM or OCR model, pinned version
        if (ex.confidence() < 0.85) {
            return PreCheckResult.unclear("We couldn't read this document clearly. Please upload a sharper copy.");
        }
        List<String> mismatches = new ArrayList<>();
        if (!NameMatcher.sameEntity(ex.legalName(), draft.legalName())) {    // fuzzy match handles "B.V." vs "BV"
            mismatches.add("Company name on the document is '" + ex.legalName() + "'.");
        }
        if (!ex.registrationNumber().equals(draft.registrationNumber())) {
            mismatches.add("Registration number doesn't match the document.");
        }
        return mismatches.isEmpty() ? PreCheckResult.ok() : PreCheckResult.fix(mismatches);
    }

## 5. Follow-up 1: AI for terminal fleet health alerts and configuration issues

**ELI5:** A big chain might have 3,000 card machines, and when something breaks they get 3,000 alarms. That’s like every **smoke detector** in a building going off. The useful answer is “there’s **one fire**, in the kitchen.” So first you **group alarms** that share a cause (plain code, no AI). Then you **rank** by how much money is at risk. Then an **AI detective** reads the logs and says “these machines all broke right after Tuesday’s settings update.” It can look, but it can’t touch. Fixing things needs a safety check, and big fixes need a human.

Their words: "Merchants and support teams may manage large terminal fleets and receive many health alerts or configuration issues. How could intelligence or AI help them identify, prioritise, diagnose, or resolve issues more effectively?"

> I'd split this into four jobs, because they need different amounts of intelligence: identify, prioritise, diagnose, resolve. The mistake would be to throw an **LLM** at the raw alert stream.
>
> Identify and group is mostly **deterministic**. A merchant with three thousand terminals doesn't have three thousand problems; they usually have three. So first I'd normalize every alert into a **fingerprint**: alert type, firmware version, terminal model, store, network, and the **config version** applied. Then I'd **cluster** alerts that share a likely cause in the same time window. Two hundred terminals going offline in one region right after a config push is one incident, not two hundred alerts.
>
> Prioritise is a scoring problem: how much revenue is at risk. I'd weight each incident by the payment volume those terminals normally handle at this hour, from the same insights **rollups** we already have. A store that's closed doesn't need a page. A flagship store on a Saturday does.
>
> Diagnose is where an **LLM agent** earns its place. For each incident, an agent gets a set of read-only tools: terminal event logs, the config diff between working and failing terminals, recent firmware rollouts, network test results, known-issue articles, and the platform's own incident feed. It writes a diagnosis with evidence: "These terminals all got the new Wi-Fi profile at 9:02; the ones that didn't are fine; the profile references an SSID that doesn't exist at these stores." Every claim cites the tool result it came from.
>
> Resolve is where I'd be most careful. The agent proposes a fix, like rolling those terminals back to the previous config version, and shows the blast radius. For low-risk, reversible actions on a small number of terminals, a merchant can opt in to auto-apply. Anything bigger needs a human click. I'll come back to guardrails when we get to access control.

![Terminal fleet triage pipeline](adyen-staff-engineer-system-design-interview-preparation-assets/diagram-5.svg)

#### How the architecture changes

- Terminal telemetry becomes a stream (heartbeats, error codes, config acks) into the same event backbone, with a health projection per terminal.
- New **incident correlator** (deterministic): fingerprint, cluster, score by revenue at risk.
- New **triage agent** that consumes incidents, with read-only tools and a structured output schema.
- Terminal settings get **versioned configs** so "roll back to version N" is a safe, one-step action.
- Diagnoses appear in the Customer Area, in the assistant, and to Adyen support, with a feedback button.

#### Trade-offs

| Choice                                  | Gain                                                         | Cost, and how I'd handle it                                                       |
|-----------------------------------------|--------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Deterministic clustering before the LLM | Cheap, predictable, reduces LLM calls by orders of magnitude | Misses novel correlations; the agent can propose merging incidents                |
| Read-only diagnosis tools               | Agent can't make things worse                                | Resolution needs a separate, guarded action path                                  |
| Async diagnosis per incident            | Not on any payment path; can use a stronger model            | Seconds to a minute of latency; fine for ops                                      |
| Auto-apply for low-risk fixes           | Faster recovery                                              | Opt-in per merchant, capped blast radius, auto-rollback if health doesn't improve |

#### How I'd verify it at scale

> Three layers, which is exactly how I ran **evaluation** at Expedia. Offline, before launch: build a **replay set** from past incidents where we know the root cause from the support ticket, and score the **agent** on whether it names the right cause and **cites** the right **evidence**. **Groundedness** is checked by code where possible, meaning every cited **config version** or firmware ID must exist in the tool outputs. For the fuzzy parts we use an LLM judge, but only after we've calibrated it against support engineers' labels.
>
> In shadow mode: run the agent on live incidents without showing merchants, and compare with what support actually found.
>
> In production, the business metrics: time to resolve fleet incidents, the share of alerts merchants never have to look at because they were grouped, support ticket volume for terminal issues, and the false-diagnosis rate from the feedback button. And any time the agent can't diagnose, it must say so explicitly. In our evaluation platform we had a "could not score" result that counted against the release, and I'd do the same here: "I don't know" is a valid answer; a confident wrong one is the failure.

    // Triage pipeline: deterministic grouping first, then an LLM agent with read-only tools.
    public final class FleetTriageService {

        private final IncidentStore incidents;
        private final RevenueAtRisk revenue;       // reads hourly volume per store from the insights rollups
        private final TriageAgent agent;           // LLM agent; only receives read-only tools

        public FleetTriageService(IncidentStore incidents, RevenueAtRisk revenue, TriageAgent agent) {
            this.incidents = incidents;
            this.revenue = revenue;
            this.agent = agent;
        }

        // 1. Identify: alerts with the same likely cause in the same window become one incident.
        public void onAlert(TerminalAlert alert) {
            String fingerprint = String.join("|",
                    alert.companyId(), alert.type(), alert.model(),
                    alert.firmwareVersion(), alert.configVersion());          // no store: one cause can span stores
            Incident incident = incidents.openOrAttach(fingerprint, alert, Duration.ofMinutes(15));

            // 2. Prioritise: score by money at risk, not by alert count.
            incident.setPriority(revenue.expectedVolumeNextHour(incident.affectedTerminals()));

            // 3. Diagnose once the cluster stabilises, so we don't call the model on every alert.
            if (incident.isNew() || incident.grewBy(0.5)) {
                incidents.enqueueForDiagnosis(incident.id());
            }
        }

        // Runs asynchronously, off any payment path.
        public Diagnosis diagnose(Incident incident) {
            List<Tool> tools = List.of(                         // read-only by construction: no write tools exist here
                    Tools.terminalEventLog(), Tools.configDiff(), Tools.firmwareRollouts(),
                    Tools.networkTests(), Tools.knownIssues(), Tools.platformIncidents());
            Diagnosis d = agent.run(incident, tools, Diagnosis.SCHEMA);    // structured output, not free text

            // Groundedness check in code: every cited ID must appear in a tool result.
            if (!d.citations().stream().allMatch(c -> agent.transcript().contains(c))) {
                return Diagnosis.cannotDiagnose("Unverified evidence");    // explicit "don't know" beats a guess
            }
            return d;                                                      // includes a proposed fix + blast radius
        }
    }

Proof point

> I've built this pattern before. After an incident at Expedia where a configuration bug silently broke handoffs for about three thousand travelers while every service looked green, I built a **conversation debugger** that alerted on **journey-level** failures instead of service health. It cut detection and resolution time by about **seventy percent**. The lesson I'd bring here is the same: group by the customer-visible failure, not by the component that emitted the alert.

## 6. Follow-up 2: Authorization-rate visibility for merchants

**ELI5:** **Authorization rate** is “out of every 100 card swipes, how many said yes.” Merchants care because every “no” is a lost sale. Instead of recounting every swipe each time someone asks (too slow), you keep a running tally **per minute**, like a **scoreboard**. Some merchants want to look at the scoreboard (**dashboard**), some want a text when the score drops (**webhook**), some want the raw numbers for their own spreadsheets (API). All three read the **same scoreboard** so they never disagree.

Their words: "How would you provide visibility into authorization rates? What are the different ways a merchant might want to consume this data?" Probes: "Computed on the fly or pre-aggregated?" and "Trade-offs between a dashboard, a webhook push, and a queryable API?"

> **Authorization rate** is authorised attempts over total attempts, and the first thing I'd do is define it precisely, because it's easy to get wrong. Do retries count as new attempts? Do we exclude shopper-abandoned 3DS challenges? Are fraud blocks refusals? I'd publish one definition, **versioned**, and show it next to every number, because merchants compare our number with their own and with other processors'.
>
> On how it's produced: **pre-aggregated**, with a thin **on-the-fly** layer. The raw volume is too large to scan for every **dashboard** load. So a stream job reads authorization events and maintains **minute-level rollups** keyed by merchant account, store, payment method, card network, issuer country, issuer, and **refusal reason**, with counts of attempts and authorisations, never ratios. Ratios don't add up across dimensions; counts do. Then hourly and daily rollups are built from the minute ones. A query for "authorization rate by issuer country for the last seven days" sums counts from the hourly table and divides at read time. That's the on-the-fly part, and it's cheap because it's working on thousands of rows, not billions.
>
> Late and corrected events are handled by re-aggregating a window when a late event arrives, and the nightly reconciliation compares with the ledger.
>
> For high-cardinality drill-downs, like a single issuer BIN range, the rollups don't have that dimension. Those queries go to the columnar store's raw recent data with a time limit, and are slower, and the UI says so.

#### Three ways to consume it

![Authorization rate data flow](adyen-staff-engineer-system-design-interview-preparation-assets/diagram-6.svg)

| Channel                         | Who wants it                                 | Strengths                                                                | Trade-offs                                                                                                                              |
|---------------------------------|----------------------------------------------|--------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Dashboard in Customer Area      | Payments managers, smaller merchants         | Zero integration, explainable, drill-down, benchmarks against peers      | Pull only; nobody watches a dashboard at 3 a.m.                                                                                         |
| Webhook / alert push            | Ops and on-call teams                        | Proactive: "auth rate for Visa in Brazil dropped 8 points in 15 minutes" | Needs good anomaly detection or it becomes noise; delivery retries, HMAC signatures, idempotent receivers; we must own threshold tuning |
| Queryable API (and bulk export) | Enterprises with their own BI and data teams | Fits their warehouse, joins with their own data                          | Must be versioned and stable forever; rate limits; the metric definition becomes a contract                                             |

> I'd build them on one **source of truth**, the **rollups**, so the three channels can never disagree. The **webhook** is just a detector reading the same rollups. And for AI, the natural fourth channel is the **assistant**: "why did my auth rate drop?" is a question, not a chart, and an **agent** can query the rollups, break down by **refusal reason**, check our incident feed and issuer outages, and answer in a sentence with the numbers attached.

#### How the architecture changes

Add a stream aggregation job off the event log, minute rollups in the columnar store, an anomaly detector that compares each segment with its own seasonal baseline (same hour, same weekday), and a webhook dispatcher with retries and a dead-letter queue. The insights API and the assistant both read the rollups.

#### Verify at scale

> Correctness: a nightly job recomputes yesterday's rates from raw events and compares with the **rollups**; any difference fails a data-quality check. Freshness: lag from authorization to rollup as a tracked metric with an SLO. Alert quality: precision of the drop alerts, measured by whether merchants acknowledge them or mute them, and I'd tune per segment so small segments with ten transactions an hour don't page anyone on noise.

    // Minute rollup: store counts, never ratios, so any grouping can be computed later by summing.
    record RollupKey(String merchantAccount, String storeId, String method, String network,
                     String issuerCountry, Instant minute) {}

    final class AuthRollup {
        long attempts;                                       // every authorization attempt in this minute
        long authorised;                                     // attempts that were approved
        final Map<String, Long> refusedByReason = new HashMap<>(); // e.g. "Not enough balance" -> 12

        void add(AuthEvent e) {
            attempts++;
            if (e.authorised()) authorised++;
            else refusedByReason.merge(e.refusalReason(), 1L, Long::sum);
        }
    }

    // Drop detector: compare the last 15 minutes with the same window on the same weekday, past 4 weeks.
    final class AuthRateDropDetector {
        Optional<Alert> check(Segment segment, Counts recent, List<Counts> baselines) {
            if (recent.attempts() < 200) return Optional.empty();       // too little traffic: skip, avoids noisy alerts
            double now = recent.rate();
            double base = baselines.stream().mapToDouble(Counts::rate).average().orElse(now);
            double dropPoints = (base - now) * 100;
            if (dropPoints < 5) return Optional.empty();                // threshold is configurable per merchant
            return Optional.of(new Alert(segment, base, now, recent.topRefusalReasons(3))); // include the "why"
        }
    }

## 7. Follow-up 3: Making auth-rate features discoverable, easy and safe to enable

**ELI5:** Adyen has tricks that turn more “no”s into “yes”es, like automatically updating an expired card, but merchants don’t know they exist. It’s like a phone with great features buried in settings. You fix it by noticing what each merchant’s problem is (lots of expired cards?) and suggesting the matching trick, with an estimate of the money it would win back. Turning it on is done carefully: flip it for 1% of payments first, watch, then 10%, then everyone, and **flip it back** automatically if anything looks worse.

Their words: "The platform offers features that can improve authorization rates, but merchants don't always know they exist or how to enable them. How would you design a system that makes these features discoverable and easy to activate?" Probes: propagation to the live integration and safety; "Have you shipped something like this? How would you evaluate whether it's actually working?"; and if you only propose a static catalogue, "Could intelligence surface the right feature to the right merchant at the right time?"

Examples of the features they mean: network tokenization, real-time account updater, automatic retries of soft declines, 3DS exemption optimization, local acquiring, sending richer data (like AVS or Level 2/3 data) to issuers.

> I'd think of this as a recommendation system with a safe activation path, and I'd build it in three layers.
>
> The first layer is a feature catalogue as data: each feature has eligibility rules, like which countries, payment methods and integration types it works with, any prerequisites, like needing a certain API version, what it changes in the payment flow, and a **risk class**. That catalogue alone fixes "I didn't know it existed," and it's what the other two layers read from.
>
> The second layer is the intelligence: matching the right feature to the right merchant at the right time. I'd start with something simple and measurable before reaching for an **LLM**. For each merchant, we already know their **refusal-reason** mix from the **rollups**. If a large share of their declines are "expired card," account updater is the answer. If they have lots of soft declines that succeed on retry elsewhere, automatic retries. So a scoring model estimates the expected authorization **uplift** for each eligible feature, using the uplift we've measured on similar merchants who already turned it on. That gives a ranked list with a number attached: "this would likely recover about forty thousand euros a month."
>
> Then the LLM layer explains it in the merchant's context and answers follow-up questions, inside the Customer Area, in the **assistant**, or in the moment, for example right next to an auth-rate drop alert. The LLM **explains; it doesn't decide** eligibility or the estimate.
>
> The third layer is activation, and that's where safety lives.

![Feature recommendation and safe activation](adyen-staff-engineer-system-design-interview-preparation-assets/diagram-7.svg)

#### Propagation to the live integration, and how to make it safe

> Enabling a feature is a configuration change that the payment path reads, so it should use the same pattern as any production config. Every merchant setting is an **immutable**, **versioned** record. Enabling a feature creates a new version, and the change is published as an event, so the payment processing nodes pick it up **in seconds** from a local cache instead of reading a database on every payment.
>
> To make it safe: first, a **pre-flight** check. Some features require something on the merchant's side, like handling a new **webhook** or an updated card. We validate their integration can handle it, and if not, we say exactly what to change. Second, **gradual rollout**: enable for **one percent** of that merchant's traffic, then ten, then a hundred, with the split done by a stable hash of the payment so it's consistent. Third, automatic guardrails: during ramp-up we compare auth rate, fraud rate, chargeback signals and error rate between the enabled and the control traffic, and if anything regresses past a threshold, we roll back to the previous config version automatically and tell the merchant why. Fourth, everything's reversible in one click and audited, including who enabled it, a person or an agent.

#### "Have you shipped something like this? How do you evaluate it?"

> Yes, in two parts. At Expedia I built the **Configuration Service** for our conversation and contact-center domains: **immutable** versions, schema validation, and **Kafka** change events, so config changes went live **in seconds** without deploys, and you could answer "what was the configuration at 3 p.m. yesterday." That's the activation half.
>
> For the recommendation half, I designed and led our AI **evaluation platform**, which **more than ten** production agents use to decide whether a release ships. And on the **trip-planning** agent, I built the pipeline that compared our old deterministic workflow with the new model-driven one on the same simulated conversations before we rolled it out gradually.
>
> For this recommender, I'd evaluate at three levels. Offline: does the model rank the feature that actually helped a merchant near the top, back-tested on merchants who enabled features last year. Is the uplift estimate calibrated, meaning when we predict two points, do we see about two points. And for the LLM explanation, are the numbers it quotes the numbers from the scoring service, checked by code, plus an LLM judge calibrated against human reviewers for clarity.
>
> Online, the thing that matters is causal uplift, not clicks. I'd hold out a random set of eligible merchants who don't get the recommendation, and compare activation rate and, more importantly, authorization rate and recovered volume between the two groups. Click-through is a vanity metric here; a merchant can click and turn it off a week later.
>
> And guardrail metrics: rollback rate after activation, support tickets caused by activation, and any fraud or chargeback increase.

#### Trade-offs

| Choice                                              | Trade-off                                                                                                                                        |
|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Static catalogue vs ranked recommendations          | Catalogue is simple and safe but puts the burden on the merchant. Ranking needs data and a holdout, but it's what moves the metric.              |
| Scoring model for ranking, LLM only for explanation | Less "magical", but estimates are auditable and testable. An LLM inventing an uplift number is a trust-breaker.                                  |
| Proactive nudges                                    | Higher adoption vs notification fatigue. Cap to one recommendation a month per merchant, tied to a real signal.                                  |
| One-click enable vs requiring a developer           | Only server-side features are one click; anything needing integration changes becomes a guided task with a test in their test environment first. |

#### If they push: "Could intelligence surface the right feature to the right merchant at the right time?"

> Yes, and I'd break "right" into three parts. **Right feature**: matched to the merchant's own **refusal-reason mix**, so a merchant losing sales to expired cards hears about the account updater, not about 3DS. **Right merchant**: only merchants who are eligible and where the predicted **uplift** is worth their time, so we don't spam a small merchant about a feature that would recover twelve euros. **Right time**: triggered by a signal, like an **auth-rate drop alert**, a new country going live, or a spike in one refusal reason, and shown where they already are, next to the chart or in the assistant's answer to "why did my auth rate drop."
>
> A static catalogue is still the foundation, because the recommender and the LLM both read from it. But a catalogue on its own waits for the merchant to come looking, and the whole problem is that they don't know to look.

#### How the architecture changes

- New **feature catalogue** service (eligibility rules, prerequisites, risk class), owned as data.
- New **uplift scoring** job, batch on the analytics stack, reading the auth rollups from follow-up 2; it writes a precomputed score per merchant and feature.
- A **trigger** listener on the auth-rate anomaly stream, so recommendations can appear at the moment of a drop.
- The assistant and the Customer Area read recommendations from one API; the LLM only explains.
- Merchant settings become **versioned config with change events** and a per-payment ramp switch on the payment path.

#### How I'd verify it at scale

> Three things. The **holdout** comparison tells me the recommender causes real authorization uplift, not just clicks. **Ramp guardrails** on every activation tell me no single merchant is hurt, with auto-rollback counted and reviewed weekly. And **calibration** of the uplift estimate tells me the euro number we show is honest: if we predicted two points across a thousand merchants, we should see about two points.

## 8. Follow-up 4: Scoped ops access to the terminal fleet, and AI agents acting for the merchant

**ELI5:** Giving staff access is like handing out **keys** to a **hotel**. The cleaner gets keys to their floor, not the safe. You decide what each person can do (their **role**) and where (which stores). With hundreds of managers you don’t cut keys one by one; you hand them out by group (“all EMEA managers”). If a robot helper (AI **agent**) gets keys, it can never have more than the person who sent it, it can’t even see the “demolish building” button, and anything big needs a human to sign off on the exact plan, done a few rooms at a time.

Their words: "A merchant wants to give their operations team access to manage the terminal fleet. How do you ensure this is done safely? How do you scope what they can and cannot do?" Probes: a large enterprise with hundreds of store managers across regions; "What if the ops team is AI-first, meaning automated agents are performing these actions on behalf of the merchant?"; "What guardrails would prevent an agent from taking a destructive action, like wiping a terminal fleet?"

### The base answer: roles plus scopes

![Access model and agent guardrails](adyen-staff-engineer-system-design-interview-preparation-assets/diagram-8.svg)

> I'd separate two questions: what you can do, and where you can do it. What is the **role**: a set of permissions like view terminals, change terminal settings, reassign terminals, reboot, factory-reset. Where is the **scope**: a node in the account hierarchy, company, merchant account, or a set of stores. A **role binding** is a user, a role and a scope, plus optionally an expiry. So "store manager for the Paris stores" is the Store Operator role scoped to those stores.
>
> Permissions are **least-privilege** by default, and **destructive** permissions, like factory reset or reassigning terminals across merchant accounts, are separate permissions that aren't in any default role. Every check happens server-side, in one **policy decision point**, and every decision is **audited** with the actor, what they did, and the result.

### Hundreds of store managers across regions

> At that size, nobody can assign roles one by one, so three things change. First, group-based assignment from the merchant's identity provider: they connect **SSO**, and we map their groups, like "EMEA store managers," to **role** bindings, and provisioning and deprovisioning flow through **SCIM**. When someone leaves the company, their access is gone without anyone touching the Customer Area.
>
> Second, scopes become **attribute-based**, not lists. Instead of listing four hundred stores, the **scope** is "stores where region equals EMEA," or "the stores this user manages," using store attributes the merchant maintains. That's role-based access with attribute-based scopes, and it stays manageable as stores open and close.
>
> Third, **delegated administration**: a regional admin can grant roles, but only within their own scope and only roles no more powerful than their own. That prevents privilege escalation and takes load off the central admin.
>
> On the architecture, policy decisions have to be fast because every API call needs one. I'd compile each **principal**'s bindings into a decision cache at the edge, invalidated by change events, so a decision is a local lookup, and revocation propagates in seconds.

### When the ops team is AI agents

> This is the part I've spent the most time on. My first rule is that an **agent** is a **first-class principal**, not a user's borrowed session. It has its own identity, its own credentials, and every action records both the agent and the human or organization it acts for. So the **audit** says "agent fleet-ops-bot, acting for Acme's EMEA ops lead, rebooted forty terminals."
>
> Second, the agent's effective permission is the **intersection** of what the agent is granted and what its delegating human could do. It can never do more than the person who set it up. And agent credentials are **short-lived** and scoped to a task when possible.
>
> Third, I'd classify every action by risk: **read-only**, **reversible**, and destructive or irreversible. Reading health, or rebooting a terminal, is low risk. Pushing a config to a store is reversible because configs are versioned. Factory resets, reassigning terminals to another merchant account, and anything that affects many terminals at once are high risk.

### Guardrails against destructive actions, like wiping a fleet

> I'd put guardrails at several layers, so no single failure, whether it's a **prompt injection**, a model bug, or a bad tool call, can wipe a fleet.
>
> One, the tool layer. **Destructive** operations aren't exposed to agents by default at all. If the **agent** can't see the tool, a prompt injection can't call it. That's how we built our agents at Expedia: a **deterministic** workflow decides which tools exist at each step, and the model only chooses among those.
>
> Two, **blast-radius** limits enforced by the platform, not the agent: a cap on how many terminals one action, or one **principal** per hour, can affect. A request to reset three thousand terminals is rejected regardless of who asks, unless it goes through a separate bulk-operation path.
>
> Three, **two-phase** execution for anything high-risk. The agent creates a plan, the platform runs a dry run and shows exactly which terminals would be affected, and a human approves it. The approval is bound to that exact plan with a hash, so the agent can't get approval for ten terminals and then execute on a thousand.
>
> Four, staged execution with automatic stop. Even approved bulk actions run in waves, five terminals, then fifty, then the rest, and the platform halts if health checks fail after a wave.
>
> Five, reversibility. Prefer actions that can be undone: configs roll back by version; a "wipe" becomes a soft decommission with a grace period where possible.
>
> Six, anomaly detection on agent behavior, like an agent suddenly issuing far more actions than its baseline, which trips a circuit breaker and pauses that agent's credentials until a human looks.
>
> And all of this is enforced in the policy service, outside the model. The model's instructions say "don't do destructive things," but I treat that as a hint, never as a control.

    // Policy decision point for terminal actions. Enforced outside the model: the agent can't talk its way past it.
    public final class TerminalActionPolicy {

        enum Risk { READ, REVERSIBLE, DESTRUCTIVE }

        private final RoleBindings bindings;        // role + scope per principal, cached and event-invalidated
        private final ApprovalStore approvals;      // human approvals bound to an exact plan hash
        private final RateLedger rateLedger;        // counts terminals affected per principal per hour

        public TerminalActionPolicy(RoleBindings bindings, ApprovalStore approvals, RateLedger rateLedger) {
            this.bindings = bindings;
            this.approvals = approvals;
            this.rateLedger = rateLedger;
        }

        public Decision evaluate(Principal actor, ActionPlan plan) {
            // 1. Agents get the intersection of their own grant and their delegating human's grant.
            Set<Permission> effective = bindings.permissionsFor(actor, plan.scope());
            if (actor.isAgent()) {
                effective.retainAll(bindings.permissionsFor(actor.delegatedBy(), plan.scope()));
            }
            if (!effective.contains(plan.action().requiredPermission())) {
                return Decision.deny("Missing permission " + plan.action().requiredPermission());
            }

            // 2. Every terminal in the plan must be inside the actor's scope (e.g. "stores where region = EMEA").
            if (!bindings.scopeContainsAll(actor, plan.terminalIds())) {
                return Decision.deny("Plan includes terminals outside your scope");
            }

            // 3. Blast-radius limits apply to everyone, human or agent.
            int affected = plan.terminalIds().size();
            if (affected > plan.action().maxPerRequest()
                    || rateLedger.affectedLastHour(actor) + affected > actor.hourlyLimit()) {
                return Decision.deny("Too many terminals in one action; use the bulk operation flow");
            }

            // 4. Destructive actions by agents need a human approval bound to this exact plan.
            if (plan.action().risk() == Risk.DESTRUCTIVE && actor.isAgent()) {
                Optional<Approval> approval = approvals.find(plan.hash());   // hash covers action + terminal list
                if (approval.isEmpty() || approval.get().isExpired()) {
                    return Decision.requireApproval(plan.dryRunSummary()); // shows exactly what would change
                }
            }

            // 5. Allowed: execute in waves, and record actor plus on-behalf-of in the audit log.
            return Decision.allowInWaves(List.of(5, 50, Integer.MAX_VALUE));
        }
    }

#### How the architecture changes

- Identity gains a **principal type** (human, API credential, agent) and an **on-behalf-of** field on every request and audit record.
- Role bindings get **attribute-based scopes** (store region, store tags) and are synced from the merchant's **SSO groups via SCIM**.
- One **policy decision point**, with decisions cached at the edge and invalidated by change events, so revocation takes seconds.
- Terminal actions get a **risk class**, and destructive ones move to a separate **plan, dry run, approve, execute in waves** flow.
- New **agent monitor** watching action volume per agent, with a circuit breaker that suspends its credentials.

#### Trade-offs

| Choice                                                   | Gain                                                                 | Cost, and how I'd handle it                                                                        |
|----------------------------------------------------------|----------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| Roles plus attribute scopes, rather than per-store lists | Scales to hundreds of managers; new stores are covered automatically | Harder to see "who can touch store X"; add an access explorer that answers exactly that            |
| Cached policy decisions                                  | Fast checks on every call                                            | A few seconds of staleness on revocation; destructive actions always re-check live                 |
| Human approval for destructive agent actions             | No single model mistake can wipe a fleet                             | Slower for genuine bulk work; pre-approved runbooks for routine jobs, like a nightly reboot window |
| Hiding destructive tools from agents                     | Prompt injection can't call what doesn't exist                       | Less autonomy; agents can still propose the plan for a human to run                                |

#### Verify it at scale

> Access control is something I'd test continuously, not once. A permission matrix test in CI that tries every action with every **role** at every **scope** and checks the expected allow or deny. Red-team suites for the **agent** path: prompt injections embedded in terminal names or support tickets that try to trigger a reset, run on every release, and the pass criterion is zero **destructive** calls reaching the policy layer as allowed. In production: metrics on denied actions by reason, approval latency, how often **waves** auto-halt, and a weekly review of every destructive action, who did it and why.

## 9. The AI milestone: where and how to raise it

**ELI5:** The interviewers are checking whether you think of AI on your own, the way a good chef reaches for **salt without being reminded**. Bring it up around **minute 15**, right after your sketch. Always add the **two safety rules**: AI **never touches the money** directly, and you **test it before you trust it**.

The guide says: "If the candidate has not brought this up by the midpoint," they hint. You want to be the one who raises it, once in the base design and again on every follow-up, each time with the same two principles: AI off the money path, deterministic controls around it, and evaluation before trust.

| When                              | Customer Area                                                                                                                                                                            | Customer Onboarding                                                                               |
|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| While asking requirements (min 3) | "Is there a conversational assistant in scope? I know this team is building intelligent experiences."                                                                                    | "Is reducing time to first payment the goal? Because that's where I think automation helps most." |
| Right after the diagram (min 15)  | Merchant assistant as a client of the same APIs; proactive insights; fleet triage (A9)                                                                                                   | Document pre-check, guided assistant, analyst copilot (B8)                                        |
| In the deep dive                  | "Why did my auth rate drop" agent over rollups                                                                                                                                           | Copilot evaluation: agreement with analysts, overturn rate                                        |
| On each follow-up                 | F1 triage agent with read-only tools; F2 assistant as fourth channel; F3 recommender plus LLM explanation with holdout evaluation; F4 agents as principals, guardrails outside the model |                                                                                                   |

### If they use the hint anyway

> Yes, and I'd put it in three places, ordered by value. The highest value is closing the gap between data and action for the merchant, like explaining an authorization-rate drop and recommending the fix. Second is operations at scale, like grouping and diagnosing terminal alerts. Third is internal efficiency, like copilots for support and review analysts. In all three, the model reads and proposes, and **deterministic** systems with permissions and **audit** execute. And I wouldn't ship any of it without an **evaluation** set and a **baseline** to beat, because in payments a confident wrong answer is worse than no answer.

### Your general "how I build agents safely" paragraph (use anywhere)

> The pattern I've used in production is a **deterministic outer workflow** around a **bounded model loop**. Code decides what context to load, which tools are available at this step, and validates the output before anything is shown or executed. Inside that box, the model interprets intent, picks among the allowed tools and writes the response. Handoffs between agents pass **references, not payloads**, so each component reads fresh, authoritative data itself. And every release goes through an **evaluation gate**: **candidate against baseline** on the same dataset, with **deterministic** checks, **calibrated** LLM judges, and an explicit "could not score" that counts as a failure, not a pass.

## 10. Expedia proof points, mapped to Adyen

**ELI5:** When you claim you can do something, show a receipt. These are your **receipts**: real things you built at Expedia that look like what Adyen is asking about. One line each, then move on.

| When they ask about                  | Use                                                                                                                                                                                       | One line to say                                                                                                                                                                                       |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Shipping AI to production            | [Trip-Planning Agents](../../Project%20Deep%20Dives/Expedia%20AI%20Trip-Planning%20Agents.md)                                                                                             | "I led the architecture of the multi-agent runtime that serves hundreds of thousands of conversations a day."                                                                                         |
| Evaluating AI / "is it working?"     | [Evaluation Platform](../../Project%20Deep%20Dives/Expedia%20AI%20Evaluation%20Platform.md)                                                                                               | "More than ten agents and a hundred metrics; it blocked about fifteen regressions in six months, and regression runs went from about four hours of manual review to about twenty-five minutes in CI." |
| Comparing old vs new behavior safely | Trip-planning migration                                                                                                                                                                   | "I built a pipeline that compared the deterministic and model-driven versions on the same simulated conversations, then helped lead a gradual rollout."                                               |
| Config propagation, safe rollout     | [Configuration Service](../../Project%20Deep%20Dives/Expedia%20Configuration%20Service.md)                                                                                                | "Immutable versions plus Kafka change events; changes live in seconds without deploys, p99 reads under twenty milliseconds from cache."                                                               |
| Alerts, diagnosis, incidents         | [Conversation Debugger](../../Project%20Deep%20Dives/Expedia%20Conversation%20Debugger.md) and [Observability](../../Project%20Deep%20Dives/Expedia%20Observability%20Standardization.md) | "Journey-level alerting cut time to detect and resolve by about seventy percent; customer-reported incidents went from a third to under five percent."                                                |
| Agents with guardrails               | Trip-planning orchestration                                                                                                                                                               | "Code decides which tools exist at each step; the model chooses among them; output is validated before anything is shown as complete."                                                                |
| Influence without authority          | Evaluation Platform adoption                                                                                                                                                              | "I didn't manage the agent teams, so I migrated our production agent myself first, then made adoption easy."                                                                                          |

## 11. Questions to ask in the Q&A (pick three)

**ELI5:** Your chance to interview them. Good questions show you’re already picturing yourself doing the job, and help you decide if you want it.

1.  When the team ships an AI feature to merchants today, what does the **evaluation** and **release process** look like, and what's the part you're **least happy** with?

2.  Adyen built almost everything **in-house** on one platform. For the intelligent customer experience work, where do you draw the line between building on that platform and using external models or tools?

3.  How do agents act on behalf of merchants today? Do they go through the same **Management API** permissions as a human user, or is there a separate path? I'm curious how far the guardrail thinking has gone.

4.  What's the **one metric** this team is held to? Is it something like authorization-rate **uplift** or **time to first payment**, or support volume?

5.  What would a Staff engineer on this team own in their **first six months**, and what does great look like at the end of the first year?

6.  Where does the team feel the most **technical debt** or friction between the Customer Area, onboarding and the core platform?

7.  How does the team balance Adyen's "**launch fast and iterate**" culture with the caution that payments and compliance demand when AI is involved?

## 12. Five-minute cheat sheet

**ELI5:** The whole doc on one **index card**. Read this in the five minutes before you join the call.

- **Run the room:** say your time plan; ask 5 to 7 clarifying questions; state assumptions out loud; numbers; APIs; diagram by minute 15.
- **Customer Area in one line:** multi-tenant, read-heavy, CQRS read models over the payments event log; money actions go through payments APIs; tenant isolation in three layers; reconcile with ledger nightly.
- **Onboarding in one line:** requirements engine (rules as data) drives forms and checks; durable workflow per legal entity; output is capabilities, not "approved"; decision log for regulators.
- **AI by minute 15:** assistant as a client of the same APIs with the user's permissions; document pre-check; analyst copilot; fleet triage. Never on the money or approval decision.
- **Every follow-up:** architecture change, trade-off, verify at scale.
- **F1 fleet alerts:** fingerprint and cluster (deterministic), score by revenue at risk, LLM diagnoses with read-only tools and citations, guarded fixes; eval on replayed incidents + shadow mode.
- **F2 auth rate:** define it; minute rollups of counts not ratios; divide at read time; dashboard vs webhook vs API all from one source; seasonal-baseline alerts.
- **F3 features:** catalogue as data, uplift scoring from refusal mix, LLM explains only; versioned config + events; pre-flight, 1/10/100 ramp, auto-rollback; holdout for causal uplift. "Yes, I've shipped this": Config Service + Eval Platform.
- **F4 access:** role plus scope on the hierarchy; SSO groups + SCIM; attribute scopes; delegated admin. Agents are principals; intersection with delegator; tools hidden; blast-radius caps; plan-hash approval; waves; reversible; circuit breaker.
- **Key phrase:** "The model's instructions are a hint, never a control."

## 13. Research: what candidates report, and how Adyen actually builds

**ELI5:** What other people said after their Adyen interviews, plus what Adyen’s own engineers wrote about how they build things. Other candidates mostly got generic payment questions, not your scenarios, so your **recruiter’s guide** is still the best map. Adyen’s blog tells you their **house style**, so you can design in a way that sounds familiar to them.

Added 24 Nov 2026 from a web search. The candidate reports are thin and mostly third-hand, so the recruiter's guide (sections 1 to 8) is still your best source. The engineering-blog facts are from 2018 to 2021 posts, so treat them as "how Adyen has historically built things," not as today's exact stack.

### 13a. What candidates say about the system design round

| Source                                                                                                                     | What it says                                                                                                                                                                                                                                                                                                                                                                         | How much to trust it                                                                    |
|----------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| [LeetCode, Bangalore SWE report](https://leetcode.com/discuss/post/8302375/bangalore-adyen-interview-experience-by-jh4f4/) | 55-minute design round with two senior engineers. Prompt: an IPL cricket ticket-booking system. They walked through requirements, core entities, core APIs, then the high-level design, and the candidate ran out of time before finishing.                                                                                                                                          | One real candidate, no date. Useful for the shape: **entities and APIs before boxes**.  |
| [Interview Query guide](https://www.interviewquery.com/interview-guides/adyen-software-engineer) (updated Nov 2026)        | Candidates designed a payment service provider or an e-commerce payment gateway. One rejection was blamed on too little depth on concurrency. Interviewers ask "how does this behave under concurrent access or high load."                                                                                                                                                          | Synthesized from 37 reports by an editorial team. Good signal on **concurrency depth**. |
| [PracHub guide](https://prachub.com/interview-guide/adyen-software-engineer-interview-questions-guide-2026) (Sep 2026)     | Practice prompts: card transaction counts over a rolling 10-second window; integrating with third-party payment networks with high availability; modernizing a legacy system without downtime; building a PSP (HTTP APIs, request content, authentication); consistency during a network partition. Tip: "Knowing a pattern by name is not enough"; name the trade-off you accepted. | Mix of reported and self-written prompts; it doesn't say which.                         |
| [Dataford EM guide](https://dataford.io/interview-guides/adyen/engineering-manager)                                        | "Design a Payment Processor"; "Design an ML-enabled Adyen payment gateway that routes, authorizes, and monitors payments reliably at scale"; "Design an idempotent distributed payment flow that prevents duplicate charges during retries, timeouts, and failover."                                                                                                                 | Engineering-manager loop, undated. The only source with an ML or AI angle.              |
| [Educative article](https://www.educative.io/blog/adyen-system-design)                                                     | Says 45 to 60 minutes. Advice: start global (regions, data residency, failure domains), idempotency across regions, state correctness over availability for money.                                                                                                                                                                                                                   | A course promo; the dialogues are illustrative.                                         |
| Glassdoor, Blind                                                                                                           | Couldn't be read (Glassdoor blocks automated reading; the Blind page had no post content).                                                                                                                                                                                                                                                                                           | Worth a manual look on your phone.                                                      |

**What this means for you.** Nobody online reports the Customer Area or Customer Onboarding prompts, or the AI milestone. That fits: your recruiter's guide is a newer, team-specific CX format, and the online reports are generic SWE loops. Two lessons carry over:

1.  **Entities and APIs early.** The one real report shows interviewers walking requirements, then entities, then APIs, then boxes. Your sections A5, A6 and B5 cover this; say them out loud before the diagram.
2.  **Concurrency and idempotency depth.** A reported rejection was for shallow concurrency. Have one crisp concurrency answer per scenario ready (below).

### 13b. Concurrency answers to have ready

### Customer Area: two support agents refund the same payment at the same time

> Two layers protect this. Each refund request carries an **idempotency key**, so a double-click or a client retry returns the first result instead of creating a second refund. But two different people are two different **keys**, so the real protection is in the payments platform: the refund is checked against the remaining refundable amount inside one transaction on that payment's record, with a **row lock** or an optimistic version check. The second refund either fails with "amount exceeds remaining balance" or succeeds if there really was enough left for a partial refund. The Customer Area never does this arithmetic on its **read model**, because the read model can be a few seconds behind.

### Onboarding: a verification result arrives while the merchant is editing their data

> Every check result is tied to the version of the legal entity it was run against. If the merchant changed their company name at version 7 and a registry check comes back for version 6, the decider treats it as stale, records it, and the workflow reruns that check for version 7. Writes to the legal entity use **optimistic concurrency**, so two people editing on the platform side can't silently overwrite each other; the second gets a conflict and sees the latest version.

### 13c. If you get a generic payments prompt instead

Your recruiter's guide makes this unlikely, but a backup is cheap.

### "Track card transaction counts over a rolling 10-second window" (velocity check)

> This is a classic fraud **velocity check**: "has this card been used more than N times in the last ten seconds?" It's on the authorization path, so it must answer in about a millisecond. I'd keep **per-card** counters in memory, sharded by a **hash** of the card token so every request for a card lands on the same node. Each counter is a **ring of ten** one-second buckets, which uses constant memory and gives a sliding window that's accurate to one second. If a node dies we lose at most ten seconds of history, and for a velocity check I'd accept that rather than add a network round trip to a database on every payment. If it must survive failures, I'd replicate the increments asynchronously to a standby.

    // Sliding-window counter: ten one-second buckets per card, constant memory, thread-safe.
    public final class VelocityCounter {

        private static final int BUCKETS = 10;                       // 10-second window, 1-second resolution

        private static final class Window {
            final long[] counts = new long[BUCKETS];                 // count per second
            final long[] seconds = new long[BUCKETS];                // which epoch-second each bucket holds
        }

        private final ConcurrentHashMap<String, Window> windows = new ConcurrentHashMap<>();

        // Records one attempt and returns the count in the last 10 seconds, including this one.
        public long recordAndCount(String cardToken, long nowMillis) {
            long nowSec = nowMillis / 1000;
            Window w = windows.computeIfAbsent(cardToken, k -> new Window());
            synchronized (w) {                                       // lock per card, not global: cards don't contend
                int slot = (int) (nowSec % BUCKETS);
                if (w.seconds[slot] != nowSec) {                     // bucket holds an old second: reuse it
                    w.seconds[slot] = nowSec;
                    w.counts[slot] = 0;
                }
                w.counts[slot]++;
                long total = 0;
                for (int i = 0; i < BUCKETS; i++) {
                    if (nowSec - w.seconds[i] < BUCKETS) {           // only count buckets inside the window
                        total += w.counts[i];
                    }
                }
                return total;
            }
        }
        // A background sweeper removes cards idle for more than 10 seconds so memory stays bounded.
    }

### "Design an idempotent payment flow that prevents duplicate charges"

> The merchant sends an **idempotency key** with each payment request. Before calling the card network, we insert the key with the request **hash** and a status of "in progress" using a **unique constraint**; if the insert fails, someone already started this payment, and we return the stored result, or a 409 if it's still in progress. If the same key arrives with a different request body, that's a client bug and we reject it. After the network responds, we store the result against the key in the same transaction as the payment record. The hard case is a **timeout** with the network: we don't know if the charge happened. We never blindly retry the authorization; we query the network or the acquirer for the status, or reverse it, and only then answer. Adyen has written that its **idempotent** payments API is backed by a distributed database so every payment node can check **keys** locally, which is exactly the **trade-off** I'd make: a key lookup must not depend on one central database.

### 13d. How Adyen builds, and lines to drop in

| Fact (from Adyen's own posts)                                                                                                                                                                                                                                                                                                                                                          | Line to use in the interview                                                                                                                                                                                           |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| One platform, one monorepo, almost all Java, split by business domain rather than many microservices. KISS "almost to a fault." [Design to Duty, part 1](https://www.adyen.com/knowledge-hub/design-to-duty-adyen-architecture)                                                                                                                                                        | "I'd keep this as a module in the platform rather than a new microservice, unless it needs a different scaling or availability profile."                                                                               |
| Layers have different priorities: the edge wants availability and low latency, accounting wants accuracy, data processing wants throughput. [Part 2](https://www.adyen.com/knowledge-hub/design-to-duty-adyen-architecture-part2)                                                                                                                                                      | "The Customer Area read side can trade freshness for throughput; anything that moves money inherits the accounting layer's accuracy-first priority."                                                                   |
| PostgreSQL is the default for almost everything, at hundreds of terabytes. Kafka was considered for reporting and rejected at the time for an in-house PostgreSQL streaming framework with exactly-once processing. [Part 2](https://www.adyen.com/knowledge-hub/design-to-duty-adyen-architecture-part2)                                                                              | "I've drawn Kafka as the event stream, but I know you've historically used your own PostgreSQL-backed streaming. What matters is the contract: ordered per payment, replayable, exactly-once or idempotent consumers." |
| Elasticsearch powers payment search in the Customer Area, "the most used functionality," near real time "usually within seconds," fed by an in-house consumer framework that filters, converts and bulk-persists. Also used for monitoring spikes, drops and anomalies. [Elastic blog](https://www.elastic.co/blog/why-elasticsearch-is-an-indispensable-component-of-the-adyen-stack) | This matches section A4 almost exactly. Say "search index, like Elasticsearch" and mention that payment search is the most-used feature, which is why its freshness gets an SLO.                                       |
| Accounting is double-entry; every record goes through templates that are mathematically checked to net to zero. "For every euro… we know exactly where it came from and where it went." [Part 2](https://www.adyen.com/knowledge-hub/design-to-duty-adyen-architecture-part2)                                                                                                          | Supports your reconciliation deep dive: "insights must reconcile with the ledger, which is double-entry and always nets to zero."                                                                                      |
| Analytics: Spark on Hadoop plus Airflow, on their own servers. Hard part: feeding results back into real-time systems.                                                                                                                                                                                                                                                                 | For F2 and F3: "Batch uplift models can run on your Spark stack; the online part only reads a precomputed score."                                                                                                      |
| Never proprietary for core flows; buy for peripheral things, and they name **KYC background checks** as a buy example. [Decisions post](https://dev.to/adyen/design-to-duty-how-we-make-architecture-decisions-at-adyen-4alo)                                                                                                                                                          | Onboarding: "The check adapters wrap external KYC providers, which I'd buy, behind our own interface so we can swap them; the workflow and decision logic are core, so we own them."                                   |
| A custom graph database on PostgreSQL is used for fraud and **onboarding checks**. [OSS or in-house](https://www.adyen.com/knowledge-hub/the-adyen-way-of-engineering-oss-or-built-in-house)                                                                                                                                                                                           | Onboarding deep dive: "Linking entities, like the same director or bank account across merchants, is a graph problem; I'd reuse whatever graph capability you already run for risk."                                   |
| Deploy is separate from activate: features are toggled one by one in production, then canaried. Trunk-based development. [Scaling post](https://www.adyen.com/knowledge-hub/from-0-100-billion-scaling-infrastructure-and-workflow-at-adyen)                                                                                                                                           | Follow-up 3 is built on this: "Enabling an auth-rate feature for a merchant is the same idea as your own feature toggles: versioned, canaried, instantly reversible."                                                  |
| "20x" is their internal scaling rule of thumb.                                                                                                                                                                                                                                                                                                                                         | In numbers: "I'd make sure this design holds at 20x today's volume, which I understand is a rule of thumb you use."                                                                                                    |

## 14. Assumptions to check

**ELI5:** The parts that are **educated guesses**, not confirmed facts. Say them as “I’d assume…” in the interview, not as truths.

- Scale numbers (thirty billion payment events a year, peak ten thousand a second, user counts) are round planning assumptions, not Adyen figures. Present them as assumptions.
- Engineering-blog facts in section 13 come from Adyen posts written between 2018 and 2021; the stack may have moved on, so phrase them as "I read that you..." rather than as current fact.
- Adyen product details (account hierarchy, capabilities, legal entities, named auth-rate features) are from public Adyen documentation as best recalled; the exact feature names may have changed.
- Expedia figures come from the Project Deep Dives docs, which flag some numbers as team results. Say "we" for team outcomes and "I" for your own design work.
- Which scenario you get is the interviewer's choice; the guide's per-scenario follow-ups were listed together, so any follow-up can come with either scenario.

Created 24 Nov 2026.
