# Tern: interview questions and principal-level answers

_Interview preparation for Tern. The live, editable version is a Claude Doc; this copy is kept with the code so they stay in step._

## Index

- [How to use this doc](#how-to-use-this-doc)
  - [The 60-second pitch](#the-60-second-pitch)
  - [Three stories to anchor answers on](#three-stories-to-anchor-answers-on)
  - [STAR answers](#star-answers)
  - [Ground rules for every answer](#ground-rules-for-every-answer)
- [Hiring manager questions](#hiring-manager-questions)
  - [Why did you build this instead of using LangChain4j, Spring AI or Koog?](#why-did-you-build-this-instead-of-using-langchain4j-spring-ai-or-koog)
  - [What problem does it solve, in one sentence?](#what-problem-does-it-solve-in-one-sentence)
  - [How did you decide what to build first?](#how-did-you-decide-what-to-build-first)
  - [What trade-offs are you proudest of?](#what-trade-offs-are-you-proudest-of)
  - [Tell me about a difficult trade-off you made.](#tell-me-about-a-difficult-trade-off-you-made)
  - [What would you do differently?](#what-would-you-do-differently)
  - [How do you know it's good?](#how-do-you-know-its-good)
  - [Tell me about a time you influenced a technical direction without authority.](#tell-me-about-a-time-you-influenced-a-technical-direction-without-authority)
  - [How would you take this to a team of five engineers?](#how-would-you-take-this-to-a-team-of-five-engineers)
  - [How do you work with product on an agent?](#how-do-you-work-with-product-on-an-agent)
  - [Tell me about a failure.](#tell-me-about-a-failure)
  - [Where do you want to take this next?](#where-do-you-want-to-take-this-next)
  - [Tell me about a project you're proud of.](#tell-me-about-a-project-youre-proud-of)
  - [What's the hardest technical challenge you've solved?](#whats-the-hardest-technical-challenge-youve-solved)
  - [Tell me about a project that slipped.](#tell-me-about-a-project-that-slipped)
- [Architecture deep dive](#architecture-deep-dive)
  - [Walk me through the architecture.](#walk-me-through-the-architecture)
  - [Why one event stream instead of callbacks or listeners?](#why-one-event-stream-instead-of-callbacks-or-listeners)
  - [Deep dive: the one-stream story, before and after](#deep-dive-the-one-stream-story-before-and-after)
  - [Why a router plus fixed flows, rather than letting the model decide everything?](#why-a-router-plus-fixed-flows-rather-than-letting-the-model-decide-everything)
  - [Why Python, and why port it from Kotlin?](#why-python-and-why-port-it-from-kotlin)
  - [Why write raw HTTP clients for Anthropic and OpenAI instead of using their SDKs?](#why-write-raw-http-clients-for-anthropic-and-openai-instead-of-using-their-sdks)
  - [How do you keep modules from tangling?](#how-do-you-keep-modules-from-tangling)
  - [What does an agent definition look like?](#what-does-an-agent-definition-look-like)
- [Runtime and reliability deep dive](#runtime-and-reliability-deep-dive)
  - [How do deadlines work end to end?](#how-do-deadlines-work-end-to-end)
  - [What is a Degraded result and why not just throw?](#what-is-a-degraded-result-and-why-not-just-throw)
  - [How does cancellation work, and how did you test it?](#how-does-cancellation-work-and-how-did-you-test-it)
  - [Explain fan-out and the join policies.](#explain-fan-out-and-the-join-policies)
  - [How does answer-first streaming work, and what does it guarantee?](#how-does-answer-first-streaming-work-and-what-does-it-guarantee)
  - [What ordering guarantees does the event stream give?](#what-ordering-guarantees-does-the-event-stream-give)
  - [What happens when the model asks for a tool that doesn't exist, or sends bad arguments?](#what-happens-when-the-model-asks-for-a-tool-that-doesnt-exist-or-sends-bad-arguments)
  - [What budgets protect a run?](#what-budgets-protect-a-run)
  - [What failure modes worry you most?](#what-failure-modes-worry-you-most)
- [Context, tools and memory deep dive](#context-tools-and-memory-deep-dive)
  - [What are handles, and why did you build them?](#what-are-handles-and-why-did-you-build-them)
  - [How does the context assembler decide what to keep?](#how-does-the-context-assembler-decide-what-to-keep)
  - [Walk me through the tool pipeline.](#walk-me-through-the-tool-pipeline)
  - [Why did hooks move after validation in milestone 2?](#why-did-hooks-move-after-validation-in-milestone-2)
  - [How does the model find tools when there are dozens of them?](#how-does-the-model-find-tools-when-there-are-dozens-of-them)
  - [And skills?](#and-skills)
  - [Where is the active tool set stored? What happens on resume?](#where-is-the-active-tool-set-stored-what-happens-on-resume)
  - [How does memory work?](#how-does-memory-work)
  - [Why explicit remember instead of automatic extraction?](#why-explicit-remember-instead-of-automatic-extraction)
  - [What stops memory from growing without bound or going stale?](#what-stops-memory-from-growing-without-bound-or-going-stale)
  - [How are artifacts kept apart from the record, and why?](#how-are-artifacts-kept-apart-from-the-record-and-why)
- [Security and multi-tenancy deep dive](#security-and-multi-tenancy-deep-dive)
  - [What does "identity in the types" mean?](#what-does-identity-in-the-types-mean)
  - [How does the policy engine decide?](#how-does-the-policy-engine-decide)
  - [Why not use Cedar itself?](#why-not-use-cedar-itself)
  - [How do you defend against prompt injection through tool results?](#how-do-you-defend-against-prompt-injection-through-tool-results)
  - [What's the trust boundary for A2A?](#whats-the-trust-boundary-for-a2a)
  - [How do you isolate tenants in the database?](#how-do-you-isolate-tenants-in-the-database)
  - [What do you redact from traces?](#what-do-you-redact-from-traces)
  - [How would you handle a deletion request ("forget me")?](#how-would-you-handle-a-deletion-request-forget-me)
- [Interop and state deep dive](#interop-and-state-deep-dive)
  - [How does Tern use MCP?](#how-does-tern-use-mcp)
  - [MCP and A2A both connect things. What's the difference, and why support both?](#mcp-and-a2a-both-connect-things-whats-the-difference-and-why-support-both)
  - [How do A2A handoffs work?](#how-do-a2a-handoffs-work)
  - [What happens if the remote agent is slow?](#what-happens-if-the-remote-agent-is-slow)
  - [Why hand-write the A2A layer instead of using an A2A SDK?](#why-hand-write-the-a2a-layer-instead-of-using-an-a2a-sdk)
  - [How do Postgres and SQLite share one store?](#how-do-postgres-and-sqlite-share-one-store)
  - [How does the fallback work, and isn't silent fallback dangerous?](#how-does-the-fallback-work-and-isnt-silent-fallback-dangerous)
  - [How do checkpoints and resume work?](#how-do-checkpoints-and-resume-work)
  - [How would you scale this out horizontally?](#how-would-you-scale-this-out-horizontally)
- [Quality, evals and observability](#quality-evals-and-observability)
  - [What does "eval-native" mean here?](#what-does-eval-native-mean-here)
  - [Why deterministic assertions first, rather than LLM-as-judge?](#why-deterministic-assertions-first-rather-than-llm-as-judge)
  - [How does Tern Evals work as a shared platform?](#how-does-tern-evals-work-as-a-shared-platform)
  - [How do you trust an LLM judge?](#how-do-you-trust-an-llm-judge)
  - [How do you test the runtime without calling a model?](#how-do-you-test-the-runtime-without-calling-a-model)
  - [What does the tracing look like?](#what-does-the-tracing-look-like)
  - [What's the run fingerprint for?](#whats-the-run-fingerprint-for)
  - [How would you catch a regression before it ships?](#how-would-you-catch-a-regression-before-it-ships)
  - [How do you measure time to first token and why does it matter?](#how-do-you-measure-time-to-first-token-and-why-does-it-matter)
  - [What would you monitor in production?](#what-would-you-monitor-in-production)
- [Scale, cost and production readiness](#scale-cost-and-production-readiness)
  - [Where does latency come from in an agent turn, and how does Tern reduce it?](#where-does-latency-come-from-in-an-agent-turn-and-how-does-tern-reduce-it)
  - [How do you control token cost?](#how-do-you-control-token-cost)
  - [What's the throughput model?](#whats-the-throughput-model)
  - [What's missing before you'd run this in production?](#whats-missing-before-youd-run-this-in-production)
  - [Build vs buy: why would a company adopt this instead of a framework?](#build-vs-buy-why-would-a-company-adopt-this-instead-of-a-framework)
  - [How does this compare to the Claude Agent SDK or OpenAI Agents SDK?](#how-does-this-compare-to-the-claude-agent-sdk-or-openai-agents-sdk)
  - [What's on the roadmap?](#whats-on-the-roadmap)
- [Curveballs and pushback](#curveballs-and-pushback)
  - ["Isn't this just a weekend wrapper around an LLM API?"](#isnt-this-just-a-weekend-wrapper-around-an-llm-api)
  - ["Your token estimate is four characters per token. That's sloppy."](#your-token-estimate-is-four-characters-per-token-thats-sloppy)
  - ["Why not let the model call any tool and rely on the system prompt for rules?"](#why-not-let-the-model-call-any-tool-and-rely-on-the-system-prompt-for-rules)
  - ["Explicit memory means the agent forgets things users expect it to remember."](#explicit-memory-means-the-agent-forgets-things-users-expect-it-to-remember)
  - ["Hand-rolled A2A will drift from the spec."](#hand-rolled-a2a-will-drift-from-the-spec)
  - ["The SQLite fallback will bite someone in production."](#the-sqlite-fallback-will-bite-someone-in-production)
  - ["What happens if two requests for the same session arrive at once?"](#what-happens-if-two-requests-for-the-same-session-arrive-at-once)
  - ["How do you know the deadline logic works under load?"](#how-do-you-know-the-deadline-logic-works-under-load)
  - ["Fan-out with FirstGood wastes money on the losing calls."](#fan-out-with-firstgood-wastes-money-on-the-losing-calls)
  - ["Why should I believe this reflects your production experience if none of the original code is here?"](#why-should-i-believe-this-reflects-your-production-experience-if-none-of-the-original-code-is-here)
  - ["If you had two more weeks, what would you build?"](#if-you-had-two-more-weeks-what-would-you-build)
  - ["What's one thing you'd cut?"](#whats-one-thing-youd-cut)

## How to use this doc

Each question has an answer at the depth a principal engineer would give: start with the decision, name the trade-off, point to where it lives in the code, and say what you'd change. Answers are in the first person. Rehearse them out loud, then put them in your own words; interviewers notice memorized text.

### The 60-second pitch

> Tern is a Python agent runtime that I wrote from scratch, on [asyncio](https://docs.python.org/3/library/asyncio.html) and [Pydantic](https://docs.pydantic.dev/latest/). I'd built and run several production agent services before, and I kept fixing the same problems: tool payloads overflowing the context, one slow dependency hanging a whole turn, state leaking between users, and nobody able to say why behaviour changed when no code had. Tern makes those lessons first-class. Every remote call has a deadline and can come back as a degraded result instead of an error. Tools hand the model a slim view plus a handle, not the full record. Identity is in the types, so a store can't be called without a tenant and actor. And one ordered event stream feeds the client, the traces and the evals, so they never disagree. On top of that are the pieces a multi-agent system needs: fan-out with join policies, answer-first streaming, typed memory, a policy engine, [A2A](https://github.com/a2aproject/A2A) handoffs, and [Postgres](https://www.postgresql.org/about/) or [SQLite](https://www.sqlite.org/about.html) storage. It ships with a travel-planning agent, Tern Evals (a shared evaluation platform with a CLI), and about a hundred tests that run with no API keys.

### Three stories to anchor answers on

Most questions can be answered by pointing back to one of these. Know each one cold: the problem, the decision, the trade-off and the result.

1. **The deadline story.** A slow downstream used to hang the whole turn. In Tern every run carries a deadline in `RunContext`, child work gets a smaller budget with `child(budget, reserve)`, and a tool that runs out of time returns `Degraded` so the model can still answer. Cancellation closes the HTTP connection, which is why the providers use raw streaming HTTP rather than vendor SDKs.
2. **The one-stream story.** Separate callback systems for UI, tracing and metrics drifted apart and produced wrong numbers. In Tern one sequenced `RunEvent` stream is the only source; [SSE](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events), [AG-UI](https://docs.ag-ui.com/introduction), [OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/), A2A and evals are all views of it.
3. **The context story.** Large tool payloads blew up context windows. Tools return a full record, a slim `ModelView` and a `Handle`; the full record stays server-side and the model asks for detail through `expand`. Artifacts follow the same rule: files are stored apart and the record carries only a ref.

```mermaid
flowchart TB
    client["Client: app, CLI, other agent"] --> router{"Router: rules, then small classifier"}
    router -- "known journey" --> flow["Fixed flow: no model call"]
    router -- "open ask" --> loop["Agent loop: model + parallel tools"]
    loop --> exec["Tool executor: schema, guard, policy, deadline"]
    flow --> exec
    exec --> tools["Tools: local, MCP, remote agents over A2A"]
    loop --> models["Model providers: raw streaming HTTP"]
    loop & flow --> stores[("Stores: checkpoints, entities, memory")]
    exec --> files[("Artifact store")]
    loop & flow & exec --> events@{ shape: h-cyl, label: "One ordered RunEvent stream" }
    events --> sse["SSE / AG-UI / A2A adapters"]
    events --> otel["OpenTelemetry spans"]
    events --> evals["Eval run records"]
```

*Tern at a glance: one router, two ways to answer, one event stream.*

### STAR answers

The questions interviewers ask most also have a **[STAR](https://en.wikipedia.org/wiki/Situation,_task,_action,_result) version** (Situation, Task, Action, Result) with a diagram you can sketch on a whiteboard. Aim for about two minutes: S and T in 20 seconds, A in about a minute, R in 20 seconds, then stop and let them dig in. Action is most of the answer: what *you* did, as decisions with their trade-offs. Before you use a story, check every "I" against what you actually did, and keep internal numbers out unless you're cleared to share them.

Search for "STAR version" or use the three STAR-only questions at the end of the hiring manager section. Evals STAR answers are in [evals-interview-guide.md](evals-interview-guide.md).

### Ground rules for every answer

- Tern is a clean-room portfolio project. It ports patterns, not code: no previous employer's code, names or internal numbers. Say this early if asked about the origin, then describe problems in general terms.
- Don't quote internal metrics. Speak in kinds of improvement ("turns that used to time out now answer with partial data") rather than numbers you can't share.
- Be straight about the limits. It hasn't been load-tested against live models, and the sections below say what is missing before production. Naming the gaps yourself reads as seniority, not weakness.
- When you don't know, say how you'd find out: which event, trace or test would answer it.

## Hiring manager questions

These test judgement, scope and how you work with people more than code. Keep each answer to about two minutes: context, decision, trade-off, outcome.

### Why did you build this instead of using LangChain4j, Spring AI or Koog?

_Links: [LangChain4j](https://docs.langchain4j.dev/), [Spring AI](https://spring.io/projects/spring-ai), [Koog](https://docs.koog.ai/)_

I compared them first; the landscape notes are in the project. They're good at the call-the-model-and-tools part. What I kept rebuilding in production was the part around it: deadlines that shrink as work nests, degraded results instead of errors, identity that stores can't ignore, and one event stream that clients, traces and evals all agree on. In those frameworks you can add each of these, but they're conventions you have to remember, not things the types enforce. Tern makes them the default path. It's also a way to show design judgement end to end, which a wrapper around a framework wouldn't.

### What problem does it solve, in one sentence?

It lets a team ship an agent that behaves predictably in production: bounded in time, isolated per user, observable from one record, and testable without a live model.

### How did you decide what to build first?

I wrote the design doc before any code, listed every pattern from my earlier systems, and marked each one keep, fix or extend. Milestone 1 was a walking skeleton through every layer: loop, tools, [MCP](https://modelcontextprotocol.io/docs/getting-started/intro), one store, streaming, tracing and evals, all thin but real. That flushed out interface mistakes while they were cheap. Milestone 2 added the multi-agent and multi-tenant pieces only once the core contracts had held up under tests. I deferred anything that didn't change a core interface.

#### STAR version

_STAR answer to "How did you handle an ambiguous, open-ended problem?", about two minutes, with a diagram to sketch._

**Situation.** "Build a world-class agent harness" has no edges. The space has many frameworks, and it would have been easy to build a wrapper or to boil the ocean.

**Task.** Turn it into a scoped plan with a clear first milestone.

**Action.**
- Inventoried every pattern from systems I'd built and surveyed the existing frameworks to see what they already did well.
- Defined the gap as the part around the model call: deadlines, degraded results, identity, one event stream.
- Wrote the design doc and architecture before code, and made milestone 1 a walking skeleton through every layer, thin but real.
- Deferred anything that didn't change a core interface.

**Result.** Interface mistakes surfaced while they were cheap, and milestone 2 added multi-agent features on contracts that had already held up. Lesson: shrink ambiguity by naming the contracts first.

```mermaid
flowchart LR
    amb["Ambiguous goal"] --> inv["Inventory patterns + survey frameworks"]
    inv --> gap["Name the gap"]
    gap --> doc["Design doc: contracts first"]
    doc --> skel["Walking skeleton"]
    skel --> grow["Grow on proven contracts"]
```

*Narrow the problem before widening the code.*

### What trade-offs are you proudest of?

Two. First, raw streaming HTTP for model providers instead of vendor SDKs. It's more code, but cancelling a run closes the socket, and I proved that with a test where a stalled stream used to take ten seconds to notice cancellation and now stops immediately. Second, memory is written only through explicit `remember` and `forget` tool calls rather than background extraction. You lose some recall, but every stored fact has a tool call in the run record that explains where it came from, which matters for trust and for deletion requests.

### Tell me about a difficult trade-off you made.

The context-window story. It's a real tension, not a bug, which is what this question is after. Tell it as the tension, the options, the decision, then the result.

**The tension.** Search tools returned full records (hotels, flights, itineraries) straight to the model. The model reasons better with a small view: big payloads made turns slow and expensive, long conversations hit the context limit, and answer quality dropped as the model waded through fields it didn't need. But the write steps, like booking or saving a trip, need the full record. Every production fix stripped a few more fields, and then a later step broke because it needed one of them. Trimming for the model broke the system, and keeping everything broke the model.

**The options.** Keep full payloads and buy a bigger context window: simple, but cost and latency grow with every turn and quality still drops. Keep trimming per tool: cheap today, but it's whack-a-mole, and every trim is a bet about what a later step won't need. Or stop choosing, and give each side its own representation.

**The decision.** I took the third. Every tool result has three parts: the full record, kept server-side in an entity cache; a slim view, which is all the model sees; and a handle, an ID the model passes back. Write steps hydrate the full record from the handle, so nothing they need goes through the prompt. If the model needs more detail it asks for it with an explicit `expand` call, instead of carrying everything every turn. On top of that, a context budget with per-source priorities and summarization, so overflow is planned for rather than found in production. Files follow the same rule: stored as artifacts, referenced by ID.

**What it cost.** More moving parts: a cache to scope and expire, handles that can go stale, and an extra round trip when the model does need detail. Tool authors have to design a view, not just return an object. I accepted that because the cost is paid once per tool, while the old cost was paid on every turn and every incident.

**Result.** Context stayed bounded as conversations grew, turns got cheaper and faster, and write steps stopped breaking, because they read the full record by ID instead of whatever survived trimming. Say it in kinds of improvement, not numbers.

**Bridge to Tern.** Tools return a `ModelView` and a `Handle`; `expand` fetches detail on demand; `ContextAssembler` enforces the token budget; `ArtifactStore` keeps files out of the record. The line to land: separate what the model needs to reason from what the system needs to act.

```mermaid
flowchart LR
    tool["Search tool"] --> full["Full record"]
    full --> cache[("Entity cache, server-side")]
    tool --> view["Slim view + handle"]
    view --> model["Model reasons on the slim view"]
    model -- "needs detail" --> expand["expand(handle)"]
    expand --> cache
    model -- "acts: book, save" --> write["Write step"]
    write -- "hydrate by handle" --> cache
```

*The model sees the slim view; anything that acts reads the full record by handle.*

**If they ask what principles guide your agent designs,** pair this with the deadline story: one bounds time, this bounds context. Every resource the model touches gets an explicit budget, and running out degrades the answer instead of failing it.

#### STAR version

_STAR answer to "Tell me about a difficult trade-off you made.", about two minutes, with a diagram to sketch._

**Situation.** Search tools returned full records straight to the model. Big payloads made turns slow and expensive and hit the context limit. But every time we trimmed fields for the model, a later write step, like booking, broke because it needed one of them.

**Task.** Keep context small without starving the steps that act.

**Action.**
- Rejected a bigger context window (cost and quality still degrade) and per-tool trimming (whack-a-mole).
- Gave each side its own representation: the full record stays server-side in an entity cache, the model sees a slim view plus a handle, and write steps read the full record by handle.
- Added an `expand` call for detail on demand and a token budget with priorities.
- Accepted the cost: a cache to scope and expire, possible stale handles, and tool authors designing a view.

**Result.** Context stayed bounded as conversations grew, and write steps stopped breaking. Lesson: separate what the model needs to reason from what the system needs to act.

```mermaid
flowchart LR
    tool["search_hotels"] --> full[("Full records in entity cache")]
    tool --> view["Slim view + handle"]
    view --> model["Model"]
    model -- "expand(handle, fields)" --> full
    model -- "book(handle)" --> book["Booking tool"]
    full --> book
```

*The model sees the slim view; anything that acts reads the full record by handle.*

### What would you do differently?

I'd have put hooks after schema validation from day one. In milestone 1 the policy hook saw raw, unvalidated arguments, which didn't match the design doc. I fixed it in milestone 2 and re-validate after any rewrite, but it's a reminder to write the security-relevant ordering as a test before the code. I'd also add a load test harness earlier: the deadline logic is unit-tested but not yet proven under concurrency at volume.

### How do you know it's good?

Three levels. Unit and contract tests: 65 of them, running with a scripted model, so they're deterministic and fast; the store contract runs against both SQLite and Postgres in CI. Eval suites: run records with deterministic assertions on tools called, arguments, latency and tokens. And design review: every feature traces back to a production problem in the README's tables. What's missing is real traffic, which I'd get by running it behind a feature flag next to an existing agent.

### Tell me about a time you influenced a technical direction without authority.

This is the event-stream story. Tell it as situation, what I did, result, then the lesson, and bridge to Tern at the end. Check every "I" against what you actually did, and keep it free of internal numbers.

**Situation.** Several agent services streamed to the UI and reported telemetry, and each had grown its own hooks into the agent: UI streaming code in one place, tracing callbacks in another, metrics callbacks in a third. They disagreed. We had event-ordering bugs in the UI stream, duplicate callbacks that double-counted, metrics with unknown labels, and [time to first token](https://www.ibm.com/think/topics/time-to-first-token) measured differently from service to service. So the same turn could look healthy on one dashboard and broken in the UI, and nobody could say which was right. I didn't own those services or the teams that ran them.

**What I did.** First I made the problem concrete. I traced single turns end to end and showed, side by side, where the UI, the traces and the metrics told different stories about the same request. That moved the conversation from opinions about frameworks to a bug everyone could see. Then I wrote a short proposal with one idea: the agent emits one typed, ordered event model, and every consumer becomes an adapter over it. The UI gets a standard protocol (AG-UI) with custom events where needed, tracing and metrics are derived from the events, and diagnostic events are opt-in behind a flag. I wrote the ordering guarantees down and backed them with tests, and added a mock event stream so teams could load-test the UI without a model. I proved it on the service I could change, then paired with the next team to move theirs, instead of asking everyone to migrate at once.

**Result.** The duplicate counts and unknown labels went away, because metrics came from the same events the UI saw. Time to first token had one definition and became something we tracked. Ordering bugs stopped coming back, because ordering was a tested contract rather than a convention. New features became observable by default: add an event and it shows up in the UI, the traces and the metrics together.

**What I learned.** Without authority, evidence beats argument: one traced request that disagrees with itself convinced more people than any design doc. And a contract plus a reference implementation spreads faster than a mandate.

**Bridge to Tern.** Tern's `RunEvent` stream is that idea made the core of the runtime. The emitter assigns sequence numbers under one lock, so stream order equals sequence order even with parallel tools. Native SSE, AG-UI, A2A, OpenTelemetry and evals are all views of the one stream.

```mermaid
flowchart LR
    subgraph before["Before: each consumer had its own hook into the agent"]
      direction TB
      a1["Agent service"] --> u1["UI streaming code"]
      a1 --> t1["Telemetry callbacks"]
      a1 --> m1["Metrics callbacks"]
      u1 -.- x1["Ordering bugs"]
      t1 -.- x2["Duplicate callbacks"]
      m1 -.- x3["Unknown labels, TTFT measured differently"]
    end
    subgraph after["After: one typed event model, every consumer an adapter"]
      direction TB
      a2["Agent service"] --> ev@{ shape: h-cyl, label: "One ordered event stream" }
      ev --> u2["UI protocol adapter (AG-UI)"]
      ev --> t2["Tracing adapter"]
      ev --> m2["Metrics from events (TTFT, per node, per tool)"]
      ev --> d2["Diagnostics, opt-in"]
    end
    before ==> after
```

*Three hooks that disagreed became one stream that every consumer reads.*

#### STAR version

_STAR answer to "Tell me about a time you influenced a direction without authority.", about two minutes, with a diagram to sketch._

**Situation.** Several agent services each had their own UI streaming code, tracing callbacks and metrics callbacks, and they disagreed: ordering bugs, double counting, time to first token measured differently per service. I didn't own those services.

**Task.** Get teams I didn't manage onto one way of reporting what an agent did.

**Action.**
- Made it concrete: traced single turns end to end and showed, side by side, where the UI, traces and metrics told different stories about one request.
- Wrote a short proposal with one idea: one typed, ordered event stream, and every consumer is an adapter over it.
- Wrote the ordering guarantees down as tests, proved it on the service I could change, then paired with the next team instead of mandating a migration.

**Result.** Double counts and unknown labels disappeared, time to first token had one definition, and new features became observable by default. Lesson: without authority, evidence beats argument, and a contract plus a reference implementation spreads faster than a mandate.

```mermaid
flowchart LR
    evidence["One traced turn that disagrees with itself"] --> proposal["Proposal: one ordered event stream"]
    proposal --> ref["Reference implementation + ordering tests"]
    ref --> pair["Pair with the next team"]
    pair --> std["Shared contract across services"]
```

*Show the bug, propose one contract, prove it, then spread it team by team.*

### How would you take this to a team of five engineers?

Split by the module seams that already exist: core runtime, providers and interop (MCP, A2A), stores, and quality (evals and observability). Each has a contract test suite, so teams can move independently. I'd own the core contracts and the design doc, run a weekly design review, and set two rules: every change that touches the tool pipeline or event ordering needs a test first, and any new feature must show up in the event stream so it's observable by default.

### How do you work with product on an agent?

I ask product to define the journeys that must be fast and predictable; those become fixed flows that skip the model. The open-ended asks go to the agent loop. Then we agree on evals as acceptance criteria: a [JSONL](https://jsonlines.org/) dataset of real asks with expected tools and answers. That gives product a dial they understand, a pass rate, and gives engineering a regression gate.

### Tell me about a failure.

Use a real one. If you want a Tern example: an early test in the first ([Kotlin](https://kotlinlang.org/docs/home.html)) version silently never ran because it returned a value instead of Unit, so JUnit skipped it without warning. I only noticed when the test count didn't move after I added it. I fixed every test and now check test counts after adding tests. The lesson is to verify that the safety net is actually there, not just that it's green.

### Where do you want to take this next?

Production hardening first: a load test with real providers, pooled database connections by default, and durable runs that can resume after a crash mid-turn. Then a human-in-the-loop interrupt (pause for approval on sensitive tools), and A2A push notifications for long-running tasks.

### Tell me about a project you're proud of.

_Answered in STAR format: about two minutes, with a diagram to sketch._

**Situation.** I'd built and run several production agents, and every team kept fixing the same problems: tool payloads overflowing the context, one slow dependency hanging a whole turn, state leaking between users, and nobody able to say why behaviour changed when no code had.

**Task.** Turn those lessons into a runtime where the safe behaviour is the default, not a convention each team has to remember.

**Action.**
- Wrote the design doc first: every pattern from earlier systems, marked keep, fix or extend.
- Built a walking skeleton through every layer (loop, tools, MCP, store, streaming, tracing, evals), then added multi-agent and multi-tenant pieces once the contracts held.
- Made four things structural: a deadline on every run that shrinks as work nests, slim tool views with handles, identity required by the types, and one ordered event stream that clients, traces and evals all read.
- Wrote raw streaming HTTP providers instead of vendor SDKs, so cancelling a run closes the socket.

**Result.** A Python runtime with about a hundred tests that run with no API keys, a travel reference agent, and Tern Evals on top. The lesson: put the hard production parts in the types, because conventions erode.

```mermaid
flowchart LR
    problems["Repeated production problems"] --> doc["Design doc: keep, fix, extend"]
    doc --> skel["Milestone 1: walking skeleton through every layer"]
    skel --> m2["Milestone 2: fan-out, memory, policy, A2A, Postgres"]
    m2 --> evals["Tern Evals on the same event stream"]
```

*Contracts first, then breadth, then the platform on top.*

### What's the hardest technical challenge you've solved?

_Answered in STAR format: about two minutes, with a diagram to sketch._

**Situation.** A coordinator agent fanned out to specialist agents over A2A. When one specialist was slow, the whole turn hung and then timed out, even though the other branches had finished. Timeouts were set per service and didn't add up, and cancelling didn't stop work downstream.

**Task.** Make latency bounded by design, not by the slowest dependency, and make a partial answer a valid answer.

**Action.**
- One absolute deadline per request; each child call gets the parent's remaining time minus a reserve for writing the answer.
- A branch that runs out of time returns a degraded result instead of an error, so the model answers with what it has and says what's missing.
- Fan-out joins by policy (all, first good, quorum) instead of always waiting for everything.
- Raw streaming HTTP so cancellation reaches the socket.

**Result.** Turns that used to time out now answer with partial data, and a slow specialist degrades one part of an answer instead of the whole turn. Lesson: treat time as a budget that flows down the call tree.

```mermaid
flowchart LR
    c["Coordinator: deadline D"] -- "D minus reserve" --> f["Fan-out with join policy"]
    f --> h["Hotels: Ok"]
    f --> fl["Flights: Ok"]
    f --> a["Activities: timed out, Degraded"]
    h & fl & a --> ans["Answer on time, gap stated"]
```

*One deadline flows down; a slow branch degrades its part instead of hanging the turn.*

### Tell me about a project that slipped.

_Answered in STAR format: about two minutes, with a diagram to sketch._

**Situation.** We were adding generative UI: rich cards like hotel options inside the answer. The first design had the model call a UI tool per card. In realistic conversations each round trip added seconds and cards appeared only at the end.

**Task.** Decide whether to ship on time or ship it right, and tell people early.

**Action.**
- Flagged it as soon as the latency data came in, before the date, and brought product two options with a recommendation.
- Redesigned UI parts as fields in the model's typed structured output, so there's no extra round trip.
- Streamed partial JSON so each card renders as its fields arrive.
- Shipped the text improvements on the original date and put cards behind a flag.

**Result.** It shipped a few weeks late but faster than the original design, and "output fields first, tools only when needed" became the rule. Lesson: measure the risky assumption first, and when you slip, bring options, not just a new date.

```mermaid
flowchart LR
    subgraph before["Before: a tool call per card"]
      direction TB
      m1["Model text"] --> t1["render tool round trip"] --> m2["More text"] --> c1["Cards at the end"]
    end
    subgraph after["After: one typed output"]
      direction TB
      o["Typed output: summary + cards"] --> s["Partial JSON stream"] --> c2["Cards render as fields arrive"]
    end
    before ==> after
```

*One typed output replaced a round trip per card.*

## Architecture deep dive

### Walk me through the architecture.

A turn comes in with a `RunContext`: tenant, actor, session, run ID and a deadline. The router picks a route: rules first, then a small-model classifier. Known journeys go to a fixed flow, which is plain Python that can call tools but never hands control to the open loop. Everything else goes to the agent loop: assemble context within a token budget, call the model, run any tool calls in parallel through the tool executor, and repeat until there's an answer or a budget runs out. Every step emits a sequenced `RunEvent`. Adapters turn that stream into native SSE, AG-UI or A2A; observers turn it into OpenTelemetry spans and eval records. Stores hold checkpoints, entity records and memory; an artifact store holds files. Each concern is its own package: core, providers, MCP, A2A, store, streaming, OTel and evals.

#### STAR version

_STAR answer to "Walk me through the architecture.", about two minutes, with a diagram to sketch._

**Situation.** In earlier agent services the UI, traces and metrics each had their own hooks into the agent, and they disagreed about the same turn.

**Task.** Design a runtime where every consumer sees the same facts in the same order.

**Action.**
- A router (rules, then a small classifier) sends known journeys to fixed flows that skip the model, and open asks to the agent loop.
- Every tool call, whether local, over MCP or to another agent over A2A, goes through one executor: schema, guard, policy, deadline.
- State lives in stores keyed by identity: checkpoints, entities, memory, artifacts.
- Everything is emitted as one ordered `RunEvent` stream. The emitter assigns sequence numbers under one lock, so order holds even with parallel tools. SSE, AG-UI, A2A, OpenTelemetry and evals are all adapters over it.

**Result.** Clients, traces and evals can't disagree, and a new feature is observable the moment it emits an event. The cost is that every feature needs an event type, which I see as a feature.

```mermaid
flowchart TB
    client["Client: app, CLI, other agent"] --> router{"Router: rules, then classifier"}
    router -- "known journey" --> flow["Fixed flow: no model call"]
    router -- "open ask" --> loop["Agent loop: model + parallel tools"]
    loop & flow --> exec["Tool executor: schema, guard, policy, deadline"]
    exec --> tools["Local, MCP and A2A tools"]
    loop & flow --> stores[("Stores: checkpoints, entities, memory")]
    loop & flow & exec --> events@{ shape: h-cyl, label: "One ordered RunEvent stream" }
    events --> sse["SSE / AG-UI / A2A"]
    events --> otel["OpenTelemetry"]
    events --> evals["Eval run records"]
```

*One router, two ways to answer, one event stream.*

### Why one event stream instead of callbacks or listeners?

Because every consumer then sees the same facts in the same order. With separate callbacks, the UI, the tracer and the metrics each re-derive what happened and they drift. Here there's one async iterator of `RunEvent`s with strictly increasing sequence numbers per run. The emitter assigns the sequence number and sends under one lock, so stream order always equals sequence order, even when parallel tools emit at the same moment. Events carry a visibility (client, internal, diagnostic), so adapters drop what a client shouldn't see without each adapter inventing its own filter. The cost is that adding a feature means adding an event type, which I see as a feature: if it isn't in the stream, it isn't observable.

```mermaid
flowchart LR
    runtime["Runtime emits events"] --> emitter["Emitter: assigns seq under one lock"]
    emitter --> stream@{ shape: h-cyl, label: "RunEvent stream, seq 1, 2, 3 ..." }
    stream -- "CLIENT events" --> ui["SSE and AG-UI clients"]
    stream -- "CLIENT events" --> a2a["A2A server"]
    stream -- "all events" --> otel["OTel tracing"]
    stream -- "all events" --> rec["RunRecord for evals"]
```

*One stream, many readers: adapters filter by visibility, observers see everything.*

### Deep dive: the one-stream story, before and after

Use this when an interviewer wants the full picture behind the one-stream story: what the systems looked like, and what each approach gave up.

**Before: each consumer had its own hook into the agent.** Every agent service streamed to the UI with its own code, sent traces through tracing callbacks, and sent metrics through metrics callbacks. Each consumer saw the run through its own hook, with its own clock and its own idea of order.

```mermaid
flowchart LR
    agent["Agent service: graph, model calls, tools"]
    agent -- "UI hooks" --> ui["UI streaming code"]
    agent -- "tracing callbacks" --> tr["Tracing handler"]
    agent -- "metrics callbacks" --> me["Metrics emitter"]
    ui --> client["Browser / app"]
    tr --> tdb[("Trace store")]
    me --> mdb[("Metrics store")]
    ui -.- b1["Own ordering, own TTFT clock"]
    tr -.- b2["Duplicate callbacks double-count"]
    me -.- b3["Unknown labels, different TTFT"]
```

*Three hooks, three versions of the same turn.*

| Before: separate callbacks | |
| --- | --- |
| **Pros** | Fast to start: each team added the hook it needed without agreeing a shared contract. Each consumer could be tuned for its own job. A broken tracing backend didn't take the UI down. |
| **Cons** | The views drifted: the same turn looked healthy on a dashboard and broken in the UI. Time to first token had a different definition per service. Ordering bugs in the UI stream kept coming back because ordering was a convention, not a contract. Duplicate callbacks double-counted and metrics had unknown labels. Every new feature had to be wired three times, and nothing could be replayed or tested without a live model. A slow callback could block the agent. |

**After: one ordered event stream, every consumer an adapter.** The agent loop, fixed flows and tool executor emit typed `RunEvent`s through one `Emitter`, which assigns the sequence number and sends under one lock, so stream order equals sequence order even with parallel tools. The run is an async iterator of `RunEvent`s. SSE, AG-UI, the A2A server, OpenTelemetry spans and eval run records are all functions of that flow.

```mermaid
flowchart LR
    subgraph run["One run"]
      direction TB
      loop["Agent loop"] --> em
      flows["Fixed flows"] --> em
      tools["Tool executor"] --> em
      em["Emitter: seq number + send under one lock"]
    end
    em --> stream@{ shape: h-cyl, label: "Flow of RunEvent, ordered by seq" }
    stream --> sse["SSE: native client"]
    stream --> agui["AG-UI adapter"]
    stream --> a2a["A2A server: task status + artifacts"]
    stream --> otel["OpenTelemetry spans"]
    stream --> evals["Eval RunRecord + fingerprint"]
```

*One stream in, many views out; none of them can disagree about what happened.*

| After: one `RunEvent` stream | |
| --- | --- |
| **Pros** | One source of truth: the UI, traces and evals are views of the same events, so they agree by construction. Ordering is a tested guarantee. Time to first token has one definition, from `RunStarted` to the first `TextDelta`. A new feature is observable everywhere by adding one event type. Recorded streams drive evals and regression checks, and adapters are pure functions that are easy to test. |
| **Cons** | The event schema is now a contract: it needs versioning and care, because every consumer depends on it. Protocols don't map one-to-one, so adapters drop or reshape events (AG-UI has no equivalent for some events). The single emitter lock serialises emission, which is fine per run but is a point to watch. Consumers share one flow, so a slow consumer must be buffered or kept off the hot path. It takes more design up front than adding a callback. |

**How to tell it.** Lead with the bug everyone could see (one request, three different stories), then the decision (one typed, ordered stream; everything else is an adapter), then the cost you accepted (the schema is a contract you have to govern), then the result (the views agree by construction, and new features are observable by default). If they push on the cons, say how each is handled: versioned event types and additive changes only; adapters documented with what they drop; one lock per run, not per process; telemetry consumers buffered so they never slow the run.

### Why a router plus fixed flows, rather than letting the model decide everything?

Latency and predictability. Some journeys, like a greeting or a resume, have a known shape. Sending them through the model adds a round trip and variance for no benefit. The router uses cheap deterministic rules first and only falls back to a small classifier, and the decision is an event with a reason, so you can audit it. Fixed flows call tools through the same executor as the loop, so policy, deadlines and handles apply identically. In the travel example a greeting is answered with zero model calls.

```mermaid
flowchart LR
    turn["User turn"] --> rules{"Rule matches?"}
    rules -- yes --> flow["Fixed flow"]
    rules -- no --> cls{"Classifier picks a flow?"}
    cls -- yes --> flow
    cls -- no --> loop["Agent loop"]
    flow --> done["Answer, checkpoint, RunFinished"]
    loop --> done
```

*Rules first, the classifier only when no rule matches, the open loop as the default.*

### Why Python, and why port it from Kotlin?

Tern started in Kotlin, because [coroutines](https://kotlinlang.org/docs/coroutines-overview.html) give structured concurrency and sealed types make results exhaustive. I ported it to Python because that's where most agent and eval work happens, and the patterns don't depend on the language. asyncio gives the same shape: `asyncio.timeout` for deadlines, task cancellation that reaches every child, and async iterators for the event stream, where closing the iterator cancels the run. Pydantic gives schemas from the input types and discriminated unions for events and messages. [mypy](https://mypy.readthedocs.io/en/stable/) in strict mode stands in for the compiler. The Kotlin version is in the git history, and the same tests were ported one for one, which is how I know the behaviour carried over.

### Why write raw HTTP clients for Anthropic and OpenAI instead of using their SDKs?

Cancellation and control. I needed a cancelled run to close the connection right away, not let a request finish in the background and burn tokens. With `httpx` streaming inside the run's task, cancelling the task closes the response, even on a stalled stream. It also keeps the dependency tree small and gives one internal model of messages and tool calls across providers. The trade-off is maintenance when APIs change; provider contract tests replay recorded SSE streams to catch that.

### How do you keep modules from tangling?

Core depends on nothing but Pydantic and the standard library. Everything else depends on core through small interfaces: `ModelProvider`, `Tool`, `CheckpointStore`, `EntityCache`, `MemoryStore`, `ArtifactStore`, `PreToolHook`. Adapters only read the event stream. If I can't test something in core with a scripted model and in-memory stores, the boundary is wrong.

### What does an agent definition look like?

An `AgentProfile` is declarative and versioned: model, instructions, tool names, deferred tools, skills and budgets. The agent is built once and is immutable; per-session state lives in the stores. A new version means a new profile, and the run fingerprint records the profile version and prompt hash on every run.

## Runtime and reliability deep dive

### How do deadlines work end to end?

The deadline is an absolute instant on `RunContext`, not a timeout passed around, so it can't grow as work nests. `child(budget, reserve)` gives nested work the smaller of its own budget and the parent's deadline minus a reserve, so the parent keeps time to use the result. The tool executor runs each call under `min(tool timeout, remaining - reserve)`. The model stream runs under the remaining time. Fan-out branches each get a child context. Over A2A the caller sends its deadline as message metadata and the remote server takes the earlier of its own deadline and the caller's. When the deadline hits, the run ends with outcome `DEADLINE` and whatever text it has, not an exception.

```mermaid
flowchart TB
    run["Run deadline (absolute instant on RunContext)"]
    run --> model["Model stream: runs until the run deadline"]
    run --> tool["Tool call: min(tool timeout, remaining - reserve)"]
    run --> branch["Fan-out branch: child(budget), capped by the parent"]
    run --> remote["Remote agent over A2A: caller deadline sent as metadata"]
    remote --> rserver["Remote run: earlier of its own and the caller's deadline"]
    tool -- "time runs out" --> degraded["Degraded result: model answers with what it has"]
    branch -- "time runs out" --> timedout["BranchFinished TIMED_OUT"]
    remote -- "time runs out" --> partial["Degraded with the partial answer"]
```

*One absolute deadline, shrinking as work nests; every timeout ends as data, not an exception.*

#### STAR version

_STAR answer to "How do deadlines and cancellation work?", about two minutes, with a diagram to sketch._

**Situation.** Per-service timeouts didn't add up, so nested calls outlived their callers, and SDK streaming clients didn't reliably stop when a user disconnected.

**Task.** Bound every run in time and make cancellation actually stop the work.

**Action.**
- Every run carries a deadline in `RunContext`; `child(budget, reserve)` gives nested work a smaller budget and keeps a reserve for writing the answer.
- Deadlines are `asyncio.timeout` scopes. A tool that runs out returns `Degraded`, not an exception.
- A run is one asyncio task tree. Closing the event iterator, which is what a disconnect does, cancels the producer task and every model stream, tool and fan-out branch under it.
- Providers are raw `httpx` streams, so cancellation reaches the socket. A test stalls a fake server mid-stream and checks the run stops quickly.

**Result.** Latency is bounded by design, a slow tool degrades one part of the answer, and abandoned runs stop spending tokens.

```mermaid
flowchart TB
    run["Run: deadline D"] -- "child(budget, reserve)" --> a["Tool A: smaller budget"]
    run -- "child(budget, reserve)" --> b["Remote agent: smaller budget"]
    b -- "deadline sent as metadata" --> b2["Callee uses the earlier deadline"]
    a -- "time runs out" --> deg["Degraded result"]
    cancel["Client disconnects"] --> tree["Cancel task tree: streams, tools, branches"]
```

*Time is a budget that shrinks as work nests; cancellation stops the whole tree.*

### What is a Degraded result and why not just throw?

`ToolResult` is a sealed type: `Ok`, `Degraded` or `Failed`. Degraded means "here's what I have, and here's why it's incomplete", for example a supplier that timed out, or a remote agent that returned half an answer. The executor turns it into a short message for the model with an instruction to answer with what it has and say what's missing. Throwing would either crash the turn or become a generic error the model can't reason about. Making it a type forces every tool author to decide what partial success means.

### How does cancellation work, and how did you test it?

Every run is one asyncio task tree. `agent.run` is an async iterator over a queue fed by a producer task; closing the iterator, which is what a client disconnect does, cancels that task and with it every model stream, parallel tool and fan-out branch. Deadlines are `asyncio.timeout` scopes taken from the `RunContext`. A stalled SSE read is just an awaiting `httpx` stream, so cancellation reaches it directly. The test stalls a fake server mid-stream and asserts the run stops quickly.

### Explain fan-out and the join policies.

`fan_out(node, branches, join)` starts every branch concurrently, each under its own child deadline. `Join.all()` waits for every branch. `Join.first_good()` takes the first success and cancels the rest, which is for [hedged](https://research.google/pubs/pub40801/) calls or provider races. `Join.quorum(n)` stops after n successes. The rule is that fan-out never throws because a branch failed: each branch ends as `Ok`, `Failed`, `TimedOut` or `Cancelled`, and the caller decides what matters. Each branch emits `BranchFinished` with its status and duration, so the run record shows exactly what ran in parallel and why each part ended. Cancelled events are emitted from the parent after the scope closes, because a cancelled task can't reliably emit.

```mermaid
flowchart LR
    start["fanOut(node, branches, join)"] --> a["Branch A, own deadline"]
    start --> b["Branch B, own deadline"]
    start --> c["Branch C, own deadline"]
    a & b & c --> join{"Join satisfied?"}
    join -- "All: every branch ended" --> result["FanOutResult: Ok, Failed, TimedOut, Cancelled per branch"]
    join -- "FirstGood: first Ok" --> cancel["Cancel the rest"] --> result
    join -- "Quorum(n): n Oks" --> cancel
```

*Every branch ends with a status; the join policy decides when to stop waiting.*

### How does answer-first streaming work, and what does it guarantee?

Enrichments start at the same time as the main answer but buffer their text. The primary answer streams live as part `primary`. Once it's done, each enrichment that finished within its budget streams whole, as its own named part, in completion order, under a lock so parts never interleave. One that misses its budget is dropped and recorded as `TIMED_OUT`. The guarantees: the primary is never delayed by an enrichment; parts are contiguous; the user never waits for optional content. AG-UI renders each part as its own message. The enrichment text is also appended to the assistant message in history, because the user saw it and the next turn's model should too.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Agent
    participant P as Primary answer
    participant E1 as Enrichment city_tip
    participant E2 as Enrichment weather (slow)
    A->>P: start
    A->>E1: start, budget 300 ms
    A->>E2: start, budget 300 ms
    E1-->>A: done, text held
    P-->>C: TextDelta part=primary (live)
    P-->>A: answer complete
    A-->>C: TextDelta part=city_tip
    Note over E2: budget spent, dropped and recorded as TIMED_OUT
    A-->>C: RunFinished
```

*Optional content never delays the answer; late enrichments are dropped and recorded.*

### What ordering guarantees does the event stream give?

One run, one sequence: sequence numbers strictly increase and stream order equals sequence order. A tool call's `ToolCallStarted` comes before its `ToolCallFinished`. Parallel tool calls can interleave with each other, but each call's events are ordered. `RunFinished` or `RunFailed` is always last. Answer-first parts don't interleave.

### What happens when the model asks for a tool that doesn't exist, or sends bad arguments?

It never throws into the loop. An unknown tool returns an error listing the available ones. Arguments are validated against the tool's Pydantic input model; a failure returns a short error that tells the model to check the schema. The guard can reject unsafe input with a reason. All of these are events with a status (`INVALID`, `DENIED`, `FAILED`), so evals can assert on them.

### What budgets protect a run?

Max turns, max total tokens, a context-token budget for assembly, max output tokens and a tool deadline reserve, all on the profile. Hitting one ends the run with a specific outcome (`TURN_LIMIT`, `TOKEN_LIMIT`, `DEADLINE`) and the best text so far. Dangling tool calls are stripped before the checkpoint is saved, because providers reject a history that ends in calls without results.

### What failure modes worry you most?

Three. A tool that ignores cancellation and keeps a thread busy; the executor's timeout ends the wait, but the work can leak, so tools must be written to be cancellable. Retry storms if many runs hit a degraded dependency at once; the next step is a [circuit breaker](https://martinfowler.com/bliki/CircuitBreaker.html) per tool. And partial writes on crash mid-turn: the checkpoint is saved at the end of the turn, so a crash loses that turn's work. Durable mid-turn resume is on the roadmap.

## Context, tools and memory deep dive

### What are handles, and why did you build them?

A tool returns three things: the full typed record, a slim `ModelView` for the model, and a `Handle` like `h:hotel/123`. The full record goes into a session-scoped entity cache; the model sees only the view and the handle. When the model needs a detail, it calls `expand` with the handle and the fields it wants. This keeps large payloads out of the context window and out of every later turn, and the model asks for detail only when it needs it. In the travel example, hotel descriptions never reach the model unless it expands them, and a test asserts that.

```mermaid
sequenceDiagram
    participant M as Model
    participant X as Tool executor
    participant T as search_hotels
    participant S@{ "type": "database" } as Entity cache (session scoped)
    M->>X: search_hotels(city=Lisbon)
    X->>T: call
    T-->>X: full records + slim view + handle h:search/lisbon
    X->>S: store full records under the handle
    X-->>M: view + handle only
    M->>X: expand(h:search/lisbon, fields=[cancellation])
    X->>S: read record
    X-->>M: just the requested fields
```

*The full record stays server-side; the model pulls detail only when it needs it.*

#### STAR version

_STAR answer to "How do you keep tool payloads from blowing up the context window?", about two minutes, with a diagram to sketch._

**Situation.** Search tools returned large records; conversations hit the context limit and trimming broke later write steps.

**Task.** Keep the context bounded while every step that acts still gets the full record.

**Action.**
- A tool returns three things: the full record, a slim `ModelView`, and a `Handle` like `h:hotel/123`.
- The full record goes into a session-scoped entity cache; the model sees only the view and the handle.
- The model calls `expand(handle, fields)` for detail on demand; write steps hydrate the full record by handle.
- `ContextAssembler` enforces a token budget with per-source priorities; files go to an `ArtifactStore` and the record carries only a ref.

**Result.** Context stays bounded as conversations grow. A test checks that hotel descriptions never reach the model unless it expands them.

```mermaid
sequenceDiagram
    participant M as Model
    participant X as Tool executor
    participant S as Entity cache
    M->>X: search_hotels(city=Lisbon)
    X->>S: store full records under a handle
    X-->>M: slim view + handle
    M->>X: expand(handle, fields=[cancellation])
    X->>S: read record
    X-->>M: just the requested fields
```

*The full record stays server-side; the model pulls detail only when it needs it.*

### How does the context assembler decide what to keep?

It fits the history into a token budget, newest first, and never splits a tool exchange: an assistant message with tool calls and its results stay together or go together, because providers reject orphaned results. It emits `ContextAssembled` with the estimated tokens and how many messages it dropped, so you can see when a conversation is being truncated. The estimate is rough, about four characters a token, which is fine for budgeting; I'd swap in a real tokenizer per provider if [precision](https://en.wikipedia.org/wiki/Precision_and_recall) started to matter.

### Walk me through the tool pipeline.

Schema check, guard, hooks and policy, then the call within its deadline, then store the record. Arguments are validated against the Pydantic input model, so the schema the model sees and the validation are the same thing. The guard is the tool's own sanitize-and-clamp step. Hooks and policy run on validated input, so policy decisions are made on data that is known to be well formed. A hook can deny, or rewrite the call, and a rewrite is validated again before it runs. Every exit is an event with a status. Hooks fail closed: a hook that throws denies the call.

```mermaid
flowchart LR
    call["Model emits a call"] --> schema["Schema check (Pydantic model)"] --> guard["Guard: sanitize, clamp"] --> policy["Hooks and policy (validated input)"] --> run["Call within deadline"] --> store["Store record and artifacts; return view, handle, refs"]
    schema -- invalid --> err["Short error back to model"]
    guard -- unsafe --> err
    policy -- denied --> err
    policy -- rewritten --> schema
    run -- "timed out" --> deg["Degraded result"]
```

*Policy sees only validated input, and a rewrite is validated again.*

#### STAR version

_STAR answer to "How do you make tool calls safe?", about two minutes, with a diagram to sketch._

**Situation.** Models send malformed arguments, call tools they shouldn't, and tool results can carry [prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/). Policy checks on unvalidated input are easy to bypass.

**Task.** Make every call pass the same checks in the same order, and make denials explainable.

**Action.**
- One pipeline: schema check against the Pydantic input model, then the tool's guard (sanitize and clamp), then hooks and policy on validated input, then the call within its deadline.
- A hook may rewrite a call; the rewrite is validated again. Hooks fail closed.
- Policy follows [Cedar](https://docs.cedarpolicy.com/)'s rule: allow only if some rule permits and none forbids; anything unlisted is denied. Rules match on tool, source, tenant, actor, flags and arguments.
- Identity (tenant, actor, session) is required by the types, so no store or tool can be called without it.

**Result.** Every exit is an event with a status, and a denial records the rule ID and reason, so "why was this blocked?" has an answer.

```mermaid
flowchart LR
    call["Model emits a call"] --> schema["Schema check"] --> guard["Guard: sanitize, clamp"] --> policy["Hooks and policy"] --> run["Call within deadline"]
    schema -- invalid --> err["Short error back to model"]
    policy -- denied --> deny["Denied: rule id and reason"]
    policy -- rewritten --> schema
    run -- "timed out" --> deg["Degraded"]
```

*Policy sees only validated input, and a rewrite is validated again.*

### Why did hooks move after validation in milestone 2?

In milestone 1 hooks ran first, on raw arguments. That meant a policy rule matching `arg:country=XX` could be fooled by malformed input that later failed decoding, and policy authors had to handle garbage. Running after the schema and guard means policy sees exactly what the tool will run with. It also matches the design doc's diagram, which the code had drifted from.

### How does the model find tools when there are dozens of them?

A profile can mark tools as deferred. They're registered but not sent to the model. The model gets a `find_tools` tool that ranks deferred tools by keyword against their names and descriptions and activates the top matches. Remote agents and MCP tools are deferred by default in the travel example. The tool list is recomputed every turn, so a found tool appears on the next request.

### And skills?

A skill is instructions plus the tools they need. Only the skill's name and one-line description are in the system prompt. When a request matches, the model calls `load_skill`, gets the instructions back as a tool result, and the skill's tools become active. Many skills cost a few lines of context instead of pages. The travel example's itinerary skill keeps `export_itinerary` hidden until the skill is loaded.

### Where is the active tool set stored? What happens on resume?

It isn't stored separately. It's read back from the conversation: the successful results of `find_tools` and `load_skill` list what they activated, and the catalog scans the history for them. So a resumed session sees the same tools, there's no extra state to keep in sync, and the run record shows exactly when each tool appeared.

### How does memory work?

Memory has kinds. A `MemoryKind` has a name, a description, a scope (this session or this user across sessions), a Pydantic model and an entry limit. The model writes memory only by calling `remember` with a kind, a key and a value that must validate as that model, or `forget`. Invalid values come back as an error the model can fix. At the start of the loop, recalled entries are rendered into the system prompt within a character budget, newest first. Code can read and write the same memory with full types through `memory.get` and `memory.put`.

```mermaid
sequenceDiagram
    participant U as User
    participant M as Model
    participant P as Policy
    participant Mem@{ "type": "database" } as Memory store (typed kinds)
    U->>M: I always want a pool, under 150 a night
    M->>P: remember(kind=preference, key=hotel, value)
    P-->>M: allowed (signed-in actor)
    M->>Mem: decode value as Preference, scope USER
    Mem-->>M: saved preference/hotel
    Note over Mem: next session: entries recalled into the system prompt, newest first
```

*Every stored fact traces back to one tool call that policy allowed.*

#### STAR version

_STAR answer to "How does memory work, and why explicit writes?", about two minutes, with a diagram to sketch._

**Situation.** Background memory extraction stores things nobody asked for, and you can't explain where a fact came from or delete it cleanly.

**Task.** Give agents memory that is typed, explainable and deletable.

**Action.**
- Memory has kinds: a `MemoryKind` has a name, a scope (session or user), a Pydantic model and an entry limit.
- The model writes only through `remember` and `forget` tool calls, so policy applies and every fact has a tool call in the run record.
- Invalid values come back as an error the model can fix.
- Recalled entries go into the system prompt within a character budget, newest first.

**Result.** Less recall than automatic extraction, but every stored fact is traceable and deletable, which matters for trust and deletion requests.

```mermaid
sequenceDiagram
    participant U as User
    participant M as Model
    participant P as Policy
    participant Mem as Memory store
    U->>M: I always want a pool, under 150 a night
    M->>P: remember(kind=preference, key=hotel, value)
    P-->>M: allowed
    M->>Mem: validate as Preference, scope USER
    Note over Mem: next session: recalled into the prompt, newest first
```

*Every stored fact traces back to one tool call that policy allowed.*

### Why explicit remember instead of automatic extraction?

Provenance and control. Automatic extraction stores the model's guesses in the background, and when a user asks "why do you think I want a pool?" nobody can answer. With an explicit tool call, every fact has an event in the run record showing the turn, the arguments and the policy decision. It also makes privacy easier: policy can forbid `remember` for anonymous users, which the travel policy file does, and deletion is a single scoped call. The cost is lower recall, which I'd address with better instructions and evals on whether the agent remembers what it should.

### What stops memory from growing without bound or going stale?

Each kind has a max entry count; adding a new key past it evicts the oldest. Recall is capped by a character budget, newest first. Values are typed, so the model can't fill memory with free text in random shapes. Staleness is handled by keys: saving the same kind and key replaces the old value, and `forget` removes it. What I'd add is a TTL per kind.

### How are artifacts kept apart from the record, and why?

Tools can return files in `Ok.artifacts`, and flows can call `save_artifact`. The executor stores them in an `ArtifactStore` and emits `ArtifactCreated` with a ref: ID, name, media type, size and SHA-256. The model, the checkpoint and the event stream carry only that ref. A generated PDF or CSV never bloats a checkpoint, a trace or the context window, and the hash lets an eval or audit check the content without reading it. The file store hashes path parts and validates IDs, so a caller-supplied ID can't walk out of its directory.

## Security and multi-tenancy deep dive

### What does "identity in the types" mean?

Every store method takes a `RunContext`, and the only way to build a store key is `SessionScope.of(ctx)`, which reads tenant, actor and session from it. There's no overload that takes a bare session ID. So you can't write code that forgets the actor; it doesn't compile. Tenant, actor, session and run are value classes, so you can't pass an actor where a tenant is expected. The same scoping covers checkpoints, entity records behind handles, memory and artifacts. A handle or artifact ID from another session resolves to nothing, and there are tests for exactly that.

### How does the policy engine decide?

It uses Cedar's decision rule. A call is allowed only if at least one rule permits it and no rule forbids it. Forbid always wins, and anything no rule mentions is denied. Rules are lines in a text file: an optional ID, `permit` or `forbid`, conditions, and an optional reason. Conditions are `tool:`, `source:` (local, MCP or agent), `tenant:`, `actor:`, `flag:name=value` and `arg:name=value`, with `*` wildcards and `!` to negate. Every decision can be explained: which rules matched and why. A denial is a `HookDecided` event with the rule ID and reason, and the model is told not to retry.

```mermaid
flowchart LR
    call["Validated tool call"] --> match["Find every rule whose conditions all hold"]
    match --> forbid{"Any forbid matched?"}
    forbid -- yes --> deny["Deny: rule id and reason recorded"]
    forbid -- no --> permit{"Any permit matched?"}
    permit -- yes --> allow["Allow"]
    permit -- no --> deny2["Deny: no rule permits it"]
```

*Cedar's rule: permit needed, forbid wins, anything unlisted is denied.*

### Why not use Cedar itself?

I considered it. Cedar gives you a proper language, schema validation and formal analysis, which is the right call for a large organisation with many policy authors. For a runtime library I wanted zero native dependencies, a format a reviewer can read in a pull request, and errors at startup with line numbers. I kept Cedar's semantics so moving to Cedar later is a translation, not a redesign, and `PolicyDecisionPoint` is an interface, so a Cedar or OPA implementation can drop in.

### How do you defend against prompt injection through tool results?

Layers, because no single one is enough. Tool arguments are treated as untrusted: decoded against types, then guarded, then checked by policy, so an injected instruction can't make a tool do something its policy forbids. Deny-by-default means a tool nobody listed can't be called even if the model is convinced to try. Handles keep raw third-party text out of the context unless the model expands it. Memory writes are explicit and can be restricted by policy. What I'd add for production: marking tool output as untrusted data in the prompt, an output filter for sensitive tools, and human approval for side-effecting tools such as booking.

### What's the trust boundary for A2A?

The server takes a function that turns the caller's credentials and A2A context into a `RunContext`. That function is the trust boundary: it decides tenant and actor, and it can reject the call. The remote caller never picks its own tenant. In the example, every A2A caller is tenant `a2a` with one session per A2A context. On the client side, a remote agent is just another tool with source `AGENT`, so policy can switch remote agents off per tenant with a feature flag, as the travel policy does.

### How do you isolate tenants in the database?

Every table's primary key starts with tenant and actor, and every query binds them from the context. Session-scoped rows add the session; user-scoped memory uses an empty session marker so one key covers both scopes. For stronger isolation in Postgres, I'd add row-level security keyed on a session variable set per connection, so even a bug in a query can't cross tenants. For regulated tenants, a separate schema or database per tenant.

### What do you redact from traces?

The OTel observer doesn't record tool arguments unless you turn it on, and when you do, a redactor runs over them first. The default redactor masks common secrets and personal data patterns. Traces carry structure, timing and status, not content, by default.

### How would you handle a deletion request ("forget me")?

Because everything is keyed by tenant and actor, deletion is a scoped delete across checkpoints, entities, memory and artifacts. Explicit memory makes it auditable: every stored fact came from a tool call you can find in the run records. I'd add a single `purge(tenant, actor)` operation on the store and an event recording that it ran.

## Interop and state deep dive

### How does Tern use MCP?

Through the official `mcp` Python SDK over [Streamable HTTP](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports). `McpToolSource` lists a server's tools and wraps each one as a Tern `Tool` with source `MCP`, an allowlist, an optional name prefix and a timeout. From there they go through the same pipeline as local tools: schema, guard, policy, deadline, events. I used the SDK here, unlike for model providers, because MCP's session and transport details are worth not reimplementing, and its calls are short request-response, so cancellation control matters less.

### MCP and A2A both connect things. What's the difference, and why support both?

MCP connects an agent to tools and data: the agent stays in charge and the server does one thing. A2A connects an agent to another agent: the other side has its own model, reasoning, state and conversation, and it's often owned by another team. Tern uses MCP for capabilities and A2A for delegation.

### How do A2A handoffs work?

Two halves. `A2aServer` serves any Tern agent over A2A 1.0's [JSON-RPC](https://www.jsonrpc.org/specification) binding. It publishes the agent card at `/.well-known/agent-card.json` and handles SendMessage, SendStreamingMessage, GetTask and CancelTask. The A2A context ID becomes the Tern session and the task ID is the run ID. Streaming maps Tern events onto A2A: a task, then status updates, then artifact updates as text arrives, each answer part as its own artifact. On the other side, `RemoteAgentTool` discovers a card and exposes the remote agent as a tool. It streams with SendStreamingMessage so cancellation closes the connection, keys the remote conversation by the caller's session so follow-ups keep context, and sends the caller's deadline as metadata.

```mermaid
sequenceDiagram
    participant P as Planner agent
    participant R as RemoteAgentTool
    participant S as A2A server
    participant W as Weather agent
    P->>R: ask_weather(message)
    R->>S: SendStreamingMessage, contextId = planner session, deadline in metadata
    S->>W: run (session = contextId, deadline = earlier of the two)
    W-->>S: RunEvents
    S-->>R: task, statusUpdate, artifactUpdate ...
    R-->>P: Ok(answer), or Degraded(partial) at the deadline
```

*The callee inherits the caller's deadline and conversation; a slow callee returns a partial answer.*

#### STAR version

_STAR answer to "How do agents talk to other agents and to MCP tools?", about two minutes, with a diagram to sketch._

**Situation.** Agents needed tools from MCP servers and help from specialist agents owned by other teams, each with its own conventions for context and timeouts.

**Task.** Use open protocols without losing deadlines, identity or conversation context.

**Action.**
- MCP tools come in through the official `mcp` SDK and go through the same executor as local tools.
- `A2aServer` serves any Tern agent over A2A 1.0 JSON-RPC: agent card, send, stream, get and cancel. The A2A context ID becomes the Tern session.
- `RemoteAgentTool` exposes a remote agent as a tool. It streams so cancellation closes the connection, keys the remote conversation by the caller's session, and sends the caller's deadline as metadata.
- MCP is for tools; A2A is for agents that own their own reasoning and state.

**Result.** A slow callee returns a partial answer within the caller's budget, and follow-up turns keep context across agents.

```mermaid
sequenceDiagram
    participant P as Planner agent
    participant R as RemoteAgentTool
    participant S as A2A server
    participant W as Weather agent
    P->>R: ask_weather(message)
    R->>S: SendStreamingMessage, contextId, deadline
    S->>W: run with the earlier deadline
    W-->>S: RunEvents
    S-->>R: task, status and artifact updates
    R-->>P: Ok(answer) or Degraded(partial)
```

*The callee inherits the caller's deadline and conversation.*

### What happens if the remote agent is slow?

The tool keeps a small margin before the caller's deadline. If time runs out, it returns `Degraded` with whatever text arrived, so the planner can still answer and say part is missing. The remote server also received the deadline, so it stops work instead of finishing for nobody. A test runs two agents over real HTTP with a remote that takes five seconds, gives the caller a 1.5-second budget, and asserts a degraded result well inside that budget.

### Why hand-write the A2A layer instead of using an A2A SDK?

I wanted the server to be one small Starlette app and the client to reuse the same SSE reader as the model providers, without pulling a framework into a library meant to embed anywhere. The JSON-RPC binding is small: four methods and a few message shapes. I followed the 1.0 wire format: `ROLE_USER`, `TASK_STATE_*` names, `A2A-Version: 1.0`, and standard error codes. The cost is tracking spec changes; I'd add conformance tests against the SDK's client to catch drift.

### How do Postgres and SQLite share one store?

There's one `SqlStore` with all the SQL, written in the subset both databases support, including `INSERT ... ON CONFLICT DO UPDATE`. A small `Database` wrapper runs the blocking driver calls (stdlib `sqlite3` or `psycopg`) in a worker thread under a lock and rewrites `?` placeholders for Postgres. The same contract tests run against both, locally and in CI with a Postgres 16 service. The eval tables use the same wrapper.

#### STAR version

_STAR answer to "How does storage work across Postgres and SQLite?", about two minutes, with a diagram to sketch._

**Situation.** Production needs Postgres, but someone trying the example shouldn't need a database server, and two storage code paths drift.

**Task.** One store contract that runs on both, with no silent surprises in production.

**Action.**
- One `SqlStore` over a small `Database` wrapper; SQL is written once and placeholders are translated for Postgres.
- `store_from_env()` uses Postgres when `TERN_DATABASE_URL` is set and reachable, and SQLite otherwise, and always logs which and why.
- `TERN_REQUIRE_POSTGRES=true` turns the fallback off and fails fast, so production can't split state across local files.
- The same contract test suite runs against both databases in CI.

**Result.** Zero-setup locally and safe in production, with one code path. Tern Evals stores its results in the same store.

```mermaid
flowchart LR
    boot["store_from_env()"] --> set{"TERN_DATABASE_URL set?"}
    set -- no --> sqlite[("SQLite, logged")]
    set -- yes --> reach{"Postgres reachable?"}
    reach -- yes --> pg[("Postgres, logged")]
    reach -- no --> req{"TERN_REQUIRE_POSTGRES?"}
    req -- yes --> fail["Fail fast"]
    req -- no --> sqlite2[("SQLite fallback, warning")]
```

*The fallback is never silent, and production turns it off.*

### How does the fallback work, and isn't silent fallback dangerous?

`store_from_env()` uses Postgres when `TERN_DATABASE_URL` is set and reachable, and SQLite otherwise. It's never silent: startup logs which store it picked and why. And the risk is real: in production, falling back to a local file would quietly split state across instances. So `TERN_REQUIRE_POSTGRES=true` turns the fallback off and fails fast. The default suits a developer trying the example; production config sets the flag.

```mermaid
flowchart LR
    boot["Startup: store_from_env()"] --> set{"TERN_DATABASE_URL set?"}
    set -- no --> sqlite[("SQLite at TERN_DB, logged")]
    set -- yes --> reach{"Postgres reachable?"}
    reach -- yes --> pg[("Postgres, logged")]
    reach -- no --> req{"TERN_REQUIRE_POSTGRES?"}
    req -- yes --> fail["Fail fast at startup"]
    req -- no --> sqlite2[("SQLite fallback, warning logged")]
```

*The fallback is never silent, and production turns it off.*

### How do checkpoints and resume work?

At the end of each turn the agent saves the message history and a turn counter, keyed by tenant, actor and session. The next turn loads it, appends the new user message and continues. Tool calls without results are stripped before saving. Which tools are active is derived from the history, so resume needs no other state. Entity records behind handles live in the same store with a TTL and a purge job.

### How would you scale this out horizontally?

Agents are immutable and all session state is in the store, so any instance can serve any turn. Put the instances behind a load balancer and point them at Postgres. Two things need care. Concurrent turns on the same session would race on the checkpoint, so I'd add optimistic concurrency with a version column, or route a session to one instance. And A2A CancelTask and GetTask look up tasks in memory on the instance that ran them, so in a cluster that state moves to the shared store or a pub-sub channel.

## Quality, evals and observability

### What does "eval-native" mean here?

The eval system reads the same event stream as everything else, so there are no adapters per Tern agent. A run becomes a `RunRecord`, a versioned contract: final text, outcome, route, tool calls with arguments and statuses, grounding (the tool output the answer could cite), usage, latency, the fingerprint, and the case echoed back. Other agents fill the same record through an HTTP (SSE or AG-UI) or A2A target, translated once in the target, never in an evaluator. Deterministic evaluators run first; LLM judges are opt-in. The `tern-eval` CLI reads `evals.yaml` and JSONL datasets and gates CI on thresholds.

### Why deterministic assertions first, rather than LLM-as-judge?

_Links: [LLM-as-judge](https://arxiv.org/abs/2306.05685)_

They're cheap, fast, stable and explainable. Most regressions in an agent show up in its behaviour, not its prose: it stopped calling the search tool, it passed the wrong city, it went over budget, the router sent a greeting to the model. You catch those exactly, with no judge variance. A judge is right for answer quality and tone, but I want it on top of a deterministic floor, not instead of one.

### How does Tern Evals work as a shared platform?

It's a library plus a CLI that each team runs in its own repo, not a central service, because a shared eval service turns into the queue every team waits on. A team adds one `evals.yaml`, a JSONL dataset and a CI step. Every evaluator is tagged on three axes (category, whether it needs a reference, and whether it's deterministic or a judge), so a team picks checks by the question they answer. Each evaluator declares the record fields it reads, and preflight fails before any case runs if a case expects something the target can't report. That rule exists because an earlier toolkit scored missing fields as 0.0, which looked exactly like a regression. A score is a number or *not applicable* with a reason, never a silent zero, and a gate on a metric with no scores fails. Results go to the same SQLite or Postgres store as the runtime, with a baseline per dataset, and every run writes `report.json` and a Markdown report ready to post on the PR.

### How do you trust an LLM judge?

I don't, until it agrees with people. Each judge is a versioned prompt file plus an output schema. The reply must match the schema; a bad reply is retried once with the error, then marked not applicable, never guessed. Every score records the prompt hash and judge model. `tern-eval calibrate` runs a judge on a small human-labelled set and writes a card with accuracy, precision, recall and [F1](https://en.wikipedia.org/wiki/F-score) for the failure label, and [Cohen's kappa](https://en.wikipedia.org/wiki/Cohen%27s_kappa). Below 0.6 the judge is report-only: its scores show up, but it can't gate. Editing the prompt or changing the model makes the card stale. Faithfulness is scored per claim (supported over total minus generic), so a reviewer sees which sentence failed instead of a single "ungrounded" flag.

_STAR version: see "How do you trust an LLM judge?" in [evals-interview-guide.md](evals-interview-guide.md#how-do-you-trust-an-llm-judge)._

### How do you test the runtime without calling a model?

`ScriptedModel` replays scripted turns: text, tool calls, delays and usage. The whole loop, tools, routing, memory, policy, fan-out and A2A are tested against it, deterministically, with no network and no keys. Provider adapters are tested separately against a local HTTP server that replays recorded SSE streams, which checks parsing and cancellation without spending tokens. The store contract runs against SQLite and Postgres. The A2A tests start two agents on real HTTP servers.

### What does the tracing look like?

`TernTracing` observes the event stream and builds OpenTelemetry spans following the GenAI [semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/): `invoke_agent` for the run, `chat` per model call, `execute_tool` per tool call, with model, token usage, tool status and the route as attributes. It's an observer, so tracing can't change behaviour, and turning it off can't break a run. Tool arguments are off by default and redacted when on.

### What's the run fingerprint for?

Every `RunStarted` event records the harness version, profile ID and version, model, a hash of the rendered prompt, every tool's name and version, and the feature decisions for the session. When two runs behave differently, you diff fingerprints first. Most "the agent got worse and nobody changed anything" incidents turn out to be a prompt edit, a tool version bump, a model alias moving, or a flag, and the fingerprint names which one.

### How would you catch a regression before it ships?

Three gates. Unit and contract tests on every change. The eval dataset in CI against a pinned model, failing below threshold, with the per-case diff showing which assertion broke. And a shadow or [canary](https://martinfowler.com/bliki/CanaryRelease.html) step in production: run the new profile on a slice of traffic, compare outcomes, tool usage, latency and cost from the event records, and roll back on the fingerprint if they move. Because profiles are versioned, rollback is swapping a profile, not a deploy.

```mermaid
flowchart LR
    change["Change: code, prompt, tool or model"] --> unit["Unit and contract tests (ScriptedModel, SQLite + Postgres)"]
    unit --> eval["tern-eval run --gate: deterministic checks, calibrated judges, thresholds"]
    eval --> canary["Canary profile version on a slice of traffic"]
    canary -- "outcomes, latency, tokens hold" --> ship["Roll out"]
    canary -- "they move" --> back["Roll back by swapping the profile"]
```

*Three gates, all reading the same run records.*

### How do you measure time to first token and why does it matter?

From `RunStarted` to the first `TextDelta` the client can see, measured on the event stream so it includes routing and any tool work before the answer. It's the number users feel. Fixed flows and answer-first streaming both exist to keep it low: one skips the model, the other stops optional work from delaying the answer.

### What would you monitor in production?

Outcome mix (how many runs end in `DEADLINE` or `TURN_LIMIT` rather than an answer), degraded and failed rates per tool, time to first token and total latency percentiles, tokens per run by profile version, policy denials by rule, enrichments dropped for lateness, and eval pass rate on sampled live traffic. All of them come from events that already exist.

## Scale, cost and production readiness

### Where does latency come from in an agent turn, and how does Tern reduce it?

Almost all of it is model calls and slow tools, not the runtime. Tern attacks it structurally. The router sends known journeys to fixed flows with no model call. Tools in one model turn run in parallel. Fan-out runs independent lookups concurrently, and `FirstGood` hedges a slow dependency. Answer-first streaming keeps optional content off the critical path. Deadlines turn a slow dependency into a degraded answer instead of a hung turn. The router's classifier uses a small model, and it's skipped entirely when a rule matches.

### How do you control token cost?

Handles keep large payloads out of every turn. Deferred tools and skills keep long tool lists and instructions out of every request. The context assembler enforces a token budget. Profiles cap turns, total tokens and output tokens per run. Fixed flows cost nothing. And because every `ModelResponded` event carries usage, cost per profile version is a query over events, so a prompt change that doubles tokens shows up in the canary.

### What's the throughput model?

Runs are asyncio tasks, so a waiting run holds no OS thread. The limits are external: provider rate limits, tool back ends and database connections. I'd add a concurrency limiter per provider and per tool, with queueing that respects the run's deadline, so a run that would wait past its deadline fails fast instead of queueing for nothing.

### What's missing before you'd run this in production?

I'd be specific:

- A load test against real providers, to prove deadlines and cancellation under concurrency.
- A pooled `DataSource` by default, and optimistic concurrency on checkpoints for concurrent turns on one session.
- Durable mid-turn resume, so a crash doesn't lose a turn's tool work.
- A circuit breaker and rate limiter per tool and provider.
- Human-in-the-loop approval for side-effecting tools.
- Authentication on the HTTP and A2A endpoints; the example trusts a header.
- A2A push notifications and shared task state for long-running tasks across instances.
- Retries with backoff for transient provider errors, within the deadline.

### Build vs buy: why would a company adopt this instead of a framework?

Most wouldn't adopt Tern as-is; it's a reference implementation. The argument is for its ideas. A company with strict latency, isolation and audit needs should demand these properties from whatever it adopts: deadlines that propagate, degraded results, identity the stores enforce, one event stream, deterministic evals. If a framework gives them, use it and contribute the gaps. If it doesn't, the thin runtime here is small enough to own. My job as a principal is to make that call explicit with a short evaluation, not to default to building.

### How does this compare to the Claude Agent SDK or OpenAI Agents SDK?

_Links: [Claude Agent SDK](https://docs.claude.com/en/api/agent-sdk/overview), [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)_

They're excellent at the agent loop and give you hooks, sub-agents, MCP and tracing out of the box, mostly in Python and TypeScript. Tern borrows several of their ideas, such as skills, deferred tools and pre-tool hooks. Where it differs is deadlines and degraded results as first-class types, identity in the store APIs, and evals built on the same event stream. If I had no strict latency or isolation requirement, I'd start with one of them.

### What's on the roadmap?

In order: production hardening (the list above), human-in-the-loop interrupts, durable execution so a long task survives restarts, A2A push notifications, an MCP server mode so Tern agents can be tools to other hosts, and a prompt registry behind `PromptSource` with versioning and A/B decisions recorded in the fingerprint.

## Curveballs and pushback

Interviewers use these to see whether you defend a decision with reasons or just defend it. Agree with what's true in the challenge, then explain the trade-off.

### "Isn't this just a weekend wrapper around an LLM API?"

The LLM call is about a tenth of it. The rest is what breaks in production: deadlines that nest, cancellation that actually closes sockets, isolation the type system enforces, a single ordered record of what happened, and evals that read that record. Pick any one and I'll show you the test that pins it down.

### "Your token estimate is four characters per token. That's sloppy."

It's deliberately cheap, because it's only used to decide what to drop from history, and it errs on the side of keeping the newest messages. Being off by 20% costs a little context, not correctness. If budgets got tight, I'd put a tokenizer behind the same function per provider. I'd rather spend complexity where errors are expensive.

### "Why not let the model call any tool and rely on the system prompt for rules?"

Because a prompt is a request and a policy is a guarantee. Injected text can talk a model out of a prompt rule; it can't talk the executor out of a deny. Prompts shape behaviour; policy bounds it.

### "Explicit memory means the agent forgets things users expect it to remember."

True, and that's the trade I chose. The fix is better instructions plus an eval that checks the agent calls `remember` when a user states a preference. That's measurable. Background extraction trades a recall problem you can measure for a trust problem you can't.

### "Hand-rolled A2A will drift from the spec."

It can. The surface is small and I followed the 1.0 wire format, but the right guard is conformance tests against the official SDK's client and the spec's examples in CI. If the surface grew, with push notifications and the REST binding, I'd revisit using the SDK's client module.

### "The SQLite fallback will bite someone in production."

Agreed, which is why it logs its choice and why `TERN_REQUIRE_POSTGRES` exists to make it fail fast. The default is tuned for the first five minutes with the project; production config flips it. I'd also expose the chosen store in a health endpoint.

### "What happens if two requests for the same session arrive at once?"

Today the last checkpoint write wins, so one turn's history could be lost. That's a real gap. The fix is a version column with compare-and-set on save and a retry or a clear conflict error, or sticky routing by session. I'd write the failing test first.

### "How do you know the deadline logic works under load?"

I know it works in tests, including real HTTP and stalled streams. I don't yet know its behaviour under thousands of concurrent runs against real providers. That's the first item on the production list, and I'd measure deadline outcomes and leaked work under a load test before claiming more.

### "Fan-out with FirstGood wastes money on the losing calls."

It can. Hedging is a latency-for-cost trade, and it's opt-in per fan-out. Good practice is to hedge only after a delay (start the second branch only if the first is slow) and only on idempotent, cheap reads. A delayed-start option on `Branch` would be a small addition.

### "Why should I believe this reflects your production experience if none of the original code is here?"

Because each feature maps to a specific production failure, and I can walk you through the failure, why the obvious fix wasn't enough, and the trade-offs in what I built. The code is new on purpose: it's mine to share, and rewriting it forced me to separate what was essential from what was incidental to one company's stack.

### "If you had two more weeks, what would you build?"

The load test and the concurrency fixes it would surface, then human-in-the-loop approval for side-effecting tools. Those are the gaps between a strong reference implementation and something I'd put real users on.

### "What's one thing you'd cut?"

The router's model classifier is a candidate. Rules plus the open loop cover most cases, and the classifier adds a model call and a source of variance. I kept it because it's off with one setting and the decision is logged, but in a latency-critical product I'd measure whether it earns its place.
