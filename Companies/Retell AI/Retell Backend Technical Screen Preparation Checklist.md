**Retell technical preparation**  
Checkboxes and notes save in this browser when local storage is available.Progress  

01 / Confirm the format and start tonight

# Retell technical screen checklist

Senior Software Engineer, Backend

**Wednesday November 4, 2026 · 2:30–3:15 p.m. PST**  
Aadithya Umashankar · 45-minute engineer screen  
Use the latest invitation for the meeting link.

## What is confirmed

Aizaaz’s preparation email specifies a collaborative practical problem involving system design and coding, with screen sharing and any preferred language. Clarifying unfamiliar concepts is welcome. The stated signals are identifying the hard part, explaining your reasoning, writing clean runnable code and spotting/fixing issues. **AI tools are not allowed; disable inline AI autocomplete.**

Verified from the preparation email and latest reminder on November 3. The role listing is linked on the final page; its current page requires JavaScript, so the recruiter’s email is the primary format evidence here.

[Stack mock](#stack)[Partitioner mock](#partitioner)[Tomorrow](#tomorrow)[Interview pacing](#pacing)[Ready when](#ready)

## Tonight · three hours

15 + 45 + 15 + 45 + 30 + 20 + 10 = 180 minutes. These are practice allocations, not a prediction of the interview.

### Environment check 15 min

- Choose Java if it is your strongest interview language; write down the version and exact compile/run commands. Another language is allowed.
- Compile and run a tiny program, execute a test, set a breakpoint and inspect a local variable.
- Confirm the editor, terminal and test output are visible when sharing your screen; increase font size if necessary.
- Disable AI assistants and inline AI autocomplete. Complete the timed drills without AI assistance.

### Stack interpreter mock 45 min

- Start a 45-minute timer. Restate the input, output and one example before choosing the data structure.
- Clarify which end is the stack top and the exact meaning of pop, drop, dup and swap; ask whether an output token is part of the language.
- Clarify operand order for subtraction and division, integer-division behavior, and whether input is always valid.
- Recognize negative numeric tokens such as -5 separately from the subtraction operator.
- Implement a small runnable interpreter: token parsing, arithmetic, stack operations and explicit error handling.
- Run a happy path early. Test negative values, a single value, empty input, malformed tokens, stack underflow and a zero divisor.
- Agree on overflow and capacity policy; test subtraction/division order and repeated stack operations.
- Explain time/space complexity and the first change you would make for another operator.

Reported topic, not a promised question. The curated report has ambiguous operation semantics; clarify them rather than treating its examples as a specification.

02 / Learn from the first mock

## Correct, then practice a different problem

### Fix the biggest defect 15 min

- Name the most consequential mistake from the mock: misunderstood semantics, parsing, implementation, testing or pacing.
- Fix that defect and add one regression case that would have caught it. Run the complete small test set.
- Write one sentence describing what you will clarify or test earlier in the next mock.

### Message partitioner mock 45 min

- Start a 45-minute timer. Define the class API, message representation, partition count and assignment result.
- Clarify round-robin versus key-based assignment; do not assume either policy or consistent hashing is required.
- Clarify whether adding partitions changes only future assignments or also moves existing messages, and what ordering must survive.
- Choose the smallest data structures that support the agreed behavior; implement assignment and adding partitions.
- Run examples before the timer is nearly over. Check zero/negative partition counts and invalid additions.
- If keys are used, define empty/null key handling and avoid negative partition indexes from hashing.
- Test behavior before and after an increase in partition count; explain remapping and ordering tradeoffs.
- Add concurrent assignment or configuration-change handling only if required; identify the state that must change atomically.

Reported OOD theme. Implement the requested module, not Kafka itself. Clarifying partition-growth semantics is more valuable than adding an unrequested distributed design.

Mistakes and regression cases

03 / Reinforce the fundamentals

## Explain the behavior, then the mechanism

### Backend fundamentals 30 min

- Explain a read-check-write race and how an atomic operation or lock protects the relevant invariant.
- Explain ordering scope: one key, one partition or global order. State what a partition-count change can alter.
- Explain deduplication identity and why retrying a timed-out write can duplicate an effect.
- Explain a bounded queue, full-queue behavior and backpressure; choose an explicit block, reject or drop policy.
- Explain deadline versus retry count, one retry owner, bounded backoff and why a local timeout may leave remote work running.
- Explain what thread safety the proposed API needs, what state is shared and how you would test a race.

Use a concrete example for each concept. Prioritize clean module contracts and failure behavior over a broad architecture survey.

### Opening and implementation story 20 min

- Rehearse the 45-second introduction below once without reading, then remove unnecessary detail.
- Rehearse a two-minute personal implementation story: problem → your change → hard tradeoff → how you tested it → observed result.
- Keep the model-centered workflow, evaluation SDK redesign and stale-hotel incident as distinct examples.
- Identify your investigation versus teammates’ fix/rollout work for the incident. Leave unverified metrics out.

### 45-second introduction

My recent work at Expedia combines production agent development and shared evaluation infrastructure. I implemented a model-centered tool-selection workflow, built the pipeline to compare it with the earlier approach, and participated in rollout. Separately, I redesigned evaluation around a Python-native SDK so teams could own their pipelines. I enjoy taking an ambiguous problem, defining clear interfaces and failure behavior, and turning that into working code. I can go deeper on my implementation and the tradeoffs behind either project.

**Two-minute story choices:** Use the model-centered workflow for personal implementation and comparison testing; the Kubernetes/Spark-to-Python SDK correction for developer-experience tradeoffs; or the stale-hotel issue for trace-based investigation. Another team independently ran its entire evaluation suite from SDK docs without help. Do not infer time saved or business impact.

### Close tonight 10 min

- Confirm both drill implementations run from a clean terminal and your regression tests pass.
- Record the three most useful mistakes to revisit tomorrow; leave a short list rather than starting another topic.
- Confirm the interview time and latest invitation are available; stop after the planned preparation block.

04 / Tomorrow and the interview

## Arrive ready to clarify and build

### Wednesday follow-through

- Morning — 30 minutes: implement an unfamiliar rate limiter OR bounded queue without AI. This is a transfer drill, not a reported Retell question.
- For a rate limiter, clarify rate/window semantics and time source; for a queue, clarify capacity, ordering and full/empty behavior. Produce runnable code and edge tests.
- Early afternoon — 20 minutes: revisit your recorded mistakes and rerun their regression cases.
- 2:00 p.m. PST — check audio, video, network, editor, terminal, screen share and disabled AI features.
- 2:20 p.m. PST — stop studying and open the latest invitation.
- 2:30–3:15 p.m. PST — technical screen with Aadithya Umashankar.

### Flexible pacing for 45 minutes

| Approximate time | Useful milestone                                                            |
|------------------|-----------------------------------------------------------------------------|
| First 5 minutes  | Restate the task, clarify semantics and walk one example.                   |
| Next 5 minutes   | Choose the interface and data structures; name the hard part and invariant. |
| Next 20 minutes  | Implement the smallest complete solution. Compile and run early.            |
| Next 10 minutes  | Test boundaries, debug, and handle the interviewer’s follow-up.             |
| Final 5 minutes  | Explain complexity and limits; ask a focused question.                      |

Adjust to the conversation. Ask for a checkpoint if the statement is long; protect time for executable code and tests.

### Ready when

- I can turn a clarified example into a small runnable implementation within a timed mock.
- I can explain the hard part, interfaces, data structures and invariant before coding.
- I test a happy path early, then negative input, boundary conditions and the likely failure mode.
- I can diagnose a failing test aloud and make a focused fix.
- I can state complexity, assumptions and a useful follow-up without adding unrequested features.
- My preferred language and editor are usable without AI tools.

Unresolved assumptions and language choice

Final questions for the engineer

### Evidence and practice sources

**Confirmed:** recruiter preparation email and November 3 reminder. [Official backend role](https://jobs.ashbyhq.com/retell-ai/3e4fa860-4673-49bf-b577-57e73b6292fe/). **Anecdotal:** [stack interpreter report](https://prachub.com/interview-experiences/retell-software-engineer-interview-experience-coding-a-stack-interpreter-in-vim-without-ai) (August interview; updated October 14) and [message partitioner report](https://prachub.com/interview-experiences/retell-ai-software-engineer-interview-experience-kafka-partition-ood-then-a-phone-agent-design-rejection) (September interview; published October 30). Both are curated candidate reports, not assurances about your question. The later phone-agent exercise in the second report is not the focus of this screen checklist.

## Public product references

- [Expedia trip planning — public product context](https://www.expedia.com/why/trip-planning)  
  Related product context for the itinerary-planning story; not proof of the agent backend or evaluation SDK.
- [Expedia Ask Filter — related Expedia product context](https://www.expedia.com/product/ask-filter/)  
  AI Filters and Property Q&A; no claim of personal ownership or contribution.

These pages provide public product context. They do not establish personal authorship, evaluation SDK implementation, backend architecture or performance results. The shared evaluation SDK was built in private repositories; direct contribution evidence remains separate.

Public pages checked November 3, 2026.
