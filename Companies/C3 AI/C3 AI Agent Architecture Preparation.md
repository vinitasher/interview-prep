# C3 AI Agent Architecture Preparation

## Contents

- [C3 AI — Agent Architecture Deep-Dive Preparation](#c3-ai-agent-architecture-preparation)
  - [1. Multi-agent orchestration](#1-multi-agent-orchestration)
  - [2. Agent-to-agent (A2A) handoffs](#2-agent-to-agent-a2a-handoffs)
  - [3. Real-time streaming](#3-real-time-streaming)
  - [4. Multi-turn elicitation](#4-multi-turn-elicitation)
  - [5. Persistent memory](#5-persistent-memory)
  - [6. Whiteboard: “Design a multi-agent assistant for \[enterprise use case\]”](#6-whiteboard-design-a-multi-agent-assistant-for-enterprise-use-case)
  - [7. Rapid-fire questions you might get](#7-rapid-fire-questions-you-might-get)
  - [Public product references](#public-product-references)

> Your resume lists **multi-agent orchestration, A2A handoffs, real-time streaming, multi-turn elicitation and persistent memory**. Each one invites a “go deeper” question. This document prepares you to answer at three levels: 1. **Concept:** what it is and when to use it. 2. **Your system:** concrete design decisions with real details. 3. **Failure modes:** what went wrong and how you handled it. Interviewers learn the most here.
>
> Details come from `Expedia/architecture-deep-dives/trip-expert-architecture.md` and `itin-planner-architecture.md`. Following your earlier instruction, these answers are written as though **you designed and built them**. Say internal names generically: “our agent framework” rather than gen-bond, “the trace store” rather than LangSmith if asked to avoid vendors, and “the trip-planning agent” or “the activity-planning agent” rather than internal names.

> **Diagrams:** each section starts with a diagram. Practise drawing them from memory, because you’ll likely be asked to sketch at least one.

**Your two reference systems (say these names in the interview):**

|                      | Trip-planning agent (“super-agent”)                                                                     | Activity-planning agent                                                                             |
|----------------------|---------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Role                 | Orchestrator: lodging, flights, itineraries, plus handoff to a property specialist                      | Specialist / standalone agent: things to do, places to eat, itinerary build and adjust              |
| Stack                | LangGraph + DeepAgents, MCP tools, A2A sub-agents                                                       | LangGraph custom streaming loop, MCP tools                                                          |
| Streaming            | AG-UI events over SSE                                                                                   | AG-UI events over SSE, progressive tool execution                                                   |
| Memory               | Postgres checkpointer (short-term), long-term memory store behind flags                                 | Checkpointer + long-term memory node, personalization context                                       |
| Scale (measured day) | ~46K requests/day, ~1.5K chat turns, ~2K tool calls, ~90 handoffs; 0% handoff errors, ~1.5% tool errors | ~80K requests/day, ~26K short-term memory operations at 0% errors, ~25M tokens/day, TTFT p75 ~6.75s |

------------------------------------------------------------------------

## 1. Multi-agent orchestration

![](c3-ai-agent-architecture-preparation-assets/image-1.png)

Host agent: deterministic outer graph, model-driven agent loop, middleware, and its dependencies

*Host agent: deterministic outer graph, model-driven agent loop, middleware, and its dependencies. Source: `diagrams/1-orchestration.mmd`.*

### Concept questions

**“When would you use multiple agents instead of one agent with more tools?”** \> It depends on ownership and context, not on how many tools there are. I split when a \> domain is (a) owned by a different team with its own release cadence, (b) heavy on \> context, with its own prompts, data and reasoning that would bloat the parent’s \> context window, or (c) in need of separate permissions. Otherwise one agent with \> well-scoped tools is simpler, with fewer network hops and fewer failure modes. \> Our trip-planning agent kept search and flights as local tools but delegated \> property expertise to a separate specialist agent, because that domain had its \> own team, its own evaluation suite and lots of property data.

**“What orchestration patterns do you know?”** \> - **Router:** classify the request, send it to one handler. \> - **Supervisor / orchestrator:** a host agent decides which specialist to call, \> possibly several times, and composes the final answer. This is what we built. \> - **Hierarchical:** supervisors of supervisors, for large organizations of agents. \> - **Handoff / swarm:** control transfers fully to the next agent. \> - **Planner–executor:** plan first, then execute steps, sometimes with re-planning. \> \> We used a supervisor, because the host must own the conversation, the final voice and \> the client protocol. In a full handoff pattern the user ends up talking to whichever \> agent ran last, which breaks brand voice and conversation continuity.

**“Graph-based orchestration vs. a free-running agent loop?”** \> We used both, deliberately. The *outer* flow is an explicit graph with deterministic \> steps. In the trip-planning agent that’s refresh trip state → apply click signals → \> agent → write conversation summary. The *inner* agent is a model-driven loop. \> Deterministic things that must always happen, like refreshing the trip budget, \> shouldn’t depend on the model choosing to do them. Graphs also make every step \> observable on its own.

### Your system: decisions you made

- **Brand isolation by construction.** At startup we compile **one fully isolated agent graph per brand**. The Hotels.com graph has no flight tools bound at all, so there’s no per-request permission check to get wrong. \> *C3 tie-in:* “That’s the same principle I’d apply to tenant isolation for \> enterprise customers. Isolate by construction, not by runtime checks.”
- **Skill-scoped tool disclosure.** The model starts with only a couple of global tools. Reading a skill’s instructions unlocks that skill’s tools. A smaller tool surface means better tool selection and fewer wrong calls. The unlock is stored in checkpointed state, *not* inferred from message history, so compacting the conversation can’t re-lock a skill mid-workflow.
- **Tool allowlists on MCP servers.** We bind only explicitly allowlisted tools, never everything a server exposes, so a new upstream tool can’t silently show up in the model’s tool list.
- **Fail-open for unmapped tools, fail-closed for permissions.** A tool no skill claims stays visible (it costs a wasted schema, not an unreachable feature). Brand permissions are structural.

### Failure-mode questions

**“Tell me about a hard bug in your orchestration.”** \> Skills kept silently re-locking every turn. I’d stored the “unlocked skills” state as \> a private attribute, and private attributes don’t propagate across the subgraph \> boundary the agent runs behind. Unit tests passed because they built the agent \> without that boundary. **Only a live multi-turn run caught it.** I made it a \> checkpointed channel with a union reducer. The lesson I took: multi-turn \> behavior needs multi-turn tests. That’s a big part of why I invest in multi-turn \> replay in evaluation.

**“How do you stop runaway agents: loops, cost, time?”** \> Budgets at every layer. Every tool call gets a deadline (60s by default, overridable \> per tool). The model call has its own timeout, stream-chunk timeout and retry limit. \> The client gives the whole stream two minutes. The deadline is enforced *inside* the \> tool, not by wrapping it from outside. Cancelling from outside skips the tool’s \> error handling and leaves tracing spans unclosed. Turn-level step caps and token \> budgets prevent loops.

**“What happens when the user disconnects mid-turn?”** \> This was a real, costly bug. When the client disconnected, our cleanup cancelled the \> agent task and then *awaited* it. Awaiting from a scope that was already being \> cancelled swallowed the cancellation, so the graph kept running the whole turn for a \> traveler who had left. In production that was **105 abandoned turns in 14 days, each \> running up to ~60K tokens.** The fix was to cancel without awaiting in that path. \> It’s a good example of why cost observability per turn matters.

------------------------------------------------------------------------

## 2. Agent-to-agent (A2A) handoffs

![](c3-ai-agent-architecture-preparation-assets/image-2.png)

A2A handoff: discovery, session reuse, identity forwarding, UI events re-hosted, data returned to the model

*A2A handoff: discovery, session reuse, identity forwarding, UI events re-hosted, data returned to the model. Source: `diagrams/2-a2a-handoff.mmd`.*

### Concept questions

**“What’s A2A, and how is it different from MCP?”** \> MCP connects an agent to **tools and data**. The tool is a function: you call it and \> get a result. A2A connects an agent to **another agent**. The callee has its own \> reasoning, state and multi-turn session, and it can stream intermediate output. Each \> agent publishes an **Agent Card** at a well-known URL describing its skills and \> endpoint, so callers discover it. We used both: MCP for search, content and flight \> data, and A2A to delegate to the property specialist.

**“What goes into a handoff message?”** \> The task, correlation IDs, the relevant entity IDs and dates, and **one focused \> question**. References, not payloads. The specialist fetches current data from its \> own source of truth. Copying full payloads makes them stale, inflates tokens, and \> leaks data the specialist doesn’t need. The specialist returns a compact envelope: \> answer text, structured artifacts, status, and a bounded error.

### Your system: decisions you made

- **A reusable handoff framework.** Adding a new expert (flights, activities) is a config entry plus a thin tool, not copied transport code. One registry maps names to base URLs, and Agent Cards are fetched and cached at startup.
- **Hybrid A2A + AG-UI.** A2A carries discovery and transport, and the specialist’s UI events are tunneled inside it. The host **re-hosts** the specialist’s streamed UI events onto its own stream, so the user sees property cards live. Separately, it captures the specialist’s final data artifact and returns it to the model as the tool result. **The UI stream is for the user; the data is for the model.**
- **Interaction modes:** `agent_agui` returns the UI stream plus data; `agent_data` returns data only, for background calls.
- **Identity propagation.** We forward the caller’s auth headers (minus hop-by-hop headers), so the specialist checks the *traveler’s* token, not a shared service credential. The specialist enforces its own permissions.
- **Session continuity across turns.** A handoff gets a `context_id`. Later turns can **resume** that specialist session instead of starting cold. Sessions are stored in checkpointed state, so a session opened on turn 2 can still resume on turn 5.
- **Wrong-scope spawn policy.** If a follow-up changes scope, for example a single-property question inside an open *comparison* session, the host starts a fresh handoff instead of resuming the wrong context.
- **Versioned wire contract.** Artifact names, metadata keys and a `schemaVersion` are mirrored on both sides.

### Failure-mode questions

**“How do you handle a specialist that’s slow, down or returns garbage?”** \> Typed failure classes: timeout, unavailable, malformed envelope and domain failure \> each come back distinctly. The host gives the traveler a graceful answer, for example \> it answers from what it has and offers to retry, but the failure class is kept for \> metrics. On a measured day we had ~90 handoffs and 0% handoff errors or timeouts. \> We still treat “missing telemetry” as unknown, never as 100% success. A resumed \> session that has expired returns a structured `session_unavailable` and the host \> starts fresh.

**“How do you trace a request across agents?”** \> Correlation context travels in the handoff. Each layer (request, graph node, tool, \> handoff, model call) gets its own span and its own denominator. We never add \> handoff counts to tool counts, because they measure different layers.

**C3 angle: “How would you govern handoffs in an enterprise?”** \> Allowlisted specialists only. Propagate the end user’s identity so every agent \> enforces permissions. Use versioned contracts with schema checks at the boundary, and \> keep an audit record of every delegation: who asked, which agent, what was returned. \> This connects directly to what your MCP Gateway does for tools.

------------------------------------------------------------------------

## 3. Real-time streaming

![](c3-ai-agent-architecture-preparation-assets/image-3.png)

Streaming: progressive tool execution, partial-JSON emission, ID validation before cards

*Streaming: progressive tool execution, partial-JSON emission, ID validation before cards. Source: `diagrams/3-streaming.mmd`.*

### Concept questions

**“How do you stream agent output to the client? Why SSE?”** \> We stream **AG-UI events over Server-Sent Events**: run started, text chunks, tool \> start/args/end, UI component events, run finished or run error. SSE is one-way, uses \> plain HTTP, gets through proxies and reconnects easily, and agent output is mostly \> server-to-client. User input goes in as a new request. WebSockets add statefulness \> and infrastructure we didn’t need.

**“How do you reduce perceived latency?”** \> Four techniques we used: \> 1. **Stream text immediately**, token by token. \> 2. **Progressive tool execution.** We start running tool calls *while the model is \> still streaming*. Tool call N fires as soon as the first chunk of tool call N+1 \> arrives, which implies N’s arguments are complete. The last call fires when the \> stream ends. Independent tools overlap with generation. \> 3. **Prefetching.** Destination content and likely searches are fetched on turn \> start with tight timeouts (1–3s) and cached in state for 30 minutes. \> 4. **Progress keepalives** during long tool calls, so the user sees activity and \> idle timeouts don’t fire. \> \> We measure **time to first token** per flow and report it to both metrics and \> traces. p75 was ~6.75s on the activity-planning agent, which is why these \> optimizations mattered.

**“How do you stream *structured* output, not just text?”** \> The model emits a JSON schema with blocks: text, recommendation sections and so on. \> We parse the **partial JSON** on every chunk, using a deliberately permissive \> model so incomplete blocks don’t fail validation. We emit only the text *delta* for \> each block. A recommendation section is emitted once it’s complete, deduplicated by \> block index. At the end, a formatter **validates IDs against real search results**: \> it drops any ID the model invented, removes duplicates within and across sections, \> then emits the final cards.

**“Isn’t validating at the end too late if you’ve already streamed?”** \> Text streams early because it’s low risk. **Structured cards that reference real \> inventory are emitted only after validation**, because showing a nonexistent place \> is worse than showing it half a second later. Choose the streaming granularity by \> the cost of being wrong.

### Failure-mode questions

- **Client disconnects:** see the 105-abandoned-turns story in §1.
- **Stalled model stream:** a stream-idle timeout (120s) and a model stream-chunk timeout, separate from tool deadlines, because a stalled model isn’t a stalled tool.
- **Retried requests double-firing the welcome message:** a dedup guard. If the last message is already a tagged welcome or resume response, the graph ends immediately.
- **Known gap you can admit:** errors from progressively executed tools came back with an empty tool-call ID. That’s a minor correctness bug you’d fix by carrying the real ID through. Interviewers like candidates who know their system’s flaws.

------------------------------------------------------------------------

## 4. Multi-turn elicitation

![](c3-ai-agent-architecture-preparation-assets/image-4.png)

Elicitation as interrupt, checkpoint and resume (the same pattern as human approval)

*Elicitation as interrupt, checkpoint and resume (the same pattern as human approval). Source: `diagrams/4-elicitation.mmd`.*

### Concept questions

**“How does your agent decide whether to ask a clarifying question or just proceed?”** \> Ask only when the missing information materially changes the answer *and* can’t be \> inferred from the trip, the conversation or the user’s profile. Dates and destination \> for a booked trip come from trip context, so we don’t ask. “Romantic or family \> trip?” changes the recommendations, so we ask, once. Over-asking is a measurable \> failure. We evaluate elicitation quality in multi-turn evals, including “asked \> something it already knew”.

**“How did you implement it?”** \> As a **pause-and-resume** of the graph, not as an ordinary chat turn: \> - The model calls an `ask_user_input` tool with a structured question: pick one, \> pick any, or rank, always with a free-text option. The tool body never runs; it \> exists for its schema. \> - Middleware sees the call and **interrupts** the graph, which checkpoints the run. \> - The streaming layer turns the interrupt into tool-call events the client renders \> as an inline question card. \> - On the user’s answer, we **resume the paused run**, appending the answer as the \> tool result. The graph routes straight back to the model. \> \> The agent continues its plan with the answer, instead of re-deriving everything from \> a new message.

### Your system: tricky details (great for “what was hard?”)

- **Side effects before an interrupt fire twice.** On resume, LangGraph re-executes the whole node, so anything before `interrupt()` runs again. We moved event emission *out* of the middleware into the streaming layer.
- **A pending question must always be resolved.** An abandoned one leaves an unanswered tool call, and the next model call fails with a 400. Dismissal appends a synthetic tool result, then the user’s actual message, in that order.
- **Model shape ≠ wire shape.** A contract layer translates the model’s fields into the client’s UI fields, so either side can evolve.
- **Never rename a persisted constant.** The interrupt kind is written into live checkpoints, and renaming it would orphan paused conversations.
- **Resume skips pre-agent steps,** so we refresh trip state by hand on resume, and the resumed model sees the current budget and trip.
- **Client capability check.** The ask tool is hidden from clients that didn’t declare support for inline questions.

**C3 angle: human-in-the-loop approval is the same mechanism.** \> Interrupt, checkpoint, ask, resume is exactly how I’d implement approval for a risky \> action in an enterprise agent. The agent proposes, the graph pauses durably, and a \> human approves or edits. Because state is checkpointed, the approval can come minutes \> or days later, from a different person, with a full audit trail.

------------------------------------------------------------------------

## 5. Persistent memory

![](c3-ai-agent-architecture-preparation-assets/image-5.png)

Three memory classes, parallel init with a barrier, and fail-open long-term memory

*Three memory classes, parallel init with a barrier, and fail-open long-term memory. Source: `diagrams/5-memory.mmd`.*

### Concept questions

**“What kinds of memory does an agent need?”** \> Three classes with different lifecycles. Keep them separate: \> 1. **Short-term / conversation state:** the per-thread graph checkpoint (messages, \> tool results, artifacts, open sessions). Durable enough to resume, scoped to one \> conversation. \> 2. **Long-term / user memory:** preferences and facts across conversations (“prefers \> boutique hotels”, “travels with kids”). Optional enrichment. \> 3. **System-of-record data:** the actual trip and bookings. **Never stored in \> memory.** Always fetched from the owning service. \> \> The big mistake is letting a generated memory summary become the source of truth for \> transactional data.

**“How did you implement short-term memory?”** \> A Postgres-backed LangGraph checkpointer storing per-thread state. Each checkpoint \> operation is instrumented with metrics and traces. That’s how we know it ran ~26K \> operations a day at 0% errors. We also keep a capped rolling **planning history**, \> so later itinerary edits get the relevant context without rescanning the whole \> conversation.

**“How did you implement long-term memory, and how did you roll it out safely?”** \> Behind three independent flags, **write, read and inject**, with the chain \> inject ⇒ read ⇒ write enforced in config so an invalid combination can’t exist. \> We rolled out in stages: production ran **write-only** first, building up \> memories with zero user impact. Test ran write plus read, so we could inspect \> retrieved memories in traces before any reached the model. Injection comes last, \> behind evaluation.

**“What if the memory store is slow or down?”** \> Memory must never break the answer. Retrieval runs **at most once per session**, with \> a 5-second timeout. On timeout we emit a metric and continue without memory. One \> subtlety: the timeout cancels our *await*, but the underlying SDK call keeps running \> in its worker thread. We accepted that and documented it, and bounded the SDK’s own \> read timeout. We also found a legacy path with no read timeout at all, and flagged \> that it must have a guard before read is enabled there.

**“How do you handle a long conversation that exceeds the context window?”** \> Compaction and summarization for old turns, structured state for what must survive \> exactly. Artifacts like lodging lists, open specialist sessions and unlocked skills \> live in **checkpointed state channels, not message history**, so summarizing messages \> can’t lose them. Search tools return **slim projections** to the model (ID, type, \> short description) while full entities stay in a server-side cache. When the model \> writes an artifact, we fill in the full data from the cache. Full data never has to \> pass through the model’s context.

**“How do you evolve the memory or state schema without breaking live conversations?”** \> Versioned, additive-only records. New fields get defaults, unknown keys are ignored, \> and a record from a *newer* format is skipped with a log line rather than misread. \> So a rollback can read what a newer build wrote. Rolling back is normal, so this \> matters.

**Privacy and safety questions (likely at C3):** - *Retention / right to be forgotten:* long-term memory keyed by user, with a delete path and a retention policy. The system of record isn’t duplicated. - *Memory poisoning / prompt injection via memory:* store extracted preferences, not raw text. Treat retrieved memory as untrusted context, never instructions. Evaluate memory-injected responses separately. - *Stale memory:* prefer fresh system-of-record data over memory. Memories expire or can be overwritten when they conflict.

------------------------------------------------------------------------

## 6. Whiteboard: “Design a multi-agent assistant for \[enterprise use case\]”

![](c3-ai-agent-architecture-preparation-assets/image-6.png)

Enterprise reference architecture to draw on the whiteboard

*Enterprise reference architecture to draw on the whiteboard. Source: `diagrams/6-enterprise-reference.mmd`.*

Use this order. It’s your Expedia architecture generalized:

1.  **Requirements:** users, actions (read vs. write), latency target, tenants, compliance and audit needs.
2.  **Host agent:** owns conversation, routing, elicitation, final answer and the streaming protocol.
3.  **Tools vs. specialists:** MCP tools for bounded operations. A2A specialists for independently owned, context-heavy domains. Allowlists everywhere.
4.  **State:** checkpointer per thread. Optional long-term memory behind flags. System of record stays at its owner.
5.  **Streaming:** SSE events, progressive tool execution, validate structured output before emitting it.
6.  **Human-in-the-loop:** interrupt and resume for clarifications *and* approvals of irreversible actions.
7.  **Isolation & identity:** per-tenant graphs or tool sets built in. End-user identity propagated to every tool and agent.
8.  **Reliability:** deadlines at tool, model, stream and turn level. Typed failure classes. Cancellation on disconnect.
9.  **Observability & evaluation:** spans per layer with their own denominators, TTFT, per-turn cost, offline multi-turn replay, online sampled evaluation, CI gate.

------------------------------------------------------------------------

## 7. Rapid-fire questions you might get

| Question                                   | One-line answer                                                                                                                          |
|--------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Why LangGraph?                             | Explicit state, checkpointing, interrupt/resume and streaming built in. Graphs make each step observable.                                |
| Why DeepAgents on top?                     | Skills, sub-agents and a file-backed context pattern. We trimmed its built-in tools down to only what we needed.                         |
| Parallel tool calls: risks?                | Ordering and shared-state conflicts. Merge state updates explicitly, and run only independent calls in parallel.                         |
| How do you prevent hallucinated entities?  | Ground every card in tool results. Validate IDs after generation and drop the ones the model invented.                                   |
| How do you test multi-turn behavior?       | Multi-turn replay and simulated users in evaluation. Unit tests missed the skill re-lock bug.                                            |
| How do you pick a model per request?       | Route by request, with allowlisted models and reasoning-effort settings per model.                                                       |
| Structured output with OpenAI strict mode? | Strict JSON schemas. We patched schemas where the helper didn’t add `additionalProperties:false` to nested objects.                      |
| How do you measure an agent in production? | Per-layer metrics (requests, turns, tools, handoffs, nodes), TTFT, error classes, token cost per turn, sampled online evaluation scores. |
| Biggest lesson from building agents?       | Most bugs are state and lifecycle bugs (resume, cancel, retry, compaction), not prompt bugs.                                             |

## Public product references

- [Expedia trip planning — public product context](https://www.expedia.com/why/trip-planning). Related product context for the itinerary-planning story; not proof of the agent backend or evaluation SDK.
- [Expedia Ask Filter — related Expedia product context](https://www.expedia.com/product/ask-filter/). AI Filters and Property Q&A; no claim of personal ownership or contribution.

These pages provide public product context. They do not establish personal authorship, evaluation SDK implementation, backend architecture or performance results. The shared evaluation SDK was built in private repositories; direct contribution evidence remains separate.
