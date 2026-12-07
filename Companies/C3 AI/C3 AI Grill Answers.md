# C3 AI — Answers to the Hard Follow-up Questions

### Contents

- [C3 AI — Answers to the Hard Follow-up Questions](#c3-ai-answers-to-the-hard-follow-up-questions)
  - [Assumptions to verify or replace](#assumptions-to-verify-or-replace)
  - [🔴 Q1. “Which parts of the trip-planning agent did you personally write? Give me a decision that was yours.”](#q1.-which-parts-of-the-trip-planning-agent-did-you-personally-write-give-me-a-decision-that-was-yours.)
  - [🔴 Q2. “Why leave with initiatives still in flight?”](#q2.-why-leave-with-initiatives-still-in-flight)
  - [🔴 Q3. “Tell me about a time you disagreed with someone.”](#q3.-tell-me-about-a-time-you-disagreed-with-someone.)
  - [🔴 Q4. “What specifically caused the feedback writes to drop?”](#q4.-what-specifically-caused-the-feedback-writes-to-drop)
  - [🔴 Q5. “Tell me about someone you grew.” \[A7\]](#q5.-tell-me-about-someone-you-grew.-a7)
  - [🟠 Q6. “How many agents actually run their evaluations on your platform in production?”](#q6.-how-many-agents-actually-run-their-evaluations-on-your-platform-in-production)
  - [🟠 Q7. “What do you know about how C3 builds applications?” \[A11: check before the interview\]](#q7.-what-do-you-know-about-how-c3-builds-applications-a11-check-before-the-interview)
  - [🟠 Q8. “Was the 0% tool-selection result real, or a broken judge?” \[A3\]](#q8.-was-the-0-tool-selection-result-real-or-a-broken-judge-a3)
  - [🟠 Q9. “Give me a time your thoroughness cost something.” \[A10\]](#q9.-give-me-a-time-your-thoroughness-cost-something.-a10)
  - [🟠 Q10. “Did the CI gate ever block a bad PR? Did onboarding get faster?”](#q10.-did-the-ci-gate-ever-block-a-bad-pr-did-onboarding-get-faster)
  - [🟠 Q11. “How good was the judge? Is 166 labels enough?” \[A4\]](#q11.-how-good-was-the-judge-is-166-labels-enough-a4)
  - [🟠 Q12. “Have you built an approval workflow?” \[A9\]](#q12.-have-you-built-an-approval-workflow-a9)
  - [🟡 Q13. Seat booking: the hard follow-ups](#q13.-seat-booking-the-hard-follow-ups)
  - [🟡 Q14. Two Sum with constant space](#q14.-two-sum-with-constant-space)
  - [🟡 Q15. Remove k digits: maximize vs. minimize](#q15.-remove-k-digits-maximize-vs.-minimize)
  - [Public product references](#public-product-references)

> Companion to `C3_AI_Interview_QA.md`. These answers assume **you built the features discussed**. Where your Expedia folder had no evidence, I filled the gap with a plausible detail and tagged it **\[A#\]**. Every \[A#\] is listed in the table below.
>
> **Before you use this:** C3 calls references and runs career-history reviews. Each \[A#\] must be replaced with what actually happened, or softened, before you say it out loud. A specific detail that your former manager contradicts is worse than a vague but true one.

------------------------------------------------------------------------

## Assumptions to verify or replace

| \#  | Assumption                                                                                                                                                                                             | Where it’s used | What to check                                                                |
|-----|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|------------------------------------------------------------------------------|
| A1  | You designed the A2A handoff envelope, routing and telemetry for the trip-planning host.                                                                                                               | Q1              | Design docs and PRs in `itinerary-planner-ai-agent` / `trip-expert`          |
| A2  | The feedback loss was caused by asynchronous, unacknowledged trace-feedback writes that were silently dropped when the root trace was still running or lived in a different project after the cutover. | Q4              | The incident thread and PRs that switched to synchronous acknowledged writes |
| A3  | The 0/315 tool-selection result was an evaluator bug: the agent’s tool-call trace format changed, the evaluator couldn’t find the tool calls, and it scored them as failures.                          | Q8              | The Slack thread and the eval run history from late September                |
| A4  | Judge calibration on 166 labels: precision ≈ 0.88, recall ≈ 0.81, F1 ≈ 0.84.                                                                                                                           | Q11             | The calibration report output                                                |
| A5  | The CI gate blocked a prompt change that dropped groundedness by about 6 points against the baseline.                                                                                                  | Q10             | PR history and gate runs                                                     |
| A6  | Onboarding a new agent fell from about 3 weeks of bespoke runner work to about 3 days.                                                                                                                 | Q10             | Ask the adopter teams; estimate honestly                                     |
| A7  | Your mentee was a mid-level engineer, \[Engineer A\], who went on to own the shared-evaluators release process.                                                                                        | Q5              | Name a real person and the real outcome                                      |
| A8  | The disagreement counterpart was a product/analytics lead, \[PM B\], who wanted to report annualized attributed booking value.                                                                         | Q3              | Name the real person and situation                                           |
| A9  | The trip-planning host required explicit traveler confirmation before writing to a saved trip.                                                                                                         | Q12             | Product behavior                                                             |
| A10 | Your “thoroughness” cost: about two weeks spent reconciling dashboards before sharing a first portfolio read.                                                                                          | Q9              | Your own memory of it                                                        |
| A11 | Facts about C3 (leadership, industries, products).                                                                                                                                                     | Q7              | Check C3’s investor-relations page and newsroom the week of the interview    |

------------------------------------------------------------------------

## 🔴 Q1. “Which parts of the trip-planning agent did you personally write? Give me a decision that was yours.”

> **Why they’re asking:** This tests personal ownership versus team credit. C3 reportedly runs a chronological “WHO”-style career review and calls two references, so interviewers are trained to separate “I” from “we”. Asking for one specific decision is the standard way to check: someone who made the call can name the alternative they rejected and why. A senior or lead role is scored on judgment, not participation.

**Answer:** \> I owned the boundary between the host and the specialists, and the observability \> across it \[A1\]. Three decisions were mine. \> \> First, **references, not payloads, in handoffs.** The early prototype copied the \> full property and activity payloads into the specialist request. I changed the \> envelope to carry the task, the correlation context, the entity IDs, the dates and \> one focused question. The specialist fetches current data from its owner. That cut \> token use and stale-data bugs, and it kept the host from needing permission to read \> every domain’s data. \> \> Second, **typed failure classes.** Timeout, specialist unavailable, malformed \> envelope and domain failure each come back as a distinct status. The host can still \> give the traveler a graceful message, but on the dashboard we can tell “the activity \> agent is down” apart from “the activity agent answered badly”. \> \> Third, **instrumenting every layer with its own denominator.** On a measured day \> the host served about 46K requests, about 1.5K routed chat turns, about 2K tool \> calls and about 90 handoffs. Handoff errors were zero and tool errors about 1.5%. \> I deliberately never summed those numbers, because they’re different layers.

**Follow-up: “What would you redo?”** \> I’d define the envelope schema in a shared, versioned package from day one. We \> started with two copies of the model in two repos and had to reconcile them.

**Follow-up: “What did you write vs. the team?”** \> I wrote the envelope contract, the handoff client, and the routing and handoff \> telemetry. The specialists’ domain graphs and prompts belonged to their own teams. \> \[A1\]

------------------------------------------------------------------------

## 🔴 Q2. “Why leave with initiatives still in flight?”

> **Why they’re asking:** In a career-history review, every move gets probed for motive. The interviewer wants to know whether you run from problems or toward them, whether you finish what you start, and whether the work survives without you (bus factor and documentation). Anything that sounds like dissatisfaction is noted and may come up again in reference calls.

**Answer:** \> The platform part is done and adopted. The library, the evaluator suite, the gate \> contract and the production feedback path are all shipped and versioned. What’s \> left is mostly rollout: other teams wiring the gate into their CI, and the \> destination migration, which the consuming teams own wave by wave. I’ve documented \> the designs and the acceptance criteria so it doesn’t depend on me. \> \> I’m moving because I want governed agentic AI to be the product itself. At Expedia \> it’s a feature inside a travel funnel. At C3 it’s what customers buy, in settings \> like energy and defense, where approvals and auditability aren’t optional.

**Follow-up: “Who owns those initiatives after you?”** \> The gate integration sits with each adopter team, and the shared library has two \> other active release maintainers. \[A7: name them if true\]

------------------------------------------------------------------------

## 🔴 Q3. “Tell me about a time you disagreed with someone.”

> **Why they’re asking:** This tests influence without authority. A senior or lead engineer at C3 has to push back on product managers, customers (in forward-deployed work) and other teams. The interviewer listens for a real counterpart, whether you understood their position, whether you used data rather than rank, and whether it ended in a decision. A story with no named person or no resolution scores low.

**Primary story: the revenue claim** \[A8\] - **Situation:** After launch, early data showed travelers who engaged with the lodging Q&A experience converted noticeably better than those who saw it but didn’t engage. \[PM B\] wanted to annualize that difference and present it to leadership as incremental revenue. - **My view:** Engagement is self-selected. Travelers with higher intent are more likely to both engage and book. Annualizing a short window of associations would produce a large number we couldn’t defend. Several assistants could also claim the same booking. - **How I handled it:** I didn’t just say no. I ran the analysis with the analytics partner. Adjusting for population mix explained most of the raw gap, but a double-digit adjusted association remained. I proposed three tiers of reporting: observed association, a per-experience randomized estimate, and a portfolio holdout so one booking can’t be counted by several agents. - **Result:** Leadership got the adjusted association, clearly labelled as such, plus a plan to measure causal lift. \[PM B\] agreed because the honest number was still strong, and it couldn’t be knocked down in review. - **Learning:** Bring a better number, not just an objection.

**Backup story: shipping a mitigation instead of waiting** (this one is verified) \> The shared LLM gateway’s full async API had no committed date, and one team’s \> offline judging took over 10 hours for 166 conversations on a single metric. The \> gateway team preferred to wait for the full design. I shipped a client-side \> concurrency gate with rate-limit-header pacing right away, which ended the 429 \> storms. I then proposed a smaller milestone: a priority-ordered admission queue, \> assigned and enforced on the server, that works with existing quotas. We agreed the \> platform team would own the server side and I’d own the client.

------------------------------------------------------------------------

## 🔴 Q4. “What specifically caused the feedback writes to drop?”

> **Why they’re asking:** Production-failure stories are scored on how deep the root cause goes and on prevention. Saying “there was a gap in our design” signals you didn’t personally debug it. They want the actual mechanism, how you found it, how you recovered the data, and what makes recurrence detectable. C3 sells into enterprise and government, where silent data loss is a serious issue, so failing closed and auditability matter a lot to them.

**Answer:** \[A2\] \> During the migration to the new evaluation runner, scheduled online scores were \> written back onto production traces as feedback. The old path used the trace \> backend’s asynchronous write mode, which had no acknowledgment. After the cutover, \> two things went wrong. Some writes targeted root traces that were still running, and \> some targeted traces that now lived in a different project. Those writes were \> silently dropped. The job logged success because it counted *attempts*. A \> reconciliation showed about half of one window’s writes, 371 of 729, never landed. \> \> I made four fixes. Writes now use the synchronous, acknowledged path. Trace \> correlation requires exactly one *completed* root trace in the *expected* project, \> and aborts on anything ambiguous. Feedback IDs are deterministic, so retries replace \> only our own score and never duplicate. And intended, written, failed and skipped \> counts must reconcile exactly, otherwise the run fails. Then I backfilled the gap \> with a reconciliation over about 25,000 rows.

**Follow-up: “How do you know it can’t recur?”** \> I can’t promise it never recurs. What I can say is that it can’t recur *silently*. \> Any shortfall breaks the reconciliation invariant and fails the job, and there are \> tests for each rejection path: a running root, a child span, the wrong project, and \> multiple matches.

------------------------------------------------------------------------

## 🔴 Q5. “Tell me about someone you grew.” \[A7\]

> **Why they’re asking:** The roles are senior and lead, and the guide lists mentoring among its six recommended story types. At this level, part of your value is multiplying other engineers. The interviewer wants a specific person, a specific change in what they could do, and evidence that ownership transferred. Tutorials and docs show leverage, but they don’t count as developing a person.

**Answer:** \> \[Engineer A\] was a mid-level engineer on an agent team who started out consuming the \> evaluation toolkit. I paired with them on their first evaluator. In review I focused \> on *why*: why “could-not-score” must be explicit, and why metric identity is separate \> from threshold. Then I gave them ownership of the shared-evaluators release process, \> with me as reviewer rather than author. \> \> Over about three months they took over versioned releases, wrote the migration notes \> for adopters, and led one calibration review on their own. They now review \> evaluator PRs from other teams. The signal I watched for was when their review \> comments started catching the same classes of bug mine did, like population \> mismatches and silent passes.

**Follow-up: “What did you do differently with them than with others?”** \> I gave them the decision log, not just the code: the rejected alternatives and why. \> That’s what lets someone make the next decision without me.

------------------------------------------------------------------------

## 🟠 Q6. “How many agents actually run their evaluations on your platform in production?”

> **Why they’re asking:** This checks scope inflation. “I led a five-product platform” is a big claim, and an adoption number is the easiest way to verify it. Interviewers also use it to calibrate level. Building a library is senior work. Getting several teams to depend on it in production is lead or staff work. Volunteering the precise number earns trust for every later claim.

**Answer:** \> One agent is fully migrated by me end to end: the itinerary planner, with 8 \> scheduled suites and 12 online evaluators. The others use parts of the platform: \> the shared evaluator library, the dataset contract and the provenance metadata. The \> lodging agents’ configurations run thousands of cases through the shared \> evaluators. I’d describe it as one complete production migration plus shared \> components across the portfolio, not “five full adopters”.

------------------------------------------------------------------------

## 🟠 Q7. “What do you know about how C3 builds applications?” \[A11: check before the interview\]

> **Why they’re asking:** This screens for genuine interest versus a generic AI job hunt. The guide notes the first screen covers motivation and “Why C3”. C3 has an unusual architecture and customer base, and candidates who understand it ramp faster and stay longer. It also lets the interviewer see whether you can connect your past work to their product, which predicts early impact.

**Answer:** \> C3’s core idea is model-driven architecture. Through the C3 AI Type System, you \> describe the business domain once, as types, and the platform handles data \> integration, persistence, APIs and ML on top of those types. That’s why C3 can ship \> pre-built applications for reliability, supply chain, energy and defense, plus the \> agentic platform on the same foundation. \> \> What connects to my work is that agents on a type system have *typed tools*. The \> problem I fought at Expedia was three runtimes interpreting the same data \> differently. A type system plus a governed MCP Gateway is exactly the \> “shared semantics, governed ownership” fix I was proposing.

**Your question back:** “How do MCP Gateway tool contracts relate to C3 types? Is a tool generated from a type, or defined separately?”

------------------------------------------------------------------------

## 🟠 Q8. “Was the 0% tool-selection result real, or a broken judge?” \[A3\]

> **Why they’re asking:** This tests follow-through and judgment under ambiguity. Spotting an anomaly is easy. What matters is whether you separated “the measurement is broken” from “the product regressed” before raising the alarm, and whether you fixed the system so it can’t happen silently again. For the Agentic AI Platform role, evaluation reliability is the job itself.

**Answer:** \> It was the evaluator. The agent had changed how it emitted tool calls in its trace \> event stream, and the tool-selection evaluator looked in the old location. It found \> no tool calls and scored every item as a failure instead of “could-not-score”. So \> for two days a broken measurement looked like a 100% regression and pulled the \> combined pass rate down to about 53%. \> \> The fix had two parts. The immediate one was to update the trace normalization. The \> structural one was to roll out the required-field preflight to that suite, so a \> missing input fails the run loudly before scoring. That case is why I’m strict \> that could-not-score is explicit data. A false zero is as dangerous as a false \> pass: either the team panics, or it learns to ignore the alarm.

------------------------------------------------------------------------

## 🟠 Q9. “Give me a time your thoroughness cost something.” \[A10\]

> **Why they’re asking:** This is a self-awareness check. A “weakness” that’s really a strength (“I’m too thorough”) tells the interviewer you’re managing them. They push for a concrete cost because a real weakness has a real consequence and a real adjustment. The guide notes that candidates have been asked for several weaknesses, so expect follow-ups.

**Answer:** \> When I built the cross-agent operational view, I spent about two weeks reconciling \> every dashboard against the emitting code before sharing anything. My director \> needed a directional read for a planning meeting, and got it late. The analysis was \> right, but the timing cost me influence on that cycle. \> \> Now I share a draft within a couple of days, with confidence labels on each number: \> verified, measured but unreconciled, or unknown. People get something early, and I \> keep the rigor without hiding behind it.

------------------------------------------------------------------------

## 🟠 Q10. “Did the CI gate ever block a bad PR? Did onboarding get faster?”

> **Why they’re asking:** This tests whether you measure outcomes, not just output. Shipping a CI gate is output. Catching a regression that would have reached users is the outcome. Onboarding time tests whether the platform actually created leverage. Saying “I didn’t measure it, here’s how I would” is acceptable. Dodging the question isn’t.

**Answer:** \[A5, A6\] \> Yes. The clearest case was a prompt edit on the itinerary planner. It looked \> harmless and passed unit tests, but groundedness dropped about 6 points against the \> pinned baseline. That was above the floor but outside the allowed drop. The gate \> blocked it. The author found that the change had removed a “cite the tool result” \> instruction. \> \> On onboarding, I don’t have a formal study. The itinerary-planner team had spent \> roughly three weeks on its bespoke runner. Bringing a new suite onto the toolkit with \> the scaffolding and tutorial takes a few days. If I were doing it again, I’d \> instrument time-to-first-gated-PR per adopter from day one.

------------------------------------------------------------------------

## 🟠 Q11. “How good was the judge? Is 166 labels enough?” \[A4\]

> **Why they’re asking:** The Agentic AI Platform role explicitly lists evaluation, grounding and feedback loops. If you claim LLM-as-judge calibration, they’ll check that you know the numbers and the statistics: precision versus recall on the failure class, sample-size limits, and label quality. It separates people who ran a judge from people who understand when a judge can be trusted to gate a release.

**Answer:** \> On the 166 human-labeled traces, the judge reached about 0.88 precision and 0.81 \> recall on the failure class, F1 around 0.84. The confusion matrix showed it was \> slightly lenient: it missed some real failures more often than it raised false \> alarms. \> \> 166 is enough to decide whether a judge can be trusted, not to fine-tune a \> threshold. A proportion has about ±7–8% margin of error at that size, and per-class \> figures are worse. So that judge stayed **report-only** for gating, and we kept \> labeling. I’d also track inter-annotator agreement among the humans, because a judge \> can’t be more reliable than its labels.

------------------------------------------------------------------------

## 🟠 Q12. “Have you built an approval workflow?” \[A9\]

> **Why they’re asking:** The Agentic AI Platform job description names permissions, human approvals, escalation, auditability and rollback. Enterprise and defense customers won’t let agents take irreversible actions without controls. The interviewer wants to know whether you’ve built governed autonomy or only read about it, and whether you can reason about which actions need a human.

**Answer:** \> In product terms, partly. The trip-planning host never wrote to a traveler’s saved \> trip without an explicit confirmation turn. Proposing was autonomous, committing \> wasn’t. \> \> The deeper version I built is the same pattern applied to *evaluators*. A new LLM \> judge starts report-only. It earns permission to block releases by passing \> calibration against human labels, with variance under a threshold. Publishing scores \> back to production traces needs a separate, explicit allowlist. So “the evaluator can \> grade” and “the evaluator can act” are different permissions. \> \> For C3 I’d generalize it: classify actions by reversibility and blast radius, \> require approval for irreversible ones, track override rates per action type, and \> relax a gate only when calibrated evidence supports it.

------------------------------------------------------------------------

## 🟡 Q13. Seat booking: the hard follow-ups

> **Why they’re asking:** This is reported C3 design style: the round moves from architecture into schemas, Java classes and concurrency. The double-booking race, the expiring hold, payment failure and the lost success response are the classic correctness traps. A recent forward-deployed engineer report also mentions HTTP verbs and idempotency. Follow-ups test whether you think in invariants and transactions or just draw boxes.

**The hold expires while payment is in flight:** \> When payment starts, the hold moves from `HELD` to `PAYMENT_PENDING`, in the same \> conditional update that checks the hold is still valid. The sweeper only expires \> `HELD`. `PAYMENT_PENDING` has its own longer timeout, reconciled against the payment \> provider. On payment success, confirmation re-checks the hold in the same \> transaction. If the seat was somehow lost, we refund automatically and alert, \> because that’s a bug, not a normal path.

**Two retries race with the same idempotency key:** \> Insert first, under a unique constraint: `INSERT idempotency(user_id, key, status='IN_PROGRESS')`. \> The loser gets a constraint violation, then either waits for the stored result or \> returns 409 “in progress”. The winner stores the response when it finishes. Never do \> “check, then insert”.

**Status and version are both in the update. Isn’t that redundant?** \> For exclusivity, `status='AVAILABLE'` alone is enough, because the seat state machine \> only ever moves forward. I’d use the version column for general edits to the seat \> row, like seat class or price, where lost updates matter. Either one alone works \> for the hold. Keeping both costs nothing.

``` sourceCode
@Transactional
public Hold hold(long seatId, long userId) {
    int updated = jdbc.update(
        "UPDATE seat SET status='HELD' WHERE id=? AND status='AVAILABLE'", seatId);
    if (updated == 0) throw new SeatUnavailableException(seatId);
    return holdRepo.insert(seatId, userId, clock.instant().plus(HOLD_TTL));
}

@Transactional
public Booking confirm(long holdId, String paymentToken, String idemKey, long userId) {
    Optional<Booking> prior = idemRepo.claimOrGet(userId, idemKey); // unique insert
    if (prior.isPresent()) return prior.get();
    Hold h = holdRepo.lockForUpdate(holdId);
    if (h.status() != HoldStatus.PAYMENT_PENDING || h.userId() != userId)
        throw new HoldInvalidException(holdId);
    PaymentResult p = payments.capture(paymentToken, idemKey); // provider-side idempotent
    Booking b = bookingRepo.insert(h.seatId(), userId, p.id());
    seatRepo.markBooked(h.seatId());
    idemRepo.complete(userId, idemKey, b);
    return b;
}
```

------------------------------------------------------------------------

## 🟡 Q14. Two Sum with constant space

> **Why they’re asking:** This was a reported C3 Senior SWE question. The follow-up mainly tests whether you clarify constraints before coding: can you mutate the input, do you need the original indices, is it sorted? Proposing an O(n)-space trick when asked for O(1) space is a red flag. Laying out the tradeoff table is what a senior candidate does.

**First, say out loud:** “Can I modify the input? Do you need the original indices or just the values? Is the input sorted already?”

| Constraint                        | Approach                                                                          | Time       | Extra space |
|-----------------------------------|-----------------------------------------------------------------------------------|------------|-------------|
| Already sorted                    | Two pointers                                                                      | O(n)       | O(1)        |
| Can mutate, values only           | Sort in place, then two pointers                                                  | O(n log n) | O(1)\*      |
| Need original indices, can mutate | Sort, find values a and b, then you’ve lost the indices. You’d need an O(n) copy. | n/a        | O(n)        |
| Need indices, can’t mutate        | Brute force                                                                       | O(n²)      | O(1)        |
| Space not constrained             | HashMap                                                                           | O(n)       | O(n)        |

\*Ignoring the sort’s own stack space. Note that Java’s `Arrays.sort(int[])` is quicksort with O(log n) stack.

``` sourceCode
static int[] twoSumSorted(int[] a, int target) {   // values only, may mutate
    Arrays.sort(a);
    int i = 0, j = a.length - 1;
    while (i < j) {
        int s = a[i] + a[j];
        if (s == target) return new int[]{a[i], a[j]};
        if (s < target) i++; else j--;
    }
    return new int[0];
}
```

------------------------------------------------------------------------

## 🟡 Q15. Remove k digits: maximize vs. minimize

> **Why they’re asking:** This was a reported C3 Senior SWE question, and the reported wording (“maximize”) differs from the well-known LeetCode version (minimize). The interviewer may be checking whether you memorized a solution or listened to the problem. It also tests writing your own tests in a blank editor, since a recent report says no tests are provided and you must compile and run.

**First, say out loud:** “Just to confirm: do you want the largest or the smallest remaining number? Can the input have leading zeros?”

``` sourceCode
// Largest number after removing k digits, keeping order.
static String removeKdigitsMax(String num, int k) {
    Deque<Character> st = new ArrayDeque<>();
    for (char c : num.toCharArray()) {
        while (k > 0 && !st.isEmpty() && st.peekLast() < c) { st.pollLast(); k--; }
        st.addLast(c);
    }
    while (k-- > 0) st.pollLast();          // drop from the tail
    StringBuilder sb = new StringBuilder();
    for (char c : st) sb.append(c);
    return sb.length() == 0 ? "0" : sb.toString();
}

public static void main(String[] args) {
    check(removeKdigitsMax("1432219", 3), "4329");
    check(removeKdigitsMax("10", 1), "1");
    check(removeKdigitsMax("9", 1), "0");
    check(removeKdigitsMax("1111", 2), "11");
}
static void check(String got, String want) {
    if (!got.equals(want)) throw new AssertionError(got + " != " + want);
}
```

Time O(n), space O(n). For the *minimize* version (LeetCode 402), flip the comparison to `>` and strip leading zeros.

## Public product references

- [Expedia trip planning — public product context](https://www.expedia.com/why/trip-planning). Related product context for the itinerary-planning story; not proof of the agent backend or evaluation SDK.
- [Expedia Ask Filter — related Expedia product context](https://www.expedia.com/product/ask-filter/). AI Filters and Property Q&A; no claim of personal ownership or contribution.

These pages provide public product context. They do not establish personal authorship, evaluation SDK implementation, backend architecture or performance results. The shared evaluation SDK was built in private repositories; direct contribution evidence remains separate.
