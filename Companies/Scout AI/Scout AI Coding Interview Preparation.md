# Scout AI Coding Interview Preparation

## Contents

- [The short version](#the-short-version)
- [Which Scout AI, and which role](#which-scout-ai-and-which-role)
- [What the coding rounds probably look like](#what-the-coding-rounds-probably-look-like)
- [How to read the evidence](#how-to-read-the-evidence)
- [Priority index](#priority-index)
- [Problems by topic](#problems-by-topic)
- [How to open the round](#how-to-open-the-round)
- [Java patterns](#java-patterns)
- [7-day practice plan](#7-day-practice-plan)
- [Sources](#sources)

Likely coding questions for Scout AI, with worked Java solutions, a short spoken line for each, spoken answers to every follow-up question, and a 7-day plan. Research checked November 10, 2026.

**Read this first:** no candidate has publicly reported a Scout AI coding question. The company is small and came out of stealth in April 2025, and the few public interview reviews are for non-software roles. So the questions below are inferred from the job postings and from the problems autonomy and agent-infrastructure teams usually ask. Each one is labelled so you can see how strong the evidence is.

------------------------------------------------------------------------

## The short version

- **There is no Scout AI question bank to memorize.** Public reviews cover an embedded engineer (a 30-minute call with a technical manager) and a mission operator (three rounds ending with an on-site presentation and a hands-on practical exam). Neither lists a coding problem \[S1, S2\].
- **Expect a practical round, not just LeetCode.** Startups of this size and stage usually test whether you can build the thing the job describes. For the Agent Harnessing role that is an agent loop with tools, retries, timeouts and validation \[S3, S4\]. Section A is the most likely round and plays to your Expedia work.
- **The classic DSA questions will probably be robotics-flavoured.** Grid BFS and A\*, merging sensor streams, sliding windows, intervals for vehicle scheduling, and simple geometry (geofences, coordinate frames) \[inferred from S3, S5, S6\].
- **Solutions are in Java.** All 22 are Java 21 using the standard library (plus Jackson for JSON in two of them), and each one was compiled and run against tests while this guide was being written. Scout's AI roles list Python and PyTorch \[S6\] and the robotics role lists C++ or Python \[S5\], so confirm with the recruiter that Java is accepted in the coding round.
- **Safety is part of correctness.** In every answer, say what happens on bad model output, a dropped link, a retry of a command that moves hardware, or a point on a no-go boundary. That is the judgement a defense autonomy team is hiring for.
- **Ask the recruiter for the format.** One question settles most of this guide: “Is the technical round LeetCode-style, a practical build, or a take-home, and can I use Java?”

## Which Scout AI, and which role

This guide assumes **Scout AI (scoutco.ai)**, the Sunnyvale defense company building Fury, a foundation model for military robots. It came out of stealth in April 2025 with a \$15M seed round and two Department of Defense contracts \[S7, S8\]. Your Expedia agent guide already assumes this company for its Scout recruiter-screen answers. It is not Help Scout, Scout Motors or Scout Space, which show up first in searches.

| Open role                                                                          | What the coding round would stress                                                                                                           | Fit for you                                                                                                         |
|------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Software Engineer / Staff Software Engineer, Agent Harnessing (\$170K–\$380K base) | Agent loop, tools, execution environment; full-stack to hardware connectors; low-latency pipelines; simulation for testing agents \[S3, S4\] | **Best fit.** Agent orchestration, tool use and evaluation are your Expedia work. This guide is weighted toward it. |
| AI Engineer, Fury Orchestration team                                               | Python and PyTorch; multimodal models; evaluation and benchmarks; multi-robot planning and memory \[S6\]                                     | Partial. The evaluation focus matches; model training is a gap.                                                     |
| Robotics Software Engineer                                                         | C++ or Python, ROS 2, sensor fusion, SLAM, debugging on hardware \[S5\]                                                                      | Weaker. Sections B, C and E still help.                                                                             |

All roles require being a U.S. person because of export controls, and may need a Top Secret clearance \[S3, S6\].

## What the coding rounds probably look like

| Stage                            | Format                          | What to expect                                                                                                                                                               | Evidence                                                       |
|----------------------------------|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
| Recruiter or hiring-manager call | 30 minutes                      | Background, mission fit, and Scout's plans. A technical manager may run this call.                                                                                           | Reported \[S1\]                                                |
| Technical interview              | 45–60 minutes                   | Coding and/or system design for the role. For Agent Harnessing, most likely a practical agent or tool-calling exercise; otherwise a medium grid, stream or interval problem. | Aggregator, not first-hand \[S2\]; role-inferred               |
| Practical or take-home           | A few hours, then a walkthrough | Some Scout loops end with a presentation and a hands-on practical exam. For software, plan for “build a small harness or connector, then extend it live”.                    | Reported for a non-software role \[S1\]; inferred for software |
| System design                    | 60 minutes                      | An agent that turns operator intent into vehicle tasks; telemetry pipeline; simulation-based evaluation. Use your Configuration Service and Evaluation Platform deep dives.  | Role-inferred \[S3, S6\]                                       |
| Behavioural and mission          | 45 minutes                      | Ownership in a startup, working with operators, and why defense. Your answers are in the Expedia agent guide's Scout section.                                                | Aggregator \[S2\]                                              |

## How to read the evidence

| Label              | Meaning                                                                                                    |
|--------------------|------------------------------------------------------------------------------------------------------------|
| **Reported**       | A Scout AI candidate described it. No coding question has this label yet.                                  |
| **Role-inferred**  | Not reported, but it maps directly onto a responsibility in a current Scout posting.                       |
| **Common pattern** | A standard problem that AI, robotics and infrastructure companies ask often, and that fits Scout's domain. |

Priority 1 = practise until you can write it cold. Priority 2 = solve once and know the idea. Priority 3 = read the approach. Every priority here is a judgement call, because there is no frequency data for Scout.

## Priority index

| Priority | Problem                                                                                  | Topic                             | Evidence       |
|----------|------------------------------------------------------------------------------------------|-----------------------------------|----------------|
| P1       | [Build a minimal agent loop with a tool registry](#build-a-minimal-agent-loop-with-a-tool-registry)                         | Agent harness and tool calling    | Role-inferred  |
| P1       | [Call a flaky tool with retries, backoff and jitter](#call-a-flaky-tool-with-retries-backoff-and-jitter)                           | Agent harness and tool calling    | Role-inferred  |
| P1       | [Run several tools in parallel with per-tool timeouts](#run-several-tools-in-parallel-with-per-tool-timeouts)                   | Agent harness and tool calling    | Role-inferred  |
| P1       | [Sliding window maximum, and a time-based moving average](#sliding-window-maximum-and-a-time-based-moving-average)                    | Real-time streams and telemetry   | Common pattern |
| P1       | [Merge k time-sorted sensor streams](#merge-k-time-sorted-sensor-streams)                                           | Real-time streams and telemetry   | Common pattern |
| P1       | [Shortest path on an occupancy grid (BFS) and reconstruct the path](#shortest-path-on-an-occupancy-grid-bfs-and-reconstruct-the-path)              | Grids, graphs and planning        | Common pattern |
| P1       | [A\* on a weighted terrain grid](#a-on-a-weighted-terrain-grid)                                               | Grids, graphs and planning        | Role-inferred  |
| P2       | [Token-bucket rate limiter](#token-bucket-rate-limiter)                                             | Agent harness and tool calling    | Common pattern |
| P2       | [Frame a byte stream into JSON messages](#frame-a-byte-stream-into-json-messages)                                     | Agent harness and tool calling    | Role-inferred  |
| P2       | [Reorder out-of-order messages by sequence number](#reorder-out-of-order-messages-by-sequence-number)                           | Real-time streams and telemetry   | Role-inferred  |
| P2       | [Network Delay Time (Dijkstra)](#network-delay-time-dijkstra)                                             | Grids, graphs and planning        | Common pattern |
| P2       | [Number of Islands](#number-of-islands)                                                          | Grids, graphs and planning        | Common pattern |
| P2       | [Order mission tasks with dependencies (topological sort)](#order-mission-tasks-with-dependencies-topological-sort)                      | Grids, graphs and planning        | Common pattern |
| P2       | [Merge coverage windows, and the fewest vehicles for overlapping missions](#merge-coverage-windows-and-the-fewest-vehicles-for-overlapping-missions) | Intervals and scheduling          | Common pattern |
| P2       | [Priority command queue with cancel](#priority-command-queue-with-cancel)                                       | Intervals and scheduling          | Role-inferred  |
| P2       | [K closest points (nearest threats or targets)](#k-closest-points-nearest-threats-or-targets)                             | Geometry and coordinate frames    | Common pattern |
| P2       | [Point in polygon (geofence check)](#point-in-polygon-geofence-check)                                         | Geometry and coordinate frames    | Role-inferred  |
| P2       | [Robot frame to world frame, and angle wrapping](#robot-frame-to-world-frame-and-angle-wrapping)                              | Geometry and coordinate frames    | Role-inferred  |
| P2       | [LRU cache](#lru-cache)                                                                      | Object-oriented and design coding | Common pattern |
| P2       | [Topic-based pub/sub bus with wildcards and bounded queues](#topic-based-pubsub-bus-with-wildcards-and-bounded-queues)                   | Object-oriented and design coding | Role-inferred  |
| P3       | [Assign robots to targets with minimum total distance](#assign-robots-to-targets-with-minimum-total-distance)                        | Grids, graphs and planning        | Role-inferred  |
| P3       | [IoU and non-max suppression](#iou-and-non-max-suppression)                                                    | Geometry and coordinate frames    | Role-inferred  |

## Problems by topic

### A. Agent harness and tool calling

This is the most likely shape of a practical round for the Agent Harnessing role, because the posting's first responsibility is “the agent loop, tools, prompts, execution environment”. Expect to write it with a mocked model, not a real API.

#### Build a minimal agent loop with a tool registry

_P1 · Role inferred_

**Why Scout might ask it:** The job is to “design and evolve the agent harness”. A from-scratch loop is the most direct way to test that in 45 minutes, and it is your strongest area from Expedia.

**Approach:** Keep a message list. Each step: call the model, parse its JSON, return on `final`, otherwise validate the tool name and arguments, run the tool, and append the result (or the error) as an observation. Never let a bad reply or a tool exception crash the loop; feed it back so the model can recover. Cap the steps.

**Complexity:** O(steps × tool cost). Memory grows with the transcript, which is the first thing to fix in a follow-up.

**Follow-ups to expect:** Add a token budget and trim or summarize old turns. Add per-tool timeouts. Make tool calls idempotent so a retried step can't fire an actuator twice. Add a human approval gate for tools marked `dangerous`. Log a trace id per step for replay in simulation.

> **Say it:** “I'll treat the model as untrusted input. Every reply is parsed and validated against the tool schema, and every failure becomes an observation the model can react to, so the loop always ends either with a final answer or at the step cap. For anything that moves hardware, I'd add an allow-list and an approval gate in front of the tool, not inside the prompt.”

**Solution (Java 21):**

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.util.*;
import java.util.function.Function;

record Tool(String name, Set<String> required, Function<JsonNode, Object> fn) {}
record Message(String role, String content) {}
record AgentResult(String answer, int steps, List<Message> transcript, String stoppedReason) {}

interface Model { String next(List<Message> messages); }   // returns the model's JSON reply

class Agent {
    private static final ObjectMapper JSON = new ObjectMapper();
    private final Model model;
    private final Map<String, Tool> tools = new HashMap<>();
    private final int maxSteps;

    Agent(Model model, List<Tool> tools, int maxSteps) {
        this.model = model;
        this.maxSteps = maxSteps;
        for (Tool t : tools) this.tools.put(t.name(), t);
    }

    AgentResult run(String task) {
        List<Message> messages = new ArrayList<>(List.of(new Message("user", task)));
        for (int step = 1; step <= maxSteps; step++) {
            String raw = model.next(messages);
            messages.add(new Message("assistant", raw));
            JsonNode action;
            try {
                action = JSON.readTree(raw);
            } catch (Exception e) {
                messages.add(observation("error: reply was not valid JSON"));
                continue;
            }
            if ("final".equals(action.path("type").asText())) {
                return new AgentResult(action.path("answer").asText(null), step, messages, "final");
            }
            messages.add(observation(callTool(action)));
        }
        return new AgentResult(null, maxSteps, messages, "max_steps");
    }

    private String callTool(JsonNode action) {
        String name = action.path("tool").asText();
        Tool tool = tools.get(name);
        if (tool == null) {
            return "error: unknown tool '" + name + "'; allowed: " + new TreeSet<>(tools.keySet());
        }
        JsonNode args = action.path("args");
        List<String> missing = tool.required().stream().filter(a -> !args.has(a)).sorted().toList();
        if (!missing.isEmpty()) return "error: missing args " + missing;

        Map<String, Object> out = new LinkedHashMap<>();
        try {
            out.put("ok", true);
            out.put("result", tool.fn().apply(args));
        } catch (RuntimeException e) {          // feed the failure back; don't crash the loop
            out.put("ok", false);
            out.put("error", e.getClass().getSimpleName() + ": " + e.getMessage());
        }
        try {
            return JSON.writeValueAsString(out);
        } catch (Exception e) {
            throw new IllegalStateException(e);
        }
    }

    private static Message observation(String content) {
        return new Message("tool", content);
    }
}
```

**Answers to the follow-ups:**

Q: How would you add a token budget?  
I'd count tokens for every message as it's appended, using the model's tokenizer, and check the total before each model call. When it goes over the budget, I keep the system prompt, the original task and the last few turns as they are, and replace the older tool outputs with a short summary, or with a pointer the agent can use to fetch them again. If the task still doesn't fit after trimming, I stop with a clear reason, `budget_exceeded`, instead of sending a truncated prompt the model would misread.

Q: How do you add per-tool timeouts?  
Each tool declares its own timeout in the registry, because a map lookup and a vehicle command have very different latency. I run the call on an executor and wrap it with `CompletableFuture.orTimeout`, and a timeout becomes an observation like any other error. The important detail is that a timed-out actuator command isn't the same as one that failed: it might still have executed, so the next step has to check the vehicle's state before trying again.

Q: How do you stop a retried step from firing an actuator twice?  
Every tool call gets an idempotency key made from the run id, the step number and the call index. The connector on the vehicle side remembers recent keys and returns the stored result for a duplicate instead of executing it again. So if the harness crashes and replays a step, or the link drops after the command was sent, the vehicle still moves only once.

Q: Where does the human approval gate go?  
In the harness, not in the prompt. Tools carry a risk level in the registry. When the model asks for a dangerous tool, the loop pauses, saves its state and sends the exact call with its arguments to an operator. On approval it runs the call; on rejection the operator's reason goes back to the model as an observation. A prompt instruction like “ask before firing” can be ignored or injected around; a gate in code can't.

Q: How would you make a run replayable in simulation?  
I log a trace per step: a trace id, the full model input and output, the tool name, arguments, result and timing. To replay, I swap the model and the tools for fakes that return the recorded values, which reproduces the run exactly. To test a change, I replay the same scenarios with the new prompt or model against simulated tools and compare outcomes. That gives a regression suite before anything reaches a vehicle.

#### Call a flaky tool with retries, backoff and jitter

_P1 · Role inferred_

**Why Scout might ask it:** Radios, vehicles and model endpoints fail transiently. Harness code that retries the wrong thing (a non-idempotent command, or a validation error) is a classic safety bug.

**Approach:** Retry only errors you've classified as retryable. Delay = min(cap, base × 2^attempt) × random(0..1) (full jitter, so many agents don't retry in lockstep). Re-raise on the last attempt. Inject the sleeper and the random source so the test is deterministic.

**Complexity:** O(attempts).

**Follow-ups to expect:** What should never be retried? (Actuator commands without an idempotency key.) Add an overall deadline, and a circuit breaker that stops calling a tool after N straight failures.

> **Say it:** “I retry only what I know is safe to repeat, with capped exponential backoff and jitter, and I pass the clock in so I can test it without sleeping.”

**Solution (Java 21):**

```java
import java.util.concurrent.Callable;
import java.util.concurrent.ThreadLocalRandom;
import java.util.function.DoubleSupplier;

class RetryableException extends RuntimeException {
    private static final long serialVersionUID = 1L;
    RetryableException(String message) { super(message); }
}

final class Retry {
    interface Sleeper { void sleep(long millis) throws InterruptedException; }

    static <T> T call(Callable<T> fn) throws Exception {
        return call(fn, 4, 100, 2_000, Thread::sleep, () -> ThreadLocalRandom.current().nextDouble());
    }

    /** Retry only errors marked retryable, with capped exponential backoff and full jitter. */
    static <T> T call(Callable<T> fn, int attempts, long baseMs, long capMs,
                      Sleeper sleeper, DoubleSupplier rng) throws Exception {
        for (int i = 0; ; i++) {
            try {
                return fn.call();
            } catch (RetryableException e) {
                if (i == attempts - 1) throw e;
                long delay = (long) (Math.min(capMs, baseMs * (1L << i)) * rng.getAsDouble());
                sleeper.sleep(delay);
            }
        }
    }
}
```

**Answers to the follow-ups:**

Q: What should never be retried?  
Anything that isn't idempotent: a command that moves a vehicle, releases a payload, or charges money, unless it carries an idempotency key the receiver honours. I also never retry errors that won't change on a second try: validation errors, authorization failures, or a 4xx from an API. Retrying those only adds load and delay.

Q: How do you add an overall deadline?  
I pass a deadline in, not just an attempt count. Before each sleep I check how much time is left; if the next delay would pass the deadline, I stop and raise. Each attempt also gets a timeout no longer than the remaining time. That way the caller knows the worst-case latency, which matters in a control loop.

Q: What is a circuit breaker and when would you add one?  
It's a wrapper that counts recent failures for a dependency. After N failures in a row it opens and fails calls immediately for a cool-down period, instead of letting every caller wait through its own retries. After the cool-down it lets one trial call through, the half-open state, and closes again if that works. I'd add it when many agents or vehicles share one flaky dependency, so a failure doesn't turn into a retry storm.

Q: Why jitter?  
Without it, every client that failed at the same moment retries at the same moment, so the recovering service gets hit by synchronized waves. Full jitter spreads the retries randomly across the backoff window, which flattens that spike.

#### Run several tools in parallel with per-tool timeouts

_P1 · Role inferred_

**Why Scout might ask it:** “Low-latency communication across pipelines” and multi-robot work both mean fan-out. Interviewers often check that one hung call doesn't block the step.

**Approach:** Start each call with `CompletableFuture.supplyAsync` on an executor, add `orTimeout`, and turn success, timeout or error into a result with `handle`. Then `join` the futures in input order.

**Complexity:** Wall time ≈ the slowest call, capped by the timeout.

**Follow-ups to expect:** Limit concurrency. Return as soon as one tool gives a decisive answer. What `orTimeout` does to the running task. Blocking I/O and thread count.

> **Say it:** “Each tool gets its own timeout and its own error handling, so the step returns partial results instead of hanging on one vehicle that went quiet.”

**Solution (Java 21):**

```java
import java.util.List;
import java.util.concurrent.*;
import java.util.function.Supplier;

record ToolCall(String name, Supplier<Object> fn) {}
record ToolResult(String tool, boolean ok, Object result, String error) {}

final class ParallelTools {
    /** Run every call in parallel, each with its own timeout. Results come back in input order,
     *  and one slow or failing tool never sinks the rest. */
    static List<ToolResult> run(List<ToolCall> calls, long timeoutMs, ExecutorService pool) {
        List<CompletableFuture<ToolResult>> futures = calls.stream().map(c ->
            CompletableFuture.supplyAsync(c.fn(), pool)
                .orTimeout(timeoutMs, TimeUnit.MILLISECONDS)
                .handle((res, err) -> {
                    if (err == null) return new ToolResult(c.name(), true, res, null);
                    Throwable cause = err instanceof CompletionException ? err.getCause() : err;
                    String msg = cause instanceof TimeoutException ? "timeout" : cause.toString();
                    return new ToolResult(c.name(), false, null, msg);
                })).toList();
        return futures.stream().map(CompletableFuture::join).toList();
    }
}
```

**Answers to the follow-ups:**

Q: How do you limit concurrency?  
The simplest way is the size of the executor: a fixed pool of four threads means at most four calls run at once. If the calls share a pool with other work, I add a `Semaphore` per resource, for example four permits per vehicle link, acquired before the call and released in a `finally`. That protects a constrained radio link or a rate-limited API.

Q: How do you return as soon as one tool gives a decisive answer?  
`CompletableFuture.anyOf` completes when the first future does. I check whether that result is decisive; if not, I remove that future and wait on the rest again. Cancelling a `CompletableFuture` doesn't interrupt the thread running it, so when I really need to stop the losers, I submit the calls through an `ExecutorCompletionService`, take results in the order they finish, and call `cancel(true)` on the remaining `Future`s, which does interrupt them.

Q: What does orTimeout do to the running task?  
It completes the future exceptionally with a `TimeoutException`, but it does not stop the task: the thread keeps running the tool. To stop it I'd keep the `Future` from the executor and call `cancel(true)`, which interrupts the thread, and the tool has to respond to interruption. For a real side effect, I can't assume a timed-out call didn't happen, which is why I pair timeouts with idempotency keys.

Q: What about blocking I/O and thread count?  
Tool calls are mostly waiting on the network, so on Java 21 I'd use virtual threads, `Executors.newVirtualThreadPerTaskExecutor()`. Thousands of blocked calls then cost very little, and the code stays simple blocking code. With platform threads I'd size the pool for the I/O and keep CPU work on a separate pool.

#### Token-bucket rate limiter

_P2 · Common_  pattern

**Why Scout might ask it:** Rate-limiting model calls or command traffic over a constrained link. It is also a very common senior coding question across companies.

**Approach:** Refill lazily on each call: tokens = min(capacity, tokens + elapsed × rate). Allow if tokens ≥ cost. Inject the clock.

**Complexity:** O(1) per call.

**Follow-ups to expect:** Make it thread-safe. Per-key buckets for each vehicle. Compare with sliding-window log and fixed window.

> **Say it:** “I refill lazily on each request, so there's no background timer, and the clock is injectable so the test is exact.”

**Solution (Java 21):**

```java
import java.util.function.LongSupplier;

class TokenBucket {
    private final double ratePerSec;
    private final double capacity;
    private final LongSupplier nanoClock;
    private double tokens;
    private long last;

    TokenBucket(double ratePerSec, double capacity) { this(ratePerSec, capacity, System::nanoTime); }

    TokenBucket(double ratePerSec, double capacity, LongSupplier nanoClock) {
        this.ratePerSec = ratePerSec;
        this.capacity = capacity;
        this.nanoClock = nanoClock;
        this.tokens = capacity;
        this.last = nanoClock.getAsLong();
    }

    boolean allow() { return allow(1); }

    synchronized boolean allow(double cost) {
        long now = nanoClock.getAsLong();
        tokens = Math.min(capacity, tokens + (now - last) / 1e9 * ratePerSec);   // lazy refill
        last = now;
        if (tokens >= cost) {
            tokens -= cost;
            return true;
        }
        return false;
    }
}
```

**Answers to the follow-ups:**

Q: How do you make it thread-safe?  
I put a lock around the refill and the check-and-subtract in `allow`, so two threads can't both read the same token count and both succeed. In my code that's the `synchronized` on `allow`. The critical section is a few arithmetic operations, so contention stays low; under very heavy contention I could use an `AtomicLong` with compare-and-set instead.

Q: How do you limit per vehicle or per user?  
I keep a `ConcurrentHashMap` from key to bucket and create buckets with `computeIfAbsent`. To stop the map growing forever, I evict buckets that have been idle long enough to be full again, because a full bucket is the same as a new one.

Q: How does it compare with the other algorithms?  
A fixed window is simplest but allows twice the rate at the boundary between two windows. A sliding-window log is exact but stores a timestamp per request. A sliding-window counter approximates that with two counters. The token bucket is O(1) in memory and time, and it allows controlled bursts up to the capacity, which is usually what you want.

Q: How would you do this across several servers?  
I'd keep the bucket in Redis and do the refill and take in one Lua script, so it's atomic. If that's too slow for the path, I'd give each server a share of the global rate and accept that it's approximate.

#### Frame a byte stream into JSON messages

_P2 · Role inferred_

**Why Scout might ask it:** “Own the connectors that translate AI model output into physical action.” Reading from a socket or serial link means handling partial reads, garbage and peers that never send a delimiter.

**Approach:** Append chunks to a buffer, split on newlines, parse each complete line, count and skip bad lines, and cap the buffer so memory can't grow without bound.

**Complexity:** O(bytes) amortized.

**Follow-ups to expect:** Length-prefixed framing instead of newlines (read 4 bytes, then N). Checksums. Back-pressure when the consumer is slow. Streaming partial tool-call JSON from an LLM.

> **Say it:** “Network reads give me arbitrary chunks, so I buffer until a full frame arrives, I treat a bad frame as data to count rather than a crash, and I cap the buffer.”

**Solution (Java 21):**

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.io.ByteArrayOutputStream;
import java.nio.charset.StandardCharsets;
import java.util.*;

/** Turns arbitrary byte chunks (from a socket or serial link) into complete JSON messages.
 *  Bad lines are counted and skipped, not fatal. */
class LineFramer {
    private static final ObjectMapper JSON = new ObjectMapper();
    private final ByteArrayOutputStream buf = new ByteArrayOutputStream();
    private final int maxLine;
    private boolean skipping;      // discarding an oversized line until its newline
    int bad;

    LineFramer(int maxLine) { this.maxLine = maxLine; }

    List<JsonNode> feed(byte[] chunk) {
        List<JsonNode> out = new ArrayList<>();
        for (byte b : chunk) {
            if (b == '\n') {
                if (skipping) { skipping = false; continue; }
                byte[] line = buf.toByteArray();
                buf.reset();
                if (new String(line, StandardCharsets.UTF_8).isBlank()) continue;
                try {
                    out.add(JSON.readTree(line));
                } catch (Exception e) {
                    bad++;
                }
            } else if (!skipping) {
                buf.write(b);
                if (buf.size() > maxLine) {          // a peer that never sends \n can't exhaust memory
                    buf.reset();
                    skipping = true;
                    bad++;
                }
            }
        }
        return out;
    }
}
```

**Answers to the follow-ups:**

Q: How does length-prefixed framing work?  
Each message starts with a fixed-size header, say a 4-byte big-endian length, followed by that many bytes. The reader waits until it has 4 bytes, reads the length, checks it against a maximum, then waits until the whole body is in the buffer. It handles binary payloads and never has to scan for a delimiter, and the maximum stops a corrupt length from allocating gigabytes.

Q: How do you detect corrupted frames?  
I add a checksum, such as CRC32, to each frame and drop frames that don't match. On a serial link I'd also add a start-of-frame marker, so the reader can resync after garbage by scanning for the next marker.

Q: What if the consumer is slower than the link?  
I put a bounded queue between the reader and the consumer. For telemetry I drop the oldest messages when it's full, because only fresh data matters. For commands I apply back-pressure instead: stop reading, so TCP flow control slows the sender, or reject with an explicit busy message.

Q: How would you parse a tool call while the model is still streaming it?  
I accumulate the streamed text and only parse once the tool-call block is complete, which the API marks with a stop event. If I want earlier progress, I use an incremental JSON parser to show partial arguments in the UI, but I never execute a tool on partial arguments.

### B. Real-time streams and telemetry

Fury and the harness consume sensor and vehicle telemetry continuously. These are standard LeetCode patterns dressed in robotics terms.

#### Sliding window maximum, and a time-based moving average

_P1 · Common_  pattern · [practice link](https://leetcode.com/problems/sliding-window-maximum/)

**Why Scout might ask it:** Smoothing a noisy sensor, or alerting on the peak reading in the last N samples, is an everyday task on a robot.

**Approach:** Monotonic deque of indices with decreasing values: pop smaller values from the back, pop expired indices from the front; the front is the max. For a time window, keep (ts, value) pairs and a running sum.

**Complexity:** O(n) total, O(k) space.

**Follow-ups to expect:** Out-of-order timestamps. Median instead of mean (two heaps). Exponential moving average when memory is tight.

> **Say it:** “The deque only keeps candidates that could still be the max, so every reading is pushed and popped at most once, which makes it linear.”

**Solution (Java 21):**

```java
import java.util.ArrayDeque;
import java.util.Deque;

final class Windows {
    /** LC 239. Deque holds indices whose values decrease from front to back. */
    static int[] maxSlidingWindow(int[] nums, int k) {
        int[] out = new int[nums.length - k + 1];
        Deque<Integer> dq = new ArrayDeque<>();
        for (int i = 0; i < nums.length; i++) {
            while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) dq.pollLast();
            dq.addLast(i);
            if (dq.peekFirst() <= i - k) dq.pollFirst();
            if (i >= k - 1) out[i - k + 1] = nums[dq.peekFirst()];
        }
        return out;
    }
}

/** Moving average over the last windowSec seconds of (timestamp, value) readings. */
class TimeWindowAvg {
    private record Reading(double ts, double value) {}
    private final double windowSec;
    private final Deque<Reading> q = new ArrayDeque<>();
    private double total;

    TimeWindowAvg(double windowSec) { this.windowSec = windowSec; }

    double add(double ts, double value) {
        q.addLast(new Reading(ts, value));
        total += value;
        while (q.peekFirst().ts() <= ts - windowSec) total -= q.pollFirst().value();
        return total / q.size();
    }
}
```

**Answers to the follow-ups:**

Q: What if timestamps arrive out of order?  
I either buffer briefly and sort before adding, using a reorder buffer with a small tolerance, or I store readings in a sorted structure keyed by time and evict by time instead of by position. For most sensors a small fixed delay, like 50 milliseconds, absorbs the reordering at a known cost in latency.

Q: How would you compute a moving median?  
Two heaps: a max-heap for the lower half and a min-heap for the upper half, rebalanced so their sizes differ by at most one. The median is at the top of one or both heaps. To remove readings that leave the window, I use lazy deletion: mark them and pop them when they reach a top. That's O(log k) per reading. In Java, `PriorityQueue.remove(Object)` is O(k), so lazy deletion matters, or I use a `TreeMap` of value to count for both halves.

Q: What if memory is very tight?  
I use an exponential moving average: `avg = alpha × value + (1 − alpha) × avg`. It needs one number of state. For a time-based version with irregular samples, I compute alpha from the gap since the last reading so older data decays at the right rate.

#### Merge k time-sorted sensor streams

_P1 · Common_  pattern · [practice link](https://leetcode.com/problems/merge-k-sorted-lists/)

**Why Scout might ask it:** Fusing IMU, GPS and camera streams in time order is LC 23 (Merge k Sorted Lists) in another form.

**Approach:** Min-heap holding the next item from each stream, keyed by timestamp. Pop, emit, push that stream's next item. Return a lazy `Iterator` so it works on endless streams.

**Complexity:** O(N log k).

**Follow-ups to expect:** Break timestamp ties deterministically (the sensor id does that here). What if one stream stalls? (Emit with a watermark: only release items older than the slowest stream's last time minus a tolerance.)

> **Say it:** “The heap only ever holds one item per stream, so this is N log k, and the lazy iterator works on live streams.”

**Solution (Java 21):**

```java
import java.util.*;

record Reading(long ts, String sensor, String payload) {}

final class StreamMerger {
    private record Head(Reading reading, Iterator<Reading> rest) {}

    /** Each input stream is already sorted by timestamp. Returns a lazy iterator in global
     *  time order, so it also works on endless streams. O(N log k). */
    static Iterator<Reading> merge(Collection<Iterator<Reading>> streams) {
        PriorityQueue<Head> heap = new PriorityQueue<>(
            Comparator.comparingLong((Head h) -> h.reading().ts())
                      .thenComparing(h -> h.reading().sensor()));     // deterministic ties
        for (Iterator<Reading> it : streams) {
            if (it.hasNext()) heap.add(new Head(it.next(), it));
        }
        return new Iterator<>() {
            public boolean hasNext() { return !heap.isEmpty(); }
            public Reading next() {
                Head h = heap.poll();
                if (h == null) throw new NoSuchElementException();
                if (h.rest().hasNext()) heap.add(new Head(h.rest().next(), h.rest()));
                return h.reading();
            }
        };
    }
}
```

**Answers to the follow-ups:**

Q: How do you break ties on equal timestamps?  
I include a deterministic second key in the heap entry, here the sensor id, so equal timestamps always come out in the same order and the result is reproducible. If the order matters physically, for example IMU before camera, I use an explicit sensor priority as the second key.

Q: What if one stream stalls?  
A plain merge would block forever waiting for it. I use a watermark: I only emit items older than the minimum of each stream's latest timestamp, minus a tolerance. If a stream has been silent longer than a timeout, I drop it from the watermark calculation and flag it, so the rest keep flowing and the gap is visible.

Q: Why a heap and not merging pairwise?  
A heap keeps one item per stream, so each output costs O(log k), and the iterator works on endless streams. Pairwise merging is also O(N log k) overall but needs the streams to be finite and allocates intermediate lists.

#### Reorder out-of-order messages by sequence number

_P2 · Role inferred_

**Why Scout might ask it:** Radio links drop, duplicate and reorder packets. A control loop must stay live rather than wait forever for a lost packet.

**Approach:** Hold arrivals in a dict keyed by sequence. Deliver while the next expected sequence is present. Drop duplicates and late arrivals. If a gap stays open too long, skip to the smallest pending sequence.

**Complexity:** O(1) amortized per message.

**Follow-ups to expect:** Skip on time instead of count. Sequence wrap-around (compare modulo 2^16). For control commands, latest-wins is often better than in-order.

> **Say it:** “For telemetry I want in-order delivery, but never at the cost of liveness, so a gap that stays open is skipped and counted.”

**Solution (Java 21):**

```java
import java.util.*;

/** Deliver messages in sequence order. Out-of-order arrivals wait; duplicates are dropped.
 *  If a gap stays open for more than maxWait later arrivals, skip it so control stays live. */
class ReorderBuffer<T> {
    private final TreeMap<Long, T> pending = new TreeMap<>();
    private final int maxWait;
    private long nextSeq = 0;
    private int waited = 0;

    ReorderBuffer(int maxWait) { this.maxWait = maxWait; }

    List<T> push(long seq, T msg) {
        if (seq < nextSeq || pending.containsKey(seq)) return List.of();   // duplicate or too late
        pending.put(seq, msg);
        List<T> out = drain();
        if (out.isEmpty() && !pending.isEmpty() && ++waited > maxWait) {
            nextSeq = pending.firstKey();                                   // give up on the gap
            out = drain();
        }
        return out;
    }

    private List<T> drain() {
        List<T> out = new ArrayList<>();
        while (pending.containsKey(nextSeq)) {
            out.add(pending.remove(nextSeq));
            nextSeq++;
            waited = 0;
        }
        return out;
    }
}
```

**Answers to the follow-ups:**

Q: How would you skip a gap based on time instead of count?  
I record when the first message after a gap arrived. On each push, and on a periodic tick, I check whether that's older than the maximum wait, say 100 milliseconds; if so, I skip to the smallest pending sequence. The tick matters, because without it a gap is only checked when another message arrives.

Q: How do you handle sequence numbers that wrap around?  
With 16-bit sequences I compare using serial-number arithmetic: a is newer than b if `(a − b) mod 65536` is between 1 and 32767. So 2 counts as newer than 65534. I never compare raw values once the sequence can wrap.

Q: When is latest-wins better than in-order delivery?  
For control setpoints and state updates. If I've received command 7, command 6 is already out of date, so I apply only messages newer than the last applied one and drop the rest. In-order delivery is for event logs, where every message matters.

### C. Grids, graphs and planning

Path planning and coverage are the most natural classic-DSA questions for an autonomy company. If you get a standard LeetCode round, this is where it will probably come from.

#### Shortest path on an occupancy grid (BFS) and reconstruct the path

_P1 · Common_  pattern · [practice link](https://leetcode.com/problems/shortest-path-in-binary-matrix/)

**Why Scout might ask it:** A robot on a map with obstacles is the textbook warm-up for autonomy teams. Return the path, not just its length.

**Approach:** BFS from start; store each cell's parent when first seen; on reaching the goal, walk parents back. Check blocked start or goal first.

**Complexity:** O(R × C) time and space.

**Follow-ups to expect:** 8-directional moves (LC 1091). Weighted terrain (go to A\*). Multiple robots or moving obstacles (time as a third dimension).

> **Say it:** “On an unweighted grid, BFS gives the shortest path because it visits cells in order of distance, and the parent map lets me rebuild the route.”

**Solution (Java 21):**

```java
import java.util.*;

final class GridPath {
    private static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

    /** grid rows as strings, '#' = obstacle, 4-directional moves.
     *  Returns the path as {row, col} cells, or an empty list if there is none. */
    static List<int[]> shortestPath(String[] grid, int[] start, int[] goal) {
        int rows = grid.length, cols = grid[0].length();
        if (grid[start[0]].charAt(start[1]) == '#' || grid[goal[0]].charAt(goal[1]) == '#') return List.of();
        int s = start[0] * cols + start[1], g = goal[0] * cols + goal[1];
        int[] parent = new int[rows * cols];
        Arrays.fill(parent, -2);                 // -2 = unseen, -1 = the start
        parent[s] = -1;
        ArrayDeque<Integer> q = new ArrayDeque<>();
        q.add(s);
        while (!q.isEmpty()) {
            int cur = q.poll();
            if (cur == g) {
                LinkedList<int[]> path = new LinkedList<>();
                for (int c = cur; c != -1; c = parent[c]) path.addFirst(new int[]{c / cols, c % cols});
                return path;
            }
            int r = cur / cols, c = cur % cols;
            for (int[] d : DIRS) {
                int nr = r + d[0], nc = c + d[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols
                        && grid[nr].charAt(nc) != '#' && parent[nr * cols + nc] == -2) {
                    parent[nr * cols + nc] = cur;
                    q.add(nr * cols + nc);
                }
            }
        }
        return List.of();
    }
}
```

**Answers to the follow-ups:**

Q: How does it change with 8-directional moves?  
I add the four diagonal offsets. If diagonal moves cost the same, BFS still works. If they cost √2, the graph is weighted, so I switch to Dijkstra or A\*. I'd also ask whether the robot can cut a corner between two blocked cells, because a real vehicle usually can't.

Q: What changes if terrain has different costs?  
BFS no longer gives the cheapest path, because it counts steps, not cost. I switch to Dijkstra, or A\* with an admissible heuristic, which is the next problem.

Q: How would you handle several robots or moving obstacles?  
I add time to the state: a node is (row, column, time), and a move is valid only if that cell is free at that time. For several robots, prioritized planning is the simple version: plan one robot at a time and reserve its cells in a space-time table. For optimal plans I'd name conflict-based search.

Q: What if the map is huge?  
I'd use A\* to explore fewer cells, keep visited cells in a `BitSet` or a primitive array as my code does, rather than a set of objects, or plan on a coarser grid first and refine locally. Bidirectional BFS also roughly halves the search depth.

#### A\* on a weighted terrain grid

_P1 · Role inferred_

**Why Scout might ask it:** The natural follow-up to BFS: mud, slopes or threat zones cost more. Being able to explain admissibility shows you understand planning, not just the code.

**Approach:** Dijkstra plus a heuristic. Priority = cost so far + Manhattan distance × the cheapest cell cost, which never overestimates, so the first time the goal is popped the path is optimal. Skip stale heap entries.

**Complexity:** O(E log V) worst case; usually far fewer nodes than Dijkstra.

**Follow-ups to expect:** Why must the heuristic be admissible? What happens with diagonal moves (use octile distance)? Replanning when the map changes (D\* Lite, by name).

> **Say it:** “A\* is Dijkstra with a hint. As long as the hint never overestimates the remaining cost, the answer is still optimal, and it explores far fewer cells.”

**Solution (Java 21):**

```java
import java.util.*;

record PathResult(int cost, List<int[]> path) {}

final class AStar {
    private static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

    /** cost[r][c] = cost to enter a cell; -1 = impassable. Manhattan distance times the
     *  cheapest cell cost never overestimates, so the first path popped at the goal is optimal. */
    static Optional<PathResult> search(int[][] cost, int[] start, int[] goal) {
        int rows = cost.length, cols = cost[0].length;
        int minCost = Arrays.stream(cost).flatMapToInt(Arrays::stream).filter(v -> v >= 0).min().orElse(1);
        int s = start[0] * cols + start[1], g = goal[0] * cols + goal[1];
        int[] best = new int[rows * cols];
        int[] parent = new int[rows * cols];
        Arrays.fill(best, Integer.MAX_VALUE);
        best[s] = 0;
        parent[s] = -1;
        PriorityQueue<int[]> heap = new PriorityQueue<>(Comparator.comparingInt(e -> e[0]));  // {f, g, cell}
        heap.add(new int[]{h(s, cols, goal, minCost), 0, s});
        while (!heap.isEmpty()) {
            int[] e = heap.poll();
            int gCost = e[1], cur = e[2];
            if (gCost > best[cur]) continue;                       // stale heap entry
            if (cur == g) {
                LinkedList<int[]> path = new LinkedList<>();
                for (int c = cur; c != -1; c = parent[c]) path.addFirst(new int[]{c / cols, c % cols});
                return Optional.of(new PathResult(gCost, path));
            }
            int r = cur / cols, c = cur % cols;
            for (int[] d : DIRS) {
                int nr = r + d[0], nc = c + d[1];
                if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || cost[nr][nc] < 0) continue;
                int next = nr * cols + nc, ng = gCost + cost[nr][nc];
                if (ng < best[next]) {
                    best[next] = ng;
                    parent[next] = cur;
                    heap.add(new int[]{ng + h(next, cols, goal, minCost), ng, next});
                }
            }
        }
        return Optional.empty();
    }

    private static int h(int cell, int cols, int[] goal, int minCost) {
        return (Math.abs(cell / cols - goal[0]) + Math.abs(cell % cols - goal[1])) * minCost;
    }
}
```

**Answers to the follow-ups:**

Q: Why does the heuristic have to be admissible?  
If the heuristic overestimates, A\* can rank a node on the true best path below a worse path and return the goal through the worse one first. If it never overestimates, any path to the goal that comes off the heap is at least as cheap as every alternative still on the heap. If it's also consistent, each node is finalized on its first pop.

Q: What heuristic do you use with diagonal moves?  
Octile distance: with dx and dy the absolute differences, h = (dx + dy) + (√2 − 2) × min(dx, dy), times the minimum cell cost. Manhattan distance would overestimate once diagonals are allowed, so it's no longer admissible.

Q: What if the map changes while the robot drives?  
Replanning from scratch with A\* is fine on small maps. On large maps, incremental planners such as D\* Lite reuse the previous search and only repair the part affected by the changed cells, which is why they were built for robots discovering obstacles.

Q: What if you need an answer fast and it doesn't have to be optimal?  
Weighted A\*: multiply the heuristic by a factor above 1. It explores far fewer nodes and the cost is at most that factor times the optimum.

#### Network Delay Time (Dijkstra)

_P2 · Common_  pattern · [practice link](https://leetcode.com/problems/network-delay-time/)

**Why Scout might ask it:** Message propagation across a mesh of vehicles, or travel time across a road graph.

**Approach:** Adjacency list, min-heap of (dist, node), finalize a node the first time it is popped.

**Complexity:** O(E log V).

**Follow-ups to expect:** Negative weights (Bellman-Ford). Only k hops allowed (LC 787).

> **Say it:** “Each node is finalized the first time it comes off the heap, because all weights are non-negative.”

**Solution (Java 21):**

```java
import java.util.*;

final class NetworkDelay {
    /** LC 743: time for a signal from node k to reach all n nodes (1-indexed), or -1. */
    static int networkDelayTime(int[][] times, int n, int k) {
        List<List<int[]>> adj = new ArrayList<>();
        for (int i = 0; i <= n; i++) adj.add(new ArrayList<>());
        for (int[] t : times) adj.get(t[0]).add(new int[]{t[1], t[2]});
        int[] dist = new int[n + 1];
        Arrays.fill(dist, -1);
        PriorityQueue<int[]> heap = new PriorityQueue<>(Comparator.comparingInt(e -> e[0]));
        heap.add(new int[]{0, k});
        int reached = 0, latest = 0;
        while (!heap.isEmpty()) {
            int[] e = heap.poll();
            int d = e[0], u = e[1];
            if (dist[u] != -1) continue;          // already finalized
            dist[u] = d;
            reached++;
            latest = d;
            for (int[] edge : adj.get(u)) {
                if (dist[edge[0]] == -1) heap.add(new int[]{d + edge[1], edge[0]});
            }
        }
        return reached == n ? latest : -1;
    }
}
```

**Answers to the follow-ups:**

Q: What if some weights are negative?  
Dijkstra breaks, because a node can be finalized before a cheaper path through a negative edge is found. I'd use Bellman-Ford, which relaxes all edges V − 1 times and can detect negative cycles, at O(V × E).

Q: What if you can use at most k hops?  
That's LC 787. I run Bellman-Ford for k + 1 rounds, copying the distance array each round so one round can't chain several edges. Or I run Dijkstra on the state (node, hops used).

Q: Why not finalize a node when you push it?  
A cheaper path to it may still be found later. Only when it's popped as the minimum is its distance final, because every other path still in the heap is at least as long.

#### Number of Islands

_P2 · Common_  pattern · [practice link](https://leetcode.com/problems/number-of-islands/)

**Why Scout might ask it:** Counting connected regions: unexplored areas, detected clusters, or separate no-go zones.

**Approach:** Scan cells; on each unvisited land cell, increment the count and flood-fill with an explicit stack.

**Complexity:** O(R × C).

**Follow-ups to expect:** Max area (LC 695). Islands appearing over time (union-find, LC 305). Why an explicit stack instead of recursion.

> **Say it:** “Each new unvisited land cell starts a flood fill, so the number of fills is the number of islands.”

**Solution (Java 21):**

```java
import java.util.ArrayDeque;

final class Islands {
    /** LC 200 with an explicit stack, so a very large island can't overflow the call stack. */
    static int numIslands(char[][] grid) {
        int rows = grid.length, cols = grid[0].length, count = 0;
        boolean[][] seen = new boolean[rows][cols];
        int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] != '1' || seen[r][c]) continue;
                count++;
                ArrayDeque<int[]> stack = new ArrayDeque<>();
                stack.push(new int[]{r, c});
                seen[r][c] = true;
                while (!stack.isEmpty()) {
                    int[] cell = stack.pop();
                    for (int[] d : dirs) {
                        int nr = cell[0] + d[0], nc = cell[1] + d[1];
                        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == '1' && !seen[nr][nc]) {
                            seen[nr][nc] = true;
                            stack.push(new int[]{nr, nc});
                        }
                    }
                }
            }
        }
        return count;
    }
}
```

**Answers to the follow-ups:**

Q: How do you find the largest island?  
The same scan, but each flood fill returns the number of cells it visited, and I keep the maximum. That's LC 695.

Q: What if land appears over time?  
That's LC 305. I use union-find: each new land cell starts as its own set, the count goes up by one, and I union it with each land neighbour, lowering the count on every successful union. With path compression and union by rank each addition is nearly O(1).

Q: Why an explicit stack instead of recursion?  
Recursive DFS uses one stack frame per cell. On a 1000 by 1000 map, a single island can be a million cells deep, which throws `StackOverflowError` with the default thread stack. An explicit `ArrayDeque` lives on the heap and has no such limit.

#### Order mission tasks with dependencies (topological sort)

_P2 · Common_  pattern · [practice link](https://leetcode.com/problems/course-schedule-ii/)

**Why Scout might ask it:** Mission plans are dependency graphs: preflight before launch, survey before report. LC 210 (Course Schedule II).

**Approach:** Kahn's algorithm: count in-degrees, start from zero-in-degree tasks, and report a cycle if not every task is output.

**Complexity:** O(V + E).

**Follow-ups to expect:** Run independent tasks in parallel (process level by level). Minimum total time when tasks have durations (longest path in a DAG).

> **Say it:** “If the queue empties before every task is placed, the leftovers are in a cycle, and I report which ones.”

**Solution (Java 21):**

```java
import java.util.*;

final class MissionPlanner {
    /** LC 210 shape. deps are {before, after} pairs. Returns a valid order or throws on a cycle. */
    static List<String> missionOrder(List<String> tasks, List<String[]> deps) {
        Map<String, Integer> indegree = new HashMap<>();
        Map<String, List<String>> next = new HashMap<>();
        for (String t : tasks) indegree.put(t, 0);
        for (String[] d : deps) {
            next.computeIfAbsent(d[0], k -> new ArrayList<>()).add(d[1]);
            indegree.merge(d[1], 1, Integer::sum);
        }
        ArrayDeque<String> q = new ArrayDeque<>();
        tasks.stream().filter(t -> indegree.get(t) == 0).sorted().forEach(q::add);
        List<String> order = new ArrayList<>();
        while (!q.isEmpty()) {
            String t = q.poll();
            order.add(t);
            for (String n : next.getOrDefault(t, List.of())) {
                if (indegree.merge(n, -1, Integer::sum) == 0) q.add(n);
            }
        }
        if (order.size() != tasks.size()) {
            List<String> stuck = tasks.stream().filter(t -> indegree.get(t) > 0).toList();
            throw new IllegalStateException("dependency cycle among " + stuck);
        }
        return order;
    }
}
```

**Answers to the follow-ups:**

Q: How do you run independent tasks in parallel?  
I process Kahn's algorithm level by level: everything with in-degree zero right now can run at the same time. When a task finishes, I decrement its successors and start any that reach zero. The number of levels is the minimum number of rounds.

Q: What's the minimum total time if tasks have durations?  
It's the longest path through the DAG, the critical path. I process tasks in topological order and set each task's finish time to its duration plus the maximum finish time of its prerequisites. The largest finish time is the answer, and the tasks on that path are the ones to speed up.

Q: How do you report which tasks are in the cycle?  
The tasks left with positive in-degree are in a cycle or depend on one. To print the cycle itself, I run a DFS with three colours on those tasks and report the path when I hit a node that's still on the stack.

#### Assign robots to targets with minimum total distance

_P3 · Role inferred_  · [practice link](https://leetcode.com/problems/campus-bikes-ii/)

**Why Scout might ask it:** Multi-robot coordination is the Fury Orchestration team's stated focus. LC 1066 (Campus Bikes II) is the coding-sized version.

**Approach:** Bitmask DP: for robot i, try every unused target and recurse. Memoize on (i, used mask). Mention the Hungarian algorithm for large teams.

**Complexity:** O(n × 2^m × m).

**Follow-ups to expect:** Greedy by nearest pair is fast but not optimal; give a counterexample. Minimize the maximum distance instead (binary search plus matching).

> **Say it:** “For a small team I'd do exact bitmask DP; at scale this is the assignment problem, and I'd use the Hungarian algorithm rather than greedy, which can be badly wrong.”

**Solution (Java 21):**

```java
import java.util.Arrays;

final class Assignment {
    /** Give each robot a distinct target, minimizing total Manhattan distance.
     *  Bitmask DP over targets, O(n * 2^m * m); fine for m up to about 15 (LC 1066 shape).
     *  For larger teams, use the Hungarian algorithm. */
    static int minTotalDistance(int[][] robots, int[][] targets) {
        int[][] memo = new int[robots.length][1 << targets.length];
        for (int[] row : memo) Arrays.fill(row, -1);
        return solve(0, 0, robots, targets, memo);
    }

    private static int solve(int i, int used, int[][] robots, int[][] targets, int[][] memo) {
        if (i == robots.length) return 0;
        if (memo[i][used] != -1) return memo[i][used];
        int best = Integer.MAX_VALUE;
        for (int j = 0; j < targets.length; j++) {
            if ((used & (1 << j)) != 0) continue;
            int d = Math.abs(robots[i][0] - targets[j][0]) + Math.abs(robots[i][1] - targets[j][1]);
            best = Math.min(best, d + solve(i + 1, used | (1 << j), robots, targets, memo));
        }
        return memo[i][used] = best;
    }
}
```

**Answers to the follow-ups:**

Q: Why isn't greedy nearest-pair optimal?  
Take robots at 0 and 2 on a line and targets at 1 and 4. Greedy takes the closest pair first; robot 0 and robot 2 are both 1 from target 1, and if it gives target 1 to robot 2, robot 0 has to travel 4, for a total of 5. The optimal assignment is robot 0 to 1 and robot 2 to 4, a total of 3. Greedy has no way to see the cost it forces on the others.

Q: How do you scale to a large team?  
This is the assignment problem. The Hungarian algorithm solves it optimally in O(n³), and in an interview I'd name it rather than code it; in production I'd use a tested library implementation. For a fleet that re-plans continuously, auction algorithms are popular because each robot can bid in a distributed way.

Q: What if you want to minimize the longest trip instead of the total?  
That's the bottleneck assignment. I binary-search a distance limit D, keep only robot-target pairs within D, and check whether a perfect bipartite matching exists. The smallest D with a matching is the answer.

### D. Intervals and scheduling

Mission windows, sensor coverage and vehicle availability are interval problems.

#### Merge coverage windows, and the fewest vehicles for overlapping missions

_P2 · Common_  pattern · [practice link](https://leetcode.com/problems/merge-intervals/)

**Why Scout might ask it:** LC 56 and LC 253 (Meeting Rooms II) are among the most asked problems anywhere, and they map directly onto fleet scheduling.

**Approach:** Merge: sort by start and extend the last interval while they overlap. Vehicles: sort by start and keep a min-heap of end times; reuse a vehicle when the earliest end ≤ the new start.

**Complexity:** O(n log n).

**Follow-ups to expect:** Are touching intervals overlapping? (Decide out loud.) Add a turnaround time between missions. Return which vehicle flies which mission.

> **Say it:** “The heap holds the end time of every vehicle in use, so its size at the end is the number of vehicles needed.”

**Solution (Java 21):**

```java
import java.util.*;

final class Intervals {
    /** LC 56: merge overlapping sensor coverage windows. */
    static int[][] merge(int[][] intervals) {
        int[][] sorted = intervals.clone();
        Arrays.sort(sorted, Comparator.comparingInt(iv -> iv[0]));
        List<int[]> out = new ArrayList<>();
        for (int[] iv : sorted) {
            if (!out.isEmpty() && iv[0] <= out.get(out.size() - 1)[1]) {
                int[] last = out.get(out.size() - 1);
                last[1] = Math.max(last[1], iv[1]);
            } else {
                out.add(new int[]{iv[0], iv[1]});
            }
        }
        return out.toArray(new int[0][]);
    }

    /** LC 253 shape: fewest vehicles so no vehicle flies two overlapping missions. */
    static int minVehicles(int[][] missions) {
        int[][] sorted = missions.clone();
        Arrays.sort(sorted, Comparator.comparingInt(m -> m[0]));
        PriorityQueue<Integer> ends = new PriorityQueue<>();      // end time of each vehicle in use
        for (int[] m : sorted) {
            if (!ends.isEmpty() && ends.peek() <= m[0]) ends.poll();   // reuse the vehicle that frees first
            ends.add(m[1]);
        }
        return ends.size();
    }
}
```

**Answers to the follow-ups:**

Q: Do touching intervals overlap?  
I decide it out loud and say so. For coverage windows, \[1, 3\] and \[3, 5\] are continuous, so I merge them, using `<=`. For vehicles, a mission ending at 3 frees the vehicle for one starting at 3, so I reuse it, also using `<=` against the earliest end. If there's a turnaround time, that changes.

Q: How do you add turnaround time between missions?  
I add the turnaround to each end time before pushing it on the heap. A vehicle is free for the next mission only if its end plus turnaround is at or before the new start.

Q: How do you return which vehicle flies which mission?  
I store (end time, vehicle id) in the heap. When I reuse a vehicle I pop its id and record the mission against it; when I need a new one I allocate the next id. The output is a mission-to-vehicle map plus the count.

#### Priority command queue with cancel

_P2 · Role inferred_

**Why Scout might ask it:** Abort or return-to-base must jump the queue, and operators cancel commands. Tests heaps, stable ordering and lazy deletion.

**Approach:** `PriorityQueue` of records ordered by (priority, sequence). The sequence keeps FIFO order within a priority. Cancel adds the id to a set; pop skips cancelled items.

**Complexity:** O(log n) push and pop.

**Follow-ups to expect:** Change the priority of a queued command. Thread safety. Bounded size.

> **Say it:** “The sequence counter makes equal-priority commands come out in arrival order, and lazy deletion keeps cancel O(1).”

**Solution (Java 21):**

```java
import java.util.*;

/** Priority queue of commands: FIFO within a priority, and cancel by id (lazy delete).
 *  Lower number = more urgent (0 = abort / return to base). */
class CommandQueue {
    private record Command(int priority, long seq, String id, String payload) {}
    private final PriorityQueue<Command> heap = new PriorityQueue<>(
        Comparator.comparingInt(Command::priority).thenComparingLong(Command::seq));
    private final Set<String> cancelled = new HashSet<>();
    private long seq = 0;

    void push(String id, int priority, String payload) {
        heap.add(new Command(priority, seq++, id, payload));
    }

    void cancel(String id) { cancelled.add(id); }

    /** Returns {id, payload}, or null when nothing is left. */
    String[] pop() {
        while (!heap.isEmpty()) {
            Command c = heap.poll();
            if (!cancelled.remove(c.id())) return new String[]{c.id(), c.payload()};
        }
        return null;
    }
}
```

**Answers to the follow-ups:**

Q: How do you change the priority of a queued command?  
Same lazy-deletion idea: I mark the old entry as stale and push a new entry with the new priority, keeping a map from command id to its live entry. On pop, I skip entries that aren't the live one. That keeps every operation O(log n) without a heap that supports updates.

Q: How do you make it thread-safe?  
A lock around push, cancel and pop, plus a condition variable so a consumer can block on pop until a command arrives. Or use `PriorityBlockingQueue`, which already does that, with my cancel set kept in a `ConcurrentHashMap.newKeySet()`.

Q: What if the queue must be bounded?  
When it's full, I reject new low-priority commands with an explicit error so the operator knows. I never drop a safety command such as abort; those go through a separate channel that bypasses the queue.

### E. Geometry and coordinate frames

Expect at least one question that needs simple 2D maths. These are easy to get wrong under pressure, so practise them.

#### K closest points (nearest threats or targets)

_P2 · Common_  pattern · [practice link](https://leetcode.com/problems/k-closest-points-to-origin/)

**Why Scout might ask it:** LC 973 in a defense setting: the k nearest detections to a vehicle.

**Approach:** Max-heap of size k on squared distance; replace the top when a closer point arrives.

**Complexity:** O(n log k).

**Follow-ups to expect:** Quickselect for average O(n). A stream of points (the heap already handles it). Many queries over a fixed set (k-d tree, by name).

> **Say it:** “A size-k max-heap keeps the k best so far, and squared distance avoids a square root without changing the order.”

**Solution (Java 21):**

```java
import java.util.*;

final class Nearest {
    /** LC 973: max-heap of size k on squared distance, O(n log k). Returns closest first. */
    static int[][] kClosest(int[][] points, int k) {
        Comparator<int[]> byDist = Comparator.comparingLong(p -> (long) p[0] * p[0] + (long) p[1] * p[1]);
        PriorityQueue<int[]> heap = new PriorityQueue<>(byDist.reversed());
        for (int[] p : points) {
            heap.add(p);
            if (heap.size() > k) heap.poll();            // drop the farthest
        }
        int[][] out = heap.toArray(new int[0][]);
        Arrays.sort(out, byDist);
        return out;
    }
}
```

**Answers to the follow-ups:**

Q: How would you get average O(n)?  
Quickselect on squared distance: partition around a random pivot, then recurse only into the side that contains the k-th position. Average O(n), worst case O(n²), and it reorders the input in place.

Q: What if points arrive as a stream?  
The size-k max-heap already handles it: each new point costs O(log k), and the heap always holds the current k closest.

Q: What if there are many queries against the same points?  
I'd build a spatial index once, a k-d tree or a uniform grid, and answer each query in roughly O(log n + k). In Java I'd use an existing spatial index, such as the STRtree in the JTS library, rather than write my own.

#### Point in polygon (geofence check)

_P2 · Role inferred_

**Why Scout might ask it:** Keep-in and keep-out zones are a basic safety check before an agent sends a waypoint to a vehicle.

**Approach:** Ray casting: count how many edges a horizontal ray from the point crosses; odd means inside. Handle the on-edge case explicitly, and say what you chose.

**Complexity:** O(vertices).

**Follow-ups to expect:** Concave polygons (works). Many points against one polygon (bounding box first). Latitude and longitude (project to a local metric frame first).

> **Say it:** “I count edge crossings of a ray from the point. An odd count means inside, and I treat points on the boundary as inside, because for a keep-out zone that's the safe choice.”

**Solution (Java 21):**

```java
final class Geofence {
    /** Ray casting. poly: vertices in order as {x, y}. Points on an edge count as inside. */
    static boolean contains(double[][] poly, double x, double y) {
        boolean inside = false;
        for (int i = 0, n = poly.length; i < n; i++) {
            double x1 = poly[i][0], y1 = poly[i][1];
            double x2 = poly[(i + 1) % n][0], y2 = poly[(i + 1) % n][1];
            boolean collinear = (x2 - x1) * (y - y1) == (y2 - y1) * (x - x1);
            if (collinear && Math.min(x1, x2) <= x && x <= Math.max(x1, x2)
                          && Math.min(y1, y2) <= y && y <= Math.max(y1, y2)) {
                return true;                                     // on the boundary
            }
            if ((y1 > y) != (y2 > y)) {
                double xCross = x1 + (y - y1) * (x2 - x1) / (y2 - y1);
                if (x < xCross) inside = !inside;
            }
        }
        return inside;
    }
}
```

**Answers to the follow-ups:**

Q: Does it work for concave polygons?  
Yes. Ray casting counts crossings, so it works for any simple polygon, concave or not. My test includes an L shape for that reason. It doesn't handle self-intersecting polygons in a meaningful way, so I'd validate the zone when it's created.

Q: How do you make it fast for many points?  
First check the polygon's bounding box, which rejects most points in O(1). For many polygons, put their bounding boxes in an R-tree. For many points against one fixed zone, rasterize the polygon onto the map grid once and check a cell lookup.

Q: How do you handle latitude and longitude?  
Ray casting assumes a flat plane, so I project to a local metric frame first, for example east-north-up around the zone's centre, then run the same code. Over a few kilometres that's accurate enough. I also check for zones that cross the antimeridian.

Q: Why count a point on the edge as inside?  
For a keep-out zone, the safe answer is to treat the boundary as forbidden. For a keep-in zone I'd add a margin and require the vehicle to stay that far inside, because GPS error is metres, not zero.

#### Robot frame to world frame, and angle wrapping

_P2 · Role inferred_

**Why Scout might ask it:** Turning “object 2 m ahead” into map coordinates, and comparing headings, comes up whenever model output becomes a waypoint.

**Approach:** Rotate by the heading, then translate. The inverse is translate, then rotate by minus the heading. Normalize angles to (−π, π\] before comparing.

**Complexity:** O(1).

**Follow-ups to expect:** 3D with quaternions (name it). Averaging angles (use the mean of sin and cos, not of the angles).

> **Say it:** “Rotate then translate to go from the robot frame to the world, and I always wrap angles before comparing them, otherwise 359° and 1° look far apart.”

**Solution (Java 21):**

```java
final class Frames {
    /** A detection at (px, py) in the robot's frame (x forward, y left) -> world frame. */
    static double[] bodyToWorld(double robotX, double robotY, double heading, double px, double py) {
        double c = Math.cos(heading), s = Math.sin(heading);
        return new double[]{robotX + c * px - s * py, robotY + s * px + c * py};
    }

    static double[] worldToBody(double robotX, double robotY, double heading, double wx, double wy) {
        double dx = wx - robotX, dy = wy - robotY;
        double c = Math.cos(heading), s = Math.sin(heading);
        return new double[]{c * dx + s * dy, -s * dx + c * dy};
    }

    /** Normalize to (-pi, pi]; do this before comparing or differencing headings. */
    static double wrapAngle(double a) {
        a = (a + Math.PI) % (2 * Math.PI);
        if (a <= 0) a += 2 * Math.PI;
        return a - Math.PI;
    }
}
```

**Answers to the follow-ups:**

Q: How does it extend to 3D?  
Orientation becomes a rotation in 3D, which I'd represent as a quaternion or a 3×3 rotation matrix, and the transform is p_world = R × p_body + t. Quaternions avoid gimbal lock and are cheap to compose. In ROS I'd use tf2, which tracks the chain of frames over time.

Q: How do you average angles?  
Not by averaging the numbers, because the mean of 359° and 1° would come out as 180°. I average the sines and the cosines separately and take `atan2` of the two averages, which gives 0°.

Q: Why is the timestamp of the transform important?  
The robot moves between when the camera saw the object and when I process it. I need the robot's pose at the image's timestamp, interpolated from the pose history, otherwise a fast vehicle puts the detection metres from where it really is.

#### IoU and non-max suppression

_P3 · Role inferred_

**Why Scout might ask it:** A common perception coding question for AI and robotics teams; the Fury team builds “real-time perception and decision-making systems”.

**Approach:** IoU = intersection area / union area. NMS: sort by score, keep the best box, drop boxes that overlap it above the threshold, repeat.

**Complexity:** O(n²) worst case.

**Follow-ups to expect:** Per-class NMS. Soft-NMS. Make it faster.

> **Say it:** “Keep the most confident box, remove the ones that are clearly the same object, and repeat.”

**Solution (Java 21):**

```java
import java.util.*;

final class Detections {
    /** Boxes as {x1, y1, x2, y2}. */
    static double iou(double[] a, double[] b) {
        double iw = Math.max(0, Math.min(a[2], b[2]) - Math.max(a[0], b[0]));
        double ih = Math.max(0, Math.min(a[3], b[3]) - Math.max(a[1], b[1]));
        double inter = iw * ih;
        double union = area(a) + area(b) - inter;
        return union == 0 ? 0 : inter / union;
    }

    private static double area(double[] r) { return (r[2] - r[0]) * (r[3] - r[1]); }

    /** Keep the best box, drop others that overlap it more than thresh, repeat. */
    static List<Integer> nms(double[][] boxes, double[] scores, double thresh) {
        List<Integer> order = new ArrayList<>();
        for (int i = 0; i < boxes.length; i++) order.add(i);
        order.sort((i, j) -> Double.compare(scores[j], scores[i]));
        List<Integer> keep = new ArrayList<>();
        while (!order.isEmpty()) {
            int best = order.remove(0);
            keep.add(best);
            order.removeIf(i -> iou(boxes[best], boxes[i]) > thresh);
        }
        return keep;
    }
}
```

**Answers to the follow-ups:**

Q: How do you handle several classes?  
I run NMS separately for each class, so a person box never suppresses a vehicle box. A common trick is to offset each class's boxes by a large amount so one batched call never overlaps classes.

Q: What is Soft-NMS?  
Instead of deleting overlapping boxes, it lowers their scores in proportion to the overlap. That keeps detections of objects that really are close together, such as vehicles in a convoy, which hard NMS tends to drop.

Q: How would you make it faster?  
Store boxes in primitive arrays rather than objects, precompute the areas, and sort the indices once. For many boxes, bucket them on a coarse grid so each box is only compared with nearby ones. In production NMS usually runs on the GPU inside the model's inference runtime, so the Java side gets boxes that are already filtered.

### F. Object-oriented and design coding

A senior loop at a startup often has one round where you build a small component and then extend it.

#### LRU cache

_P2 · Common_  pattern · [practice link](https://leetcode.com/problems/lru-cache/)

**Why Scout might ask it:** LC 146 is asked at most companies; for an agent harness, caching tool or map results is a natural framing.

**Approach:** A `LinkedHashMap` built in access order, with `removeEldestEntry` returning true when the size passes capacity. Be ready to write the `HashMap` plus doubly linked list version if asked not to use it.

**Complexity:** O(1) per operation.

**Follow-ups to expect:** TTL expiry. Thread safety. Size by bytes, not by count.

> **Say it:** “The hash map gives O(1) lookup and the linked order tells me which key is least recently used.”

**Solution (Java 21):**

```java
import java.util.LinkedHashMap;
import java.util.Map;

/** LC 146. A LinkedHashMap in access order already is an LRU list; be ready to also write it
 *  with a HashMap plus a doubly linked list. */
class LRUCache {
    private final int capacity;
    private final LinkedHashMap<Integer, Integer> map;

    LRUCache(int capacity) {
        this.capacity = capacity;
        this.map = new LinkedHashMap<>(16, 0.75f, true) {     // true = access order
            @Override
            protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
                return size() > LRUCache.this.capacity;
            }
        };
    }

    int get(int key) { return map.getOrDefault(key, -1); }

    void put(int key, int value) { map.put(key, value); }
}
```

**Answers to the follow-ups:**

Q: Can you write it without LinkedHashMap?  
Yes. A dictionary maps each key to a node in a doubly linked list, with sentinel head and tail nodes. Get moves the node to the front. Put either updates and moves the node, or inserts a new node at the front and, when over capacity, removes the node before the tail and deletes its key from the dictionary. Every operation is O(1).

Q: How do you add expiry?  
I store an expiry time with each value and treat expired entries as missing on get, deleting them then. To stop expired entries using memory, I also sweep from the least recently used end, since those are most likely to be expired.

Q: How do you make it thread-safe?  
A single lock around get and put, because even get changes the order in an access-ordered map, or I wrap it with `Collections.synchronizedMap`. If contention matters, I shard the cache into several LRUs by key hash, each with its own lock. In production I'd use Caffeine, which does this well.

Q: What if you need to limit by bytes?  
I track the size of each value and a running total, and evict from the least recently used end until the total is under the limit.

#### Topic-based pub/sub bus with wildcards and bounded queues

_P2 · Role inferred_

**Why Scout might ask it:** ROS and ROS 2 are named in the postings. A small publish/subscribe bus tests interface design and back-pressure thinking.

**Approach:** Compile each pattern to a regex where `*` matches one segment, and keep a list of (pattern, queue, depth). On publish, match each pattern and append; drop the oldest when a queue is over its depth, so a slow consumer loses old data, not new.

**Complexity:** O(subscribers) per publish.

**Follow-ups to expect:** Index exact topics in a dict for speed. Delivery guarantees (best effort vs reliable, as in ROS 2 QoS). Async delivery on worker threads.

> **Say it:** “For sensor data the newest message matters most, so a full queue drops the oldest, which matches a keep-last QoS policy in ROS 2.”

**Solution (Java 21):**

```java
import java.util.*;
import java.util.regex.Pattern;

record TopicMessage(String topic, Object payload) {}

// ROS-style topics: publish to "vehicle/3/gps"; subscribe to exact names or patterns where
// "*" matches one segment, like "vehicle/*/gps". Each subscriber keeps only its newest
// depth messages, so a slow consumer loses old data, not new.
class Bus {
    private record Subscription(Pattern pattern, Deque<TopicMessage> queue, int depth) {}
    private final List<Subscription> subs = new ArrayList<>();

    Deque<TopicMessage> subscribe(String pattern, int depth) {
        Deque<TopicMessage> q = new ArrayDeque<>();
        subs.add(new Subscription(compile(pattern), q, depth));
        return q;
    }

    int publish(String topic, Object payload) {
        int delivered = 0;
        for (Subscription s : subs) {
            if (!s.pattern().matcher(topic).matches()) continue;
            s.queue().addLast(new TopicMessage(topic, payload));
            if (s.queue().size() > s.depth()) s.queue().pollFirst();
            delivered++;
        }
        return delivered;
    }

    private static Pattern compile(String glob) {
        StringJoiner re = new StringJoiner("/");
        for (String part : glob.split("/", -1)) re.add(part.equals("*") ? "[^/]+" : Pattern.quote(part));
        return Pattern.compile(re.toString());
    }
}
```

**Answers to the follow-ups:**

Q: How do you make publishing faster?  
I index exact-topic subscribers in a `HashMap` for an O(1) lookup, and only run pattern matching for the wildcard subscribers. For many patterns, a trie over topic segments, where `*` is a child, finds matches without testing every pattern.

Q: What delivery guarantees would you offer?  
Like ROS 2 QoS: best-effort with keep-last for sensor streams, where a dropped message is fine and freshness matters; reliable with acknowledgements and retransmits for commands and state changes, where a gap is a bug. Each topic declares which one it needs.

Q: How do you deliver asynchronously?  
Each subscriber gets its own bounded `BlockingQueue` and its own worker thread (a virtual thread is cheap enough), so a slow callback can't block the publisher or the other subscribers. The publisher only enqueues.

## How to open the round

Read this aloud at the start of a practical or agent round, then adapt it.

> “Before I code, let me restate the problem and pin down a few assumptions. I'll treat the model as an untrusted component: its output gets parsed and validated before anything runs. I'll keep the tools behind a registry with a schema, so adding a tool is data, not new control flow. I'll cap the loop by steps and by time, and every failure becomes an observation the model can react to rather than an exception that kills the run. Anything that changes the physical world gets an idempotency key and, if it's dangerous, an approval gate. I'll start with the simplest loop that works end to end, write a test with a scripted fake model, and then add timeouts, retries and logging in that order. Does that match what you want to see?”

For a standard algorithm question:

> “Let me restate it and check the edge cases: empty input, a blocked start or goal, duplicates, and whether touching intervals count as overlapping. The brute force is … and costs …. A better approach is … because …. I'll code that, then walk through one example by hand and run the edge cases.”

**Questions worth asking at the end:** How does the harness sit between Fury and the vehicle's onboard autonomy? How do you evaluate an agent change in simulation before a field test? What is the latency budget from operator intent to vehicle command?

## Java patterns

| Need                     | Use                                                                                                   | Watch out for                                                                                                                                       |
|--------------------------|-------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Queue, stack, BFS        | `ArrayDeque`: `add/poll` as a queue, `push/pop` as a stack                                            | Avoid `Stack` and `LinkedList`; `ArrayDeque` rejects nulls.                                                                                         |
| Heap                     | `PriorityQueue` with `Comparator.comparingInt(...).thenComparingLong(...)`                            | It's a min-heap; use `.reversed()` or `Collections.reverseOrder()` for a max-heap. Add a sequence number for stable ties. `remove(Object)` is O(n). |
| Counting, grouping       | `map.merge(k, 1, Integer::sum)`, `computeIfAbsent(k, x -> new ArrayList<>())`                         | Don't compare boxed `Integer`s with `==` (only -128 to 127 are cached).                                                                             |
| Memoization              | `int[][] memo` filled with -1, or a `HashMap` keyed by a record                                       | Primitive arrays are much faster than maps of boxed keys.                                                                                           |
| Ordered map, LRU         | `TreeMap` (`firstKey`, `floorKey`, `ceilingKey`); `LinkedHashMap` in access order                     | `TreeMap` operations are O(log n).                                                                                                                  |
| Grids                    | Encode a cell as `r * cols + c`; keep `int[] parent` or `boolean[][] seen`                            | Deep recursion throws `StackOverflowError`; use an explicit stack.                                                                                  |
| Overflow                 | `long` for distances and sums; `Math.addExact` when it matters                                        | Write `(long) x * x`, not `(long) (x * x)`.                                                                                                         |
| Concurrency              | `CompletableFuture.supplyAsync`, `orTimeout`, `handle`; `Executors.newVirtualThreadPerTaskExecutor()` | `orTimeout` doesn't stop the task; `cancel(true)` on the executor's `Future` interrupts it.                                                         |
| Records and immutability | `record Tool(String name, ...)`, `List.of`, `Map.of`                                                  | `List.of` and `Map.of` are immutable and reject nulls.                                                                                              |
| Testable time            | Pass a `LongSupplier` clock and a sleeper interface into the constructor                              | Interviewers like this; it shows you test retries and rate limits without sleeping.                                                                 |

## 7-day practice plan

| Day | Focus                 | Do                                                                                                                                                                                                               |
|-----|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1   | Agent loop            | Write the agent loop from a blank file in 30 minutes with a scripted fake model and tests. Then add a step cap, a token budget and an approval gate.                                                             |
| 2   | Reliability           | Retry with backoff, parallel tools with timeouts, token bucket. Explain out loud which calls must never be retried.                                                                                              |
| 3   | Streams               | Byte framing, sliding window max, merge k streams, reorder buffer.                                                                                                                                               |
| 4   | Planning              | Grid BFS with path, A\* on weighted terrain, Dijkstra. Say why the heuristic is admissible.                                                                                                                      |
| 5   | Graphs and scheduling | Islands, topological sort, merge intervals, fewest vehicles, priority command queue.                                                                                                                             |
| 6   | Geometry and design   | Geofence, frame transforms, K closest, LRU, pub/sub bus. Skim NMS and robot assignment.                                                                                                                          |
| 7   | Mock                  | One 45-minute mock: build the agent loop, then extend it live with a new tool and a timeout. One 45-minute mock on a grid problem. Re-read the opening script and your Scout answers in the Expedia agent guide. |

## Sources

- **S1** Glassdoor: Scout AI interview reviews (Embedded Engineer, Feb 2026; Mission Operator, 2025). No coding questions listed. <https://www.glassdoor.com/Interview/Scout-AI-Interview-Questions-E10120070.htm>
- **S2** Scoutify: Scout AI interview process guide. Secondary; its questions are marked as likely, not reported. <https://scoutify.com/companies/scout-ai/interview/>
- **S3** Scout AI job posting: Software Engineer, Agent Harnessing (Sunnyvale). <https://startup.jobs/software-engineer-agent-harnessing-scout-ai-8135634>
- **S4** Scout AI job posting: Staff Software Engineer, Agent Harnessing (listing; the page could not be opened during research). <https://startup.jobs/staff-software-engineer-agent-harnessing-scout-ai-8780293>
- **S5** Scout AI job posting: Robotics Software Engineer. <https://resumegeni.com/jobs/robotics-software-engineer-scoutai-9e0df195d9>
- **S6** Scout AI job posting: AI Engineer, Fury Team. <https://builtin.com/job/ai-engineer-fury-team/7045992>
- **S7** PR Newswire: Scout AI emerges from stealth with a \$15M seed round, two DoD contracts and Fury (April 2025). <https://www.prnewswire.com/news-releases/scout-ai-emerges-from-stealth-with-15m-seed-round-lands-2-dod-contracts-and-unveils-fury--robotic-foundation-model-for-defense-302429902.html>
- **S8** Axios: Scout AI breaks cover with \$15 million (April 2025). <https://www.axios.com/2025/04/16/scout-ai-military-autonomous-fury>
- **S9** Scout AI company page. <https://scoutco.ai/company/>
- **S10** Scout AI jobs board (Greenhouse). <https://job-boards.greenhouse.io/scoutai/jobs/5248857008>

LeetCode links are given from memory; leetcode.com could not be opened from the research environment.
