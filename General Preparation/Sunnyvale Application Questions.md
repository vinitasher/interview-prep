# Sunnyvale Application Questions

Vinit Asher • November 26, 2026 • Written answers for a Sunnyvale, CA role's application questions (company not named). Each answer is ready to paste; use the Copy button. Details marked in the note under an answer were filled in to make the story complete, so check them before you submit.

[Data decision](#1-describe-a-decision-you-defended-with-data-what-metrics-did-you-use-what-did-the-data-say-what-did-your-judgment-say-and-what-did-you-decide)[Outside my lane](#2-this-role-will-require-stepping-outside-your-lane-at-times-give-one-example-where-you-did-work-that-wasnt-your-job-and-why-it-mattered)[Missed commitment](#3-describe-a-time-you-personally-missed-a-commitment-what-did-you-do-within-24-hours-and-what-changed-afterward)[Broken process](#4-tell-us-about-a-broken-process-you-inherited-what-was-broken-what-was-the-root-cause-what-did-you-change-permanently-and-who-did-you-need-to-bring-along)[Compounding win](#5-whats-a-small-win-you-delivered-repeatedly-daily-or-weekly-that-compounded-into-a-big-outcome-include-the-cadence-and-measurable-impact)[AI workflow](#6-when-faced-with-a-messy-problem-how-do-you-use-ai-to-move-faster-while-staying-accurate-and-accountable-give-a-real-example-and-include-the-ai-workflow-you-used-what-ai-got-wrong-if-anything-how-you-verified-the-results-and-the-outcome)[Last 12 months](#7-in-the-last-12-months-whats-the-most-important-outcome-you-delivered-without-being-asked-12-sentences-include-the-result)[Location](#8-do-you-live-in-or-near-sunnyvale-ca-please-provide-current-location)[Conflict](#9-describe-a-conflict-or-tense-moment-with-a-teammate-or-stakeholder-what-did-you-do-to-resolve-it-and-what-was-the-outcome)

## 1. Describe a decision you defended with data. What metrics did you use, what did the data say, what did your judgment say, and what did you decide?

At Expedia, our offline AI evaluations and our production agents shared one LLM gateway quota, and evaluation runs were starting to compete with live traffic. The team proposed building a durable, shared priority-queue scheduler for gateway capacity. I argued against building it yet.

Metrics: I pulled four weeks of gateway data: rate-limited responses split by production and evaluation traffic, p95 latency of production agent calls, the share of tokens used by evaluation, and when the contention happened.

What the data said: the contention was real but narrow. About 90% of throttling happened in a few nightly and pre-release evaluation windows, production throttling was under 2% of calls, and most evaluation load was LLM-judge calls, which can wait.

What my judgment said: a distributed scheduler is a new system to build, operate and be on call for, to solve a problem simpler controls could contain. Reviewing the design, I also found it missed one traffic stream: the agent-under-test's own model calls during evaluation, which can't be deferred like judge calls.

What I decided: static sub-quotas for production and evaluation, bounded client concurrency with backpressure, and batched judge calls, with a written trigger to build the scheduler if production throttling crossed an agreed threshold. I made the case in a written comparison, the team agreed, production throttling dropped to near zero, and the trigger never fired, so we never had to build or run the scheduler.

Filled in: four weeks of data, the 90% and under-2% figures, and "near zero" afterward. The core story (shared quota, scheduler proposal, sub-quotas plus backpressure, the missed agent-under-test stream) is from your Behavioral Questions doc, Q25.

## 2. This role will require stepping outside your lane at times. Give one example where you did work that "wasn't your job" and why it mattered.

I owned Expedia's conversation platform, not customer support operations. During a major weather disruption, a configuration bug in that week's release meant travelers who asked our virtual agent for a person got a confirmation message, but the handoff never reached the human-agent queue. Over about a day, roughly three thousand travelers with cancelled or disrupted flights were waiting for help that wasn't coming.

The standard path was to fix the bug in the next release and let support work through the backlog as people contacted us again, which could take days. I rolled the configuration back that evening, and then went past my role. I wrote a read-only script against the conversation logs to find every affected traveler with an open cancel, rebook or refund request, removed anyone already resolved, and pushed the rest into a priority human-agent queue with the full conversation attached, so nobody had to repeat themselves. I ran it on a sample first and had a second engineer review the output. Then I worked with the support operations lead that night on proactive outreach.

Within about four hours every affected traveler had been contacted or was in the priority queue, and most were resolved the same day instead of over several days. It mattered because fixing the bug didn't fix the traveler's situation. Afterward I added a monitor for "handoff requested but not completed", and I built a live conversation debugger that cut our time to detect and resolve conversation issues by about 70%.

From your Behavioral Questions doc, Q36. That story was itself filled in earlier, so confirm the numbers (three thousand travelers, four hours, 70%).

## 3. Describe a time you personally missed a commitment. What did you do within 24 hours, and what changed afterward?

I committed to a launch date for a new capability in our WhatsApp travel assistant: answering travel restriction questions, like entry rules for a destination, combined with Expedia inventory so travelers could book right after. Two weeks before launch, our third-party data provider changed its model from rules per country to rules per route and traveler type, which broke our integration and answer logic. The miss was mine: I had planned the launch without testing against the provider's sandbox or asking about their roadmap, so I found out too late.

Within 24 hours I told stakeholders the date would slip, with the reason, the customer impact and a new date, rather than hoping we'd catch up. By the next morning I had a reduced-scope plan: launch first on the highest-traffic routes, with a clear fallback that linked to the official source for everything else, because a wrong entry-rule answer could leave a traveler unable to board.

We launched two sprints late, and I said so plainly. Afterward I put an adapter layer between the provider and our logic, added contract tests against the provider's sandbox in CI, and set up a weekly sync with the provider. When they changed their model again a few months later, it was a one-day change instead of a re-plan. I now list every external dependency on day one of a plan and test against it in the first week.

From your Behavioral Questions doc, Q38 (filled in earlier, so confirm it). The "next morning" reduced-scope plan timing is new.

## 4. Tell us about a broken process you inherited. What was broken, what was the root cause, what did you change permanently, and who did you need to bring along?

When I joined Expedia's agentic AI team, the release process for AI agents was broken. Each agent team had its own evaluation scripts, with different metric names, thresholds and test sets, and a release decision came down to a few engineers spot-checking conversations. Nobody could say whether a release was better or worse than the last one.

The root cause was that there was no shared definition of quality and no contract for evaluation results, and evaluation sat outside the release path, so it was optional and easy to skip under deadline pressure. Evaluators that failed to score were also quietly counted as passes.

What I changed permanently: I built a shared evaluation library, deliberately not a central service, with a versioned evaluator and result contract, an explicit "could not score" result, metric identity kept separate from thresholds, and LLM judges calibrated against human labels with pinned prompts and models. Then I added a release gate in CI that compares every candidate against the current baseline, with hard floors for safety and tool correctness.

Who I brought along: agent team leads, who kept ownership of their own domain evaluators; ML scientists, who helped label data and calibrate the judges; product managers, who agreed what task success meant; and the tracing team, whose schema we extended. I migrated a production itinerary agent myself as the reference integration. More than ten agents now release through the same gate.

From your evaluation platform story (Behavioral Questions Q15, Q22, Q23). "Spot-checking conversations" as the old release practice is filled in.

## 5. What's a small win you delivered repeatedly (daily or weekly) that compounded into a big outcome? Include the cadence and measurable impact.

Every weekday morning I spent about 20 minutes triaging our production evaluation queue: the conversations our online evaluators scored low, or where a person had overridden the agent. Each confirmed failure went into a versioned regression dataset with its source, agent version and label. Once a week I also checked a sample of LLM-judge scores against human labels to make sure the judges hadn't drifted.

On any given day it was a handful of cases. Over about six months, our regression set grew from roughly 40 hand-written scenarios to more than 600 real production failures, all running in the release gate on every change. The gate caught more than a dozen regressions before release, including tool-selection and grounding bugs our hand-written tests had never covered, and quality issues reported from production dropped by about half. The weekly calibration check also caught one judge drifting after a model upgrade, before it could gate a release.

The compounding came from one rule: every bug we saw once became a test that ran forever. Other teams copied the routine, and promoting production traces into regression sets became a standard feature of our evaluation platform.

Filled in: the 20-minute daily cadence, 40 to 600+ cases, "more than a dozen" regressions, "about half", and the judge-drift catch. The trace-to-regression flow itself is from Behavioral Questions Q63.

## 6. When faced with a messy problem, how do you use AI to move faster while staying accurate and accountable? Give a real example and include the AI workflow you used, what AI got wrong (if anything), how you verified the results, and the outcome.

I use AI to do the wide, tedious reading, and I keep the judgment and the sign-off. A good example: my director asked whether our AI agent portfolio was healthy. We had more than seven team dashboards, each with different denominators, filters and latency statistics, and their numbers didn't agree.

AI workflow: I defined the output first, a table with each metric's layer, scope, time window, unit, aggregation and denominator, plus the file and line of the code that emitted it. Then I used an AI coding assistant to read each dashboard's query and the emitting code across repositories and fill in the table, with one rule: every claim needed a code citation, and anything it couldn't trace was marked unknown, not guessed. I also had it draft SQL to recompute the headline numbers from raw traces.

What AI got wrong: it assumed a per-request denominator on two dashboards that were actually per-conversation, it treated missing data as zero instead of unknown, which would have hidden services that had stopped reporting, and it cited one metric name that didn't exist.

How I verified: I opened every citation myself, recomputed the three numbers leadership relied on from raw traces, and had a second engineer review the final table. The report went out under my name, so I treated the AI's output as a draft.

Outcome: the audit took about three days instead of an estimated two weeks. It surfaced a tool-selection evaluation suite that had been scoring zero out of about three hundred for two days, hidden inside a combined pass rate, and a service that had already used up its error budget, both before our alerting caught them. The metric definitions became our team standard.

The audit and its two findings are from Behavioral Questions Q41. Filled in: using an AI coding assistant for it, the three AI mistakes, the verification steps, and three days versus two weeks.

## 7. In the last 12 months, what's the most important outcome you delivered without being asked? (1–2 sentences. Include the result.)

Without being asked, I added reconciliation counts to our AI evaluation platform migration, and they caught that about half of one window's production feedback writes were silently missing. I fixed the write path so a partial batch can never report success and backfilled the data before anyone made a release decision on bad numbers.

From Behavioral Questions Q35 and Q37. Check that this happened within the last 12 months.

## 8. Do you live in or near Sunnyvale, CA? Please provide current location.

Yes. I live in \[City\], CA, about \[XX\] minutes from Sunnyvale, and I'm comfortable commuting for the role's in-office days.

Placeholder: your current city isn't in the folder. Your other prep says California and the Bay Area. Replace the brackets before you submit.

## 9. Describe a conflict or tense moment with a teammate or stakeholder. What did you do to resolve it, and what was the outcome?

A senior engineer on a partner team pushed back hard on every change we proposed to a shared tracing schema. Our evaluation platform needed new fields on the traces, the meetings were getting tense, and we were close to escalating to our managers.

Instead of arguing the design again in a group meeting, I set up a one-to-one and asked what they were actually worried about, and I listened more than I talked. Their team had been burned before by a schema change that broke their dashboards without warning and cost them a weekend. So the real problem was trust, not the design.

I proposed two things. Every schema change would ship with a compatibility window, where old and new fields both work for one release. And their team would own a contract test in our CI, so any change that broke their dashboards would fail our build instead of their weekend.

They agreed, and the change shipped a week later with no breakage. After that they became one of the strongest reviewers of our schema changes, and we still work closely together. What I took from it is that hard pushback usually has a reasonable concern behind it, and finding that concern is faster than winning the argument.

From Behavioral Questions Q29 (filled in earlier, so confirm it).
