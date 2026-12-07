# Gusto — Principal Developer Interview Prep

Hiring manager preparation · November 12, 2026

## Interview positioning

Principal-level focus: set technical direction, solve ambiguous problems, influence across teams, remain hands-on, and connect decisions to customer outcomes.

## Your introduction

I have over 15 years of experience in distributed systems, backend platforms, and AI applications. At Expedia, I helped build shared infrastructure for conversational AI agents and a company-wide evaluation platform. I enjoy solving ambiguous problems, setting technical direction, and helping teams deliver reliable systems at scale.

## Story 1 — Shared AI evaluation platform

Problem: Teams needed a consistent, fast way to benchmark AI agents and maintain quality. My contribution: I built shared evaluation contracts, metric definitions, experiment pipelines, and CI/CD integration. Adoption challenge: teams worried about onboarding time and roadmap bandwidth. I presented the benefits, built onboarding templates and bootstrapping utilities, and ran live working sessions demonstrating onboarding in under a day when data was ready. Outcome: the platform became the default place for evaluations and labeled datasets across conversational and non-conversational AI use cases; teams could experiment and deploy faster.

## Story 2 — AI agent platform

Discuss shared orchestration, streaming, persistence, and cross-team infrastructure. Emphasize why a common platform was needed, architectural trade-offs, personal ownership, and customer/business outcomes.

## Story 3 — Conversation studio and debugger

Explain how developer tooling reduced turnaround from over a week to under a day, and improved outage detection and recovery. Be ready to discuss measurement and causality.

## Nov 12 practice — Spark on Kubernetes vs. a local Python SDK

**Prompt.** Walk me through a technical trade-off you made on the evaluation platform.

We needed a way for teams to run evaluations repeatedly as they built agents. We looked at a data-processing template that ran Spark remotely on Kubernetes and a shared Python SDK teams could run locally. The Spark option made sense for large batch workloads that benefited from distributed compute. It also meant going through a remote job to test a change. For someone iterating on an evaluator or a small dataset, that added setup and slowed the feedback loop.

I favored the local Python SDK for that development workflow. A team could run an evaluation in the same environment as its agent, inspect the results, and fix an issue before the next run. That made it easier to adopt across teams. For larger runs, I’d revisit remote execution when dataset size or throughput justified the extra operational cost.

## Nov 12 practice — Getting teams to adopt shared evaluation

**Prompt.** How did you influence teams that were reluctant to migrate?

Teams already had evaluation workflows and roadmap commitments. They were worried about spending time rebuilding datasets and wiring up a new platform. I focused on making their existing datasets usable during the migration, so they could bring a real use case over without starting from scratch.

I built onboarding templates and bootstrapping utilities, then ran working sessions where teams brought their own datasets and got an evaluation running. When the data was ready, we showed that onboarding could take less than a day. I also tied the shared metrics to the quality goals leadership cared about, so teams could explain how the migration supported their roadmap. The shared platform became the default for evaluations and labeled datasets across conversational and other AI use cases.

## Nov 12 practice — Disagreeing with another principal

**Prompt.** Tell me about a time you and another principal disagreed on technical direction.

**Rehearsal scaffold.** Fill in the specific decision, what the other principal was optimizing for, what evidence you used, and what you ultimately agreed to do.

We agreed on \[shared goal\], but we saw \[decision\] differently. They were concerned about \[their constraint\], and I was concerned about \[your constraint\]. I asked what would make each option viable and used \[evidence or a small test\] to compare the trade-offs against \[shared criteria\]. We agreed to \[decision and rationale\]. I took responsibility for \[your follow-through\] and we used \[result or agreed checkpoint\] to see whether the decision held up.

## Nov 12 practice — Moving faster by narrowing the MVP

**Prompt.** How do you move quickly while maintaining quality?

I start with the smallest end-to-end workflow we can deliver and define the quality bar for that workflow. For the agent, I’d prioritize the core traveler interaction and defer personalization and long-term memory until we could validate the core experience. For evaluation, I’d prioritize getting teams to run a repeatable evaluation on an initial dataset and inspect failures. I’d sequence CI/CD integration, richer dataset management, and human annotation workflows as fast follows.

That gives us something we can test early while keeping the checks we need for the first release. The sequencing also gives us feedback from real users and teams before we invest in the deferred workflows.

## Nov 12 practice — Course-correcting online evaluation

**Prompt.** Tell me about a project that went off track and how you corrected it.

Our first online evaluator broke traveler conversations into tasks and marked each task as complete, incomplete, in progress, or waiting for user input. That told us whether the traveler was making progress, but when we reviewed conversations, the task labels were missing some genuinely problematic ones and flagging some that were going fine.

I dug into those conversations and took a proposal back to Product to align on what we wanted the evaluator to catch. We shifted to evaluating faithfulness to the available information, factual accuracy, and relevance to the traveler’s request across conversations. Those signals gave us a clearer reason to flag a conversation and helped reviewers know what to look for.

We reduced both the false-positive and false-negative rates for identifying problematic conversations by about an order of magnitude. That let us target human annotation reviews more precisely.

**Follow-up to prepare.** Be ready to explain the comparison set, how conversations were labeled, and how you measured each error rate.

## Why Gusto?

What appeals to me about Gusto is the opportunity to help small businesses manage critical operations like payroll, benefits, and HR. At Expedia, I built AI infrastructure that helped teams develop and launch AI applications at scale while maintaining quality. I want to bring that experience to a different domain, applying it to workflows where reliability, correctness, and customer trust are essential. As a Principal Developer, I want to stay hands-on while shaping technical direction across teams.

## Likely hiring manager questions

What is the most complex project you've led? How did you influence teams without authority? How did you handle resistance to platform adoption? What architecture trade-offs did you make? How did you measure business impact? How do you balance velocity and reliability? Why Gusto, and why now?

## Questions to ask the manager

What are the most important technical challenges over the next 6–12 months? What distinguishes an exceptional Principal Engineer here? How are cross-team architectural decisions made? How does the organization balance delivery speed with payroll correctness and trust? Where is AI most promising, and what production challenges remain?

## Delivery reminders

Use a two-minute arc: business problem → your ownership → key decisions → resistance/trade-offs → measurable outcome. For Why Gusto, aim for 45–60 seconds. Avoid claiming unverified metrics or describing team accomplishments as solely your own.
