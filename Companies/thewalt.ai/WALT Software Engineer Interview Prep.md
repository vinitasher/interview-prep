# WALT Software Engineer Interview Prep

Vinit Asher • Prepared November 24, 2026 • Company: WALT AI Inc. ([thewalt.ai](https://www.thewalt.ai/)), "a crew of AI agents that builds, operates, and evolves your entire data platform." Round type not stated, so this guide covers a mix of coding, system design, project deep dive, behavioral and a founder conversation. Anything marked ASSUMPTION is an educated guess, not a fact from WALT. **Contents**

1.  [The short version](#short)
2.  [What WALT is and how it works](#company)
3.  [What the interviews probably look like](#format)
4.  [Opening answers (read aloud)](#opening)
5.  [How your experience maps to WALT](#map)
6.  [Project deep dive answers](#deep)
7.  [WALT technical questions with answers](#tech)
8.  [System design: the Reasoner agent](#design)
9.  [Coding problems with Java solutions](#coding)
10. [SQL you should be able to write cold](#sql)
11. [Behavioral and startup-fit answers](#behav)
12. [Founder round](#founder)
13. [Questions to ask](#ask)
14. [Day-of plan](#day)
15. [Sources](#sources)

## The short version

- **WALT sells an "autonomous data engineer":** five agents (Ingestor, Transformer, Reasoner, Operator, Governor) that build and run a company's data platform on top of tools like **Snowflake, dbt, Airflow and Tableau**.
- **Their core technical bet is neuro-symbolic:** "We don't use LLMs to generate SQL." The LLM interprets the question; a deterministic engine (a **data context graph** called ReasonBase, **logic models**, and an **AST SQL compiler**) builds the query. Answers are graded nightly against business logic. Learn these words and use them.
- **Your pitch in one line:** "I've spent the last few years making LLM systems correct, not just impressive: a model-centred tool-selection workflow for Expedia's trip-planning agents, and an evaluation platform that gates releases for more than ten agents. WALT's architecture, where the model decides intent and deterministic code does the rest, is exactly how I build."
- **Interview process (from WALT's own job post for a sister role):** resume deep dive plus system design, then a technical deep dive with the India and US teams, then a founder round. Expect a coding round too for a software engineer title. ASSUMPTION
- **If you only have an hour:** read [how WALT works](#company), say the [opening answers](#opening) aloud, practise the [Reasoner design](#design), and write [the AST compiler](#c-ast) and [fanout check](#c-fanout) once from memory.
- **Language:** WALT's posts ask for **Python and SQL**. Ask the recruiter if Java is fine for coding. If it must be Python, the solutions below translate line for line. ASSUMPTION that the SWE role uses Python on the backend.

## What WALT is and how it works

### Facts from their site and job posts

| Topic                           | What we know                                                                                                                                                                                                                                                                                                                                                                                   |
|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Product                         | "WALT is a crew of autonomous data engineering agents that help you build and run your entire data platform." Billed as the "world's first Autonomous Data Engineer."                                                                                                                                                                                                                          |
| The five agents                 | **Ingestor**: discovers, connects and ingests data from any source. **Transformer**: cleans and reshapes raw data into "context-ready data models." **Reasoner**: analytics and BI, "available as an MCP" so other agents and apps can query it. **Operator**: monitors and fixes data quality and pipeline issues. **Governor**: enforces policy and compliance and evolves the architecture. |
| ReasonBase (Data Context Graph) | Builds an ontology, knowledge graph and semantic layer from your sources and existing BI tools, harvesting KPIs and canonicalizing business vocabulary. It holds context about the data, not the data itself; data stays in your warehouse or lake. Each department and user can have its own view ("visibility" means one thing to a CFO and another to marketing). Accessible via MCP.       |
| Query engine                    | LLM interprets; it does not write SQL. Deterministic parts: the context graph, **logic models** (time-over-time, cohort analysis, **fanout-protected joins**, multigrain models) and an **AST SQL compiler** that builds SQL clause by clause.                                                                                                                                                 |
| Entity resolution               | Embeddings over low-cardinality values, so "Boondocs" resolves to the exact stored value, which is then used as an exact filter.                                                                                                                                                                                                                                                               |
| Caching and evaluation          | Similar questions are served from a semantic cache. Nightly "Evaluation-Driven Reinforcement Learning" grades answers against business logic; accuracy improves "not through retraining."                                                                                                                                                                                                      |
| Claims                          | 95% query accuracy across enterprise datasets, 40%+ faster report creation at a \$4B agency, 8 weeks from zero to a production platform. Industries: financial services, retail, ad agencies. (Their numbers, not independently verified.)                                                                                                                                                     |
| Team                            | 11 to 50 people. "Built by ex-Apple data engineers," serial entrepreneurs, "backed by world-class investors" (not named). Listed in Santa Clara, with engineering roles in Bangalore. Founders are not named on the pages read; look them up on LinkedIn before the founder round.                                                                                                             |
| Values                          | "WALT Is Not Software" (your graph, pipelines and tribal knowledge stay with you), "No Vendor Lock-In," "We Enhance, Not Replace," "Built for Value, Not Compute."                                                                                                                                                                                                                             |
| Open roles seen                 | Senior Software Engineer (AI & Data), Backend Engineer, Forward Deployment Engineer (Bangalore, in office). FDE post asks for Python, SQL, Snowflake / BigQuery / Databricks, dbt, schemas, metrics, lineage, data quality.                                                                                                                                                                    |

### Likely architecture underneath ASSUMPTION

- **Backend:** Python services (FastAPI-style), an LLM gateway with structured outputs, an agent orchestration layer, and an MCP server in front of the Reasoner.
- **Context graph store:** a graph or relational store holding entities, metrics, joins with cardinality, grains and synonyms, plus a vector index for entity values and question similarity.
- **Execution:** queries pushed down to the customer's Snowflake (and probably BigQuery or Databricks) using the customer's credentials; data never copied into WALT.
- **Deployment:** enterprise customers in financial services will push for single-tenant or in-VPC deployment. Expect questions about multi-tenancy and isolation.
- **Evaluation:** a golden set of question-to-answer pairs per customer, run nightly, comparing result sets, not SQL text.

## What the interviews probably look like

| Round                                          | Source                      | What to expect and how to win it                                                                                                                                                                                                                     |
|------------------------------------------------|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Recruiter or hiring manager screen             | ASSUMPTION                  | Background, why WALT, location and visa, compensation. Use the 60-second intro and "Why WALT."                                                                                                                                                       |
| Round 1: resume deep dive + system design      | WALT FDE job post           | One project end to end, then a design. Most likely design prompts: "Design a natural-language-to-analytics system," "Design a data quality monitor," "Design an agent that builds a dbt model from a request." Lead with correctness and evaluation. |
| Coding                                         | ASSUMPTION for an SWE title | 45 to 60 minutes, practical rather than puzzle: parsing, graphs (DAGs, lineage), caching, string matching, maybe SQL. Talk through tests out loud.                                                                                                   |
| Round 2: technical deep dive (India + US team) | WALT FDE job post           | Grilling on LLM reliability, evaluation, semantic layers, SQL correctness traps (fanout, grain, nulls, time zones), and production debugging.                                                                                                        |
| Round 3: founder round                         | WALT FDE job post           | Motivation, ownership, comfort with ambiguity and customers, startup pace, why leave a big company. See [founder round](#founder).                                                                                                                   |

ASSUMPTION on level: at a 11 to 50 person company the "Senior Software Engineer" title is the top IC rung, so your Principal background fits, but say "I want to build" more than "I want to lead."

## Opening answers (read aloud)

### Tell me about yourself (60 seconds)

Most recently, I was a Principal Software Engineer at Expedia, where I led architecture and development across our agentic AI and engineering platforms.

My role spanned setting technical strategy, designing scalable distributed systems, staying hands-on in the code, and driving alignment across multiple engineering and product teams.

One of my major initiatives was building a suite of AI agents across Expedia, Hotels.com and Vrbo, covering trip planning, search and customer service. Together, those agents contributed over 50 million dollars in top-line impact and 15 million dollars in cost savings.

Beyond customer-facing products, a big part of my role was building reusable foundations. For example, I led the AI evaluation platform that's now used by more than 10 engineering teams to test and ship agents with confidence.

What I enjoy most is spotting problems that several teams are solving on their own, and turning them into platform capabilities that speed everyone up while making systems more reliable and consistent. That's why WALT caught my attention: you've designed the product so the model never gets to be wrong about the SQL.

### Why WALT?

Two reasons: the problem and the architecture.

The problem is that every company I've worked at has the same gap. The business asks a question, and it waits days for a data engineer, and then two dashboards disagree because "active customer" is defined two ways. An agent that builds and runs the data platform, and holds the business vocabulary in one place, goes after that gap directly.

The architecture is what convinced me. Most text-to-SQL products let the model write SQL and hope. You've said plainly, "We don't use LLMs to generate SQL." The LLM interprets intent, and a context graph, logic models and an AST compiler produce the query. That's the same principle I applied at Expedia: let the model choose, let deterministic code decide whether it's allowed and how it runs, and grade everything with an evaluation loop. I'd be building the thing I already believe in.

Likely follow-up: "What do you know about our product?" Say: five agents, Ingestor, Transformer, Reasoner, Operator and Governor; ReasonBase is the data context graph; the Reasoner is exposed over MCP; nightly evaluation improves accuracy without retraining. "The part I'd want to understand first is where the 5% of wrong answers come from today."

### Why leave Expedia for a small startup?

Expedia gave me scale and a lot of production lessons, but at a large company the AI system is one feature among many and decisions move slowly. At WALT the AI system is the product, and one engineer's decisions show up in a customer's numbers the same week. I've built the foundation I set out to build at Expedia, the agent patterns and the evaluation platform are running and owned by other teams now, so this is the right time to bring those lessons somewhere they matter more.

Follow-up: "Are you OK with no process and a lot of ambiguity?" Say: "Yes. My best work at Expedia started without a spec: nobody asked for a shared evaluation platform, I saw five teams solving the same problem badly and built it. I'd rather have ambiguity and ownership than a clear ticket I don't own."

### What are you looking for?

Hands-on ownership of a hard, product-critical AI problem, close to customers. I want to write the core code, not just review designs, and I want a short line between what I ship and a number a customer cares about, like accuracy of answers or time to a report. WALT checks both.

## How your experience maps to WALT

| WALT need                                     | Your story                                                                                       | Line to say                                                                                     |
|-----------------------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| LLM interprets, deterministic engine executes | Expedia trip-planning agents: model-centred tool selection with typed validation                 | "The model picks the tool; code checks the arguments and runs it."                              |
| Nightly evaluation, 95% accuracy              | Expedia AI Evaluation Platform: golden sets, LLM judges, baseline vs candidate gates, 10+ agents | "I built the system that decides if an AI release is safe to ship."                             |
| Entity resolution ("Boondocs")                | Oracle Digital Assistant: intents, entities, value lists and fuzzy matching                      | "I spent years on intent and entity resolution before LLMs made it fashionable."                |
| Governor: policy, compliance                  | Expedia Configuration Service: versioned config, validation, rollout and audit                   | "Versioned definitions with validation and audit, the same shape as a governed semantic layer." |
| Operator: detect and fix issues               | Lost feedback writes incident; Observability Standardization; Conversation Debugger              | "I find silent data loss before customers do, and I build the tools that make it findable."     |
| Consistent metric definitions                 | Portfolio health dashboard audit PERSONALIZE                                                     | "Two dashboards, two numbers, one definition fixed upstream."                                   |
| MCP and agent interop                         | Agent-to-agent handoffs in the trip-planning runtime                                             | "I've designed handoff contracts between agents; MCP is the same idea standardized."            |

## Project deep dive answers

### Walk me through the project you're proudest of (Evaluation Platform, about 3 minutes)

**Situation.** At Expedia we had several AI agent teams, trip planning, itinerary, customer service, and every team judged quality differently. Some used spreadsheets of hand-graded conversations, some used ad hoc LLM prompts as judges, and nobody could say with evidence whether a new prompt or model was better than the last one. Releases were gut feel.

**Task.** I took on building one shared way to evaluate agents, good enough that teams would choose it, and strict enough to gate releases.

**Action.** I made three main decisions. First, I built it as a **library first, not a central service**, so teams could run evaluations in their own CI and notebooks without waiting on a platform team; the shared parts, datasets and result storage, sat behind it. Second, I split evaluators into **deterministic checks**, things like "the dates in the itinerary match the request" or "the tool was called with valid arguments", and **LLM judges** for things like helpfulness. The judges were calibrated against human labels, and we tracked their agreement, so we knew when a judge itself drifted. Third, I made **multi-turn replay** a first-class feature, because agent failures usually show up on turn four, not turn one, and I added **baseline versus candidate gates**, so a release has to beat or match the current version on the metrics that matter. Then I proved it by migrating a production itinerary agent onto it myself, which flushed out the rough edges before other teams hit them.

**Result.** More than ten agents use it today, and release decisions are made from a comparison report instead of a demo. PERSONALIZE if you have a regression it caught, name it here.

**Why it matters for WALT.** Your nightly evaluation loop, grading answers against business logic, is the same pattern. I'd compare result sets rather than SQL text, keep deterministic checks ahead of judges, and make every customer's golden set grow from the questions their users actually ask.

Follow-ups: "How do you trust an LLM judge?" Calibrate on a few hundred human-labelled cases, measure agreement, pin the judge model and prompt version, and rerun calibration when either changes. "Why a library?" Adoption: teams adopt what runs in their own pipeline today; a service can come later for the shared state.

### Trip-planning agents: how did you make tool use reliable? (about 2 minutes)

When I joined, the original design was mostly deterministic routing. I implemented the move to a **model-centred tool-selection workflow**: the model sees typed tool descriptions and chooses which tool to call and with what arguments. But the model never executes anything directly. The runtime validates arguments against a schema, checks business rules, like the dates being in the future and the destination being one we can book, and only then calls the service. If validation fails, the error goes back to the model as an observation so it can correct itself, with a step limit so it can't loop.

To decide whether the new workflow was actually better, I built a **comparison pipeline on simulated conversations**: we replayed the same set of multi-turn conversations through both versions and compared task success, tool-call validity and latency before switching traffic.

The WALT parallel is direct. Your LLM fills in intent; the context graph and AST compiler are the validation and execution layer. The model can be wrong about wording, but it can't be wrong about a join.

### Oracle Digital Assistant: entity resolution (about 90 seconds)

At Oracle, I was an architect on Oracle Digital Assistant, an enterprise chatbot platform. Every conversation came down to two things: what does the user want, the intent, and which specific things are they talking about, the entities. Users never type values the way the database stores them, so we had value lists with synonyms, fuzzy matching, and a rule that when two values were close we asked the user instead of guessing. Guessing a wrong filter value is worse than asking, because the answer looks confident and is wrong.

That's exactly your "Boondocs" example. I'd resolve fuzzy input to an exact stored value, use it as an exact filter, and show the user which value I picked so they can correct it.

## WALT technical questions with answers

### Why not just let the LLM generate SQL?

Because SQL can be syntactically valid and semantically wrong, and nobody notices. The classic failures are a join that fans out and double counts revenue, a metric defined differently from finance's definition, a missing filter like "exclude test accounts", or a time window off by a time zone. An LLM writing raw SQL will make those mistakes some fraction of the time, and the result still looks like a confident number.

With a deterministic engine, the model only has to get the intent right: which metric, which dimensions, which filters, which time window. The definitions, join paths and grain come from the context graph, so they're the same every time. The space of possible mistakes shrinks from "anything in SQL" to "picked the wrong metric", which is easy to detect, easy to show the user, and easy to evaluate.

The trade-off is coverage: a question the logic models don't support can't be answered. I'd handle that with a clear "I can't answer that yet" plus logging, so those questions drive which logic model to build next.

### What is a semantic layer, and what goes into the context graph?

A semantic layer is the agreed meaning of the data, separate from its physical layout. For each **entity**, like customer or order, it records the table, the primary key and the grain. For each **metric**, like net revenue, the expression, the table it lives in, the filters that are always applied, and who owns the definition. For each **dimension**, the column, the allowed values and synonyms. And for each **relationship**, the join keys and the cardinality, one-to-many or many-to-one, which is what lets the compiler avoid fanout.

WALT goes further with an ontology and knowledge graph: business vocabulary per department, so "visibility" maps to a different metric for a CFO than for marketing. I'd version the whole graph, so every answer can say which version of each definition it used, and a change to a definition invalidates cached answers.

### What's a fanout, and how do you prevent it?

A fanout happens when you join a table to another table that has many rows per key, and then aggregate a measure from the first table. Orders joined to order items repeats each order's amount once per item, so SUM of amount is inflated. The query runs, and the number is wrong.

You prevent it by knowing the cardinality of every join, which the context graph stores, and by aggregating each measure at its own grain before joining. In practice the compiler detects that a measure's table sits on the "one" side of a one-to-many join in the query and rewrites it: aggregate in a CTE first, then join the aggregates. I wrote that check as a [coding problem below](#c-fanout).

### How do you measure "95% accuracy" honestly?

First, define accuracy as **result accuracy**, not SQL match: run the generated query and the reference query and compare the result sets, with tolerance for floating point and ordering. Two different SQL strings can both be right.

Second, the golden set has to look like real traffic. I'd seed it with the customer's existing dashboards and reports, then keep adding real user questions, especially the ones users rephrased or corrected, because those are the failures. Stratify by difficulty, simple aggregates, period-over-period, cohorts, multi-hop joins, and report accuracy per stratum, because 95% overall can hide 60% on the hard questions.

Third, track the "I don't know" rate separately. A system that refuses half the questions can be 99% accurate on the rest. The metric that matters is correct answers out of questions asked, with wrong answers weighted more heavily than refusals.

### Your site says accuracy improves nightly "not through retraining." How would you build that?

I'd treat it as learning in the context, not the weights. Every night, run the evaluation set and the day's real questions that got negative feedback. For each failure, classify the cause: entity not resolved, synonym missing, wrong metric chosen, unsupported logic model, or a data issue. Then the fix goes into the context graph or the prompt's examples: add the synonym, add a few-shot example of the right intent for that phrasing, or add a metric alias. Each change is a candidate that has to pass the full evaluation set before it's promoted, so fixing one question doesn't break ten others. That's the same baseline-versus-candidate gate I built at Expedia, applied to context instead of code.

### How would you design the MCP interface for the Reasoner?

I'd expose a small number of coarse tools, not raw SQL. Something like `ask_question`, which takes natural language and returns an answer with the metric definitions used, the SQL that ran, and a confidence; `list_metrics` and `describe_metric` so a calling agent can discover what's available; and `get_query_result` for paging large results. Every call carries the end user's identity, so the Governor's row-level security applies to agents the same way it applies to people. I'd also make answers cite a context-graph version, so a downstream agent can tell if two answers are comparable.

### Multi-tenancy and security: customers in financial services won't send you their data.

That's why WALT's design keeps data in the customer's warehouse. The context graph holds metadata, not rows. Queries are pushed down to the customer's Snowflake under a service role that the customer controls and can scope to read-only on specific schemas. For the LLM, I'd send schema metadata and the question, never raw rows, unless the customer opts in for things like summarizing results, and even then mask PII columns the Governor has tagged. For the strictest customers, run the whole engine in their VPC with their choice of model endpoint. Tenant isolation inside WALT's own systems is enforced by a tenant ID on every key, every cache entry and every vector index partition, tested with cross-tenant leak tests in CI.

### An answer was wrong in a customer's executive meeting. Walk me through what you do.

First, contain it: tell the customer quickly and plainly what was wrong and what the correct number is, and if it's a definition problem, pin the affected metric so the agent flags it rather than answering. Second, reproduce: every answer should be traceable, the question, the resolved intent, the context-graph version, the compiled SQL and the result, so I can replay it exactly. Third, find the layer that failed: intent, entity resolution, definition, logic model, or the data itself. Fourth, fix it at the right layer and add the question to the golden set so it can never silently regress. Fifth, look for siblings: which other questions used the same definition or join path, and were they wrong too. The Expedia version of this was the lost feedback writes, where the fix wasn't just the bug but making that class of silent loss visible.

### How should the Operator agent decide what it can fix on its own?

By risk tier. Read-only actions, like profiling a table or checking freshness, run freely. Reversible actions, like retrying a failed task or rerunning a dbt model, run automatically within limits. Actions that change data or cost real money, like a backfill, dropping a table or changing a schema, require a human approval with the proposed change, the expected impact and the rollback written out. Every action is logged with its reason. Over time, when a type of fix has been approved many times with no rollbacks, it can be promoted to automatic for that customer. That's how you earn trust with an agent that touches production.

## System design: the Reasoner agent

Prompt to practise

**"Design a system that lets business users ask questions in plain English and get correct answers from their Snowflake warehouse."** This is WALT's Reasoner. Use the [System Design Master Template](../../General%20Preparation/System%20Design%20Master%20Template.md) structure, and spend the most time on correctness and evaluation, because that's what they care about.

### 1. Clarify (say this)

"Before I design, a few questions. Who are the users, analysts or executives? Is it one warehouse per customer or several? Do we already have dashboards and a dbt project to learn definitions from? How fast must an answer be, a few seconds interactive or minutes for a report? And what's worse for this customer, a refusal or a wrong number? I'll assume executives and analysts, one Snowflake per customer with dbt, interactive answers under ten seconds, and that a wrong number is much worse than a refusal."

### 2. Requirements

- Functional: ask a question, get a number or table plus an explanation of the definitions used; follow-up questions in context; clarifying questions when ambiguous; exposed over chat, Slack and MCP.
- Non-functional: correctness first, p95 latency under 10 seconds, data never leaves the customer's warehouse, per-user access control, full traceability of every answer, cost limits on warehouse spend.
- Scale ASSUMPTION: hundreds of customers, thousands of users each, maybe 50,000 questions a day across all tenants. The warehouse, not WALT, is the expensive part.

### 3. Architecture (walk it left to right)

1.  **Ingress:** chat, Slack, MCP. Authenticate the user, attach tenant and role.
2.  **Semantic cache:** embed the question, look up similar past questions for this tenant and context-graph version. A hit returns in milliseconds, re-run against fresh data if the answer's TTL has expired.
3.  **Intent parser (LLM):** temperature zero, structured output against the tenant's metric and dimension catalogue, with few-shot examples retrieved from similar past questions. Output is an `AnalyticsIntent`, not SQL.
4.  **Entity resolver:** vector index over low-cardinality values per column, plus synonyms from the context graph. Fuzzy text becomes an exact value; ties become a clarifying question.
5.  **Planner:** choose a logic model (simple aggregate, period-over-period, cohort, funnel) and pull join paths and grains from the context graph.
6.  **Compiler:** AST builder, fanout check, parameter binding, LIMIT and partition-pruning filters.
7.  **Governor:** row-level security predicates and PII masking injected into the AST, not appended as text.
8.  **Executor:** run on the customer's warehouse with a timeout, a cost check (EXPLAIN or a bytes-scanned estimate), and a result row cap.
9.  **Explainer (LLM):** writes the narrative from the result set only, quotes the metric definitions, and never invents numbers. A deterministic check confirms every number in the text appears in the result.
10. **Trace store and evaluation:** every step logged; nightly evaluation over the golden set and over negatively rated answers; candidate context changes gated against the baseline.

### 4. The key interface

    import java.util.*;

    // The contract between the LLM and the deterministic engine. The LLM fills this via structured output;
    // every field is checked against the tenant's context graph before anything touches the warehouse.
    record AnalyticsIntent(
        String metricId,                 // must exist in the context graph, e.g. "net_revenue"
        List<String> dimensionIds,       // e.g. ["region"]
        List<Filter> filters,            // values resolved to exact stored values first
        TimeWindow window,               // "last quarter" -> concrete dates using the tenant's fiscal calendar
        String logicModel,               // "simple_agg" | "period_over_period" | "cohort" | ...
        double confidence) {             // below a threshold -> ask a clarifying question instead
    }
    record Filter(String dimensionId, String op, String resolvedValue) {}
    record TimeWindow(String startDate, String endDateExclusive, String grain) {}

    interface ReasonerPipeline {
        AnalyticsIntent parse(String question, UserContext user);        // LLM, temperature 0, schema-constrained
        AnalyticsIntent resolveEntities(AnalyticsIntent raw);            // embedding index of low-cardinality values
        CompiledQuery compile(AnalyticsIntent intent, ContextGraph g);   // logic model + AST compiler, fanout-safe
        CompiledQuery applyPolicy(CompiledQuery q, UserContext user);    // row-level security, PII masking (Governor)
        ResultSet execute(CompiledQuery q);                              // customer's warehouse, timeout + cost guard
        Answer explain(ResultSet rs, AnalyticsIntent intent);            // LLM narrates; numbers come from rs only
    }
    // (UserContext, ContextGraph, CompiledQuery, ResultSet, Answer are domain types left out for brevity.)

### 5. Deep dives they will push on

- **Ambiguity:** "revenue" could be gross or net. If the context graph has a default for this user's department, use it and say so; otherwise ask. Confidence below a threshold always asks.
- **Follow-ups:** "and by region?" keeps the previous intent and edits one field. Store the last intent in conversation state; don't re-parse from scratch.
- **Freshness:** cache TTL tied to the source table's last load time, which the Operator knows.
- **Cost:** warehouse spend is the real bill. Cache, cap rows, require partition filters on huge tables, and route heavy questions to an async "report" path.
- **Failure modes:** LLM provider down, so fall back to a second model or serve cached answers only; warehouse slow, so time out with a partial answer and an offer to email the result.
- **Evaluation:** result-set comparison, accuracy by difficulty stratum, refusal rate, and time to answer. Nightly, with promotion gates.

### 6. Trade-offs to say out loud

- Deterministic engine versus raw text-to-SQL: **correctness and explainability** against **coverage**. Mitigate coverage by logging unsupported questions to prioritise new logic models.
- Per-tenant context graph versus shared: per-tenant is correct (definitions differ) but cold-starts slowly; seed it from dbt metadata and existing BI dashboards.
- Running in WALT's cloud versus customer VPC: faster iteration against stricter compliance. Offer both, with the same artefacts.

### Second design to have ready: the Operator (data quality agent)

"Monitor every pipeline for freshness, volume, schema changes and distribution drift; detect issues before dashboards break; diagnose with lineage; propose or apply fixes." Components: metadata collectors from Airflow, dbt and Snowflake's information schema; a checks engine (freshness SLA, row-count anomaly as in [the coding problem](#c-anomaly), null-rate and schema diff); lineage graph for blast radius ([DAG problem](#c-dag)); an agent that reads the failing check, logs and recent commits and writes a diagnosis; and the risk-tiered action policy from the [technical answers](#tech). Alerts go to the owner of the first broken upstream, not to everyone downstream.

## Coding problems with Java solutions

These are picked for WALT's domain. Each one is a realistic 30 to 45 minute problem. Say the "say this" line before you code, then test out loud with one normal case and one edge case.

### 1. Compile a query AST into safe SQL Most likely

**Say this:** "I'll model the query as a small AST of records, render it recursively, bind every literal as a parameter, allow-list functions and operators, and validate the GROUP BY. The LLM can only fill the AST; it can't inject SQL." Complexity: linear in the size of the AST.

    import java.util.*;

    // WALT says the LLM never writes SQL. The LLM fills in a structured intent,
    // and a deterministic compiler turns an AST into SQL. This is that compiler, small.
    // Java 21: sealed interfaces + pattern-matching switch.
    sealed interface Expr permits Col, Lit, Agg, Cmp, And {}
    record Col(String table, String column) implements Expr {}          // "orders"."amount"
    record Lit(Object value) implements Expr {}                         // becomes a bind parameter, never inlined
    record Agg(String fn, Col arg) implements Expr {}                   // SUM("orders"."amount")
    record Cmp(String op, Col left, Lit right) implements Expr {}       // "orders"."region" = ?
    record And(List<Expr> parts) implements Expr {}                     // a AND b AND c

    record Join(String table, Col leftKey, Col rightKey) {}             // INNER JOIN t ON l = r
    record Query(List<Expr> select, String from, List<Join> joins,
                 Expr where, List<Col> groupBy, int limit) {}

    final class SqlCompiler {
        // Allow-lists: anything the model proposes outside these is rejected, not "fixed".
        private static final Set<String> AGGS = Set.of("SUM", "COUNT", "AVG", "MIN", "MAX");
        private static final Set<String> OPS  = Set.of("=", "<>", "<", ">", "<=", ">=");
        private static final int MAX_LIMIT = 10_000;                     // cost guard on every query

        private final List<Object> params = new ArrayList<>();           // bind values, in order

        String compile(Query q) {
            validateGrouping(q);                                         // catch "SELECT region, SUM(x)" without GROUP BY
            StringBuilder sql = new StringBuilder("SELECT ");
            StringJoiner cols = new StringJoiner(", ");
            for (Expr e : q.select()) cols.add(render(e));
            sql.append(cols).append(" FROM ").append(ident(q.from()));
            for (Join j : q.joins()) {                                   // joins come from the context graph, not the LLM
                sql.append(" JOIN ").append(ident(j.table()))
                   .append(" ON ").append(render(j.leftKey())).append(" = ").append(render(j.rightKey()));
            }
            if (q.where() != null) sql.append(" WHERE ").append(render(q.where()));
            if (!q.groupBy().isEmpty()) {
                StringJoiner g = new StringJoiner(", ");
                for (Col c : q.groupBy()) g.add(render(c));
                sql.append(" GROUP BY ").append(g);
            }
            int limit = Math.min(Math.max(q.limit(), 1), MAX_LIMIT);     // clamp, so a bad intent can't scan forever
            return sql.append(" LIMIT ").append(limit).toString();
        }

        List<Object> params() { return List.copyOf(params); }            // hand these to a PreparedStatement

        private String render(Expr e) {
            return switch (e) {
                case Col c -> ident(c.table()) + "." + ident(c.column());
                case Lit l -> { params.add(l.value()); yield "?"; }      // values are bound, so no injection
                case Agg a -> {
                    String fn = a.fn().toUpperCase(Locale.ROOT);
                    if (!AGGS.contains(fn)) throw new IllegalArgumentException("aggregate not allowed: " + fn);
                    yield fn + "(" + render(a.arg()) + ")";
                }
                case Cmp c -> {
                    if (!OPS.contains(c.op())) throw new IllegalArgumentException("operator not allowed: " + c.op());
                    yield render(c.left()) + " " + c.op() + " " + render(c.right());
                }
                case And a -> {
                    StringJoiner s = new StringJoiner(" AND ", "(", ")");
                    for (Expr p : a.parts()) s.add(render(p));
                    yield s.toString();
                }
            };
        }

        // Every non-aggregated SELECT column must be in GROUP BY, otherwise the SQL is wrong or ambiguous.
        private static void validateGrouping(Query q) {
            boolean hasAgg = q.select().stream().anyMatch(e -> e instanceof Agg);
            if (!hasAgg) return;
            Set<Col> grouped = new HashSet<>(q.groupBy());               // records give us equals/hashCode for free
            for (Expr e : q.select()) {
                if (e instanceof Col c && !grouped.contains(c))
                    throw new IllegalArgumentException("column must be grouped: " + c);
            }
        }

        // Identifiers can't be bound as parameters, so we validate and quote them.
        private static String ident(String name) {
            if (!name.matches("[A-Za-z_][A-Za-z0-9_]{0,127}"))
                throw new IllegalArgumentException("bad identifier: " + name);
            return "\"" + name + "\"";
        }
    }

    // Usage: revenue by region for EMEA, last step before execution.
    // Query q = new Query(
    //     List.of(new Col("orders", "region"), new Agg("SUM", new Col("orders", "amount"))),
    //     "orders", List.of(),
    //     new Cmp("=", new Col("orders", "region"), new Lit("EMEA")),
    //     List.of(new Col("orders", "region")), 100);
    // -> SELECT "orders"."region", SUM("orders"."amount") FROM "orders"
    //    WHERE "orders"."region" = ? GROUP BY "orders"."region" LIMIT 100   params=[EMEA]

### 2. Detect join fanout before aggregating Most likely

**Say this:** "Joins form a graph with a cardinality on each edge. I'll BFS out from the measure's table over the tables in the query; once a path crosses a one-to-many edge, everything beyond it multiplies the measure." Complexity: O(V + E) over the joined tables.

    import java.util.*;

    // Fanout: SUM(orders.amount) joined to order_items (one order -> many items) double counts revenue.
    // WALT calls out "fanout-protected joins" as a logic model. This finds which joins fan out a measure.
    enum Rel { MANY_TO_ONE, ONE_TO_ONE, ONE_TO_MANY }       // relationship as seen from the "from" side

    record Edge(String from, String to, Rel rel) {}

    final class FanoutChecker {
        private final Map<String, List<Edge>> graph = new HashMap<>();

        void addJoin(String a, String b, Rel relFromA) {
            // Store both directions; the reverse of ONE_TO_MANY is MANY_TO_ONE and vice versa.
            graph.computeIfAbsent(a, k -> new ArrayList<>()).add(new Edge(a, b, relFromA));
            graph.computeIfAbsent(b, k -> new ArrayList<>()).add(new Edge(b, a, reverse(relFromA)));
        }

        // Returns the tables in the query that would multiply rows of the measure's table.
        // Walk outward from the measure table over only the tables the query uses.
        // Once any edge on the path is ONE_TO_MANY, every table beyond it is "fanned".
        Set<String> fannedTables(String measureTable, Set<String> queryTables) {
            Set<String> fanned = new LinkedHashSet<>();
            Deque<String[]> queue = new ArrayDeque<>();          // [table, "1" if path already fanned]
            Set<String> seen = new HashSet<>(Set.of(measureTable));
            queue.add(new String[]{measureTable, "0"});
            while (!queue.isEmpty()) {
                String[] cur = queue.poll();
                boolean pathFanned = cur[1].equals("1");
                for (Edge e : graph.getOrDefault(cur[0], List.of())) {
                    if (!queryTables.contains(e.to()) || !seen.add(e.to())) continue;  // only joined tables, once each
                    boolean fans = pathFanned || e.rel() == Rel.ONE_TO_MANY;
                    if (fans) fanned.add(e.to());
                    queue.add(new String[]{e.to(), fans ? "1" : "0"});
                }
            }
            return fanned;                                       // empty = safe to SUM directly
        }

        private static Rel reverse(Rel r) {
            return switch (r) {
                case MANY_TO_ONE -> Rel.ONE_TO_MANY;
                case ONE_TO_MANY -> Rel.MANY_TO_ONE;
                case ONE_TO_ONE -> Rel.ONE_TO_ONE;
            };
        }
    }

    // Fix when the set is non-empty: pre-aggregate the measure at its own grain in a CTE,
    // then join the CTE. Say this out loud: "aggregate before you fan out".
    // orders -> customers is MANY_TO_ONE (safe); orders -> order_items is ONE_TO_MANY (fans out).

### 3. Resolve fuzzy user values to exact stored values

**Say this:** "Normalize both sides, try exact, then edit distance scaled by length. If the best match is too weak, or the top two are too close, return nothing so the caller asks a clarifying question." Complexity: O(k · n · m) for k candidate values. Follow-up: for large value sets, prefilter with trigrams or an embedding index, then rerank with edit distance.

    import java.util.*;

    // Entity resolution: the user types "Boondocs", the column holds "Boondocks".
    // WALT uses embeddings over low-cardinality values; in a coding round, edit distance is the version you write.
    final class ValueResolver {
        record Match(String value, double score) {}

        private final Map<String, List<String>> valuesByColumn = new HashMap<>();   // "stores.name" -> distinct values

        void index(String column, Collection<String> distinctValues) {
            valuesByColumn.put(column, List.copyOf(distinctValues));                 // only low-cardinality columns are indexed
        }

        // Returns the best match, or empty if nothing is close enough or two candidates tie (ask the user instead).
        Optional<Match> resolve(String column, String userText, double minScore) {
            String q = normalize(userText);
            Match best = null, second = null;
            for (String v : valuesByColumn.getOrDefault(column, List.of())) {
                String n = normalize(v);
                if (n.equals(q)) return Optional.of(new Match(v, 1.0));             // exact after normalization: done
                double s = 1.0 - (double) levenshtein(q, n) / Math.max(q.length(), n.length());
                if (best == null || s > best.score()) { second = best; best = new Match(v, s); }
                else if (second == null || s > second.score()) second = new Match(v, s);
            }
            if (best == null || best.score() < minScore) return Optional.empty();    // too far: don't guess a filter
            if (second != null && best.score() - second.score() < 0.05) return Optional.empty();  // ambiguous: clarify
            return Optional.of(best);                                                // then applied as an EXACT filter
        }

        private static String normalize(String s) {
            return s.toLowerCase(Locale.ROOT).replaceAll("[^a-z0-9]", "");          // case and punctuation don't matter
        }

        // Classic DP with two rows: O(n*m) time, O(m) space.
        static int levenshtein(String a, String b) {
            int[] prev = new int[b.length() + 1], cur = new int[b.length() + 1];
            for (int j = 0; j <= b.length(); j++) prev[j] = j;                       // "" -> b[0..j] costs j inserts
            for (int i = 1; i <= a.length(); i++) {
                cur[0] = i;                                                          // a[0..i] -> "" costs i deletes
                for (int j = 1; j <= b.length(); j++) {
                    int sub = prev[j - 1] + (a.charAt(i - 1) == b.charAt(j - 1) ? 0 : 1);
                    cur[j] = Math.min(sub, Math.min(prev[j] + 1, cur[j - 1] + 1));   // substitute, delete, insert
                }
                int[] t = prev; prev = cur; cur = t;                                 // reuse arrays
            }
            return prev[b.length()];
        }
    }

### 4. LRU answer cache with TTL keyed on canonical intent

**Say this:** "Raw text is a bad cache key, so I'll key on the canonical intent with sorted dimensions and filters, plus tenant and context-graph version. LinkedHashMap in access order gives me LRU in a few lines; TTL handles stale data." Complexity: O(1) get and put. Follow-up: true semantic similarity means a vector lookup before this exact-key cache.

    import java.util.*;

    // Semantic cache: "revenue by region last quarter" and "last quarter's revenue per region"
    // should hit the same entry. Key on the canonical intent, not on the raw text.
    record Intent(String metric, List<String> dimensions, Map<String, String> filters, String timeRange) {
        String canonicalKey(String tenantId, long contextGraphVersion) {
            // Sort dimensions and filters so word order in the question doesn't matter.
            List<String> dims = new ArrayList<>(dimensions);
            Collections.sort(dims);
            return tenantId + "|v" + contextGraphVersion + "|" + metric + "|" + dims
                   + "|" + new TreeMap<>(filters) + "|" + timeRange;   // TreeMap = sorted filter keys
        }
    }

    final class AnswerCache<V> {
        private record Entry<V>(V value, long expiresAtMillis) {}

        private final int capacity;
        private final long ttlMillis;
        private final LinkedHashMap<String, Entry<V>> map;

        AnswerCache(int capacity, long ttlMillis) {
            this.capacity = capacity;
            this.ttlMillis = ttlMillis;
            // accessOrder=true turns LinkedHashMap into an LRU list; removeEldestEntry evicts when full.
            this.map = new LinkedHashMap<>(16, 0.75f, true) {
                @Override protected boolean removeEldestEntry(Map.Entry<String, Entry<V>> eldest) {
                    return size() > AnswerCache.this.capacity;
                }
            };
        }

        synchronized Optional<V> get(String key, long nowMillis) {
            Entry<V> e = map.get(key);                       // get() also moves the entry to most-recent
            if (e == null) return Optional.empty();
            if (nowMillis >= e.expiresAtMillis()) {          // stale: data in the warehouse may have changed
                map.remove(key);
                return Optional.empty();
            }
            return Optional.of(e.value());
        }

        synchronized void put(String key, V value, long nowMillis) {
            map.put(key, new Entry<>(value, nowMillis + ttlMillis));
        }
    }

    // Why the context-graph version is in the key: when someone redefines "active customer",
    // every cached answer that used the old definition must miss. Versioning beats hunting for keys to delete.

### 5. Schedule a pipeline DAG and find the blast radius

**Say this:** "Kahn's algorithm, processed level by level so each level can run in parallel. If I process fewer nodes than exist, there's a cycle. Blast radius is just reachability downstream." Complexity: O(V + E), plus sorting each wave for deterministic output.

    import java.util.*;

    // Pipeline scheduling (think Airflow / dbt DAG): run models in dependency order,
    // in parallel "waves", and refuse to run if there is a cycle.
    final class PipelineDag {
        private final Map<String, Set<String>> downstream = new HashMap<>();  // model -> models that depend on it
        private final Map<String, Integer> inDegree = new HashMap<>();        // model -> number of unmet upstreams

        void addModel(String m) {
            downstream.putIfAbsent(m, new LinkedHashSet<>());
            inDegree.putIfAbsent(m, 0);
        }

        void addDependency(String upstream, String model) {                   // model reads from upstream
            addModel(upstream); addModel(model);
            if (downstream.get(upstream).add(model)) inDegree.merge(model, 1, Integer::sum);  // ignore duplicate edges
        }

        // Kahn's algorithm, level by level. Each inner list can run in parallel.
        List<List<String>> waves() {
            Map<String, Integer> deg = new HashMap<>(inDegree);               // copy so the DAG is reusable
            List<String> ready = new ArrayList<>();
            deg.forEach((m, d) -> { if (d == 0) ready.add(m); });
            List<List<String>> waves = new ArrayList<>();
            int done = 0;
            while (!ready.isEmpty()) {
                Collections.sort(ready);                                      // deterministic output for tests
                waves.add(List.copyOf(ready));
                done += ready.size();
                List<String> next = new ArrayList<>();
                for (String m : ready)
                    for (String d : downstream.get(m))
                        if (deg.merge(d, -1, Integer::sum) == 0) next.add(d); // all upstreams finished
                ready.clear(); ready.addAll(next);
            }
            if (done != inDegree.size()) throw new IllegalStateException("cycle detected in pipeline");
            return waves;
        }

        // Lineage / blast radius: if a source breaks, which models (and dashboards) are affected?
        Set<String> impactedBy(String broken) {
            Set<String> seen = new LinkedHashSet<>();
            Deque<String> stack = new ArrayDeque<>(List.of(broken));
            while (!stack.isEmpty())
                for (String d : downstream.getOrDefault(stack.pop(), Set.of()))
                    if (seen.add(d)) stack.push(d);                           // visit each model once
            return seen;
        }
    }

### 6. Row-count anomaly detection on a stream of loads

**Say this:** "A rolling window with running sum and sum of squares gives O(1) mean and standard deviation per load. I flag anything beyond a z-score threshold, and I don't add anomalies to the baseline so one bad load doesn't hide the next." Complexity: O(1) per observation, O(window) memory.

    import java.util.*;

    // Data quality check (WALT's "Operator" agent): flag a table load whose row count is far from normal.
    // Rolling window of the last N loads; z-score against that window.
    final class RowCountMonitor {
        private final int window;
        private final double zThreshold;
        private final Deque<Long> recent = new ArrayDeque<>();
        private double sum = 0, sumSq = 0;               // running sums make each check O(1)

        RowCountMonitor(int window, double zThreshold) {
            this.window = window;
            this.zThreshold = zThreshold;
        }

        enum Verdict { WARMING_UP, OK, ANOMALY }

        Verdict observe(long rowCount) {
            Verdict v = Verdict.WARMING_UP;
            if (recent.size() == window) {               // only judge once we have a full baseline
                double mean = sum / window;
                double var = Math.max(0, sumSq / window - mean * mean);  // clamp tiny negative float error
                double std = Math.sqrt(var);
                if (std == 0) {
                    v = rowCount == (long) mean ? Verdict.OK : Verdict.ANOMALY;  // perfectly stable table
                } else {
                    v = Math.abs(rowCount - mean) / std > zThreshold ? Verdict.ANOMALY : Verdict.OK;
                }
            }
            if (v != Verdict.ANOMALY) add(rowCount);     // don't let a bad load poison the baseline
            return v;
        }

        private void add(long x) {
            recent.addLast(x); sum += x; sumSq += (double) x * x;
            if (recent.size() > window) {                // slide the window
                long old = recent.removeFirst();
                sum -= old; sumSq -= (double) old * old;
            }
        }
    }

    // Follow-ups to expect: weekly seasonality (compare to the same weekday), zero-row loads
    // (always an anomaly), and freshness (a load that never arrived is the most common failure).

### 7. A bounded agent loop with tool validation and approval

**Say this:** "The planner is the LLM. The runtime owns the step limit, unknown-tool handling, error-as-observation, and human approval for risky tools. That's how I'd make an Operator agent safe to point at production." This is a design-in-code question; they care about the guard rails more than the algorithm.

    import java.util.*;
    import java.util.function.Function;

    // A bounded agent loop: the model proposes a tool call, the runtime validates and executes it.
    // The point to make: the model decides WHAT to do; deterministic code decides IF it's allowed and HOW.
    record ToolCall(String tool, Map<String, String> args) {}
    record Step(ToolCall call, String observation) {}

    interface Planner {                                   // wraps the LLM; returns a call or a final answer
        Optional<ToolCall> next(String goal, List<Step> history);
        String finalAnswer(String goal, List<Step> history);
    }

    final class AgentRuntime {
        private final Map<String, Function<Map<String, String>, String>> tools = new HashMap<>();
        private final Set<String> needsApproval = new HashSet<>();   // e.g. "drop_table", "backfill"
        private final int maxSteps;

        AgentRuntime(int maxSteps) { this.maxSteps = maxSteps; }

        void register(String name, Function<Map<String, String>, String> fn, boolean risky) {
            tools.put(name, fn);
            if (risky) needsApproval.add(name);
        }

        String run(String goal, Planner planner, java.util.function.Predicate<ToolCall> humanApproves) {
            List<Step> history = new ArrayList<>();
            for (int i = 0; i < maxSteps; i++) {                     // hard cap: no infinite loops, bounded cost
                Optional<ToolCall> call = planner.next(goal, history);
                if (call.isEmpty()) return planner.finalAnswer(goal, history);  // model says it's done
                ToolCall c = call.get();
                String obs;
                var fn = tools.get(c.tool());
                if (fn == null) {
                    obs = "ERROR: unknown tool " + c.tool();         // feed the error back; let the model recover
                } else if (needsApproval.contains(c.tool()) && !humanApproves.test(c)) {
                    obs = "DENIED: a human declined " + c.tool();    // risky actions are gated, not silent
                } else {
                    try { obs = fn.apply(c.args()); }
                    catch (RuntimeException e) { obs = "ERROR: " + e.getMessage(); }  // tool failures are observations
                }
                history.add(new Step(c, obs));
            }
            return "Stopped after " + maxSteps + " steps; escalating to a human with the trace.";
        }
    }

### Java patterns to have at your fingertips

- `record` for immutable data with free `equals` and `hashCode`; `sealed interface` plus pattern-matching `switch` for ASTs (Java 21).
- `LinkedHashMap(cap, 0.75f, true)` with `removeEldestEntry` for LRU.
- `ArrayDeque` for BFS and stacks; `PriorityQueue` for top-k; `TreeMap` for sorted keys and range queries.
- `Map.merge(k, 1, Integer::sum)` for counters; `computeIfAbsent` for adjacency lists.
- Bind values with `PreparedStatement`; never concatenate user values into SQL.

## SQL you should be able to write cold

A data-platform company may hand you a SQL question even in a software engineering loop. ASSUMPTION These three cover the traps they care about: deduplication, period-over-period, and fanout.

### Latest row per key

    -- Latest record per customer (CDC / slowly changing data): ROW_NUMBER, then keep row 1.
    WITH ranked AS (
      SELECT c.*,
             ROW_NUMBER() OVER (PARTITION BY customer_id      -- one group per customer
                                ORDER BY updated_at DESC,       -- newest first
                                         ingest_id DESC) AS rn  -- tie-breaker so the result is deterministic
      FROM raw_customers c
    )
    SELECT * FROM ranked WHERE rn = 1;
    -- Snowflake shorthand: SELECT * FROM raw_customers QUALIFY ROW_NUMBER() OVER (...) = 1;

### Period-over-period change

    -- Month-over-month revenue change: aggregate first, then LAG over the aggregated rows.
    WITH monthly AS (
      SELECT DATE_TRUNC('month', order_date) AS month,
             SUM(amount) AS revenue
      FROM orders
      GROUP BY 1
    )
    SELECT month,
           revenue,
           LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
           (revenue - LAG(revenue) OVER (ORDER BY month))
             / NULLIF(LAG(revenue) OVER (ORDER BY month), 0) AS pct_change   -- NULLIF avoids divide-by-zero
    FROM monthly
    ORDER BY month;
    -- Trap to mention: a month with no orders is missing, not zero. Join to a date spine if gaps matter.

### Fanout: wrong and right

    -- WRONG: revenue is repeated once per order item, so SUM is inflated.
    SELECT o.region, SUM(o.amount) FROM orders o JOIN order_items i ON i.order_id = o.order_id GROUP BY 1;

    -- RIGHT: aggregate each fact at its own grain, then join the aggregates.
    WITH rev AS (SELECT order_id, region, amount FROM orders),
         items AS (SELECT order_id, COUNT(*) AS item_count FROM order_items GROUP BY order_id)
    SELECT rev.region,
           SUM(rev.amount)          AS revenue,       -- one row per order: no fanout
           SUM(items.item_count)    AS items_sold
    FROM rev LEFT JOIN items ON items.order_id = rev.order_id   -- LEFT so orders with no items still count
    GROUP BY rev.region;

Other traps to mention when relevant: `COUNT(col)` skips nulls while `COUNT(*)` doesn't; `NOT IN` with a null in the subquery returns nothing; time zones on date truncation; and averages of averages are wrong when group sizes differ.

## Behavioral and startup-fit answers

### Tell me about a time you worked through ambiguity

**Situation.** At Expedia, several agent teams were each building their own way to test quality, and nobody had asked for a shared solution. **Task.** I believed one shared evaluation approach would save every team time and make releases safer, but there was no spec and no mandate. **Action.** I interviewed the teams to find the common needs, built the smallest version as a library, and migrated one production agent myself to prove it worked before asking anyone else to adopt it. **Result.** More than ten agents now use it. **Learning.** In ambiguity, the fastest path to alignment is a working example, not a document.

### Tell me about a production issue you owned

**Situation.** We discovered that some user feedback writes from our agents were being lost: the user clicked thumbs-down, the UI showed success, and the record never landed. **Task.** Find out why, fix it, and make sure we'd know next time. **Action.** I traced a sample of feedback events end to end and found writes failing silently on a path that swallowed the error. PERSONALIZE the exact cause. I fixed the error handling, added a reconciliation count between events sent and records stored, and an alert when they diverged. **Result.** The loss stopped, and the reconciliation check caught a later, unrelated drop within a day. **Learning.** Silent data loss is the worst kind of failure, which is why I care so much about the Operator side of a product like WALT.

### Tell me about a disagreement with a senior person

**Situation.** A platform team proposed a gateway change that would have let one heavy agent starve others of capacity. **Task.** I thought it was the wrong design, and they were senior to me. **Action.** Instead of arguing in the meeting, I wrote up the failure scenario with numbers from our traffic and proposed per-tenant fairness limits as an alternative, and asked for a short review together. **Result.** We adopted fairness limits. **Learning.** Disagree with data and an alternative, not an opinion.

### Tell me about working directly with a customer or a non-technical stakeholder

On the WhatsApp travel assistant, I worked directly with product and business partners who wanted the assistant to handle more trip changes. I sat in on conversations, turned their asks into concrete scenarios we could test, and pushed back where the risk was too high for an automated action, offering a human handoff instead. PERSONALIZE one scenario. The lesson I'd bring to WALT, where forward deployment matters, is to translate a business ask into an acceptance test before writing code.

### How do you move fast without breaking things?

I separate what's reversible from what isn't. Reversible changes, behind a flag with a quick rollback, I ship quickly and learn from. Irreversible ones, data migrations, customer-visible definitions, deletes, get a written plan, a dry run and a review. And I invest early in the safety net, evaluation and tracing, because that's what lets a small team ship daily without fear.

## Founder round

### Why should we hire you over someone who has built data pipelines for ten years?

Because WALT's hard problem isn't building one pipeline; it's making AI agents that build and run pipelines correctly for many customers. That needs three things together: production agent architecture, evaluation that proves correctness, and enterprise platform experience. I've done all three. I'll learn your customers' dbt and Snowflake specifics quickly, but the agent reliability and evaluation discipline is the part that's hard to hire for, and that's what I bring on day one.

### What would you do in your first 90 days?

First month, learn: ship a small fix in each layer of the Reasoner, read a few weeks of failed questions, and sit in on two customer deployments. Second month, own one measurable problem, probably the biggest category of wrong or refused answers, and move its number. Third month, make the evaluation loop something every engineer runs before merging, so accuracy improves every week and never regresses quietly. ASSUMPTION adjust once they tell you what the role owns.

### Where do you see this product in three years?

I think the Reasoner over MCP becomes the most important surface: other companies' agents asking WALT for trusted numbers, the way apps call a payments API. The context graph becomes the moat, because it encodes a company's definitions and tribal knowledge, and that compounds with every question answered. The risk is the big warehouse vendors building something similar, and the answer to that is being vendor-neutral and more accurate, which is exactly what your "no lock-in" value says.

### Compensation, location and pace

Have your number ready and ask about equity range, location expectations (listed in Santa Clara; engineering roles seen in Bangalore are in-office), and on-call. Say you're comfortable working across US and India time zones for overlap. ASSUMPTION that the role is US-based; confirm with the recruiter.

## Questions to ask

- Where do the wrong answers come from today: intent, entity resolution, definitions, or missing logic models?
- How is the 95% accuracy measured, and what's the refusal rate alongside it?
- How does a customer's context graph get built in the first eight weeks, and how much of that is automated versus forward-deployed engineers?
- Which agent is furthest from production today: Ingestor, Transformer, Operator or Governor?
- Do customers run WALT in your cloud or in their VPC? Which LLMs do you use, and can customers bring their own?
- How are the US and India teams split by ownership?
- For the founders: what would make this hire a clear success after six months?

## Day-of plan

1.  Thirty minutes before: read the [short version](#short) and the [company table](#company), and say "neuro-symbolic, context graph, logic models, AST compiler" aloud once.
2.  Say the 60-second intro and "Why WALT" out loud twice.
3.  Write the [fanout check](#c-fanout) on paper from memory; it's short and shows you understand their domain.
4.  Check the founders' names and backgrounds on LinkedIn and the WALT blog for anything recent (the October Gartner IT Symposium booth, any funding news).
5.  Have the [Evaluation Platform deep dive](../../Project%20Deep%20Dives/Expedia%20AI%20Evaluation%20Platform.md) and [Trip-Planning Agents deep dive](../../Project%20Deep%20Dives/Expedia%20AI%20Trip-Planning%20Agents.md) open in a tab.

## Sources

- [WALT homepage](https://www.thewalt.ai/), [About us](https://www.thewalt.ai/about-us), [Technology](https://www.thewalt.ai/technology), [Data Context Graph (ReasonBase)](https://www.thewalt.ai/data-context-graph), [Neuro-symbolic AI](https://www.thewalt.ai/neuro-symbolic-ai) (read November 24, 2026).
- [WALT on Wellfound](https://wellfound.com/company/walt-4) (team size, open roles) and [Forward Deployment Engineer post](https://wellfound.com/jobs/4587523-forward-deployment-engineer) (interview rounds, skills).
- Your own material: [Behavioral Questions](../../General%20Preparation/Behavioral%20Questions.md), [System Design Master Template](../../General%20Preparation/System%20Design%20Master%20Template.md), [Project Deep Dives](../../Project%20Deep%20Dives/Project%20Documents%20Index.md).
- Not found: founders' names, investors, named customers, the SWE job post itself, and any candidate interview reports for WALT. Everything about format beyond the FDE post is an assumption.
