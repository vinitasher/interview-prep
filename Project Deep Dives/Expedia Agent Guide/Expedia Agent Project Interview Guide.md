# Expedia Agent Project Interview Guide

[All project deep dives](../Project%20Documents%20Index.md) · [Trip-Planning Agents project deep dive](../Expedia%20AI%20Trip-Planning%20Agents.md) · [Evaluation Platform project deep dive](../Expedia%20AI%20Evaluation%20Platform.md) · [Details to verify](#facts-to-complete-before-rehearsal)

### Contents

- [Expedia Agent Project Interview Guide](#expedia-agent-project-interview-guide)
  - [Recruiter screen draft options](#recruiter-screen-draft-options)
  - [Project in one minute](#project-in-one-minute)
  - [System overview](#system-overview)
  - [Question index](#question-index)
  - [Delivery stories](#delivery-stories)
  - [Leadership and delivery judgment](#leadership-and-delivery-judgment)
  - [Context and tool decisions](#context-and-tool-decisions)
  - [Reliability and security](#reliability-and-security)
  - [Compact technical reference](#compact-technical-reference)
  - [Facts to complete before rehearsal](#facts-to-complete-before-rehearsal)
  - [Evidence and sources](#evidence-and-sources)
  - [Public product references](#public-product-references)

Start with the recruiter questions and choose the answer emphasis that fits. Use the project deep dive and technical reference for follow-ups. Drafts with personal blanks need confirmation before rehearsal.

## Recruiter screen draft options

Choose the emphasis that sounds most like me, then rehearse it naturally. These are practice prompts, not a confirmed Scout interview script. The core project answers remain the source for deeper follow-ups.

Company assumption: Scout AI at scoutco.ai. Its [company page](https://scoutco.ai/company/) describes defense robotics and its Fury foundation model. The actual role and my reasons for pursuing it are still to confirm. Motivation options below are proposed directions, not established personal convictions.

### Tell me about yourself

Question Q52

**Standard answer** Most recently, I was a Principal Software Engineer at Expedia, where I led architecture and development across our agentic AI and engineering platforms.

My role spanned setting technical strategy, designing scalable distributed systems, staying hands-on in the code, and driving alignment across multiple engineering and product teams.

One of my major initiatives was building a suite of AI agents across Expedia, Hotels.com and Vrbo, covering trip planning, search and customer service. Together, those agents contributed over 50 million dollars in top-line impact and 15 million dollars in cost savings.

Beyond customer-facing products, a big part of my role was building reusable foundations. For example, I led the AI evaluation platform that's now used by more than 10 engineering teams to test and ship agents with confidence.

What I enjoy most is spotting problems that several teams are solving on their own, and turning them into platform capabilities that speed everyone up while making systems more reliable and consistent. That's exactly the kind of work I'm looking to do next.

### Why Scout AI

Question Q53

**Preferred combined answer** What interests me about Scout is the opportunity to work on AI systems that move from understanding a request to taking useful actions. At Expedia, I worked on agent workflows, tool selection, and evaluation, and redesigned evaluation infrastructure so other teams could own their pipelines. Scout brings together the areas I want to build on: hands-on agent engineering, reliability and evaluation, and technical decisions that help multiple teams deliver. I’d like to apply that experience while developing a deeper understanding of the constraints of physical systems.

The preferred answer combines my selected technical interests. The role remains unconfirmed, and no personal defense-mission motivation is assumed. The alternatives below remain rehearsal choices; use additional motivations only if accurate.

**Reliable agent execution** What interests me technically is the challenge of making agent decisions reliable when they lead to actions in the physical world. My experience is in orchestration, state, tool boundaries, and evaluation, and I’d like to understand how those responsibilities fit this role at Scout. My personal reason for pursuing the defense mission is \[honest reason, after deciding whether this mission is a fit\].

**Shared agent infrastructure** I’m interested in the infrastructure that lets teams build, evaluate, and operate agents consistently. At Expedia, I worked on both agent workflows and an evaluation SDK that let teams own their pipelines. If this role has a similar platform focus, that is a connection I’d like to explore; the mission and role fit I would emphasize are \[my actual reasons\].

**A deliberate domain transition** Scout would be a move into a different domain for me, so I’d want to be clear about both the attraction and the learning involved. The technical connection is reliable agent software, while the physical-system requirements would need domain expertise and different validation. I’m considering that move because \[specific true motivation\], and I’d like to understand the role’s boundaries and expectations.

### Why consider leaving Expedia

Question Q54

The actual reason is not supplied. Choose a structure that fits the truth; do not imply dissatisfaction, a planned departure, or a particular career goal unless accurate.

**Growth in scope** I’ve valued the chance to work on agent systems and evaluation at Expedia. I’m exploring a next step because \[actual reason\], and I’m looking for \[specific scope or responsibility\]. I’d like to understand whether this role offers that fit.

**Work I want to focus on** The part of my recent work I’d like to build on is \[agent reliability, shared infrastructure, developer productivity, or another true priority\]. My reason for considering a change is \[actual reason\]. I’m evaluating opportunities against that priority rather than assuming every agent role is the same.

**Direct and neutral** My reason for exploring is \[brief factual explanation\]. At Expedia, I can point to meaningful work in agent workflows and evaluation; for my next role, the factors I’m weighing are \[actual priorities\]. I’d be happy to discuss how those line up with this team.

### The most relevant system I built

Question Q55

Use the existing architecture and evaluation stories for detail: Q08 Q20 Q50 and Q03 Q35 Q47.

**Agent workflow** The closest example is Expedia’s travel-planning agent. I implemented a model-centered tool-selection workflow to handle evolving requests and cross-turn references that the earlier fixed workflow struggled with. I built the comparison pipeline on common simulated conversations and participated in the gradual rollout.

**Evaluation platform** I’d highlight the evaluation platform redesign. The earlier Kubernetes and Spark approach became awkward for setup and local execution as more squads worked in parallel, so I revisited the requirements and designed a Python-native pipeline and SDK. Teams could reuse datasets and own their evaluation pipelines in their agent repositories.

**Context and correctness** I’d use the travel agent’s context and personalization work. The challenge was keeping current intent, trip facts, conversation state, and historical preferences distinct as the traveler changed their mind. That provides a concrete discussion of state, freshness, and correctness, including the stale-hotel incident and the transition test added with its fix.

### What I personally owned

Question Q56

Use Q01 Q37 Q48 for the full ownership boundaries. Preserve the difference between implemented, designed, influenced, and participated in.

**Implementation ownership** I personally implemented the updated model-centered tool-selection workflow and built the evaluation comparison pipeline. I participated in the production rollout. I would separate those changes from the domain services and broader platform work owned by other teams.

**Platform design ownership** In evaluation-platform work, I chose the earlier Kubernetes and Spark approach and later revisited that decision. I designed the Python-native pipeline and SDK around easier integration and team-owned pipelines. For implementation or deployment details beyond that, I’d be precise about the parts I personally delivered.

**Cross team decision making** One contribution was helping the data and ML teams align on personalization behavior. I brought the conversation back to the traveler journey and the freshness requirement, and we agreed on loading at conversation start with periodic refresh. I’d distinguish that influence from the exact implementation work, which I still need to pin down for this story.

### How I make agents reliable

Question Q57

Existing depth: Q07, Q03 Q35 Q47, Q10, and Q32. Do not turn suggested controls into deployed guarantees.

**Evaluation before rollout** I combine representative conversations with checks on task completion and actual behavior, rather than judging the fluency of a few responses. For the workflow change, I built a pipeline comparing the same simulated cases against the earlier approach and participated in gradual production rollout. I’d explain the failure slices and evidence behind a release decision before claiming an improvement.

**State transitions and regression cases** A concrete failure was recommendations using an earlier hotel after the traveler changed the selection. The confirmed cause was stale context; the response updated context handling and added a transition regression test. My investigation included traces and dependency behavior, and I’d be clear about which fix and rollout steps I personally owned.

**Execution boundaries** I look at state authority, tool contracts, bounded execution, and the difference between provisional output and confirmed completion. I distinguish a prompt instruction from a control enforced in code, then use evaluation and traces to test what actually happens. The existing guide separates implemented mechanisms from stronger controls I would propose.

### Ambiguity and changing requirements

Question Q58

Existing depth: Q02 Q06 Q38 and Q42. These are two distinct stories, not separate claims about one event.

**A shared user scenario** In the personalization discussion, teams differed on whether to retrieve preferences every turn or reuse context. I used a traveler changing from museums to outdoor activities to separate the immediate intent requirement from stored-preference freshness. We agreed on conversation-start loading with periodic refresh, which let us ship without per-turn retrieval.

**Revisiting requirements as adoption grows** My initial evaluation-platform choice worked for one agent with close collaboration. As more squads worked in parallel, setup and local execution became more important than I had appreciated. I revisited the requirements and designed a Python-native SDK approach that let teams own their pipelines instead of making the platform team build each one.

**A repeatable approach** I first make the user outcome and acceptance criteria concrete, then separate a requirement from someone’s preferred implementation. I use representative scenarios to expose tradeoffs and keep the next step small enough to revisit. The personalization decision and evaluation SDK redesign are examples I can use to explain that approach.

### How my experience transfers to robotics

Question Q59

The transfer is software experience. Direct robotics, control, perception, embedded, or hardware experience is not established here; add it only if independently confirmed.

**Orchestration and state** The clearest transfer is orchestration: explicit state, clear tool contracts, and handling failures and changing inputs. I’ve worked on those problems in conversational agents. Physical actions bring different consequences, so I’d work with robotics specialists on the operational and safety requirements rather than assume the same validation is sufficient.

**Evaluation and feedback** I can bring experience comparing agent versions on common cases, inspecting failures, and connecting results to rollout decisions. For robotics, that would need domain-specific scenarios, simulation or hardware evidence as appropriate, and operational validation. My contribution would be the software evaluation discipline while learning the team’s physical-system requirements.

**Team interfaces and learning** My strongest contribution would be at the software boundaries: how an agent receives trusted context, chooses permitted tools, reports outcomes, and exposes enough evidence to debug a failure. I’d first clarify where this role interfaces with perception, control, hardware, and operations. I’d describe any direct experience in those areas separately rather than imply that travel-agent work covers them.

### Location availability compensation and authorization

Question Q60

Fill in verified personal facts before using any option. No location flexibility, start date, compensation target, authorization, sponsorship, or clearance status is assumed.

**Direct facts** I’m based in \[city and state\], and my work-arrangement preference is \[onsite, hybrid, or remote; actual constraints\]. My earliest realistic start is \[date or notice period\]. My compensation expectation is \[range and base-versus-total basis\]. My work authorization is \[status\], and I \[do or do not\] need sponsorship \[now or later\].

**Constraints first** My location and work-arrangement constraints are \[facts\], and I could start \[timing\]. For compensation, my target is \[range and basis\], with \[actual flexibility, if any\]. My authorization and sponsorship situation is \[precise facts\]. I’d like to compare those with the role’s requirements.

**Clarify the role before completing the discussion** My confirmed logistics are \[location\], \[work-arrangement constraints\], \[start timing\], and \[authorization and sponsorship facts\]. Before giving a compensation expectation, I’d like to understand the level, location requirements, and package structure. My answer after that discussion would be \[honest expectation or decision\].

### Personal inputs to finish these drafts

Confirm the exact Scout role and which responsibilities attract me; my genuine reason for exploring and comfort with the defense mission; and the logistics above. Choose one emphasis per question after filling those gaps. Keep unverified metrics and responsibilities out of the spoken answer.

## Project in one minute

I worked on the core architecture of a travel-planning agent, with depth in itinerary planning and memory and personalization. I personally implemented a model-centered tool-selection workflow, built the evaluation pipeline to compare it with the earlier workflow on common simulated conversations, and participated in the production rollout.

The agent loads trip and conversation context, interprets the traveler’s request, chooses tools or a specialized workflow, and returns a structured recommendation. My evaluation-platform work also included an earlier Kubernetes and Spark design and a later Python-native pipeline and SDK. Those are separate delivery stories.

## System overview

![](expedia-agent-project-interview-guide-assets/image-1.png)

Architecture context and evaluation on one page

The overview is conceptual. Some paths bypass the main model loop; streaming can begin before final validation. The technical reference records what the implementation snapshot actually establishes.

## Question index

The original question numbers are retained below. Overlapping questions now share one answer, so the same story does not need to be read several times.

- Q52 — Tell me about yourself
- Q52–Q60 — Recruiter screen draft options
- Q01 Q37 Q48 — Project delivery and personal ownership
- Q08 Q20 Q50 — Why an agent and the architecture I changed
- Q02 Q06 Q38 — Personalization decision and influence
- Q07 — Production incident and prevention
- Q03 Q35 Q47 — Evaluation and release evidence
- Q42 — A technical decision I got wrong
- Q43 Q45 — Shared platform and adoption
- Q39 — Feature delivery versus platform migration
- Q04 Q51 — Prioritizing ambiguous work and reliability
- Q40 Q41 — A late project and an inflexible deadline
- Q44 — Mentoring without taking over
- Q46 — Rolling out a migration
- Q49 — Communicating uncertainty
- Q15 Q29 — Inputs and conflicting hotel context
- Q09 Q11 — Empty results and bounded adjustment
- Q10 — Code guarantees versus prompt guidance
- Q16 Q17 — Tool wrappers and contract drift
- Q18 Q19 — The first integration improvement
- Q21 Q22 — Specialization and search ownership
- Q05 Q33 Q34 — Scaling, parallelism, and latency
- Q12 Q24 Q25 — Timeouts, retries, and partial results
- Q23 — A save with an unknown outcome
- Q32 — Streaming followed by failed validation
- Q31 — State durability and restarts
- Q13 Q14 Q26 — Prompt injection and first-party trust
- Q27 Q30 — Authorization, isolation, and concurrent turns
- Q28 — Privacy and data lifecycle
- Q36 — Evaluating the model judge

Historical stories below reflect my confirmed recollection. Answers using “I would” describe an approach. The technical reference separates observed mechanisms from proposed controls. Missing personal details and measurements are collected once at the end.

## Delivery stories

### Project delivery and personal ownership

Questions Q01 Q37 Q48

My strongest concrete examples are the model-centered tool-selection workflow and the evaluation infrastructure. I implemented the updated workflow, built the comparison pipeline, and participated in rollout. In evaluation-platform work, I chose the earlier Kubernetes and Spark approach and later designed a Python-native pipeline and SDK. My broader scope includes architecture, itinerary planning, and memory and personalization. I would explain my actual change and its integration boundary before describing the rest of the platform.

For a delivery follow-up, connect the artifact, its adopter, the evidence of behavior, and the recovery plan. A specific rollback mechanism still needs to match the chosen release; I should not invent one.

**Be ready for:** Which code or contract was mine? Who owned the dependencies? What did I design, implement, influence, or help roll out?

### Why an agent and the architecture I changed

Questions Q08 Q20 Q50

I joined after the original deterministic design decision. The LLM extracted information from the traveler’s utterance, and fixed workflows handled the rest. That struggled with open-ended requests such as wanting a break from routine, and with references across turns to an earlier hotel or destination. I implemented a more model-centered workflow for tool selection and built a pipeline that compared both approaches on the same simulated conversations. I also participated in the gradual production rollout.

We observed qualitative improvement in conversation success and task completion and more positive traveler thumbs-up. I do not have exact figures to quote. I would still use a fixed workflow or a single model call for a predictable task; an adaptive loop needs to earn its extra latency, cost, and debugging complexity.

**Be ready for:** What useful decision did the model make? Why was a router insufficient? What regressed? Which controls were enforced in code?

### Personalization decision and influence

Questions Q02 Q06 Q38

The data and ML teams were weighing personalization retrieval on every turn against loading it at conversation start and reusing it. I brought the discussion back to a shared traveler journey and worked to understand each team’s concerns. A traveler might usually like museums but ask for outdoor activities today. That new request must guide the current turn; the freshness of stored preferences is a separate requirement.

We aligned on a freshness target and chose conversation-start loading with periodic refresh. That let us ship without retrieving personalization every turn. The key was separating the requirement from a particular implementation. Correctness, latency, retrieval volume, and complexity are useful comparison criteria, but I should not imply that a measured experiment was completed without the results.

**Be ready for:** What changed the discussion? Who owned the decision? What was the freshness target? What did I personally implement?

Keep current intent, saved trip facts, conversation state, and historical preferences distinct. This is a decision principle, not proof of a complete deployed conflict-resolution algorithm.

### Production incident and prevention

Question Q07

One production issue involved slow itinerary adjustments and hotel recommendations referencing an earlier selection. I investigated agent traces, dependency latency, and API failures. The confirmed correctness cause was stale context: the agent reused the old hotel after the traveler changed the selection. The fix updated context handling to the latest confirmed selection, with a regression test covering that transition.

The response included expanded evaluation coverage, failure conversations added to labeled data, preproduction validation, and a gradual production rollout with recovery observation. Before using this as a finished personal story, I need to identify which of those steps I owned. The latency cause and measured impact are not established. Rollback or bypassing optional personalization are possible containment choices, not confirmed actions from this incident.

**Be ready for:** Which trace exposed the old selection? What did I change? What failed before the fix? What evidence allowed rollout to continue?

### Evaluation and release evidence

Questions Q03 Q35 Q47

I built the pipeline to benchmark the updated agent against the earlier workflow on the same simulated conversations, using conversation success and task completion. My shared evaluation work also included typed release policies: minimum quality floors, allowed relative drops, report-only metrics, validation, and fail-closed behavior. That makes results useful for a release decision instead of leaving them as a dashboard score.

For a candidate change, I would inspect important failure slices as well as averages, combine deterministic checks with semantic evaluation, and preserve the dataset, agent, model, prompt, judge, and run versions. Offline improvement and production feedback answer different questions. More positive thumbs-up is a supporting signal, not proof that my change caused a business gain. The reusable gating contract does not prove every release used it.

**Be ready for:** How was success defined? What would block release? How did I catch regressions hidden by a good average?

### A technical decision I got wrong

Question Q42

I chose Kubernetes jobs with Apache Spark for our evaluation platform because it was an established data-processing pattern at Expedia. It worked initially for one agent with close collaboration. As more squads worked in parallel over the following quarters, I realized I had underestimated setup friction, local execution, and developer experience.

I revisited the requirements and designed a Python-native evaluation pipeline and SDK that teams could integrate into their agent repositories. They could reuse datasets for manual testing and evaluation and build their own pipelines, while our platform team provided the SDK and guidance. This helped us support evaluation across more teams, although I do not have verified adoption or productivity figures. My lesson was to validate familiar infrastructure against the developers’ workflow and revisit the choice as adoption grows.

**Be ready for:** What specific friction did engineers face? Why was the original choice reasonable? What did I change personally? What would I validate earlier?

### Shared platform and adoption

Questions Q43 Q45

The evaluation SDK is my example of a shared capability that still leaves teams room to work. The platform team provided reusable SDK capabilities and guidance; agent teams could reuse datasets and define evaluation pipelines in their own repositories. I would centralize a repeated need when the interface is stable and someone can own its operation, while keeping domain criteria close to the teams that understand them.

To judge usefulness, I would look at a first successful run, sustained use, release decisions informed by results, and support burden. Time to first run and active adopters are proposed measures, not numbers I have verified. Shared reporting, execution contracts, and common checks are possible platform boundaries; the exact delivered ownership needs confirmation.

**Be ready for:** When should a capability stay within one team? Who supports it? Does adoption represent repeat use or just trials?

### Feature delivery versus platform migration

Question Q39

We used an in-house execution platform for an earlier generation of agents and experimented with LangGraph for newer agents. We delayed a release by about two weeks to migrate part of the existing stack. The benefits I can discuss are observability, tracing, state management, and clearer workflow transitions.

This story still needs the concrete original limitation, the alternative to delaying the release, my role, and the stakeholder agreement. Without those, the framework change alone does not explain why the delay was worth it. Keep this separate from both the evaluation SDK redesign and the model-centered workflow change.

**Be ready for:** Why not ship first? What did we migrate or defer? Who accepted the tradeoff? What benefit did we actually observe?

## Leadership and delivery judgment

These are approaches unless I attach an actual past event. For a “tell me about a time” question, choose a real situation and end with the result and lesson.

### Prioritizing ambiguous work and reliability

Questions Q04 Q51

I would define the smallest complete traveler outcome and its acceptance criteria, then prioritize the gaps that prevent it. For an itinerary edit, success means finding a suitable replacement, preserving unaffected items, and being clear about unmet requirements. I would compare a new feature with demonstrated reliability or workflow costs, choose a bounded improvement, and make the displaced work explicit.

The wrong-hotel incident provides a concrete correctness failure; SDK setup friction provides a developer-workflow problem. They illustrate different priorities. A broader platform investment still needs evidence that its benefit justifies delaying delivery.

**Be ready for:** What would I stop? When is a workaround enough? What evidence would change the priority?

### A late project and an inflexible deadline

Questions Q40 Q41

I would first align stakeholders on the user outcome, then validate remaining work, dependencies, and blockers with the engineers. I would identify the critical path, assign owners, and propose a meaningful smaller release with a credible plan and checkpoints.

If leadership holds both scope and deadline, I would show concrete options with confidence, support needed, cost, and risk. Targeted expertise helps only if it shortens the critical path after onboarding and coordination. If the commitment is infeasible, I would say so early and identify the constraint that must change.

**Be ready for:** Is this scope, execution, or dependency risk? What can run in parallel? How would I rebuild trust after a missed estimate?

### Mentoring without taking over

Question Q44

I would agree on the outcome the engineer owns, understand the blocker, and help them reason through the problem. I would review decisions and set checkpoints appropriate to the risk, while leaving implementation and stakeholder communication with them. I would intervene directly when the risk requires it, then return ownership rather than becoming the permanent solution.

This needs an actual story: the task, one coaching intervention, a decision the engineer retained, and what they could do independently afterward. No mentoring event or outcome has been supplied yet.

**Be ready for:** When did I step back? What difficult feedback did I give? How did I know the coaching helped?

### Rolling out a migration

Question Q46

I would agree on compatibility and acceptance criteria, begin with a representative adopter, and expand only when the evidence supports it. Ownership, support, and recovery must be clear, especially if state or data changes make reversal harder. For the model-centered agent workflow, I can point to the common-dataset comparison and my participation in a gradual production rollout. The evaluation SDK migration still needs its actual sequence and recovery plan.

**Be ready for:** What permits the next rollout step? What triggers a pause? Who helps adopters? What can actually be reverted?

### Communicating uncertainty

Question Q49

I would lead with user impact and the decision needed, then separate confirmed facts from hypotheses. During an incident, I would communicate the affected behavior, current mitigation, owner, next checkpoint, and recovery evidence. For a delay, I would show remaining work, dependencies, options, and my recommendation. I would correct estimates when evidence changes and make uncertainty visible early.

**Be ready for:** What would I say before knowing the cause? What does an executive need versus an on-call engineer? How would I correct an earlier update?

## Context and tool decisions

### Inputs and conflicting hotel context

Questions Q15 Q29

For “find family-friendly activities near our Seattle hotel,” the message supplies intent; known trip data should supply hotel identifiers and dates. I would clarify a missing hotel when proximity matters, or explicitly offer destination-level suggestions. I would not invent identifiers or reconstruct authoritative facts from memory.

If the traveler changes hotels, the latest confirmed selection must guide recommendations. A proposed planning location is different from a completed booking change. Historical preferences should not override the current request, and refreshing preferences does not itself reconcile trip facts. Test changed hotels, conflicting sources, missing context, and requests that describe plans rather than completed transactions.

### Empty results and bounded adjustment

Questions Q09 Q11

An empty search is evidence about one query, not permission to relax the traveler’s requirements. Another search is useful only if a different admissible query adds coverage. I would preserve dates, indoor requirements, budget, and agreed distance, then clarify or explain the gap when no useful next action remains.

The current inner adjustment planner selects one tool batch and then plans with tools unbound. Additional search rounds, equivalent-query suppression, and shared call/time/token budgets are proposed extensions. For an indoor option near the hotel under \$50, the current wrapper has no price-cap field and local prompts exclude live pricing. Missing price evidence must remain explicit.

### Code guarantees versus prompt guidance

Question Q10

I distinguish what the model is asked to do from what execution code can prevent. Typed output validation, timeouts, and a graph recursion backstop are observed mechanisms. Prompt limits on calls, duplicate searching, and field descriptions do not establish equivalent hard guarantees. A graph step limit is not a tool-call quota.

I would put important permissions, semantic checks, and resource limits at execution boundaries and verify actual behavior with malformed or adversarial proposals. The cost of additional validation should match the failure it prevents.

### Tool wrappers and contract drift

Questions Q16 Q17

A task-focused wrapper reduces unnecessary model choices but adds a contract we must maintain. Local defaults, omitted fields, and result handling can drift from the owner’s service even while mocked tests pass. Activity Expert separately uses a raw owner-provided MCP schema; neither path is universally better.

I would compare the authoritative schema and run focused service contract checks for required fields, omitted versus null values, defaults, response shapes, and errors. A new required upstream field should fail that check before it reaches travelers. A complete live compatibility suite is proposed, not established by the inspected mocks.

### The first integration improvement

Questions Q18 Q19

I would start with contract compatibility because a service change can break otherwise valid agent behavior while local tests stay green. Then I would inject trusted trip context in code, validate semantics, preserve typed outcomes, and compare wrapper and raw-schema paths on the same tasks.

For each change, demonstrate the failure, show the check catching it, and verify successful representative requests afterward. Track argument correctness, completion, latency, and cost. These are prioritized rebuild proposals; they are not claims that all controls have already shipped.

### Specialization and search ownership

Questions Q21 Q22

I would split Activity Expert only when distinct tools, context, ownership, or evaluation justify the extra handoff cost. The contract needs clear inputs, outputs, and responsibility for search. Compare quality and maintainability against context transfer, latency, and integration failures.

The itinerary workflow should own its discovery rather than having both it and the outer agent repeat the search. The current tool description requests that behavior; hard ownership, delegation-depth controls, and shared budgets are proposals. A specialist path does not prove an A2A protocol handoff is needed.

## Reliability and security

### Scaling parallel work and diagnosing latency

Questions Q05 Q33 Q34

I would measure the critical path and reduce unnecessary work before adding capacity. Initial planning and repeated edits need separate comparisons: a small edit should not automatically rebuild the whole trip. Traces should distinguish model time, tool time, retries, queueing, and extra turns, with quality and cost per successful task alongside latency.

Trip context, LTM, and PVS initialize in parallel; tools can start once streamed arguments are complete. Work that depends on a hotel location must wait for that location. Shared admission control, service-wide concurrency budgets, and measured reuse benefits are proposals. A local request limit does not protect a shared dependency by itself. No ten-times-traffic result is claimed.

### Timeouts retries and partial results

Questions Q12 Q24 Q25

I would distinguish empty results from failed searches and retry only eligible failures within a shared deadline. Invalid input and denied access need correction or stopping, not repeated attempts. Nested retries can amplify load, so the retry owner and total budget must be clear.

If activity search times out but related-place discovery returns museums, those venues may still be useful. Their existence does not verify ticket availability or price. I would show supported partial evidence, state the missing verification, and stop actions that depend on it. Test each dependency failing alone and together, including cancellation and deadline exhaustion. See the reference for the current helper’s narrower behavior.

### A save with an unknown outcome

Question Q23

A timeout does not prove a save failed. I would use a stable operation identity with destination deduplication or reconciliation, then distinguish confirmed success, confirmed failure, and unknown outcome. Blind retries can duplicate a user-visible action. Test the window after commit but before confirmation, delayed responses, repeated requests, and concurrent duplicates.

This is a design extension: `save_items` exists but is not wired into the inspected main-agent path. A durable graph checkpoint cannot make a remote write atomic.

### Streaming followed by failed validation

Question Q32

Streaming improves responsiveness, but provisional output must not look like validated completion. If a displayed card later fails identifier validation, I would give the client a correction or invalidation event and one consistent terminal status. Preserve confirmed state and make the incomplete outcome clear.

Progressive events and final formatter validation exist. A complete client correction protocol remains proposed. Test late failures, cancellation, reconnects, and duplicate terminal events; measure first useful output separately from total completion.

### State durability and restarts

Question Q31

I would separate durable conversation checkpoints, long-term preferences, and process-local state. If persistence fails, choose an explicit failure or degraded mode rather than silently promise continuity. Test restarts, outages, partial writes, and restoration.

The inspected STM path uses AgentCore-backed persistence when enabled. MemorySaver is the fallback: process-global locally and per-request otherwise. PostgreSQL is not the verified provider for this path. Retrieval of preferences is also not proof that the application writes them.

### Prompt injection and first-party trust

Questions Q13 Q14 Q26

A retrieved description can inform a recommendation but cannot authorize changing the budget, exporting trip details, or saving an item. An internal service may correctly return externally authored text, so first-party transport does not make every field an instruction.

I would validate caller scope, trip ownership, operation, arguments, and allowed destinations independently of the model. Test actual calls and side effects, with benign cases to detect overblocking. The inspected allowlists, sanitization, endpoints, and identity forwarding are useful controls; complete object authorization and egress enforcement were not established. The injected-save scenario is an extension because the main agent does not wire `save_items`.

### Authorization isolation and concurrent turns

Questions Q27 Q30

A valid trip ID is a reference, not permission. I would derive identity from validated server context and enforce object access at the service owning the data. Conversation isolation and concurrent updates are separate concerns: thread IDs and namespaces do not alone prove either one.

For two tabs editing the same afternoon, I would define serialization or version checks and a policy for stale completions. Serialization is simpler but can add latency; optimistic updates need conflict recovery. Test cross-user and cross-trip access, concurrent turns, retries, and out-of-order responses. These end-to-end guarantees remain unverified in the source review.

### Privacy and data lifecycle

Question Q28

I would map what enters prompts, traces, checkpoints, and long-term memory, then retain only what each purpose needs. A broad preference may help future trips; a booking identifier should not become permanent personalization merely because it appeared in a conversation. Access, redaction, expiry, and deletion must cover derived copies and downstream systems.

The inspected paths establish several storage and telemetry surfaces, not a complete retention or deletion policy. Less data can reduce debugging detail, so the tradeoff should be explicit and tested.

### Evaluating the model judge

Question Q36

I would calibrate the judge against human-reviewed cases and keep deterministic checks for verifiable facts. Compare a fluent itinerary with the wrong destination against a terse correct one; the judge should recognize the factual failure. Separate correctness, grounding, and style, inspect disagreements, and version the rubric, prompt, and model.

Model judges help assess semantic quality but add variability and cost. Agreement rates, bias reduction, and calibration results require actual reports; a judge score is not ground truth.

## Compact technical reference

Use these details only when the interviewer asks for implementation depth. This is the October 27 2026 source-review snapshot, not verification of current deployment. Proposed improvements above do not become delivered guarantees because the code has related mechanisms.

### Runtime and state

FastAPI v2 chat streaming is the primary path. Initialization wires `fetch_itinerary`, `ltm_retrieval`, and `pvs_pre_conversation` in parallel into `route_after_init`. Welcome, resume, first-turn, and error routes may bypass the main model loop. Main output goes through formatter dispatch; progressive events may appear earlier.

`memory/providers.py` supplies AgentCore STM and optional LTM when configured. Conditional LTM retrieval requests `USER_PREFERENCE`; `ltm_injected` records injection. PVS resolves conversation context and uses an empty sentinel on failure. PVS retrieval does not establish LTM writes. An LTM wait timeout can leave its synchronous retrieval thread running, so faster responses do not alone prove resource recovery.

Trips is authoritative for saved and booked data. LTM and PVS provide preference context. Exact precedence, refresh, retention, deletion, and concurrency policies need their own evidence. The confirmed conversation-start and periodic-refresh decision is a behavioral account; the source snapshot does not establish its numeric freshness interval or complete deployment behavior.

### Planning and execution boundaries

The inner adjustment planner first has tools bound and selects a batch. It accumulates results, then plans with tools unbound and produces adjustment JSON for validation and execution. The outer agent has a different loop boundary. Compact prior-search coverage drops successful-empty entries, so it is not a complete negative-query cache.

The retry helper makes three total attempts by default, catches raised `Exception`, and waits 0.5 then 1 second. A returned non-throwing tool error exits immediately. Middleware and planning execution impose enclosing waits; inspected activity and related-place waits are five seconds, with a five-second default. An outer timeout may interrupt before all attempts. The graph recursion backstop of 15 counts graph steps, not 15 calls.

The unified itinerary interface covers build, adjustment, and display. Prompt requests against duplicate search are guidance. Shared call/time/token budgets, typed constraints, equivalent-query suppression, no-progress stopping, classified retryability, jitter, and admission control are proposed controls. Empty success is not a transport failure.

### Search contract

| Input                    | Observed behavior                                                                                                     |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------|
| interests and location   | Required list of strings and required location string. Use current intent and a disambiguated destination.            |
| egPlaceId and propertyId | Optional identifiers; omit when absent and reuse trusted trip data when known.                                        |
| startDate and endDate    | Optional; descriptions specify YYYY-MM-DD but do not enforce date ordering.                                           |
| activityLimit            | Defaults to 10 and is forwarded. Descriptions suggest 5 for multiple calls; no positive upper bound is enforced here. |

The simplified wrapper returns `result.content` when available, otherwise a string representation. Its explicit default can diverge from server defaults; omitted and explicit null values can differ. Activity Expert separately binds raw MCP schemas. Check structured-result handling at both client and server before alleging a protocol violation. MCP `outputSchema` is optional and has conformance duties when declared; business rules still require application validation.

### Output security and operations

`streaming_executor` begins complete tool calls progressively and later collects results. The formatter checks `MainAgentOutput`, resolves identifiers, removes fabricated and duplicate recommendations, and emits final snapshots. That is not proof of general factual verification, contradiction resolution, cancellation, or client invalidation.

Observed security mechanisms include configured MCP endpoints, exposed-tool allowlists, framework identity forwarding, and identifier/radius sanitization. `ToolCallArgSanitizer` is not a general injection detector. Receiving-service object checks, complete egress policy, and safe rendering remain unverified. A permitted search argument can carry inappropriate data; do not assume arbitrary outbound HTTP is available. `save_items` is present but unwired in the main path.

LangSmith traces and Datadog instrumentation support diagnosis. Compare equivalent workloads before assigning a bottleneck or claiming speedups. Include active work and lingering timed-out calls alongside response latency.

### Evaluation contract

The contribution evidence supports typed policies for absolute floors, allowed relative drops, report-only metrics, validation, and fail-closed behavior. Link results to task, dataset, agent, model, prompt, judge, and run versions. Complement deterministic checks with calibrated semantic evaluation. These capabilities support a release process; they do not establish universal gating, avoided incident counts, or measured business impact.

## Facts to complete before rehearsal

- **Personalization:** freshness interval, decision owner, my implementation boundary, and any completed comparison results.
- **Incident:** investigation, fix, test, and rollout steps I personally owned; actual traveler impact and recovery evidence; latency cause if known.
- **LangGraph migration:** the concrete original limitation, alternatives, scope, stakeholder agreement, my contribution, and observed benefit behind the roughly two-week delay.
- **Evaluation platform:** one concrete setup or local-execution failure, my implementation scope, migration sequence, support model, and adoption evidence.
- **Agent workflow:** scoring definitions, dataset and run conditions, comparative results, exact release scope, and actual recovery mechanism.
- **Mentoring:** a real person’s role, task, coaching intervention, independent decision, and outcome. No story is supplied yet.

The Kubernetes/Spark evaluation choice was mine to revisit; the original deterministic agent design predated my arrival. Add exact metrics only from verified reports.

## Evidence and sources

Behavioral recollections were confirmed October 28 2026; implementation evidence is the October 27 snapshot.

Implementation anchors in `itinerary-planner-ai-agent`: `AGENTS.md`; `genai_agent/main_agent/main_agent_setup.py`; `main_agent.py`; `streaming_executor.py`; `formatter_dispatch.py`; `main_agui_loop.py`; `tools/itinerary_tool.py`; `itinerary_adjustment_tool.py`; `planning_agent.py`; `tool_wrappers.py`; `memory/providers.py`; `ltm_node.py`; `pvs/pvs_pre_conversation_node.py`; `itinerary_agent/workflows/utils/calls_with_retries.py`; and `constants/shared_constants.py`.

Contribution evidence: `Expedia/resume-support/interview-agent-impact-metrics.md`. Prior editable diagrams remain in `Expedia_Agent_Project_Diagrams` and the [tldraw board](https://www.tldraw.com/f/s4WoLsyVuaRzg-8Eyq6XQ); the guide uses one consolidated overview page.

General guidance retained from the earlier guide, not evidence of Expedia delivery:

[Choosing simple agent architectures](https://www.anthropic.com/research/building-effective-agents); [Evaluating agent outcomes](https://www.anthropic.com/research/demystifying-evals-for-ai-agents); [Graph persistence concepts](https://docs.langchain.com/oss/python/langgraph/persistence); [Timeouts and bounded retries](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/); [MCP tools specification](https://modelcontextprotocol.io/specification/2025-11-25/server/tools); [Pydantic validation](https://docs.pydantic.dev/latest/concepts/validators/); [Prompt injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html).

## Public product references

- [Expedia trip planning — public product context](https://www.expedia.com/why/trip-planning). Related product context for the itinerary-planning story; not proof of the agent backend or evaluation SDK.
- [Expedia Ask Filter — related Expedia product context](https://www.expedia.com/product/ask-filter/). AI Filters and Property Q&A; no claim of personal ownership or contribution.

These pages provide public product context. They do not establish personal authorship, evaluation SDK implementation, backend architecture or performance results. The shared evaluation SDK was built in private repositories; direct contribution evidence remains separate.
