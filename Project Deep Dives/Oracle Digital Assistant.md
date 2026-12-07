# Oracle Digital Assistant

[← All projects](Project%20Documents%20Index.md)

Vinit Asher · Project deep dive · Oracle · 2016 to 2020

Use this project for **career depth**, **conversational AI before LLMs**, **testing non-trivial systems**, **platform architecture** and **"why are you good at AI evaluation?"**.

[Details to verify](#details-filled-in) lists assumptions in the draft. Check those details before using them in an interview.

**Contents**

1.  [At a glance](#at-a-glance)
2.  [30-second version](#30-second-version)
3.  [Two-minute walkthrough](#two-minute-walkthrough)
4.  [The problem](#the-problem)
5.  [What I owned and what the team owned](#what-i-owned-and-what-the-team-owned)
6.  [Architecture](#architecture)
7.  [Key decisions and trade-offs](#key-decisions-and-trade-offs)
8.  [Hardest technical challenge](#hardest-technical-challenge)
9.  [Results and how we measured them](#results-and-how-we-measured-them)
10. [What I'd do differently](#what-id-do-differently)
11. [Interviewer follow-up questions](#interviewer-follow-up-questions)
12. [Details to verify](#details-filled-in)
13. [Updates](#project-guide-updates)

------------------------------------------------------------------------

## At a glance

|                    |                                                                                                                                                                                                                       |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **What it is**     | Oracle's enterprise AI platform for building chatbots out of **skills**: intent-based agents that customers combine into a **digital assistant** and connect to their backends and channels                           |
| **My role**        | Architect; built the **end-to-end testing tools** for skills, assistants and custom component connectors, the **skill store**, **resource bundles** and the **message translation layer**                             |
| **Team**           | Platform org of about 80 engineers; I led a group of about 6 on testing, the skill store and localization                                                                                                             |
| **Stack**          | Java, Spring, Oracle JET (JavaScript), Node.js for the custom component SDK, Oracle Database, Kafka, Docker, Kubernetes on Oracle Cloud                                                                               |
| **Scale**          | A product with **\$100M+ ARR**; thousands of skills built by enterprise customers                                                                                                                                     |
| **Outcomes**       | Testing tools cut skill regression testing from days of manual chatting to minutes; skill store made pre-built skills reusable across customers; translation layer enabled multilingual assistants without retraining |
| **Signature idea** | Make a **conversational system testable**: record conversations as **test cases**, replay them, and compare **intent, entities, flow and output**                                                                     |

------------------------------------------------------------------------

## 30-second version

At Oracle I was an architect on **Oracle Digital Assistant**, a platform with more than **a hundred million dollars** in annual recurring revenue for building **skill-based chatbots**. I built the **end-to-end testing tools** for skills, assistants and custom connectors, the **skill store** where customers install pre-built skills, **resource bundles** for localization, and the **message translation layer** for multilingual assistants. That's where I learned how hard it is to **test conversational systems**, which is exactly what I work on now with LLM agents.

------------------------------------------------------------------------

## Two-minute walkthrough

Oracle Digital Assistant let enterprises build chatbots for things like **HR, expenses and customer service**. You built **skills**, each a bot with its own **intents**, **entities** and a **dialog flow**, and combined them into a **digital assistant** that **routes** each message to the right skill. Skills talked to backends through **custom components**, which customers wrote in **Node.js** and hosted themselves or on our infrastructure.

The biggest problem customers had was **testing**. A skill could have dozens of intents and hundreds of flow states, and the only way to test was to **chat with it by hand**. Every time someone retrained a model or changed a flow, they'd break something else and find out in production.

I designed the **end-to-end testing framework**. You could **record a conversation** in the tester and save it as a **test case**. A test case asserts on each turn: the **resolved intent** and **confidence**, the **entities** extracted, the **flow state** reached, and the **output**, with **variables masked** so changing dates didn't break tests. Test suites ran in **batch** against a skill version, and a **routing test** checked the assistant level, so you knew a message went to the **right skill**. For **custom components**, I built a **mock harness** so you could test a skill without hitting the real backend, and a **contract tester** for the components themselves.

I also built the **skill store**, where Oracle and partners published **pre-built skills** that customers could **install, extend and upgrade**, which needed a **versioning and extension model** so upgrades didn't wipe customer changes. And **resource bundles** plus a **message translation layer**, so one skill could serve **many languages**: prompts came from bundles, and the translation layer translated input to the skill's language and output back.

Testing went from **days of manual chatting** to **minutes of automated runs**, and it's the direct ancestor of what I do now: **evaluation for LLM agents**.

------------------------------------------------------------------------

## The problem

- **No automated testing** for conversational flows; regressions surfaced in production.
- **Retraining changed behavior** unpredictably: a new utterance could shift which intent won for others.
- **Every customer rebuilt common skills**, like HR leave requests, from scratch.
- **Multilingual support** meant duplicating whole skills per language.
- **Custom components** were a black box when they failed.

------------------------------------------------------------------------

## What I owned and what the team owned

**I owned:** the architecture and core implementation of the **testing framework** (test case model, batch runner, routing tests, mock harness), the **skill store** versioning and extension model, the **resource bundle** format and the **translation layer** design. I led a group of about six engineers on these areas.

**Other teams owned:** the NLU models and training, the dialog engine, channel integrations, and the designer UI shell.

------------------------------------------------------------------------

## Architecture

### Diagram 1: Platform architecture

![Diagram 1](oracle-digital-assistant-assets/diagram-1.svg)

### Diagram 2: A batch test run

![Diagram 2](oracle-digital-assistant-assets/diagram-2.svg)

### Diagram 3: Store skill upgrade with customer overlay

![Diagram 3](oracle-digital-assistant-assets/diagram-3.svg)

**Components, in words you can say aloud:**

- **Test case model.** A test is a **recorded conversation** with **assertions per turn** on intent, entities, flow state and output. **Variable masking** keeps tests stable when dates or IDs change.
- **Utterance tester.** After retraining, it runs a **labeled utterance set** and shows **accuracy and a confusion matrix**, so you can see which intents started stealing each other's utterances.
- **Routing tests.** At the **assistant** level, they check each message goes to the **right skill**, which was the most common multi-skill failure.
- **Mock harness.** Replays **recorded component responses**, so skill tests are **deterministic** and don't need the backend.
- **Skill store.** Published skills are **versioned**. Customers **extend** them with an **overlay** instead of editing the original, so an **upgrade rebases** their changes and reports conflicts.
- **Translation layer and bundles.** Prompts live in **resource bundles** per language. The translation layer **detects** the input language, translates to the skill's language for NLU, and returns bundle text in the user's language, or **machine-translated** text when no bundle exists.

------------------------------------------------------------------------

## Key decisions and trade-offs

### Jump to a decision or story

- [Assert on behavior layers, not just output text](#1-assert-on-behavior-layers-not-just-output-text)
- [Overlays for store skills](#2-overlays-for-store-skills)
- [Translate at the edge vs. train per language](#3-translate-at-the-edge-vs-train-per-language)
- [Hardest technical challenge](#hardest-technical-challenge)

### 1. Assert on behavior layers, not just output text

Asserting only on the final message makes tests brittle and tells you nothing about **why** something broke. Asserting on **intent, entities, state and output** separately made failures **diagnosable**. This is the same idea as separating **intent accuracy, tool correctness and task success** in agent evaluation today.

### 2. Overlays for store skills

**Alternative:** let customers copy and edit store skills. Simple, but they could never **upgrade**. Overlays were harder to build but let customers get **fixes and new features** without losing their changes.

### 3. Translate at the edge vs. train per language

Training NLU in every language needed data customers didn't have. A **translation layer** let one skill serve many languages immediately, with **native bundles** for the messages that mattered most. The trade-off was some **accuracy loss** on idioms, which we tracked by language with the utterance tester.

------------------------------------------------------------------------

## Hardest technical challenge

**Situation:** Customers ran our new batch tests after every **retraining**, and tests started **flaking**: the same test passed and failed on different runs of the same skill version.

**Task:** Make test results **trustworthy**, or nobody would use them.

**Action:** I found three causes. Intent confidence near the **threshold** flipped between runs because training wasn't **seeded**. Some tests depended on **live custom components** that returned different data. And output assertions compared text containing **dates and generated IDs**. I worked with the NLU team to make training **deterministic per version**, made the **mock harness** the default for batch runs, and added **variable masking** and **confidence ranges** to assertions. Tests that still differed were flagged as **unstable** rather than failed.

**Result:** Flaky results dropped to **under one percent**, and test runs became part of customers' **release process**.

**Learning:** Testing non-deterministic systems means **controlling what you can**, **asserting on ranges**, and **labeling instability honestly**. I use the same thinking for LLM judges now.

------------------------------------------------------------------------

## Results and how we measured them

| Metric             | Result                                                                 | How it's measured                    |
|--------------------|------------------------------------------------------------------------|--------------------------------------|
| Product scale      | **\$100M+ ARR** platform (company result)                              | Oracle reporting                     |
| Regression testing | **Days of manual testing to minutes** per suite                        | Customer and internal QA cycle times |
| Flaky tests        | **Under 1%** after fixes                                               | Batch runner stats                   |
| Skill store        | **Dozens** of pre-built skills, installed across many customer tenants | Store catalog                        |
| Multilingual       | Assistants served in **10+ languages** without per-language training   | Tenant configuration                 |

------------------------------------------------------------------------

## What I'd do differently

1.  **Production conversations as test sources.** We relied on recorded test conversations; I'd sample **real conversations** into suites, like I do with production traces now.
2.  **Per-intent thresholds and slices** in reports, so a regression in one intent couldn't hide in an overall pass rate.
3.  **Upgrade testing for store skills** using the customer's own test suite before rebasing their overlay.

------------------------------------------------------------------------

## Interviewer follow-up questions

### Browse questions by topic

- **Quality and reliability**
  - [How is testing an intent-based bot different from testing an LLM agent?](#how-is-testing-an-intent-based-bot-different-from-testing-an-llm-agent)
- **Design**
  - [How did routing work in a multi-skill assistant?](#how-did-routing-work-in-a-multi-skill-assistant)
  - [How did you handle versioning in the skill store?](#how-did-you-handle-versioning-in-the-skill-store)
- **Reflection**
  - [Why did you leave Oracle?](#why-did-you-leave-oracle)

#### How is testing an intent-based bot different from testing an LLM agent?

Related section · [Assert on behavior layers, not just output text](#1-assert-on-behavior-layers-not-just-output-text)

Intent-based bots are mostly **deterministic** once trained, so you can assert **exact intents and states**. LLM agents vary run to run, so you score **behavior across many runs**, combine **deterministic checks** with **calibrated judges**, and gate on **distributions and baselines**. But the layering is the same: **understanding, action, outcome**.

##### How did routing work in a multi-skill assistant?

Related section · [Architecture](#architecture)

The assistant scored each message against every skill's **intent model**, and routed to the best one above a threshold. If two were close, it **asked the user** which they meant. Most bugs were **overlapping intents** across skills, which is why routing tests mattered.

###### How did you handle versioning in the skill store?

Related section · [Overlays for store skills](#2-overlays-for-store-skills)

Published skills had **semantic versions**. Customer changes lived in an **overlay**. On upgrade, we **rebased** the overlay onto the new version and produced a **conflict report** for anything that couldn't merge automatically.

###### Why did you leave Oracle?

After ten years, I wanted to apply what I'd learned about conversational systems to a **large consumer product**, with direct traveler impact. Expedia gave me that, and then the chance to work on **LLM agents**.

------------------------------------------------------------------------

## Details to verify

These are reasonable assumptions written into the answers. Adjust any that differ: the 2016 to 2020 dates, team sizes, the stack details, the flaky-test causes and under-1% figure, the overlay model, 10+ languages, and the reason for leaving. The \$100M+ ARR and the list of components you built come from your resume.

## Updates

Record substantive corrections with the date and a link to the updated section. See [how to maintain the guides](Project%20Documents%20Index.md#maintaining-the-guides).
