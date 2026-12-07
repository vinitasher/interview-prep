# Hover Hiring Manager Interview Preparation

Austen DeWolf · Senior Manager, Product Engineering (public listings; confirm on LinkedIn)  
Thursday, November 5, 2026 · 2:30–3:15 p.m. Pacific · Hiring Manager Interview

Prepared November 4, 2026. Lead with backend ownership and customer judgment; keep AI as your differentiator.

Ready

[Interview brief](#brief)[About Austen](#austen)[Hover in two minutes](#hover)[Fit and gaps](#fit)[Story map and evidence](#stories)[Design model](#design)[Questions to ask Austen](#ask)[Tonight’s checklist](#checklist)[Sources](#sources)

## Interview brief

**The role:** technical owner of Property Scope, which covers 3D scoping, estimates and scope-to-order, including the material catalog, pricing and ordering. You’d partner with a Principal Product Manager, design, insurance integrations and the materials platform team. Hover says it is rebuilding the team around this role. [Role posting](https://jobs.menlovc.com/companies/hover/jobs/96115825-staff-software-engineer-property-scope).

**What they need:** inspection data flowing into estimates without re-entry; estimates that work for enterprise carriers and export to Xactimate and Cotality; shared surfaces for restoration and retail; a higher bar on code quality and throughput; and hiring help. About two days a week are hands-on in design and code, and the posting expects you to observe adjusters and contractors at work.

**What Austen is probably testing:** can you own this area technically, do you think about customers and not only systems, can you work while direction is still forming, and is the stack gap manageable?

**Not confirmed:** I couldn’t read the recruiter’s email, so the format and any instructions aren’t reflected here. The time comes from your calendar record. Check the invitation tonight for guidance and the meeting link. If it’s a design or coding round, Hover uses Figma and CoderPad.

Highlighted words are the ones to work into your reply. Text in \[square brackets\] is a reminder to fill in, not something to say.

Suggested pacing, not a confirmed agenda: 2 minutes for your intro, 15–20 on one or two projects, 10–15 on leadership and design follow-ups, and 8 on your questions.

## About Austen

TheOrg and ZoomInfo list Austen as Senior Manager, Product Engineering at Hover, in Seattle. Prior companies listed are Resource Data, Smartsheet and Tagboard. A LinkedIn recommendation says Austen grew from engineer to VP of Product, without naming the company or dates. Public projects include Flatly, a property management product, and ng-flat-form, an Angular forms library.

**What I’d infer, not known fact:** Austen likely thinks in product terms and has written front-end code. Expect “what would the user see?” and “why does this matter to the customer?” Use customer scenarios, not just architecture. It isn’t clear whether Austen would be your direct manager; ask.

Public listings can be stale, and the LinkedIn page I could see doesn’t mention Hover. Check the full profile while signed in.

## Hover in two minutes

|                     |                                                                                                                                                                                                                                                                                 |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| What it does        | Turns smartphone photos and scans into measured 3D property models for contractors, insurers and homeowners.                                                                                                                                                                    |
| Contractor platform | January 13, 2026 launch unifying measurements, design, estimating and proposals. Automated estimates apply pricing rules, margins, taxes and promotions. Hover says it can replace up to five apps, with 1,000+ integrations and data on 10M+ homes.                            |
| Insurance           | Dispatch, capture, processing, review, then import into Xactimate or Cotality. Includes guided exterior capture, interior scans (any phone or LiDAR) and policyholder self-capture through Hover Connect. Hover claims 9 of the top 10 US carriers.                             |
| AI direction        | Hover AI powers its visualization and estimating. Hover has advertised agentic roles covering inspections, damage assessment, design and cost estimation, with confidence scoring and escalation. The principal posting now shows as closed, so don’t assume its current state. |
| People              | A.J. Altman, Founder and CEO. Bin Chen, VP of Engineering (TheOrg).                                                                                                                                                                                                             |
| Stack (posting)     | Ruby on Rails, React, TypeScript, GraphQL, PostgreSQL.                                                                                                                                                                                                                          |

Most figures are Hover’s own claims, so attribute them (“you’ve said…”). I found no 2026 funding news or Hover engineering blog.

**Terms to know:** *FNOL* is first notice of loss. *Adjuster* is the person assessing a claim. *LAE* is loss adjustment expense. *Restoration* is insurance-driven repair; *retail* is homeowner-driven work. *CPQ* is configure, price, quote. *Scope* is the defined work behind an estimate.

## Fit and gaps

| Posting asks for                                           | Your position                                                                     | What to do                                               |
|------------------------------------------------------------|-----------------------------------------------------------------------------------|----------------------------------------------------------|
| Staff-level technical direction                            | **Strong.** Principal title; evaluation platform and agent work.                  | Lead here.                                               |
| Deep backend and systems design                            | **Strong.** Configuration Service, Oracle, reliable write path.                   | Refresh Configuration Service details tonight.           |
| Shipping LLM or agent features (nice-to-have)              | **Differentiator.**                                                               | Use it, without letting it take over.                    |
| Customer-facing products, direct customer work             | **Partial.** Mostly internal developers, plus consumer agents through data.       | Find one direct example; otherwise say so plainly (Q16). |
| Rails, TypeScript, GraphQL                                 | **Gap.** Postgres and React are on your résumé. “Or similar” gives you room.      | Raise it yourself (Q17).                                 |
| Catalog, pricing, CPQ; insurance; estimatics; construction | **No direct experience.** Nice-to-haves only.                                     | Don’t bluff. Show how you’d learn the domain.            |
| Startup experience (nice-to-have)                          | Large companies only, which the posting also accepts as “strong engineering org.” | Be ready for Q3.                                         |
| Hybrid, SF or NY                                           | **Check.** Three days a week if within 50 miles; no remote roles.                 | Know your answer before the call.                        |

## Story map and evidence

| Story                        | What it proves here                                     | Evidence and limits                                                 |
|------------------------------|---------------------------------------------------------|---------------------------------------------------------------------|
| Evaluation SDK redesign      | Technical direction, revisiting your own call, adoption | One team’s independent onboarding. No verified productivity figure. |
| Lost feedback writes         | Data integrity; maps onto exports and orders            | Say “about half” unless verified.                                   |
| Stale hotel context          | Correctness across changing facts                       | You investigated; teammates owned the fix and rollout.              |
| Configuration Service        | Pure backend, several domains on one model              | 100+ rps, 10+ TB per résumé.                                        |
| Portfolio measurement        | Ambiguity and rigor                                     | Say “hundreds of thousands of daily requests” if scale comes up.    |
| Personalization disagreement | Influence through a customer scenario                   | Interval and final decision owner unconfirmed.                      |
| Mentoring                    | Team-building and hiring                                | Verify before use.                                                  |

Story drafts come from your earlier notebooks and aren’t an independent audit. Use the \$50M, \$15M, \$30M, 70% and +10 CSAT figures only if you can give the source, time window and your share. All Hover designs are proposals, not descriptions of Hover’s systems.

## Design model to remember

If you only remember one design idea: facts, decisions and money are separate and versioned.

![Proposed data flow: capture produces a versioned measurement snapshot, which feeds scope, then a priced estimate, which leads to carrier exports and retail orders.](hover-hiring-manager-interview-preparation-assets/diagram-1.svg)

Your proposed model to sketch in Figma if asked. It is not Hover's architecture.

## Start here

### 01 · Tell me about yourself — 60 seconds

Most recently, I was a Principal Software Engineer at Expedia, where I led architecture and development across our agentic AI and engineering platforms. My role spanned setting technical strategy, designing scalable distributed systems, staying hands-on in the code, and driving alignment across multiple engineering and product teams. One of my major initiatives was building a suite of AI agents across Expedia, Hotels.com and Vrbo, covering trip planning, search and customer service. Together, those agents contributed over 50 million dollars in top-line impact and 15 million dollars in cost savings. Beyond customer-facing products, a big part of my role was building reusable foundations. For example, I led the AI evaluation platform that's now used by more than 10 engineering teams to test and ship agents with confidence. What I enjoy most is spotting problems that several teams are solving on their own, and turning them into platform capabilities that speed everyone up while making systems more reliable and consistent. That's why Property Scope caught my attention: an estimate has to be right, explainable and usable by very different customers, and you're adding AI on top of that.

Stop here and let Austen pull. Don't open with AI: this is a product-area ownership role with LLM experience as a nice-to-have.

#### 02 · Why Hover and Property Scope?

Suggested wording · personalizeThree things. First, the data advantage. You start from measured 3D geometry, not from someone typing numbers into a form, so an estimate can be grounded in evidence. Second, the hard part is still ahead. Getting inspection data into estimates without re-entry, and making that output work for a carrier and for a contractor, is a real modeling problem. I like problems where the data model, the workflow and the customer's trust all have to agree. Third, it's a technical ownership role with the customer close by. The posting talks about watching adjusters and contractors work. Most of my recent evidence comes from traces and evaluations, and I'd value seeing the work itself. \[Add one sentence of your own: why this domain or company stage appeals to you. Don't imply insurance or construction experience.\]

Hover's own January 2026 framing is scope to sale in minutes rather than days. Reference the idea, then ask how close it is to reality for carrier work.

##### 03 · Why leave Expedia, and why a smaller company?

Honest position · personalizeI've built the evaluation and release foundation and seen another team adopt it without my help. What I want next is ownership of a product area where my decisions reach the customer directly, in a company small enough that the technical direction and the outcome sit close together. I haven't worked at a startup, so I won't claim that experience. What I can point to is how I've worked inside large companies: I started things without a mandate, and I got them adopted through working code rather than authority. \[Confirm this is your true reason before saying it.\]

Hover's interview guide explicitly looks for startup enthusiasm: integrity, grit, teamwork, and a change you initiated. Your résumé has no startup experience, so say that first.

**Be ready for:** What would you miss from Expedia's scale, and what are you expecting to do yourself here that a platform team does for you today?

## Technical ownership stories

### 04 · Walk me through a complex domain you owned end to end

Experience draftI'd pick the shared evaluation platform for Expedia's production agents. Teams each had their own eval scripts with incompatible scores and thresholds, so nobody could compare releases. I had primary design and substantial implementation ownership. I built the evaluator and runner contracts, candidate-versus-baseline comparison, and provenance and feedback integration. Then I migrated a production itinerary agent myself to find the real friction. Teams kept ownership of their datasets and their domain-specific criteria. The proof point is that another team got its entire suite running from the documentation, without my team's help. I don't have verified numbers for time saved, so I don't quote one.

Résumé figures (10+ agents, 100+ metrics) are usable only if you can name the source and window. The self-service story is your strongest verified evidence.

**Be ready for:** What did that team configure and change alone, and what ongoing ownership remains unproven?

#### 05 · Tell me about a technical decision you got wrong

Experience draftI chose Kubernetes jobs and Spark for our evaluation platform because it was the familiar processing pattern at Expedia. That was my call, and it turned out wrong for how the platform was actually used. It worked for an early adopter, but I underestimated setup friction and local development once more squads worked in parallel. So I went back to the requirements and designed a Python-native pipeline and SDK that teams integrate into their own repositories. What I took from it: test familiar infrastructure against the real adopter experience, and treat an early architecture as a decision to revisit as usage changes.

This also answers Hover's interview-guide prompt about a change you initiated that had a positive effect.

**Be ready for:** Which signals were available at the original decision, and what would have surfaced the problem sooner?

##### 06 · How do you build something shared across different workflows?

Experience + proposed applicationMultiple agent teams needed similar evaluation infrastructure, with different datasets and definitions of quality. A mandatory central service would have become a bottleneck and forced everyone into one runtime, so I chose shared contracts over a shared service. The lesson wasn't that abstraction always works. Midway through, our ML platform switched its observability default from Langfuse to LangSmith. Our source-and-sink abstraction helped, but semantic differences still forced code changes and a release. An interface alone doesn't give you neutrality. For restoration and retail here, I'd start by finding out what's actually the same. I'd expect the property, measurements and scope to be shared, and pricing rules and workflow to differ, but I'd test that against two real workflows before extracting anything.

The posting asks you to help define shared surfaces for restoration and retail. The final paragraph is a proposal, not a description of Hover's system.

**Be ready for:** What would you refuse to share between the two workflows, even if the code looks identical?

###### 07 · Tell me about a production failure

Experience draftDuring a platform transition, about half of one window's production evaluation feedback writes silently went missing. The root cause was that writes had no deterministic ownership or exact accounting. I redesigned the write path: allowlisted publication, deterministic IDs so retries replace only what the platform owns, bounded retry, and intended, written, failed and skipped counts that must reconcile. A partial batch can't report success. We backfilled through reconciliation. The habit it left me with: the hard part of distributed systems is knowing what actually happened.

Keep saying 'about half' unless you've verified the primary figures. This maps directly onto exports and orders, where a partner call can have an unknown outcome.

**Be ready for:** What did the on-call or user see while this was happening, and how was it detected?

###### 08 · Tell me about a data-staleness or correctness bug

Experience draftRecommendations were using an earlier hotel after the traveler had changed their selection. I went through agent traces, dependency behavior and API failures to find where the old hotel was being reused. The team corrected context handling to use the latest confirmed selection and added a regression case for that transition. My part was the investigation; teammates owned the fix and rollout. It's the same shape of problem as a re-measured property with an estimate already in progress: which version of the facts is this output based on?

The last sentence is your analogy. You haven't seen how Hover handles re-measurement.

**Be ready for:** Which context-assembly detail did you verify in the traces?

###### 09 · Describe a backend system you built

Experience draftI built a centralized Configuration Service for design-time data across Expedia's conversation, communication and contact-center domains. I standardized APIs, eventing and data ingestion, and it supported 100+ requests per second and 10+ TB of data. The interesting part wasn't throughput. It was getting several domains with different habits onto one model without breaking how each of them worked. That's the part I'd expect to carry over to Property Scope. Before that I spent ten years at Oracle on Java and Spring: mobile backend services, integration tooling, and Oracle Digital Assistant.

Use this when Austen wants backend depth without AI. Refresh the details tonight: schema choices, eventing, migration. Your prep files have less depth on this story than on the others.

**Be ready for:** How did you migrate each domain, and what did you decide not to centralize?

## Staff leadership

### 10 · How do you set technical direction across engineers?

Experience + proposed applicationI start by writing down what must be true and what's still open, then make the next decision reversible where I can. On the evaluation platform that meant typed contracts, explicit could-not-score results, and metric identity kept separate from thresholds, so teams could differ on policy without breaking comparison. I also build the first reference myself. Working code and a real migration persuade people more than a design doc, and they expose where the design is wrong. Here I wouldn't open with an architecture review. In my first thirty days I'd sit with the team and customers, map where data gets re-entered, and pick one flow to fix end to end before proposing a broad redesign.

The posting says Hover is rebuilding the team around this role, so expect 'what would you do first' in some form.

**Be ready for:** What would you do if an engineer on the team disagrees with the direction?

#### 11 · How do you raise the bar on quality and throughput?

> **Hiring manager version:** widen the answer from one engineer to the whole organization: individual development, team enablement and organizational engineering excellence. Use the consolidated answer in [Mentorship and Team Performance](../../General%20Preparation/Mentorship%20and%20Team%20Performance.md#recommended-consolidated-answer), then tell this story as the individual-level example.

Experience + proposed applicationI look for repeated review comments and turn them into something automatic: a contract test, a CI gate, a template. In the evaluation platform, a missing result is never a pass, so that became a rule in the release gate rather than something reviewers had to remember. I treat quality and speed as linked. A good regression harness is what makes it safe to ship quickly, and I'd want that especially for an estimates engine, where a change can silently alter what customers are charged. For feedback to engineering managers, I keep it specific: what I saw in the code or design, why it matters, and what I'd try. Performance decisions stay with the manager.

The posting says you'd give engineering managers technical feedback. Ask how that works in practice with Austen's team.

**Be ready for:** Give me a time your standard slowed a team down. What did you do?

##### 12 · How do you use AI coding tools on your own work?

Personalize · must be true\[Say what you actually do: which tools, on what kinds of tasks, where they've saved time, and one case where they got something wrong.\] The principle I'd state: AI raises the output of code, so tests, review and clear contracts matter more, not less. I judge it by whether changes stay understandable and whether regressions go down, not by lines generated.

Hover's Core UX and agentic postings both ask for comfort with AI-assisted tools, so expect this to come up.

###### 13 · Tell me about a disagreement and aligning people without authority

Experience draftData and ML teams disagreed on whether to retrieve personalization every turn or load it at conversation start. Neither team reported to me. I brought it back to a customer scenario: someone who usually likes museums but asks for outdoor activities today. That separated two requirements: respecting current intent and how fresh historical preferences need to be. We aligned on loading at conversation start with periodic refresh, and shipped without per-turn retrieval. My lesson: a shared customer scenario resolves disagreement better than debating implementations.

Don't invent the refresh interval or who made the final decision.

**Be ready for:** What freshness target did the teams agree to, and who accepted it?

###### 14 · Tell me about making progress when direction was still forming

Experience draftWe had seven-plus team dashboards with different denominators, filters and latency stats, and no agreed answer to whether the agent portfolio was healthy. Nobody asked me to fix it specifically. I defined the layer, scope, window, unit, aggregation and denominator for each number, reconciled dashboards against the emitting code, and treated no data as unknown rather than fine. It surfaced a tool-selection suite scoring zero of about three hundred for two days and an exhausted error budget, ahead of alerting.

The posting asks for comfort making progress while direction is forming. Before using 'nobody asked me', confirm that's how it started.

**Be ready for:** How did you get teams to accept your definitions?

###### 15 · How do you mentor engineers?

> **Hiring manager version:** widen the answer from one engineer to the whole organization: individual development, team enablement and organizational engineering excellence. Use the consolidated answer in [Mentorship and Team Performance](../../General%20Preparation/Mentorship%20and%20Team%20Performance.md#recommended-consolidated-answer), then tell this story as the individual-level example.

Approach · verify your exampleI try to transfer decision-making, not just tasks. I start with bounded ownership, explain the constraints and alternatives, pair on an early piece, then move from author to reviewer. \[Add your real example: who, what they needed to learn, what you did, and what they later owned without you.\] The signal of growth is whether they can make and explain the next decision without me.

Your Behavioral notes contain a three-month story about a mid-level engineer taking over evaluator releases, but that file says some mentoring details were filled in. Use it only if it matches what happened.

**Be ready for:** Did they ever make a call you disagreed with?

###### 16 · How have you worked directly with customers?

Honest position · personalizeMy users have mostly been developers and internal teams. I designed Conversation Studio and a live conversation debugger for people building virtual agents. On the travel agents, I learned about customers mainly through traces, evaluations and feedback. So I want to be straightforward: I haven't spent much time on-site with an end customer, and that's part of what appeals to me here. My habit is to turn real failures into explicit test cases, and I'd do the same with what I saw from an adjuster or contractor. \[If you have a direct customer example, such as a partner conversation at Oracle or Expedia, use it here instead.\]

This is one of the role's listed requirements and a likely weak spot. Find a concrete example tonight if one exists.

**Be ready for:** When did what a user told you change your technical plan?

###### 17 · You haven't used Rails. Why should we be comfortable?

Honest position · personalizeThat's right: I haven't shipped production Rails, and I'd expect a real ramp-up. My depth is Java and Spring from Oracle, and Python with FastAPI more recently. I've used PostgreSQL, Kafka and React in production work. What transfers is the part that's hard to learn: domain modeling, data migrations, API contracts, failure behavior. What I'd need to learn is Rails conventions, and I'd rather do that by shipping small changes in your codebase in my first weeks than by reading about it. One thing I'd ask: how much does the team value strict Rails convention versus a separate domain layer for something like an estimates engine? \[Check honestly: any TypeScript and GraphQL experience you can stand behind? GraphQL isn't on your résumé.\]

Say this before Austen has to raise it. The posting allows 'or a similar stack', so it's a ramp-up question, not a disqualifier. Don't overclaim.

**Be ready for:** Hover uses CoderPad for live coding. Ask which language you can use in a later round.

## Property Scope design · proposed

### 18 · How would you get inspection data into estimates without re-entry?

Proposed approachFirst I'd ask where people re-enter data today, and watch them do it. I'd expect a few different causes: missing fields, wrong format, or people not trusting the value. Those have different fixes. Then I'd separate three things. A versioned measurement snapshot from the inspection. A scope that says what work is proposed, with a link back to the evidence. And a priced estimate calculated from scope, a price list and rules. Every line carries provenance: measured, inferred, or entered by a person. If a property is re-measured, you create a new snapshot, show what changed and let the user accept it. You never silently overwrite a manual override.

All design answers here are proposals. You haven't seen Hover's architecture, so ask about it before prescribing.

**Be ready for:** An adjuster edits a roof area, then the 3D model is reprocessed. What happens?

#### 19 · How would you make estimates work for enterprise carriers?

Proposed approachI'd start by learning which differences are real: carrier-specific rules, price lists, required documentation, and review workflow. I'd model those as versioned configuration evaluated by one deterministic engine, and resist a code branch per carrier for as long as I can. The calculation should be reproducible: the same scope, price-list version and ruleset version always give the same result. Auditors and adjusters need to be able to ask why this number, and from what. I'd store the resolved inputs with the estimate, so a later price update doesn't change a settled claim without anyone noticing. Then I'd prove it with one carrier workflow before generalizing.

Ask what enterprise-readiness blockers exist today instead of assuming. You have no insurance experience, so don't talk as if you do.

**Be ready for:** A carrier wants a rule your model can't express. Do you add configuration or a code path?

##### 20 · How would you design exports to Xactimate and Cotality?

Experience + proposed applicationI'd treat each one as an adapter from our own canonical estimate, so partner concepts don't leak into the core model. Mapping usually loses information, so I'd make that visible: anything that can't be represented gets reported, not silently dropped. I'd test with golden files and contract tests for every mapping, run in CI, and pin each export to a partner schema version. This comes from a real lesson. When our observability platform changed at Expedia, an abstraction wasn't enough, because the semantics differed. Next time I'd make the adapter contract and conformance tests explicit first. For delivery, I'd keep states for pending, delivered, failed and unknown, with retries that are safe to repeat and reconciliation.

Hover's help pages confirm direct import into Xactimate and Cotality. They don't describe the file format or mechanism, so ask.

**Be ready for:** The partner schema changes without notice, and estimates start failing. Walk me through it.

###### 21 · What's your data model for scope, pricing and ordering?

Proposed approachRoughly: Property → Inspection → Measurement Snapshot → Scope → Estimate → Line Item, then Order downstream. A line item references a catalog item, a quantity with its derivation, a unit price and its price-list version, and its provenance. The catalog separates a generic product from a supplier's SKU, with effective-dated, regional prices. An estimate version becomes immutable once it's sent, and any change makes a new version. An order copies what was agreed, because the catalog will change later. Money is stored in exact decimal or integer units with one documented rounding rule. In Postgres I'd use relational tables for what we query and constrain, and JSONB only for snapshots and partner payloads.

Think out loud and ask about access patterns first. Hover's interview guide says it cares more about your reasoning than a single right answer.

**Be ready for:** Do you round per line or on the total, and why does it matter to a carrier?

###### 22 · How would you handle scope-to-order reliability?

Proposed approachThe risky moment is submitting an order to a supplier: a timeout doesn't tell you whether the order exists. So I'd create a local order with an idempotency key before calling out, record the attempt, and treat a timeout as unknown, not failed. Then I'd reconcile against the supplier before any retry that could duplicate it. If the supplier has no idempotency support, I wouldn't promise exactly-once. I'd surface the uncertainty and route it to a person, because a duplicate material order is expensive. Prices and availability can change between quote and order, so I'd revalidate at submission and show any difference.

State the unknown-outcome case before Austen asks. It's your best design habit.

**Be ready for:** The supplier's price changed after the customer signed. Who absorbs it, and what does the system do?

###### 23 · Where would you apply LLMs in estimates, and where wouldn't you?

Experience + proposed applicationI'd keep a clear line: models can propose; deterministic code calculates. A model might suggest scope items from photos, voice notes or inspection data, or help a homeowner understand options. It doesn't do the arithmetic or choose a price. Each suggestion carries its evidence and a confidence signal, and low confidence or high impact goes to a person. Then you measure it: compare suggestions against approved estimates, slice by carrier and job type, and track how often people edit or reject them. A missing score is never a pass. That's what I built gates around at Expedia. Before starting, I'd ask whether a rule or a better form solves it. Start deterministic and add a model only where it changes the outcome.

This is your differentiator, but it's a nice-to-have in this role, so wait for the opening or use it in your questions. Hover has advertised agentic roles covering inspections and estimates, so ask how Property Scope relates to that work.

**Be ready for:** Adjusters accept 95% of suggestions. Is that good, or are they rubber-stamping?

###### 24 · A change shifted estimate totals in production. What do you do?

Proposed approachFirst, contain it: stop the rollout or flag off the change, and find out which estimates are affected. Since estimates store their versions, that should be a query, not an investigation. Then I'd tell product and support what's affected, particularly anything already sent to a carrier or homeowner. Those can't be silently recalculated; correcting them is a product decision and needs an audit trail. Afterwards I'd add the case to a regression set and look at why nothing caught it. The longer-term guard is replaying a set of real scopes through old and new engine versions, and reviewing any diff before release, the same side-by-side idea I used for the agent.

The replay idea comes from your comparison-pipeline work at Expedia. Don't present this as an incident that happened.

**Be ready for:** How large a diff is acceptable, and who decides?

## Questions to ask Austen

Prioritize \#1, \#2 and \#3. Choose four based on what you’ve already covered, and keep the closing question for last.

1.  **Why now**

    The posting says you’re rebuilding the team around this role. What led to that, and what would success look like after six to twelve months?

2.  **Biggest constraint**

    Where does re-entry between inspections and estimates hurt customers most today, and what’s made it hard to fix?

3.  **Restoration versus retail**

    How much do you expect those two workflows to really share, and where have earlier attempts at sharing run into trouble?

4.  **The role itself**

    The posting mentions about two days a week hands-on. What do the other three look like, and how does this role work with you and the Principal PM on decisions?

5.  **The system**

    How is the estimates engine structured today? Is it a separate domain inside the Rails app, and how do you test a change that affects pricing?

6.  **AI**

    How does Property Scope relate to Hover’s agentic work? Who decides when an AI-generated scope or estimate is good enough to ship?

7.  **Customers**

    How often does the team watch adjusters and contractors work, and what’s the most surprising thing you’ve learned from it?

8.  **Team**

    Who’s on the team today, what are you hiring for, and would this role report to you?

9.  **Logistics**

    How does the team work across locations, and what does the hybrid expectation look like day to day?

### Closing question

Based on our conversation, is there anything in my background you’d like me to expand on, or anything that gives you concern for this role? And what does the next stage assess?

## Tonight’s checklist

### If you have 60 minutes

- 10 minutes: read the posting and Hover’s insurance help page, and look at the full LinkedIn profile.
- 15 minutes: say Q1 and Q2 out loud, then Q4 and Q5 in two minutes each.
- 10 minutes: write your real answers for the customer question (Q16) and the Rails question (Q17).
- 15 minutes: talk through Q18 and Q21 while sketching the data model.
- 10 minutes: refresh Configuration Service details and pick your four questions.

### Fill in before the call

- Your true reason for leaving and for wanting this domain.
- One real example each for direct customer work, mentoring and AI coding tools.
- Your hybrid answer. Hover’s range is \$237,000–\$295,000 base plus equity; have your own target ready.
- Check the invitation for the link and any recruiter instructions, and test Zoom. Have Figma open in case you want to sketch.

## Sources and scope

- [Staff Software Engineer, Property Scope](https://jobs.menlovc.com/companies/hover/jobs/96115825-staff-software-engineer-property-scope), posted October 7, 2026 (Menlo Ventures job board; not checked against Hover’s own listing)
- [Hover interview prep page](https://join.hover.to/interview-prep)
- [January 2026 platform announcement](https://www.constructionowners.com/press-release/hover-unveils-unified-visual-platform-for-home-improvement-pros)
- [Hover for Insurance help article](https://help.hover.to/en/articles/12641171-hover-for-insurance)
- [Principal Agentic AI Engineer posting](https://jobs.menlovc.com/companies/hover/jobs/79457358-principal-agentic-ai-engineer), closed; used only for AI direction
- [TheOrg: Austen DeWolf](https://theorg.com/org/hover-to/org-chart/austen-dewolf) · [ZoomInfo](https://www.zoominfo.com/p/Austen-Dewolf/3648289127) · [LinkedIn](https://www.linkedin.com/in/austendewolf/) · [TheOrg: Hover engineering](https://theorg.com/org/hover-to/teams/engineering-and-development)
- [Glassdoor: Hover interview reports](https://www.glassdoor.ca/Interview/HOVER-Interview-Questions-E511477.htm), anonymous and dated; I found no recent question lists specific to this stage
- Your files: résumé, Core Interview Prep, Behavioral Questions, Shared Evaluation SDK response, and the Zocdoc notebook

## Public product references

- [Expedia trip planning — public product context](https://www.expedia.com/why/trip-planning)  
  Related product context for the itinerary-planning story; not proof of the agent backend or evaluation SDK.
- [Expedia Ask Filter — related Expedia product context](https://www.expedia.com/product/ask-filter/)  
  AI Filters and Property Q&A; no claim of personal ownership or contribution.

These pages provide public product context. They do not establish personal authorship, evaluation SDK implementation, backend architecture or performance results. The shared evaluation SDK was built in private repositories; direct contribution evidence remains separate.

Public pages checked November 4, 2026.
