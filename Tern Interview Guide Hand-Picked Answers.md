# Tern Interview Guide Hand-Picked Answers

_Hand-picked stories for the questions interviewers ask most. The live, editable version is a Claude Doc; this copy is kept with the code._

## Index

1. [How to use this doc](#how-to-use-this-doc)
2. [Tell me about Tern](#tell-me-about-tern)
3. [Tell me something about yourself](#tell-me-something-about-yourself)
4. [Hardest technical challenge you encountered, and how you solved it](#hardest-technical-challenge-you-encountered-and-how-you-solved-it)
5. [Tell me about a difficult trade-off you made](#tell-me-about-a-difficult-trade-off-you-made)
6. [A feature that took longer than expected and a deadline got pushed](#a-feature-that-took-longer-than-expected-and-a-deadline-got-pushed)
7. [What would you have done differently if you started this project now?](#what-would-you-have-done-differently-if-you-started-this-project-now)
8. [What's a lesson you learned and built into the platform?](#whats-a-lesson-you-learned-and-built-into-the-platform)

## How to use this doc

Each story is written as situation, why it was hard, what I did, result, then a bridge to Tern. Before you use them, check every "I" against what you actually did, and keep internal numbers out: say it in kinds of improvement.

| Story | Lead with it for | Also works for |
| --- | --- | --- |
| A: The slow specialist | Hardest technical challenge | System design, latency, reliability, failure handling |
| C: The context window | A difficult trade-off you made | LLM-specific problems, cost or latency control, a quick fix that kept failing, a design decision in Tern, large data or files |

The two pair well. A bounds time and C bounds context. If someone asks what principles guide your agent designs, tie them together: every resource the model touches gets an explicit budget, and running out degrades the answer instead of failing it.

## Tell me about Tern

**The two-liner.** Tern is an agent harness that I built from the lessons of shipping our first trip-planning agent, and from what issues other teams building agents across the company kept running into. It makes the hard production parts the default: bounded latency, bounded context, isolated state, and one event stream that the UI, traces and evals, [SSE](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events), [A2A](https://github.com/a2aproject/A2A) all agree on. It powers all the agents you see today on Expedia.com, hotels.com and Vrbo.com.

**What breaks without it.** Each of these hit us or another agent team in production, and each one is a default in Tern:

| Without Tern | What Tern does instead |
| --- | --- |
| Tool payloads overflow the context, and trimming fields breaks later steps | Tools return a slim `ModelView` plus a `Handle`; the full record stays server-side, the model calls `expand` for detail, and a token budget decides what stays in context |
| One slow dependency hangs the whole turn | Every run carries a deadline that shrinks as calls nest; a slow tool returns `Degraded` instead of an error, and cancelling closes the connection |
| State leaks between users | Identity (tenant, actor, session) is required by the types, so no store can be called without it, and it travels with every tool call |
| A regression can't be traced to the change that caused it | Every run records a fingerprint: model, prompt hash, profile version, tool versions and feature decisions, so two runs can be diffed first |
| The UI, traces and metrics disagree about the same turn | One sequenced `RunEvent` stream is the only source; SSE, [AG-UI](https://docs.ag-ui.com/introduction), [OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/), A2A and evals are all views of it |
| Every team rebuilds the same multi-agent plumbing | Fan-out with join policies, answer-first streaming, typed memory, a policy engine, A2A handoffs, and [Postgres](https://www.postgresql.org/about/) or [SQLite](https://www.sqlite.org/about.html) storage come built in |

**How it works.** A turn starts at a router: rules first, then a small classifier. Known journeys go to fixed flows that skip the model entirely; open-ended asks go to the agent loop. Every tool call, whether local, over [MCP](https://modelcontextprotocol.io/docs/getting-started/intro) or to another agent over A2A, goes through one pipeline: schema validation, guards, the policy check, then execution under the caller's remaining deadline. State lives in pluggable stores keyed by identity, with Postgres for production and SQLite as the zero-setup fallback. Everything that happens is emitted as one ordered event stream, and every client protocol, trace and eval is an adapter over that stream. It's written in [Kotlin](https://kotlinlang.org/docs/home.html) with a Java API, and the model providers are raw streaming HTTP so cancellation really stops the work.

**Impact.** For the problems it came from, the change is in kind: turns that used to time out now answer with partial data and say what's missing; context stays bounded as conversations grow; one user's state can't reach another by construction; and "why did behaviour change?" starts with a diff of two fingerprints instead of a hunt. For teams, a new agent gets deadlines, isolation, tracing and evals on day one instead of rebuilding them. As a codebase, it ships with a reference travel-planning agent and more than 60 tests that run with a scripted model and no API keys, with the store contract run against both Postgres and SQLite.

**If they ask what's not done yet,** say it plainly: it hasn't been load-tested against live models, connection pooling and durable mid-turn resume are next, and typed structured output is on the roadmap.

## Tell me something about yourself

Most recently, I was a Principal Software Engineer at Expedia, where I led architecture and development initiatives across our Agentic AI and engineering platforms.

My responsibilities spanned defining technical strategy, designing scalable distributed systems, hands-on development, and driving alignment across multiple engineering and product teams.

One of my major initiatives was building a suite of AI agents across Expedia, Hotels.com and Vrbo, covering use cases such as trip planning, lodging comparison, a lodging expert, an activities expert, search and customer service. Collectively, these initiatives contributed over $50 million in top-line impact and $15 million in cost savings.

Beyond building customer-facing applications, a significant part of my role was building reusable platform capabilities. For example, I led the development of an AI evaluation platform adopted by more than 10 engineering teams.

What I enjoy most is finding ambiguous problems that several teams are each solving on their own, and turning them into shared platform capabilities the whole company can build on.

**Example, if they ask "tell me more about the evaluation platform":** Each agent team was testing its own way: a folder of sample prompts, a script, and someone eyeballing the answers before a release. So a prompt change could break a flow and nobody knew until users did. I built one shared platform: a common dataset format for real user asks with expected outcomes, a library of shared evaluators (did it call the right tools with the right arguments, is the answer grounded in the tool results, an LLM judge for tone and helpfulness), and an orchestrator that runs a suite on every prompt, model or tool change and compares it with the last good run. A team could onboard by adding a dataset and picking evaluators, with no new code. That's what got it to more than 10 teams: it was easier to adopt than to keep their own scripts.

**Optional close, if they ask what you're working on now:** Recently I've been building Tern, an agent runtime in Python, to turn the patterns I kept rebuilding across those agents (deadlines, slim tool views, one event stream, identity in the types) into a reusable foundation.

## Hardest technical challenge you encountered, and how you solved it

**The slow-specialist story.** Tell it as situation, why it was hard, what I did, result, then bridge to Tern.

**Situation.** A coordinator agent handed work to specialist agents over A2A, and enriched answers by fanning out to several of them in parallel. When one specialist was slow, the whole turn hung: the user saw a spinner and then a timeout, even though the other branches had already finished. Timeouts were set per service and didn't add up, so a child could wait longer than its parent had left. And cancelling didn't actually stop the work downstream.

**Why it was hard.** It wasn't one bug, it was a missing contract across services. Fixing it needed three things together. Time had to be a budget that shrinks as calls nest, not a number each service picks. Cancellation had to reach the socket, which SDK streaming clients don't reliably do. And "partial" had to become a valid answer that both the model and the UI understand, rather than an error.

**What I did.**

- Every request carries one absolute deadline. Each child call gets the parent's remaining time minus a reserve for synthesis, so nested work can never outlive its caller.
- A branch that runs out of time returns a degraded result, not an error, so the model can still answer with what it has and say what's missing.
- Fan-out joins with a policy (all, first good, quorum) instead of always waiting for every branch.
- A fast path answers first and adds enrichment after, so most requests never wait on the slow branches at all.
- Remote handoffs got [circuit breaker](https://martinfowler.com/bliki/CircuitBreaker.html)s, so a specialist that keeps failing is skipped instead of retried into the deadline.

**Result.** Turns that used to time out now answer with partial data. Latency is bounded by design instead of by the slowest dependency, and a slow specialist degrades one part of an answer instead of the whole turn. Say it in kinds of improvement like these, not numbers.

**Bridge to Tern.** `RunContext` carries the deadline and `child(budget, reserve)` hands out smaller budgets. Tools return `Ok`, `Degraded` or `Failed`, and `fanOut` takes a join policy. The model providers are raw streaming HTTP instead of vendor SDKs, so cancelling a run closes the connection; a test shows a stalled stream now stops right away.

**Lesson to say out loud:** treat time as a budget that flows down the call tree, and make "partial" a first-class answer.

**Example to walk through.** A user asks: "Plan three days in Lisbon in May for two of us, under two thousand dollars." The coordinator has, say, an eight-second budget for the turn. It keeps one second in reserve for writing the answer and fans out to three specialists with what's left: hotels, flights and activities. Hotels and flights come back in two seconds. The activities specialist is having a bad day and doesn't answer. Before: the whole turn sits waiting on activities until it times out, and the user gets an error even though hotels and flights were ready. After: activities hits its budget and returns a degraded result, and the coordinator answers on time: "Here are two hotels and the best flights. I couldn't get activity ideas right now; want me to try again?" The user gets most of the answer, and the gap is stated, not hidden. (The numbers are illustrative; use them to make the mechanism concrete, not as measurements.)

```mermaid
flowchart LR
    subgraph before["Before: per-service timeouts"]
      direction TB
      c1["Coordinator agent"] --> s1["Specialist 1: done"]
      c1 --> s2["Specialist 2: done"]
      c1 --> s3["Specialist 3: slow"]
      s3 -.- h1["Whole turn waits, then times out"]
    end
    subgraph after["After: one shrinking deadline"]
      direction TB
      c2["Coordinator: deadline D"] -- "D minus synthesis reserve" --> f["Fan-out with join policy"]
      f --> b1["Specialist 1: Ok"]
      f --> b2["Specialist 2: Ok"]
      f --> b3["Specialist 3: timed out, Degraded"]
      b1 & b2 & b3 --> syn["Answer with partial data"]
    end
    before ==> after
```

*One deadline flows down; a slow branch degrades its part instead of hanging the turn.*

## Tell me about a difficult trade-off you made

**The context-window story.** It's a real tension, not a bug, which is what this question is after. Tell it as the tension, the options, the decision, what it cost, then the result.

**The tension.** Search tools returned full records (hotels, flights, itineraries) straight to the model. The model reasons better with a small view: big payloads made turns slow and expensive, long conversations hit the context limit, and answer quality dropped as the model waded through fields it didn't need. But the write steps, like booking or saving a trip, need the full record. Every production fix stripped a few more fields, and then a later step broke because it needed one of them. Trimming for the model broke the system, and keeping everything broke the model.

**The options.** Keep full payloads and buy a bigger context window: simple, but cost and latency grow with every turn and quality still drops. Keep trimming per tool: cheap today, but it's whack-a-mole, and every trim is a bet about what a later step won't need. Or stop choosing, and give each side its own representation.

**The decision.** I took the third. Every tool result has three parts: the full record, kept server-side in an entity cache; a slim view, which is all the model sees; and a handle, an ID the model passes back. Write steps hydrate the full record from the handle, so nothing they need goes through the prompt. If the model needs more detail it asks for it with an explicit `expand` call, instead of carrying everything every turn. On top of that, a context budget with per-source priorities and summarization, so overflow is planned for rather than found in production. Files follow the same rule: stored as artifacts, referenced by ID.

**What it cost.** More moving parts: a cache to scope and expire, handles that can go stale, and an extra round trip when the model does need detail. Tool authors have to design a view, not just return an object. I accepted that because the cost is paid once per tool, while the old cost was paid on every turn and every incident.

**Result.** Context stayed bounded as conversations grew, turns got cheaper and faster, and write steps stopped breaking, because they read the full record by ID instead of whatever survived trimming. Say it in kinds of improvement, not numbers.

**Bridge to Tern.** Tools return a `ModelView` and a `Handle`; `expand` fetches detail on demand; `ContextAssembler` enforces the token budget; `ArtifactStore` keeps files out of the record.

**Lesson to say out loud:** separate what the model needs to reason from what the system needs to act.

**Example to walk through.** A user asks for hotels in Paris. The search tool returns twenty hotels, and each full record is large: photos, every room type, policies, amenities, reviews. Before: all of that goes into the prompt, and three searches later the conversation is near the context limit. After: the model sees only the name, price, rating, neighbourhood and a handle like `h:hotel/123` for each hotel, a few lines instead of pages. The user says, "Book the second one, the room with free cancellation." The model calls `expand` on that handle for room types, gets just the rooms, and picks the right one. Then the booking tool hydrates the full record from the handle on the server, so it has every field it needs, including the ones the model never saw.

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

## A feature that took longer than expected and a deadline got pushed

**The generative UI story.** Tell it as how you managed the slip, not why it happened: you saw it early, re-planned honestly, told people before the date, and cut scope instead of quality.

**Situation.** We were adding generative UI to an agent: instead of only text, the answer would include rich cards like hotel options, a day-by-day itinerary, or a comparison. The first design had the model call a UI tool to render each card. It worked in demos, but once we tested with realistic conversations, every tool round trip added seconds to the turn, and the cards only appeared at the end. Time to first useful content got worse, not better, which defeated the point of the feature.

**Why it slipped.** We'd estimated the UI work, not the latency. The tool-based design was the obvious one, and nobody had measured a tool round trip inside a streaming answer until late. Fixing it wasn't a tweak; it meant changing the contract between the agent and the UI.

**What I did.**

- I flagged it as soon as the latency numbers came in, before the date, and brought product two options: ship the slow version on time, or take a few more weeks and do it right. I recommended the second, because a slower answer would have hurt the core experience we were trying to improve.
- I redesigned it so UI parts are fields in the model's typed, structured output instead of tool calls. One schema carries both the answer text and the UI parts, so there's no extra round trip.
- We streamed partial JSON, so the UI renders each card as its fields arrive instead of waiting for the whole answer.
- I kept tools only for the cases where placement really mattered, and wrote that down as the rule: output fields first, tools only when needed.
- To protect the date, we shipped the text improvements on the original date and put the cards behind a flag that came on with the redesign.

**Result.** It shipped a few weeks late, but faster than the original design would have been: cards appear while the answer is still streaming, and the turn doesn't pay a tool round trip per card. The rule "output fields first" became the default for later UI work. Say the slip in rough terms, not exact dates or numbers.

**Lesson.** Measure the risky assumption first: for anything in the response path, latency is part of the requirement, not a later optimization. And when you slip, bring options and a recommendation, not just a new date.

**Example to walk through.** A user asks, "Compare these three hotels for a family trip." Before: the model writes an intro, calls a `render_comparison` tool, waits for the round trip, then writes the rest, and the comparison card appears only at the end. After: the model writes one typed output, a short summary plus a `comparison` field with one row per hotel (price, distance to the beach, family rooms, cancellation). Because the output streams as partial JSON, the summary text shows first and each row fills into the table as it arrives. The user is reading the comparison while the model is still writing it, and there's no extra round trip.

**Bridge to Tern.** Schemas come from [Pydantic](https://docs.pydantic.dev/latest/) models (`json_schema`), so they can't drift from the code, and answers stream as text deltas on the one ordered `RunEvent` stream to SSE and AG-UI clients. Typed structured output for the agent's answer, with UI parts as fields, is the next step on the roadmap; say so plainly if asked.

```mermaid
flowchart LR
    subgraph before["First design: UI through a tool call"]
      direction TB
      m1["Model writes answer"] --> t1["Calls render_ui tool"]
      t1 --> r1["Tool round trip"]
      r1 --> m1b["Model continues"]
      m1b --> u1["UI shows card at the end"]
    end
    subgraph after["Redesign: UI as structured output fields"]
      direction TB
      m2["Model writes one typed output"] --> s2["Answer text + UI fields, one schema"]
      s2 --> p2["Fields stream as partial JSON"]
      p2 --> u2["UI renders cards as fields arrive"]
    end
    before ==> after
```

*One typed output replaced a tool round trip per card, and cards render as they stream.*

## What would you have done differently if you started this project now?

**How to answer.** Pick one main change and one smaller one, say why, and show you've already applied the lesson. Don't list regrets, and don't blame anyone. The strongest version is "we built it in the right order for what we knew then, and here's what I'd do now that I know more."

**Main change: build the shared runtime contracts before the second agent, not after the fourth.** We built the first agents product by product, which was right for proving value fast. But each team made its own choices about timeouts, how to stream to the UI, how to key conversation state, and how to log. By the time we had several agents, the same problems showed up in each one, and we fixed them by retrofitting: migrating every service to one event stream, adding deadlines and degraded results, making identity required for state. Each retrofit was harder than building it in, because it touched running systems. Now I'd pull a thin shared runtime out as soon as a second agent started. Not a big platform, just the contracts: a deadline on every remote call, one ordered event stream, identity in every state call, and a standard tool result with a slim view.

**Smaller change: evals before features, not after launch.** The evaluation platform came after agents were already in production, so the first few prompt and model changes were checked by hand. Now I'd write the eval dataset for a journey before building it, and use the pass rate as the acceptance criterion with product.

**Example to walk through.** Take streaming to the UI. The first agent wrote its own streaming code and its own metrics callbacks. The second copied and changed them. By the third, the same turn could look healthy on one dashboard and broken in the UI, and fixing it meant migrating each service to one event model, one team at a time. If the event stream had been a shared contract from the second agent on, every new agent would have been observable and consistent on day one, and that migration would never have been needed.

**Close with what you did about it.** "That's the main reason I built Tern: it's the runtime I'd want to start with. Deadlines, the event stream, identity and slim tool views are the defaults, not things each team remembers to add."

**Why this answer works.** It shows judgement about sequencing, not just technical skill: moving fast first was right, and the lesson is about when to invest in the platform, which is a principal-level call.

## What's a lesson you learned and built into the platform?

**The unified agent data layer story: from endpoint wrappers to a data layer built for agents.** Also works for: a design mistake you corrected, how you design tools for agents, why MCP alone isn't enough, and a platform you defined from scratch.

**Situation.** The first agents exposed domain services through thin MCP wrappers, one tool per endpoint: get property, get rates, get reviews, get policies. It was fast to ship, and each domain team could publish its own tools.

**What went wrong.**

- Tool overload. As more services were wrapped, the tool list grew, tool descriptions alone took a big share of the prompt, and the model picked the wrong tool more often.
- Chatty turns. Comparing three properties meant three endpoint calls per property, nine in all, with the model stitching the data together and sometimes getting the maths wrong.
- Leaky payloads. Full legacy responses went into the context: internal codes, huge fields, and data the model should never see. Production fixes kept stripping fields, which broke later steps.
- Unhelpful errors. Legacy errors came through raw, so the model either retried blindly or gave up.

**What we changed.**

- Task-shaped tools like `compare_properties`, `lodging_details` and `find_activities`. Each one calls several services behind the scenes and returns one slim, model-friendly result.
- The full record stays server-side; the model gets a slim view plus a handle, so write steps still have every field.
- A small core tool set per agent, plus allowlists and tool search, so each agent sees only what it needs.
- Deterministic work moved out of the model: price maths went into a calculator tool.
- Errors translated into results the model can act on, with a deadline and a degraded result for slow services.

**We made it a product: the unified agent data layer.** Instead of each agent team wrapping services its own way, the task-shaped tools became one shared layer between the agents and the domain services, with its own requirements and spec that every tool had to meet:

- **Task-shaped contract.** Tools are named for a user job (compare, details, find), not an endpoint, and are versioned like an API.
- **Two views per result.** A slim model view with a size budget, plus a handle to the full record kept server-side.
- **Deadline propagation.** Every call takes the caller's remaining time and returns a degraded result instead of hanging.
- **Identity on every call.** User and tenant flow through to the domain service, so access is checked per user, not per service account.
- **Data hygiene.** PII and internal fields are filtered out of the model view by default.
- **Safe writes.** Writes take an idempotency key and need an explicit confirmation step.
- **Errors the model can act on.** Legacy errors are mapped to a small set of typed outcomes.
- **Protection for legacy services.** Rate limits, circuit breakers and one retry owner, so agent retries can't knock over a fragile service.
- **Observability.** Every call is traced end to end and its latency and token cost recorded per tool.

**The learning, as a platform rule.** A tool is a product interface for the model. Wrap endpoints to explore, but ship task-shaped tools through one data layer with its own spec. Every new tool had to answer three questions: what job does it do for the user, what is the smallest view the model needs, and what happens when a dependency is slow.

**Example to walk through.** A user asks, "Compare these three hotels for a family trip." Before: nine calls, thousands of tokens of raw JSON, and the model doing price maths. After: one `compare_properties` call returns a short row per hotel (price, family rooms, distance, cancellation) plus handles. When the user says "book the second one", the booking tool hydrates the full record from the handle.

**Bridge to Tern.** The rule is built in: tools return a `ModelView` and a `Handle`, `find_tools` and skills keep the tool list small, a calculator is built in, and every tool call gets a deadline and can return `Degraded`.

```mermaid
flowchart LR
    subgraph before["Before: one tool per endpoint"]
      direction TB
      m1["Model"] --> p1["get_property x3"]
      m1 --> r1["get_rates x3"]
      m1 --> v1["get_reviews x3"]
      p1 & r1 & v1 --> raw["Raw legacy JSON in context"]
      raw --> m1
    end
    subgraph after["After: unified agent data layer"]
      direction TB
      m2["Model"] --> c2["compare_properties(ids)"]
      c2 --> svc["Property, rates, reviews services"]
      svc --> cache[("Full records, server-side")]
      c2 --> slim["One slim row per hotel + handles"]
      slim --> m2
    end
    before ==> after
```

*Nine chatty calls and raw payloads became one task-shaped call with a slim result.*
