# C3 AI Self Evaluation Preparation

## Contents

- [C3 AI — Self-Evaluation Round Preparation](#c3-ai-self-evaluation-preparation)
  - [1. Your career timeline (the interviewer will walk this in order)](#1-your-career-timeline-the-interviewer-will-walk-this-in-order)
  - [2. Your self-evaluation “master sheet”](#2-your-self-evaluation-master-sheet)
  - [3. “How would X evaluate you?”: one answer for each perspective](#3-how-would-x-evaluate-you-one-answer-for-each-perspective)
  - [4. “What did you learn from that?”: prepared for each major experience](#4-what-did-you-learn-from-that-prepared-for-each-major-experience)
  - [5. Surviving the drill-down](#5-surviving-the-drill-down)
  - [6. More self-evaluation questions to prepare](#6-more-self-evaluation-questions-to-prepare)
  - [7. Claims in your 2024 resume that will get drilled](#7-claims-in-your-2024-resume-that-will-get-drilled)
  - [8. Before the interview: fill these in](#8-before-the-interview-fill-these-in)
  - [Public product references](#public-product-references)

> **Why this round is different:** the post you found describes a Topgrading / “WHO”-style interview. The interviewer walks through your career and, for each stage, asks how *you* rate yourself, how your **manager** would rate you, how your **colleagues** would, and what you **learned**. Then they drill into details.
>
> The technique depends on the **threat of a reference check**. They’ll often say, *“When we speak to \[manager name\], what will they say?”* What they’re scoring: 1. **Consistency:** your strengths and weaknesses match across “me”, “manager”, “peers” and across jobs. 2. **Patterns:** the same strength showing up over 15 years is far more convincing than one great project. 3. **Self-awareness:** a real weakness, a real cost, and real evidence of change. 4. **Specificity under drill-down:** names, dates, numbers, what was actually said.
>
> Sources: your 2024 resume (`Documents/Resume/VinitAsherResume2024.docx`) and the Expedia portfolio. **\[fill\]** means only you know it. **\[assumed\]** means I inferred it, so verify before you use it.

------------------------------------------------------------------------

## 1. Your career timeline (the interviewer will walk this in order)

| Period               | Role                                                                                                                                 | What to have ready                                                              |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| \[fill: years\]      | BE Electronics, University of Mumbai                                                                                                 | Why electronics, then why you switched to software                              |
| \[fill: ~2008–2010\] | MS Computer Science, UT Arlington                                                                                                    | Why the US and a master’s, favorite course or project, what it taught you       |
| 2010–2020            | Oracle: Service Bus → Mobile Cloud Service → Digital Assistants Platform                                                             | Why Oracle, why you stayed 10 years, the progression to Principal, why you left |
| 2020–present         | Expedia: Principal Developer & Architect. Messaging platform → GenAI agentic framework / assistant → AI Shopping evaluation platform | What you were hired for, how scope grew, low points, why leave now              |

> ⚠️ Your 2024 resume shows Oracle as “April 2010 – **Present**”. Fix that before sending it anywhere.

**Expect these questions about the timeline itself:** - *“Ten years at Oracle. Why so long, and why leave?”* \> I stayed because I kept getting new problems without changing companies: middleware \> consoles, then the first JET JavaScript UIs at Oracle, then the digital assistant \> platform. I left when I wanted to work on conversational AI at consumer scale, with \> real traffic and experimentation, which Expedia offered. **\[fill: confirm the real reason\]** - *“You’re a Principal at Expedia. Why consider a senior/lead role here?”* \> Titles don’t map one-to-one across companies. I care about scope: owning a \> meaningful part of an agent platform that enterprises depend on. I’d like to \> understand how C3 levels this role. **(Confirm the level with the recruiter first.)**

------------------------------------------------------------------------

## 2. Your self-evaluation “master sheet”

Memorize this. Every perspective question (you, manager, peers, mentees) draws from the same **3 strengths and 3 weaknesses**, so the answers stay consistent.

### Strengths: a 15-year pattern, each with examples from both companies

**S1. I build reusable platforms that other teams actually adopt.**

| Oracle                                                                                 | Expedia                                                                                                                                          |
|----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| A frontend framework for ADF web consoles, **adopted by 15 other engineering groups**. | Shared evaluation toolkit and evaluator library, launched org-wide with versioned releases.                                                      |
| An async publish/subscribe event framework for the console, adopted across teams.      | Micro-frontend platform hosting all the messaging-platform apps. A configuration service with dynamic schema validation behind REST and GraphQL. |

> **Say:** “I’ve always been the person who notices five teams solving the same problem and builds the one thing they can all use. It’s been true since Oracle, where a console framework I built was adopted by fifteen groups, and it’s what I did with evaluation at Expedia.”

**S2. I build quality and testing tools for conversational AI, and I’ve done it for years.**

| Oracle                                                                                                                                                                                     | Expedia                                                                                                    |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| A REST-based testing framework for digital assistants: unit and batch tests across skills, intents and Q&A. A tool for verifying every skill in an enterprise assistant before production. | Labeled and unlabeled evaluation pipelines, then the shared evaluation platform with a CI regression gate. |
| A product test suite (unit, integration, Selenium). Raised code coverage **from 75% to 88%**.                                                                                              | A 95% coverage gate on the evaluation library.                                                             |

> **Say:** “My through-line is making conversational systems *testable*. I built test frameworks for enterprise digital assistants at Oracle before LLMs, and evaluation platforms for LLM agents at Expedia. That’s why the C3 agentic platform role fits.” *(This is your single strongest narrative for C3. Use it.)*

**S3. I debug from data, not hunches.**

| Oracle                                                                                             | Expedia                                                                                                                                                                                                                                |
|----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| A tool that analyzes skill-verification results to find risks in production enterprise assistants. | An interactive conversation debugger that visualizes a conversation’s path through the pipeline; resume claims **3× faster time-to-detect**. An operational audit that found a 0% eval suite and an SLO breach that dashboards missed. |

### Weaknesses: real, recurring, with evidence you’re working on them

**W1. My instinct is to build it myself rather than delegate.** - *Evidence it’s real:* at Oracle I was literally a “sole contributor” on the digital assistant testing tools. At Expedia I still wrote the reference implementations myself. - *The cost:* I become a bottleneck, and adoption depends on me. - *What I changed:* at Expedia I deliberately moved to scaffolding, an 11-lesson tutorial, contract-test fixtures, and handing release ownership to others **\[assumed: who\]**. - *Current status:* “I still catch myself. My test now is: if I’m the only person who can change this, I’ve failed.”

**W2. I over-invest in getting it right before I share it.** - *Evidence:* two weeks reconciling dashboards before sharing the portfolio read, which reached my director late **\[assumed\]**. - *What I changed:* I share an early draft with confidence labels on each number: verified, measured but unreconciled, unknown.

**W3. I sometimes build ahead of my stakeholders’ commitment.** - *Evidence:* the Trip Expert online-eval PRs were technically solid but never merged, because the agent team wasn’t ready to adopt them. **(True, from your records.)** - *What I changed:* I get an adopter to commit and name an owner before I build. With the itinerary planner, that’s why it reached production.

**Backup W4, if they ask for more: I’m less comfortable with self-promotion.** - *Evidence:* teammates announced launches of the work I built. **\[assumed: true of you?\]** - *Change:* I now write short impact summaries for leadership myself.

> ❌ **Drop the “my recent work is mostly Python, so my Java is rusty” weakness.** You wrote Java data models at Oracle for years, so it undersells you. If Java comes up, say: “I have a deep Java background from Oracle; my recent work has been Python and TypeScript, so I’ve been refreshing modern Java: records, streams, and `java.util.concurrent`.”

------------------------------------------------------------------------

## 3. “How would X evaluate you?”: one answer for each perspective

Use the same structure every time: **what they’d praise → what they’d say I should improve → an example they’d cite → a rating if asked.**

### Your manager (current, AI Shopping) \[fill: name\]

> **Praise:** “Vinit is the person I give the hard cross-team problem to. He’ll come back with working code and a clear decision, not a slide deck.” They’d cite the evaluation platform and the operational audit.
>
> **Improve:** “Delegate earlier, and share drafts sooner.” *(W1 + W2)*
>
> **Rating:** “Probably an 8 out of 10. Strong on technical leverage and correctness. To get to 9 or 10 they’d want more visible multiplication through other engineers.”

### Your earlier Expedia manager (messaging platform / GenAI assistant) \[fill: name\]

> **Praise:** They’d point to the move from Azure NLU to the in-house GenAI agentic workflow with zero downtime, and to building the conversation debugger. “Delivers big platform changes safely.”
>
> **Improve:** “Bring product along earlier.” Possibly W3.

### Your Oracle manager \[fill: name\]

> **Praise:** “He built things other groups adopted. The console framework went to 15 teams, and he led the first JET JavaScript UIs at Oracle.” They’d also note his testing discipline.
>
> **Improve:** “Too much of a solo contributor. Should take on leading others.” That’s W1, and it’s consistent across 15 years, which is fine as long as you show the change.

### Peers / fellow engineers

> **Praise:** “His reviews catch real bugs: concurrency, data integrity, silent failures. Not style nitpicks.” They’d cite the architecture review where 4 of 8 findings were real defects.
>
> **Improve:** “His reviews can be very thorough. Sometimes more than the PR needs.” *(This is W2 seen from a peer’s side, which keeps you consistent.)*

### Partner teams (product, analytics)

> **Praise:** “He’s careful with numbers. He won’t let us overclaim.” *(The revenue causality story.)*
>
> **Improve:** “Sometimes we wanted a faster directional answer.” *(W2 again.)*

### People you’ve mentored or led (**they will ask this**)

> **Praise:** “He explains the *why* and gives you the decision log, not just the code.” **\[fill: a real mentee and a quote, ideally from a review or Slack\]**
>
> **Improve:** “He could let go sooner.” *(W1.)*

> **The consistency check:** every perspective’s “improve” item maps to W1, W2 or W3. If your manager’s answer introduced a brand-new weakness, the interviewer would notice.

### Rating follow-ups (common in this format)

- *“Rate yourself 1–10 as an engineer.”* → “8. Strong at platform design, quality and hands-on execution. Not 10, because my leverage through other people is still catching up with my leverage through code.”
- *“Why would your manager give you that rating and not higher?”* → name W1 with a specific instance.
- *“What did your last performance review say?”* → **\[fill: actual wording\]**. Use the real phrases, because a reference may repeat them word for word.
- *“Were you ever rated below expectations?”* → answer honestly. If yes, say what changed afterwards.

------------------------------------------------------------------------

## 4. “What did you learn from that?”: prepared for each major experience

They’ll pick an experience from your answers and ask what you learned. Have one sharp lesson ready for each. A lesson should be a **changed behavior**, not a platitude.

| Experience                                                                           | What happened                                          | What I learned / do differently now                                                                                                |
|--------------------------------------------------------------------------------------|--------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| **MS at UT Arlington**                                                               | Moved from electronics to CS in a new country \[fill\] | \[fill, e.g. “learned fast in an unfamiliar system; still my approach to new tech”\]                                               |
| **Oracle: ADF framework adopted by 15 groups**                                       | Built a shared console framework                       | Adoption comes from solving the common case well and making it easy to try. Mandates don’t do it.                                  |
| **Oracle: leading the first JET JavaScript UIs**                                     | Pioneered a new stack inside a large company           | Being first means writing the docs, examples and test patterns too, or nobody follows.                                             |
| **Oracle: sole contributor on assistant testing tools**                              | Owned a whole product area alone                       | Solo ownership is fast but fragile. Drove my W1 work.                                                                              |
| **Oracle → Expedia move**                                                            | Enterprise to consumer scale                           | Experiments and real traffic beat opinions. 30+ experiments on traveler interaction taught me that.                                |
| **Azure NLU → in-house GenAI agent, zero downtime**                                  | Large migration of a live self-service agent           | Migrate with shadow traffic and a rollback path. No big-bang cutover. Same method I later used for the destination migration plan. |
| **Interactive conversation debugger**                                                | Visualized a conversation’s path through the pipeline  | Observability is a product. Engineers adopt it when it answers their actual question in one click.                                 |
| **Hackathon idea → leadership approval and a possible patent** **\[fill: details\]** | Prototype picked up for full implementation            | A working demo persuades faster than a proposal.                                                                                   |
| **Shared evaluation platform**                                                       | Library, not a service                                 | Share contracts before you share infrastructure.                                                                                   |
| **Lost feedback writes**                                                             | About half silently dropped                            | “Logged success” isn’t success. Count what landed, not what was attempted.                                                         |
| **Trip Expert PRs never merged**                                                     | Built ahead of the adopter                             | Get commitment and an owner before building.                                                                                       |
| **The 0% tool-selection result**                                                     | Broken measurement looked like a regression            | Could-not-score must be explicit. A false zero is as dangerous as a false pass.                                                    |
| **Revenue causality pushback**                                                       | Wanted to overclaim lift                               | Bring a better number, not just an objection.                                                                                      |
| **Payload projection that lost meaning**                                             | Review caught a semantic error                         | Reshaping data that feeds a model is domain logic and needs golden tests.                                                          |

------------------------------------------------------------------------

## 5. Surviving the drill-down

After each answer, expect three to five follow-ups. Prepare for these patterns:

| Follow-up                                   | How to handle it                                                                                                   |
|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| “Give me another example.”                  | Have **two examples for each strength and weakness**, ideally one per company (see §2).                            |
| “When did that last happen?”                | Name a recent, dated instance, e.g. “last month on the PR gate design”.                                            |
| “What exactly did your manager say?”        | Quote the real review or 1:1 wording **\[fill\]**. Paraphrasing sounds made up.                                    |
| “How do you know that’s how peers see you?” | Point to evidence: review comments, Slack thanks, 360 feedback, launch posts by teammates.                         |
| “What are you doing about it *now*?”        | A current, concrete practice, such as the “only person who can change this” test, or draft-with-confidence-labels. |
| “Has that weakness ever cost you?”          | One specific instance of a delay, missed influence, or an unmerged PR.                                             |
| “What would you do differently?”            | Show a behavior change, not regret.                                                                                |
| “Why should I believe that?”                | Offer the reference: “You’ll hear the same from \[manager\].”                                                      |

**Golden rule:** if you don’t remember a detail, say so. “I don’t remember the exact number, it was roughly X” is fine. A confident invented detail that a reference contradicts is fatal in this format.

------------------------------------------------------------------------

## 6. More self-evaluation questions to prepare

| Question                                                             | Your answer, in short                                                                                                  |
|----------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| What do you do better than anyone on your team?                      | Turning a cross-team mess into one shared contract plus working code (S1).                                             |
| What feedback have you heard repeatedly?                             | Delegate earlier (W1). Consistent from Oracle to Expedia, which shows self-awareness.                                  |
| Where’s the gap between how you see yourself and how others see you? | I see thoroughness as care. Others sometimes experience it as slowness (W2).                                           |
| When were you most successful, and why?                              | The evaluation platform: clear problem, real autonomy, an adopter willing to go first.                                 |
| When were you least successful, and why?                             | Trip Expert online evals: no committed adopter (W3).                                                                   |
| What motivates you?                                                  | Building something many teams depend on, and making AI systems trustworthy.                                            |
| What demotivates you?                                                | Work measured by activity, not outcomes, and advisory roles with no building.                                          |
| What kind of manager brings out your best?                           | Gives a hard problem and real autonomy, and pushes me on delegation.                                                   |
| What kind of colleague do you struggle with?                         | People who ship without tests or overclaim results. I’ve learned to ask what pressure they’re under rather than judge. |
| How have you grown in the last two years?                            | From best individual builder to platform owner whose work others release and teach.                                    |
| What’s something you changed your mind on?                           | That one framework should be standardized everywhere first. I now standardize contracts first and frameworks later.    |
| What would your harshest critic say?                                 | “He holds everyone to his own standard of rigor, even when 80% is enough.”                                             |
| What did your education teach you that you still use?                | \[fill\]                                                                                                               |
| What are you least proud of?                                         | Not measuring impact from day one on the evaluation platform.                                                          |

------------------------------------------------------------------------

## 7. Claims in your 2024 resume that will get drilled

These come from `VinitAsherResume2024.docx`. In this interview format, **every number you’ve put on paper may be questioned and checked with references.** Be ready to explain each one, or drop it:

| Claim                                                              | Questions you’ll get                                                 | Risk                                                                                                                                  |
|--------------------------------------------------------------------|----------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| “Boost 7DRVR by 250% and incremental revenue by **\$15M ARR**”     | How was it measured? Was there a control? Your share vs. the team’s? | 🔴 Your own later notes warn against presenting self-selected engagement as causal revenue. Use this only if an A/B test supports it. |
| “Annual savings of **\$15M** with 0s downtime” (Azure NLU → GenAI) | What made up the savings? Net of LLM costs?                          | 🔴 Big number. Know exactly how it’s calculated.                                                                                      |
| “Boosted retention and TTFB for new users by **5×**”               | 5× compared to what baseline?                                        | 🟠                                                                                                                                    |
| “Reduced unfulfilled / incorrect fulfillment by **89%**”           | Over what period, and how was it measured?                           | 🟠                                                                                                                                    |
| “Reduced time-to-detect by **3×**”                                 | Before and after numbers?                                            | 🟡                                                                                                                                    |
| “Adopted by **15** engineering groups” (Oracle)                    | Which groups, and how did you know?                                  | 🟡 Probably fine. Have 2–3 names.                                                                                                     |
| “Coverage from 75% to 88%”                                         | —                                                                    | 🟢                                                                                                                                    |

> The 2024 resume and your newer Expedia portfolio use **different standards of evidence**. The portfolio is much more conservative. Choose the conservative version for C3, because a career-history interviewer will notice if your numbers shrink under questioning.

------------------------------------------------------------------------

## 8. Before the interview: fill these in

1.  Every **\[fill\]** above, especially manager names, your actual review wording, and a real mentee.
2.  Pull your **last two Expedia performance reviews** and any Oracle reviews you still have. Use their exact strength and improvement phrases in §3.
3.  **Choose your references** and ask them: “If someone asked you my top strength and my biggest area to improve, what would you say?” Then align §2 with their answers.
4.  Rehearse out loud: the career walkthrough (~2 minutes per job), then have someone ask “what would your manager say?” for each job.

## Public product references

- [Expedia trip planning — public product context](https://www.expedia.com/why/trip-planning). Related product context for the itinerary-planning story; not proof of the agent backend or evaluation SDK.
- [Expedia Ask Filter — related Expedia product context](https://www.expedia.com/product/ask-filter/). AI Filters and Property Q&A; no claim of personal ownership or contribution.

These pages provide public product context. They do not establish personal authorship, evaluation SDK implementation, backend architecture or performance results. The shared evaluation SDK was built in private repositories; direct contribution evidence remains separate.
