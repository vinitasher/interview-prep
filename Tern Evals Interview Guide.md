# Tern Evals Interview Guide

_Interview preparation for Tern Evals. The live, editable version is a Claude Doc; this copy is kept with the code so they stay in step._

## How to use this doc

This is the evals companion to the Tern interview guide. Each answer starts with the decision, names the trade-off, points to where it lives in the code (`src/tern/evals/`), and says what you'd change. Answers are in the first person. Rehearse them out loud, then put them in your own words.

### The 60-second pitch

> Tern Evals is a shared evaluation platform for agents, built into the Tern repo as a Python library and a CLI called `tern-eval`. Before it, every agent team tested its own way: a folder of prompts, a script, and someone eyeballing answers before a release, so a prompt change could break a flow and nobody knew until users did. Tern Evals gives every team the same four things. A versioned run contract, so any agent, Tern or not, is scored from the same record. A catalog of reusable evaluators, deterministic first. LLM judges that must agree with human labels before they can block a merge. And a config-driven runner that gates CI against a baseline and writes a report ready to post on the PR. A team adopts it with one `evals.yaml`, one [JSONL](https://jsonlines.org/) dataset and no harness code.

### Three stories to anchor answers on

1. **The silent-zero story.** An earlier toolkit scored a missing field as 0.0, so an agent that simply didn't report tool calls looked like it had regressed. In Tern Evals every evaluator declares the record fields it reads, preflight fails before any case runs when a target can't fill one, and a score is a number or *not applicable* with a reason, never a silent zero.
2. **The judge-you-can't-trust story.** LLM judges were added because they were easy, then argued about because nobody knew if they agreed with people. Here a judge is a versioned prompt plus a schema, and `tern-eval calibrate` measures it against human labels with [Cohen's kappa](https://en.wikipedia.org/wiki/Cohen%27s_kappa). Below 0.6 it is report-only and cannot gate. Change the prompt or the model and the card goes stale.
3. **The bottleneck story.** A central eval service with its own queue, workers and UI became the thing every team waited on, and it was costly for a small team to run. Tern Evals is a library each team runs in its own repo and CI, storing results in the store Tern already has. A service can come later if demand appears.

### STAR answers

The questions interviewers ask most also have a **[STAR](https://en.wikipedia.org/wiki/Situation,_task,_action,_result) version** (Situation, Task, Action, Result) with a diagram you can sketch on a whiteboard. Aim for about two minutes: S and T in 20 seconds, A in about a minute, R in 20 seconds, then stop and let them dig in. Action is most of the answer: what *you* did, as decisions with their trade-offs. Before you use a story, check every "I" against what you actually did, and keep internal numbers out unless you're cleared to share them.

Search for "STAR version". Tern runtime STAR answers are in [interview-guide.md](Tern%20Interview%20Guide.md).

### Ground rules for every answer

- It's a clean-room portfolio project: patterns from earlier eval systems, written fresh, with no previous employer's code, names or internal numbers.
- Speak in kinds of improvement ("a missing field now fails at preflight instead of reading as a regression"), not metrics you can't share.
- Be straight about the limits: it hasn't been run against live models yet, and no judge in the example has a calibration card yet.
- When you don't know, say which record field, score or report would answer it.

## Hiring manager questions

These test judgement, scope and how you work with people. Keep each to about two minutes: context, decision, trade-off, outcome.

### Why build an eval platform instead of using Langfuse, LangSmith, Ragas or DeepEval?

_Links: [Ragas](https://docs.ragas.io/), [DeepEval](https://github.com/confident-ai/deepeval)_

I use them, I just don't let them own the contract. Tracing platforms are good at storing traces and showing dashboards, and Tern Evals exports to them. Metric libraries are good at individual scores. What none of them gave me was the part teams kept getting wrong: one record that every agent fills the same way, a rule that a missing field is an error rather than a zero, judges that have to prove agreement before they gate, and a CI gate against a baseline that a team sets up with one config file. Those are platform decisions, not metrics, so I built that layer and kept the tools underneath swappable.

### What problem does it solve, in one sentence?

It lets any agent team find out, before a change ships, whether the agent still does the right things, using checks that are cheap, comparable across agents, and trusted.

### Why a library and CLI rather than a hosted service?

Because I've seen the hosted version become the bottleneck. A central service needs a queue, workers, a UI and an on-call, and every team waits behind every other team's nightly run. A library runs in each team's own CI with their own keys, scales with the number of teams for free, and has nothing to keep alive. The trade-off is that there's no cross-team dashboard out of the box. I left the seam for that: results go to a shared store and an exporter interface, so a dashboard or service can be added later on top of data that is already uniform.

#### STAR version

_STAR answer to "Tell me about a time you disagreed with an approach and changed it.", about two minutes, with a diagram to sketch._

**Situation.** An earlier evaluation setup was a central service with its own queue, workers, caches and UI. It gave a cross-team view, but every team waited behind other teams' runs, changing an evaluator needed a ticket, and it was costly for a small team to run.

**Task.** Keep results comparable across teams without the bottleneck.

**Action.**
- Laid out three options: scale the service, let teams keep their scripts, or ship a library plus CLI with a shared contract.
- Argued that comparability comes from the shared contract (run record, evaluator catalog, report schema), not from a central runner.
- Chose the library; covered the lost dashboard with a stable `report.json` schema and an exporter seam, and kept a shared store for a dashboard later.

**Result.** Adoption stopped depending on the platform team's capacity, and no team waited on another. Lesson: centralize the contract, not the compute.

```mermaid
flowchart LR
    a["Team A CI: tern-eval"] --> st[("Shared store")]
    b["Team B CI: tern-eval"] --> st
    c["Team C CI: tern-eval"] --> st
    con["Shared contract, evaluators, report schema"] -.-> a & b & c
    st --> dash["Dashboard later, if needed"]
```

*Teams run evals themselves; the shared contract keeps results comparable.*

### How did you decide what to build first?

The contract first, then deterministic evaluators, then judges. The run contract is the one thing that's expensive to change once teams depend on it, so it went into the design doc with a version number before any evaluator. Deterministic checks came next because they catch most agent regressions (wrong tool, wrong arguments, wrong route, over budget) with no cost or variance. Judges came last, and only with calibration, because a judge without agreement data makes noise that people learn to ignore.

### What trade-offs are you proudest of?

Two. Not applicable as a real score: it's more code everywhere (aggregates drop it, gates on an empty metric fail), but it removed the most common false alarm in the old toolkit. And judges can't gate until calibrated: teams can't flip on a judge and block merges on day one, which slows them down, but it means a red build always means something.

### Tell me about a difficult trade-off you made.

Faithfulness scoring. A single grounded or ungrounded verdict is cheap, one call and one number, but when it fails a reviewer has to reread the whole answer to find out why, and the verdict flips on borderline answers. Per-claim scoring splits the answer into claims and labels each supported, unsupported or generic, so the score is supported over total minus generic and the report lists the exact sentence that failed. It costs more tokens and a more complex schema. I took it because a judge result people can act on in ten seconds gets used, and one they have to investigate gets muted.

### How do you get teams to adopt it?

Make adoption cheaper than keeping their own scripts. `tern-eval init` writes a config, a smoke dataset and a hermetic test. Datasets are plain JSONL that product people can edit. The first suite is deterministic only, so there are no keys or cost on day one. The Markdown report drops straight into a PR comment, which is where engineers already look. And `capture` turns a bad production answer into a draft case in one command, so the dataset grows from real failures.

#### STAR version

_STAR answer to "How did you get other teams to adopt something you built?", about two minutes, with a diagram to sketch._

**Situation.** Every agent team tested its own way: a folder of prompts, a script and someone eyeballing answers before release. A prompt change could break a flow and nobody knew until users did.

**Task.** Get many teams onto one evaluation platform without a mandate.

**Action.**
- Made adoption cheaper than the workaround: one config file, one JSONL dataset, no harness code.
- Started teams on deterministic checks only, so day one had no keys and no cost.
- Put results where engineers already look: a Markdown report on the PR.
- Made shared evaluators better than home-grown ones, so upgrading was the easy path.

**Result.** More than 10 teams moved onto one platform because it was easier than keeping their own scripts, and regressions were caught before release. Lesson: a platform earns adoption by being easier than the workaround.

```mermaid
flowchart LR
    before["Each team: prompts folder + script + eyeballing"] --> init["tern-eval init: config, smoke set, test"]
    init --> det["Deterministic suite, no keys"]
    det --> pr["Report posted on the PR"]
    pr --> judges["Add calibrated judges later"]
```

*Each step is cheaper than what the team had before.*

### How do you know it works?

The platform tests itself the same way: a scripted model drives a real Tern agent through the runner, a fixed judge exercises the judge path, and the store tests run on [SQLite](https://www.sqlite.org/about.html) and [Postgres](https://www.postgresql.org/about/). Beyond tests, the question is whether a red gate means a real problem. That's why calibration cards exist, and why I'd track how often a failing gate is overridden: if teams override it a lot, the check is wrong, not the team.

### Tell me about a failure.

A small one from building it. My first baseline was "the latest passing run for this dataset". When I compared an older run, that picked a run from *after* it, so the deltas were backwards and looked like a regression. A test caught it only intermittently, because it depended on timing. The fix was to define the baseline as the latest passing run that started *before* the current one, and to make every comparison name the run it used. The lesson I'd say out loud: a baseline is a contract about time, so write it down as one, and treat a flaky test as a real bug until proven otherwise.

#### STAR version

_STAR answer to "Tell me about a mistake or failure.", about two minutes, with a diagram to sketch._

**Situation.** In an earlier eval toolkit, an evaluator that couldn't find a field scored it 0.0. An agent that simply didn't report tool calls looked exactly like one that called the wrong tools.

**Task.** Own the false alarms and stop them for good.

**Action.**
- Admitted the design flaw: we'd treated "missing" and "bad" as the same number, and teams chased regressions that were really reporting gaps.
- Made the run record a versioned contract and had every evaluator declare the fields it reads.
- Added preflight: before any case runs, the runner checks the first record and fails with the evaluator and the missing field.
- Made *not applicable* a real score: left out of averages, but a gate on a metric with no scores fails.

**Result.** A contract gap became one clear error instead of a column of zeros, and trust in the dashboard came back. Lesson: a missing signal must never look like a bad one.

```mermaid
flowchart LR
    rec["First run record"] --> pre{"Every field an evaluator needs present?"}
    pre -- no --> err["Fail fast: evaluator + missing field"]
    pre -- yes --> score["Score: number or not applicable"]
    score --> gate{"Metric has any scores?"}
    gate -- no --> fail["Gate fails"]
    gate -- yes --> thr["Compare to threshold"]
```

*Missing data is an error up front, never a silent zero.*

### Where would you take it next?

Calibrate the example judges against a labelled set run on real models, add pairwise comparison for A/B prompt changes, a pytest plugin so cases run as tests, and a small read-only dashboard over the shared store once more than a few teams use it.

## Deep dive: the run contract and the evaluator catalog

### Walk me through the architecture.

Three parts that never see each other: targets, evaluators and the runner between them. A target runs one case against an agent and produces a `RunRecord`. Evaluators read only the record and return scores. The runner owns everything else: loading cases, preflight, concurrency, judges, storage, baselines, the gate and reports. Because evaluators only know the record, the same `tool_selection` check scores an in-process Tern agent and a remote agent over HTTP identically.

```mermaid
flowchart TB
    cli["tern-eval CLI<br/><small>init, check, list, run, compare, split, capture, calibrate, online</small>"]
    subgraph inputs["Team repo"]
      cfg["evals.yaml<br/><small>config.py: targets, datasets, suites, thresholds</small>"]
      cases["JSONL cases<br/><small>cases.py: input, expect, constraints</small>"]
      jdir["evals/judges<br/><small>prompt overrides, labels, calibration cards</small>"]
    end
    subgraph core["tern.evals"]
      runner["Runner<br/><small>runner.py: preflight, concurrency, gate</small>"]
      targets["Targets<br/><small>targets.py: Tern, HTTP SSE, A2A, stored records</small>"]
      record@{ shape: h-cyl, label: "RunRecord v1 (record.py)" }
      evaluators["Evaluators<br/><small>evaluators.py: 14 deterministic</small>"]
      judges["Judges<br/><small>judges.py: 6 LLM judges, calibration, kappa</small>"]
      prompts["Prompt assets<br/><small>prompts/: versioned, hashed</small>"]
      scores["Scores<br/><small>scores.py: 0 to 1 or not applicable</small>"]
    end
    store[("EvalStore<br/><small>store.py: eval_runs, eval_case_results, eval_scores</small>")]
    reports["Reports<br/><small>report.py: report.json, report.md, baseline deltas</small>"]
    exporters["Exporters<br/><small>exporters.py: OpenTelemetry</small>"]
    judge_model["Judge model<br/><small>Anthropic or OpenAI</small>"]

    cli --> cfg
    cli --> runner
    cfg --> runner
    cases --> runner
    runner --> targets --> record
    record --> evaluators --> scores
    record --> judges --> scores
    prompts --> judges
    jdir --> judges
    judges --> judge_model
    scores --> runner
    runner --> store
    runner --> reports
    runner --> exporters
    store -- "baseline run" --> reports
```

### What is the run contract, and why version it?

`RunRecord` is a frozen [Pydantic](https://docs.pydantic.dev/latest/) model with `contract_version: 1`: `final_text`, `outcome`, `turns`, `tool_calls` (name, args, output, error, status), `grounding` (the text the answer may cite, tagged by source), `route`, `usage`, `duration_millis`, `fingerprint`, `example` (the case echoed back), `trace_id` and `started_at_millis`. It's versioned because it's the API between every agent team and every evaluator. Adding an optional field is free; changing one bumps the major, and readers reject a major they don't know instead of guessing.

### Why should the agent emit the record instead of the eval tool parsing its responses?

Because parsing responses is how the legacy service broke every time an agent changed its output format. The agent (or its target adapter) knows what it did; the eval tool can only guess from text. Tern agents build the record from their own event stream, which already carries tool calls and grounding. HTTP and [A2A](https://github.com/a2aproject/A2A) agents are translated once, in the target, never inside an evaluator.

### What is preflight?

Each evaluator declares the record fields it reads, for example `tool_selection` reads `tool_calls`. Before scoring a dataset, the runner checks the first record: if a case expects something (say `tools: [search_hotels]`) and the target can't report that field, the run stops with the evaluator's name and the missing field. If no case uses that evaluator, it's skipped and listed in the report. A contract gap becomes one clear error instead of a column of zeros.

### Why is "not applicable" a score?

A score is a number from 0 to 1, or no value with a reason. Not applicable is dropped from means, so an answer that legitimately used no tools isn't punished by a faithfulness judge. But a gate on a metric with no scores at all fails, so a misconfigured check can't pass by producing nothing. Exceptions inside an evaluator become not applicable with the error text, so one broken check never sinks a run.

### How is the catalog organized?

14 deterministic evaluators and 6 judges, each tagged on three axes: category (quality, correctness, agentic, safety), reference (does the case need an expected answer) and method (deterministic, heuristic or judge). A team picks by question: "does it call the right tools" is agentic, reference-based and deterministic. Suites bundle them: `core` is all deterministic, `nightly` adds the judges a team chooses.

### Give me some examples of deterministic checks.

`tool_selection` supports expressions like `search && !book`. `tool_args` does a partial match on arguments, so a case only states what matters. `trajectory_efficiency` compares call count to an optimal count and penalizes too few calls twice as hard as extra ones, because a skipped step is worse than a wasted one. `constraint_adherence` checks numeric limits like a price cap against both the answer and the tool calls. `latency_budget` and `token_budget` turn cost into a test. Tool version suffixes (`search_v2`) are stripped everywhere except `should_not_call`, where a version matters.

### Why deterministic first?

Most agent regressions are behavioural: it stopped calling search, passed the wrong city, took the wrong route, or blew its budget. Those are caught exactly, for free, with no variance and an explanation anyone can read. Judges sit on top of that floor for things only language can judge: correctness against a reference, relevance, completeness, tone, safe refusals.

## Deep dive: LLM judges and calibration

### How is a judge built?

A `JudgeSpec` names a prompt file, a JSON schema the reply must match, and how the reply becomes scores: a numeric field, a verdict mapped to a number (pass 1.0, partial 0.5), or a custom function. Extra dimensions let one call produce several scores. Adding a judge is a spec and a prompt file, not a new class. Judges run through Tern's own raw HTTP providers, so Anthropic and OpenAI work with no extra SDK, and a team can plug in its own provider with a `module:function` path in `evals.yaml`.

### What happens when the judge returns garbage?

The reply is validated against the schema. On failure it's retried once with the validation error shown to the model. A second failure is not applicable with the reason, never a guessed number. Guessing would put noise into exactly the metric people are trying to trust.

### How do you trust an LLM judge?

I don't, until it agrees with people. Each judge has a small human-labelled set. `tern-eval calibrate faithfulness` runs the judge over it and writes a card with accuracy, [precision](https://en.wikipedia.org/wiki/Precision_and_recall), recall and [F1](https://en.wikipedia.org/wiki/F-score) for the failure label, plus Cohen's kappa. Kappa of 0.6 or more and the judge can gate. Below that it's report-only: its scores show in the report but the gate ignores it, and `tern-eval check` warns about it.

#### STAR version

_STAR answer to "How do you trust an LLM judge?", about two minutes, with a diagram to sketch._

**Situation.** Teams switched on LLM judges, and within weeks the scores were argued about instead of used: verdicts flipped between runs, prompt edits silently changed history, and "ungrounded" didn't say which sentence.

**Task.** Make judge scores a measurement people act on.

**Action.**
- Every judge is a versioned prompt file plus a JSON schema; each score records the prompt hash, schema hash and model.
- Replies are validated, retried once with the error, and otherwise marked not applicable, never guessed.
- `tern-eval calibrate` runs the judge on human labels and writes a card with precision, recall and Cohen's kappa. Below 0.6 the judge is report-only; a prompt or model change makes the card stale.
- Faithfulness is scored per claim: supported over total minus generic, listing the unsupported sentence.

**Result.** A red build from a judge means a calibrated judge disagreed, and the report points at the sentence. Lesson: a judge is a measuring instrument, so calibrate and version it.

```mermaid
flowchart LR
    p["Versioned prompt + schema"] --> j["Validated JSON, retry once"]
    j --> c["Per-claim labels"]
    lab[("Human-labelled set")] --> card["Calibration card: kappa"]
    card -- "kappa >= 0.6" --> gate["Allowed to gate"]
    card -- "below 0.6 or stale" --> rep["Report-only"]
    c --> gate
```

*A judge earns the right to gate by agreeing with people.*

### Why Cohen's kappa rather than accuracy?

Accuracy is flattering when labels are skewed. If 90% of answers are fine, a judge that always says "fine" is 90% accurate and useless. Kappa corrects for the agreement you'd get by chance, so that judge scores near zero. I also report precision and recall on the failure label, because for a gate what matters is whether it catches real failures without crying wolf.

### What makes a calibration card stale?

The card stores the prompt hash, schema hash and judge model it was measured with. Edit the prompt, change the schema or move the model, and the card no longer matches, so the judge drops back to report-only until it's recalibrated. Every stored score also records those hashes, so two runs are only compared when their judges match.

### Explain faithfulness scoring.

The judge splits the answer into claims and labels each one supported, unsupported or generic against the grounding (tool outputs and retrieved text). The score is supported divided by total minus generic, so pleasantries don't count either way, and an all-generic answer scores 1.0. No grounding at all is not applicable, so an answer that rightly used no tools isn't punished. The unsupported claims are listed in the result, so a reviewer sees the exact sentence.

### What is the diagnostic judge?

One call that returns a pass or fail verdict plus tagged issues, each with a severity and a confidence. Six dimensions (grounding, tool use, task completion, communication, reflection, safety) start at 1.0 and lose severity times confidence per issue: low 0.1, medium 0.3, high 0.6, with a floor of 0. It's the cheapest way to get a broad health read on a nightly run and a list of what went wrong, and the taxonomy and penalties are config.

### How do you control judge cost?

Judges are off unless the suite or the `--judges` flag turns them on, deterministic checks run first, and there's a per-run concurrency limit. Nightly runs on the held-out split use judges; the per-PR gate is deterministic only. Online scoring re-scores stored production runs, so the agent is never re-run just to judge it.

### What are the known weaknesses of LLM judges, and how do you handle them?

Position and verbosity bias, self-preference when judging the same model family, and drift when the provider updates a model alias. I handle them with schemas and rubrics that score specific things rather than "quality", per-claim scoring, recording the exact model, recalibration on any change, and a different model family for the judge than the agent where possible.

## Deep dive: gating, baselines, datasets and the loop

### How does the CI gate work?

`tern-eval run --dataset smoke --gate` runs every case, scores it, and checks each threshold in `evals.yaml` (for example `tool_selection: 0.9`, plus the special `pass_rate`). If any gating threshold fails it exits non-zero and the build goes red. Three rules keep it honest: a metric with no scores fails rather than passing by default, an uncalibrated judge's threshold is report-only, and the report names the cases and the checks that broke.

#### STAR version

_STAR answer to "How do evals gate CI without crying wolf?", about two minutes, with a diagram to sketch._

**Situation.** Gates that fire on noise get overridden, and once people override a gate it stops protecting anything. Missing fields, flaky judges and moving baselines were the usual causes.

**Task.** A CI gate where red always means a real problem.

**Action.**
- Per-PR gates run deterministic checks only; judges run nightly on a held-out split.
- Thresholds live in `evals.yaml` next to the dataset, so changing one shows up in the PR.
- A metric with no scores fails, and an uncalibrated judge's threshold is report-only.
- The baseline is the latest passing run that started before this one, and every comparison names it.
- A seeded dev and validate split stops teams tuning against the set they report on.

**Result.** Gates are cheap, stable and explainable, and the report names the case and check that broke. Lesson: a gate is only as good as people's willingness to believe it.

```mermaid
flowchart LR
    pr["PR"] --> run["tern-eval run --gate (dev split, deterministic)"]
    run --> cmp["Compare with baseline: latest passing earlier run"]
    cmp --> thr{"All gating thresholds met?"}
    thr -- yes --> merge["Merge: becomes the next baseline"]
    thr -- no --> fix["Report: which case, which check"]
    nightly["Nightly: validate split + calibrated judges"] --> rel["Release gate"]
```

*Deterministic per PR, judges nightly, baselines that never move backwards.*

### What's the baseline, exactly?

The latest passing run of the same dataset that started before the current one. Each run stores its config hash and git sha, so `tern-eval compare` shows per-metric deltas and says which run it compared against. You can pass `--baseline <run id>` to pin one, which is how you compare two prompt variants.

### What does a dataset look like?

JSONL, one case per line: an id, an input (or several turns), and expectations such as the tools it should call, arguments, a route, an outcome, words it must or must not contain, budgets, and an optional reference answer for judges. Plain JSONL on purpose: it diffs in a PR and product people can edit it without code.

### How do you avoid overfitting to your own eval set?

`tern-eval split` makes a seeded dev and validate split, 80/20 by default. You iterate on prompts against dev in the PR gate; validate runs nightly and before a release, and you don't tune against it. A benchmark you tune against stops measuring generalization, so the held-out set is the one that tells you the truth.

### How do multi-turn conversations work?

A case can list several turns. The target replays them on one session, in order, and records each turn's text and tool calls in `turns`, while the top-level fields describe the last turn. Running it in the runner, rather than leaving it to each team, removed a class of bugs where ad-hoc runs scored differently from scheduled ones because of method, not the agent.

### What is online scoring?

`tern-eval online --records runs.jsonl --since 24h` scores stored production run records with the judges, without re-running the agent. It finds what the dataset missed. With `--draft-to`, low-scoring runs become draft cases in a dataset for a person to review.

### How does a production failure become a test?

Capture closes the loop. `tern-eval capture --dataset smoke --prompt "..."` runs one prompt and appends a draft case with what the agent actually did. A person fixes the expectations to what it should have done and commits it. Next PR, that failure is a gate. The dataset grows from real traffic instead of from what engineers imagine users ask.

#### STAR version

_STAR answer to "How do production failures become tests?", about two minutes, with a diagram to sketch._

**Situation.** Datasets written by engineers reflect what engineers imagine users ask, so real failures kept slipping through.

**Task.** Grow the dataset from real traffic without re-running agents or adding manual toil.

**Action.**
- `tern-eval online` scores stored production records with judges, without re-running the agent.
- Low scores become draft cases with `--draft-to`; `tern-eval capture` turns a single bad answer into a draft in one command.
- A person fixes the expectations to what the agent should have done and commits the case.
- The next PR is gated on it.

**Result.** Each production failure becomes a permanent regression test, and the dataset tracks real usage. Lesson: close the loop, or your evals measure last quarter's product.

```mermaid
flowchart LR
    prod["Production"] --> store[("Stored run records")]
    store --> online["tern-eval online: judges, no re-run"]
    online --> draft["Draft cases"]
    draft --> review["Human review"]
    review --> data[("JSONL datasets in git")]
    data --> gate["Gate on the next PR"]
    gate --> prod
```

*Failures in production become reviewed cases that gate the next change.*

### Give an example where eval results changed a launch decision.

**How to tell these.** Each one is a walkthrough of how you make a launch call. Where a real event of yours matches, tell your real details as fact; otherwise present it as "here's how I run it", not as something that happened. Numbers are illustrative.

The pattern is the same every time: offline evals say ship, a scored canary or shadow run split by slice or severity says "not all of it", and the decision is a scoped launch, not a veto.

```mermaid
flowchart LR
    offline["Offline evals green<br/><small>CI gate passes</small>"] --> canary["Canary or shadow<br/><small>scored by calibrated judges</small>"]
    canary --> split{"Split by intent,<br/>slice or severity:<br/>any slice below bar?"}
    split -- "no" --> all["Ship to everyone"]
    split -- "yes" --> scoped["Scoped launch<br/><small>ship the rest on time, hold that slice</small>"]
    scoped --> fix["Fix the cause"]
    fix --> cases[("Failing answers<br/>become regression cases")]
    cases --> offline
```

**1. Model upgrade: the average hid one journey.**
- **Setup.** A newer, cheaper model is ready. CI is green on tool selection, routing and latency, and product wants it live this week.
- **Catch.** On a canary slice, a calibrated per-claim [faithfulness](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/) judge scores new and old side by side. Overall it's flat, but hotel-detail answers have about twice the unsupported claims: amenities the tool never returned, like a "rooftop pool". The judge's calibration card is current, so the team acts instead of arguing.
- **Decision.** Ship everything except hotel details on time; keep that journey on the old model. The model was filling gaps from its own knowledge, so the instruction now says "not listed". The failing answers join the gate, and hotel details ship a week later.
- **Line to land.** "An average hides the slice that hurts users. A trusted judge is what lets you hold one slice and ship the rest on time."

**2. Prompt change: the "helpful" prompt that skipped a tool.**
- **Setup.** A prompt edit makes answers warmer and more detailed. In side-by-side review, people prefer it.
- **Catch.** Quality judges are green, but the deterministic `tool_selection` check drops on multi-city trips: the longer prompt nudges the agent to answer availability from memory instead of calling the tool.
- **Decision.** Hold the change, because a nicer answer with stale availability is worse than a plain one. Tone rules move after tool calls, multi-city cases join the gate, and it ships two days later.
- **Line to land.** "A preference score said people liked it. A trajectory check said it was wrong."

**3. New journey: cut scope, keep the date.**
- **Setup.** A new "plan my weekend" journey has a marketing date. The eval set was written before the build, and its pass rate is the acceptance bar agreed with product.
- **Catch.** Two weeks out, single-city trips pass. Trips with a flight miss the bar, because flight changes are where the agent gets times wrong.
- **Decision.** Launch single-city on the date and keep flight trips behind a flag until they pass. Marketing keeps its date; flights follow when the gate is green.
- **Line to land.** "The eval set turned 'is it ready?' into 'which part is ready?'"

**4. Hardware program: one critical miss stops a rollout.** (From the hardware-development proposal; the product is fictional.)
- **Setup.** A test-triage agent for a scooter program has run in shadow for six weeks. It matches engineers' root causes on most failures, and the team wants it drafting change requests for real.
- **Catch.** The severity gate shows one critical miss: a brake-test failure it blamed on the test rig, which was really a bad batch of brake pads.
- **Decision.** Live for non-safety triage only. The miss becomes a replay case, and brake and battery scope reopens after a shadow period with 100% recall on critical cases.
- **Line to land.** "The average said ready. The gate said not for brakes, so we launched where it was safe."

### Walk me through the whole loop.

A change opens a PR, the deterministic suite gates it against the baseline, and a merge makes the run a new baseline. Production runs are stored; the daily online job judges a sample; low scores become draft cases; a person reviews them and commits; and they gate the next change.

```mermaid
flowchart LR
    pr["Agent change in a PR"] --> gate["tern-eval run --gate: core suite"]
    data[("JSONL datasets in git")] --> gate
    gate -- "below threshold" --> pr
    gate -- "passes" --> merge["Merge: run becomes a baseline"]
    merge --> prod["Production"]
    prod --> store[("Stored run records")]
    store --> online["tern-eval online: judges, no re-run"]
    online --> draft["Draft cases"]
    draft --> review["Human review"]
    review --> data
```

*Failures in production become reviewed cases that gate the next change.*

### What runs when?

Every PR touching evals runs `check` and a hermetic test with no network. The deterministic gate runs on the dev split per PR. The nightly suite with judges runs on the validate split, and blocks releases only. Online scoring runs daily and never blocks; it opens draft cases. Calibration runs when a judge's prompt or model changes.

## Deep dive: targets, storage, reports and the Python choices

### How do you evaluate an agent that isn't built on Tern?

Through a target. There are four. `tern` runs an agent in process and builds the record from its event stream. `http` posts to an agent's chat endpoint and reads its [SSE](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events) stream, in either Tern's frames or [AG-UI](https://docs.ag-ui.com/introduction), mapping events to the record. `a2a` sends the case as an A2A task and maps messages and artifacts. `records` scores records that already exist, which is what online scoring uses. Each target says which fields it can fill, and preflight uses that, so an A2A agent that doesn't share its tool calls gets a clear error on `tool_selection` rather than zeros.

#### STAR version

_STAR answer to "How do you score agents built on different frameworks the same way?", about two minutes, with a diagram to sketch._

**Situation.** The legacy eval service parsed each agent's responses, so it broke whenever an agent changed its output format, and scores weren't comparable across agents.

**Task.** One way to score any agent, Tern or not, with no evaluator knowing how the agent was built.

**Action.**
- Defined a versioned run contract, `RunRecord` v1: final text, outcome, turns, tool calls with arguments and status, grounding, route, usage, timing, fingerprint, and the case echoed back.
- Put translation at the edge in targets: in-process Tern from its event stream, HTTP over SSE (Tern frames or AG-UI), A2A, and stored records.
- Evaluators read only the record, so a new protocol is one new target and the whole catalog works on it.
- Each target says which fields it can fill, and preflight uses that.

**Result.** The same `tool_selection` check scores an in-process agent and a remote one identically. Lesson: the agent should emit what it did, not have the eval tool guess from text.

```mermaid
flowchart LR
    t1["Tern in process"] --> rec["RunRecord v1"]
    t2["HTTP: SSE or AG-UI"] --> rec
    t3["A2A agent"] --> rec
    t4["Stored records"] --> rec
    rec --> ev["Evaluators: read only the record"]
    ev --> scores["Scores: number or not applicable"]
```

*Targets translate once; evaluators never see the agent.*

### Why are targets and evaluators kept apart?

So translation happens once. If evaluators knew about HTTP formats, every new agent protocol would touch every evaluator. With the record in between, a new protocol is one new target, and the whole catalog works on it immediately.

### Where do results go?

Into Tern's existing store, SQLite by default and Postgres when `TERN_DATABASE_URL` is set, in three tables: `eval_runs` (dataset, config hash, git sha, start time, status), `eval_case_results` (the record as JSON, pass or fail) and `eval_scores` (metric, value or null, comment, judge prompt hash). Baselines and comparisons are queries over those. Reusing the runtime's store meant no new infrastructure for a team.

### What's in a report?

Every run writes `report.json` with a stable schema (`tern-eval-report/1`) for machines, and `report.md` for people: pass and fail list, a per-metric table with deltas against the baseline, and the worst cases with their comments. The Markdown is made to be posted as a PR comment.

### How does it connect to tracing tools?

Through a `ResultExporter` interface. The built-in one writes [OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/) spans, so scores land next to the agent's own traces, linked by `trace_id`. A [Langfuse](https://langfuse.com/docs) or [LangSmith](https://docs.langchain.com/langsmith/) exporter is the same interface. I didn't rebuild their dashboards; I made sure the data going to them is uniform.

### Why Python for an eval platform?

The eval ecosystem, the model SDKs, notebooks and data tooling are in Python, and so are most people who write eval cases. Tern started in [Kotlin](https://kotlinlang.org/docs/home.html), and I ported both the runtime and the evals so the platform and the agents it tests share one language and one record type. Pydantic gives the run contract validation and a JSON schema for free; [asyncio](https://docs.python.org/3/library/asyncio.html) gives cheap concurrency across cases and judges; [mypy](https://mypy.readthedocs.io/en/stable/) in strict mode and [ruff](https://docs.astral.sh/ruff/) keep it honest.

### How do you test the eval platform itself?

With no network and no keys. A keyword-scripted model drives a real Tern agent, so runner, targets and evaluators are tested end to end. A fixed judge returns canned JSON to test schema validation, retries and calibration maths. The HTTP and A2A targets run against real local servers. Store tests run on SQLite and on Postgres in CI. And CI runs `tern-eval check` on the example config, so a broken config fails the build.

## System design prompt: an eval platform for many agent teams

*"Design an evaluation platform that twenty agent teams can use. Agents are built on different frameworks."* Use this as a 30 to 45 minute whiteboard. Drive it in this order.

1. **Clarify.** Who writes cases (engineers, product, support)? What blocks a merge versus what only reports? Are agents reachable in process, over HTTP, or only through logs? What's the budget for judge calls?
2. **Name the contract first.** One versioned run record that every agent fills: final text, outcome, tool calls with arguments and status, grounding, route, usage, timing, fingerprint, and the case echoed back. Everything else depends on it, so it's the decision to get right first.
3. **Adapters at the edge.** One target per protocol translates into the record. Evaluators never parse agent output.
4. **Evaluators in layers.** Deterministic checks gate every PR. Judges run nightly and gate only after calibration against human labels. Missing data is an error at preflight, and not applicable is never a zero.
5. **Run and compare.** A config-driven runner with concurrency, per-case timeouts, a baseline (latest passing earlier run) and a gate. Store runs, cases and scores so comparisons are queries.
6. **Close the loop.** Score sampled production records offline, turn low scores into draft cases, review, commit.
7. **Then scale.** Start as a library in each team's CI. Add a shared store and dashboard when teams need cross-agent views, and a hosted runner only if teams are blocked on running evals themselves.

```mermaid
flowchart LR
    config["evals.yaml + JSONL, in each team's repo"] --> runner["Runner: preflight, concurrency, gate, baseline"]
    runner -- "run case" --> targets["Targets: Tern in process, HTTP (SSE or AG-UI), A2A, stored records"]
    targets --> record["RunRecord v1: tools, grounding, route, usage, case echo"]
    record --> evaluators["Evaluators: deterministic first, judges if calibrated"]
    evaluators -- "scores" --> runner
    runner --> store[("Store: SQLite or Postgres")]
    store --> reports["Reports + exporters: PR comment, OTel"]
```

*The runner is the only part that knows both sides; targets and evaluators meet only at the record.*

**Follow-ups to expect.** How do you version datasets? (In git, next to the agent, with the config hash stored on each run.) How do you handle non-determinism? (Pin the model and temperature for gating, keep thresholds below 1.0 where variance is real, and repeat flaky cases rather than lowering the bar.) How do you compare two prompts? (Same dataset, `--baseline` pinned to the other run, per-metric deltas; pairwise judging is next on the roadmap.)

### STAR version

_STAR answer to "Design an evaluation platform for twenty agent teams.", about two minutes, with a diagram to sketch._

**Situation.** Twenty teams, different agent frameworks, a central eval service that became a bottleneck, and no shared definition of a good run.

**Task.** A platform every team adopts, whose results compare across teams and over time.

**Action.**
- Clarify first: who writes cases, what blocks a merge, how agents are reachable, the judge budget.
- Name the contract: one versioned run record, filled by adapters at the edge.
- Layer the evaluators: deterministic checks gate PRs; judges gate only after calibration; missing data fails at preflight.
- Run and compare in each team's CI with a config-driven runner, storing runs, cases and scores so baselines are queries.
- Close the loop with online scoring and capture; add a shared dashboard and a hosted runner only when teams need them.

**Result.** Comparability comes from the shared contract, and adoption scales with the teams, not with a central fleet. Lesson: centralize the contract, not the compute.

```mermaid
flowchart LR
    config["evals.yaml + JSONL in each team's repo"] --> runner["Runner: preflight, concurrency, gate, baseline"]
    runner -- "run case" --> targets["Targets: Tern, HTTP, A2A, records"]
    targets --> record["RunRecord v1"]
    record --> evaluators["Evaluators: deterministic, then calibrated judges"]
    evaluators -- "scores" --> runner
    runner --> store[("Store: SQLite or Postgres")]
    store --> reports["Reports + exporters: PR comment, OTel"]
```

*The runner is the only part that knows both sides; targets and evaluators meet at the record.*

## Curveballs and follow-ups

### "Isn't a 0.9 threshold arbitrary?"

Yes, at first. A threshold starts as a judgement call from the current baseline and tightens as the agent improves. What isn't arbitrary is the rules around it: thresholds live in config next to the dataset, changes to them show up in the PR, and an empty metric fails rather than passing.

### "How do you handle non-determinism in the agent?"

Pin the model and temperature for gating runs, write expectations about behaviour (tools, arguments, route) rather than exact wording, use partial argument matching, and keep a pass rate below 100% where real variance exists. If a case is flaky, I look at why before lowering a bar, because flakiness is often a real ambiguity in the prompt.

### "Couldn't the agent overfit to the evals?"

It can if you tune against everything. That's why there's a held-out validate split you don't tune on, why production records are scored online, and why new cases come from captured real failures rather than from the people writing the prompt.

### "What if the human labels are wrong?"

Then the judge is calibrated to the wrong thing. Labels need two reviewers on disagreements and a short written rubric, and a judge with low kappa is a prompt to look at the labels as well as the judge. Low agreement between two humans means the rubric is the problem.

### "Why not just use an LLM to write the test cases?"

It's fine for drafts and for broadening coverage, but generated cases reflect what the model thinks users ask. I'd rather seed from captured production failures and have a person own the expectations. Generated cases go through the same review as captured ones.

### "How would you evaluate safety?"

A safety category in the catalog: `should_not_call` for tools that must never run on certain inputs, `not_contains` for leaks, and the `appropriate_refusal` judge for whether the agent declined what it should and helped with what it should. Red-team datasets are just another dataset with stricter thresholds.

### "What's missing before you'd call it production-ready?"

A live run against real models with calibrated judges, a pairwise comparison mode, a pytest plugin, sampling controls for online scoring at volume, and a cross-team view over the shared store. Saying this yourself reads as ownership.

### What not to say

- Don't quote internal metrics or name a previous employer's systems. Describe the problem in general terms.
- Don't claim judges are reliable in general. Say they are trusted only after calibration, and only for the dimension they were calibrated on.
- Don't present [LLM-as-judge](https://arxiv.org/abs/2306.05685) as the core. The core is the contract and the deterministic floor; judges sit on top.
