# Project Documents Index

Vinit Asher · One deep dive per project · November 5, 2026

Open a project for its spoken walkthroughs, architecture, decisions, results, and practice questions. Use [the question index](#which-project-for-which-question) to jump to a story.

## Expedia Group, 2020 to present

[**Expedia AI Trip-Planning Agents**Expedia Group, Agentic AI · 2023 to present](Expedia%20AI%20Trip-Planning%20Agents.md)[**Expedia AI Evaluation Platform**Expedia Group, Agentic AI · 2024 to present](Expedia%20AI%20Evaluation%20Platform.md)[**Expedia Micro-Frontend Platform**Expedia Group · 2021 to 2023](Expedia%20Micro-Frontend%20Platform.md)[**Expedia Conversation Studio**Expedia Group, Conversation Platform · 2020 to 2022](Expedia%20Conversation%20Studio.md)[**Expedia Conversation Debugger**Expedia Group, Conversation Platform · 2021 to 2022](Expedia%20Conversation%20Debugger.md)[**Expedia WhatsApp Travel Assistant**Expedia Group · 2022 to 2023](Expedia%20WhatsApp%20Travel%20Assistant.md)[**Expedia Configuration Service**Expedia Group · 2020 to 2022](Expedia%20Configuration%20Service.md)[**Expedia Observability Standardization**Expedia Group · 2024](Expedia%20Observability%20Standardization.md)

## Oracle, 2010 to 2020

[**Oracle Digital Assistant**Oracle · 2016 to 2020](Oracle%20Digital%20Assistant.md)[**Oracle Mobile Backend as a Service (MBaaS)**Oracle · 2013 to 2016](Oracle%20Mobile%20Backend%20as%20a%20Service.md)[**Oracle Service Bus Tooling**Oracle · 2010 to 2013](Oracle%20Service%20Bus%20Tooling.md)

## Which project for which question

| Question                                                            | Project                                                                                                                                                                                                                         |
|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Proudest project, technical leadership, influence without authority | [Evaluation Platform decisions](Expedia%20AI%20Evaluation%20Platform.md#key-decisions-and-trade-offs) · [Gateway fairness disagreement](Expedia%20AI%20Evaluation%20Platform.md#gateway-fairness-pushback-disagreement)         |
| Architecture deep dive, why an agent, AI experience                 | [Trip-Planning Agents architecture](Expedia%20AI%20Trip-Planning%20Agents.md#architecture) · [Why an agent](Expedia%20AI%20Trip-Planning%20Agents.md#1-moving-from-a-deterministic-workflow-to-model-centered-tool-selection)   |
| Production incident, debugging                                      | [Lost feedback writes](Expedia%20AI%20Evaluation%20Platform.md#hardest-technical-challenge-the-lost-feedback-writes) · [Conversation Debugger challenge](Expedia%20Conversation%20Debugger.md#hardest-technical-challenge)      |
| Disagreement with a manager, reliability vs. features               | [Observability Standardization disagreement](Expedia%20Observability%20Standardization.md#the-disagreement-with-my-manager)                                                                                                     |
| Missed deadline, external dependency, early GenAI                   | [WhatsApp Travel Assistant deadline](Expedia%20WhatsApp%20Travel%20Assistant.md#a-missed-deadline)                                                                                                                              |
| Distributed systems, API and data design                            | [Configuration Service architecture](Expedia%20Configuration%20Service.md#architecture) · [Oracle MBaaS architecture](Oracle%20Mobile%20Backend%20as%20a%20Service.md#architecture)                                             |
| Developer platform, adoption at scale                               | [Micro-Frontend Platform adoption](Expedia%20Micro-Frontend%20Platform.md#results-and-how-we-measured-them) · [Conversation Studio results](Expedia%20Conversation%20Studio.md#results-and-how-we-measured-them)                |
| Above and beyond for a customer                                     | [Weather-disruption handoff](Expedia%20Conversation%20Studio.md#a-failure-or-incident)                                                                                                                                          |
| Career depth, testing conversational systems                        | [Oracle Digital Assistant testing](Oracle%20Digital%20Assistant.md#1-assert-on-behavior-layers-not-just-output-text) · [Oracle Service Bus Tooling decisions](Oracle%20Service%20Bus%20Tooling.md#key-decisions-and-trade-offs) |
| A technical decision you reversed                                   | [Evaluation Platform execution layer](Expedia%20AI%20Evaluation%20Platform.md#2-reversing-my-own-first-execution-layer)                                                                                                         |

## Companion guides

- [Configuration Service architecture prep](Expedia%20Configuration%20Service%20Architecture%20Preparation.md)
- [Expedia Agent Project Interview Guide](Expedia%20Agent%20Guide/Expedia%20Agent%20Project%20Interview%20Guide.md)
- [Shared Evaluation SDK application response](Shared%20Evaluation%20SDK%20Project%20Application%20Response.md)

## Maintaining the guides

Use these sections for each project. Keep the section links stable when you revise headings or answers.

1.  **At a glance.** Record the timeframe, role, audience, and interview themes.
2.  **Spoken walkthroughs.** Keep a 30-second opening and a two-minute walkthrough.
3.  **Problem and ownership.** Capture the constraints, personal contributions, and team contributions.
4.  **Architecture.** Link to the system diagram and key flows. Label proposed changes as proposals.
5.  **Decisions and stories.** Give each a descriptive heading with a stable link. Record the situation, alternatives, your contribution, outcome, and what you learned.
6.  **Results and evidence.** Record how outcomes were measured and what supports each claim. Put unverified details in *Details to verify*.
7.  **Interviewer follow-up questions.** Group questions by topic. Add a short answer cue and link to the relevant decision, story, or technical section. Different phrasings can share the same reference.
8.  **Details to verify and updates.** When a fact changes, correct the original section and any spoken answer that uses it. Add a dated note for substantive corrections.
