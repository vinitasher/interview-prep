# Intuit Interview Preparation

Vinit Asher • Prepared November 30, 2026 for Tuesday, December 1 • First round: design discussion and whiteboard, then 25 minutes of live coding, no AI. Also covers hiring manager, values, AI and craft demo for later rounds • Read-aloud answers **Contents**

1.  [Quick read (10 minutes)](#quick)
2.  [Tomorrow's round: design, whiteboard, 25-minute coding](#tomorrow) (time box, IDE setup, scripts, reported questions, 10 designs with code)
3.  [Which round is it? What to read](#rounds)
4.  [Intuit in two minutes](#intuit)
5.  [Story map](#stories)
6.  [Opening and motivation](#open)
7.  [Intuit values and behavioral](#values)
8.  [Hiring manager: Staff scope](#hm)
9.  [AI round](#ai)
10. [System design](#design)
11. [Craft demo](#craft)
12. [Coding refresh](#coding)
13. [Questions to ask](#ask)
14. [Night-before checklist](#checklist)
15. [Details filled in](#filled)
16. [Sources](#sources)

## Quick read (10 minutes)

Tomorrow

**Design + whiteboard, then the last 25 minutes coding one component of your design, no AI.** Read [Tomorrow's round](#tomorrow) first. The most reported Intuit prompt is a [highly available tax refund status service](#d1). Disable AI completion in your IDE tonight.

The six things to land, whatever the round

1.  **You build AI that takes real actions for real customers, safely.** Expedia trip-planning agents search, price and book. That maps directly onto Intuit's "done-for-you" agents that send invoices, chase payments and run payroll.
2.  **You decide with evaluation, not vibes.** You built the evaluation platform used by 10+ agent teams (100+ metrics, LLM and deterministic judges, CI quality gates). Intuit ships a "GenOS Evaluation Service"; you've built the same thing.
3.  **Correctness beats cleverness with money.** Model proposes, deterministic code verifies: idempotency keys, re-checking amounts against the system of record, approval thresholds, audit trail. Say this in every design answer.
4.  **Expert in the loop.** Intuit's strategy pairs AI with human experts (TurboTax and QuickBooks experts). Your agents had human handoff and elicitation; use the phrase "AI plus human intelligence".
5.  **You are a Staff engineer, not a senior.** Intuit candidates report being downleveled. Every story should show scope across teams: a platform others adopted, a standard you set, a decision you changed for the org.
6.  **Tests and working code.** In any hands-on round, a smaller flow that works end to end, with validation and tests, beats a big design that doesn't run.

Your three best stories for Intuit

- **Evaluation platform**: started as Kubernetes plus Spark, you changed it to a Python SDK, adoption jumped. Use for: ambiguity, courage, changing your mind, impact.
- **Lost feedback writes** after the Langfuse to LangSmith switch: data integrity incident you owned openly. Use for: integrity, failure, "the bug that matters in finance".
- **Trip-planning agents**: model-centered tool selection, memory, A2A handoffs, streaming. Use for: system design, AI depth, biggest project.

Your one-line pitch

> "I'm a Principal engineer at Expedia who builds agentic AI that does real work for customers, and the evaluation and platform layers that make it safe to ship. Intuit is turning QuickBooks and TurboTax into done-for-you agents for a hundred million people, and that's exactly the problem I want to work on."

Format reminders

- Hiring manager slots at Intuit are often **30 minutes**: keep answers to 60–90 seconds and leave 5–8 minutes for your questions.
- The hiring manager round may also be technical. Have the eval-platform architecture ready to sketch.
- If it's the craft demo, open with a 2-minute demo of the working flow before showing any code.

## Tomorrow's round: design, whiteboard, then 25 minutes of coding

What the recruiter said

- The engineer **emails the question at the start**. Read it, then ask clarifying questions.
- High-level design discussion, then sketch the architecture on **your own whiteboard tool** (Excalidraw, draw.io or tldraw), shared on screen.
- **Last 25 minutes: code a focused component of the system you just designed**, on your laptop, in your IDE.
- **No AI tools.** Think out loud the whole time.

The strategy in one line

> Design so that the hardest correctness problem lands in one small component, name that component on the whiteboard, and offer to code it. Then you're coding something you've already practiced.

Almost every Intuit prompt has the same heart: **money or status that must be exactly right, under retries and concurrency**. The ten components below cover it: idempotency, state machines, double-entry, scheduling, rate limiting, caching, tax math and key generation.

### Time box (assuming 60 minutes; scale down if it's 45)

| Minutes | Do                                                                                                                           | Say                                                                                 |
|---------|------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| 0–5     | Read the email twice. Write requirements as bullets on the whiteboard.                                                       | "Let me read this carefully and then ask a few questions before I design anything." |
| 5–10    | Clarify: users, core flows, scale, consistency needs, what's out of scope. Write numbers down.                               | "I'll assume X. Is that reasonable?"                                                |
| 10–25   | Draw boxes: clients, API, services, data stores, queues, external systems. Walk one request end to end. Then the data model. | "Let me walk one request through the system."                                       |
| 25–33   | Deep dive on the risky part: failures, retries, idempotency, consistency, scale, observability. Name the component to code.  | "The part that has to be exactly right is X. That's what I'd like to code."         |
| 33–35   | Agree on the interface: class, method signatures, what's in and out of scope for 25 minutes.                                 | "In-memory store, single process, I'll note where the DB goes."                     |
| 35–55   | Code: types, happy path, then edge cases. Run it early.                                                                      | Narrate each decision.                                                              |
| 55–60   | Run tests, walk through one, say what you'd add next.                                                                        | "With more time I'd add…"                                                           |

If the interviewer picks the component, go with it. If they pick something you haven't practiced, start from the interface and the tests anyway; the habits below carry over.

### IDE setup tonight (no AI allowed)

- **Turn off every AI feature** in your IDE so there's no doubt: in IntelliJ, disable the AI Assistant / JetBrains AI plugin, full-line code completion (Settings \> Editor \> General \> Inline Completion), and GitHub Copilot or any similar plugin. Tell the interviewer at the start: "I've disabled AI completion in my IDE."
- Create an empty **Java 21** project now (for example `intuit-live`) with a `Main` class that runs. Add `-ea` to the run configuration's VM options so `assert` works. JUnit 5 is optional; a `main` with asserts is fine and faster.
- Increase the editor font (16–18 pt) for screen share. Close Slack, email notifications and other windows. Keep the email with the question open on the side.
- Open Excalidraw in a browser tab and try sharing it. Prepare a few boxes you can copy: Client, API Gateway, Service, DB, Cache, Queue, Worker, External.
- Practice typing one component below from memory without autocomplete beyond normal IDE completion.

### Think-aloud scripts

### Opening, after reading the question

"Thanks. Let me restate it to make sure I've got it: we need a service that does X for Y users, and the key thing is Z. Before I design, I have a few questions about scale, consistency and scope."

Clarifying questions to pick from

- Who are the users and what are the two or three core actions?
- Rough scale: users, requests per second, peak versus average? Is there seasonality, like tax season or month end?
- What has to be strongly consistent, and where is eventual consistency fine?
- What external systems are involved (IRS, banks, card networks, email)? How reliable and fast are they?
- Latency targets for reads and writes? Availability target?
- Security and compliance: PII, PCI, audit requirements?
- What's explicitly out of scope?

### Moving to the whiteboard

"I'll start with the high-level picture and then go deeper where the risk is. On the left are the clients, web and mobile. Requests go through the API gateway, which handles auth and rate limiting, to the X service. X owns its data in Postgres. Slow or unreliable work goes through a queue to workers. Let me walk one request through it…"

"For the data model, the main table is… keyed by… because the main query is…"

### Trade-offs and deep dive

"There are two ways to do this. Option one is simpler, but it breaks when… Option two handles that at the cost of… Given our scale and the fact that this is money, I'd pick option two."

"The failure I worry about most is a retry after a timeout, because we don't know whether the first call succeeded. So every write takes an idempotency key, and we store the result against it."

### Proposing and starting the coding part

"For the coding part, I'd like to implement the X component, because that's where correctness lives. I'll keep it in memory in a single process and mark where the database and the queue would go. Here's the interface I'm thinking of… Does that work?"

"I'll start with the types, then the happy path, then the edge cases, and I'll write a few tests in main as I go so we can run it."

While coding

- "I'm using BigDecimal here, never double, because this is money."
- "This check is here because a duplicate request can arrive while the first one is still running."
- "I'll make this synchronized for now; in production this is a conditional write in the database."
- "Let me run it now before adding more."

If you get stuck

"Let me step back. What I need here is… The simplest version that works is… I'll write that first and improve it."

If time runs out

"I'm not going to finish this edge case, so let me tell you how I'd handle it: … And the test I'd add is …"

### What candidates report Intuit asking

| Prompt                                                                                                                                                 | Evidence                                                                                                                                                             | Component to code                         |
|--------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| **High-availability service to check tax refund status**                                                                                               | Two first-hand Glassdoor reports: Feb 2025 (Builder Catalyst) and Jul 2025 (Principal SWE, Mountain View, paired with a balanced-parentheses coding question) \[S6\] | [Refund status tracker](#d1)              |
| Recurring payment system for vendors with flexible schedules                                                                                           | First-hand Glassdoor, Staff SWE (older, 2020) \[S6\]                                                                                                                 | [Recurring schedule](#d4)                 |
| Build an AI-based service; design with AI integration                                                                                                  | First-hand Glassdoor, Principal Jan 2025; Senior Staff Jan 2026; Principal Nov 2025 (system design including AI/ML) \[S6\]                                           | [AI request router and validator](#d10)   |
| Create a cache on a Spring API; extend a Spring app                                                                                                    | First-hand Glassdoor, Staff SWE, Mar 2026 \[S6\]                                                                                                                     | [LRU cache with TTL](#d7)                 |
| Rate limiter; VIP-aware rate limiter                                                                                                                   | Question banks, Aug–Nov 2026 (not first-hand; signature `rateLimit(key, intervalSeconds, maxLimit)`) \[S7, S8\]                                                      | [Rate limiters](#d5)                      |
| Thread-safe key generation service with base-62 keys                                                                                                   | Question bank, Nov 2026; also in your earlier coding guide \[S7\]                                                                                                    | [Key generator](#d9)                      |
| Payment processing for small businesses; banking transaction and ledger system                                                                         | Vendor guides (not first-hand) \[S9\]                                                                                                                                | [Idempotent payments](#d2), [Ledger](#d3) |
| Tax calculation engine with filing statuses                                                                                                            | Vendor guides \[S9\]                                                                                                                                                 | [Tax calculator](#d8)                     |
| Notification system for overdue invoices                                                                                                               | Vendor guide \[S9\]                                                                                                                                                  | [Reminder scheduler](#d6)                 |
| Also seen: role-aware user views, running median over a sliding window, parking lot (LLD), vehicle telematics backend, phone contacts, movie ticketing | Mixed; older or question banks \[S6, S7\]                                                                                                                            | Prepare by talking, not coding            |

No public report describes this exact first-round format (design, then 25 minutes of coding), so the pairing of prompt and component is my best guess. The coding in reports is LeetCode-medium or "extend a Spring app", so the components below are sized for 25 minutes.

### Design prompts with the component to code

Each card: what to clarify, numbers, a sketch to copy onto Excalidraw, the points that score, then a tested Java component sized for 25 minutes. Practise D1 first, then D2 and D5.

### D1. Design a highly available service to check tax refund status (most reported)

Clarify

- Federal only, or state too? (Assume both; each state is another source.)
- Where does status come from? (IRS and state agencies: acknowledgements for e-file accepted or rejected, then refund approved and sent. Sources are slow, rate-limited and often update in daily batches.)
- Users: TurboTax filers checking in web and mobile; push notification when it changes.

Numbers (say them as assumptions)

- ~50M returns a season. Reads peak in Feb–Apr and spike right after the IRS's overnight update: maybe **20–50k reads/second** at peak. Writes are far fewer: ~50M returns × ~5 status changes ≈ 250M events a season.
- Read-heavy by 100x or more, so design the read path for cache hits. Target 99.99% availability for reads; status can be minutes stale.

Sketch

    [Web / Mobile] --GET /refunds/{returnId}--> [API Gateway: auth, rate limit]
                                                      |
                                                      v
                                           [Refund Status API] --read--> [Cache (Redis), TTL 5 min]
                                                      |                          | miss
                                                      +--------------------------+--> [Status DB: returnId -> status, seq]
                                                                                        (DynamoDB / Postgres, multi-region)
     [IRS / State agencies] --batch files / acks / APIs--> [Ingestion pollers + adapters]
                                                      |   (per-source rate limits, retries)
                                                      v
                                             [Kafka: status-events, keyed by returnId]
                                                      |
                                                      v
                                   [Status Applier]  --conditional write (seq)--> [Status DB]
                                                      |-- invalidate --> [Cache]
                                                      '-- outbox --> [Notification service] --> push / email

Walk-through (read aloud)

"Two paths. The **write path** pulls status from the IRS and state agencies through adapters, one per source, because each has its own format, schedule and rate limit. Adapters normalize everything into a status event with the return ID, the new status and a sequence number, and publish to Kafka keyed by return ID so events for one return stay in order. A status applier consumes them and writes to the status table with a conditional write: only if the sequence is newer and the transition is legal. Then it invalidates the cache and writes to an outbox, which drives notifications."

"The **read path** is where availability matters. The API reads from Redis first, then the database. Status changes at most a few times a day, so a five-minute TTL plus invalidation on change gives a very high hit rate. The database is replicated across regions and reads are served locally. If the database is down, we serve the cached value with its 'last updated' time rather than an error. Customers care more about seeing something than about the last few minutes."

Points that score

- **Push, don't make people poll:** notifications on change cut read load at peak.
- **Idempotent, ordered, validated updates**: duplicates and late events are normal with batch sources.
- **Graceful degradation**: serve stale with a timestamp; circuit-break a slow agency adapter so it can't affect others.
- **Thundering herd** after the IRS update: pre-warm the cache from the applier, add jitter to client refresh, rate-limit per user.
- **Security**: return IDs are not guessable; check the caller owns the return; mask PII in logs.
- **Observability**: lag from agency update to our status, per source; error rates by adapter.

Component to code: status applier with a state machine (tested)

    import java.time.Instant;
    import java.util.ArrayList;
    import java.util.EnumSet;
    import java.util.List;
    import java.util.Map;
    import java.util.Set;
    import java.util.concurrent.ConcurrentHashMap;
    import java.util.function.BiConsumer;

    // Core component for "Design a highly available service that checks the status of a tax refund".
    // Applies status events from the IRS / state agencies safely: duplicates and out-of-order events are ignored,
    // illegal transitions are rejected, and customers are notified only when the status really changes.
    public class RefundStatusTracker {

        enum Status {
            SUBMITTED, ACCEPTED, REJECTED, APPROVED, SENT;

            // Allowed next states. A terminal state (REJECTED, SENT) allows nothing.
            Set<Status> next() {
                return switch (this) {
                    case SUBMITTED -> EnumSet.of(ACCEPTED, REJECTED);
                    case ACCEPTED -> EnumSet.of(APPROVED);
                    case APPROVED -> EnumSet.of(SENT);
                    case REJECTED, SENT -> EnumSet.noneOf(Status.class);
                };
            }
        }

        // sequence comes from the source (or its file/batch timestamp); it orders events per return.
        record StatusEvent(String returnId, Status status, long sequence, Instant at) {}
        record RefundView(String returnId, Status status, long sequence, Instant updatedAt) {}

        enum Outcome { APPLIED, DUPLICATE, STALE, ILLEGAL }

        // In production: a DynamoDB/Postgres table keyed by returnId, with a conditional write on sequence.
        private final Map<String, RefundView> store = new ConcurrentHashMap<>();
        private final BiConsumer<String, Status> notifier; // push/email when the status changes

        RefundStatusTracker(BiConsumer<String, Status> notifier) { this.notifier = notifier; }

        Outcome apply(StatusEvent e) {
            Outcome[] result = new Outcome[1];
            // compute() runs atomically per key, which mimics a conditional (compare-and-set) DB write.
            store.compute(e.returnId(), (id, cur) -> {
                if (cur == null) {
                    // First event must be SUBMITTED; anything else means we missed data, so reject and alert.
                    result[0] = e.status() == Status.SUBMITTED ? Outcome.APPLIED : Outcome.ILLEGAL;
                    return result[0] == Outcome.APPLIED ? new RefundView(id, e.status(), e.sequence(), e.at()) : null;
                }
                if (e.sequence() == cur.sequence() && e.status() == cur.status()) { result[0] = Outcome.DUPLICATE; return cur; }
                if (e.sequence() <= cur.sequence()) { result[0] = Outcome.STALE; return cur; }   // late, older event
                if (!cur.status().next().contains(e.status())) { result[0] = Outcome.ILLEGAL; return cur; }
                result[0] = Outcome.APPLIED;
                return new RefundView(id, e.status(), e.sequence(), e.at());
            });
            // Notify outside the atomic block; in production, an outbox table + consumer guarantees delivery.
            if (result[0] == Outcome.APPLIED) notifier.accept(e.returnId(), e.status());
            return result[0];
        }

        // Read path. In production this sits behind a cache with a short TTL, because reads vastly outnumber writes.
        RefundView get(String returnId) { return store.get(returnId); }

        public static void main(String[] args) {
            List<String> sent = new ArrayList<>();
            RefundStatusTracker t = new RefundStatusTracker((id, s) -> sent.add(id + ":" + s));
            Instant now = Instant.parse("2026-02-10T08:00:00Z");

            assert t.apply(new StatusEvent("R1", Status.SUBMITTED, 1, now)) == Outcome.APPLIED;
            assert t.apply(new StatusEvent("R1", Status.ACCEPTED, 2, now)) == Outcome.APPLIED;
            assert t.apply(new StatusEvent("R1", Status.ACCEPTED, 2, now)) == Outcome.DUPLICATE; // redelivery
            assert t.apply(new StatusEvent("R1", Status.SUBMITTED, 1, now)) == Outcome.STALE;    // out of order
            assert t.apply(new StatusEvent("R1", Status.SENT, 3, now)) == Outcome.ILLEGAL;       // skipped APPROVED
            assert t.apply(new StatusEvent("R1", Status.APPROVED, 3, now)) == Outcome.APPLIED;
            assert t.apply(new StatusEvent("R1", Status.SENT, 4, now)) == Outcome.APPLIED;
            assert t.get("R1").status() == Status.SENT;
            assert t.apply(new StatusEvent("R2", Status.APPROVED, 1, now)) == Outcome.ILLEGAL;   // no history
            assert sent.equals(List.of("R1:SUBMITTED", "R1:ACCEPTED", "R1:APPROVED", "R1:SENT")); // one notice per change
            System.out.println("RefundStatusTracker OK");
        }
    }

Follow-ups

- *"How do you replay if the applier had a bug?"* Events are in Kafka and the raw files in object storage; reset the consumer offset and re-apply. Idempotent writes make replay safe.
- *"Multi-region writes?"* Single writer per return (partition by return ID, home region) avoids conflicts; reads are global.
- *"Add an AI assistant: 'where is my refund?'"* It calls this API as a tool, with the user's identity; it never guesses a date. Explains common delay reasons from a vetted knowledge base (RAG), hands off to an expert if the status is stuck.

### D2. Design a payment processing system for small businesses

Clarify

- Card and ACH? Pay an invoice online (QuickBooks Payments)? Refunds in scope? Which currencies?
- Do we talk to a processor (e.g. Stripe/Adyen-like) or to card networks directly? (Assume a processor.)

Numbers

- ~7M businesses, say 20M payments/day, ~250/s average, ~2,500/s peak at month end. Strong consistency for payment state; reporting can lag.

Sketch

    [Customer pays invoice] --> [API Gateway] --> [Payment API] --(idempotency key)--> [Payments DB: payment, state, key]
                                                        |                                        ^
                                                        v                                        |
                                              [Payment orchestrator: state machine] --> [Processor adapter] --> [Card network / ACH]
                                                        |                                        |
                                                        |<--------- webhooks (async results) ----'
                                                        v
                             [Ledger service (double-entry)]   [Outbox -> Kafka] --> invoices, notifications, risk, reporting
                                                        ^
                                          [Daily reconciliation job vs processor settlement files]

Points that score

- Payment state machine: CREATED → AUTHORIZED → CAPTURED → SETTLED, plus FAILED and REFUNDED.
- **Idempotency key** on every write, stored with the result; same key and different body is an error.
- Unknown outcomes (timeouts) become PENDING and are resolved by querying the processor or by webhook, never by blind retry.
- Ledger is double-entry and append-only; balances are derived. Daily reconciliation with processor files.
- Outbox pattern so "payment captured" and "event published" can't disagree. PCI: tokenize cards, never store PANs.

Component to code: idempotent payment processor (tested)

    import java.math.BigDecimal;
    import java.util.Map;
    import java.util.concurrent.CompletableFuture;
    import java.util.concurrent.ConcurrentHashMap;
    import java.util.concurrent.ExecutorService;
    import java.util.concurrent.Executors;
    import java.util.concurrent.atomic.AtomicInteger;

    // Core component for "Design a payment processing service".
    // Guarantees: the same idempotency key charges at most once, even under concurrent retries,
    // and a replayed request with a different body is rejected.
    public class IdempotentPaymentProcessor {

        enum Status { SUCCEEDED, DECLINED, FAILED_RETRYABLE }

        record PaymentRequest(String idempotencyKey, String accountId, BigDecimal amount, String currency) {}
        record PaymentResult(String paymentId, Status status, String message) {}

        // Downstream card network / bank. In production this is an HTTP client with its own idempotency key.
        interface PaymentGateway { PaymentResult charge(PaymentRequest r); }

        // What we remember per key: the original request (to detect key reuse) and the shared result future.
        private record Entry(PaymentRequest request, CompletableFuture<PaymentResult> result) {}

        private final Map<String, Entry> byKey = new ConcurrentHashMap<>(); // prod: DB table, unique key, TTL 24h
        private final PaymentGateway gateway;

        IdempotentPaymentProcessor(PaymentGateway gateway) { this.gateway = gateway; }

        PaymentResult process(PaymentRequest r) {
            validate(r); // reject bad input before we reserve the key

            CompletableFuture<PaymentResult> mine = new CompletableFuture<>();
            // putIfAbsent is atomic: exactly one caller wins the key, the rest get the winner's entry.
            Entry existing = byKey.putIfAbsent(r.idempotencyKey(), new Entry(r, mine));

            if (existing != null) {
                // Same key, different body = client bug; never silently return another payment's result.
                if (!existing.request().equals(r))
                    throw new IllegalArgumentException("idempotency key reused with a different request");
                return existing.result().join(); // wait for the in-flight one, or return the stored result
            }

            try {
                PaymentResult result = gateway.charge(r); // the only place money moves
                if (result.status() == Status.FAILED_RETRYABLE) {
                    // Transient failure: release the key so the client's retry can try again.
                    byKey.remove(r.idempotencyKey());
                }
                mine.complete(result);
                return result;
            } catch (RuntimeException e) {
                // Unknown outcome (e.g. timeout): keep it retryable but tell waiters it failed.
                // In production we'd mark it PENDING and reconcile with the gateway before allowing a retry.
                byKey.remove(r.idempotencyKey());
                mine.completeExceptionally(e);
                throw e;
            }
        }

        private static void validate(PaymentRequest r) {
            if (r.idempotencyKey() == null || r.idempotencyKey().isBlank()) throw new IllegalArgumentException("idempotencyKey required");
            if (r.amount() == null || r.amount().signum() <= 0) throw new IllegalArgumentException("amount must be positive");
            if (r.amount().scale() > 2) throw new IllegalArgumentException("at most 2 decimals"); // cents
            if (!"USD".equals(r.currency())) throw new IllegalArgumentException("only USD supported in v1");
        }

        public static void main(String[] args) throws Exception {
            AtomicInteger charges = new AtomicInteger();
            // Slow fake gateway so concurrent duplicates really overlap.
            PaymentGateway slow = req -> {
                charges.incrementAndGet();
                try { Thread.sleep(50); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
                return new PaymentResult("pay_" + req.idempotencyKey(), Status.SUCCEEDED, "ok");
            };
            IdempotentPaymentProcessor p = new IdempotentPaymentProcessor(slow);
            PaymentRequest r = new PaymentRequest("k1", "acct1", new BigDecimal("19.99"), "USD");

            // 1. Ten concurrent retries of the same request: one charge, same result for all.
            ExecutorService pool = Executors.newFixedThreadPool(10);
            var futures = new java.util.ArrayList<java.util.concurrent.Future<PaymentResult>>();
            for (int i = 0; i < 10; i++) futures.add(pool.submit(() -> p.process(r)));
            for (var f : futures) assert f.get().paymentId().equals("pay_k1");
            pool.shutdown();
            assert charges.get() == 1 : "charged " + charges.get() + " times";

            // 2. Key reuse with a different amount is rejected.
            try {
                p.process(new PaymentRequest("k1", "acct1", new BigDecimal("50.00"), "USD"));
                throw new AssertionError("should reject");
            } catch (IllegalArgumentException expected) { }

            // 3. Retryable failure releases the key, so the retry charges again.
            AtomicInteger calls = new AtomicInteger();
            IdempotentPaymentProcessor flaky = new IdempotentPaymentProcessor(req ->
                calls.incrementAndGet() == 1 ? new PaymentResult(null, Status.FAILED_RETRYABLE, "timeout")
                                             : new PaymentResult("pay_ok", Status.SUCCEEDED, "ok"));
            PaymentRequest r2 = new PaymentRequest("k2", "acct1", new BigDecimal("5.00"), "USD");
            assert flaky.process(r2).status() == Status.FAILED_RETRYABLE;
            assert flaky.process(r2).status() == Status.SUCCEEDED;
            assert flaky.process(r2).paymentId().equals("pay_ok") && calls.get() == 2; // third call is a replay
            System.out.println("IdempotentPaymentProcessor OK");
        }
    }

Follow-ups

- *"Two servers get the same key at once?"* Unique constraint on the key in the DB: one insert wins, the other reads the row and waits or returns 409 "in progress".
- *"How long to keep keys?"* 24 hours to 7 days, longer than any client retry window.

### D3. Design a banking transaction and ledger system (money movement)

Points that score

- Double-entry: each transaction writes balanced entries (debits = credits). Journal is append-only; corrections are new reversing entries, never updates.
- Balance = sum of entries; keep a cached balance column updated in the same DB transaction for fast reads.
- Concurrency: row locks or optimistic version per account; lock accounts in a fixed order to avoid deadlock. Hot accounts (a big merchant) can be sharded into sub-accounts.
- Idempotency on transaction ID; audit trail; reconciliation job that checks cached balances against the journal.

&nbsp;

    [Transfer API] --> [Ledger service] --one DB transaction--> journal_entries(tx_id, account, amount) + accounts(balance, version)
                             |--> outbox --> Kafka --> statements, notifications, analytics
    [Nightly reconciliation]: SUM(entries) per account == accounts.balance ?  else alert

Component to code: thread-safe double-entry ledger (tested)

    import java.math.BigDecimal;
    import java.util.ArrayList;
    import java.util.Collections;
    import java.util.HashSet;
    import java.util.List;
    import java.util.Map;
    import java.util.Set;
    import java.util.concurrent.ConcurrentHashMap;
    import java.util.concurrent.locks.ReentrantLock;

    // Core component for "Design a wallet / money movement / QuickBooks ledger".
    // Double-entry: every transfer writes a debit and a matching credit, so money is never created or lost.
    public class Ledger {

        record Entry(String txId, String accountId, BigDecimal amount) {} // negative = debit, positive = credit

        private final Map<String, BigDecimal> balances = new ConcurrentHashMap<>();   // cached balance per account
        private final Map<String, ReentrantLock> locks = new ConcurrentHashMap<>();   // one lock per account
        private final List<Entry> journal = Collections.synchronizedList(new ArrayList<>()); // append-only
        private final Set<String> appliedTx = ConcurrentHashMap.newKeySet();          // idempotency on txId

        void open(String accountId, BigDecimal initial) {
            balances.put(accountId, initial);
            locks.put(accountId, new ReentrantLock());
            if (initial.signum() != 0) journal.add(new Entry("open-" + accountId, accountId, initial));
        }

        // Returns false if this txId was already applied (safe retry), throws on business errors.
        boolean transfer(String txId, String from, String to, BigDecimal amount) {
            if (amount.signum() <= 0) throw new IllegalArgumentException("amount must be positive");
            if (from.equals(to)) throw new IllegalArgumentException("same account");
            if (!balances.containsKey(from) || !balances.containsKey(to)) throw new IllegalArgumentException("unknown account");

            // Lock both accounts in a fixed (sorted) order so two opposite transfers can't deadlock.
            String first = from.compareTo(to) < 0 ? from : to;
            String second = first.equals(from) ? to : from;
            locks.get(first).lock();
            locks.get(second).lock();
            try {
                if (!appliedTx.add(txId)) return false; // duplicate request: already done, do nothing
                BigDecimal fromBal = balances.get(from);
                if (fromBal.compareTo(amount) < 0) {
                    appliedTx.remove(txId); // not applied, so a later retry with funds can succeed
                    throw new IllegalStateException("insufficient funds");
                }
                // Both entries in one critical section = atomic. In SQL: one transaction, two INSERTs + UPDATEs.
                journal.add(new Entry(txId, from, amount.negate()));
                journal.add(new Entry(txId, to, amount));
                balances.put(from, fromBal.subtract(amount));
                balances.put(to, balances.get(to).add(amount));
                return true;
            } finally {
                locks.get(second).unlock(); // release in reverse order
                locks.get(first).unlock();
            }
        }

        BigDecimal balance(String accountId) { return balances.get(accountId); }

        // Audit check: the cached balance must equal the sum of journal entries for the account.
        boolean reconciles(String accountId) {
            BigDecimal sum;
            synchronized (journal) {
                sum = journal.stream().filter(e -> e.accountId().equals(accountId))
                        .map(Entry::amount).reduce(BigDecimal.ZERO, BigDecimal::add);
            }
            return sum.compareTo(balances.get(accountId)) == 0;
        }

        public static void main(String[] args) throws Exception {
            Ledger l = new Ledger();
            l.open("A", new BigDecimal("1000.00"));
            l.open("B", new BigDecimal("1000.00"));

            // Many threads move money both ways at once: no deadlock, total is conserved.
            Thread[] ts = new Thread[8];
            for (int t = 0; t < ts.length; t++) {
                final int id = t;
                ts[t] = new Thread(() -> {
                    for (int i = 0; i < 500; i++) {
                        boolean ab = (i + id) % 2 == 0;
                        l.transfer("t" + id + "-" + i, ab ? "A" : "B", ab ? "B" : "A", new BigDecimal("1.00"));
                    }
                });
                ts[t].start();
            }
            for (Thread t : ts) t.join();
            assert l.balance("A").add(l.balance("B")).compareTo(new BigDecimal("2000.00")) == 0;
            assert l.reconciles("A") && l.reconciles("B");

            // Retry of the same txId is a no-op.
            assert l.transfer("dup", "A", "B", new BigDecimal("10.00"));
            assert !l.transfer("dup", "A", "B", new BigDecimal("10.00"));

            // Overdraft is refused and leaves balances untouched.
            BigDecimal before = l.balance("A");
            try { l.transfer("big", "A", "B", new BigDecimal("999999")); throw new AssertionError(); }
            catch (IllegalStateException expected) { }
            assert l.balance("A").compareTo(before) == 0;
            System.out.println("Ledger OK");
        }
    }

### D4. Design a recurring payment system with flexible schedules (bill pay, subscriptions)

Points that score

- Store the **plan** (frequency, interval, anchor day, end date, business-days rule), not a list of future payments. Materialize only the next occurrence.
- Scheduler: a table of next_run_at with an index; workers claim due rows with `SELECT … FOR UPDATE SKIP LOCKED` and enqueue payment jobs. Each occurrence has an idempotency key (plan ID + date) so a double run can't double-pay.
- Edge cases: the 31st in short months, weekends and bank holidays, time zones (run in the business's zone), plan edits mid-cycle, pause and skip.
- Failures: retry with backoff, notify the business, give up after N attempts and mark the occurrence failed.

&nbsp;

    [Plans API] --> plans(id, rule, next_run_at)          [Scheduler workers] --claim due rows (SKIP LOCKED)--> [Payment jobs queue]
                                                                                                                           |
                                         [Payment processor (D2)] <--------- idempotency key = planId + occurrence date ---'
                                         on success: compute next_run_at from the rule and update the plan

Component to code: next run dates with month-end and business-day rules (tested)

    import java.time.DayOfWeek;
    import java.time.LocalDate;
    import java.time.YearMonth;
    import java.util.ArrayList;
    import java.util.List;
    import java.util.Set;

    // Core component for "Design a recurring payment system with flexible schedules" (vendor bills, subscriptions).
    // Computes the next run dates for weekly / monthly / every-N-days plans, with month-end and business-day rules.
    public class RecurringSchedule {

        enum Frequency { EVERY_N_DAYS, WEEKLY, MONTHLY }

        // anchorDay: for MONTHLY, the preferred day of month (e.g. 31 = "last day" in short months).
        record Plan(Frequency freq, int interval, LocalDate start, int anchorDay, LocalDate endDate, boolean businessDaysOnly) {}

        private final Set<LocalDate> holidays; // bank holidays: payments can't settle on these days

        RecurringSchedule(Set<LocalDate> holidays) { this.holidays = holidays; }

        // The k-th occurrence is computed from the start date, not from the previous run,
        // so a short month (Feb 28) never permanently shifts a plan that wants the 31st.
        LocalDate occurrence(Plan p, int k) {
            return switch (p.freq()) {
                case EVERY_N_DAYS -> p.start().plusDays((long) k * p.interval());
                case WEEKLY -> p.start().plusWeeks((long) k * p.interval());
                case MONTHLY -> {
                    YearMonth ym = YearMonth.from(p.start()).plusMonths((long) k * p.interval());
                    yield ym.atDay(Math.min(p.anchorDay(), ym.lengthOfMonth())); // clamp 31 -> 30/28/29
                }
            };
        }

        // Next `count` run dates on or after `from`.
        List<LocalDate> nextRuns(Plan p, LocalDate from, int count) {
            List<LocalDate> out = new ArrayList<>();
            for (int k = 0; out.size() < count && k < 10_000; k++) { // k bound guards against a bad plan
                LocalDate d = occurrence(p, k);
                if (p.endDate() != null && d.isAfter(p.endDate())) break;
                if (p.businessDaysOnly()) d = nextBusinessDay(d);    // roll forward past weekends/holidays
                if (!d.isBefore(from)) out.add(d);
            }
            return out;
        }

        private LocalDate nextBusinessDay(LocalDate d) {
            while (d.getDayOfWeek() == DayOfWeek.SATURDAY || d.getDayOfWeek() == DayOfWeek.SUNDAY || holidays.contains(d))
                d = d.plusDays(1);
            return d;
        }

        public static void main(String[] args) {
            RecurringSchedule s = new RecurringSchedule(Set.of(LocalDate.of(2027, 1, 1)));
            // Monthly on the 31st: clamps to month end, then returns to the 31st.
            Plan m = new Plan(Frequency.MONTHLY, 1, LocalDate.of(2027, 1, 31), 31, null, false);
            assert s.nextRuns(m, LocalDate.of(2027, 1, 1), 3)
                    .equals(List.of(LocalDate.of(2027, 1, 31), LocalDate.of(2027, 2, 28), LocalDate.of(2027, 3, 31)));
            // Business days: Jan 1 2027 is a holiday (Friday) -> rolls to Monday Jan 4.
            Plan w = new Plan(Frequency.WEEKLY, 2, LocalDate.of(2027, 1, 1), 0, LocalDate.of(2027, 1, 20), true);
            assert s.nextRuns(w, LocalDate.of(2026, 12, 1), 5)
                    .equals(List.of(LocalDate.of(2027, 1, 4), LocalDate.of(2027, 1, 15))); // end date stops the third
            // Every 10 days, starting from a later "from" date.
            Plan n = new Plan(Frequency.EVERY_N_DAYS, 10, LocalDate.of(2027, 3, 1), 0, null, false);
            assert s.nextRuns(n, LocalDate.of(2027, 3, 15), 2).equals(List.of(LocalDate.of(2027, 3, 21), LocalDate.of(2027, 3, 31)));
            System.out.println("RecurringSchedule OK");
        }
    }

### D5. Design a rate limiter (including VIP tiers)

Clarify

- Limit by user, API key, tenant or IP? Per endpoint? Hard or soft limits? Distributed across many gateway nodes?

Points that score

- Algorithms: **token bucket** (allows bursts, cheap: two numbers per key), **sliding window log** (exact, more memory), sliding window counter (approximate, cheap), fixed window (simple, but double bursts at the edge).
- Distributed: counters in Redis with an atomic Lua script, keyed by client; local in-memory pre-check to reduce Redis calls. If Redis is down, fail open for reads and fail closed for expensive writes (say which you'd choose and why).
- Tiers: a config service maps client to tier to limits; VIP gets higher limits, not unlimited.
- Return HTTP 429 with `Retry-After` and rate-limit headers; clients back off with jitter.

&nbsp;

    [Client] --> [Gateway node: local check] --> [Redis: bucket per key, Lua atomic] --> allow / 429
                          ^                                   ^
                   [Tier config service] ----- limits by tier and endpoint

Component to code: sliding window log with VIP tiers (tested)

    import java.util.ArrayDeque;
    import java.util.Deque;
    import java.util.Map;
    import java.util.concurrent.ConcurrentHashMap;
    import java.util.function.LongSupplier;

    // Reported shape: rateLimit(key, intervalSeconds, maxLimit) -> boolean, plus a "VIP-aware" variant.
    // Sliding-window log: exact, simple to explain; memory is O(maxLimit) per key.
    public class SlidingWindowRateLimiter {

        private final Map<String, Deque<Long>> logs = new ConcurrentHashMap<>(); // key -> timestamps of allowed calls
        private final LongSupplier clockMillis;

        SlidingWindowRateLimiter(LongSupplier clockMillis) { this.clockMillis = clockMillis; }

        boolean rateLimit(String key, int intervalSeconds, int maxLimit) {
            long now = clockMillis.getAsLong();
            long windowStart = now - intervalSeconds * 1000L;
            Deque<Long> log = logs.computeIfAbsent(key, k -> new ArrayDeque<>());
            synchronized (log) { // per-key lock: different keys never block each other
                while (!log.isEmpty() && log.peekFirst() <= windowStart) log.pollFirst(); // drop calls outside the window
                if (log.size() < maxLimit) {
                    log.addLast(now); // record only allowed calls, so rejected spam doesn't extend the block
                    return true;
                }
                return false;
            }
        }

        // VIP-aware: tiers get different limits; unknown tiers fall back to the most restrictive.
        enum Tier { FREE, PAID, VIP }
        private static final Map<Tier, Integer> LIMIT_PER_MINUTE = Map.of(Tier.FREE, 10, Tier.PAID, 100, Tier.VIP, 1000);

        boolean allow(String userId, Tier tier) {
            int limit = LIMIT_PER_MINUTE.getOrDefault(tier == null ? Tier.FREE : tier, 10);
            return rateLimit(userId, 60, limit);
        }

        public static void main(String[] args) {
            long[] now = {0};
            SlidingWindowRateLimiter rl = new SlidingWindowRateLimiter(() -> now[0]);
            assert rl.rateLimit("k", 1, 2) && rl.rateLimit("k", 1, 2);
            assert !rl.rateLimit("k", 1, 2);            // third call in the same second
            now[0] = 999;  assert !rl.rateLimit("k", 1, 2);
            now[0] = 1000; assert rl.rateLimit("k", 1, 2); // first call slid out of the window

            for (int i = 0; i < 10; i++) assert rl.allow("free-user", Tier.FREE);
            assert !rl.allow("free-user", Tier.FREE);
            for (int i = 0; i < 11; i++) assert rl.allow("vip-user", Tier.VIP);
            System.out.println("SlidingWindowRateLimiter OK");
        }
    }

Alternative: token bucket (tested)

    import java.util.Map;
    import java.util.concurrent.ConcurrentHashMap;
    import java.util.function.LongSupplier;

    // Core component for "Design a rate limiter / API gateway".
    // Token bucket per client: allows bursts up to capacity, then a steady refill rate.
    public class TokenBucketRateLimiter {

        private final long capacity;          // max burst
        private final double refillPerNano;   // tokens added per nanosecond
        private final LongSupplier clock;     // injected so tests don't sleep
        private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();

        private final class Bucket {
            double tokens = capacity; // a new client starts full
            long lastRefill = clock.getAsLong();

            // synchronized per bucket: clients don't contend with each other, only with themselves.
            synchronized boolean tryConsume(int cost) {
                long now = clock.getAsLong();
                // Lazy refill: compute tokens earned since last call; no background thread needed.
                tokens = Math.min(capacity, tokens + (now - lastRefill) * refillPerNano);
                lastRefill = now;
                if (tokens >= cost) {
                    tokens -= cost;
                    return true;
                }
                return false; // caller returns HTTP 429 with Retry-After
            }
        }

        TokenBucketRateLimiter(long capacity, double tokensPerSecond, LongSupplier nanoClock) {
            if (capacity <= 0 || tokensPerSecond <= 0) throw new IllegalArgumentException("must be positive");
            this.capacity = capacity;
            this.refillPerNano = tokensPerSecond / 1_000_000_000.0;
            this.clock = nanoClock;
        }

        boolean allow(String clientId) { return allow(clientId, 1); }

        // cost > 1 lets expensive calls (e.g. an LLM request) use more of the budget.
        boolean allow(String clientId, int cost) {
            return buckets.computeIfAbsent(clientId, id -> new Bucket()).tryConsume(cost);
        }

        public static void main(String[] args) {
            long[] now = {0};
            TokenBucketRateLimiter rl = new TokenBucketRateLimiter(5, 2.0, () -> now[0]); // burst 5, 2 per second

            for (int i = 0; i < 5; i++) assert rl.allow("tenantA"); // burst allowed
            assert !rl.allow("tenantA");                              // 6th is limited
            assert rl.allow("tenantB");                               // other tenants unaffected

            now[0] += 500_000_000L;                                   // half a second = 1 token
            assert rl.allow("tenantA");
            assert !rl.allow("tenantA");

            now[0] += 60_000_000_000L;                                // a minute later: capped at capacity, not 120
            int allowed = 0;
            while (rl.allow("tenantA")) allowed++;
            assert allowed == 5 : allowed;

            now[0] += 10_000_000_000L;
            assert !rl.allow("tenantA", 6);                           // cost above capacity never fits
            assert rl.allow("tenantA", 3);
            System.out.println("TokenBucketRateLimiter OK");
        }
    }

### D6. Design a notification system for overdue invoices (QuickBooks)

Points that score

- Event-driven: invoice created or updated events set up a reminder plan; payment events cancel it.
- Durable scheduler (DB table with next_run_at, or a delay queue); workers send through a notification service with channels (email, SMS, in-app), templates, preferences and quiet hours.
- Exactly-once is impossible end to end, so make it idempotent: key = invoice + reminder type. Retries with backoff, dead-letter queue, alerting.
- Respect unsubscribes and the business owner's settings; track delivery, opens and paid-after-reminder.
- AI add-on: draft the message tone with an LLM, but the amount and due date come from the ledger, never from the model (see the invoice-agent design below).

&nbsp;

    [Invoice events] --> [Reminder planner] --> reminders(invoice, kind, run_at, attempt)
    [Payment events] --> mark paid ---------------------^
    [Scheduler workers] --due rows--> [Notification service: templates, prefs, channels] --> email / SMS / in-app
                        failures --> backoff --> DLQ + alert

Component to code: reminder scheduler with cancellation, backoff and dead letters (tested)

    import java.time.Duration;
    import java.time.Instant;
    import java.util.ArrayList;
    import java.util.HashMap;
    import java.util.List;
    import java.util.Map;
    import java.util.PriorityQueue;
    import java.util.function.Predicate;

    // Core component for "Design an invoice reminder / notification scheduler" (QuickBooks).
    // Schedules reminders relative to the due date, cancels them when paid, retries failures with backoff.
    public class ReminderScheduler {

        record Job(String invoiceId, String kind, Instant runAt, int attempt) {}

        private static final int MAX_ATTEMPTS = 3;
        private static final Duration BASE_BACKOFF = Duration.ofMinutes(5);

        // Min-heap by runAt: the next job to run is always at the top. O(log n) add and poll.
        private final PriorityQueue<Job> queue = new PriorityQueue<>((a, b) -> a.runAt().compareTo(b.runAt()));
        private final Map<String, Boolean> paid = new HashMap<>();   // invoiceId -> paid
        private final List<Job> deadLetters = new ArrayList<>();     // gave up: needs a human or an alert

        // Reminder plan: 3 days before due, on the due date, and 7 days after.
        synchronized void scheduleFor(String invoiceId, Instant due) {
            paid.put(invoiceId, false);
            queue.add(new Job(invoiceId, "BEFORE_DUE", due.minus(Duration.ofDays(3)), 1));
            queue.add(new Job(invoiceId, "ON_DUE", due, 1));
            queue.add(new Job(invoiceId, "OVERDUE", due.plus(Duration.ofDays(7)), 1));
        }

        // Payment webhook calls this; we don't delete from the heap (O(n)), we skip lazily when the job runs.
        synchronized void markPaid(String invoiceId) { paid.put(invoiceId, true); }

        // Called by a worker every few seconds. sender returns true on success.
        // Returns the jobs it sent, for logging and tests.
        synchronized List<Job> runDue(Instant now, Predicate<Job> sender) {
            List<Job> sent = new ArrayList<>();
            while (!queue.isEmpty() && !queue.peek().runAt().isAfter(now)) {
                Job job = queue.poll();
                if (paid.getOrDefault(job.invoiceId(), true)) continue; // paid or unknown: drop silently
                if (sender.test(job)) {
                    sent.add(job);
                } else if (job.attempt() < MAX_ATTEMPTS) {
                    // Exponential backoff: 5, 10, 20 minutes. Re-queue with the next attempt number.
                    Duration wait = BASE_BACKOFF.multipliedBy(1L << (job.attempt() - 1));
                    queue.add(new Job(job.invoiceId(), job.kind(), now.plus(wait), job.attempt() + 1));
                } else {
                    deadLetters.add(job); // stop retrying; surface it
                }
            }
            return sent;
        }

        synchronized List<Job> deadLetters() { return List.copyOf(deadLetters); }

        public static void main(String[] args) {
            ReminderScheduler s = new ReminderScheduler();
            Instant due = Instant.parse("2026-12-10T17:00:00Z");
            s.scheduleFor("INV-1", due);
            s.scheduleFor("INV-2", due);

            // Three days before due: both get the first reminder.
            assert s.runDue(due.minus(Duration.ofDays(3)), j -> true).size() == 2;

            // INV-2 gets paid, so on the due date only INV-1 is reminded.
            s.markPaid("INV-2");
            List<Job> onDue = s.runDue(due, j -> true);
            assert onDue.size() == 1 && onDue.get(0).invoiceId().equals("INV-1");

            // Overdue send fails 3 times: retried with backoff, then dead-lettered.
            Instant t = due.plus(Duration.ofDays(7));
            assert s.runDue(t, j -> false).isEmpty();
            assert s.runDue(t.plus(Duration.ofMinutes(5)), j -> false).isEmpty();  // attempt 2
            assert s.runDue(t.plus(Duration.ofMinutes(15)), j -> false).isEmpty(); // attempt 3 (5 + 10)
            assert s.deadLetters().size() == 1 && s.deadLetters().get(0).attempt() == 3;
            System.out.println("ReminderScheduler OK");
        }
    }

### D7. Add a caching layer to a Spring API (reported, Staff, March 2026)

Points that score

- What to cache: read-heavy, rarely changing data (tax rules, user profile, product catalog). Never cache across tenants without the tenant in the key.
- Pattern: cache-aside. In Spring, `@Cacheable` with Caffeine locally and Redis shared; `@CacheEvict` on writes.
- Invalidation: TTL plus evict-on-write; for multiple nodes, publish invalidation events. Accept a short staleness window and state it.
- Problems: stampede on a hot key (request coalescing, early refresh with jitter), memory bounds (LRU or size-based), cache penetration (cache "not found" briefly).
- Measure hit rate, latency and evictions.

Component to code: LRU cache with TTL, O(1) (tested)

    import java.util.HashMap;
    import java.util.Map;
    import java.util.function.LongSupplier;

    // Core component for "Design a caching layer" (e.g. in front of a tax-rules or user-profile service).
    // O(1) get and put: HashMap for lookup + doubly linked list for recency. Entries also expire after a TTL.
    public class LruTtlCache<K, V> {

        private final class Node {
            K key; V value; long expiresAt;
            Node prev, next;
            Node(K k, V v, long exp) { key = k; value = v; expiresAt = exp; }
        }

        private final int capacity;
        private final long ttlMillis;
        private final LongSupplier clock;                 // injected for testing
        private final Map<K, Node> map = new HashMap<>();
        private final Node head = new Node(null, null, 0); // sentinel: most recent is head.next
        private final Node tail = new Node(null, null, 0); // sentinel: least recent is tail.prev

        LruTtlCache(int capacity, long ttlMillis, LongSupplier clock) {
            if (capacity <= 0) throw new IllegalArgumentException("capacity must be positive");
            this.capacity = capacity; this.ttlMillis = ttlMillis; this.clock = clock;
            head.next = tail; tail.prev = head; // empty list
        }

        synchronized V get(K key) {
            Node n = map.get(key);
            if (n == null) return null;                    // miss
            if (clock.getAsLong() >= n.expiresAt) {        // expired: treat as a miss and clean up
                unlink(n); map.remove(key);
                return null;
            }
            unlink(n); addFront(n);                        // hit: mark most recently used
            return n.value;
        }

        synchronized void put(K key, V value) {
            long exp = clock.getAsLong() + ttlMillis;
            Node n = map.get(key);
            if (n != null) {                               // update in place, refresh TTL and recency
                n.value = value; n.expiresAt = exp;
                unlink(n); addFront(n);
                return;
            }
            if (map.size() == capacity) {                  // full: evict least recently used
                Node lru = tail.prev;
                unlink(lru); map.remove(lru.key);
            }
            n = new Node(key, value, exp);
            map.put(key, n); addFront(n);
        }

        synchronized int size() { return map.size(); }

        private void unlink(Node n) { n.prev.next = n.next; n.next.prev = n.prev; }
        private void addFront(Node n) { n.next = head.next; n.prev = head; head.next.prev = n; head.next = n; }

        public static void main(String[] args) {
            long[] now = {0};
            LruTtlCache<String, Integer> c = new LruTtlCache<>(2, 1000, () -> now[0]);
            c.put("a", 1); c.put("b", 2);
            assert c.get("a") == 1;          // a is now most recent
            c.put("c", 3);                   // evicts b (least recent)
            assert c.get("b") == null && c.get("c") == 3;
            now[0] = 999;  assert c.get("a") == 1;   // still fresh
            now[0] = 1000; assert c.get("a") == null; // expired exactly at TTL
            c.put("c", 30);                  // update refreshes value and TTL
            now[0] = 1500; assert c.get("c") == 30;
            assert c.size() == 1;
            System.out.println("LruTtlCache OK");
        }
    }

### D8. Design a tax calculation engine (filing statuses, many rules)

Points that score

- Rules are **data, versioned by tax year and jurisdiction**, not code: brackets, deductions, credits. A rules repository with review and effective dates.
- Calculation is a deterministic, pure function of the return and the rule version, so it's testable, cacheable and explainable. Store the rule version with each result for audit.
- Dependency graph between lines (like a spreadsheet): recompute only what changed when a user edits a field.
- Huge regression suites: known returns with expected results, run on every rules change.
- Money: BigDecimal, round once at defined points, as the tax form specifies.

&nbsp;

    [TurboTax UI] --> [Return service] --> [Calc engine: pure function(return, rules@version)] --> result + explanation
                                                  ^
                               [Rules repo: year x jurisdiction x filing status, versioned, reviewed]

Component to code: progressive brackets (tested)

    import java.math.BigDecimal;
    import java.math.RoundingMode;
    import java.util.List;

    // Core component for "Design a tax calculation service" (TurboTax-style).
    // Progressive brackets: each rate applies only to the slice of income inside its bracket.
    public class TaxCalculator {

        // upTo == null means "no upper limit" (top bracket).
        record Bracket(BigDecimal upTo, BigDecimal rate) {}
        record Result(BigDecimal tax, BigDecimal effectiveRate, BigDecimal marginalRate) {}

        // Illustrative brackets only, not a real tax year. In production these are versioned data per year and status.
        static final List<Bracket> SINGLE = List.of(
            new Bracket(new BigDecimal("11000"), new BigDecimal("0.10")),
            new Bracket(new BigDecimal("44725"), new BigDecimal("0.12")),
            new Bracket(new BigDecimal("95375"), new BigDecimal("0.22")),
            new Bracket(null, new BigDecimal("0.24")));

        static Result compute(BigDecimal taxableIncome, List<Bracket> brackets) {
            if (taxableIncome.signum() < 0) throw new IllegalArgumentException("income cannot be negative");
            BigDecimal tax = BigDecimal.ZERO;
            BigDecimal lower = BigDecimal.ZERO;            // bottom of the current bracket
            BigDecimal marginal = brackets.get(0).rate();
            for (Bracket b : brackets) {
                if (taxableIncome.compareTo(lower) <= 0) break;         // no income left in higher brackets
                BigDecimal top = b.upTo() == null ? taxableIncome : b.upTo().min(taxableIncome);
                BigDecimal slice = top.subtract(lower);                 // income taxed at this rate
                tax = tax.add(slice.multiply(b.rate()));
                marginal = b.rate();                                    // last bracket touched
                if (b.upTo() == null) break;
                lower = b.upTo();
            }
            tax = tax.setScale(2, RoundingMode.HALF_UP);                // round once, at the end, to cents
            BigDecimal effective = taxableIncome.signum() == 0 ? BigDecimal.ZERO
                    : tax.divide(taxableIncome, 4, RoundingMode.HALF_UP);
            return new Result(tax, effective, marginal);
        }

        public static void main(String[] args) {
            // 11000*0.10 + (44725-11000)*0.12 + (50000-44725)*0.22 = 1100 + 4047 + 1160.50 = 6307.50
            Result r = compute(new BigDecimal("50000"), SINGLE);
            assert r.tax().compareTo(new BigDecimal("6307.50")) == 0 : r;
            assert r.marginalRate().compareTo(new BigDecimal("0.22")) == 0;
            assert compute(BigDecimal.ZERO, SINGLE).tax().signum() == 0;
            assert compute(new BigDecimal("11000"), SINGLE).tax().compareTo(new BigDecimal("1100.00")) == 0; // boundary
            // Top bracket: 1100 + 4047 + (95375-44725)*0.22 + (200000-95375)*0.24 = 1100+4047+11143+25110 = 41400
            assert compute(new BigDecimal("200000"), SINGLE).tax().compareTo(new BigDecimal("41400.00")) == 0;
            System.out.println("TaxCalculator OK " + r);
        }
    }

### D9. Design a key generation service (unique base-62 keys)

Points that score

- Options: random with collision check (simple, needs a lookup), hash of input (collisions), **counter ranges** (no collisions, no lookup), Snowflake IDs (time + node + sequence, sortable, longer).
- Pick ranges: a central allocator hands each node a block of 1,000 numbers with one DB update; nodes issue keys locally. A node crash wastes at most one block, which is fine.
- Scramble with a bijection so keys aren't sequential and guessable; 7 base-62 characters ≈ 3.5 trillion keys.

Component to code: block allocator plus base-62 encoder, thread-safe (tested)

    import java.util.Set;
    import java.util.concurrent.ConcurrentHashMap;
    import java.util.concurrent.ExecutorService;
    import java.util.concurrent.Executors;
    import java.util.concurrent.TimeUnit;
    import java.util.concurrent.atomic.AtomicLong;
    import java.util.function.LongUnaryOperator;

    // Reported: "Implement a thread-safe key generation service that dispenses unique base-62 keys".
    // Design: a central counter hands out ranges (blocks); each node then issues keys locally with no coordination.
    public class Base62KeyGenerator {

        private static final char[] ALPHABET =
            "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ".toCharArray();

        // Stand-in for the shared range allocator (a DB row updated with "UPDATE ... SET next = next + :size RETURNING").
        static final class RangeAllocator {
            private final AtomicLong next = new AtomicLong(0);
            long allocate(long size) { return next.getAndAdd(size); } // returns the start of a fresh block
        }

        private final RangeAllocator allocator;
        private final long blockSize;
        private final int keyLength;
        private final LongUnaryOperator scramble; // makes keys non-sequential so they can't be guessed
        private long current, end;                // the block this node owns: [current, end)

        Base62KeyGenerator(RangeAllocator allocator, long blockSize, int keyLength) {
            this.allocator = allocator;
            this.blockSize = blockSize;
            this.keyLength = keyLength;
            long space = 1;
            for (int i = 0; i < keyLength; i++) space *= 62; // 62^7 is about 3.5 trillion keys
            // Multiply by a constant coprime to the key space: a bijection, so uniqueness is preserved.
            long multiplier = 1_580_030_173L % space;
            while (gcd(multiplier, space) != 1) multiplier++;
            final long m = multiplier, size = space;
            this.scramble = x -> mulMod(x, m, size);
        }

        synchronized String nextKey() {
            if (current == end) {               // block used up: fetch a new one (one round trip per blockSize keys)
                current = allocator.allocate(blockSize);
                end = current + blockSize;
            }
            return encode(scramble.applyAsLong(current++));
        }

        String encode(long n) {
            char[] out = new char[keyLength];
            for (int i = keyLength - 1; i >= 0; i--) { // fixed width: pad with '0'
                out[i] = ALPHABET[(int) (n % 62)];
                n /= 62;
            }
            if (n != 0) throw new IllegalStateException("key space exhausted");
            return new String(out);
        }

        private static long gcd(long a, long b) { return b == 0 ? a : gcd(b, a % b); }

        // (a * b) mod m without overflow, via double-and-add.
        private static long mulMod(long a, long b, long m) {
            long result = 0; a %= m;
            while (b > 0) {
                if ((b & 1) == 1) result = (result + a) % m;
                a = (a * 2) % m;
                b >>= 1;
            }
            return result;
        }

        public static void main(String[] args) throws Exception {
            RangeAllocator shared = new RangeAllocator();
            // Three "nodes" share one allocator; 8 threads each pull keys concurrently.
            Base62KeyGenerator[] nodes = { new Base62KeyGenerator(shared, 100, 7),
                                           new Base62KeyGenerator(shared, 100, 7),
                                           new Base62KeyGenerator(shared, 100, 7) };
            Set<String> seen = ConcurrentHashMap.newKeySet();
            ExecutorService pool = Executors.newFixedThreadPool(8);
            for (int t = 0; t < 8; t++) {
                final int id = t;
                pool.submit(() -> { for (int i = 0; i < 5000; i++) seen.add(nodes[id % 3].nextKey()); });
            }
            pool.shutdown();
            pool.awaitTermination(30, TimeUnit.SECONDS);
            assert seen.size() == 40_000 : "duplicates found: " + seen.size(); // every key unique
            assert seen.stream().allMatch(k -> k.length() == 7);
            Base62KeyGenerator g = new Base62KeyGenerator(new RangeAllocator(), 10, 2);
            assert g.encode(61).equals("0Z") && g.encode(62).equals("10");
            System.out.println("Base62KeyGenerator OK");
        }
    }

### D10. Build an AI-based service (AI integration in the design)

Reported in several Staff and Principal loops, and in the AI round. Reuse [the invoice-agent design](#design) and say this structure:

- An **AI request router**: the LLM classifies the user's request into one of a fixed set of intents or tools (refund status, invoice, payment) with typed arguments, at temperature 0, with structured output.
- Code validates the arguments, checks permissions with the user's identity, then calls the microservice. The **response payload** is validated against its schema before the LLM turns it into words.
- Guardrails: allow-list of tools, approval for money-moving actions, prompt-injection defense, PII masking, audit log.
- Evaluation: a labeled set of requests for routing accuracy, LLM judge for answer quality, production trace sampling, quality gates in CI.
- Code to offer: the JSON validation and retry component in the [AI round](#ai) section, or the policy layer in the invoice-agent design. Both are tested.

## Which round is it? What to read

| If the invite says…                  | It's probably                                                                              | Read these sections                                                                                 |
|--------------------------------------|--------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Hiring manager, 30–45 min            | Behavioral plus your projects plus "why Intuit"; can turn technical                        | Quick read, Opening, Values, Hiring manager, Questions to ask                                       |
| Craft demo / case study, 90 min      | Present the pre-shared problem, then extend it live with tests                             | Craft demo, then AI round (the AI panel is often attached)                                          |
| Assessor / AI panel, 60 min          | AI judgment: RAG, prompts, evaluation, validating AI code, ML debugging                    | AI round, System design                                                                             |
| Technical / system design, 60 min    | Design and scale a service, often with an AI feature; may include LLD or a coding question | System design, Coding refresh                                                                       |
| Technical screen / coding, 60–90 min | 1–2 LeetCode easy/medium on Glider or CoderPad                                             | Coding refresh, plus the full [Intuit Coding Interview Prep](Intuit%20Coding%20Interview%20Prep.md) |
| Team member, 45 min                  | Collaboration, code review, how you work day to day                                        | Values, Story map                                                                                   |

Reported Staff/Staff+ final loop (Sept 2025): case study or demo on a pre-shared problem (1.5 h, "hard"), assessor round with an AI panel (1 h), team member (45 min), hiring manager (30 min). The candidate warned of heavy grilling on the case study and attempts to downlevel. \[S3\]

## Intuit in two minutes

- **Mission:** "Powering prosperity around the world." Products: **TurboTax, Credit Karma, QuickBooks, Mailchimp**, plus Intuit Enterprise Suite for mid-market. About **100 million customers**. \[S2\]
- **Strategy:** an AI-driven expert platform delivering "done-for-you" experiences: AI agents do the work, and human experts (tax pros, bookkeepers) step in where judgment is needed. \[S1, S2\]
- **GenOS** is Intuit's internal platform for building these agents: custom-trained **Financial LLMs**, **GenUX** with expert-in-the-loop routing, orchestration and handoff, an **Agent Starter Kit**, and a **GenOS Evaluation Service** for monitoring and measuring agents. Intuit claims 5% better accuracy and 50% lower latency than general-purpose LLMs on some accounting workflows. \[S2\]
- **Agents in market:** a "virtual team of AI agents" in QuickBooks Online (accounting, payments, finance, customer and project management work), a Payroll Agent, and agentic experiences in Intuit Enterprise Suite. \[S2; agent list partly from memory, see Details filled in\]
- **Business:** fiscal 2026 (ended July) revenue of about **\$21 billion**, up roughly 14%, with the QuickBooks-led business segment growing fastest. \[S1, third-party summary: say "about 21 billion" only\]
- **Values:** Integrity Without Compromise, Courage, Customer Obsession, Stronger Together, We Care and Give Back. \[S5\] **Design for Delight (D4D)** is Intuit's long-standing customer-driven innovation method: deep customer empathy, go broad then narrow, rapid experiments with customers.
- **Likely team (assumed):** a posting for **Staff Software Engineer, AI** on the **Fintech Money** team (money movement across QuickBooks, Mailchimp and TurboTax: invoicing, payments, cash flow; full stack plus AI layers; LLMs, RAG, prompt design, evaluation and monitoring). \[S4\] If your role is different, keep the AI-agent framing and swap the domain.

## Story map

| Story                                                                  | Intuit value / question it answers                                        |
|------------------------------------------------------------------------|---------------------------------------------------------------------------|
| Evaluation platform: Kubernetes and Spark to a Python SDK              | Courage, changing your mind, ambiguity, biggest impact, platform adoption |
| Lost feedback writes after the Langfuse to LangSmith switch            | Integrity Without Compromise, failure, owning a mistake                   |
| Trip-planning agents (model-centered tool selection, memory, handoffs) | Most complex project, AI depth, system design                             |
| Gateway fairness pushback                                              | Courage, disagreeing with a senior leader using data                      |
| Tracing schema conflict and contract test                              | Stronger Together, influence without authority                            |
| Payload projection (two-thirds fewer tokens)                           | Cost and latency trade-offs, customer impact                              |
| Conversation debugger (70% faster detection and resolution)            | Customer Obsession through operations, developer experience               |
| Mentee who took over SDK releases                                      | We Care and Give Back, growing others                                     |
| Micro-frontend platform for 50+ teams                                  | Staff scope, paved roads, full-stack                                      |

Numbers come from your resume and earlier prep. Resume revenue figures (\$50M, \$15M) are hard to defend in detail; say "measurable revenue lift" if pressed for methodology. See Details filled in.

## Opening and motivation

### 01. Tell me about yourself

Read aloud

Most recently, I was a **Principal Software Engineer at Expedia**, where I led architecture and development across our **agentic AI and engineering platforms**.

My role spanned setting **technical strategy**, designing **scalable distributed systems**, staying **hands-on in the code**, and driving **alignment across multiple engineering and product teams**.

One of my major initiatives was building a **suite of AI agents across Expedia, Hotels.com and Vrbo**, covering trip planning, search and customer service. Together, those agents contributed **over 50 million dollars in top-line impact** and **15 million dollars in cost savings**.

Beyond customer-facing products, a big part of my role was building **reusable foundations**. For example, I led the **AI evaluation platform** that's now used by **more than 10 engineering teams** to test and ship agents with confidence.

What I enjoy most is spotting problems that several teams are solving on their own, and turning them into **platform capabilities** that speed everyone up while making systems more reliable and consistent.

What draws me to Intuit is that you're doing the same thing for people's money: done-for-you agents in QuickBooks and TurboTax, with experts in the loop. That's where I want to spend the next part of my career.

### 02. Why Intuit?

Read aloud

Three reasons. First, **the problem**. Intuit is turning tools people use into agents that do the work for them: reconcile the books, chase the invoice, run payroll, file the taxes. That's the hardest and most valuable version of agentic AI, because the agent touches money and the answer has to be right. It's exactly the problem I've been working on, and I want to do it where the stakes are highest.

Second, **the approach**. I like that Intuit doesn't pretend AI does everything. AI plus human experts is the right design. In my own agents, the handoff to a human and the evaluation layer were what made it safe to launch, and GenOS, with its evaluation service and expert-in-the-loop routing, is clearly built on the same belief.

Third, **the customers**. A hundred million consumers and small businesses, many of them for whom a missed payment or a tax mistake is a real problem. Design for Delight, starting from the customer's pain, is how I like to build. I'd love my work to show up in a small business owner getting paid faster.

### 03. Why a Staff role, and why leave Expedia now?

Read aloud

I'm at my best close to the code and responsible for the direction of a system. A Staff role lets me do both: own the architecture of something like an agent platform or a money-movement flow, write the hard parts myself, and raise the bar for the teams around it with design reviews and standards.

On timing: I've built the agent and evaluation foundations at Expedia and they're in good hands. Travel is a great domain for agents, but finance is where getting it right matters most and where Intuit is clearly investing. It's a natural next step, not an escape.

### 04. What do you know about our AI work?

Read aloud

The core is GenOS, your platform for building agents: your own financial LLMs, which you've said beat general models on accuracy and latency for some accounting workflows, GenUX with routing and handoff to human experts, the agent starter kit, and an evaluation service. On top of it there's the team of AI agents in QuickBooks Online covering accounting, payments, customer and project work, plus a payroll agent and agentic features in Intuit Enterprise Suite. What I find interesting is that you've built evaluation into the platform rather than leaving each team to invent it. That's the exact lesson I learned at Expedia.

## Intuit values and behavioral

Intuit's behavioral rounds map to its values. Keep each answer to about ninety seconds: situation in one breath, then what *you* did, then the result and what you learned.

### 05. Customer Obsession: tell me about a time you deeply understood a customer problem

Conversation debugger

Read aloud

Our customers for the conversation platform were the developers building virtual agents, and through them the travelers. When a conversation went wrong in production, a developer would spend hours stitching together logs from five services to work out what the bot had seen and why it answered the way it did. Meanwhile the traveler had already given up.

I sat with three teams during real incidents and watched how they debugged. The pattern was always the same: they needed one timeline of the conversation, with each turn showing the input, the intent and tool decisions, and the downstream calls. So I designed the conversation debugger around exactly that view, built on the trace IDs we already propagated, so teams didn't have to change their code.

Mean time to detect and resolve issues dropped by about seventy percent, and it became the first tool on-call engineers opened. What I learned is that the requirement wasn't "better logs". It was "show me what the bot saw". You only find that by watching customers work.

### 06. Courage: tell me about a time you challenged the direction or changed your own mind

Evaluation platform

Read aloud

When I started the evaluation platform, my first design was a central service: Kubernetes jobs and Spark to run evaluations at scale, with a UI on top. It was technically solid and I'd already pitched it.

About six weeks in, I looked at how agent teams actually worked. They iterated on prompts many times a day in notebooks and in CI. A central service meant a ticket, a queue and a context switch. Adoption in the pilot was poor. So I went back to my director and said I wanted to change my own design: ship evaluation as a Python SDK that runs where engineers already work, with the central service only for large batch runs and dashboards.

That took some courage because it meant admitting the first plan was wrong. But adoption went from two pilot teams to more than ten agent teams, and evaluations started running on every pull request. The lesson: be loyal to the outcome, not to your first design.

### 07. Integrity Without Compromise: tell me about a mistake you owned

Lost feedback writes

Read aloud

We migrated our tracing and feedback store from Langfuse to LangSmith. After the switch, a small share of user feedback writes, the thumbs up and down that fed our evaluation datasets, were silently dropped because of a batching and retry difference in the new client. Nobody had noticed; the dashboards still looked healthy.

I found it when an evaluation dataset came out smaller than expected. It was my team's migration, so I raised it the same day with the teams using the data, rather than quietly patching it. We said exactly which date range was affected, re-built the affected datasets from the raw event logs, and added a reconciliation check that compares the events we send with what the store confirms.

No decisions had shipped on the bad data, and the reconciliation check has since caught one more problem early. In a finance setting this matters even more: when data is wrong, you say so first and fix it second.

### 08. Stronger Together: influence without authority

Tracing schema conflict

Read aloud

Two teams, the agent runtime team and the observability team, were each defining their own trace schema for agent calls. The result was that evaluation couldn't join traces across agents, and both teams thought the other should change.

I didn't own either team. I wrote a one-page proposal for a shared schema with just the fields both actually needed, showed a concrete example of a broken evaluation caused by the mismatch, and offered to write the contract test myself. That made it a small, safe change for both sides instead of a turf argument.

Both teams adopted it within a sprint, and the contract test runs in both pipelines, so the schema can't drift again. My lesson: make the right thing the easy thing, and do the unglamorous part yourself.

### 09. We Care and Give Back: how you grow others

Mentee and SDK releases

Read aloud

When the evaluation SDK took off, I was the bottleneck for releases. One engineer on the team, two years out of school, was interested in owning it. Instead of handing over a checklist, I paired with her on two releases, then she ran the third with me shadowing, then she owned it.

We wrote the release runbook together, and she added automated compatibility tests that I hadn't thought of. Within a quarter she was the person other teams went to for the SDK, and she presented it at our internal engineering forum. For me the measure of a Staff engineer is how many things keep going well when you're not in the room.

### 10. Disagreement with a senior leader

Gateway fairness

Read aloud

A director wanted our shared LLM gateway to serve requests first come, first served, because it was simplest. I was worried that one team's batch evaluation jobs would starve live customer traffic at peak.

Rather than argue opinion, I replayed a week of real traffic through both policies in a simulation. First come, first served pushed p99 latency for live chat traffic past our budget during batch runs. I proposed per-tenant quotas with priority for interactive traffic, which was only a little more work. The director agreed once the data was on the table, and we shipped it. We disagreed and decided with evidence, and the relationship was better for it.

### 11. Biggest failure

Configuration service rollout

Read aloud

Early on the configuration service, we pushed a config change that was valid by schema but wrong in meaning, and it rolled out to all regions at once. Several virtual agents started routing to the wrong skill for about forty minutes.

The root cause was mine: I'd designed rollout as all-at-once because config felt low risk. We fixed the immediate issue with a rollback, and then I changed the design: staged rollout by region with automatic health checks, semantic validation rules owners could define, and one-click rollback. We never had a fleet-wide config incident after that. The lesson I carry: anything that changes production behavior, whether code, config or a prompt, deserves progressive delivery.

### 12. Ambiguity: a project with no clear requirements

Trip-planning agents

Read aloud

When I joined the trip-planning agent work, the original design was a deterministic flow with fixed steps. Product wanted "more natural conversations" but couldn't say what that meant in requirements.

I turned the ambiguity into an experiment. I built a model-centered tool-selection workflow beside the existing one and a comparison pipeline that ran both on the same simulated conversations, scored by our evaluators. That turned an opinion debate into numbers: task completion, turns to completion, and error rates. The model-centered design won on completion for open-ended requests, and kept deterministic guardrails for booking. Making the decision measurable is how I handle ambiguity.

## Hiring manager: Staff scope

### 13. What makes you Staff level? (the downleveling question)

Read aloud

Three things. First, my work changes what other teams do: the evaluation platform is used by more than ten agent teams, the micro-frontend platform by more than fifty. Second, I set direction across teams: the shared trace schema, the gateway fairness policy, the move to evaluation in CI. Those were decisions for the organization, not for my backlog. Third, I still ship the hardest parts myself, and I grow people who can own them after me. A senior engineer delivers a great system. A Staff engineer makes several teams better at delivering theirs. That's what I've been doing for the past several years.

### 14. Walk me through your most complex project

Read aloud

The trip-planning agents. A traveler talks to a supervisor agent that understands the goal, then hands off to specialist agents, for flights, lodging and activities, using agent-to-agent handoffs. Each specialist chooses its own tools, like search, pricing and availability, and we stream partial results back so the traveler isn't staring at a spinner.

Three hard parts. One, **memory**: short-term memory for the conversation and long-term memory for preferences, kept separate so a single conversation can't corrupt a traveler's profile. Two, **elicitation**: knowing when to ask a clarifying question instead of guessing dates or budget. Three, **trust**: anything with money, like holding a price or booking, goes through deterministic checks and explicit confirmation, never the model alone. Every change is gated by the evaluation platform, so we know before launch whether quality went up or down.

### 15. How do you work with product and design?

Read aloud

I like to be in the problem early. I join customer research or watch session replays, I turn fuzzy goals into something we can measure, and I bring options with costs rather than a single answer. For AI features specifically, I push to define the evaluation together with product before we build: what does "good" look like, what's unacceptable. That turns a lot of late debates into an early, cheap conversation.

### 16. How do you use AI tools in your own engineering?

Read aloud

Every day. I use a coding agent for implementation drafts, tests, refactors and first-pass reviews, and for reading unfamiliar code. But I own every line that ships. I review AI output the way I'd review a new team member's code: I check edge cases, concurrency and error handling, and I make the agent write tests first so I can see what it thinks the behavior is. Once it proposed a retry that would have double-written a record, which a test caught. So for my team the rule is: AI makes us faster, tests and review keep us correct.

### 17. What would your first 90 days look like?

Read aloud

The first month is learning: the customers, the systems, the on-call pain, and the current agent quality metrics. I'd ship a small fix in the first two weeks to learn the path to production. The second month I'd pick one high-leverage problem with the team, for example evaluation coverage for an agent or a reliability gap in a money-movement flow, and write a short design. By the third month, I'd want that delivered and a clear technical roadmap for the next two quarters that the team and my manager both believe in.

## AI round

Reported 2025–2026 AI-round questions: GenAI tools you use, RAG, temperature and system prompts, a prompt that always returns a JSON API body, adding an LLM endpoint to an app, debugging a model whose accuracy fell from 95% to 10% in production, and validating AI-generated code. \[Coding guide S2, S3; S5\]

### 18. Explain RAG and when you'd use it

Read aloud

Retrieval-augmented generation means you fetch relevant facts at request time and put them in the prompt, so the model answers from your data instead of its memory. The pipeline is: chunk and embed documents, store them in a vector index, retrieve the top matches for a query, often with hybrid keyword plus vector search and a re-ranker, then generate with citations.

I use RAG when knowledge changes often or must be traceable, like tax rules or a company's policies. I use fine-tuning when I need a behavior or format, not facts. And for user-specific data, like a customer's invoices, I don't use a vector index at all: I give the agent a tool that queries the system of record, with access control, because those numbers must be exact.

### 19. What do temperature and the system prompt do?

Read aloud

Temperature controls randomness when the model picks the next token. Near zero it almost always picks the most likely token, which I want for extraction, classification, tool calls and anything financial. Higher, around 0.7, gives variety for drafting text like an email. The system prompt sets the model's role, rules and output format, and it takes priority over the user message. In production I version system prompts like code, review them, and run the evaluation suite on every change, because a one-word prompt change can move quality.

### 20. Write a prompt that always returns a JSON API body (and the code around it)

Read aloud

No prompt alone can guarantee JSON, so I use three layers. One, the provider's structured output or JSON mode with a schema, at temperature zero. Two, a prompt with the exact schema, an example, and an explicit "if something is missing, return an error object" path so it never invents values. Three, code that parses strictly, validates every field, checks facts like the amount against our database, retries with a repair message that says what was wrong, and fails closed to a template after a bounded number of tries.

    import com.fasterxml.jackson.databind.JsonNode;
    import com.fasterxml.jackson.databind.ObjectMapper;
    import java.math.BigDecimal;
    import java.time.LocalDate;
    import java.util.ArrayList;
    import java.util.List;
    import java.util.function.Function;

    // Asks an LLM for a JSON API body, then validates it before any code uses it.
    public class StructuredOutput {

        // The shape the API contract expects; a record keeps it immutable.
        record ReminderBody(String customerId, BigDecimal amountDue, LocalDate dueDate, String tone, String message) {}

        // BigDecimal for floats so 1250.00 is never rounded through a double.
        private static final ObjectMapper MAPPER = new ObjectMapper()
                .enable(com.fasterxml.jackson.databind.DeserializationFeature.USE_BIG_DECIMAL_FOR_FLOATS);
        private static final int MAX_ATTEMPTS = 3; // bounded retries: never loop forever on a bad model

        // System prompt: role, hard rules, the exact schema, and one example. Temperature 0 at call time.
        static final String SYSTEM_PROMPT = """
            You write payment reminder emails for small businesses.
            Return ONLY one JSON object. No markdown, no code fences, no text before or after it.
            Schema: {"customerId": string, "amountDue": number, "dueDate": "YYYY-MM-DD",
                     "tone": "friendly" | "firm", "message": string (max 600 chars)}
            Use only the facts in the user message. Never invent amounts or dates.
            If a required fact is missing, return {"error": "<what is missing>"}.
            """;

        // llm is any function from prompt to raw text, so tests can pass a fake model.
        static ReminderBody generate(Function<String, String> llm, String facts, BigDecimal invoiceAmount) {
            List<String> errors = new ArrayList<>();
            String prompt = SYSTEM_PROMPT + "\nFacts: " + facts;
            for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
                String raw = llm.apply(prompt);
                try {
                    ReminderBody body = parseAndValidate(raw, invoiceAmount);
                    return body; // valid: safe to hand to the API layer
                } catch (IllegalArgumentException e) {
                    errors.add(e.getMessage());
                    // Repair prompt: tell the model exactly what was wrong instead of blindly retrying.
                    prompt = SYSTEM_PROMPT + "\nFacts: " + facts
                            + "\nYour last answer was invalid: " + e.getMessage() + ". Return corrected JSON only.";
                }
            }
            // Fail closed: a deterministic template is better than a wrong amount in a customer email.
            throw new IllegalStateException("LLM output invalid after retries: " + errors);
        }

        static ReminderBody parseAndValidate(String raw, BigDecimal invoiceAmount) {
            JsonNode n;
            try {
                n = MAPPER.readTree(raw.strip()); // strict parse: fences or prose make this fail
            } catch (Exception e) {
                throw new IllegalArgumentException("not valid JSON");
            }
            if (n == null || !n.isObject()) throw new IllegalArgumentException("not a JSON object");
            if (n.has("error")) throw new IllegalStateException("model reports missing fact: " + n.get("error").asText());
            for (String f : List.of("customerId", "amountDue", "dueDate", "tone", "message")) {
                if (!n.hasNonNull(f)) throw new IllegalArgumentException("missing field " + f);
            }
            if (!n.get("amountDue").isNumber()) throw new IllegalArgumentException("amountDue must be a number");
            BigDecimal amount = n.get("amountDue").decimalValue(); // BigDecimal: never double for money
            if (amount.signum() <= 0) throw new IllegalArgumentException("amountDue must be positive");
            // Grounding check: the amount must equal the invoice in our database (no hallucinated money).
            if (amount.compareTo(invoiceAmount) != 0) throw new IllegalArgumentException("amountDue does not match invoice");
            LocalDate due;
            try {
                due = LocalDate.parse(n.get("dueDate").asText());
            } catch (Exception e) {
                throw new IllegalArgumentException("dueDate must be YYYY-MM-DD");
            }
            String tone = n.get("tone").asText();
            if (!tone.equals("friendly") && !tone.equals("firm")) throw new IllegalArgumentException("bad tone");
            String msg = n.get("message").asText();
            if (msg.length() > 600) throw new IllegalArgumentException("message too long");
            return new ReminderBody(n.get("customerId").asText(), amount, due, tone, msg);
        }

        public static void main(String[] args) {
            String facts = "customerId=C42, amountDue=1250.00, dueDate=2026-12-15";
            // Fake model: first answer wrapped in a code fence (invalid), second answer is clean.
            String[] answers = {
                "```json\n{\"customerId\":\"C42\"}\n```",
                "{\"customerId\":\"C42\",\"amountDue\":1250.00,\"dueDate\":\"2026-12-15\",\"tone\":\"friendly\",\"message\":\"Hi! A reminder that invoice for $1250.00 is due Dec 15.\"}"
            };
            int[] call = {0};
            ReminderBody b = generate(p -> answers[Math.min(call[0]++, 1)], facts, new BigDecimal("1250.00"));
            assert b.amountDue().compareTo(new BigDecimal("1250.00")) == 0;
            assert call[0] == 2; // repaired on the second attempt
            // Hallucinated amount must be rejected.
            try {
                parseAndValidate("{\"customerId\":\"C42\",\"amountDue\":9999,\"dueDate\":\"2026-12-15\",\"tone\":\"firm\",\"message\":\"x\"}", new BigDecimal("1250.00"));
                throw new AssertionError("should reject");
            } catch (IllegalArgumentException expected) { }
            System.out.println("StructuredOutput OK " + b);
        }
    }

### 21. A model's accuracy dropped from 95% to 10% in production. How do you debug it?

Read aloud

A drop that sharp is almost never the model getting worse. It's usually a **pipeline or data problem**, so I'd check in this order.

First, **what changed**: deploys, model version, feature pipeline, an upstream schema, a prompt. Second, **training-serving skew**: log the features the model actually received in production and compare with training. Classic causes are a unit change, a renamed column filled with nulls or defaults, a different tokenizer or preprocessing, or a label mapping that flipped. Third, **the measurement itself**: is the label pipeline broken, are labels delayed, did the evaluation set change? Fourth, **real drift**: compare input distributions with something like population stability index; maybe a new customer segment or a seasonal change, like tax season.

Meanwhile, I'd mitigate: roll back to the last good version or route to a fallback. And afterwards, add monitors on input distributions and prediction distributions, so we catch it in hours, not weeks.

### 22. How do you evaluate an AI agent?

Read aloud

At three levels. **Component**: did it pick the right tool with the right arguments, did retrieval find the right documents. These are mostly deterministic checks. **Conversation**: did it complete the task, how many turns, did it ask when it should have, was it grounded, was it safe. That uses LLM judges, and I calibrate them against human labels before I trust them. **Production**: sample real traces, score them with the same evaluators, and watch business metrics like completion and escalation rate.

The key is that the same evaluators run in a developer's notebook, in CI as a quality gate, and on production traces. That's what I built at Expedia, and it's the same idea as your GenOS evaluation service.

### 23. How do you validate AI-generated code and keep it reviewable?

Read aloud

I treat it like code from a fast but new teammate. Small, focused changes, never a thousand-line drop. Tests first, so the behavior is explicit and reviewable. I pay special attention to the things models get subtly wrong: concurrency, retries and idempotency, error paths, security like injection and secrets, and anything with money or dates. Static analysis and the normal CI gates still apply. And the author who submits it owns it: "the AI wrote it" is never a reason it's wrong.

### 24. How do you stop an agent from hallucinating or doing something harmful with financial data?

Read aloud

Defense in depth. Ground the model in tools that read the system of record, not in its memory. Make every action a tool with a typed schema, and validate the arguments in code against the real data. Use allow-lists of what the agent can do per tenant, and require human approval above a risk threshold, like a payment over a set amount. Make actions idempotent so retries are safe. Guard against prompt injection, especially from content like an invoice description or an email, by treating it as data and never letting it change permissions. And keep a full audit trail, so every action is explainable to the customer and to an auditor.

### 25. How would you add an LLM endpoint to an existing Spring Boot service?

Read aloud

I'd add a thin controller with a request DTO validated by Bean Validation, and a service that owns the prompt template, calls the model through a client interface so I can swap providers and mock it in tests, and validates the structured output, like the JSON example above. Around it: a timeout and a circuit breaker, because model latency has a long tail; streaming with server-sent events if the response is long; caching for repeated requests; rate limits per tenant; and logging the prompt version, model, token counts and latency for cost and debugging. Personal data is masked before it leaves our boundary.

### 26. Rapid-fire AI definitions

- **Embedding:** a vector that represents meaning, so similar text is close together.
- **Hallucination:** fluent but unsupported output. Fix with grounding, citations, refusal paths and evaluation.
- **Context window:** how many tokens the model sees at once. Manage it with retrieval, summarization and trimming tool results.
- **Tool calling:** the model outputs a structured call; our code executes it and returns the result.
- **MCP:** Model Context Protocol, a standard way to expose tools and data to models.
- **Agent vs workflow:** a workflow has fixed steps; an agent picks the next step. Use workflows where the path is known and agents where it isn't.
- **LLM-as-judge:** a model scores outputs against a rubric. Calibrate with human labels and check for bias.
- **Fine-tuning vs RAG:** fine-tune for behavior or format; RAG for changing facts.
- **Precision vs recall:** of what we flagged, how much was right; of what was there, how much we found. For fraud or tax errors, decide which mistake costs more.

## System design

### 27. Design an AI agent that chases unpaid invoices for QuickBooks customers

The most likely shape of an Intuit AI system design question: a "done-for-you" agent that acts on money. Use the System Design Master Template steps.

1\. Clarify (read aloud)

Let me confirm scope. The agent finds overdue invoices for a small business, drafts and sends reminders, answers simple customer replies like "I paid already", and offers a payment link. The business owner sets policy, like tone and an auto-send limit, and approves anything above it. Non-goals for now: collections agencies, disputes and refunds. Is that right?

2\. Requirements and scale

- Functional: detect overdue, draft, approve, send, track replies, reconcile when paid, explain every action.
- Non-functional: never send a wrong amount or a duplicate; tenant isolation; auditability; p95 draft latency under 5 s for interactive use; batch runs can take minutes.
- Scale (assumed): 7 million businesses, about 20% with overdue invoices on a given day, so ~1.5 million candidate invoices a day, ~20 sends a second on average, peaks at month end around 10x.

3\. Architecture (read aloud)

There are two paths. The **batch path**: a nightly scheduler emits "invoice overdue" events to Kafka, partitioned by tenant. Agent workers consume them, load the tenant's policy and the invoice from the system of record, and run the agent. The **interactive path**: when the owner opens QuickBooks, they see a queue of drafted reminders to approve, edit or reject.

The agent itself is a small, bounded workflow, not a free-roaming loop: read invoice and history, decide action (wait, remind, escalate to owner), draft the message with the LLM, then call the send tool. The LLM only **proposes**. A deterministic policy layer **decides**: it re-reads the amount and email from the ledger, enforces the auto-send limit and frequency caps, and uses an idempotency key of tenant, invoice and day so retries never double-send. Every decision is written to an audit log, which also powers the "why did this happen" view for the owner.

Replies from customers come in through the email service, get classified (paid, dispute, question, promise to pay), and anything uncertain goes to the owner or an Intuit expert. Payments reconcile through the payments webhook and close the loop.

4\. Data

- Postgres (or the existing ledger service) is the source of truth for invoices. The agent never writes money data, only reminder state.
- Reminder table: tenant_id, invoice_id, day, status, idempotency key unique index.
- Audit events to an append-only stream, retained per compliance rules.
- Prompt versions and policy configs are versioned and rolled out progressively.

5\. Quality and safety (this is where you stand out)

- Offline evaluation on replayed invoices: correct amount and date (deterministic), tone and clarity (calibrated LLM judge), "should we have sent at all" against owner decisions.
- Online: approval rate, edit distance between draft and sent, reply sentiment, days-to-paid versus control group. Run as an A/B test.
- Prompt injection: invoice notes and customer replies are untrusted data; they can't change tools or policy.
- PII masked before the model call; per-tenant data isolation; model provider with no training on our data.

6\. Trade-offs to name

- Agent loop vs fixed workflow: workflow here, because the steps are known; LLM only for language and classification.
- Own financial model vs general model: start general for drafting, use a tuned model for classification if evaluation shows a gain (like Intuit's financial LLMs).
- Auto-send vs approval: start with approval for everyone, earn auto-send per tenant as approval rates stay high.

Policy layer in Java (tested)

    import java.math.BigDecimal;
    import java.time.Instant;
    import java.util.ArrayList;
    import java.util.List;
    import java.util.Map;
    import java.util.concurrent.ConcurrentHashMap;

    // The "act" side of a QuickBooks-style payment reminder agent:
    // the model proposes, deterministic code decides whether the action is allowed.
    public class ReminderAgentTools {

        enum Decision { SENT, NEEDS_APPROVAL, DUPLICATE, REJECTED }

        record SendReminder(String tenantId, String invoiceId, String customerEmail, BigDecimal amount, String body) {}
        record AuditEvent(Instant at, String tenantId, String invoiceId, Decision decision, String reason) {}

        // Idempotency store: key -> first result. In production this is a DB table with a unique index.
        private final Map<String, Decision> idempotency = new ConcurrentHashMap<>();
        private final List<AuditEvent> audit = new ArrayList<>(); // append-only; in prod an event stream
        private final BigDecimal autoSendLimit;                    // per-tenant policy, set by the business owner

        ReminderAgentTools(BigDecimal autoSendLimit) { this.autoSendLimit = autoSendLimit; }

        // Called when the model emits a send_reminder tool call.
        synchronized Decision execute(SendReminder call, String sourceOfTruthEmail, BigDecimal sourceOfTruthAmount) {
            // 1. Idempotency: same tenant + invoice + day = one reminder, even if the agent retries.
            String key = call.tenantId() + ":" + call.invoiceId() + ":" + java.time.LocalDate.now();
            Decision prior = idempotency.get(key);
            if (prior != null) return record(call, Decision.DUPLICATE, "already handled today as " + prior);

            // 2. Re-check model-supplied facts against the system of record, never trust the model's copy.
            if (!call.customerEmail().equalsIgnoreCase(sourceOfTruthEmail))
                return record(call, Decision.REJECTED, "email does not match invoice");
            if (call.amount().compareTo(sourceOfTruthAmount) != 0)
                return record(call, Decision.REJECTED, "amount does not match invoice");

            // 3. Policy gate: large amounts go to the owner for one-tap approval (expert/human in the loop).
            Decision d = call.amount().compareTo(autoSendLimit) > 0 ? Decision.NEEDS_APPROVAL : Decision.SENT;
            idempotency.put(key, d); // reserve the key before the side effect
            // (send email via the notification service here, passing key as its idempotency key)
            return record(call, d, d == Decision.SENT ? "under auto-send limit" : "over auto-send limit");
        }

        private Decision record(SendReminder c, Decision d, String reason) {
            audit.add(new AuditEvent(Instant.now(), c.tenantId(), c.invoiceId(), d, reason)); // every decision is explainable
            return d;
        }

        public static void main(String[] args) {
            ReminderAgentTools tools = new ReminderAgentTools(new BigDecimal("5000"));
            var ok = new SendReminder("T1", "INV-7", "a@b.com", new BigDecimal("1250.00"), "hi");
            assert tools.execute(ok, "a@b.com", new BigDecimal("1250.00")) == Decision.SENT;
            assert tools.execute(ok, "a@b.com", new BigDecimal("1250.00")) == Decision.DUPLICATE; // retry is safe
            var big = new SendReminder("T1", "INV-8", "a@b.com", new BigDecimal("9000"), "hi");
            assert tools.execute(big, "a@b.com", new BigDecimal("9000")) == Decision.NEEDS_APPROVAL;
            var wrong = new SendReminder("T1", "INV-9", "evil@x.com", new BigDecimal("10"), "hi");
            assert tools.execute(wrong, "a@b.com", new BigDecimal("10")) == Decision.REJECTED;
            System.out.println("ReminderAgentTools OK, audit events=" + tools.audit.size());
        }
    }

### 28. Other design prompts reported at Intuit (short answers)

**Role-based data visibility** (e.g. accountant sees some clients, owner sees all): model tenants, users, roles and resource grants; enforce in one authorization service (policy as code, e.g. OPA or Cedar style), cache decisions with short TTLs, filter at the query layer with tenant_id on every row, and audit every access. For AI: the agent acts with the user's permissions, never a super-user.

**Key generation service** (unique IDs or short codes): pre-generate ranges per node (Snowflake style: timestamp, node, sequence) or allocate blocks from a DB counter; no coordination on the hot path; handle clock skew; collision check if keys are random.

**Rate limiter**: token bucket per tenant in Redis with an atomic Lua script; separate limits for interactive vs batch; return 429 with Retry-After; clients use exponential backoff with jitter.

**AI recommendation API** (e.g. "suggest a category for this transaction"): candidate generation from rules plus history, ranking model, LLM only for explanations; cache per merchant; measure acceptance rate; human corrections feed training.

**Extend and scale an existing service**: find the bottleneck first with metrics; read replicas and caching for reads, partition by tenant for writes, async with a queue for slow work, idempotency on every write.

## Craft demo

If tomorrow is the craft demo, you already have the problem. Use this as the presentation and live-extension checklist. Graders reportedly reject candidates whose design is good but whose flow doesn't run end to end, and look for validation and tests. \[Coding guide S2, S3, S5; S5 here\]

90-minute presentation shape

1.  **2 min**: the problem in the user's words, and what you chose not to do.
2.  **5 min**: live demo of the happy path, then one error path (Postman or curl).
3.  **8 min**: architecture: controller, service, repository; why; data model.
4.  **5 min**: tests: what's covered, run them live.
5.  **5 min**: what you'd do next for production: auth, idempotency, observability, scale.
6.  **Rest**: they ask you to add a feature live. Restate it, write the test first, implement, run.

Checklist

- Validation on every endpoint, with clear 400 messages. 404 for missing, 409 for conflicts.
- Pagination with a max page size and stable ordering.
- Money as BigDecimal; dates as LocalDate; no doubles.
- Logging with a request ID; no secrets in logs.
- Unit tests for the service, one integration test per endpoint (MockMvc).
- Don't refactor things they didn't ask about during the live part.
- If you used AI tools to build it, say so and show how you reviewed and tested the output.

Service layer (tested)

    import java.math.BigDecimal;
    import java.time.LocalDate;
    import java.util.ArrayList;
    import java.util.Comparator;
    import java.util.List;
    import java.util.Map;
    import java.util.Optional;
    import java.util.concurrent.ConcurrentHashMap;
    import java.util.concurrent.atomic.AtomicLong;

    // Craft-demo style service layer: validation, pagination, and clear errors.
    // The Spring controller only maps HTTP to these methods.
    public class InvoiceService {

        record Invoice(long id, String customerId, BigDecimal amount, LocalDate dueDate, String status) {}
        record CreateInvoiceRequest(String customerId, BigDecimal amount, LocalDate dueDate) {}
        record Page<T>(List<T> items, int page, int size, long total) {}

        // Thrown for bad input; a @ControllerAdvice turns it into HTTP 400 with the message.
        static class ValidationException extends RuntimeException {
            ValidationException(String m) { super(m); }
        }

        private final Map<Long, Invoice> store = new ConcurrentHashMap<>(); // swap for a JPA repository
        private final AtomicLong ids = new AtomicLong();

        Invoice create(CreateInvoiceRequest r) {
            // Validate every field at the boundary; graders look for this on every API.
            if (r == null) throw new ValidationException("body is required");
            if (r.customerId() == null || r.customerId().isBlank()) throw new ValidationException("customerId is required");
            if (r.amount() == null || r.amount().signum() <= 0) throw new ValidationException("amount must be positive");
            if (r.amount().scale() > 2) throw new ValidationException("amount has more than 2 decimals");
            if (r.dueDate() == null || r.dueDate().isBefore(LocalDate.now())) throw new ValidationException("dueDate must be today or later");
            Invoice inv = new Invoice(ids.incrementAndGet(), r.customerId(), r.amount(), r.dueDate(), "OPEN");
            store.put(inv.id(), inv);
            return inv;
        }

        Optional<Invoice> get(long id) { return Optional.ofNullable(store.get(id)); } // controller maps empty to 404

        Page<Invoice> list(String customerId, int page, int size) {
            if (page < 0) throw new ValidationException("page must be >= 0");
            if (size < 1 || size > 100) throw new ValidationException("size must be 1..100"); // cap protects the DB
            List<Invoice> filtered = new ArrayList<>(store.values().stream()
                    .filter(i -> customerId == null || i.customerId().equals(customerId))
                    .sorted(Comparator.comparingLong(Invoice::id)) // stable order or pages overlap
                    .toList());
            int from = Math.min(page * size, filtered.size());
            int to = Math.min(from + size, filtered.size());
            return new Page<>(filtered.subList(from, to), page, size, filtered.size());
        }

        public static void main(String[] args) {
            InvoiceService s = new InvoiceService();
            for (int i = 0; i < 5; i++) s.create(new CreateInvoiceRequest("C1", new BigDecimal("10.50"), LocalDate.now().plusDays(3)));
            Page<Invoice> p = s.list("C1", 1, 2);
            assert p.items().size() == 2 && p.items().get(0).id() == 3 && p.total() == 5;
            assert s.list("C1", 9, 2).items().isEmpty(); // past the end is empty, not an error
            try { s.create(new CreateInvoiceRequest("C1", new BigDecimal("1.234"), LocalDate.now())); throw new AssertionError(); }
            catch (ValidationException expected) { }
            assert s.get(99).isEmpty();
            System.out.println("InvoiceService OK");
        }
    }

Controller and error handling (needs Spring Boot; shown for shape, not compiled here)

    @RestController
    @RequestMapping("/api/v1/invoices")
    class InvoiceController {

        private final InvoiceService service; // constructor injection keeps it testable

        InvoiceController(InvoiceService service) { this.service = service; }

        @PostMapping
        ResponseEntity<Invoice> create(@RequestBody CreateInvoiceRequest req) {
            Invoice inv = service.create(req);                              // validation lives in the service
            return ResponseEntity.created(URI.create("/api/v1/invoices/" + inv.id())).body(inv); // 201 + Location
        }

        @GetMapping("/{id}")
        ResponseEntity<Invoice> get(@PathVariable long id) {
            return service.get(id).map(ResponseEntity::ok)                  // 200 when found
                    .orElse(ResponseEntity.notFound().build());             // 404 when not
        }

        @GetMapping
        Page<Invoice> list(@RequestParam(required = false) String customerId,
                           @RequestParam(defaultValue = "0") int page,
                           @RequestParam(defaultValue = "20") int size) {
            return service.list(customerId, page, size);                    // service caps size at 100
        }
    }

    @RestControllerAdvice
    class ApiErrors {
        // One place turns validation errors into a consistent 400 body.
        @ExceptionHandler(InvoiceService.ValidationException.class)
        ResponseEntity<Map<String, String>> bad(InvoiceService.ValidationException e) {
            return ResponseEntity.badRequest().body(Map.of("error", e.getMessage()));
        }
    }

## Coding refresh

The most-reported Intuit problems, with tested Java 21. The full list of 25 problems is in [Intuit Coding Interview Prep](Intuit%20Coding%20Interview%20Prep.md). Talk through the approach first, write tests, then handle the follow-up.

| Problem                          | Approach in one line                  | Follow-up                         |
|----------------------------------|---------------------------------------|-----------------------------------|
| Valid Parentheses (20)           | Stack of expected closers             | Min insertions to balance (921)   |
| Basic Calculator III (772 / 227) | Recursive descent: expr, term, factor | Variables, decimals for money     |
| Plus One (66)                    | Carry from the right                  | Add two digit arrays, linked list |
| Edit Distance (72)               | DP, two rolling rows                  | Return the edits                  |
| Unique Paths II (63)             | One-row DP, zero on obstacles         | Min path sum, modulo              |

    import java.util.ArrayDeque;
    import java.util.Deque;

    public class Coding {

        // Valid Parentheses: push the closer we expect; every closer must match the top.
        static boolean isValid(String s) {
            Deque<Character> stack = new ArrayDeque<>();
            for (char c : s.toCharArray()) {
                if (c == '(') stack.push(')');
                else if (c == '[') stack.push(']');
                else if (c == '{') stack.push('}');
                else if (stack.isEmpty() || stack.pop() != c) return false; // closer with no match
            }
            return stack.isEmpty(); // leftover openers mean unbalanced
        }

        // Basic Calculator III: + - * / and parentheses, by recursive descent.
        // expr = term (('+'|'-') term)* ; term = factor (('*'|'/') factor)* ; factor = number | '(' expr ')' | '-' factor
        static int pos;
        static String src;

        static long calculate(String s) {
            src = s.replace(" ", ""); // spaces carry no meaning
            pos = 0;
            long v = expr();
            if (pos != src.length()) throw new IllegalArgumentException("unexpected char at " + pos);
            return v;
        }

        static long expr() {
            long v = term();
            while (pos < src.length() && (src.charAt(pos) == '+' || src.charAt(pos) == '-')) {
                char op = src.charAt(pos++);
                long r = term();
                v = op == '+' ? v + r : v - r; // left to right keeps 8-3-2 = 3
            }
            return v;
        }

        static long term() {
            long v = factor();
            while (pos < src.length() && (src.charAt(pos) == '*' || src.charAt(pos) == '/')) {
                char op = src.charAt(pos++);
                long r = factor();
                if (op == '/' && r == 0) throw new ArithmeticException("divide by zero");
                v = op == '*' ? v * r : v / r; // integer division truncates toward zero, as LeetCode expects
            }
            return v;
        }

        static long factor() {
            char c = src.charAt(pos);
            if (c == '-') { pos++; return -factor(); } // unary minus
            if (c == '(') {
                pos++;                 // skip '('
                long v = expr();
                pos++;                 // skip ')'
                return v;
            }
            long n = 0;
            while (pos < src.length() && Character.isDigit(src.charAt(pos))) n = n * 10 + (src.charAt(pos++) - '0');
            return n;
        }

        // Edit Distance with two rolling rows: O(m*n) time, O(n) space.
        static int minDistance(String a, String b) {
            int[] prev = new int[b.length() + 1];
            for (int j = 0; j <= b.length(); j++) prev[j] = j; // "" -> b[0..j) needs j inserts
            for (int i = 1; i <= a.length(); i++) {
                int[] cur = new int[b.length() + 1];
                cur[0] = i; // a[0..i) -> "" needs i deletes
                for (int j = 1; j <= b.length(); j++) {
                    if (a.charAt(i - 1) == b.charAt(j - 1)) cur[j] = prev[j - 1]; // free match
                    else cur[j] = 1 + Math.min(prev[j - 1], Math.min(prev[j], cur[j - 1])); // replace, delete, insert
                }
                prev = cur;
            }
            return prev[b.length()];
        }

        // Plus One: carry from the right; all nines grows the array.
        static int[] plusOne(int[] d) {
            for (int i = d.length - 1; i >= 0; i--) {
                if (d[i] < 9) { d[i]++; return d; } // no carry: done
                d[i] = 0;                            // 9 becomes 0, carry continues
            }
            int[] r = new int[d.length + 1];
            r[0] = 1; // 999 -> 1000; rest already zero
            return r;
        }

        // Unique Paths II: count right/down paths avoiding 1-cells, one row of DP.
        static int uniquePathsWithObstacles(int[][] g) {
            int n = g[0].length;
            int[] dp = new int[n];
            dp[0] = g[0][0] == 0 ? 1 : 0; // blocked start means zero paths
            for (int[] row : g) {
                for (int j = 0; j < n; j++) {
                    if (row[j] == 1) dp[j] = 0;          // obstacle: no path through here
                    else if (j > 0) dp[j] += dp[j - 1];  // from above (dp[j]) + from left (dp[j-1])
                }
            }
            return dp[n - 1];
        }

        public static void main(String[] args) {
            assert isValid("{[()]}") && !isValid("(]") && !isValid("((");
            assert calculate("2*(5+5*2)/3+(6/2+8)") == 21;
            assert calculate("8-3-2") == 3 && calculate("-(2+3)*2") == -10;
            assert minDistance("horse", "ros") == 3 && minDistance("", "abc") == 3;
            assert java.util.Arrays.equals(plusOne(new int[]{9, 9}), new int[]{1, 0, 0});
            assert uniquePathsWithObstacles(new int[][]{{0, 0, 0}, {0, 1, 0}, {0, 0, 0}}) == 2;
            System.out.println("Coding OK");
        }
    }

## Questions to ask

Hiring manager

1.  What would make someone in this role a clear success at the end of the first year?
2.  Where does this team sit relative to GenOS: do you build on the platform, contribute to it, or both?
3.  How do you decide an agent is good enough to launch to customers today, and who owns that evaluation?
4.  Where do human experts come into your agent flows, and how is that handoff designed?
5.  What's the biggest technical bet the team is making in the next year?

Engineers and assessors

1.  What does a typical change look like from idea to production, and how long does it take?
2.  How are you using AI tools in your own development, and what rules have you set?
3.  What's the hardest production incident the team had this year, and what changed afterwards?

## Night-before checklist

- Check the invite: round name, interviewer names, platform (Zoom, Glider, CoderPad). Look interviewers up on LinkedIn.
- Read the Quick read and answers 01, 02, 06, 07, 13 aloud once each.
- Sketch the invoice-agent design on paper in 10 minutes without looking.
- Write Valid Parentheses and Edit Distance from memory in a plain editor.
- If craft demo: run the app and tests from a clean clone; have Postman ready; close other tabs.
- Have water, a pen, and your 3 questions on a sticky note.

## Details filled in

Not confirmed by you or a source. Change anything that doesn't match before you say it.

- **Round and role:** not stated. Assumed a Staff Software Engineer, AI role, possibly the Fintech Money team (from a closed July 2026 posting). Ask the recruiter or check the invite.
- **Story details:** the conversation-debugger research with three teams, the eval platform timeline (six weeks, two pilot teams), the mentee details, the gateway simulation, the 40-minute config incident, and the "retry would double-write" example are plausible fill-ins carried over from earlier prep.
- **Lost feedback writes:** cause described as a batching/retry difference in the new client; you may know the real cause.
- **Intuit agent list:** "accounting, payments, customer and project management" agents is partly from memory of the July 2025 QuickBooks launch; the source confirms Payroll and Project Management agents and a "virtual team of AI agents".
- **Fiscal 2026 revenue (~\$21B, +14%)** comes from a third-party AI-generated summary; say "about twenty-one billion" or skip numbers.
- **Tomorrow's prompts:** no public report describes this exact design-then-25-minute-coding format, so the list of likely prompts and the component paired with each one are my inference from reported questions. Refund-status numbers (50M returns, 20–50k reads/s) are assumptions.
- **System design scale** (7M businesses, 1.5M invoices a day) is an assumption for the exercise; say it as one.

## Sources

- \[S1\] Intuit fiscal 2026 annual summary, Panabee (Sep 2026; AI-generated): <https://www.panabee.com/news/intuit-earnings-2026-annual>
- \[S2\] "Intuit Rapidly Advances GenOS to Accelerate Development of Agentic AI Experiences at Scale", Business Wire, Sep 23 2025: <https://www.businesswire.com/news/home/20250923904408/en/>
- \[S3\] "Intuit A4A Final Loop for Staff/Staff+ level", LeetCode Discuss (Sep 2025): <https://leetcode.com/discuss/post/7225755/intuit-a4a-final-loop-for-staffstaff-lev-cysr/>
- \[S4\] Staff Software Engineer, AI (Fintech Money), Intuit, Mountain View, posted Jul 2026 (closed): <https://jobs.anitab.org/companies/intuit/jobs/84839919-staff-software-engineer-ai>
- \[S5\] Intuit interview process 2026 guide, OphyAI (Aug 2026; third-party): <https://ophyai.com/blog/company-guides/intuit-interview-guide>
- \[S6\] Glassdoor Intuit interview reviews (first-hand, 2020–2026): <https://www.glassdoor.com/Interview/Intuit-Interview-E2293-RVW102030091.htm> , <https://www.glassdoor.com/Interview/Intuit-Interview-E2293-RVW94914915.htm> , <https://www.glassdoor.ca/Interview/Intuit-Interview-E2293-RVW88309735.htm> , <https://www.glassdoor.com.au/Interview/Intuit-Interview-E2293-RVW89608924.htm> , <https://www.glassdoor.ie/Interview/Intuit-Interview-E2293-RVW31072547.htm>
- \[S7\] PracHub Intuit question bank (aggregator, updated Nov 2026): <https://prachub.com/companies/intuit> and <https://prachub.com/interview-guide/intuit-software-engineer-interview-questions-guide-2026>
- \[S8\] HackerPrep, Intuit "Rate Limiter" (locked; title and signature only): <https://hackerprep.io/company/intuit/rate-limiter>
- \[S9\] Vendor guides (not first-hand): <https://codemia.io/guides/intuit-software-engineer> , <https://dataford.io/interview-guides/intuit/software-engineer> , <https://www.systemdesignhandbook.com/guides/intuit-system-design-interview/> , <https://www.cleverprep.com/companies/intuit/software-engineer> ; Blind Staff loop thread: <https://www.teamblind.com/post/any-advice-on-how-to-prepare-for-intuit-panel-around-v3gayhs0>
- Your earlier guide's sources (Glassdoor, LeetCode reports S1–S10) are listed in [Intuit Coding Interview Prep](Intuit%20Coding%20Interview%20Prep.md).
