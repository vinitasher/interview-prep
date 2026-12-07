# Headway AI Coding Interview Preparation

Staff Software Engineer, Journeys · prepared 3 Dec 2026 · Java solutions, read-aloud scripts, AI pairing playbook

**Contents**

1.  [The short version](#1-the-short-version)
2.  [What the AI coding round looks like](#2-what-the-ai-coding-round-looks-like)
3.  [What the Journeys team does](#3-what-the-journeys-team-does)
4.  [The language question](#4-the-language-question)
5.  [The 60-minute game plan](#5-the-60-minute-game-plan)
6.  [Working with the AI on camera](#6-working-with-the-ai-on-camera)
7.  [Traps candidates hit](#7-traps-candidates-hit)
8.  [Reading a Python/FastAPI codebase fast](#8-reading-a-pythonfastapi-codebase-fast)
9.  [Likely problems with Java solutions](#9-likely-problems-with-java-solutions)
    1.  [P1. Eligibility status shows “passed” when the latest check failed](#p1-eligibility-status-shows-passed-when-the-latest-check-failed-reported-jul-2026-ai-assisted-debugging-round)
    2.  [P2. Some appointment statuses are wrong, then “optimize the queries”](#p2-some-appointment-statuses-are-wrong-then-optimize-the-queries-reported-nov-2026-ai-coding-round-follow-up-not-announced-up-front)
    3.  [P3. Dual rate limiter middleware (global 100/min and per-domain 3/s)](#p3-dual-rate-limiter-middleware-global-100min-and-per-domain-3s-reported-jul-2026-onsite-coding-also-in-the-prachub-question-bank)
    4.  [P4. First available slot between 8 AM and 5 PM](#p4-first-available-slot-between-8-am-and-5-pm-reported-technical-screen-prachub-question-bank)
    5.  [P5. Journeys: the send decision gate (dedupe, opt-out, cap, quiet hours)](#p5-journeys-the-send-decision-gate-dedupe-opt-out-cap-quiet-hours-inferred-from-the-journeys-posting-decision-engine-channel-orchestration)
    6.  [P6. Journeys: unified message ledger from out-of-order webhooks](#p6-journeys-unified-message-ledger-from-out-of-order-webhooks-inferred-the-posting-says-the-role-owns-the-unified-message-ledger)
    7.  [P7. Journeys: deterministic A/B assignment](#p7-journeys-deterministic-ab-assignment-inferred-experimentation-layer-in-the-posting)
    8.  [P8. Journeys: guardrails for LLM-personalized messages](#p8-journeys-guardrails-for-llm-personalized-messages-inferred-posting-take-llm-personalization-from-concept-to-production)
    9.  [P9. Journeys: retry with backoff, then fall back to the next channel](#p9-journeys-retry-with-backoff-then-fall-back-to-the-next-channel-inferred-channel-orchestration-multi-vendor-delivery)
10. [Read-aloud scripts](#10-read-aloud-scripts)
11. [Questions to ask](#11-questions-to-ask)
12. [Practice plan before the interview](#12-practice-plan-before-the-interview)
13. [Details filled in](#13-details-filled-in)
14. [Sources](#14-sources)

## 1. The short version

- This is not a LeetCode round. Two 2026 candidate reports describe Headway’s AI round as an **existing full-stack codebase with a bug**: you explore, reproduce, find the root cause, fix, then get a follow-up you were not told about (one was “optimize the appointment queries”).
- **AI agents are allowed.** One report names Codex CLI inside a CodeSignal web IDE. The graders are watching *how* you drive the AI: your questions, your hypotheses, whether you verify what it produces.
- **The codebase is Python (FastAPI, SQLAlchemy) and TypeScript (React).** You will read Python, but the AI can write most of it. Your value is judgment, not typing.
- **The Journeys team is Headway’s communications platform** (email, SMS, push), not patient onboarding flows. It owns the decision engine, experimentation, channel orchestration, the message ledger and LLM personalization. Bring that vocabulary into the round.
- **The two candidates who wrote about it struggled for the same reasons:** they did not ask enough questions, did not read the code carefully before trusting the AI, and were rusty in Python. All three are fixable tonight.

## 2. What the AI coding round looks like

| Source                         | When               | What happened                                                                                                                                                                                                                                                                    | Tools and setup                                                                                                                               |
|--------------------------------|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| PracHub report, onsite         | Interview Jul 2026 | AI-assisted **debugging**: insurance eligibility status cached on the record shows “passed” when the latest lookup did not succeed. Understand the code, reproduce, root-cause, fix. About 45 to 50 minutes of coding; the follow-up was never reached.                          | CodeSignal web IDE, AI agent allowed (Codex CLI given as the example). Python + FastAPI backend, TypeScript + React frontend.                 |
| PracHub report, virtual onsite | Interview Nov 2026 | Full-stack app with fake data. Some **appointment statuses are wrong** and the app needs improving. Little information given. Later, an unannounced follow-up: **optimize the queries that read appointments**. Candidate rejected; called the AI round the one that went worst. | Used AI to locate and fix the bug. Candidate’s lesson: “AI coding really has quite a few traps”; ask more questions, read the code carefully. |
| PracHub report, onsite         | Interview May 2026 | Three-part onsite (coding, system design, behavioral) with no AI round, so the AI round is newer.                                                                                                                                                                                | Earlier technical screens were classic medium algorithm problems, one via Karat.                                                              |

Other reported Headway rounds you may see on the same loop: a dual rate limiter (problem P3), appointment booking system design with slot locking, a product-sense round on a billing PRD, and a “career chapters” behavioral round. The exact format of *your* AI round is not confirmed; ask the recruiter the three questions in section 4.

## 3. What the Journeys team does

From the Staff Software Engineer (Journeys) posting: the team owns how Headway reaches every patient and provider at the right moment and on the right channel. It owns the whole stack, from the delivery layer (**Knock** for transactional and product notifications, **Iterable** for lifecycle marketing, plus **Twilio** and **Mailgun**) up to a **decision engine** being built now, described as an **agentic communications engine** that learns which message, channel and timing work best for each person.

**The Staff engineer owns:** architecture of the decision engine, the experimentation layer, channel orchestration across vendors, a unified message ledger, and taking LLM-powered personalization from concept to production. Works with marketing, CX, product and the patient org.

**They want:** 8+ years, Staff-level time, high-volume event-driven communications at millions of events a month, strong build-versus-buy views on multi-vendor stacks, experimentation or recommendation experience, production LLM systems (reliability, latency, quality at scale), influence without authority.

**Stack:** Python 3, TypeScript, FastAPI, SQLAlchemy, React, Remix, Next.js, Postgres, Redis, AWS (Fargate, ECS, S3), Spark, Kafka, Datadog, PagerDuty, Sentry, GitHub. Pay band listed as \$265K to \$315K (one board shows up to \$331K). Remote or Seattle.

**Why it matters for this round:** the AI round’s codebase may be a generic Headway app (appointments, insurance), not Journeys code. But every bug they report has the same shape as a Journeys problem: a derived status that went stale or got overwritten by the wrong event. Say that out loud when you see it; it shows you already think like the team.

> Say  
> This bug has the same shape as a message ledger problem I would expect on Journeys: a cached status that is overwritten by whichever event arrived last, instead of the one that should win. The fix is the same too. One function owns the derivation, every write path calls it, and we keep the raw history so we can always rebuild.

## 4. The language question

Your standing preference is Java, and every solution in this guide is Java. **But the reported codebase is Python and TypeScript, and an inherited codebase cannot be switched.** Treat Python as something you read and direct, while the AI types. Ask the recruiter or coordinator before the day:

1.  Is the AI coding round an existing codebase or a blank problem, and which language is the codebase in?
2.  Which AI tools are available in the environment (Cursor, Claude Code, Codex CLI, Copilot), and can I use my own?
3.  Is the environment CodeSignal, and can I run tests and a local server in it?

> Say  
> Quick logistics question for the AI coding round. Is it an existing codebase or a fresh problem, and what language is it in? I am strongest in Java, comfortable reading Python and TypeScript, and I want to make sure I warm up in the right stack. Also, which AI tools will be available in the environment?

If they confirm it is open-ended and you may pick the language, use Java. If it is the Python codebase, say this once at the start and move on:

> Say  
> I write most of my production code in Java these days, so I will lean on the assistant for Python syntax and I will be explicit about what I am verifying. The reasoning is the same in any language.

## 5. The 60-minute game plan

| Minutes  | What you do                                                                                                                                                                                       | What they see                                                        |
|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| 0 to 5   | Restate the problem. Ask clarifying questions (section 10). Ask how to run the app and the tests.                                                                                                 | You do not start typing into the AI before you understand the ask.   |
| 5 to 15  | Map the codebase: read the README, list routes, models, the file that renders the symptom. Ask the AI to summarize the data flow for the one feature, then open those files yourself and confirm. | You use the AI to go faster, not to skip understanding.              |
| 15 to 25 | **Reproduce.** Find a concrete wrong record. Write a failing test. State a hypothesis out loud before looking for the cause.                                                                      | Scientific method. The single strongest signal in a debugging round. |
| 25 to 40 | Find root cause. Fix the smallest correct thing. Check every write path, not just the one you found. Run the failing test, then the whole suite.                                                  | Root cause, not symptom patch.                                       |
| 40 to 50 | Data repair (backfill), regression test, edge cases (no rows, ties, out-of-order, time zones).                                                                                                    | Staff-level thinking: production data is already wrong.              |
| 50 to 60 | Follow-up (often performance). Summarize like a PR description. Name what you would do with more time.                                                                                            | Clear communication and prioritization.                              |

## 6. Working with the AI on camera

### Six rules

1.  **Think first, prompt second.** Say your hypothesis before asking the AI anything. The graders want to know your model of the bug, not the AI’s.
2.  **Small, scoped prompts.** “Explain this file” and “find every place that writes eligibility_status” beat “fix the bug”. Never accept a multi-file diff you have not read.
3.  **Read every diff out loud, briefly.** One sentence per hunk: what changed and why it is right.
4.  **Verify with evidence.** A failing test that now passes, a query count, a log line. Never “the AI says it is fixed”.
5.  **Catch the AI being wrong, visibly.** When it guesses a file or invents a function, say so and correct it. This is a positive signal, not a failure.
6.  **Keep the human decisions human.** You decide scope, the fix, trade-offs and what to leave out. The AI types, searches and drafts tests.

### Prompts to type (adjust names to the codebase)

| Step         | Prompt                                                                                                                                                                                       |
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Orient       | `Summarize this repo in 10 lines: entry points, routes, models, how tests run. Do not change any files.`                                                                                     |
| Trace        | `Trace how the patient list page gets eligibility status, from the React component to the API route to the database query. List file and line for each hop.`                                 |
| Find writers | `Find every code path that writes eligibility_status, including background jobs, webhooks and migrations. Just list them.`                                                                   |
| Reproduce    | `Write a pytest that creates one insurance with an older SUCCESSFUL lookup and a newer NOT_ELIGIBLE lookup, calls the list endpoint, and asserts NOT_ELIGIBLE. Run it and show me it fails.` |
| Fix          | `Change only compute_status so the most recent lookup by created_at wins, tie-break on id. Show the diff, do not touch other files.`                                                         |
| Harden       | `Add tests for: no lookups, two lookups with the same timestamp, an older lookup inserted after a newer one.`                                                                                |
| Performance  | `Enable SQL echo and tell me how many queries one request to /appointments makes with 50 rows. Then propose an eager-load fix and show the new count.`                                       |
| Wrap up      | `Draft a PR description: problem, root cause, fix, tests, data backfill, risks. Five bullets.`                                                                                               |

### What to say while the AI works

> Say  
> While that runs, here is what I expect to see. If the cache is computed correctly, the test should already pass and the bug is on a write path that skips the update. If it fails, the derivation itself is wrong. Either way, the test tells us which half of the problem we are in.

> Say  
> I am going to read this diff before I accept it. The first change sorts lookups by created time descending, which is what we want. The second change touches the serializer, which I did not ask for, so I am going to reject that part and keep the change minimal.

> Say  
> The assistant says the function is called get_latest_lookup, but I do not see that in the file. It is guessing. Let me search for it myself.

> Say  
> The tests pass, but I want one more piece of evidence, so I am going to load the page and look at the patient we started with.

## 7. Traps candidates hit

| Trap                                                      | What to do instead                                                                                                                                                    |
|-----------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Very little information given, questions answered vaguely | Ask anyway, then state your assumption out loud and proceed. “I will assume the most recent lookup by created time is the source of truth; tell me if that is wrong.” |
| Letting the AI “fix the bug” in one shot                  | It patches the symptom (for example, the serializer) and leaves the cache wrong on another write path. Find all writers first.                                        |
| Not reproducing first                                     | Without a failing test you cannot prove the fix. Write the test before the fix, every time.                                                                           |
| Surprise follow-up (query performance)                    | Leave 10 minutes. Know N+1, eager loading, composite indexes, EXPLAIN ANALYZE.                                                                                        |
| Forgetting the data                                       | Rows already in the database are still wrong after the code fix. Offer a backfill and a consistency check.                                                            |
| Python rust                                               | One evening of reading FastAPI + SQLAlchemy (section 8). Let the AI write syntax; you check logic.                                                                    |
| Going quiet                                               | Narrate every 30 to 60 seconds: what you are looking at and what you expect.                                                                                          |

## 8. Reading a Python/FastAPI codebase fast

Recognition only, so you can read and direct. Code you write in this guide stays in Java.

| You see                                          | It means (Java equivalent)                               | Bug to look for                                         |
|--------------------------------------------------|----------------------------------------------------------|---------------------------------------------------------|
| `@router.get("/patients")`                       | A Spring `@GetMapping` controller method                 | Route reads a cached field instead of the source        |
| `Depends(get_db)`                                | Injected DB session, like a request-scoped EntityManager | Two sessions, one never commits                         |
| `class Insurance(Base)` with `relationship(...)` | A JPA `@Entity` with `@OneToMany`                        | Lazy load inside a loop (N+1)                           |
| `.order_by(Lookup.created_at)` then `.first()`   | ORDER BY ascending, LIMIT 1                              | Gets the *oldest*; needs `.desc()`                      |
| `lookups[0]` or `lookups[-1]`                    | Index into a list                                        | Relationship order is not guaranteed without `order_by` |
| `any(l.status == SUCCESSFUL for l in lookups)`   | Stream anyMatch                                          | Ignores recency                                         |
| `datetime.now()` vs `datetime.now(timezone.utc)` | LocalDateTime vs Instant                                 | Naive versus aware datetimes compared, off by hours     |
| `selectinload`, `joinedload`                     | JPA fetch join or entity graph                           | The fix for N+1                                         |
| `pytest -k name -x`                              | Run one test, stop at first failure                      | Use it to stay fast                                     |
| Pydantic model in `schemas.py`                   | A DTO record                                             | Status computed in the DTO and in the model differently |

## 9. Likely problems with Java solutions

P1 to P4 come from reported Headway rounds. P5 to P9 are inferred from the Journeys posting, as the kind of bug or extension a Journeys-flavored codebase would carry. Every solution compiles and its tests pass on Java 21. Click a problem to open it.

### P1. Eligibility status shows “passed” when the latest check failed Reported (Jul 2026, AI-assisted debugging round)

The reported task: each insurance record caches an `eligibility_status` (SUCCESSFUL, NOT_ELIGIBLE, UNKNOWN) and has many eligibility lookups. The most recent lookup should define the status, but the patient list shows some patients as passed when their latest lookup failed. Understand the codebase, reproduce, find the root cause, fix.

**Where to look, in order:** the list endpoint (what field does it read?), the function that writes the cached field, the query that picks “the latest” lookup (missing `order_by`, ascending instead of descending, ordering by id instead of created time, or an “any successful” check), and every write path that adds a lookup without updating the cache (a background job or webhook is the usual culprit).

> Say  
> I want to separate the symptom from the cause. The list page reads the cached status, so either the cache is computed wrong or it is not recomputed when a new lookup arrives. I will write a failing test with two lookups, an older success and a newer failure, and check what the cache says. Then I will fix the derivation so recency wins with a stable tie-break, recompute the cache on every write path, and propose a backfill for rows that are already wrong, because fixing the code does not fix the data.

Java solution (tested, Java 21)

```java
import java.time.Instant;
import java.util.*;

// P1: Insurance eligibility shows "passed" when the latest lookup failed.
// Root cause pattern: the cached status is written from the wrong lookup
// (first row by id, or "any SUCCESSFUL wins"), or it is never recomputed
// when a newer lookup lands.
public class P1Eligibility {
    enum Status { SUCCESSFUL, NOT_ELIGIBLE, UNKNOWN }

    // One eligibility check against the payer, many per insurance record.
    record Lookup(long id, Instant createdAt, Status result) {}

    // Insurance record with a cached (denormalized) status for the list page.
    static class Insurance {
        final long id;
        final List<Lookup> lookups = new ArrayList<>();
        Status cachedStatus = Status.UNKNOWN;
        Insurance(long id) { this.id = id; }
    }

    // BUGGY version, the kind of code you will find in the repo:
    // it treats "any successful lookup ever" as the current status.
    static Status buggyStatus(Insurance ins) {
        for (Lookup l : ins.lookups) {
            if (l.result() == Status.SUCCESSFUL) return Status.SUCCESSFUL; // bug: ignores recency
        }
        return ins.lookups.isEmpty() ? Status.UNKNOWN : ins.lookups.get(0).result(); // bug: list order is not time order
    }

    // FIXED: the most recent lookup defines the status.
    // Tie-break on id so two lookups with the same timestamp give a stable answer.
    static Status currentStatus(Insurance ins) {
        return ins.lookups.stream()
            .max(Comparator.comparing(Lookup::createdAt).thenComparingLong(Lookup::id))
            .map(Lookup::result)
            .orElse(Status.UNKNOWN); // no lookups yet means we genuinely do not know
    }

    // FIXED write path: every new lookup recomputes the cache in the same unit of work,
    // so the list page (which reads cachedStatus) can never drift from the source of truth.
    static void recordLookup(Insurance ins, Lookup l) {
        ins.lookups.add(l);
        ins.cachedStatus = currentStatus(ins); // recompute, do not just copy l.result() (out-of-order arrivals)
    }

    // One-off backfill to repair rows already corrupted in production.
    static int backfill(Collection<Insurance> all) {
        int fixed = 0;
        for (Insurance ins : all) {
            Status truth = currentStatus(ins);
            if (ins.cachedStatus != truth) { ins.cachedStatus = truth; fixed++; } // count for the PR description
        }
        return fixed;
    }

    public static void main(String[] a) {
        Insurance ins = new Insurance(1);
        Instant t0 = Instant.parse("2026-12-01T10:00:00Z");
        recordLookup(ins, new Lookup(1, t0, Status.SUCCESSFUL));
        recordLookup(ins, new Lookup(2, t0.plusSeconds(3600), Status.NOT_ELIGIBLE));
        check(buggyStatus(ins) == Status.SUCCESSFUL, "repro: buggy says passed");
        check(ins.cachedStatus == Status.NOT_ELIGIBLE, "fixed: latest wins");
        // Out-of-order arrival: an older lookup is inserted after a newer one.
        recordLookup(ins, new Lookup(3, t0.minusSeconds(60), Status.SUCCESSFUL));
        check(ins.cachedStatus == Status.NOT_ELIGIBLE, "older late arrival does not override");
        check(currentStatus(new Insurance(2)) == Status.UNKNOWN, "no lookups -> UNKNOWN");
        Insurance bad = new Insurance(3);
        bad.lookups.add(new Lookup(9, t0, Status.NOT_ELIGIBLE));
        bad.cachedStatus = Status.SUCCESSFUL; // corrupted row
        check(backfill(List.of(ins, bad)) == 1, "backfill fixes one row");
        System.out.println("P1 ok");
    }
    static void check(boolean c, String m) { if (!c) throw new AssertionError(m); }
}
```

Follow-ups and spoken answers

**Q: Why not just compute it on read and delete the cache?**  
That is the cleanest fix if the list page can afford it. With an index on insurance id and created time, a lateral join or a window function picking row one per insurance is cheap. I would keep the cache only if the list query is hot, and then I would own the invariant in one function that every write path calls.

**Q: What if two lookups have the same timestamp?**  
I tie-break on the primary key so the answer is deterministic. If that is not good enough, the real fix is a monotonic sequence on the lookup table.

**Q: How do you stop this coming back?**  
A regression test with out-of-order arrivals, one function that owns the cache write, and a nightly consistency check that compares the cache to the derived value and alerts on drift.

### P2. Some appointment statuses are wrong, then “optimize the queries” Reported (Nov 2026, AI coding round, follow-up not announced up front)

The reported task: a full-stack app with fake data, some appointment statuses are wrong and the app needs improving, very little information given. A later follow-up asked to optimize the queries that read appointments. The usual bug shapes are time zones (comparing a UTC instant with local wall time), check order (cancellation must win), and boundary errors (is an appointment that ends at 10:00 still in progress at 10:00). The usual performance shape is N+1: the list loads appointments, then the template or serializer loads each provider or patient one at a time.

> Say  
> Before I touch code, I want to see the wrong status with my own eyes. Can you point me to one appointment that is wrong, or should I find one in the seed data? My first hypothesis for a status that depends on time is a time zone mismatch, so I will check whether we compare instants or local times. For the query follow-up, I will turn on SQL logging, count queries for one page load, and if the count grows with the number of rows, that is N+1 and I will batch it with an eager load.

Java solution (tested, Java 21)

```java
import java.time.*;
import java.util.*;
import java.util.stream.*;

// P2: "Some appointment statuses are wrong" + hidden follow-up "optimize the queries".
// Typical root causes: comparing a UTC instant with a local wall-clock time,
// or deriving status without checking cancellation first.
// Follow-up: N+1 queries when the list page loads each appointment's provider.
public class P2Appointments {
    enum Status { SCHEDULED, IN_PROGRESS, COMPLETED, CANCELED, NO_SHOW }

    record Appointment(long id, long providerId, Instant start, Duration length,
                       boolean canceled, boolean attended) {}

    // FIXED derivation. Order of checks matters: terminal states first.
    static Status statusAt(Appointment a, Instant now) {
        if (a.canceled()) return Status.CANCELED;                 // cancel beats time, always
        Instant end = a.start().plus(a.length());
        if (now.isBefore(a.start())) return Status.SCHEDULED;     // compare Instants, never LocalDateTime
        if (now.isBefore(end)) return Status.IN_PROGRESS;         // half-open interval [start, end)
        return a.attended() ? Status.COMPLETED : Status.NO_SHOW;  // past and not attended
    }

    // BUGGY version: converts the UTC start to local wall time in the SERVER zone,
    // then compares with a "now" in the PATIENT zone. Off by the zone difference.
    static Status buggyStatusAt(Appointment a, ZonedDateTime patientNow) {
        LocalDateTime startLocal = LocalDateTime.ofInstant(a.start(), ZoneOffset.UTC); // bug: server zone
        if (a.canceled()) return Status.CANCELED;
        if (patientNow.toLocalDateTime().isBefore(startLocal)) return Status.SCHEDULED; // bug: mixed zones
        return a.attended() ? Status.COMPLETED : Status.NO_SHOW;
    }

    // ---- Query optimization follow-up (N+1) ----
    interface ProviderRepo {
        String findName(long id);                          // one round trip per call
        Map<Long, String> findNames(Collection<Long> ids); // one round trip total (WHERE id IN (...))
    }
    static int roundTrips = 0;
    static ProviderRepo repo(Map<Long, String> db) {
        return new ProviderRepo() {
            public String findName(long id) { roundTrips++; return db.get(id); }
            public Map<Long, String> findNames(Collection<Long> ids) {
                roundTrips++;
                return ids.stream().distinct().collect(Collectors.toMap(i -> i, db::get));
            }
        };
    }
    // Slow: N+1
    static List<String> listSlow(List<Appointment> appts, ProviderRepo r) {
        return appts.stream().map(a -> r.findName(a.providerId())).toList();
    }
    // Fast: batch the lookup once (the Java analogue of SQLAlchemy selectinload / joinedload).
    static List<String> listFast(List<Appointment> appts, ProviderRepo r) {
        Map<Long, String> names = r.findNames(appts.stream().map(Appointment::providerId).toList());
        return appts.stream().map(a -> names.get(a.providerId())).toList();
    }

    public static void main(String[] x) {
        Instant start = Instant.parse("2026-12-03T17:00:00Z"); // 9 AM Pacific
        Appointment a = new Appointment(1, 7, start, Duration.ofMinutes(50), false, false);
        // At 8:30 AM Pacific (16:30Z) the appointment is still in the future.
        ZonedDateTime patientNow = ZonedDateTime.of(2026, 12, 3, 8, 30, 0, 0, ZoneId.of("America/Los_Angeles"));
        check(buggyStatusAt(a, patientNow) == Status.SCHEDULED, "buggy happens to pass here");
        // At 1:00 PM Pacific (21:00Z) it is over; buggy compares 13:00 local with 17:00 "local" -> SCHEDULED.
        ZonedDateTime later = patientNow.withHour(13);
        check(buggyStatusAt(a, later) == Status.SCHEDULED, "repro: buggy shows past appt as scheduled");
        check(statusAt(a, later.toInstant()) == Status.NO_SHOW, "fixed: past + not attended -> NO_SHOW");
        check(statusAt(a, start.plusSeconds(600)) == Status.IN_PROGRESS, "in progress");
        check(statusAt(a, start.plus(Duration.ofMinutes(50))) == Status.NO_SHOW, "end is exclusive");
        Appointment c = new Appointment(2, 7, start, Duration.ofMinutes(50), true, false);
        check(statusAt(c, start.minusSeconds(60)) == Status.CANCELED, "cancel wins");

        List<Appointment> list = new ArrayList<>();
        for (int i = 0; i < 100; i++) list.add(new Appointment(i, i % 5, start, Duration.ofMinutes(50), false, true));
        Map<Long, String> db = new HashMap<>();
        for (long i = 0; i < 5; i++) db.put(i, "Dr " + i);
        ProviderRepo r = repo(db);
        roundTrips = 0; List<String> s = listSlow(list, r); int slow = roundTrips;
        roundTrips = 0; List<String> f = listFast(list, r); int fast = roundTrips;
        check(s.equals(f) && slow == 100 && fast == 1, "same result, 100 -> 1 round trips");
        System.out.println("P2 ok");
    }
    static void check(boolean c, String m) { if (!c) throw new AssertionError(m); }
}
```

Follow-ups and spoken answers

**Q: How would you fix N+1 in SQLAlchemy?**  
Use selectinload for one-to-many, which issues one extra query with an IN list, or joinedload for many-to-one. Then I assert the query count in a test so it cannot regress.

**Q: What indexes would you add?**  
A composite index on provider id and start time for the provider calendar, and on patient id and start time for the patient view. I would check the plan with EXPLAIN ANALYZE before and after rather than guess.

**Q: Should status be stored or derived?**  
Derived from facts, start time, length, canceled flag, attendance, because a stored status goes stale the moment time passes. If we need it for filtering, store the facts and compute status in the query.

### P3. Dual rate limiter middleware (global 100/min and per-domain 3/s) Reported (Jul 2026 onsite coding; also in the PracHub question bank)

Reported as a FastAPI middleware: reject a request if either the global limit (100 requests per minute) or the per-domain limit (3 requests per second) would fire. Fixed window was required; sliding window was a likely follow-up. The trap is ordering: check both limits before counting, so a request rejected by one limit does not use up budget in the other.

> Say  
> I will start with two fixed-window counters and one rule: check both, then commit both, atomically. If I increment the global counter and then the domain check fails, I have leaked global budget, so the order matters. In production the state lives in Redis, and the check-and-increment across two keys becomes one Lua script. For the follow-up, fixed windows allow a double burst at the boundary, and a sliding log or sliding counter fixes that.

Java solution (tested, Java 21)

```java
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

// P3: Middleware that enforces BOTH a global limit (100 / minute)
// and a per-domain limit (3 / second). Reject if either would be exceeded.
// Key subtlety: check both BEFORE counting, so a rejected request
// does not burn a slot in the other limiter.
public class P3RateLimiter {

    // Fixed window counter: count resets when the window index changes.
    static final class FixedWindow {
        private final long windowMs; private final int limit;
        private long windowStart = Long.MIN_VALUE; private int count = 0;
        FixedWindow(long windowMs, int limit) { this.windowMs = windowMs; this.limit = limit; }
        private void roll(long now) {
            long ws = now - Math.floorMod(now, windowMs);   // start of the current window
            if (ws != windowStart) { windowStart = ws; count = 0; } // new window, fresh budget
        }
        boolean canAcquire(long now) { roll(now); return count < limit; }
        void acquire(long now) { roll(now); count++; }
    }

    private final FixedWindow global = new FixedWindow(60_000, 100);
    private final Map<String, FixedWindow> perDomain = new ConcurrentHashMap<>();

    // synchronized: the check-then-act across two limiters must be atomic.
    // In production this becomes a Redis Lua script or MULTI/EXEC on two keys.
    synchronized boolean allow(String domain, long nowMs) {
        FixedWindow d = perDomain.computeIfAbsent(domain, k -> new FixedWindow(1_000, 3));
        if (!global.canAcquire(nowMs) || !d.canAcquire(nowMs)) return false; // HTTP 429
        global.acquire(nowMs); d.acquire(nowMs);                              // commit both
        return true;
    }

    // Follow-up: sliding window log fixes the 2x burst at a window boundary.
    static final class SlidingWindow {
        private final long windowMs; private final int limit;
        private final Deque<Long> times = new ArrayDeque<>();
        SlidingWindow(long windowMs, int limit) { this.windowMs = windowMs; this.limit = limit; }
        synchronized boolean allow(long now) {
            while (!times.isEmpty() && times.peekFirst() <= now - windowMs) times.pollFirst(); // evict old
            if (times.size() >= limit) return false;
            times.addLast(now); return true;
        }
    }

    public static void main(String[] a) {
        P3RateLimiter rl = new P3RateLimiter();
        check(rl.allow("a.com", 0) && rl.allow("a.com", 10) && rl.allow("a.com", 20), "3 ok");
        check(!rl.allow("a.com", 30), "4th in same second rejected");
        check(rl.allow("b.com", 40), "other domain independent");
        check(rl.allow("a.com", 1000), "next second ok");
        // Global: 100 per minute across domains.
        P3RateLimiter g = new P3RateLimiter();
        int ok = 0;
        for (int i = 0; i < 200; i++) if (g.allow("d" + i, i)) ok++;
        check(ok == 100, "global caps at 100, got " + ok);
        check(g.allow("x", 60_000), "new minute ok");
        // Rejected by domain must not consume global budget.
        P3RateLimiter h = new P3RateLimiter();
        for (int i = 0; i < 50; i++) h.allow("same", 5);   // 3 pass, 47 rejected
        int more = 0; for (int i = 0; i < 200; i++) if (h.allow("o" + i, 6)) more++;
        check(more == 97, "only 3 global slots used, got " + more);
        // Sliding window: no double burst at the boundary.
        SlidingWindow s = new SlidingWindow(1000, 3);
        check(s.allow(900) && s.allow(950) && s.allow(990), "3 ok");
        check(!s.allow(1001), "fixed window would allow this; sliding does not");
        check(s.allow(1901), "after first expires");
        System.out.println("P3 ok");
    }
    static void check(boolean c, String m) { if (!c) throw new AssertionError(m); }
}
```

Follow-ups and spoken answers

**Q: Sliding log versus sliding counter?**  
The log is exact but stores one timestamp per request. The counter weights the previous window by how much of it overlaps, which is approximate but constant memory. At 3 per second the log is fine; at 100 per minute globally I would use the counter or a token bucket.

**Q: What do you return when limited?**  
HTTP 429 with a Retry-After header computed from the window end, so well-behaved clients back off.

**Q: Multiple app instances?**  
In-memory counters are per process, so the limit becomes N times too high. Shared state in Redis, or accept per-instance limits divided by instance count if approximate is fine.

### P4. First available slot between 8 AM and 5 PM Reported (technical screen, PracHub question bank)

Given a provider’s booked appointments, find the first free slot of a given length inside working hours. Sort, sweep a cursor, handle overlaps by taking the max end, and check the tail gap. Close to the Journeys world too: “send the reminder at the first open time outside quiet hours” is the same sweep.

> Say  
> I will not trust the input to be sorted or non-overlapping. I sort by start, keep a cursor that is the earliest time I could start, and for each booking check whether the gap before it fits. Overlaps are handled because I move the cursor to the later end. Then I check the gap after the last booking against 5 PM.

Java solution (tested, Java 21)

```java
import java.time.LocalTime;
import java.util.*;

// P4: Given a provider's booked appointments (maybe unsorted, maybe overlapping),
// find the first free slot of the requested length between 8 AM and 5 PM.
public class P4Slots {
    record Interval(LocalTime start, LocalTime end) {}

    static Optional<Interval> firstFree(List<Interval> booked, int minutes) {
        LocalTime dayStart = LocalTime.of(8, 0), dayEnd = LocalTime.of(17, 0);
        List<Interval> sorted = new ArrayList<>(booked);
        sorted.sort(Comparator.comparing(Interval::start));     // do not trust "sorted" input
        LocalTime cursor = dayStart;                             // earliest time we could start
        for (Interval b : sorted) {
            if (!b.end().isAfter(cursor)) continue;              // ends before cursor: irrelevant
            if (!cursor.plusMinutes(minutes).isAfter(b.start())) // gap [cursor, b.start) fits
                return Optional.of(new Interval(cursor, cursor.plusMinutes(minutes)));
            cursor = b.end();                                    // b ends after cursor, so this is max(): handles overlaps
        }
        // Tail gap after the last booking; isAfter guards a slot that would end past 5 PM.
        LocalTime end = cursor.plusMinutes(minutes);
        return (!end.isAfter(dayEnd) && !end.isBefore(cursor)) ? Optional.of(new Interval(cursor, end)) : Optional.empty();
    }

    public static void main(String[] a) {
        List<Interval> b = List.of(
            new Interval(LocalTime.of(9, 0), LocalTime.of(10, 0)),
            new Interval(LocalTime.of(8, 0), LocalTime.of(8, 30)),
            new Interval(LocalTime.of(9, 30), LocalTime.of(11, 0))); // overlaps the 9:00 one
        check(firstFree(b, 30).get().start().equals(LocalTime.of(8, 30)), "8:30 fits exactly");
        check(firstFree(b, 45).get().start().equals(LocalTime.of(11, 0)), "skips overlap");
        check(firstFree(List.of(new Interval(LocalTime.of(8, 0), LocalTime.of(16, 30))), 60).isEmpty(), "no room");
        check(firstFree(List.of(), 540).get().end().equals(LocalTime.of(17, 0)), "whole day");
        System.out.println("P4 ok");
    }
    static void check(boolean c, String m) { if (!c) throw new AssertionError(m); }
}
```

Follow-ups and spoken answers

**Q: All free slots instead of the first?**  
Same sweep, but collect every gap of at least the requested length instead of returning the first one. Linear after the sort.

**Q: Across many providers?**  
Merge the per-provider results with a min-heap on slot start, which is the k-way merge pattern.

### P5. Journeys: the send decision gate (dedupe, opt-out, cap, quiet hours) Inferred from the Journeys posting (decision engine, channel orchestration)

The Journeys team owns how Headway reaches patients and providers at the right moment and channel. A realistic inherited-codebase task: “some patients got the same SMS three times” or “a patient in California got a text at 6 AM”. The gate below shows the rules in the order that makes them correct.

> Say  
> Order matters here. Dedupe first, because vendor retries and duplicate events are the most common cause of double sends. Opt-out second, because it is a legal rule and applies even to transactional messages. Then transactional messages go straight through, because an appointment reminder must not be blocked by a marketing cap. Quiet hours are computed in the recipient’s time zone and the message is deferred, not dropped. The frequency cap is a rolling seven days.

Java solution (tested, Java 21)

```java
import java.time.*;
import java.util.*;

// P5 (Journeys): the decision engine's "should we send this message now?" gate.
// Rules: dedupe by idempotency key, user opt-out per channel, frequency cap
// (max N marketing messages per rolling 7 days), quiet hours in the RECIPIENT's zone
// (defer, do not drop). Transactional messages (appointment reminders) skip the
// marketing cap and quiet hours, but never skip opt-out of the channel itself.
public class P5SendDecision {
    enum Kind { TRANSACTIONAL, LIFECYCLE }
    enum Channel { EMAIL, SMS, PUSH }
    sealed interface Decision permits Send, Defer, Suppress {}
    record Send() implements Decision {}
    record Defer(Instant until) implements Decision {}
    record Suppress(String reason) implements Decision {}

    record Message(String idempotencyKey, long userId, Kind kind, Channel channel) {}
    record User(long id, ZoneId zone, Set<Channel> optedOut) {}

    private final Set<String> seenKeys = new HashSet<>();          // Redis SETNX in production
    private final Map<Long, Deque<Instant>> lifecycleSends = new HashMap<>();
    private final int weeklyCap;
    P5SendDecision(int weeklyCap) { this.weeklyCap = weeklyCap; }

    Decision decide(Message m, User u, Instant now) {
        if (!seenKeys.add(m.idempotencyKey())) return new Suppress("duplicate");      // retries and double events
        if (u.optedOut().contains(m.channel())) return new Suppress("opted out");      // legal (TCPA/CAN-SPAM)
        if (m.kind() == Kind.TRANSACTIONAL) return new Send();                         // reminders must go out
        // Quiet hours: 9 PM to 8 AM in the recipient's local time.
        LocalTime local = now.atZone(u.zone()).toLocalTime();
        if (local.isBefore(LocalTime.of(8, 0)) || !local.isBefore(LocalTime.of(21, 0))) {
            seenKeys.remove(m.idempotencyKey());             // deferred, so allow the retry to be evaluated again
            ZonedDateTime z = now.atZone(u.zone());
            ZonedDateTime next8 = z.toLocalTime().isBefore(LocalTime.of(8, 0))
                ? z.with(LocalTime.of(8, 0)) : z.plusDays(1).with(LocalTime.of(8, 0));
            return new Defer(next8.toInstant());
        }
        // Rolling 7-day frequency cap.
        Deque<Instant> q = lifecycleSends.computeIfAbsent(u.id(), k -> new ArrayDeque<>());
        while (!q.isEmpty() && !q.peekFirst().isAfter(now.minus(Duration.ofDays(7)))) q.pollFirst();
        if (q.size() >= weeklyCap) return new Suppress("frequency cap");
        q.addLast(now);
        return new Send();
    }

    public static void main(String[] a) {
        P5SendDecision d = new P5SendDecision(2);
        User u = new User(1, ZoneId.of("America/New_York"), Set.of(Channel.SMS));
        Instant noonNy = Instant.parse("2026-12-03T17:00:00Z");
        check(d.decide(new Message("k1", 1, Kind.LIFECYCLE, Channel.EMAIL), u, noonNy) instanceof Send, "send");
        check(d.decide(new Message("k1", 1, Kind.LIFECYCLE, Channel.EMAIL), u, noonNy) instanceof Suppress, "dup");
        check(d.decide(new Message("k2", 1, Kind.TRANSACTIONAL, Channel.SMS), u, noonNy) instanceof Suppress, "opt-out wins");
        check(d.decide(new Message("k3", 1, Kind.LIFECYCLE, Channel.EMAIL), u, noonNy) instanceof Send, "2nd ok");
        check(d.decide(new Message("k4", 1, Kind.LIFECYCLE, Channel.EMAIL), u, noonNy) instanceof Suppress, "cap");
        Instant elevenPmNy = Instant.parse("2026-12-04T04:00:00Z");
        Decision q = d.decide(new Message("k5", 1, Kind.LIFECYCLE, Channel.EMAIL), u, elevenPmNy);
        check(q instanceof Defer df && df.until().equals(Instant.parse("2026-12-04T13:00:00Z")), "defer to 8 AM NY");
        check(d.decide(new Message("k6", 1, Kind.TRANSACTIONAL, Channel.EMAIL), u, elevenPmNy) instanceof Send, "reminder ignores quiet hours");
        System.out.println("P5 ok");
    }
    static void check(boolean c, String m) { if (!c) throw new AssertionError(m); }
}
```

Follow-ups and spoken answers

**Q: Where does the dedupe set live?**  
Redis SET NX with a TTL a little longer than the vendor’s retry window, keyed by the idempotency key. The durable record is the message ledger.

**Q: What if we don’t know the user’s time zone?**  
Fall back to the provider’s time zone for patient messages, then the area code for SMS, and default to the most conservative window.

### P6. Journeys: unified message ledger from out-of-order webhooks Inferred (the posting says the role owns the unified message ledger)

Knock, Iterable, Twilio and Mailgun send delivery webhooks that arrive late, duplicated and out of order. A plausible bug: “the dashboard shows messages as SENT that were already DELIVERED” because a late SENT event overwrote DELIVERED. Fix: status only moves forward by rank, terminal states are final, every raw event is stored for audit.

> Say  
> This is the same shape as the eligibility bug: a derived status overwritten by whichever event arrived last instead of the one that matters. I will make the status a forward-only state machine, dedupe on the vendor’s event id, and keep every raw event so we can always rebuild the status from history.

Java solution (tested, Java 21)

```java
import java.time.Instant;
import java.util.*;

// P6 (Journeys): unified message ledger fed by vendor webhooks (Knock, Iterable,
// Twilio, Mailgun). Webhooks arrive late, duplicated, and out of order.
// Rule: status only moves FORWARD by rank; terminal states are final;
// every raw event is kept for audit even when it does not change status.
public class P6Ledger {
    enum Status {
        QUEUED(0), SENT(1), DELIVERED(2), OPENED(3), CLICKED(4),
        BOUNCED(9), FAILED(9), UNSUBSCRIBED(9);
        final int rank; Status(int r) { rank = r; }
        boolean terminal() { return rank == 9; }
    }
    record Event(String vendorEventId, String messageId, Status status, Instant at) {}

    static final class Entry {
        Status status = Status.QUEUED; Instant updatedAt = Instant.EPOCH;
        final List<Event> history = new ArrayList<>();
    }
    private final Map<String, Entry> ledger = new HashMap<>();
    private final Set<String> processed = new HashSet<>(); // dedupe vendor retries

    // Returns true if the visible status changed.
    boolean apply(Event e) {
        if (!processed.add(e.vendorEventId())) return false;           // webhook retry: ignore
        Entry en = ledger.computeIfAbsent(e.messageId(), k -> new Entry());
        en.history.add(e);                                              // always keep the audit trail
        if (en.status.terminal()) return false;                         // bounced stays bounced
        if (e.status().rank <= en.status.rank) return false;            // late "SENT" after "DELIVERED"
        en.status = e.status(); en.updatedAt = e.at();
        return true;
    }
    Status status(String id) { return ledger.getOrDefault(id, new Entry()).status; }
    int events(String id) { return ledger.get(id).history.size(); }

    public static void main(String[] a) {
        P6Ledger l = new P6Ledger();
        Instant t = Instant.parse("2026-12-03T12:00:00Z");
        check(l.apply(new Event("e2", "m1", Status.DELIVERED, t.plusSeconds(5))), "delivered first");
        check(!l.apply(new Event("e1", "m1", Status.SENT, t)), "late SENT ignored");
        check(!l.apply(new Event("e2", "m1", Status.DELIVERED, t.plusSeconds(5))), "dup ignored");
        check(l.apply(new Event("e3", "m1", Status.OPENED, t.plusSeconds(60))), "opened");
        check(l.status("m1") == Status.OPENED && l.events("m1") == 3, "state + full audit trail");
        check(l.apply(new Event("e4", "m2", Status.BOUNCED, t)), "bounce");
        check(!l.apply(new Event("e5", "m2", Status.CLICKED, t)), "terminal is final");
        System.out.println("P6 ok");
    }
    static void check(boolean c, String m) { if (!c) throw new AssertionError(m); }
}
```

Follow-ups and spoken answers

**Q: Why keep events that do not change status?**  
Audit and replay. If the ranking rule changes, we rebuild every status from the raw events. In healthcare we also need to show exactly what was sent and when.

**Q: How do you normalize four vendors?**  
An adapter per vendor maps its event vocabulary to our status enum and our message id, and stores the raw payload with PHI fields stripped or encrypted.

### P7. Journeys: deterministic A/B assignment Inferred (experimentation layer in the posting)

Sticky variant assignment without a lookup table: hash the experiment key plus user id, take it modulo the total weight, walk the cumulative weights. The experiment key is the salt, so the same user is not always in the first bucket of every test.

> Say  
> I want assignment to be stateless and sticky, so I hash experiment key plus user id with SHA-256 rather than String hashCode, take it modulo the total weight, and walk the weights. Then I log the exposure at send time, not at assignment time, so the analysis only counts people who actually got a message.

Java solution (tested, Java 21)

```java
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.*;

// P7 (Journeys): deterministic A/B assignment for message variants.
// Same user + same experiment -> same variant forever, no table lookup.
// Salt with the experiment key so a user is not always in "A" across experiments.
public class P7Experiment {
    record Variant(String name, int weight) {}

    static String assign(String experimentKey, long userId, List<Variant> variants) {
        int total = variants.stream().mapToInt(Variant::weight).sum();
        if (total <= 0) throw new IllegalArgumentException("weights must sum > 0");
        int bucket = (int) (hash(experimentKey + ":" + userId) % total); // 0..total-1
        for (Variant v : variants) {
            if (bucket < v.weight()) return v.name();   // walk the cumulative weights
            bucket -= v.weight();
        }
        throw new IllegalStateException("unreachable");
    }

    // First 8 bytes of SHA-256 as an unsigned long. String.hashCode is too clustered.
    static long hash(String s) {
        try {
            byte[] h = MessageDigest.getInstance("SHA-256").digest(s.getBytes(StandardCharsets.UTF_8));
            long v = 0;
            for (int i = 0; i < 8; i++) v = (v << 8) | (h[i] & 0xff);
            return v & Long.MAX_VALUE;                  // drop sign bit so % is non-negative
        } catch (Exception e) { throw new RuntimeException(e); }
    }

    public static void main(String[] a) {
        List<Variant> vs = List.of(new Variant("control", 50), new Variant("sms_first", 30), new Variant("llm_copy", 20));
        check(assign("reengage-v1", 42, vs).equals(assign("reengage-v1", 42, vs)), "sticky");
        Map<String, Integer> c = new HashMap<>();
        for (long u = 0; u < 100_000; u++) c.merge(assign("reengage-v1", u, vs), 1, Integer::sum);
        check(Math.abs(c.get("control") - 50_000) < 1_500, "~50% " + c);
        check(Math.abs(c.get("llm_copy") - 20_000) < 1_500, "~20% " + c);
        System.out.println("P7 ok " + c);
    }
    static void check(boolean c, String m) { if (!c) throw new AssertionError(m); }
}
```

Follow-ups and spoken answers

**Q: What about changing weights mid-test?**  
Changing weights moves people between variants and breaks the analysis. Start a new experiment key instead, or use a ramp that only adds buckets.

**Q: How do you know a channel works better, not just gets more opens?**  
Pick the outcome metric up front, such as a booked first appointment within 14 days, and keep a holdout group that gets no message so we measure lift, not just activity.

### P8. Journeys: guardrails for LLM-personalized messages Inferred (posting: take LLM personalization from concept to production)

The model drafts, deterministic checks decide. Any failure, including a timeout, falls back to the approved template, so the send never depends on the model. Checks: length, clinical terms that must never appear on an SMS lock screen, links not on the allow list, missing opt-out text.

> Say  
> I treat the model as an untrusted author. It can make copy better, but it can never be the reason a message is late, wrong or non-compliant. So every draft goes through deterministic checks, and any failure falls back to the approved template and records why, which gives us a measurable fallback rate per prompt version.

Java solution (tested, Java 21)

```java
import java.util.*;
import java.util.function.Function;
import java.util.regex.Pattern;

// P8 (Journeys): productionizing LLM-personalized copy safely.
// The LLM drafts the message; deterministic checks decide if it ships.
// Any failure -> fall back to the approved template. Never block the send on the model.
public class P8LlmGuard {
    record Draft(String text, String source) {}

    static final int SMS_MAX = 320;                                   // two SMS segments
    static final Pattern URL = Pattern.compile("https?://\\S+");
    static final Set<String> BANNED = Set.of("diagnosis", "depression", "anxiety", "medication", "guarantee");

    // Returns the list of violations; empty means safe.
    static List<String> validate(String text, Set<String> allowedUrls) {
        List<String> v = new ArrayList<>();
        if (text == null || text.isBlank()) { v.add("empty"); return v; }
        if (text.length() > SMS_MAX) v.add("too long");
        String lower = text.toLowerCase(Locale.ROOT);
        for (String w : BANNED) if (lower.contains(w)) v.add("clinical/PHI term: " + w); // SMS lock screens are not private
        var m = URL.matcher(text);
        while (m.find()) if (!allowedUrls.contains(m.group())) v.add("unapproved link");   // hallucinated URLs
        if (!text.contains("STOP")) v.add("missing opt-out");                              // SMS compliance
        return v;
    }

    static Draft personalize(Function<String, String> llm, String prompt, String template, Set<String> urls) {
        String out;
        try { out = llm.apply(prompt); }                    // in prod: timeout ~800 ms, circuit breaker
        catch (RuntimeException e) { return new Draft(template, "template:llm_error"); }
        List<String> problems = validate(out, urls);
        return problems.isEmpty() ? new Draft(out, "llm") : new Draft(template, "template:" + problems.get(0));
    }

    public static void main(String[] a) {
        Set<String> urls = Set.of("https://headway.co/book");
        String tpl = "Hi Sam, your provider has openings this week: https://headway.co/book Reply STOP to opt out.";
        Draft ok = personalize(p -> "Hi Sam, evenings work best for you, Dr. Lee has Tue 6pm: https://headway.co/book Reply STOP to opt out.", "p", tpl, urls);
        check(ok.source().equals("llm"), "safe llm copy ships");
        Draft phi = personalize(p -> "Hi Sam, about your anxiety... https://headway.co/book Reply STOP", "p", tpl, urls);
        check(phi.source().startsWith("template:clinical"), "PHI blocked");
        Draft link = personalize(p -> "Book now https://evil.example Reply STOP", "p", tpl, urls);
        check(link.source().equals("template:unapproved link"), "bad link blocked");
        Draft err = personalize(p -> { throw new RuntimeException("timeout"); }, "p", tpl, urls);
        check(err.text().equals(tpl), "fallback on error");
        System.out.println("P8 ok");
    }
    static void check(boolean c, String m) { if (!c) throw new AssertionError(m); }
}
```

Follow-ups and spoken answers

**Q: How do you evaluate the model’s copy before launch?**  
An offline set of a few hundred real-shaped profiles with PHI removed, scored by the checks plus an LLM judge calibrated against human review, then a small live experiment against the template with a holdout.

**Q: Latency?**  
Generate ahead of time for scheduled lifecycle sends, and for real-time sends set a tight timeout and use the template if it fires.

### P9. Journeys: retry with backoff, then fall back to the next channel Inferred (channel orchestration, multi-vendor delivery)

Retry the same channel on transient errors with capped exponential backoff and jitter. Move to the next channel on permanent errors. Send the same idempotency key on every attempt so a retry after a timeout does not double-send.

> Say  
> Two kinds of failure need two different responses. A 503 or a timeout means try again later, with backoff and jitter so we do not stampede the vendor. An invalid phone number means retrying is pointless, so we move to the next channel straight away. The idempotency key goes with every attempt, because a timeout does not tell us whether the vendor actually sent it.

Java solution (tested, Java 21)

```java
import java.util.*;

// P9 (Journeys): channel orchestration with retry + fallback.
// Retry the SAME channel on transient errors (5xx, timeouts) with capped
// exponential backoff and jitter; move to the NEXT channel on permanent
// errors (invalid number, hard bounce). Pass one idempotency key to every vendor call.
public class P9Retry {
    enum Outcome { OK, TRANSIENT, PERMANENT }
    interface Vendor { Outcome send(String channel, String idempotencyKey); }

    static final List<Long> sleeps = new ArrayList<>();     // recorded instead of Thread.sleep for tests

    static Optional<String> deliver(List<String> channels, String key, Vendor v, int maxAttempts, Random rnd) {
        for (String ch : channels) {                         // e.g. [SMS, PUSH, EMAIL] from the decision engine
            for (int attempt = 0; attempt < maxAttempts; attempt++) {
                Outcome o = v.send(ch, key);
                if (o == Outcome.OK) return Optional.of(ch);
                if (o == Outcome.PERMANENT) break;            // no point retrying this channel
                long base = Math.min(30_000L, 500L << attempt); // 0.5s, 1s, 2s ... capped at 30s
                sleeps.add(base / 2 + (long) (rnd.nextDouble() * base / 2)); // jitter avoids thundering herd
            }
        }
        return Optional.empty();                             // dead-letter + alert
    }

    public static void main(String[] a) {
        Deque<Outcome> sms = new ArrayDeque<>(List.of(Outcome.TRANSIENT, Outcome.TRANSIENT, Outcome.TRANSIENT));
        Vendor v = (ch, k) -> ch.equals("SMS") ? sms.poll() : Outcome.OK;
        check(deliver(List.of("SMS", "EMAIL"), "k", v, 3, new Random(1)).get().equals("EMAIL"), "falls back after retries");
        check(sleeps.size() == 3, "3 backoffs");
        sleeps.clear();
        Vendor perm = (ch, k) -> ch.equals("SMS") ? Outcome.PERMANENT : Outcome.OK;
        check(deliver(List.of("SMS", "EMAIL"), "k", perm, 3, new Random(1)).get().equals("EMAIL") && sleeps.isEmpty(), "no retry on permanent");
        check(deliver(List.of("SMS"), "k", perm, 3, new Random(1)).isEmpty(), "all failed");
        System.out.println("P9 ok");
    }
    static void check(boolean c, String m) { if (!c) throw new AssertionError(m); }
}
```

Follow-ups and spoken answers

**Q: Where would this run?**  
In a durable workflow, for example Temporal or a queue consumer with visibility timeouts, not in a request thread, so a deploy does not lose a pending retry.

**Q: What happens when everything fails?**  
Dead-letter the message with its full attempt history, alert if the dead-letter rate passes a threshold, and for appointment reminders surface it to the care operations team.

## 10. Read-aloud scripts

### Opening (first 60 seconds)

> Say  
> Thanks. Before I touch anything, let me play the problem back to you and ask a few questions, then I will spend a few minutes mapping the code before I involve the assistant. My plan is reproduce, root-cause, fix, verify, and then clean up any data that is already wrong. I will narrate as I go, and I will use the AI for searching, tracing and boilerplate, while I own the hypotheses and the decisions.

### Clarifying questions

- Can you show me one record that is wrong, or should I find one in the seed data?
- What is the source of truth for this status, and is the stored value meant to be a cache?
- How do I run the app and the tests here?
- Is it in scope to fix data that is already wrong, or only the code?
- Are there other writers to this table I should know about, such as a nightly job or a vendor webhook?
- Do you want the smallest safe fix, or would you like me to improve the design if I see a better shape?

### Stating a hypothesis

> Say  
> My working hypothesis is that the cached status is written from the wrong lookup, either the first one by id or any successful one. A second possibility is that a newer lookup is added by a path that never updates the cache. I can tell these apart with one test, so let me write that first.

### When you are stuck

> Say  
> I have been on this path for a few minutes without new information, so I am going to step back. What I know for sure is that the database has the right lookups and the page shows the wrong status. That narrows it to the derivation or the read path. Let me print the derived value next to the cached value for the broken record.

### Wrap-up, like a PR description

> Say  
> To summarize. The problem was that patients showed as eligible when their latest check failed. The root cause was that the status was derived from the first lookup in an unordered list, and the webhook path added lookups without recomputing it. The fix puts the derivation in one function that orders by time with a tie-break, and every write path calls it. I added tests for the reported case, ties, late arrivals and no lookups. Rows already in the database are still wrong, so I would ship a backfill with a dry-run count first. With more time, I would add a nightly check that alerts when the cache drifts from the derived value.

### “How do you use AI tools day to day?”

> Say  
> I use Claude Code and Cursor every day, but I am deliberate about where. I let the assistant do search, tracing through unfamiliar code, test scaffolding, and the first draft of boilerplate. I keep the hypotheses, the design decisions and the review. My rule is that nothing merges that I could not explain line by line, and every AI change comes with a test that would have caught the bug. On my last team I set that up as a norm: AI-written changes needed the same review bar, and we tracked escaped defects to make sure speed was not costing quality.

### “What would you do differently in production?”

> Say  
> Three things. First, the backfill, run behind a flag with a dry-run count. Second, an invariant check, a nightly job that compares the cache to the derived value and pages if they drift. Third, I would look at whether we need the cache at all; if an indexed query can serve the list page in under fifty milliseconds, deleting the cache deletes the whole class of bug.

### Connecting to Journeys (use once, near the end)

> Say  
> This is close to the problems I would expect on Journeys. A message ledger fed by four vendors has exactly this failure mode, a late SENT webhook overwriting DELIVERED. The pattern I trust is a forward-only state machine, idempotent event handling, and keeping raw events so we can rebuild state. I built the same thing for conversation state on our travel assistant, where events from WhatsApp arrived out of order.

## 11. Questions to ask

- How does the team use AI agents in day-to-day work today, and what review bar do AI-written changes go through?
- Where is the decision engine today: rules, a bandit, or an LLM agent, and what is the first decision it will own?
- How do you measure whether a message helped, for example a holdout on booked first appointments?
- What is the hardest part of the multi-vendor stack right now: Knock and Iterable overlap, the ledger, or deliverability?
- What would make the first six months of this role a clear success?

## 12. Practice plan before the interview

1.  **Tonight, 45 minutes:** read a small FastAPI + SQLAlchemy app (the official FastAPI SQL tutorial). Use section 8 as the key. Run its tests.
2.  **Tonight, 45 minutes:** plant the P1 bug in that app yourself (order lookups ascending), then fix it with an AI agent while speaking out loud and recording yourself. Watch for silences longer than a minute.
3.  **Tomorrow, 30 minutes:** P2 drill. Add 50 rows, turn on SQL echo, find the N+1, fix with selectinload, assert the query count.
4.  **Tomorrow, 30 minutes:** type P3 and P5 from memory in Java. They are the most likely “write it fresh” follow-ups.
5.  **Before the call:** read section 10 scripts aloud once. Have a terminal and an AI tool you know ready in case they let you use your own.

## 13. Details filled in

These are plausible assumptions, not confirmed facts. Check or adjust before the interview.

- Round length assumed to be 60 minutes; reports mention about 45 to 50 minutes of coding time.
- That your round will match the two 2026 reports (existing codebase, bug, AI allowed). Not confirmed by Headway or by your emails; no Headway emails were found in Gmail.
- The exact buggy code in P1 and P2 (ordering by id, “any successful”, mixed time zones) is a likely shape, not the reported code.
- P5 to P9 are inferred from the Journeys posting, not reported interview questions.
- Quiet hours of 9 PM to 8 AM, a weekly cap, the banned-term list and the 320-character SMS limit in P5 and P8 are illustrative values.
- The story in the Journeys script about out-of-order WhatsApp events on the travel assistant, and the AI review norm in the day-to-day answer, are filled-in details; keep them consistent with your Expedia WhatsApp Travel Assistant deep dive.
- Tool names in the prompts (pytest, SQL echo) assume a standard FastAPI setup.

## 14. Sources

- [Staff Software Engineer (Journeys), Built In Seattle](https://www.builtinseattle.com/job/staff-software-engineer-journeys/10631532)
- [Staff Software Engineer (Journeys), Freehire (posted 7 Nov 2026)](https://freehire.me/jobs/staff-software-engineer-journeys-headway-co-jdmuajch)
- [Staff Software Engineer (Journeys), Dice](https://www.dice.com/job-detail/6537aead-6972-43c9-948e-799406daf8bf)
- [PracHub: virtual onsite with product sense and AI coding rounds (Nov 2026)](https://prachub.com/interview-experiences/headway-software-engineer-interview-experience-virtual-onsite-with-product-sense-and-ai-coding-rounds-rejected)
- [PracHub: onsite with rate limiter, Airbnb design, AI-assisted debugging (Jul 2026)](https://prachub.com/interview-experiences/headway-software-engineer-interview-experience-onsite-with-a-rate-limiter-an-airbnb-design-question-and-an-ai-assisted-debugging-round)
- [PracHub: three-part virtual onsite (May 2026)](https://prachub.com/interview-experiences/headway-software-engineer-interview-with-a-three-part-virtual-onsite-5f58704402)
- [PracHub: Headway SWE interview guide 2026](https://prachub.com/interview-guide/headway-software-engineer-interview-questions-guide-2026)
- [Dataford: Headway SWE experiences](https://dataford.io/interview-guides/headway/software-engineer/experiences)

Glassdoor pages could not be read (they refuse automated access).
