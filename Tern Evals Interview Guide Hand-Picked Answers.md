# Tern Evals Interview Guide Hand-Picked Answers

_Hand-picked evals stories for the questions interviewers ask most. The live, editable version is a Claude Doc; this copy is kept with the code._

## How to use this doc

These are the evals stories for the questions interviewers ask most, the companion to the Tern hand-picked answers. Each is told as situation, why it was hard, what I did, result, then a bridge to Tern Evals. Before you use them, check every "I" against what you actually did, and say results as kinds of improvement unless the number is one you're cleared to share.

| Story | Lead with it for | Also works for |
| --- | --- | --- |
| B: The judge nobody trusted | Hardest technical challenge | [LLM-as-judge](https://arxiv.org/abs/2306.05685), quality measurement, ML rigor, influencing without authority |
| A: Library, not a service | A difficult trade-off you made | Platform strategy, build vs buy, scaling adoption, cost |

They pair well. B is about making a score *trustworthy*; A is about making scoring *cheap enough that every team actually does it*. If someone asks what principle guides your platform work, tie them together: a platform earns adoption by being easier than the workaround, and keeps it by never giving a signal people learn to ignore.

## Tell me about the evaluation platform

**The two-liner.** At Expedia I led the AI evaluation platform that more than 10 agent teams adopted. Before it, each team tested its own way, so a prompt change could break a flow and nobody knew until users did. Tern Evals is how I'd build it today: one run record every agent fills, shared evaluators that are deterministic first, LLM judges that must prove they agree with people before they can block a merge, and a CI gate a team sets up with one config file.

**What breaks without it.** Each of these hit us or another agent team, and each one is a default in Tern Evals:

| Without it | What Tern Evals does instead |
| --- | --- |
| Every team has its own prompts folder and script, and someone eyeballs answers before release | One [JSONL](https://jsonlines.org/) dataset format and `tern-eval run --gate` in CI, with a report posted on the PR |
| The eval tool parses each agent's responses and breaks when the format changes | Agents emit a versioned `RunRecord`; adapters translate HTTP and [A2A](https://github.com/a2aproject/A2A) once, never inside an evaluator |
| A missing field scores 0.0 and looks like a regression | Evaluators declare the fields they read, preflight fails loudly, and "not applicable" is a real score |
| An LLM judge is switched on and blocks merges, and nobody knows if it agrees with people | Judges are versioned prompts with schemas; they gate only after [Cohen's kappa](https://en.wikipedia.org/wiki/Cohen%27s_kappa) of 0.6 against human labels |
| A central eval service becomes the queue every team waits on | A library plus CLI that each team runs in its own CI, storing results in a store it already has |
| Comparisons drift because ad-hoc and scheduled runs work differently | Multi-turn replay, case echo and baselines live in the runner, not in each team's script |

**How it works.** A team writes `evals.yaml` and a JSONL dataset. The runner sends each case to a target (an in-process Tern agent, an HTTP agent over [SSE](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events), an A2A agent, or stored production records) and gets back a run record: answer, tool calls, grounding, route, usage, timing and the case echoed back. Deterministic evaluators score it first; judges run nightly. Scores go to [SQLite](https://www.sqlite.org/about.html) or [Postgres](https://www.postgresql.org/about/), the run is compared with the last passing run, and the gate decides. Production records are judged daily without re-running the agent, and bad answers become draft cases a person reviews.

**Impact.** At Expedia, the win was adoption: more than 10 teams moved onto one platform because onboarding was a dataset and a config, not code, and it was easier than keeping their own scripts. Regressions were caught before release instead of by users. Say the rest in kinds of improvement: a red build now means something, and "is the new prompt better?" is a per-metric table rather than an argument.

**If they ask what's not done yet in Tern Evals,** say it plainly: it hasn't been run against live models yet, the example judges have labels but no calibration cards, and pairwise comparison and a pytest plugin are next.

## Hardest technical challenge you encountered, and how you solved it

**The judge-nobody-trusted story.** Tell it as situation, why it was hard, what I did, result, then bridge to Tern Evals.

**Situation.** Deterministic checks told us whether an agent called the right tools, but not whether the answer was any good: grounded in the tool results, correct, complete, the right tone. LLM judges were the obvious answer, and teams added them quickly. Within weeks the scores were being argued about instead of used. The same answer could pass on Monday and fail on Thursday. Someone would edit a judge prompt to fix one case, and every historical score silently meant something else. When a judge said "ungrounded", the engineer had to reread the whole answer to find out why. Teams started overriding red builds, and once people learn to ignore a signal, it's gone.

**Why it was hard.** It wasn't a prompt-quality problem. It was a measurement problem, and no single fix covered it. We had no ground truth to say whether a judge was right. Judge prompts weren't versioned, so scores from different weeks weren't comparable. The output was free text parsed by regex, so a chatty reply became a wrong number. And the score was one verdict per answer, which is hard to act on and flips on borderline cases.

**What I did.**

- Made every judge a versioned asset: a prompt file plus a JSON schema the reply must match. Every score stores the prompt hash, schema hash and judge model, so two runs are only compared when their judges match.
- Validated output instead of parsing it. A reply that fails the schema is retried once with the error; a second failure is *not applicable*, never a guessed number.
- Added calibration. Each judge gets a small human-labelled set, and a calibrate command reports accuracy, [precision](https://en.wikipedia.org/wiki/Precision_and_recall) and recall on the failure label, and Cohen's kappa. Kappa of 0.6 or more and the judge may gate. Below that it's report-only. Editing the prompt or changing the model makes the card stale until it's recalibrated.
- Changed faithfulness from one verdict to per-claim scoring: split the answer into claims, label each supported, unsupported or generic, and score supported over total minus generic. The report lists the exact unsupported sentence.
- Kept judges on top of a deterministic floor: per-PR gates are deterministic; judges run nightly and on sampled production traffic.

**Result.** Judges went from a number people argued with to a signal they acted on. A red build from a judge meant a calibrated judge disagreed, and the report pointed at the sentence. Prompt edits stopped silently rewriting history. Say it in kinds of improvement like these, not numbers.

**Bridge to Tern Evals.** `JudgeSpec` names the prompt and schema files under `evals/judges/`. `tern-eval calibrate faithfulness` writes the judge card with kappa. The gate refuses an uncalibrated judge, and `tern-eval check` warns about it. Faithfulness is per claim, and the diagnostic judge returns tagged issues with severity and confidence.

**Lesson to say out loud:** an LLM judge is a measuring instrument, so calibrate it, version it, and don't let it gate until it agrees with people.

**Why kappa, if they push.** Accuracy flatters a judge when most answers are fine: a judge that always says "fine" is 90% accurate on a set that's 90% fine, and useless. Kappa corrects for chance agreement, so that judge scores near zero.

**Example to walk through.** The agent answers: "The Lisbon Riverside Hotel is $180 a night, has a rooftop pool, and is a five-minute walk from the metro." The hotel tool returned the price and the metro distance, but nothing about a pool. Before: the judge says "ungrounded" on Monday, "grounded" on Thursday after someone tweaked its prompt, and the engineer can't tell which sentence it objected to. After: the judge returns three claims, two supported and one unsupported ("rooftop pool"), so faithfulness is 2 of 3, about 0.67, below the 0.85 threshold, and the report names the pool sentence. The judge's card shows kappa above 0.6 for this prompt hash, so the failure is trusted. (The hotel and numbers are illustrative.)

```mermaid
flowchart LR
    subgraph before["Before: a judge nobody trusted"]
      direction TB
      p1["Unversioned prompt"] --> j1["Free-text reply, regex parsed"]
      j1 --> v1["One verdict: ungrounded"]
      v1 -.- o1["Argued about, then overridden"]
    end
    subgraph after["After: a calibrated instrument"]
      direction TB
      p2["Versioned prompt + schema"] --> j2["Validated JSON, retry once"]
      j2 --> c2["Per-claim labels: 2 of 3 supported"]
      lab[("Human-labelled set")] --> card["Calibration card: kappa"]
      card -- "kappa >= 0.6" --> g2["Allowed to gate"]
      c2 --> g2
    end
    before ==> after
```

*A judge earns the right to gate by agreeing with people, and stays honest by being versioned.*

## Tell me about a difficult trade-off you made

**The library-not-a-service story.** It's a real tension, not a bug, which is what this question is after. Tell it as the tension, the options, the decision, then the result.

**The tension.** An earlier evaluation setup was a centralized service: its own queue, workers, caches and UI. It gave leadership one place to look and a cross-team view of quality, which was genuinely valuable. But every agent team's runs went through the same queue, so a team waited behind other teams' nightly suites. Changing an evaluator meant a request to the platform team. And it was expensive to run and keep alive for a small team. Centralizing gave us visibility, and cost us speed and adoption.

**The options.** Keep the service and scale it: more workers, a priority queue, a bigger team. That keeps the dashboard but makes the platform team the bottleneck forever. Let every team keep its own scripts: fast for each team, but no shared contract, so nothing is comparable and every team rebuilds the same evaluators. Or ship the platform as a library and a CLI that each team runs in its own CI, with a shared contract and shared evaluators, and push results to a common store.

**The decision.** Library plus CLI. A team adopts it with one `evals.yaml` and a JSONL dataset; runs happen in their CI with their own keys; there's nothing central to queue behind or keep alive. What makes results comparable isn't a central runner, it's the shared parts: the versioned run record, the evaluator catalog and the report schema. Results go to a SQL store and an exporter interface, so a cross-team dashboard can be built later on data that is already uniform.

**What I gave up, and how I covered it.** No dashboard out of the box, and less central control over what teams run. I covered the first with `report.json` (a stable schema any dashboard can read) and the exporter seam, and the second with shared suites and thresholds in config, so the default path is the right one.

**Result.** Adoption stopped depending on the platform team's capacity: onboarding was a dataset and a config, not a ticket. That's what got the platform to more than 10 teams. Evaluators improved once and every team got them on the next upgrade. Say it in kinds of improvement: no team waits on another team's runs, and the cost of running evals scales with the teams using it, not with a central fleet.

**Bridge to Tern Evals.** `tern.evals` is a Python package with the `tern-eval` CLI; there's no service. Runs, case results and scores go to the same SQLite or Postgres store Tern already uses. `ResultExporter` pushes scores to [OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/) today and to [Langfuse](https://langfuse.com/docs) or [LangSmith](https://docs.langchain.com/langsmith/) through the same interface.

**Lesson to say out loud:** centralize the contract, not the compute.

```mermaid
flowchart LR
    subgraph before["Before: central eval service"]
      direction TB
      t1["Team A"] --> q@{ shape: h-cyl, label: "Shared queue" }
      t2["Team B"] --> q
      t3["Team C"] --> q
      q --> w["Central workers"]
      w -.- s1["Teams wait; changes need a ticket"]
    end
    subgraph after["After: library plus CLI"]
      direction TB
      a["Team A CI: tern-eval"] --> st[("Shared store")]
      b["Team B CI: tern-eval"] --> st
      c["Team C CI: tern-eval"] --> st
      con["Shared contract, evaluators, report schema"] -.-> a & b & c
      st --> dash["Dashboard later, if needed"]
    end
    before ==> after
```

*Teams run evals themselves; what they share is the contract, so the results still line up.*

## What would you have done differently if you started now?

Three things, each now a rule in Tern Evals.

- **Version the contract on day one.** We let the eval tool read whatever fields an agent happened to send, so a missing field scored 0.0 and looked like a regression. I'd start with a versioned run record, have every evaluator declare the fields it reads, and fail at preflight when a target can't provide one.
- **Calibrate before gating, not after the arguments.** We turned judges on first and measured agreement only once people stopped trusting them. I'd require a small labelled set and a calibration card before a judge can block anything.
- **Split the dataset from the start.** Teams tuned prompts against the same cases they reported on, so scores rose without the agent getting better. A seeded dev and held-out split (`tern-eval split`) keeps one set honest.

## What's a lesson you learned and built into the platform?

**A missing signal must never look like a bad one.** In the old toolkit, "the agent didn't report tool calls" and "the agent called the wrong tools" produced the same 0.0. Teams chased regressions that were really gaps in what an agent reported, and after a few false alarms they stopped trusting the dashboard. In Tern Evals a score is a number or *not applicable* with a reason. Not applicable is left out of averages, a gate on a metric with no scores fails rather than passing, and preflight names the missing field before any case runs. The bridge: `Score` with `value=None`, `RecordField` declarations on each evaluator, and `PreflightError`.
