# System Design Master Template

*Vinit Asher · General Preparation · November 21, 2026*

One repeatable framework for any system design round, with the words to say at each step, a time budget, a worked example, and an AI-system variant. Use it with the short prompts in the [Practice Interview Question Bank](Practice%20Interview%20Question%20Bank.md) and the long-form [Configuration Service Architecture Preparation](../Project%20Deep%20Dives/Expedia%20Configuration%20Service%20Architecture%20Preparation.md).

> **About the source.** This was requested from javinpaul's Medium article ["I Tried 30+ System Design Courses: Here Are My Top 5"](https://medium.com/javarevisited/i-tried-30-system-design-courses-here-are-my-top-5-recommendations-for-2025-3c4971206a39). The full article was readable (no paywall), but it doesn't actually contain a step-by-step template. It's a ranked list of courses, and it only says that Grokking teaches "a clear, repeatable framework" without listing the steps. The template below is the standard framework those courses teach (Alex Xu's four steps and Grokking's seven, merged), tightened with the habits that already work for you: state invariants first, name the unknown-outcome failure before you're asked, and close on trade-offs. The article's course picks are summarized at the end.

## Contents

- [One-page cheat sheet](#one-page-cheat-sheet)
- [Opening script](#opening-script)
- [Step 1. Requirements and invariants](#step-1-requirements-and-invariants)
- [Step 2. Back-of-envelope estimation](#step-2-back-of-envelope-estimation)
- [Step 3. API design](#step-3-api-design)
- [Step 4. Data model and storage](#step-4-data-model-and-storage)
- [Step 5. High-level design](#step-5-high-level-design)
- [Step 6. Deep dives](#step-6-deep-dives)
- [Step 7. Failure modes, reliability and observability](#step-7-failure-modes-reliability-and-observability)
- [Step 8. Scale, trade-offs and wrap-up](#step-8-scale-trade-offs-and-wrap-up)
- [Building blocks reference](#building-blocks-reference)
- [Numbers to know](#numbers-to-know)
- [Worked example: payment API](#worked-example-design-a-payment-processing-api)
- [Java snippets for deep dives](#java-snippets-for-deep-dives)
- [Variant for AI and agent systems](#variant-for-ai-and-agent-systems)
- [Steering phrases and recovery lines](#steering-phrases-and-recovery-lines)
- [Common mistakes](#common-mistakes)
- [Courses from the article](#courses-from-the-article)

## One-page cheat sheet

| \#  | Step                            | 45-min round | 60-min round | What you produce on the board                                            |
|-----|---------------------------------|--------------|--------------|--------------------------------------------------------------------------|
| 1   | Requirements and invariants     | 5 min        | 7 min        | Functional list, non-functional targets, out of scope, 1–2 invariants    |
| 2   | Estimation                      | 3 min        | 5 min        | QPS (avg and peak), storage per year, bandwidth, read/write ratio        |
| 3   | API design                      | 4 min        | 5 min        | 3–5 endpoints with request, response, idempotency and pagination         |
| 4   | Data model and storage          | 4 min        | 6 min        | Entities, keys, access patterns, store choice and why                    |
| 5   | High-level design               | 8 min        | 10 min       | Boxes and arrows for the main read path and write path                   |
| 6   | Deep dives                      | 12 min       | 16 min       | 2–3 components in depth: concurrency, consistency, caching, partitioning |
| 7   | Failure modes and observability | 5 min        | 6 min        | What breaks, what happens, how you detect it, SLOs                       |
| 8   | Scale, trade-offs, wrap-up      | 4 min        | 5 min        | 10x plan, the trade-offs you made, what you'd do next                    |

**Memory hook:** *"Rules, Range, Requests, Records, Route, Rigor, Resilience, Reflect."* Requirements, estimation range, API requests, data records, high-level route, deep-dive rigor, failure resilience, reflect on trade-offs.

**Your differentiator:** say the invariant in step 1 and the unknown-outcome case in step 7 before the interviewer asks. Most candidates never get to either.

## Opening script

Before I draw anything, I'd like to spend about five minutes making sure I'm solving the right problem. I'll clarify requirements, do a quick estimate so the numbers drive the design, sketch the API and data model, then draw the high-level architecture. After that I'd like to go deep on the two or three hardest parts, and finish with failure modes and trade-offs. If you'd rather I spend more time on a particular area, just steer me and I'll adjust.

Why it works: it shows structure, sets a time plan, and invites the interviewer to steer, which is what senior and staff rounds grade.

## Step 1. Requirements and invariants

**Goal:** agree on scope, turn vague goals into numbers, and name the one rule the system must never break.

### Questions to ask

- **Users and use cases:** Who uses this, and what are the top three things they do? Which one matters most?
- **Scale:** How many daily active users? Peak versus average? Global or one region?
- **Latency:** What's an acceptable p99 for the main read and the main write?
- **Consistency:** Can a user see slightly stale data? Is there anything that must be exactly once, like money or inventory?
- **Availability:** Is this customer facing? What does an hour of downtime cost?
- **Durability and compliance:** How long do we keep data? Any PII, PCI or GDPR constraints?
- **Out of scope:** Can I leave auth, billing, admin tools and analytics out for now?

### Script

Let me play back what I've heard. Functionally, users need to do A, B and C, and A is the critical path. Non-functionally, I'm designing for about ten million daily users, a p99 under two hundred milliseconds on reads, and four nines of availability on the write path. I'll leave auth and analytics out of scope. The invariant I'll protect throughout is that a single request never produces two side effects, for example a customer is never charged twice. If any of that is off, tell me now, because it changes the design.

Write the invariant in a box at the top of the board. Point back to it in step 6 and step 7.

## Step 2. Back-of-envelope estimation

**Goal:** get order-of-magnitude numbers that decide the architecture. Round aggressively; precision isn't the point.

### Formulas

- **Average QPS** = daily requests ÷ 86,400 (round to 100,000 seconds a day).
- **Peak QPS** = average × 2 to 5 (say which multiplier and why).
- **Storage per year** = writes per day × record size × 365 × replication factor.
- **Bandwidth** = QPS × payload size.
- **Cache size** = 20% of daily read working set (the 80/20 rule).

Ten million daily users, each doing about ten reads and one write, gives a hundred million reads and ten million writes a day. Dividing by roughly a hundred thousand seconds, that's about a thousand reads per second and a hundred writes per second on average, and I'll plan for five times that at peak. At one kilobyte per record, writes are about ten gigabytes a day, so under four terabytes a year before replication. The takeaway is that this is read heavy, ten to one, so caching and read replicas will matter more than write sharding, and a single well-indexed relational primary can carry the writes for a while.

Always end the estimate with a "so what" sentence. Numbers without a design conclusion score nothing.

## Step 3. API design

**Goal:** define the contract before the internals. Interviewers look for idempotency, pagination, and versioning.

### Checklist

- REST for public CRUD, gRPC for internal service to service, WebSocket or SSE for server push.
- Every mutating POST takes an `Idempotency-Key` header.
- List endpoints use cursor pagination, not offset.
- Version in the path (`/v1/`) and return explicit error codes that tell the client whether to retry.

```text
POST /v1/orders            Idempotency-Key: <uuid>   body: {items, customerId}   → 201 {orderId, status}
GET  /v1/orders/{orderId}                                                      → 200 {order}
GET  /v1/orders?customerId=..&cursor=..&limit=50                              → 200 {items, nextCursor}
POST /v1/orders/{orderId}/cancel  Idempotency-Key: <uuid>                     → 200 {status}
```

Here's the API. Every write takes an idempotency key, so a client that times out can safely retry and get the same result back instead of creating a duplicate. Listing uses an opaque cursor, which stays stable while new rows are inserted, unlike offsets. Errors tell the client whether a retry is safe: a 409 means "this already happened, here's the result," a 429 or 503 means "back off and retry," and a 400 means "don't retry, fix the request."

## Step 4. Data model and storage

**Goal:** derive the schema from access patterns, then choose the store.

| If the access pattern is…                      | Choose                                    | Say why                                                     |
|------------------------------------------------|-------------------------------------------|-------------------------------------------------------------|
| Transactions, joins, strong consistency        | PostgreSQL or MySQL                       | ACID, conditional updates, mature tooling                   |
| Huge key-value volume, predictable key lookups | DynamoDB or Cassandra                     | Horizontal scale, partition by key, tunable consistency     |
| Hot reads, sessions, counters, rate limits     | Redis                                     | Sub-millisecond, TTLs, atomic increments                    |
| Full-text or faceted search                    | Elasticsearch or OpenSearch               | Inverted index, fed from the primary by change data capture |
| Blobs, files, images                           | S3 plus CDN                               | Cheap, durable, store only the key in the database          |
| Event history, replay, fan-out                 | Kafka                                     | Ordered per partition, durable log, many consumers          |
| Embeddings and semantic retrieval              | pgvector, OpenSearch k-NN, or a vector DB | Approximate nearest neighbor with metadata filters          |

The main entities are Customer, Order and OrderItem. The hot access patterns are "get order by ID" and "list a customer's orders newest first," so the primary key is order ID and I'll add an index on customer ID plus created-at. Because orders involve money and state transitions, I'll use Postgres as the source of truth, with a version column for optimistic concurrency. Search and analytics get their own read models fed by change data capture, so they never put load on the primary.

## Step 5. High-level design

**Goal:** one clean diagram that serves every functional requirement. Draw the write path and the read path separately.

### Default skeleton

```text
Client → CDN → API gateway (auth, rate limit) → Load balancer
       → Stateless services (autoscaled)
           ├─ write path → Primary DB → Outbox → Kafka → consumers (search, notifications, analytics)
           └─ read path  → Redis cache → Read replicas
       Blob store (S3) for files · Observability (logs, metrics, traces) on everything
```

Let me walk a request through. A write comes in through the gateway, which handles auth and rate limiting, and lands on a stateless order service. The service writes the order and an outbox row in the same database transaction, so the state change and the event can never disagree. A relay publishes the outbox to Kafka, and downstream consumers update search, send notifications and feed analytics. Reads go to the cache first and fall back to a read replica. Every service is stateless so I can scale it horizontally behind the load balancer. Which part would you like me to go deeper on? If you don't have a preference, I'd start with how we guarantee no duplicate charges, since that's the invariant.

## Step 6. Deep dives

**Goal:** show depth on the two or three hardest problems. Pick the ones tied to your invariant and your estimate.

| Topic        | What to cover                                                                                                                                                                               |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Concurrency  | Optimistic locking with a version column, conditional writes (`UPDATE … WHERE version = ?`), holds with a TTL for scarce inventory, pessimistic locks only for short, hot critical sections |
| Idempotency  | Idempotency table keyed on (client, key) with a unique constraint, store the response, return it on replay, expire after 24 hours to 7 days                                                 |
| Consistency  | Strong where money or inventory is involved, eventual elsewhere; read-your-writes by routing the writer to the primary for a short window                                                   |
| Caching      | Cache-aside with TTL, invalidate on write via events, protect against stampede with request coalescing and jittered TTLs                                                                    |
| Partitioning | Choose the shard key from the dominant access pattern, avoid hot keys, consistent hashing to limit reshuffling                                                                              |
| Async work   | Outbox pattern, at-least-once delivery with idempotent consumers, dead-letter queue, ordered per key via Kafka partitions                                                                   |
| Fan-out      | Push on write for normal users, pull on read for celebrities, a hybrid in between                                                                                                           |

The hard part here is concurrency on the write. If the client times out and retries, or two devices submit at once, we can't create two charges. I'd solve it in two layers. First, an idempotency table with a unique constraint on client ID and idempotency key: the first request inserts a row and does the work; any retry hits the constraint and gets the stored response back. Second, the order row carries a version, and every state transition is a conditional update, so two concurrent transitions can't both win. That gives us exactly-once effects on top of at-least-once delivery, which is the only realistic guarantee in a distributed system.

## Step 7. Failure modes, reliability and observability

**Goal:** show you design for failure. Walk each dependency and ask: if this fails or is slow, what happens, and how do we know?

### Checklist

- **Unknown outcome:** a downstream call timed out. Did it succeed? Resolve with idempotent retries plus reconciliation against the source of truth.
- **Retries:** one layer owns retries, capped exponential backoff with jitter, retry budgets so retries can't amplify an outage.
- **Overload:** timeouts on every call, circuit breakers, bulkheads per dependency, load shedding of low-priority traffic first.
- **Data:** replication across zones, backups with tested restore, point-in-time recovery.
- **Deploys:** canary, feature flags, automatic rollback on SLO burn.
- **Observability:** SLOs with error budgets, RED metrics per service, distributed tracing with a correlation ID across every hop, alerts on symptoms not causes.

Let me go through what breaks. The case I worry about most is the unknown outcome: we call the payment processor, it times out, and we don't know if the charge went through. Retrying blindly could double charge, and giving up could lose money. So we retry with the same idempotency key, which the processor honors, and a reconciliation job compares our ledger with the processor's settlement file every hour and flags mismatches. More generally, every call has a timeout, retries live in exactly one layer with jittered backoff, and a circuit breaker stops us from hammering a dependency that's down. For detection, each request carries a correlation ID through every service, and we alert on SLO burn rate, so we page on user impact, not on a single noisy host.

## Step 8. Scale, trade-offs and wrap-up

**Goal:** show judgment. Name what you'd change at 10x and the trade-offs you chose on purpose.

- **10x plan:** where's the first bottleneck? Usually the primary database, then the cache hit rate, then a hot partition.
- **Trade-offs:** consistency versus latency, cost versus availability, build versus buy, simplicity now versus flexibility later.
- **Next steps:** what you'd build in phase two, and what you'd measure first.

To wrap up: the design meets the functional requirements, keeps the no-duplicate-charge invariant through idempotency keys and conditional updates, and stays available through stateless services, replicas and circuit breakers. The deliberate trade-off is that I chose strong consistency on the order write path and accepted a few hundred milliseconds of extra latency there, while everything downstream is eventually consistent. At ten times the load, the first thing to break would be the single write primary, so I'd shard orders by customer ID, which keeps a customer's orders together for the listing query. If I had more time, I'd look at multi-region active-active and the conflict rules it needs. Happy to go deeper on any of those.

## Building blocks reference

| Block                             | Use it when                           | One-line justification to say                                          |
|-----------------------------------|---------------------------------------|------------------------------------------------------------------------|
| CDN                               | Static assets, media, cacheable GETs  | "Moves bytes close to the user and takes load off origin."             |
| Load balancer (L4/L7)             | More than one instance of anything    | "Spreads load and removes unhealthy instances automatically."          |
| API gateway                       | Public APIs                           | "One place for auth, rate limiting, request validation and routing."   |
| Cache (Redis)                     | Read heavy, tolerates short staleness | "Cuts p99 and protects the database; TTL bounds staleness."            |
| Message queue / log (SQS, Kafka)  | Decouple, smooth spikes, fan out      | "The producer doesn't wait on slow consumers, and we can replay."      |
| Outbox                            | State change plus event must agree    | "Same transaction for the row and the event, so they never diverge."   |
| Consistent hashing                | Sharding caches or partitions         | "Adding a node only moves about 1/N of the keys."                      |
| Rate limiter (token bucket)       | Abuse, fairness, cost control         | "Allows bursts up to the bucket size, enforces a steady average."      |
| Bloom filter                      | Cheap "definitely not present" checks | "Avoids a database lookup for most misses."                            |
| Leader election (etcd, ZooKeeper) | One active scheduler or writer        | "Prevents split brain with leases and fencing tokens."                 |
| Saga                              | Multi-service transaction             | "Local transactions with compensations instead of a distributed lock." |
| CQRS                              | Read and write shapes differ a lot    | "Separate read models tuned for queries, fed by events."               |

## Numbers to know

| Operation                             | Approximate time    |
|---------------------------------------|---------------------|
| L1 cache / main memory reference      | 1 ns / 100 ns       |
| Read 1 MB sequentially from memory    | ~10 µs              |
| SSD random read                       | ~100 µs             |
| Round trip in the same data center    | ~0.5 ms             |
| Redis GET over the network            | ~1 ms               |
| Indexed Postgres point read           | 1–5 ms              |
| Cross-region round trip (US–EU)       | ~80–150 ms          |
| LLM call, first token / full response | 300 ms–2 s / 2–20 s |

Seconds per day ≈ 10⁵. 1 million per day ≈ 12 per second. 1 billion per month ≈ 400 per second. One beefy Postgres primary: a few thousand writes per second. One Redis node: ~100,000 operations per second. Availability: 99.9% ≈ 8.8 hours down a year, 99.99% ≈ 53 minutes.

## Worked example: design a payment processing API

Relevant to Adyen and Coinbase. This is the template applied end to end in about the words you'd actually use.

**1. Requirements.**

Merchants call us to authorize, capture and refund card payments. I'll target about a thousand payments per second at peak, p99 under 500 milliseconds for authorization not counting the card network, and four nines of availability. The invariant is that a payment is never charged twice and the ledger always balances. I'll leave fraud scoring and merchant onboarding out of scope, but I'll leave a hook for fraud.

**2. Estimation.**

A thousand per second at peak is maybe two hundred on average, about seventeen million a day. At two kilobytes per payment plus four ledger entries, that's roughly fifty gigabytes a day, about twenty terabytes a year. That's comfortably within a sharded relational store, and I want relational anyway for transactions.

**3. API.** `POST /v1/payments` (Idempotency-Key, amount, currency, card token) returns a payment ID and status. `POST /v1/payments/{id}/capture`, `POST /v1/payments/{id}/refunds`, `GET /v1/payments/{id}`, and webhooks to the merchant on every state change.

**4. Data.** Payment (id, merchant_id, amount, currency, status, version), a status state machine (created → authorized → captured → refunded, or failed), an idempotency table on (merchant_id, key), and a double-entry ledger where every movement writes balanced debit and credit rows.

**5. High level.**

The merchant hits the gateway, then a payment service. The service checks the idempotency table, writes the payment as created along with an outbox row, and calls the acquirer or card network through an adapter with a timeout and a circuit breaker. On the response, it moves the state to authorized with a conditional update and writes ledger entries in the same transaction. The outbox feeds Kafka, which drives merchant webhooks, the reporting store and reconciliation.

**6. Deep dive.**

The two deep dives I'd pick are idempotency and the state machine. Idempotency works as I described: unique key, stored response, replay returns the same result. The state machine only allows legal transitions, each a conditional update on version, so a capture and a refund racing can't both succeed against the same funds. The ledger is append only, so we never update balances in place; we derive them, which gives us a full audit trail.

**7. Failures.**

The critical failure is the acquirer timing out. The payment stays in a pending state, we retry with the same network idempotency reference, and if it's still unknown, an inquiry call or the next settlement file resolves it. Daily reconciliation compares our ledger to the acquirer's settlement and opens a case for any mismatch. We'd page on authorization success rate dropping by acquirer, which also tells us when to fail over to a second acquirer.

**8. Wrap-up.**

The design keeps the no-double-charge invariant with idempotency, a strict state machine and an append-only ledger, and it degrades by routing to a backup acquirer instead of failing. At ten times the scale I'd shard by merchant ID and move reporting fully onto the event stream. Next I'd add the fraud check as a synchronous step with a strict latency budget and a fail-open policy for low-risk merchants.

## Java snippets for deep dives

Only if the interviewer asks you to make a component concrete. Keep them short on the whiteboard.

### Idempotent create with a unique constraint

```java
// Handles POST /v1/payments so that retries with the same key return the original result.
public PaymentResponse createPayment(String merchantId, String idempotencyKey, PaymentRequest req) {
    // 1. Fast path: if this key was already processed, return the stored response.
    Optional<PaymentResponse> existing = idempotencyRepo.find(merchantId, idempotencyKey);
    if (existing.isPresent()) {
        return existing.get();
    }
    return tx.execute(() -> {
        try {
            // 2. Claim the key. The unique constraint on (merchant_id, key) means only one
            //    concurrent request can insert it; the loser gets DuplicateKeyException.
            idempotencyRepo.insertPending(merchantId, idempotencyKey, hash(req));
        } catch (DuplicateKeyException e) {
            // 3. Another request with the same key won the race; return its result
            //    (or 409 "in progress" if it hasn't finished yet).
            return idempotencyRepo.awaitResult(merchantId, idempotencyKey);
        }
        // 4. Do the work and write the outbox event in the same transaction,
        //    so the state change and the event can never disagree.
        Payment p = paymentRepo.insert(Payment.created(merchantId, req));
        outboxRepo.insert(new PaymentCreatedEvent(p.id()));
        PaymentResponse resp = PaymentResponse.from(p);
        // 5. Store the response so future retries replay it exactly.
        idempotencyRepo.complete(merchantId, idempotencyKey, resp);
        return resp;
    });
}
```

### Conditional state transition (optimistic locking)

```java
// Moves a payment from one state to another only if nobody changed it since we read it.
public boolean transition(String paymentId, Status from, Status to, long expectedVersion) {
    // Reject illegal moves up front, e.g. REFUNDED -> CAPTURED.
    if (!from.canMoveTo(to)) {
        throw new IllegalStateException(from + " cannot move to " + to);
    }
    // The WHERE clause is the lock: it matches zero rows if the status or version changed.
    int updated = jdbc.update(
        "UPDATE payment SET status = ?, version = version + 1 " +
        "WHERE id = ? AND status = ? AND version = ?",
        to.name(), paymentId, from.name(), expectedVersion);
    // 1 row means we won; 0 means a concurrent writer got there first, so the caller re-reads.
    return updated == 1;
}
```

### Token bucket rate limiter

```java
// Allows bursts up to 'capacity' while enforcing an average of 'refillPerSecond'.
public final class TokenBucket {
    private final long capacity;          // maximum burst size
    private final double refillPerNano;   // tokens added per nanosecond
    private double tokens;                // tokens currently available
    private long lastRefill;              // timestamp of the last refill, in nanos

    public TokenBucket(long capacity, double refillPerSecond) {
        this.capacity = capacity;
        this.refillPerNano = refillPerSecond / 1_000_000_000.0;
        this.tokens = capacity;           // start full so the first burst is allowed
        this.lastRefill = System.nanoTime();
    }

    // synchronized keeps refill and take atomic for this bucket; in a cluster
    // the same logic runs as a Redis Lua script keyed by client ID.
    public synchronized boolean tryAcquire() {
        long now = System.nanoTime();
        // Add tokens for the time elapsed, but never above capacity.
        tokens = Math.min(capacity, tokens + (now - lastRefill) * refillPerNano);
        lastRefill = now;
        if (tokens >= 1) {
            tokens -= 1;                  // spend one token for this request
            return true;
        }
        return false;                     // caller returns HTTP 429 with Retry-After
    }
}
```

### Consistent hash ring

```java
// Maps keys to nodes so adding or removing a node moves only about 1/N of keys.
public final class ConsistentHashRing {
    private final TreeMap<Long, String> ring = new TreeMap<>(); // hash position -> node
    private final int virtualNodes;                               // replicas per node, smooths load

    public ConsistentHashRing(int virtualNodes) { this.virtualNodes = virtualNodes; }

    public void addNode(String node) {
        // Place each node many times on the ring to avoid uneven slices.
        for (int i = 0; i < virtualNodes; i++) {
            ring.put(hash(node + "#" + i), node);
        }
    }

    public void removeNode(String node) {
        for (int i = 0; i < virtualNodes; i++) {
            ring.remove(hash(node + "#" + i));
        }
    }

    public String nodeFor(String key) {
        if (ring.isEmpty()) throw new IllegalStateException("no nodes");
        // Walk clockwise to the first node at or after the key's position; wrap to the start.
        Map.Entry<Long, String> e = ring.ceilingEntry(hash(key));
        return (e != null ? e : ring.firstEntry()).getValue();
    }

    private static long hash(String s) {
        // Any well-distributed 64-bit hash works; murmur3 is the usual choice in production.
        long h = 1125899906842597L;
        for (int i = 0; i < s.length(); i++) h = 31 * h + s.charAt(i);
        return h;
    }
}
```

## Variant for AI and agent systems

For "design an AI assistant," "design a RAG system" or "design a multi-agent platform," keep the same eight steps and add these. This is where your Expedia work gives you the strongest answers.

| Step             | Add for AI systems                                                                                                                                        |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1\. Requirements | Quality bar and how it's measured, acceptable hallucination risk, which actions need human approval, cost per conversation budget                         |
| 2\. Estimation   | Tokens per turn × turns × QPS gives tokens per second, then cost per day; model latency dominates the p99                                                 |
| 3\. API          | Streaming responses (SSE), typed tool contracts, conversation IDs, a feedback endpoint                                                                    |
| 4\. Data         | Short-term memory (conversation state) separate from long-term memory (preferences, facts), vector index for retrieval, prompt and model versions as data |
| 5\. High level   | Orchestrator (host) plus specialist agents, tool registry, model gateway for routing and fallback, guardrails before and after the model                  |
| 6\. Deep dives   | Tool selection, retrieval quality, prompt injection defenses, state between turns, idempotent tool calls with side effects                                |
| 7\. Failures     | Model timeouts and fallbacks, tool failures mid-plan, bad answers caught by evaluators, tracing per node, tool and model call                             |
| 8\. Trade-offs   | Larger model versus latency and cost, deterministic workflow versus model-chosen tools, offline evaluation gates before release                           |

For AI systems I add one thing to every step: how we know it's good. I'd put an evaluation gate in front of every prompt, model or tool change, with a golden set, deterministic checks for things like format and policy, and calibrated LLM judges for quality, plus absolute floors so a release can't ship if a critical slice regresses. On the platform I built at Expedia, that gate is what let many agent teams ship weekly without breaking each other. Architecturally, I keep the orchestrator thin, treat tools as versioned contracts in a registry, route model calls through a gateway that handles fallbacks and per-team quotas, and keep conversation memory separate from long-term personalization so each can have its own retention and privacy rules.

## Steering phrases and recovery lines

- **Checking in:** "Does this level of detail work, or would you like me to go deeper here?"
- **Parking a topic:** "That's important; I'll note it and come back to it in failure modes so I don't lose the thread."
- **Stating an assumption:** "I'll assume X for now. If that's wrong, the change would be Y."
- **Handling pushback:** "That's a fair point. The trade-off is A versus B. Given the requirement we agreed on, I'd still pick A, but if latency matters more than I assumed, B is better."
- **When you don't know:** "I haven't run that in production, but here's how I'd reason about it from first principles…"
- **When stuck:** "Let me step back to the requirements to see which constraint is driving this."
- **Running out of time:** "In the interest of time, let me summarize the design and the two things I'd do next."

## Common mistakes

- Drawing boxes before agreeing on requirements and numbers.
- Naming technologies without saying why ("I'll use Kafka" with no reason).
- Designing for Google scale when the estimate says one database is fine.
- Spending the whole round on the happy path and never reaching failures.
- Monologuing for ten minutes without checking in.
- Saying "eventually consistent" without saying what the user sees during the gap.
- Retries at every layer, which multiplies load during an outage.
- No wrap-up: always finish with trade-offs and next steps.

## Courses from the article

javinpaul's top five, as ranked in the article (published August 12, 2025). Most links in the article are affiliate links, so treat the rankings as one author's opinion.

1.  **ByteByteGo, System Design Mastery** (Alex Xu). Visual, diagram-heavy, 50+ architectures. Best for building intuition fast.
2.  **Grokking the System Design Interview** (DesignGurus). The original interview-focused course, 15+ problems with step-by-step walkthroughs and a repeatable framework.
3.  **System Design Masterclass** (Udemy). 20+ case studies, lifetime access, inexpensive on sale.
4.  **System Design Interview Prep** (Exponent). Mock interviews with peers and experts. Best for practicing delivery out loud.
5.  **Grokking the Modern System Design Interview** (Educative). Event-driven architecture, CQRS, Kafka and other advanced topics.

Also mentioned: Bugfree.ai and Codemia.io for practice, and the books *System Design Interview* (Alex Xu) and *Designing Data-Intensive Applications* (Martin Kleppmann).

**Suggested use for you:** you already have the depth, so the best return is practicing delivery. Run two or three Exponent-style mock rounds against the prompts in the [Practice Interview Question Bank](Practice%20Interview%20Question%20Bank.md), timing yourself against the cheat sheet above.
