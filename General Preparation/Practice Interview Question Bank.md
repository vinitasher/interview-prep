# Practice Interview Question Bank

- [How to use this bank](#how-to-use-this-bank)
- [Recruiter screen and motivation](#recruiter-screen-and-motivation)
- [Behavioral questions](#behavioral-questions)
- [Expedia agent project deep dive](#expedia-agent-project-deep-dive)
- [Technical and system design](#technical-and-system-design)
- [Company-specific questions](#company-specific-questions)
- [Questions to ask interviewers](#questions-to-ask-interviewers)

Vinit Asher • Prepared October 28, 2026

## How to use this bank

This bank targets senior IC roles (Principal, Staff or Lead) in agentic AI, AI platform and backend infrastructure, which is the common thread across your Adyen, C3 AI, Coinbase, GEICO and Retell AI prep. Every answer outline below draws on one of eight core stories, so you rehearse eight stories well rather than eighty answers.

**Answer shape.** Lead with the one-sentence answer, give one concrete example, name the trade-off, then stop for follow-ups. Keep recruiter answers to 30 to 60 seconds and behavioral stories to about 2 minutes.

**Evidence rule.** Say “I” only for what you built and “we” for team outcomes. Your prep notes flag the resume figures (\$50M revenue, \$15M cost, 70% MTTR) as unsourced, so use them only if you can name the source, time window and your share. Lines marked **PERSONALIZE** need a real event or fact before you say them aloud.

### Your core story bank

| \#  | Story                       | One-line summary                                                                                                            | Best for                                                        |
|-----|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| S1  | Shared eval platform        | Chose a typed library over a central service, defined evaluator contracts, migrated the production itinerary agent yourself | Proudest project, influence, technical leadership, why hire you |
| S2  | Lost feedback writes        | Root-caused silently dropped feedback writes, redesigned with deterministic IDs and exact accounting, backfilled            | Incident, mistake, decision with incomplete data                |
| S3  | Gateway fairness pushback   | Argued for static sub-quotas and bounded concurrency instead of a durable priority scheduler                                | Disagreement, simplicity, saying no                             |
| S4  | Portfolio health audit      | Reconciled 7+ dashboards into one measurement taxonomy, surfaced a hidden 0% tool-selection collapse                        | Ambiguity, initiative, using data                               |
| S5  | Payload projection bug      | Your projection trimmed a flight payload but changed a field’s meaning; fixed it and added golden tests                     | Mistake, critical feedback                                      |
| S6  | Trip Expert online evals    | Three prototype PRs never merged because you built ahead of the adopter team’s priorities                                   | Failure, lessons learned                                        |
| S7  | Client concurrency gate     | Shipped a client-side rate-limit gate in days to unblock a launch review; deferred server-side admission                    | Tight deadline, cutting scope                                   |
| S8  | Memory and state separation | Split thread state, long-term preferences and authoritative trip data so stale context can’t override current intent        | Hardest technical decision, architecture deep dive              |

S7’s timing, plus any mentoring or disagree-and-commit example, are marked as assumed in your notes. Confirm those before using them in a loop that checks references, such as C3 AI.

## Recruiter screen and motivation

These come up in nearly every first call. Your goal is to establish relevance, personal ownership and fit in under a minute each.

1.  **Tell me about yourself.**
    - Read the standard intro in [Tell Me About Yourself](Tell%20Me%20About%20Yourself.md) (about 90 seconds).
    - Principal Software Engineer at Expedia: technical strategy, distributed systems, hands-on code, cross-team alignment.
    - Suite of AI agents across Expedia, Hotels.com and Vrbo: over \$50M top-line impact and \$15M in cost savings.
    - Led the AI evaluation platform now used by more than 10 engineering teams.
    - Close with the thread: “I spot problems several teams are solving on their own and turn them into platform capabilities that speed everyone up.”
2.  **Walk me through a recent project you’re proud of.** Use S1 in 60 seconds: problem (bespoke runners per team), your contribution (contracts, Python tooling, trace linkage), the trade-off (shared contract, not shared runtime), the outcome (production adopter, traceable results).
3.  **What did you personally own versus the team?** You built the shared evaluation plumbing, reusable evaluators and the itinerary-planner integration. Agent teams owned their agents, prompts and domain quality work.
4.  **Why are you leaving Expedia?** PERSONALIZE. Frame it as moving toward something: deeper ownership of a core platform, closer link between engineering and customer outcomes. Never criticize the current team.
5.  **Why this company?** Name one concrete product or customer problem from the job description, then one achievement of yours that maps to it. The generic version is a starting point only.
6.  **What are you looking for next?** Hands-on technical ownership, a problem worth building a strong foundation for, and close feedback from the people using it.
7.  **Management or IC?** Senior IC who shapes technical direction and stays close to the code. Ask how they separate technical leadership from people management.
8.  **Strongest technologies?** Python for AI infrastructure (typed libraries, eval runners, observability), Java and Spring from Oracle and Expedia backends, React for developer tooling. Say which is current depth and which is past depth.
9.  **What’s your AI and LLM experience?** Application engineering, not model training: LangGraph agents, tool calling, memory, deterministic and LLM-judge evaluators, trace-based diagnosis.
10. **Explain your work to a non-technical person.** “An AI travel assistant can sound confident and still do the wrong thing. I built the tools that check what it actually did, and let us replay the conversation when it goes wrong.”
11. **You don’t have experience in our domain (payments, insurance, voice).** Admit it’s new, name what transfers (safe retries, partial failure, observability, contracts), and say how you’d learn the domain’s failure modes first.
12. **Compensation expectations?** Ask for the budgeted range and how base, bonus and equity split before giving a number. PERSONALIZE your target and floor before the call.
13. **Logistics.** Prepare one-line answers for work authorization, notice period, location and onsite days, and on-call expectations.

## Behavioral questions

Use Situation, Task, Action, Result, Learning. Spend most of the time on Action, and end with one lesson you still apply.

### Leadership and influence

1.  **Tell me about a project you led end to end.** (S1)
    - S: Five agent teams had bespoke eval scripts with incompatible metric names and thresholds.
    - T: Shared infrastructure without forcing one runtime or adding a service to the request path.
    - A: Typed library over central service; evaluator protocol with an explicit could-not-score result; versioned run-output contract; pinned prompts and judges; you migrated the production itinerary agent yourself.
    - R: Org-wide versioned releases; one adopter ran 8 scheduled suites and 12 online evaluators.
    - L: Share contracts before you share services.
2.  **How do you influence teams you don’t manage?** (S1) Make the right path the cheapest path: a reference implementation, one real migration you did yourself, then scaffolding, a tutorial and contract-test fixtures.
3.  **What are you proudest of?** (S1) That teammates announced releases and ran an 11-lesson tutorial without you in the room. That’s when a project becomes an organizational capability.
4.  **Tell me about someone you grew or mentored.** PERSONALIZE. Your notes have no verified example. Name a real person, what they came to own, and how you helped.

### Conflict and disagreement

5.  **Tell me about a time you disagreed with a technical direction.** (S3)
    - The proposal: a durable shared priority-queue scheduler for LLM gateway capacity.
    - Your position: static sub-quotas, bounded client concurrency with backpressure, and batching for wait-tolerant judge calls.
    - Your extra finding: the design dropped the agent-under-test’s own calls, which can’t be deferred.
    - Outcome: the team avoided building an unnecessary distributed subsystem. Frame it as a decision, not a metric.
6.  **Tell me about a time you said no.** Publishing every evaluator’s scores onto production traces by default. You said no to the default and offered a per-run allowlist, so teams got the feature with deliberate permission.
7.  **Tell me about a difficult colleague.** PERSONALIZE. Show that you looked for their underlying concern before arguing the solution.
8.  **Disagree and commit.** PERSONALIZE the decision-maker. Shape: you argued to converge all agent runtimes at once; the team chose two because the third was mid-launch; you committed and made the eval and observability contracts work across both.
9.  **Pushing back on a stakeholder.** Presenting self-selected engagement as causal revenue lift. You explained why only randomized experiments support causal claims.

### Failure, mistakes and feedback

10. **Tell me about a mistake you made.** (S5) Your projection trimmed about two-thirds of a flight-offer payload, but changed one field’s meaning. A teammate caught it in review. You fixed it, added golden tests against full payloads, and now treat any reshaping that feeds a model as behavior that needs tests.
11. **Tell me about a time you failed.** (S6) Three Trip Expert online-eval PRs never merged because you built ahead of the team’s priorities and an unready CI dependency. Lesson: get the adopter to commit before building. You applied it to the itinerary planner, which reached production.
12. **Tell me about critical feedback you received.** PERSONALIZE. Candidate from your notes: design docs that buried the decision, fixed by opening every doc with decision, options and recommendation in three lines.
13. **Tell me about difficult feedback you gave.** Architecture review: 8 findings, 4 real defects. You walked through the four serious ones live with a failing scenario each, and marked the rest optional.

### Execution and judgment

14. **Walk me through a production incident.** (S2) Detect (reconciliation showed about half the writes missing), root-cause (unacknowledged async writes plus mismatched projects after a cutover), fix (acknowledged writes, deterministic IDs, intended/written/failed/skipped counts that must reconcile), recover (backfill), prevent (tests for each rejection path).
15. **Tight deadline.** (S7) A 10+ hour judging run blocked a launch review. You shipped a client-side concurrency gate with rate-limit pacing in days and wrote up server-side admission as a separate milestone.
16. **Cutting scope.** The release gate’s privileged PR workflow depended on security approval. You shipped the comparison contract alone and staged the rest with acceptance criteria, telling stakeholders early.
17. **Decision with incomplete information.** (S1) Library versus service when adoption was unknown. The library was the cheap, reversible bet, and you wrote down what would trigger a service: central scheduling or a shared result store.
18. **Handling ambiguity.** (S4) “Is the portfolio healthy?” You defined layer, scope, window, unit and denominator for every number, treated no-data as unknown rather than zero, and found a hidden eval collapse and an exhausted error budget.
19. **Using data to change a decision.** A cross-agent review turned “we duplicate work” into specifics (three image-ID schemes, two coordinate conventions, about 400 lines of compression code) and a four-wave migration plan.
20. **A time your thoroughness cost something.** PERSONALIZE. Your notes suggest about two weeks reconciling dashboards before sharing a first read; say what you’d now share earlier.

## Expedia agent project deep dive

Hiring managers will drill this project until they reach the edge of what you personally decided. Know the architecture in one breath: a FastAPI service runs a LangGraph workflow that loads trip context, long-term preferences and personalization in parallel, routes the request, then runs an LLM tool loop (activity search, related places, web search, itinerary tools) over MCP, and streams text plus recommendation cards over AG-UI. Trips stays authoritative for saved and booked data.

### Ownership and design

1.  **What did you build, and what did you contribute? (2 minutes)** Core architecture (deterministic outer workflow plus model-driven tool loop), itinerary planning and adjustment, long-term memory and personalization, and the evaluation integration. The central question was where the model gets flexibility and where code guarantees behavior.
2.  **Hardest technical decision?** (S8) What belongs in conversation state versus long-lived personalization. Example: a traveler who usually likes museums asks for outdoor activities on this trip; an old hotel must not set this trip’s location. Trade-off: reusing context saves fetches but risks staleness.
3.  **Why an agent instead of a deterministic workflow or one model call?** Requests vary in which tools they need and in what order, and some need clarification. Keep the outer path deterministic, and give the model a bounded tool loop only where judgment pays off.
4.  **Host versus specialist agents: where’s the line?** The host owns routing, elicitation, composition and streaming. Specialists own domain prompts, tools and memory. Use a remote agent for independently owned, context-heavy work and a local tool for bounded deterministic work.
5.  **What goes in an A2A handoff?** References, not payloads: task, correlation context, entity IDs, dates and one focused question. The specialist fetches fresh data, which cuts tokens, staleness and privacy exposure.
6.  **When would you split Activity Expert into its own agent?** When a separate team owns it, its context is large, or it needs its own release cadence. Otherwise the network, auth, timeout and retry costs aren’t worth it.

### Failure, safety and state

7.  **A search times out but related places returns museums without prices. What do you show?** Retry only the idempotent read within the request deadline, show what’s grounded, label what’s missing, and say the task is partially done rather than inventing prices.
8.  **A save succeeds downstream but the response times out. What happens on retry?** Idempotency key on the mutating tool, so the retry returns the stored result instead of saving twice.
9.  **A retrieved page tells the agent to ignore the traveler and save an attacker’s item.** Treat tool output as data. Enforce action boundaries in code (allowed tools, caller-scoped trip IDs, confirmation for writes), not in the prompt. Test with injected fixtures.
10. **Can a caller pass another traveler’s trip ID?** It must be rejected at the tool or service boundary using the authenticated identity, never trusted from model output.
11. **The traveler changed hotels but memory has the old one. Which wins?** The current message first, then authoritative trip data, then remembered preferences. Memory enriches; it never overrides facts.
12. **What survives a restart, and what if the checkpointer is down?** Thread checkpoints allow resume. Optional memory degrades to no context without failing the turn. Name the failure mode you’d monitor.
13. **You streamed half an itinerary and validation failed. What does the user see?** Stream only validated chunks or send a clear correction event. Never leave a half-valid plan looking final.
14. **How do typed failures help?** Timeout, unavailable, malformed envelope and domain failure stay distinct. The user gets a graceful message, and the dashboard tells “down” apart from “answered badly”.

### Scale and quality

15. **What breaks first at 10x traffic?** Model gateway quota and tool-call fan-out. Measure per node and per tool, add quotas and bounded concurrency, cache, route easy turns to cheaper models, and trim payloads.
16. **p95 latency doubles. How do traces separate model time, tool time, retries and queueing?** Correlation IDs across request, node, tool, handoff and model call, each layer with its own denominator. Your per-node data once showed one flow running 6 to 40 times slower than others.
17. **How did you prove a prompt or tool change didn’t regress?** A gate with absolute floors plus baseline comparison, with tool behavior and groundedness scored separately so fluent writing can’t mask wrong tool arguments.
18. **How do you catch a judge that rewards persuasive but wrong itineraries?** Calibrate against human labels (precision, recall, confusion matrix), pin judge versions, and keep deterministic checks for facts like destination and dates.
19. **What would you do differently?** Put the handoff envelope schema in a shared, versioned package from day one; you started with two copies in two repos.

## Technical and system design

Your differentiator in these rounds is the same set of instincts every time: fail closed on incomplete data, idempotency keys, deterministic ownership on retries, separate state classes, and a denominator for every metric.

### Agentic AI

1.  **Intent accuracy, tool correctness and task success: how are they different?** Three layers, three evaluators. Intent is classification against labels; tool correctness is deterministic against fixtures; task success is a trajectory judgment. A correct tool call can still fail the task.
2.  **How do you evaluate multi-turn agents?** Simulated users plus replayed real conversations, scored per turn and per conversation (preference retention, elicitation quality).
3.  **How do you calibrate an LLM judge?** Human-labeled set, confusion matrix, precision, recall and F1. A judge gates releases only after calibration, and judge prompt and model are version-pinned to catch drift.
4.  **How do production traces become regression tests?** Sample traces, score with online evaluators, route failures and human overrides to a labeled queue, promote confirmed failures into versioned datasets with provenance.
5.  **How do you catch failures hidden by aggregate scores?** Per-slice reporting and completeness checks. Cite the 0% tool-selection suite you found masked inside a combined pass rate.
6.  **Simulation, offline eval or online experiments?** Offline with fixtures for PR gating, simulation for multi-turn edge cases, sampled online eval for drift, randomized experiments for business outcomes. Only experiments support causal claims.
7.  **Which agent actions need human approval?** Classify by reversibility and blast radius. Reads are autonomous, reversible writes are audited, and irreversible, financial or external actions need approval. Track override rate per action type to decide when to relax.
8.  **How do you make agent actions auditable and recoverable?** Typed envelopes with correlation IDs, exact provenance (agent, prompt, model, policy versions), idempotency keys on mutating tools, compensating actions, and durable checkpoints.
9.  **How do you design agent memory?** Three state classes: thread checkpoints to resume, optional personalization that can fail independently, and transactional data that stays in its system of record.
10. **Quality versus latency versus cost?** Measure at node and tool level, route easy turns to cheaper models, cache, trim payloads, stream partial results, and report cost per delivered outcome (about \$1 of model spend per delivered report on one agent, a team result).
11. **MCP: what does a governed tool gateway need?** Versioned tool contracts, ownership, provenance and per-consumer migration with shadow comparison. Shared access doesn’t guarantee shared semantics.

### Distributed systems and reliability

12. **Tell me about your distributed-systems experience.** Workflows spanning agent runtimes, model services, eval jobs and tracing. You built deterministic feedback identities for safe retries and exact accounting so partial writes can’t report success.
13. **What breaks first at 10x to 20x, and how do you fix overload?** Name the shared bottleneck (model quota, DB connections), then quotas, bounded concurrency, backpressure, load shedding and caching before building a scheduler.
14. **Give an example of a latency-sensitive system.** Streaming agent responses: per-node instrumentation, parallel init, and streaming partial results. For Retell, connect this to voice turn-taking.
15. **How do you run a production incident?** Detect, contain, root-cause, fix, recover, prevent, with S2 as the example.
16. **What is a database index?** Like a book index: faster lookups at the cost of storage and slower writes.

### System design prompts

Work in this order every time: requirements and invariants, entities and keys, APIs with idempotency, transactions and concurrency, failure handling, then scale.

17. **Seat or flight booking where two users race for one seat.** Conditional update with a version column, holds with a TTL and sweeper, an idempotency table keyed on (user, key), and release on payment failure.
18. **Payment processing API (Adyen, Coinbase).** Idempotent POST, a state machine (authorized, captured, refunded), a double-entry ledger, an outbox for events, and reconciliation against the processor.
19. **Crypto exchange or order placement through third-party matching (Coinbase).** Order state machine, idempotent client order IDs, async acknowledgments, and reconciliation when a provider’s response is lost.
20. **Crypto price dashboard (Coinbase).** Ingest from multiple feeds, aggregate in a stream, fan out over WebSockets, cache the latest snapshot, and handle stale feeds explicitly.
21. **Design a multi-agent platform for enterprise customers (C3 AI).** Host and specialist split, typed envelopes, tool registry with versioned contracts, approval gates, audit trail and evaluation gate.
22. **Library or bookshop with search and fines (C3 AI).** Primary store as source of truth, Elasticsearch fed by change data capture, conditional checkout, and a strategy interface for fine policy.
23. **Messaging app.** Conversation, member and message tables, index on (conversation, created_at), read receipts via last_read_msg_id, idempotent client message IDs.

### Coding

24. **Coinbase favorites.** Iterator family (zigzag, then range, cycle, iterator of iterators), time-based key-value store with TTL, transaction filter with cursor pagination, in-memory bank. Coinbase grades structure, tests and clarity over a terse optimal answer.
25. **C3 AI.** Java in a blank editor with your own tests: Two Sum with constant space, Remove K Digits (both maximize and minimize), and the seat-booking follow-ups.

## Company-specific questions

Each company adds a few questions the general bank doesn’t cover. Your full per-company guides in the Companies folder have the long answers; these are the ones to rehearse last.

### Adyen (payments)

1.  **Which Adyen Formula principle resonates with you?** “Building for all customers”: common eval contracts for many agent teams while leaving product behavior with the owners. Use an example, not a slogan.
2.  **You haven’t worked in payments. Why are you a fit?** Safe retries via deterministic IDs and exact accounting of partial writes transfer directly; say you’d learn settlement and ledger correctness rules first.
3.  **Tell me about stakeholder management.** Reported in Adyen screens. Use the revenue-causality pushback or the per-run allowlist (“said no” story).

### C3 AI (enterprise agentic AI)

4.  **Walk me through every role in order: why you joined, what you did, why you left.** C3 reportedly runs a chronological career review and calls references, so every detail must survive a call to your manager.
5.  **Which parts of the trip-planning agent did you personally write?** Three decisions: references not payloads in handoffs, typed failure classes, and per-layer telemetry with its own denominator. PERSONALIZE: confirm against your PRs.
6.  **Why leave with initiatives in flight?** The platform is shipped and documented; remaining rollout is owned by adopter teams. You want governed agentic AI to be the product, not a feature.
7.  **How would your manager, peers and partner teams each rate you?** Prepare one strength and one growth area per perspective, consistent with what they’d say.
8.  **Was the 0% tool-selection result real or a broken judge?** PERSONALIZE. Your notes assume an evaluator bug from a changed trace format; verify before saying it.

### Coinbase (crypto, high-bar coding)

9.  **Which Coinbase tenet fits you best?** Pick from the 2021 culture doc: clear communication, act like an owner, or repeatable innovation, with a story each (S4, S1, S1).
10. **Are you comfortable with mission first and not discussing politics at work?** Coinbase states this explicitly. Answer directly and honestly.
11. **AI-assisted round: find a bug, plan a feature, review a PR, debug a production issue.** Narrate how you verify AI output, and keep the same evidence discipline you use for evals.

### GEICO (Staff Software Engineer, Digital Experience)

12. **What makes your work Staff-level?** Scope of the decision, who depended on it, alternatives considered, and how adoption happened. Not lines of code.
13. **What’s your Azure and Kubernetes experience?** PERSONALIZE. Be explicit about gaps; general cloud familiarity isn’t the same as running Azure services.
14. **Why insurance?** New domain; you’re drawn to dependable customer experiences at a large established business. Ask which part of the modernization this team owns.
15. **How do you mentor?** PERSONALIZE. The posting stresses mentoring, and your notes have no verified example yet.

### Retell AI (voice agents, startup)

16. **Have you built real-time voice systems?** No; what transfers is multi-turn evaluation and tracing across components. Name what you’d learn: audio streaming, turn-taking, telephony.
17. **Why a startup?** Tighter link between your decisions and customer outcomes, end-to-end ownership, fast feedback.
18. **How would you evaluate a voice agent?** Add latency to first audio, interruption handling and turn-taking to your existing intent, tool and task-success layers.

## Questions to ask interviewers

Have two ready for every call. Pick by who you’re talking to.

| Interviewer    | Question                                                                                      | What you learn                                    |
|----------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Recruiter      | What is the most important problem you want this person to own in the first six months?       | Real scope versus the job description             |
| Recruiter      | What does a typical week look like, including onsite, on-call and weekend expectations?       | Hidden workload                                   |
| Recruiter      | How does the organization separate technical leadership from people management at this level? | Whether the IC track is real                      |
| Hiring manager | What would make you say this hire was a clear success after a year?                           | The actual bar                                    |
| Hiring manager | Where does the team draw the line between shared platform and product-team ownership?         | Whether you’ll fight for adoption                 |
| Engineer       | How do you decide an AI or agent change is safe to ship today?                                | Evaluation maturity, and a natural opening for S1 |
| Engineer       | What was the last production incident, and what changed afterward?                            | Engineering culture                               |
| C3 AI          | How are tool contracts versioned and governed across customer deployments?                    | Where your MCP gateway experience fits            |

### Before each loop

- Fill every PERSONALIZE line with a real person, event or fact
- Confirm or drop each resume figure you can’t source
- Rehearse the 60-second intro and S1 aloud, timed
- Pick two questions to ask from the table above
