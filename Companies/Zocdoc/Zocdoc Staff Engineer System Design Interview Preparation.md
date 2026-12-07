# Zocdoc: System Design Round

Vinit Asher · Role: **Staff Software Engineer, Appointment Management** (backend scheduling services, APIs and data models; the posting lists C#/.NET, AWS DynamoDB, Lambda, SQS/SNS, Kinesis, and React/TypeScript), from your [hiring manager prep](Zocdoc%20Hiring%20Manager%20Interview%20Preparation.md) for Elizabeth Ford on 3 Nov. You told me this round is **system design**; date and length not stated, so I planned for 45 to 60 minutes. Prepared 4 Dec 2026. Built on the 8 steps in [System Design Master Template](../../General%20Preparation/System%20Design%20Master%20Template.md), in the same format as the [Rippling](../Rippling/Rippling%20Staff%20Engineer%20System%20Design%20Interview%20Preparation.md) and [Adyen](../Adyen/Adyen%20Staff%20Engineer%20System%20Design%20Interview%20Preparation.md) system design preps. Shaded quote blocks are written to be read aloud. Purple blocks are where to bring up AI agents without being asked. Code is Java (Zocdoc uses C#, and the interview is language-agnostic; say so once and move on). **Contents**

1.  [Cram sheet: read this first (10 minutes)](#qr)
2.  [How the round runs, and what a Staff answer sounds like](#round)
3.  [Zocdoc context: facts and lines to drop](#ctx)
4.  [Your opening and the 60-minute plan](#open)
5.  [Design 1: Appointment availability and booking (most likely for your team)](#d1)
6.  [Design 2: Provider and availability search ("dermatologist, in my insurance, near me, this week")](#d2)
7.  [Design 3: Booking platform for AI agents (Care Access Network, MCP server)](#d3)
8.  [Design 4: Reminders, cancellations and waitlist backfill](#d4)
9.  [Shorter prompts: insurance check, provider calendar and inbox, Zo phone assistant, reviews, rate limiter](#short)
10. [The AI layer: where agents fit, and where they must not decide](#ai)
11. [Expedia proof points, mapped to Zocdoc](#proof)
12. [Questions to ask](#qa)
13. [Research: what candidates report, and sources](#research)
14. [Assumptions to check](#verify)

## 1. Cram sheet

The one idea to carry into the room

Zocdoc shows patients slots on calendars it mostly **does not own**. More than 175 EHR and practice management systems are the source of truth for most providers, and the front desk can book the same slot by phone at any moment. So every Zocdoc design question is really: "A slot we display is a promise. How do we keep that promise fresh, commit it exactly once against a system we don't control, and tell the patient the truth when we can't be sure?" Say that early. Every design below falls out of it.

| If they ask…                                  | Your core shape (30 seconds)                                                                                                                                                                                                                               | The invariant you say out loud                                                                                                   |
|-----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| [**Appointment booking (most likely)**](#d1)  | Read path: precomputed availability per provider-day. Write path: short hold with a conditional write, then commit to the source of truth (Zocdoc calendar or EHR adapter), with an idempotency key, a PENDING state and reconciliation. Outbox to events. | One slot, at most one confirmed patient (or at most its capacity). A timeout is "unknown", never "failed" and never "confirmed". |
| [**Provider search**](#d2)                    | Search index for provider attributes (specialty, geo, insurance, language) plus a separate, fast availability store joined at query time. Rank, then hydrate the top 20 with "next available" slots.                                                       | Search can be a little stale; booking always rechecks. Never filter out a provider because of a cache miss.                      |
| [**Agents booking for patients**](#d3)        | Agent registry, OAuth with patient consent, MCP tools (search, availability, hold, book) over the same booking service, quotas per agent and per patient, audit log.                                                                                       | An agent never books without a fresh, scoped patient consent, and agents get no path the patient app doesn't.                    |
| [**Reminders, cancellations, waitlist**](#d4) | Appointment events from the outbox, a durable scheduler (time-bucketed), per-channel senders with dedup keys. A cancellation releases capacity and offers it to the waitlist with a short exclusive hold.                                                  | No reminder for a cancelled appointment; no slot offered to two waitlisted patients at once.                                     |

Ten phrases that sound Staff

1.  "Display freshness and commit correctness are two different requirements."
2.  "Availability is derived data. The appointment is the fact."
3.  "A timeout after commit is an unknown outcome. We go to PENDING and reconcile."
4.  "The idempotency key is bound to the patient and the request body."
5.  "The invariant is capacity per provider interval, not one row per time slot, because practices stack."
6.  "A local lock gives no guarantee if the front desk can book in the EHR."
7.  "Recurring 9 a.m. is a local-time rule, not a UTC timestamp."
8.  "Commit and publish together: transactional outbox, not write then publish."
9.  "Version per entity, so a late event can't overwrite newer state."
10. "I'd segment every metric by integration, because one bad EHR adapter hides in the average."

Numbers to have ready (assumed unless sourced)

- 200,000+ verified providers, 10,000+ insurance plans, 175+ scheduling integrations (HLTH, Nov 2026).
- AI agent traffic doubling about every 10 days since September (HLTH); "nearly 30-fold since July" (Healthcare Dive).
- Assume ~150,000 bookings a day → ~2 per second average, ~20 per second peak (Monday 9 a.m.).
- Assume ~3,000 searches a second at peak, 20 providers each → 60,000 availability lookups a second. Reads beat writes by 1,000 to 1 or more.
- Availability window: 200k providers × 30 days ≈ 6M provider-days × ~1 KB ≈ 6 GB. Fits in a cache cluster.
- Look-to-book for agents may be 50 to 100 times worse than humans. Plan quotas.

## 2. How the round runs, and what a Staff answer sounds like

- **Format reported online.** A 2025 Senior SWE candidate had three virtual onsite rounds: system design, coding and behavioral. Zocdoc's hiring page says interviews are competency based and run on Google Meet or at 568 Broadway. Expect a shared whiteboard (Excalidraw, Miro or Google Drawings). Ask at the start which tool and how long.
- **Likely prompt.** No public report names the exact prompt. For an Appointment Management Staff role, the most likely prompts are "design appointment booking" or "design availability for providers on many calendars." Generic prompts (rate limiter, notifications) are possible; section 9 covers them.
- **What Staff adds over Senior.** You drive the agenda, you state invariants and failure semantics before boxes, you choose and defend two or three deep dives, you name what you'd measure and how you'd roll it out, and you say what you'd ask the team before building.

> "Before I draw anything, can I check two things? How long do we have, and would you like me to drive, or do you have specific areas you want to go deep on? I'll spend about five minutes on requirements, then the API and data model, then the architecture, and I'd like to save at least fifteen minutes for the hard parts, which I think are double booking against external calendars and what happens when a booking call times out."

## 3. Zocdoc context: facts and lines to drop

| Fact                                                                                                                                                                                                                                                                                                                  | Why it matters in the design                                                                                                 | Source                                      |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------|
| Founded 2007 in New York; CEO Oliver Kharraz since 2015; ~900 employees; private, operating profitably at scale.                                                                                                                                                                                                      | A mature marketplace: favour evolution of existing services over rewrites.                                                   | Wikipedia; Built In; Zocdoc news (May 2025) |
| 200,000+ verified providers, 10,000+ insurance plans, 175+ EHR and practice management integrations.                                                                                                                                                                                                                  | The source of truth for most slots is outside Zocdoc. Adapters, sync lag and reconciliation are the core of the problem.     | HLTH, Nov 2026                              |
| **Care Access Network** (Sep 2026): syndicates provider availability to Google Gemini, Amazon Health AI, Yelp, Healthgrades, Blue Shield of California, search engines and insurer directories. Free to join; a one-time fee only for a confirmed new-patient booking.                                                | Bookings arrive from many channels. Billing depends on "confirmed new patient", so confirmation must be exact and auditable. | HIT Consultant, Sep 2026                    |
| **"Welcome agents"** letter (Oct 2026): approved AI agents can search, check availability, verify insurance and book through Zocdoc's AI backend. Agents register and must get patient consent; may not train on, resell or republish data. Kharraz: "welcoming agents the way we are is a bit of a contrarian move." | This is your strongest bridge from Expedia agents to their roadmap (Design 3).                                               | Healthcare Dive, 28 Oct 2026                |
| MCP server used by Instinct, Gemini and Amazon Health AI for search, availability and booking.                                                                                                                                                                                                                        | Tool contracts, scoped auth and idempotent booking tools.                                                                    | HLTH, Nov 2026; HIT Consultant              |
| **Zo** AI phone assistant (May 2025): answers practice calls on the first ring, books into the EHR, resolves up to 70% of scheduling calls without staff, under 3.5 minutes per call; practices pay only per successfully managed appointment.                                                                        | Another writer to the same calendars, and outcome-based billing again needs exact "managed appointment" semantics.           | Zocdoc news, May 2025                       |
| First acquisition: Sohar Health (Oct 2026), insurance verification.                                                                                                                                                                                                                                                   | Real-time eligibility is becoming part of the booking path.                                                                  | Healthcare Dive                             |
| Moved from a monolith to microservices on AWS (2015 to 2017); "some of our early decisions needed to be revisited later."                                                                                                                                                                                             | Shows you read their history. Old, so don't claim current internals.                                                         | AWS Startups blog, Jun 2017                 |

> "What I find interesting about Zocdoc right now is that the booking surface is multiplying. Patients book in the app, through Gemini and Amazon, through Zo on the phone, and the front desk still books directly in the EHR. All of those write to the same few hours of a provider's day. So the backend that decides what's really available, and commits it exactly once, becomes the product. That's the part of the system I'd want to own."

## 4. Your opening and the 60-minute plan

| Minutes  | Step (from your master template)    | What to produce on the board                                          |
|----------|-------------------------------------|-----------------------------------------------------------------------|
| 0 to 6   | 1\. Requirements, 2. Non-functional | Five functional bullets, five non-functional, two explicit non-goals. |
| 6 to 10  | 3\. Estimates                       | Reads vs writes ratio, availability window size, peak booking rate.   |
| 10 to 16 | 4\. API, 5. Data model              | Four endpoints; Appointment, ScheduleRule, SlotLedger, Hold.          |
| 16 to 28 | 6\. High-level architecture         | Read path and write path drawn separately, integrations on the right. |
| 28 to 50 | 7\. Deep dives (pick two or three)  | Double booking; timeout after commit; freshness from EHRs.            |
| 50 to 60 | 8\. Operate and evolve              | Metrics, rollout, failure table, what you'd ask the team.             |

> "Let me restate the problem so I'm sure I've got it. Patients search for a provider, see open times, pick one and book. Providers' calendars mostly live in their own EHR or practice management system, which their staff also write to. My goal is that what we show is fresh enough to be trustworthy, and what we confirm is actually confirmed in the provider's system. I'll treat health data as sensitive throughout, so identifiers in events, no clinical details in logs, and audited access. Does that match what you had in mind?"

## 5. Design 1: Appointment availability and booking

**In plain words:** a patient sees "Tue 10:30" for Dr. Patel and taps Book. We must make sure nobody else (another patient, an AI agent, Zo, or the front desk) gets that same 10:30, write it into Dr. Patel's real calendar system, and tell the patient "confirmed" only when it really is.

### Step 1 and 2: Requirements

> "Functionally, I'll cover five things. One, providers define when they see patients: working hours per location and visit type, blocks, and exceptions, either in Zocdoc or in their own EHR. Two, patients see available slots for a provider over the next few weeks. Three, a patient books a slot, with a visit reason and insurance. Four, patients and practices can cancel and reschedule. Five, every change flows back to the practice's system and to notifications."
>
> "Non-functionally: **correctness on the write path beats everything**, so no double booking beyond a practice's allowed capacity. Booking latency under about two seconds at p99 when the EHR is healthy. Search-side availability fresh within about a minute, and always rechecked at booking. High availability for reads, because search is the front door. And health data handled carefully: least access, audit trails, nothing sensitive in logs or event payloads."
>
> "Out of scope unless you want it: payments, clinical intake forms, and the provider search ranking itself."

Clarifying questions to ask: Is Zocdoc the source of truth for some providers and the EHR for others? Can a slot hold more than one patient (stacking)? Do we need holds while the patient fills in insurance details? Is a pending confirmation acceptable to product?

### Step 3: Estimates (say "I'll assume")

> "I'll assume 200,000 providers, about 150,000 bookings a day, which is only around 2 a second on average and maybe 20 a second at the Monday-morning peak. Reads are the scale problem: if search peaks at 3,000 queries a second and each shows 20 providers, that's 60,000 provider-availability lookups a second, and AI agents are growing that fast. Thirty days of availability is about 6 million provider-days; at roughly a kilobyte each that's 6 gigabytes, so the whole window fits in a cache. The design consequence: **writes are low volume but must be exactly right; reads are high volume and can be slightly stale.** So I'll split them."

### Step 4: API

    GET  /v1/providers/{providerId}/availability?locationId&visitTypeId&from&to
         → { slots: [{ slotId, start, end, tz, source, asOf }], asOf }

    POST /v1/holds                      Idempotency-Key: <uuid>
         { slotId, providerId, visitTypeId, patientId }
         → 201 { holdId, expiresAt }      409 SLOT_TAKEN

    POST /v1/appointments               Idempotency-Key: <uuid>
         { holdId, patientId, insurancePlanId, visitReasonId }
         → 201 { appointmentId, status: CONFIRMED }
         → 202 { appointmentId, status: PENDING }     // EHR outcome unknown, we will tell you
         → 409 SLOT_TAKEN | 422 NOT_ELIGIBLE

    POST /v1/appointments/{id}:cancel   Idempotency-Key   // repeated calls converge
    POST /v1/appointments/{id}:reschedule { newHoldId }
    GET  /v1/appointments/{id}                            // poll PENDING; also pushed by event

> "Two details I care about here. The slot carries an **asOf** timestamp so clients and agents know how fresh it is. And booking can return 202 PENDING. I'd rather design an honest 'we're confirming with your doctor's office' state into the contract on day one than discover later that we've been telling patients 'confirmed' for bookings the EHR rejected."

### Step 5: Data model

| Entity                        | Key fields                                                                                                                                              | Store and key                                                   |
|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| Provider, Location, VisitType | providerId, locationId, timezone (IANA id), visitTypeId, duration, capacity                                                                             | Relational (Aurora/Postgres) or DynamoDB; low write rate        |
| ScheduleRule                  | providerId, locationId, days of week, local start/end (e.g. 09:00 to 12:00), visit types, effective from/to, version                                    | Same store; this is local-time intent, not UTC instants         |
| Block / Exception             | providerId, start/end instant, reason (vacation, surgery)                                                                                               | Same store                                                      |
| **SlotLedger**                | PK providerId#date, SK start#locationId; capacity, booked, held, remaining, version, source, sourceVersion                                              | DynamoDB; the item the conditional write protects               |
| Hold                          | holdId, slot key, patientId, expiresAt (TTL)                                                                                                            | DynamoDB with TTL; also counted in SlotLedger.held              |
| **Appointment**               | appointmentId, patientRef, providerId, locationId, start/end instant, tz, status, source channel (app, agentId, Zo), externalId (EHR), version, history | DynamoDB, PK appointmentId; GSI patientRef, GSI providerId#date |
| IdempotencyRecord             | key + patientId, request hash, status, response, TTL 24h                                                                                                | DynamoDB                                                        |
| Outbox                        | eventId, aggregateId, version, type, payload (ids only)                                                                                                 | Same table transaction as the Appointment, or DynamoDB Streams  |
| Availability (read model)     | providerId#locationId#date → compact slot list + asOf                                                                                                   | Redis / ElastiCache or DAX; rebuilt from events                 |

> "The key modelling decision: **the appointment is the fact, availability is derived.** Availability equals schedule rules, minus blocks, minus booked and held capacity. I keep a SlotLedger row per provider, start time and location with a capacity and a booked count, rather than a unique key on provider plus time, because practices often stack appointments on purpose. The invariant I enforce is booked plus held never exceeds capacity."

### Step 6: High-level architecture

![Appointment booking architecture](zocdoc-staff-engineer-system-design-interview-preparation-assets/diagram-1.svg)

> "I'll draw the read path and the write path separately, because they have opposite requirements."
>
> "**Read path:** the availability API reads a precomputed provider-day record from a cache. A builder service computes it: schedule rules, minus blocks, minus booked and held capacity. It's driven by one change stream that carries both our own appointment changes and changes we ingest from EHRs. Each record has an asOf, and we track lag per integration."
>
> "**Write path:** the booking service first takes a short hold with a conditional write on the SlotLedger, so two Zocdoc users can't both win. Then it commits to the source of truth. If the provider uses the Zocdoc calendar, the ledger write is the commit. If it's an EHR, the integration gateway calls that EHR's adapter, and only when the EHR accepts do we mark the appointment CONFIRMED. The appointment write and its event go in one transaction, and the event fans out to notifications, billing, and back into availability."
>
> "And a **reconciler** runs continuously: it resolves PENDING bookings and compares our view with each EHR's, because event delivery from 175 different systems will have gaps."

### Step 7: Deep dives

### 7a. Preventing double booking (the question you will get)

> "There are two races. The first is between Zocdoc users, including agents and Zo. That one we fully control: a conditional update on the SlotLedger item: 'decrement remaining capacity and increment held, only if remaining is at least one.' DynamoDB evaluates that atomically on one item, so exactly the right number of callers succeed and the rest get SLOT_TAKEN immediately. No distributed lock, no lock service to fail."
>
> "The second race is with the front desk booking the same time directly in the EHR. A lock on our side gives no guarantee there. So it depends on what the EHR offers. If it has an atomic booking API that rejects conflicts, we use it as the final arbiter and treat our hold as an optimisation that cuts collisions. If it doesn't, we can't promise atomicity, so we shorten the window: frequent sync for that integration, recheck immediately before writing, PENDING until the EHR echoes the appointment back, and a clear conflict policy with the practice, usually 'the front desk wins and we rebook the patient with an apology and the next slot.' I'd measure conflict rate per integration, because that tells us which adapters need investment."

### Java: conditional hold on the SlotLedger (AWS SDK v2)

    // Takes a short hold on one slot. Succeeds only if capacity remains.
    // DynamoDB applies the condition and the update atomically within the transaction,
    // so concurrent callers can never push booked + held above capacity.
    public Optional<Hold> tryHold(SlotKey slot, String patientId, Duration ttl) {
        String holdId = UUID.randomUUID().toString();
        Instant expiresAt = clock.instant().plus(ttl);           // e.g. 5 minutes

        TransactWriteItemsRequest tx = TransactWriteItemsRequest.builder()
            .transactItems(
                // 1) Reserve capacity on the ledger item, guarded by the invariant
                TransactWriteItem.builder().update(Update.builder()
                    .tableName("SlotLedger")
                    .key(Map.of(
                        "pk", s(slot.providerId() + "#" + slot.date()),   // provider-day partition
                        "sk", s(slot.start() + "#" + slot.locationId())))
                    // DynamoDB conditions cannot do arithmetic, so we keep a "remaining"
                    // counter (capacity - booked - held) maintained on every write.
                    .updateExpression("SET held = held + :one, remaining = remaining - :one, version = version + :one")
                    .conditionExpression("attribute_exists(pk) AND remaining >= :one")
                    .expressionAttributeValues(Map.of(":one", n(1)))
                    .build()).build(),
                // 2) Record the hold itself, with a TTL so abandoned holds disappear
                TransactWriteItem.builder().put(Put.builder()
                    .tableName("Holds")
                    .item(Map.of(
                        "holdId", s(holdId),
                        "slotPk", s(slot.providerId() + "#" + slot.date()),
                        "slotSk", s(slot.start() + "#" + slot.locationId()),
                        "patientId", s(patientId),
                        "expiresAt", n(expiresAt.getEpochSecond())))      // DynamoDB TTL attribute
                    .conditionExpression("attribute_not_exists(holdId)")
                    .build()).build())
            .build();
        try {
            dynamo.transactWriteItems(tx);
            return Optional.of(new Hold(holdId, slot, patientId, expiresAt));
        } catch (TransactionCanceledException e) {
            // Condition failed: the slot is full (or vanished). Caller returns 409 SLOT_TAKEN.
            return Optional.empty();
        }
    }
    // Note: DynamoDB TTL deletion is lazy (can lag), so a sweeper also releases
    // expired holds: it decrements "held" with a condition on the hold still existing.
    // Readers treat a hold past expiresAt as released even before it is deleted.

### 7b. The booking state machine, idempotency and timeout after commit

> "Here's the failure I'd design for first. We send the booking to the EHR, it commits, and our call times out. If we report failure, the patient retries and gets two appointments, or books elsewhere and no-shows. If we report success and it actually failed, the patient shows up to no appointment. Both are bad. So **a timeout is an unknown outcome**. The appointment goes to PENDING, the patient sees 'we're confirming with the office', and the reconciler resolves it by looking up the booking in the EHR using our correlation id, before anything retries a possibly committed write."
>
> "Idempotency covers the client side. The Idempotency-Key is stored with the patient id and a hash of the request body. A retry with the same key returns the original result. The same key with a different body is rejected, so a buggy client or agent can't reuse a key to book something else."

    HELD ──book──▶ COMMITTING ──EHR ok──▶ CONFIRMED ──cancel──▶ CANCELLED
      │                │  └──EHR rejects──▶ FAILED (release hold, offer next slot)
      │                └──timeout / 5xx──▶ PENDING ──reconciler finds it──▶ CONFIRMED
      │                                       └──reconciler: not found after N checks──▶ FAILED
      └──TTL──▶ EXPIRED (capacity released)

### Java: booking orchestration with idempotency, outbox and PENDING

    public BookingResult book(BookRequest req, String idemKey) {
        // 1) Idempotency: same key + same patient + same body returns the stored result.
        String reqHash = sha256(canonicalJson(req));
        IdempotencyRecord prior = idempotency.findOrStart(idemKey, req.patientId(), reqHash);
        if (prior.isCompleted()) return prior.result();                 // safe replay
        if (!prior.requestHash().equals(reqHash))
            throw new ConflictException("Idempotency-Key reused with a different request");

        Hold hold = holds.require(req.holdId(), req.patientId());       // must be ours and unexpired
        Appointment appt = Appointment.newCommitting(hold, req, clock.instant());

        // 2) Persist COMMITTING + outbox event in ONE transaction before calling the EHR,
        //    so a crash after the external call still leaves a record the reconciler can find.
        store.transact(appt, Outbox.of("AppointmentCommitting", appt));

        // 3) Commit to the source of truth. The correlation id lets us look it up later.
        CommitOutcome outcome;
        try {
            outcome = sourceOfTruth(appt.providerId())                   // Zocdoc calendar or EHR adapter
                .book(appt.toExternalRequest(), appt.appointmentId(), Duration.ofSeconds(8));
        } catch (TimeoutException | TransientIntegrationException e) {
            outcome = CommitOutcome.unknown();                           // NOT a failure
        }

        // 4) Move to the next state with a version check (optimistic concurrency),
        //    and write the matching event in the same transaction (transactional outbox).
        Appointment next = switch (outcome.kind()) {
            case ACCEPTED -> appt.confirm(outcome.externalId());         // ledger: held-1, booked+1
            case REJECTED -> appt.fail(outcome.reason());                // ledger: held-1
            case UNKNOWN  -> appt.pending();                             // keep the hold; reconciler decides
        };
        store.transactWithVersion(next, appt.version(), Outbox.of(next.eventType(), next));

        BookingResult result = BookingResult.from(next);                 // 201, 202 or 409/422
        idempotency.complete(idemKey, result);
        return result;
    }

### Java: reconciler for PENDING bookings

    // Runs every few seconds per integration. Never blindly re-sends a booking:
    // it first asks the EHR whether our correlation id already exists.
    @Scheduled(fixedDelay = 5_000)
    public void resolvePending() {
        for (Appointment a : store.findPendingOlderThan(Duration.ofSeconds(10), 500)) {
            SourceOfTruth src = sourceOfTruth(a.providerId());
            Optional<ExternalAppointment> found = src.findByCorrelationId(a.appointmentId());

            if (found.isPresent()) {
                store.transition(a, a.confirm(found.get().id()));        // it committed after all
            } else if (a.reconcileAttempts() < 3 && src.supportsIdempotentBook()) {
                src.book(a.toExternalRequest(), a.appointmentId(), Duration.ofSeconds(8)); // safe retry
                store.incrementAttempts(a);
            } else if (a.age(clock).compareTo(Duration.ofMinutes(5)) > 0) {
                store.transition(a, a.fail("UNCONFIRMED"));              // release hold, notify patient
                alerts.count("booking.unconfirmed", a.integrationId());  // per-integration signal
            }
        }
    }

### 7c. Keeping availability fresh from 175+ systems

> "Integrations differ, so the ingest layer has three modes behind one interface: webhooks or HL7/FHIR feeds where the EHR pushes changes, polling with a cursor where it doesn't, and an on-premise agent for practice systems inside a clinic's network. Each change becomes a normalised event with the source's own version or sequence, and the builder applies it only if it's newer than what it has. That way a late or duplicated event can't resurrect a cancelled slot."
>
> "I'd set a freshness budget per integration and watch lag against it. When an integration is too stale, product decides what we show: recheck on click, show fewer slots, or hide them. And I'd measure 'slot rejected at booking because it was stale' separately from genuine contention, because the first is our bug and the second is just a popular doctor."
>
> "For hot providers I'd also do a just-in-time recheck: when a patient opens the booking sheet, we fetch that provider-day from the EHR if our copy is older than, say, 60 seconds."

### Java: apply a change only if it is newer (out-of-order and duplicate safe)

    // Consumer of the change stream. Kinesis/SQS give at-least-once delivery and
    // only per-shard ordering, so the consumer must be idempotent and version-aware.
    public void onSlotChanged(SlotChangedEvent e) {
        if (processed.seen(e.eventId())) return;                      // duplicate delivery
        try {
            dynamo.updateItem(UpdateItemRequest.builder()
                .tableName("SlotLedger")
                .key(e.ledgerKey())
                // remaining = (capacity - booked) - held; SET supports simple + and - arithmetic.
                .updateExpression("SET booked = :b, capacity = :c, remaining = :free - held, sourceVersion = :v")
                // Only move forward: an older source version is ignored, not applied.
                .conditionExpression("attribute_not_exists(sourceVersion) OR sourceVersion < :v")
                .expressionAttributeValues(Map.of(
                    ":b", n(e.booked()), ":c", n(e.capacity()),
                    ":free", n(e.capacity() - e.booked()), ":v", n(e.sourceVersion())))
                .build());
            availabilityBuilder.invalidate(e.providerId(), e.date());   // rebuild that provider-day
        } catch (ConditionalCheckFailedException stale) {
            metrics.increment("ingest.stale_event", e.integrationId());   // expected occasionally
        }
        processed.mark(e.eventId());
    }

### 7d. Computing slots: time zones, buffers and stacking

> "Schedule rules are stored as local intent: 'Tuesdays, 9 to 12, America/New_York, 20-minute new-patient visits.' I expand them to instants for a given date using the location's zone, which handles daylight saving correctly: on the spring-forward day a 2:30 a.m. slot doesn't exist, and on fall-back there are two 1:30s. Then I subtract blocks and full slots. Expanding rules is pure and deterministic, so it's easy to test with a table of tricky dates, and easy to compare old and new rule engines side by side before a rollout."

### Java: expand rules into bookable slots (pure function)

    // Expands one provider's rules for one local date into bookable slots.
    // Pure and deterministic: no I/O, so it is easy to test across DST transitions.
    public List<Slot> slotsFor(LocalDate date, List<ScheduleRule> rules,
                               List<Interval> blocks, Map<Instant, LedgerRow> ledger, ZoneId zone) {
        List<Slot> out = new ArrayList<>();
        for (ScheduleRule r : rules) {
            if (!r.appliesOn(date)) continue;                            // day of week + effective dates
            // Local intent → real instants. atZone() resolves DST gaps/overlaps by the
            // java.time rules (gap: shifted later; overlap: earlier offset).
            ZonedDateTime cursor = date.atTime(r.localStart()).atZone(zone);
            ZonedDateTime end    = date.atTime(r.localEnd()).atZone(zone);
            Duration step = r.duration().plus(r.buffer());               // visit length + cleanup buffer

            while (!cursor.plus(r.duration()).isAfter(end)) {
                Interval candidate = new Interval(cursor.toInstant(), cursor.plus(r.duration()).toInstant());
                boolean blocked = blocks.stream().anyMatch(b -> b.overlaps(candidate));
                LedgerRow row = ledger.get(candidate.start());
                int capacity = r.capacity();                              // >1 when the practice stacks
                int used = row == null ? 0 : row.booked() + row.activeHolds(clock.instant());
                if (!blocked && used < capacity) {
                    out.add(new Slot(candidate, r.visitTypeIds(), capacity - used));
                }
                cursor = cursor.plus(step);
            }
        }
        out.sort(Comparator.comparing(s -> s.interval().start()));
        return out;
    }

### 7e. Cancel and reschedule

> "Cancel is idempotent: a second cancel returns the same result. It releases capacity through the same ledger update, emits AppointmentCancelled, and that event both rebuilds availability and triggers the waitlist. Reschedule is the subtle one: I take the new hold first, commit the new appointment, and only then cancel the old one. If the EHR supports an atomic move, I use that. If the new booking fails, the patient keeps the original. If the cancel of the old one fails, the reconciler retries it, and in the meantime the patient sees the new time, because that's the one they asked for. What I won't do is cancel first and hope the rebook works."

### Step 8: Operate and evolve

| Failure                  | What the patient sees                                                              | What the system does                                                                                             |
|--------------------------|------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| EHR adapter down         | Slots for that practice shown as "request" or hidden; existing bookings unaffected | Circuit breaker per integration; queue booking requests as PENDING if product accepts; alert integration on-call |
| Timeout after EHR commit | "Confirming with the office" then a push or email                                  | PENDING → reconciler lookup by correlation id                                                                    |
| Front desk took the slot | "That time was just taken" plus next three alternatives                            | 409 from EHR; release hold; count conflict per integration                                                       |
| Change stream lag        | Nothing visible if within budget                                                   | Freshness SLO per integration; just-in-time recheck on click                                                     |
| Cache cluster loss       | Slightly slower search                                                             | Rebuild from SlotLedger plus rules; read-through on miss; never treat a miss as "no availability"                |
| Bad rule-engine deploy   | Wrong slots                                                                        | Shadow-compute old vs new rules, diff before switching; feature flag per practice cohort                         |

> "What I'd measure, segmented by channel and by integration: booking success rate and reasons for failure; stale-slot rejection rate; PENDING count and age; double-booking incidents, which should be zero for Zocdoc-native calendars; availability lag p99; and look-to-book ratio per channel, which matters a lot now that agents are a channel. For rollout, I'd move one integration at a time, starting with the Zocdoc-native calendar where we own the truth, then the top EHR by booking volume."

## 6. Design 2: Provider and availability search

**In plain words:** "Find me a dermatologist who takes Aetna PPO, within 5 miles of 10001, who can see me this week, and show me their open times." Two very different questions hide in there: *who matches* (slow-changing attributes) and *who is free* (fast-changing).

> "I'd split it the same way as booking. Provider attributes, which are specialty, location, accepted insurance plans, languages, ratings and visit types, change slowly, so they live in a search index like OpenSearch, with a geo field and an insurance filter. Availability changes by the second, so it stays in the availability cache from Design 1, not in the index."
>
> "A query runs in two phases. Phase one: the index filters by specialty, geo distance and insurance, and returns maybe the top 200 candidates with a relevance score. Phase two: we batch-fetch 'next available' and the day's slot summary for those candidates from the cache, in one multi-get, then re-rank with availability as a feature, because a great match with nothing open for six weeks isn't a great result. We hydrate full slot lists only for the first page."
>
> "To make 'available this week' a cheap filter, I'd also write a small derived field back into the index: the provider's next-available date per visit type, refreshed from the availability stream with a little debounce. It's allowed to be a few minutes stale because the second phase corrects it."
>
> "Insurance is its own hard problem: 10,000-plus plans, and 'accepts Aetna' isn't enough, it's plan and network specific. I'd model a canonical plan id per carrier plan, map each provider's accepted list onto it, and keep the patient's real-time eligibility check, which the Sohar acquisition points at, on the booking path rather than in search, because it's slower and costs money per call."

| Concern                                         | Choice                                                                                                                               |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Hot spots (popular providers, big-city queries) | Cache whole result pages for common query shapes for 30 seconds; availability cache replicas; request coalescing.                    |
| Cache miss on availability                      | Show the provider with "view times" instead of excluding them. Never filter on a miss.                                               |
| Index updates                                   | Provider changes via CDC into the index; bulk reindex with an alias swap for schema changes.                                         |
| Ranking experiments                             | Features logged at serve time; offline replay before online A/B, the same evaluation discipline as your Expedia comparison pipeline. |

### Java: phase two, join candidates with availability and re-rank

    // Phase 2 of search: the index already filtered by specialty, geo and insurance.
    // Here we attach availability in ONE batched read and re-rank.
    public List<SearchHit> rankWithAvailability(List<Candidate> candidates, LocalDate from, int days) {
        // Batch get: one network round trip for up to ~200 provider-day keys.
        Map<String, AvailabilitySummary> avail = availabilityCache.multiGet(
            candidates.stream().map(c -> c.providerId() + "#" + from).toList());

        return candidates.stream()
            .map(c -> {
                AvailabilitySummary a = avail.get(c.providerId() + "#" + from);
                // Unknown availability is NOT "no availability": keep the provider, mark it.
                double soonScore = (a == null) ? 0.5
                    : a.nextAvailable() == null ? 0.0
                    : 1.0 / (1 + ChronoUnit.DAYS.between(from, a.nextAvailable()));
                double score = 0.6 * c.relevance() + 0.3 * soonScore + 0.1 * c.qualityScore();
                return new SearchHit(c, a, score);
            })
            .sorted(Comparator.comparingDouble(SearchHit::score).reversed())
            .limit(20)                                                  // first page only
            .toList();
    }

## 7. Design 3: Booking platform for AI agents

This is Zocdoc's newest bet (the "welcome agents" letter, MCP server, Gemini, Amazon Health AI, Instinct) and the place your Expedia agent work is most relevant. If the interviewer gives you a free choice of extension, steer here.

> "If I were designing the agent channel, I'd start from one principle: **agents get exactly the same booking guarantees as the app, through the same booking service, with no special back door.** What's new is identity, consent, quotas and audit."
>
> "**Identity:** each agent operator registers and gets client credentials. **Consent:** the patient authorises the agent through an OAuth flow with narrow scopes, for example 'search and hold' versus 'book and cancel', and the token carries the patient id, the agent id and an expiry. The booking tool requires a fresh confirmation step, matching the letter's 'check in with the patient before final decisions.'"
>
> "**Tools:** the MCP server exposes search_providers, get_availability, create_hold, book_appointment and cancel_appointment. Each tool has a strict JSON schema, returns machine-readable error codes such as SLOT_TAKEN with alternatives, and every write tool requires an idempotency key, because agents retry far more than humans and a model may call the same tool twice."
>
> "**Quotas:** agents can generate enormous read volume, and traffic is doubling every ten days or so. I'd set token buckets per agent and per patient, serve agent reads from the same cache, and track look-to-book per agent. A hold per patient per provider at a time stops an agent from hoarding slots."
>
> "**Trust and audit:** every tool call is logged with agent, patient, consent id and outcome, without clinical content. That supports the data-use terms, billing for confirmed new-patient bookings, and investigations if an agent misbehaves. I'd also run an evaluation suite against each new agent integration before it goes live: simulated patients, wrong-slot attempts, double calls, consent expiry. That's exactly the simulated-conversation comparison I built at Expedia."

![Agent booking platform](zocdoc-staff-engineer-system-design-interview-preparation-assets/diagram-2.svg)

### Java: guard for an agent's book_appointment tool call

    // Every agent write passes these checks before reaching the shared booking service.
    public ToolResult bookAppointmentTool(AgentContext ctx, BookArgs args) {
        // 1) Consent: token must belong to this patient, include the "book" scope, and be unexpired.
        Consent consent = consents.verify(ctx.accessToken());
        if (!consent.patientId().equals(args.patientId()) || !consent.hasScope("appointments:book"))
            return ToolResult.error("CONSENT_REQUIRED", "Ask the patient to approve booking.");

        // 2) Quotas: per agent (protect the platform) and per patient (stop slot hoarding).
        if (!rateLimiter.tryAcquire("agent:" + ctx.agentId(), 1)
            || !rateLimiter.tryAcquire("patient:" + args.patientId() + ":book", 1))
            return ToolResult.error("RATE_LIMITED", "Retry after " + rateLimiter.retryAfter(ctx.agentId()));

        // 3) Idempotency key is mandatory for agents: models may repeat a tool call.
        if (args.idempotencyKey() == null)
            return ToolResult.error("IDEMPOTENCY_KEY_REQUIRED", "Provide a unique key per intended booking.");

        // 4) Same path as the app. The channel is recorded for billing and analytics.
        BookingResult r = bookingService.book(args.toBookRequest(Channel.agent(ctx.agentId())),
                                              args.idempotencyKey());

        // 5) Audit without clinical content: ids, outcome, consent id, timestamps.
        audit.record(ctx.agentId(), args.patientId(), consent.id(), "book", r.status());

        // 6) Machine-readable result so the agent can recover (e.g. offer alternatives).
        return switch (r.status()) {
            case CONFIRMED -> ToolResult.ok(r.appointmentSummary());
            case PENDING   -> ToolResult.ok(r.appointmentSummary(), "Tell the patient it is being confirmed.");
            case SLOT_TAKEN -> ToolResult.error("SLOT_TAKEN", "Alternatives: " + r.alternatives());
            default        -> ToolResult.error(r.status().name(), r.message());
        };
    }

## 8. Design 4: Reminders, cancellations and waitlist backfill

> "No-shows and late cancellations are expensive for practices, so reminders and backfill are high value. Appointment events from the outbox feed a reminder scheduler. I'd store reminders in time buckets, say one partition per minute, and a worker scans the current bucket. On send, it re-reads the appointment, so a reminder for a cancelled or moved appointment is dropped rather than sent. Each message has a dedup key of appointment id, reminder type and version, so retries never double-text a patient."
>
> "Patients confirm or cancel from the reminder. A cancellation releases capacity and publishes SlotFreed. The waitlist service picks the best-matching waitlisted patients, by visit type, insurance and time preference, and offers the slot to **one at a time** with a short exclusive hold, say ten minutes, using the same hold mechanism as booking. If they don't take it, the hold expires and we offer it to the next. Offering to many at once and letting the first click win is simpler, but it disappoints everyone else; I'd ask product which experience they want."
>
> "Channels go through SNS and per-channel SQS queues, so an SMS provider outage doesn't block email or push, and we respect quiet hours in the patient's time zone."

### Java: send a reminder only if it is still true

    // Reminder worker: the stored reminder is a hint; the appointment is the truth.
    public void sendDue(Reminder r) {
        Appointment a = appointments.get(r.appointmentId());
        // Drop stale reminders: cancelled, rescheduled (version changed) or already past.
        if (a.status() != Status.CONFIRMED || a.version() != r.appointmentVersion()
            || a.start().isBefore(clock.instant())) {
            reminders.markSkipped(r);
            return;
        }
        // Quiet hours are evaluated in the patient's zone, not UTC.
        if (quietHours.contains(clock.instant(), r.patientZone())) {
            reminders.reschedule(r, quietHours.nextAllowed(r.patientZone()));
            return;
        }
        // Dedup key makes the provider call safe to retry (at-least-once queue).
        String dedupKey = a.appointmentId() + ":" + r.type() + ":" + a.version();
        sender.send(r.channel(), r.patientContactRef(), templates.render(r.type(), a), dedupKey);
        reminders.markSent(r);
    }

## 9. Shorter prompts: two minutes each

### Real-time insurance eligibility check

> "Eligibility calls go to clearinghouses or payers, are slow and cost money. I'd call it asynchronously after the hold, cache results per patient and plan for a day, set a strict timeout, and never block a booking on it unless the practice requires it; instead show 'we'll verify your coverage' and flag the appointment for the practice. Results are sensitive, so they're stored encrypted with tight access and a retention limit."

### Provider calendar and inbox (the practice side)

> "The practice UI needs a live view of the day and an inbox of new, changed and pending bookings. I'd serve the calendar from the Appointment GSI by provider and date, push updates over WebSockets or server-sent events from the same change stream, and make inbox items idempotent tasks with states: new, acknowledged, actioned. Bulk actions, like blocking a whole afternoon, become one rule change, and the system computes which existing appointments conflict and puts them in the inbox, rather than silently cancelling them."

### Zo, the AI phone assistant

> "Telephony and speech-to-text feed a conversation agent with a small set of tools, the same as the MCP tools: find patient, check availability, hold, book, cancel, hand off to staff. The model handles language; the booking service makes every decision. I'd put hard limits on the agent: it can only offer slots the service returned in this call, it must read back the time and confirm before booking, and anything outside scope, clinical questions especially, goes to a human. Zo is billed per successfully managed appointment, so 'managed' needs a precise, auditable definition, which is the same evaluation-contract problem I solved at Expedia."

### Reviews and ratings

> "Only verified patients who had a completed appointment can review, so the review is linked to an appointment id. Submission goes through moderation, automated plus human for flagged content, before publishing. Aggregates per provider are computed incrementally and written to the search index. Writes are tiny; the work is trust and moderation."

### Rate limiter (generic, but relevant to agents)

> "Token bucket per key in Redis, updated atomically with a Lua script, keys like agent id, patient id, and IP. Local in-memory buckets in front for very hot keys, with a small allowance to tolerate drift. Return 429 with Retry-After. Limits are configured per agent tier, and I'd fail open for reads and fail closed for booking writes if Redis is unavailable."

### Java: in-memory token bucket (the local layer)

    // Simple thread-safe token bucket. Used as the local first layer; the
    // authoritative shared count lives in Redis for limits across instances.
    public final class TokenBucket {
        private final long capacity;          // max burst
        private final double refillPerNano;   // steady rate
        private double tokens;
        private long lastRefill;

        public TokenBucket(long capacity, long perSecond) {
            this.capacity = capacity;
            this.refillPerNano = perSecond / 1_000_000_000.0;
            this.tokens = capacity;
            this.lastRefill = System.nanoTime();
        }

        public synchronized boolean tryAcquire(int n) {
            long now = System.nanoTime();
            // Refill based on elapsed time, capped at capacity.
            tokens = Math.min(capacity, tokens + (now - lastRefill) * refillPerNano);
            lastRefill = now;
            if (tokens >= n) { tokens -= n; return true; }
            return false;                     // caller returns 429 with Retry-After
        }
    }

## 10. The AI layer: where agents fit, and where they must not decide

> "My view, from building agents at Expedia, is that the model should own **understanding**, and the backend should own **decisions**. A patient saying 'something after work next week near my office, I have Cigna' is a perfect job for a model: turn that into structured search parameters. Whether 5:40 on Thursday is truly free, whether Cigna is accepted, and whether the booking committed: those are service decisions with explicit contracts. The agent can only offer what the service returned in this turn, and it reads back before it books."
>
> "The second lesson I'd bring is evaluation. When we changed how our travel agent chose tools, I built a pipeline that ran the old and new versions on the same simulated conversations and compared task completion. For Zocdoc, I'd do the same for every agent channel: simulated patients with tricky cases like timezone confusion, a slot taken mid-conversation, consent expiry and duplicate tool calls, and a release gate where a missing result is never a pass."

## 11. Expedia proof points, mapped to Zocdoc

| When they probe…                   | Your story                                                                                                                                                                                | Bridge line                                                                             |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| Stale state / freshness            | Stale hotel context: recommendations reused a hotel after the traveler changed it; traced in agent traces; fixed to use the latest confirmed selection plus a transition regression test. | "Same shape as a stale slot: the view must never outrank the latest confirmed fact."    |
| Shared platform with many teams    | Configuration Service across conversation, communication and contact-center domains.                                                                                                      | "175 integrations is the same problem: one contract, many adapters, conformance tests." |
| Safe rollout of a behaviour change | Side-by-side comparison pipeline for the tool-selection change; gradual rollout.                                                                                                          | "Shadow-compute old and new rule engines and diff before switching."                    |
| Cross-team disagreement            | Personalization: per-turn retrieval vs load at start with periodic refresh, resolved with a customer scenario.                                                                            | "Freshness budgets per integration are the same conversation."                          |
| Decision you revisited             | Evaluation platform: Kubernetes and Spark, then a Python-native SDK teams own.                                                                                                            | "Zocdoc revisited early microservice decisions too; I design to be revisited."          |
| Fairness / quotas                  | AI gateway fairness pushback and client concurrency gate.                                                                                                                                 | "Per-agent and per-patient quotas for the agent channel."                               |

Keep "I" and "we" separate as in your hiring manager prep: you led the investigation of the stale hotel bug; teammates owned the fix and rollout.

## 12. Questions to ask (pick two)

- "For booking against EHRs, which integrations give you an atomic booking API, and which ones force you into pending and reconcile? Where do conflicts actually come from today?"
- "With agent traffic growing that fast, has look-to-book changed how you think about availability reads and caching?"
- "How do you test scheduling-rule changes today: replaying production, shadow computation, or mostly unit tests?"
- "What's the hardest design decision Appointment Management will make in the next year?"

## 13. Research: what candidates report, and sources

| Report                        | Detail                                                                                                                                      | Source                 |
|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|------------------------|
| Senior SWE, Aug 2025, 2 weeks | Recruiter, hiring manager, 45-minute product-spec coding (to-do list), then virtual onsite of system design, coding and behavioral.         | Glassdoor (Senior SWE) |
| Senior SWE, Oct 2025          | Recruiter, React technical screen, hiring manager behavioral, onsite. "How would you handle a breaking change to a library for developers?" | Glassdoor              |
| Senior SWE, Nov 2025, Chicago | HM past projects, then HackerRank: one easy, one medium (duplicates in rows and columns).                                                   | Glassdoor              |
| Official                      | Competency based (Korn Ferry), STAR or CAR, 3 to 5 minutes per answer; technical interview for tech roles; Google Meet or 568 Broadway.     | Zocdoc "How we hire"   |

No public report gives the exact system design prompt for this team. Sources: [Healthcare Dive, Zocdoc invites AI agents (28 Oct 2026)](https://www.healthcaredive.com/news/zocdoc-invites-ai-agents-to-book-appointments-on-behalf-of-patients/873035/) · [HIT Consultant, Care Access Network (22 Sep 2026)](https://hitconsultant.net/2026/09/22/zocdoc-care-access-network-syndicated-provider-booking-gemini-amazon-health-ai/) · [HLTH, Instinct integration (Nov 2026)](https://hlth.com/insights/news/zocdoc-integrates-real-time-appointment-booking-into-instinct) · [Zocdoc, Zo launch (May 2025)](https://www.zocdoc.com/about/news/zocdoc-launches-zo-by-zocdoc-an-ai-phone-assistant-that-vanquishes-hold-times-and-maximizes-appointment-scheduling/) · [Zocdoc, How we hire](https://www.zocdoc.com/about/how-we-hire/) · [Glassdoor, Senior SWE reports](https://www.glassdoor.co.nz/Interview/Zocdoc-Senior-Software-Engineer-Interview-Questions-EI_IE250247.0,6_KO7,31.htm) · [AWS Startups, monolith to microservices (2017)](https://aws.amazon.com/blogs/startups/from-monoliths-to-microservices-at-zocdoc) · [Wikipedia](https://en.wikipedia.org/wiki/Zocdoc) · [Built In posting (since removed)](https://builtin.com/job/staff-software-engineer-appointment-management/7470787).

## 14. Assumptions to check

- **Round details.** You said system design; length, tool and interviewer aren't known. Ask at the start.
- **All scale numbers** except providers, plans and integrations are my estimates. Say "I'll assume" every time.
- **Internal design.** Zocdoc's real architecture isn't public beyond the 2017 microservices post and the posting's stack. Everything here is "how I'd do it", not "how you do it."
- **Agent growth figure.** Some outlets say agent bookings double "every 12 days"; the source I could read (HLTH) says traffic doubles "approximately every 10 days." Say "roughly every ten days."
- **Stack.** You'd code in Java here; the team uses C#/.NET. If asked, say the concepts map directly and you'd follow team conventions.
