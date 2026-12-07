# Zocdoc Hiring Manager Interview Preparation

Elizabeth Ford · Manager, Software Engineering  
Tuesday, November 3, 2026 · 1–1:45 p.m. Pacific · Hiring Manager Screen

Prepared November 2, 2026. Rehearse two projects deeply; use the design material for follow-ups.

Ready

[Interview brief](#brief)[Story map and evidence](#stories)[Questions to ask Elizabeth](#ask)[Final rehearsal checklist](#checklist)[Sources](#sources)

## Interview brief

**Confirmed by the recruiter:** a 45-minute conversation about experience, technical leadership, and impact. Prepare examples of end-to-end ownership, influence across teams and functions, measurable impact, and mentorship. Explain your specific role, tradeoffs, stakeholder alignment, and results. No homework or formal document is required.

**Role context:** The role owns backend scheduling services, APIs, and data models, with emphasis on reliability, scalability, complex rules, cross-team leadership, and mentorship. The posting lists C#/.NET, AWS (DynamoDB, Lambda, SQS/SNS, Kinesis), and React/TypeScript. Locations listed: New York and Silicon Valley; hybrid details need confirmation. This is preparation for a backend hiring-manager screen, with AI as supporting experience. [Official role posting](https://www.zocdoc.com/about/careers-list/?job_id=Staff-Software-Engineer%2C-Appointment-Management-8265706).

**Preparation emphasis:** lead with backend judgment and ownership. Connect Expedia stories to scheduling through correctness, state, failure handling, and adoption. Ask about the actual architecture before prescribing changes.

Highlighted words are the ones to work into your reply. Text in \[square brackets\] is a reminder to fill in, not something to say.

Suggested rehearsal pacing, not a confirmed interview agenda: 2 minutes for introduction and motivation, 15–20 minutes for the two projects, 10 minutes for leadership and technical follow-ups, and 5–8 minutes for your questions.

## Story map and evidence

| Story                         | What carries over                                            | Evidence and limits                                                                                                                         |
|-------------------------------|--------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Evaluation SDK redesign       | Own a decision, simplify infrastructure, design for adopters | Your initial Kubernetes/Spark choice; Python-native redesign; one other team’s independent onboarding. No verified productivity percentage. |
| Agent workflow and comparison | Hands-on delivery, consistent comparisons, rollout judgment  | Implementation and comparison pipeline; qualitative observations. Keep offline results separate from production impact.                     |
| Stale hotel context           | Trace a state-correctness failure; test transitions          | Your investigation; team correction and transition regression. Confirm personal fix and rollout ownership.                                  |
| Personalization disagreement  | Resolve cross-team ambiguity with a customer scenario        | Conversation-start load with periodic refresh. Exact interval and final decision owner remain unconfirmed.                                  |
| Mentorship                    | Transfer reasoning and ownership                             | Choose a verified person, intervention, and resulting independent responsibility.                                                           |

Experience drafts come from your Adyen notebook; they are not an independent audit. Appointment designs below are proposed answers, not descriptions of Zocdoc systems. Inherited fixed workflows predated your change. Do not claim exact metrics, healthcare expertise, or stack experience absent supporting evidence.

## Start here

### 01 · Tell me about yourself — 60 seconds

Most recently, I was a Principal Software Engineer at Expedia, where I led architecture and development across our agentic AI and engineering platforms. My role spanned setting technical strategy, designing scalable distributed systems, staying hands-on in the code, and driving alignment across multiple engineering and product teams. One of my major initiatives was building a suite of AI agents across Expedia, Hotels.com and Vrbo, covering trip planning, search and customer service. Together, those agents contributed over 50 million dollars in top-line impact and 15 million dollars in cost savings. Beyond customer-facing products, a big part of my role was building reusable foundations. For example, I led the AI evaluation platform that's now used by more than 10 engineering teams to test and ship agents with confidence. What I enjoy most is spotting problems that several teams are solving on their own, and turning them into platform capabilities that speed everyone up while making systems more reliable and consistent. I'd bring that to scheduling: reliable state, clear service contracts, and deliberate failure handling. I'd learn the appointment domain first rather than assume the agent architecture transfers.

#### 02 · Why Zocdoc and Appointment Management?

Suggested wording · personalizeWhat draws me is the direct line from backend correctness to a customer outcome. An appointment that looks available but can't be booked costs both the patient and the practice. I like problems where the data model, operational behavior and user experience have to agree. At Expedia I worked on intent that changes mid-conversation, on shared services, and on proving a change was safe before release. Scheduling is a different domain, but the discipline carries over. This role lets me own a foundational backend problem, stay hands-on, and influence across teams.

Suggested motivation; personalize it. Do not imply healthcare experience or personal Zocdoc usage.

##### 03 · Which two projects should I lead with?

Rehearsal planFirst: the evaluation-platform redesign from Kubernetes jobs and Spark to a Python-native SDK. It shows architectural ownership, a decision I revisited, developer experience, and self-service adoption. Second: the travel-agent workflow change and side-by-side comparison pipeline. It shows implementation depth, evidence-based release, rollout judgment, and correctness across evolving conversations. Keep the stale-hotel investigation and the personalization disagreement as shorter supporting stories. Keep the Configuration Service ready if Elizabeth wants a purely backend example. A real mentorship example is still needed.

## Project A · evaluation SDK

### 04 · Tell me about a technical decision you got wrong

Experience draft · carried overI chose Kubernetes jobs and Spark for our evaluation platform because it was the familiar processing pattern at Expedia. That was my call, and it was wrong for how the platform ended up being used. It worked for an early adopter, but I underestimated setup friction and local development once more squads worked in parallel. So I revisited the requirements and designed a Python-native pipeline and SDK that teams integrate into their own repositories. The platform provides common capabilities and guidance; teams own their evaluation composition. The lesson I carry: validate familiar infrastructure against the actual adopter experience, and treat an initial architecture as a decision to revisit as usage changes, not a permanent commitment.

Explain the problem, your decision, implementation, adoption evidence, and limitations. Do not substitute unsupported percentages for evidence.

**Be ready for:** Which developer-experience signals were available at the original decision, and which details in this hindsight account still need confirmation?

#### 05 · How do you build shared infrastructure without taking ownership away from teams

Experience draft · carried overMultiple agent teams needed similar evaluation infrastructure, but with different targets, datasets and definitions of quality. A mandatory central service would have become a bottleneck and forced everyone into one runtime. So I chose shared contracts over a shared service. I designed the Python-native SDK and implemented reusable evaluators and runners, typed configuration, comparison, and traceability. Teams kept their product-specific criteria and composed pipelines in their own repositories. The proof point: another team got its entire evaluation suite running from the documentation, without help from my team. I don't have numbers yet for adoption breadth, ongoing maintenance or engineering time saved, and those are what I'd measure next.

Explain the problem, your decision, implementation, adoption evidence, and limitations. Do not substitute unsupported percentages for evidence.

**Be ready for:** What evidence shows another team could run and maintain its suite without your team, and what ongoing ownership remains unproven?

##### 06 · What proves that teams adopted the evaluation SDK independently

Experience draft · carried overThe goal was for agent teams to own evaluation in their own repositories, without my team becoming the onboarding bottleneck. My strongest evidence is concrete: another team got its entire evaluation suite running from the SDK documentation, without help from my team. That proves self-service onboarding. It doesn't yet prove an adoption count, time saved or long-term independent maintenance, so I keep those claims separate.

Explain the problem, your decision, implementation, adoption evidence, and limitations. Do not substitute unsupported percentages for evidence.

**Be ready for:** What did that team configure, debug and subsequently change alone, and what evidence distinguishes initial setup from ongoing ownership?

###### 07 · What was the hardest SDK tradeoff and what would you change now

Experience draft · carried overMidway through SDK development, Expedia's ML platform switched its default GenAI observability platform from Langfuse to LangSmith. The SDK already treated observability as a data source and sink. That abstraction helped, but semantic differences still forced code changes and an SDK release. I also moved evaluator definitions toward OpenEvals-compatible signatures for compatibility. My takeaway: an interface alone doesn't give you platform neutrality. Next time I'd make the adapter contract and its conformance tests explicit before promising a configuration-only migration.

Explain the problem, your decision, implementation, adoption evidence, and limitations. Do not substitute unsupported percentages for evidence.

**Be ready for:** Beyond source and sink, what does the contract specify for evaluator results and could-not-score, trace and feedback ownership, IDs, retries, idempotency, label and dataset schema versions, and migration equivalence?

###### 08 · What dependency remains on the agent runtime

Experience draft · carried overThe SDK is still coupled to LangGraph. A runtime change can affect tool signatures and how modules are mocked or integrated. I'd separate runtime-neutral inputs and results from the hooks that execute tools and adapt runtime events, then test a second runtime against the contract before claiming portability. So I'd call this known, bounded coupling. An observability adapter doesn't make the SDK runtime-independent, and the migration effort still has to be demonstrated.

Explain the problem, your decision, implementation, adoption evidence, and limitations. Do not substitute unsupported percentages for evidence.

**Be ready for:** Show one runtime-neutral input and result and one LangGraph-specific tool or mocking hook. Which change would require an adapter versus a change to the core evaluation contract?

## Project B · agent reliability

### 09 · Walk me through a system you built and what you personally owned

Experience draft · carried overAt Expedia I worked on a travel-planning agent that had to handle open-ended requests and references across multiple turns. I owned improving how the agent chose its next action, and establishing evidence that the change helped. I implemented the model-driven tool-selection workflow, built the comparison pipeline that ran both versions on the same simulated conversations, and took part in the gradual production rollout. My broader scope included architecture, itinerary planning and personalization. Other teams owned the underlying domain services. We saw clear improvements in conversation success and task completion, and traveler feedback became more positive. I can go deepest on the implementation and the comparison method.

Connect the lesson to scheduling only after describing what actually happened at Expedia.

**Be ready for:** What were the dataset and evaluator versions, and which observed improvements can you support without attributing all production feedback to your change?

#### 10 · How did you know the agent improved and what would block release

Experience draft · carried overWhen I changed the agent's decision flow, the main risk was improving a few visible conversations while introducing regressions elsewhere. We needed a consistent comparison, not impressions of individual responses. I built a pipeline that ran both versions on the same simulated conversations and scored conversation success and task completion. In the shared platform I also implemented contracts for absolute quality thresholds, allowed regression, and report-only metrics. My release principle: a blocking metric needs valid, complete evidence, and a missing result is never a pass. I also inspect critical failure categories before trusting an overall average.

Connect the lesson to scheduling only after describing what actually happened at Expedia.

**Be ready for:** If judges disagree or cannot score a case, how does that affect the release denominator and the critical failure gate?

##### 11 · Describe a production failure you investigated

Experience draft · carried overRecommendations were using an earlier hotel after the traveler had changed their selection. Slow adjustments were reported too, but the correctness problem we confirmed was stale context. I investigated agent traces, dependency behavior and API failures to find where the old hotel was being reused. The team corrected context handling to use the latest confirmed selection and added a regression case for that transition. The outcome that matters: a real failure became an explicit transition test, validated through a gradual rollout. My part was the investigation; teammates owned the fix and rollout steps.

Connect the lesson to scheduling only after describing what actually happened at Expedia.

**Be ready for:** Which context assembly detail did you verify in traces, and which fix and rollout steps did you personally own?

###### 12 · Tell me about a disagreement and aligning teams without authority

Experience draft · carried overThe data and ML teams disagreed on whether to retrieve personalization every turn or load it at conversation start and reuse it. Neither team reported to me. I brought it back to a customer scenario: someone who usually likes museums but asks for outdoor activities today. That let me separate two requirements: respecting current intent and how fresh historical preferences need to be. I worked with both teams to agree on that distinction. We aligned on loading preferences at conversation start with periodic refresh, and shipped without per-turn retrieval. My lesson: a shared customer scenario resolves disagreement better than debating implementations.

Connect the lesson to scheduling only after describing what actually happened at Expedia.

**Be ready for:** What freshness target did the teams actually agree to, who accepted it, and how did current intent override stored preferences?

###### 13 · Explain the architecture without making AI the whole story

Experience + proposed applicationAt a high level, the application assembled conversational context, selected tools, called domain services, and used the results to respond. I focused on the tool-selection change and the comparison pipeline. Other teams owned the domain services. The separation that mattered was between application behavior, the domain systems that own business facts, and the evidence we used to assess a change. I'd keep those boundaries in appointment management: a search result or conversational response is a view of state, and the booking service must own whether an appointment is committed.

The final paragraph is a proposed Zocdoc application, not a description of its implementation.

## Staff leadership

### 14 · How do you show measurable technical and business impact?

Evidence-bounded draftI separate what was measured from what I can attribute to my work. For the SDK, my strongest evidence is another team running its suite from the documentation without my team's help. For the agent change, it's the same-scenario comparison, which I keep separate from production feedback. For any number I give, I can state the baseline, the comparison window and my contribution. If I can't support one, I say so. In appointment management I'd measure booking completion, correctness failures, availability freshness, latency and support burden together, because no single technical metric proves patient impact.

Before the screen, add any verified counts, dates, baseline, measurement method, and attribution. Do not claim “10+ applications” from an earlier assistant draft.

#### 15 · How do you mentor and grow engineers?

> **Hiring manager version:** widen the answer from one engineer to the whole organization: individual development, team enablement and organizational engineering excellence. Use the consolidated answer in [Mentorship and Team Performance](../../General%20Preparation/Mentorship%20and%20Team%20Performance.md#recommended-consolidated-answer), then tell this story as the individual-level example.

Approach · personal story neededMy approach is to transfer decision-making, not just tasks. I start with a bounded piece of ownership, explain the constraints and alternatives, pair on an early implementation, then move from author to reviewer. The signal of growth is whether the engineer can make and explain the next decision independently. \[Add your real example before you say this: who you supported, what they needed to learn, what you did, and what they later owned without you.\]

The Adyen draft contains a specific three-month evaluator-release mentoring story, but its details are not independently established here. Confirm them before using that story.

**Be ready for:** Who did you mentor, what changed in their ownership, and how do you know your support helped?

##### 16 · How do you align teams without authority?

Experience + proposed applicationI start with the shared customer outcome and make the competing constraints explicit. In the personalization discussion at Expedia, I used a traveler whose historical preferences differed from what they wanted that day. That separated current intent from the freshness of stored preferences. We aligned on loading at conversation start with periodic refresh instead of retrieving every turn. My contribution was getting the teams to agree on the requirement. At Zocdoc I'd use the same method when scheduling correctness, practice flexibility and booking conversion pull in different directions.

Do not invent who made the final decision, exact refresh intervals, or measured latency savings.

###### 17 · How do you balance delivery speed and engineering quality?

Proposed approachI separate the correctness properties we must protect from the improvements we can stage. On a booking path, that means handling authorization, conflicting writes and unknown outcomes before expanding the feature set. Then I look for a smaller release that preserves those properties. For example, a narrow appointment-change workflow with clear eligibility and a recoverable failure path beats a broad workflow with ambiguous state. I'd agree on rollout criteria, operational ownership and stop conditions with product and engineering before launch.

Use a verified delivery example if asked for a past event; this is an approach, not a historical deadline story.

###### 18 · How would you work with product and operations?

Proposed approachI'd start with where appointment failures actually show up: patient abandonment, practice corrections, support tickets or integration mismatches. Then I'd turn a few representative cases into explicit product and technical requirements. For a scheduling-rule change, I'd agree on the intended patient and practice behavior, the authoritative owner of each rule, rollout exposure and a measure of success. Operations helps us understand exceptions and recovery, and engineering makes the common path reliable and reduces recurring manual work.

###### 19 · How would you handle a production scheduling incident?

Proposed approachFirst, establish user impact and stop making it worse: isolate affected providers or integrations, pause unsafe mutations if needed, and give support and product a clear status. Preserve the evidence that distinguishes failed, committed and unknown requests. Then reconcile against the authoritative system, repair through an auditable process, and restore traffic gradually. Afterward I'd add a regression scenario for the actual state transition and close the monitoring or ownership gap. My stale-hotel investigation is a real example of following traces to a state-correctness problem, though not a healthcare incident.

## Appointment design · proposed

### 20 · How would you design appointment availability and booking?

Proposed approachI'd first clarify which system owns provider availability and appointment commitment, how external calendars participate, and what guarantees the patient should see. Then I'd separate the read path for finding candidate slots from the write path that validates and commits a booking. The read model can be optimized for search. The write path must recheck current rules, version and authorization at the system that can serialize the decision. A success response must mean the booking state is agreed. An uncertain external outcome needs a pending state and reconciliation, never a false confirmation. Then I'd publish committed changes reliably to downstream views and notifications. I'd start with one source and one booking flow, prove the failure behavior, and expand once the contracts hold.

All appointment architectures in this guide are proposals. Zocdoc’s internal design has not been inspected.

**Be ready for:** Who owns the slot when an external practice system can also book it?

#### 21 · What is the data model?

Proposed approachI'd model practice, provider, location, appointment type, scheduling rules, exceptions and appointment identity explicitly. An appointment records the patient reference, time interval, timezone context, status, source, external identifier and version. Availability is derived from rules, exceptions, existing reservations and possibly external data. A displayed slot carries enough identity and freshness to validate it later. I'd keep a transition history for reconciliation and support, with sensitive data access controlled separately. I'd design from access patterns and concurrency requirements before choosing keys or indexes. A practice may allow overlapping capacity, so a unique provider-plus-time key isn't automatically the right invariant.

**Be ready for:** How do appointment duration, shared rooms, buffers, and group capacity change the model?

##### 22 · How do you prevent double booking?

Proposed approachFirst I'd define the invariant: is capacity one per provider interval, or can a slot support several patients or resources? Within one authoritative store, I'd use a conditional write or transaction over the capacity record and appointment creation, so competing attempts can't both consume the same capacity. That only protects the state we control. If an external calendar can book independently, a local lock gives no global guarantee. We'd need an upstream reservation or atomic booking contract, or an explicit pending-and-reconcile workflow with a known conflict policy. I'd be clear about which guarantee we can actually deliver.

**Be ready for:** Two callers race, and the provider books locally at the same moment. What arbitrates all three?

###### 23 · What if the booking call times out after committing?

Proposed approachA timeout is an unknown outcome, not a failure. I'd persist a request identity and its state, bind the idempotency key to the authenticated scope and normalized request, and reject reuse with a different payload. Retries return or resolve the original operation. If the external service supports idempotency or lookup by our correlation ID, I'd use that. Otherwise I'd reconcile before retrying a possibly committed mutation, return a clear pending status, and keep notifications from asserting success early. A local idempotency record alone can't make an external operation exactly once.

**Be ready for:** What happens if your process crashes after the external commit but before recording the response?

###### 24 · How do cancellations and reschedules work?

Proposed approachI'd define allowed state transitions and distinguish a requested change from a confirmed change. A cancellation releases capacity according to the source-of-truth contract and emits a durable event. Repeated cancellations converge on the same outcome. For rescheduling, I'd prefer an atomic upstream move. Otherwise the product needs an explicit policy for securing the new slot, retaining or releasing the old one, expiry and compensation. I wouldn't cancel the original before knowing how a failed replacement is handled.

**Be ready for:** If the replacement is confirmed but releasing the original fails, what does the patient see?

###### 25 · How do you keep availability fresh?

Proposed approachI'd separate freshness for display from freshness for commitment. I'd ingest source updates with event identity and a source version, and update the read model so older events can't overwrite newer state. I'd track source lag and reconcile periodically, because event delivery can have gaps. At booking time I'd validate against the authoritative service, because a cached result doesn't reserve capacity. When a source is too stale, the product needs an agreed behavior: recheck, show limited availability, or suppress the slots. I'd measure stale-slot rejections separately from genuine contention.

###### 26 · How would you use DynamoDB, Lambda, SQS/SNS, or Kinesis?

Proposed approachI'd choose around access patterns and delivery semantics, not use every service available. DynamoDB conditional operations could protect a version or capacity invariant, and Lambda could run bounded handlers. A queue isolates retryable work like notifications, and a stream supports replayable change propagation. At each boundary I'd specify ordering scope, duplicate handling, retry policy, backpressure and recovery. If a database commit must produce an event, I'd use a reliable change-publication mechanism such as an outbox, not an unprotected write-then-publish. I'd validate exact service behavior and team conventions during implementation.

The job posting lists these technologies; this answer is a proposed use, not a claim about Zocdoc’s architecture or your production experience.

###### 27 · How do you handle duplicate and out-of-order events?

Proposed approachI'd use stable event identity for deduplication, entity versions or sequence numbers for ordering, and idempotent consumers. A late event must not overwrite a newer appointment state. For an event that can't be applied: retry transient errors, quarantine invalid payloads, alert on unresolved lag, and reconcile with the source of truth. A timestamp alone may not establish order across systems. Replay updates derived state without sending a second patient notification.

###### 28 · What are the tricky timezone and rule cases?

Proposed approachI'd store instants unambiguously and preserve the practice's timezone identifier and local scheduling intent. A recurring 9 a.m. schedule is a local-time rule, not twenty-four hours added to a UTC timestamp. I'd explicitly test daylight-saving gaps and overlaps, overnight intervals, buffers, variable lengths, provider exceptions and cross-location resources. I'd clarify boundary inclusivity and whether a rule change affects existing appointments or only future availability. The rule model should make these decisions visible, not bury them in client code.

###### 29 · How would you test and roll out a scheduling-rule change?

Proposed approachI'd build a scenario matrix: normal booking, conflicting requests, changed rules, stale reads, duplicates, timeout-after-commit, cancellation, rescheduling, timezone transitions and integration outages. Concurrency and fault-injection checks cover what a happy-path test can't prove. I'd compare old and new rule decisions on representative inputs before enabling writes, review disagreement categories with product and operations, then roll out to a bounded cohort. I'd monitor correctness and customer outcomes together. Rollback must account for appointments already created under the new rules, because switching code doesn't undo those records.

###### 30 · What would you measure?

Proposed approachThree groups. Customer outcomes: completed bookings, failure reasons, reschedule completion and avoidable support contacts. Correctness: conflicting commitments, duplicate mutations, incorrect rule decisions and unresolved pending operations. Operations: availability freshness, booking latency, source error rates, queue lag and reconciliation age. I'd define the denominator and segment by source, practice and flow, so averages can't hide a failing integration. Confirmed bookings don't prove visits occurred or outcomes improved. I'd set targets after reviewing baselines with the team.

## Role fit and gaps

### 31 · Your recent work is AI. Why a backend scheduling role?

Suggested positioningI've been a backend engineer for most of my career, from Java services at Oracle to the Configuration Service at Expedia. The AI work needed the same fundamentals: service boundaries, state management, failure analysis, evaluation contracts and cross-team adoption. I'm comfortable being evaluated on those. Scheduling has its own domain complexity. I'd learn the invariants and production failure modes from the team and apply my experience without treating appointment management as an agent problem.

#### 32 · How current are you with C#/.NET and AWS?

Honest gap answer · customizeI'll be direct: my production background is Java and Spring from ten years at Oracle, plus Python more recently, not C#/.NET. The concepts transfer: typed contracts, event-driven design, failure handling and integration boundaries. I've also worked with Kafka and Cassandra, so streams and partition-keyed data modeling aren't new, but I'd be precise about what's different in Kinesis and DynamoDB. My ramp-up: trace one real booking flow, run and debug the existing tests, pair on a bounded production change, and learn the team's .NET and AWS conventions through that work.

Fill in verified language history and AWS services personally used. The current source does not establish C#/.NET experience.

##### 33 · Where would AI be useful here?

Proposed approachI'd start with the scheduling problem, not the model. AI might help explain practice rules or assist engineers with a bounded workflow, but authoritative eligibility and booking decisions stay in validated services. For a patient-facing assistant, I'd separate explanation from authorization and commitment, limit tool permissions, and evaluate state transitions and failure cases. I'd first ask whether this team owns an AI use case at all. My AI background is useful, but it shouldn't displace the backend priorities of this role.

###### 34 · How do you use GenAI tools in your daily engineering workflow?

Personal example neededI use coding agents day to day to explore unfamiliar code, investigate failures and draft test cases. \[Confirm these match what you actually do, and name one real example.\] I treat the output as a draft I'm accountable for: I give it bounded context, run and review the result, and verify against tests before it goes anywhere. I keep sensitive data out unless the tool is approved for it, and the engineering decision stays with me.

Personal tool habits are not established in the Adyen guide.

###### 35 · How would you handle patient data?

Proposed approachI'd first learn the organization's data classification, access controls, retention rules and approved practices. Architecturally, I'd keep sensitive data out of event payloads and diagnostic output, restrict access by actor and resource, and make support actions auditable. For any AI workflow, I'd use only approved data paths and minimize what reaches prompts and traces. I'd work with security and privacy owners on the concrete requirements. I wouldn't claim healthcare compliance expertise.

###### 36 · What would your first 90 days look like?

Proposed approachFirst month: learn the domain, trace one booking end to end, study incident and support patterns, and ship a small change with the team. I'd identify source-of-truth and integration boundaries before proposing any redesign. Second month: pick one recurring correctness or delivery problem with product and engineering, establish a baseline, and agree on a bounded improvement. By day 90: ship it with operational ownership, and have helped another engineer own part of it. I'd adapt to the team's actual priorities rather than promise a migration before understanding the system.

###### 37 · Why are you leaving, and what are you looking for?

Partial draft · personal facts neededI'm looking for a hands-on Staff role where I can own a complex backend problem, influence technical direction across teams, and help other engineers take ownership. Appointment Management is a concrete place to do that. \[Add your truthful reason for leaving in one or two sentences, before the sentence above. It isn't in your materials, so I haven't written one.\]

Confirm departure reason, location preferences, availability, and any compensation discussion yourself.

## Reported online

Added November 3 from public candidate reports. They are few, anonymous and span several years and levels; none is for this exact role. Reports describe this stage as resume, past projects and behavioral. Later rounds are mostly live coding at easy to medium level, such as finding duplicates in an array or matrix; one report mentions a systems design round and another a take-home before a roughly 3-hour loop. Ask Elizabeth what the next stages are.

### 38 · How would you handle a breaking change to a library for developers?

Reported online · senior roleFirst I'd find out who's affected and which versions they run, because shared libraries drift. I found this kind of version skew at Expedia across teams using a shared AI gateway library, and defined an incremental rollout contract so changes didn't need synchronized releases. I'd avoid breaking anyone where I can: add the new behavior alongside the old, deprecate with a clear timeline, and give teams a migration guide and contract tests. I also learned that a clean interface doesn't guarantee compatibility: when our observability platform changed, semantic differences still forced an SDK release. So I'd only retire the old path once usage shows it's safe.

Reported on Glassdoor for a senior role. Report wording is brief, so the exact scenario may differ.

**Be ready for:** What if one team can't migrate before your deadline?

#### 39 · What are your strengths and weaknesses?

Reported onlineStrength: I build shared platforms that other teams can own. The proof is another team running our evaluation SDK from the documentation, without my team's help. Weakness: I can lean on familiar infrastructure. I chose Kubernetes and Spark for our evaluation platform and underweighted developer friction. Now I validate early choices against the adopter experience, and revisit them as usage changes.

Reported on Glassdoor. Have a second example ready for each; follow-ups are likely.

**Be ready for:** When did that weakness last show up, and what did it cost?

##### 40 · Tell me about working in a team and handling conflict.

Reported online · reuses Q12The data and ML teams disagreed on whether to retrieve personalization every turn or load it at conversation start. I brought it back to a customer scenario: someone who usually likes museums but wants outdoor activities today. That separated current intent from the freshness of stored preferences, and the teams aligned on loading at conversation start with periodic refresh. What I took from it: a shared customer scenario resolves disagreement better than debating implementations.

Reported on Glassdoor. Do not invent who made the final decision or the refresh interval.

**Be ready for:** What freshness target did the teams actually agree to?

###### 41 · What about appointment stacking?

Reported online · proposed approachI'd first confirm what stacking means here: overlapping appointments the practice allows on purpose, or an overlap caused by a conflict. If it's allowed, one appointment per provider and time slot is the wrong invariant. I'd model capacity per provider, interval and appointment type, and let practice rules set the limit. Then the conditional write protects capacity, not the time slot, so competing requests can't exceed the limit. I'd test overlapping lengths, buffers and rule changes that affect existing appointments.

The online report mentions this topic with no detail, and it came from a mostly intern-level set of reviews. This is a proposal, not a description of Zocdoc's system.

**Be ready for:** How do you stop a stacked schedule from overbooking when an external calendar also writes?

## Questions to Ask Elizabeth

Prioritize \#2, \#1, and \#4. Choose three or four based on what the conversation has already covered.

1.  **Staff expectations**

    What would distinguish an exceptional Staff Engineer on Appointment Management after six to twelve months?

2.  **Hardest correctness problem**

    Where do scheduling correctness problems show up most often today: rule modeling, availability freshness, concurrent booking, or integration boundaries?

3.  **Ownership and guarantees**

    How is ownership divided between Appointment Management, external practice integrations, and the patient booking experience? Which guarantees are hardest to maintain across those boundaries?

4.  **Priority and impact**

    What is the most important outcome you want this hire to drive, and what baseline would we use to measure progress?

5.  **Technical direction**

    Which architectural decision do you expect this person to help the team make in the next year?

6.  **Mentorship and influence**

    How do Staff Engineers partner with managers and product leaders here, and where would mentoring or cross-team influence matter most for this role?

7.  **First months**

    What would you want me to understand or deliver in my first ninety days?

### Closing question

Based on our conversation, is there any part of my experience or technical approach you would like me to expand on to help you assess my fit for this Staff role?

## Final rehearsal checklist

- Practice the introduction and each main project in a two-minute version.
- For each project, name the decision you owned, the hardest tradeoff, who else owned what, the result, and what you would change.
- Confirm any metrics, mentoring details, and delivery dates before using them.
- Prepare a truthful departure reason and accurate C#/.NET, AWS, location, and availability answers.
- Explain timeout-after-commit and external-calendar concurrency without promising exactly-once behavior.
- Use the original meeting link from the confirmation email.

## Sources and scope

- [Jen Pugh · hiring-manager screen guidance · October 22, 2026](https://mail.google.com/mail/u/0/#all/1a164ba91499ca07)
- [Maya Pineda · interview confirmation · October 27, 2026](https://mail.google.com/mail/u/0/#all/1a17f1092985eb0f)
- [Zocdoc · official Appointment Management role](https://www.zocdoc.com/about/careers-list/?job_id=Staff-Software-Engineer%2C-Appointment-Management-8265706) · checked November 2, 2026.
- [Zocdoc · developer FAQs](https://api-docs.zocdoc.com/guides/faqs) · public context for availability, booking, appointment changes, and practice operations. These public APIs do not establish the team’s internal implementation.
- Adyen Engineering Director Interview Preparation.html · user-selected source for reusable Expedia stories and document structure. Earlier draft follow-up specifics were not automatically treated as verified facts.

**Candidate reports (Reported online section):** [Glassdoor: Senior Software Engineer interviews](https://www.glassdoor.co.nz/Interview/Zocdoc-Senior-Software-Engineer-Interview-Questions-EI_IE250247.0,6_KO7,31.htm) · [Glassdoor: Software Engineer interviews](https://www.glassdoor.ca/Interview/Zocdoc-Software-Engineer-Interview-Questions-EI_IE250247.0,6_KO7,24.htm) · [Glassdoor: Software Engineer Intern interviews](https://www.glassdoor.ca/Interview/Zocdoc-Software-Engineer-Intern-Interview-Questions-EI_IE250247.0,6_KO7,31.htm) · [Blind: Zocdoc panel interviews](https://www.teamblind.com/post/zocdoc-panel-interviews-what-to-anticipate-71gacywf) · [Interview Query: Zocdoc Software Engineer guide](https://www.interviewquery.com/interview-guides/zocdoc-software-engineer) · [Dataford: Zocdoc interview experiences](https://dataford.io/interview-guides/zocdoc/software-engineer/experiences)

## Public product references

- [Expedia trip planning — public product context](https://www.expedia.com/why/trip-planning)  
  Related product context for the itinerary-planning story; not proof of the agent backend or evaluation SDK.
- [Expedia Ask Filter — related Expedia product context](https://www.expedia.com/product/ask-filter/)  
  AI Filters and Property Q&A; no claim of personal ownership or contribution.

These pages provide public product context. They do not establish personal authorship, evaluation SDK implementation, backend architecture or performance results. The shared evaluation SDK was built in private repositories; direct contribution evidence remains separate.

Public pages checked November 3, 2026.
