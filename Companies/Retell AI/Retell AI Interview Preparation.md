# Retell AI \| Interview Preparation

### Contents

- [Retell AI \| Interview Preparation](#retell-ai-interview-preparation)
  - [Core message](#core-message)
  - [1. Tell me about yourself](#tell-me-about-yourself)
  - [2. What have you built recently?](#what-have-you-built-recently)
  - [3. Why Retell?](#why-retell)
  - [4. Why a startup, and why leave Expedia?](#why-a-startup-and-why-leave-expedia)
  - [5. What are your strongest technologies?](#what-are-your-strongest-technologies)
  - [6. Have you worked on real-time voice systems?](#have-you-worked-on-real-time-voice-systems)
  - [7. Explain a complex concept to a nontechnical person](#explain-a-complex-concept-to-a-nontechnical-person)
  - [8. What is a database index?](#what-is-a-database-index)
  - [9. Logistics](#logistics)
  - [10. Questions to ask](#questions-to-ask)
  - [Final rehearsal notes](#final-rehearsal-notes)
  - [Sources and preparation basis](#sources-and-preparation-basis)

*Vinit Asher • Recruiter screen • October 19, 2026*

## Core message

I build the shared infrastructure that makes conversational AI measurable, debuggable, and reliable.

These are spoken-answer drafts based on documented Expedia contributions. Adapt motivation statements to your actual preferences. The exact role and interviewer have not been confirmed.

## 1. Tell me about yourself

*Target: about 90 seconds*

Most recently, I was a Principal Software Engineer at Expedia, where I led architecture and development across our agentic AI and engineering platforms.

My role spanned setting technical strategy, designing scalable distributed systems, staying hands-on in the code, and driving alignment across multiple engineering and product teams.

One of my major initiatives was building a suite of AI agents across Expedia, Hotels.com and Vrbo, covering trip planning, search and customer service. Together, those agents contributed over 50 million dollars in top-line impact and 15 million dollars in cost savings.

Beyond customer-facing products, a big part of my role was building reusable foundations. For example, I led the AI evaluation platform that's now used by more than 10 engineering teams to test and ship agents with confidence.

What I enjoy most is spotting problems that several teams are solving on their own, and turning them into platform capabilities that speed everyone up while making systems more reliable and consistent. I’m interested in bringing that experience to real-time voice, where responsiveness and reliability are immediately visible to the customer.

## 2. What have you built recently?

*Target: 60–90 seconds*

One recent project was a shared evaluation platform for conversational AI agents at Expedia. Different agents had their own evaluation runners, data formats, and scoring logic. That made it difficult to reuse evaluators and understand whether a change actually improved behavior.

My contribution was building the shared Python infrastructure and evaluator contracts, then integrating them into a production itinerary-planning agent. It supported offline testing, production scoring, and feedback linked to the original agent traces.

The main technical challenge was standardizing evaluation without forcing every agent to use the same runtime. I separated the common evaluation contract from the agent-specific integration, so teams could preserve their implementation while producing consistent inputs for evaluation.

The concrete outcome was a working production adopter using shared infrastructure for scheduled evaluation and online quality signals. Engineers could also trace a score back to the agent execution, dataset, and judge configuration, making failures easier to investigate.

### Follow-up: What did you personally own?

I implemented the shared evaluation plumbing, reusable evaluator behavior, and the itinerary-planner integration. Other teams owned their agents and specialized quality improvements.

## 3. Why Retell?

*Target: 30–45 seconds*

Retell interests me because voice brings together conversational AI and demanding systems engineering. A response can be technically correct and still create a poor experience if it arrives too late, loses context, or handles a failure badly.

At Expedia, I’ve worked on making agent behavior measurable and traceable. I’d like to bring that experience closer to the real-time execution path—helping engineers ship quickly while understanding the effect on conversation quality and reliability.

I’m also drawn to the small-team ownership you describe, where an engineer can take a problem from architecture through implementation and production.

## 4. Why a startup, and why leave Expedia?

*Target: 30 seconds*

Expedia has given me valuable experience with production AI and shared infrastructure across teams. For my next role, I’m looking for a tighter connection between engineering decisions and customer outcomes.

I want to stay hands-on, own a meaningful problem end to end, and get fast feedback from real usage. A smaller team appeals to me because I enjoy making architectural decisions and also doing the implementation and operational work needed to make them succeed.

## 5. What are your strongest technologies?

My strongest recent hands-on work is Python for AI platform infrastructure—typed libraries, evaluation runners, integrations, and observability. I’ve also worked with LangSmith traces and experiments to investigate agent behavior.

Beyond individual tools, my strength is designing clear contracts between components and making systems easier to test and debug. I’d bring that foundation while learning the parts of Retell’s stack that are less familiar.

> **Personalize:** Add Java and backend frameworks if they represent your strongest production experience. Retell lists TypeScript and Python for backend work and React for frontend; do not imply equal depth in all three.

## 6. Have you worked on real-time voice systems?

*Use this answer if you have not worked directly on voice systems.*

My recent experience is in conversational AI and its supporting platform infrastructure. Voice would be a new domain for me. The transferable experience is in evaluating multi-turn behavior, tracing failures across components, and building reusable infrastructure. I’d need to deepen my knowledge of audio streaming, turn-taking, and telephony, and that learning opportunity is part of the attraction.

## 7. Explain a complex concept to a nontechnical person

Testing an AI assistant is like training a customer-service representative. Checking whether they speak clearly isn’t enough—you also need to know whether they understood the request, used the right information, and completed the task.

I built infrastructure that runs those checks consistently and lets us replay the interaction when something goes wrong. That helps engineers understand what to fix before making the assistant available more broadly.

## 8. What is a database index?

A database index is like the index at the back of a book. Instead of reading every page to find a topic, you use the index to find the relevant pages directly.

In a database, it can make lookups much faster by avoiding a scan of every row. The tradeoff is additional storage and extra work when data changes, because the index must also be updated.

## 9. Logistics

Prepare factual, one-sentence answers for each item below.

- **Current location:** \_\_\_\_\_\_\_\_\_\_\_\_

- **Onsite availability / relocation:** \_\_\_\_\_\_\_\_\_\_\_\_

- **Work authorization / sponsorship:** \_\_\_\_\_\_\_\_\_\_\_\_

- **Notice period / earliest start date:** \_\_\_\_\_\_\_\_\_\_\_\_

- **Compensation:** “I’m evaluating the scope and the overall cash-and-equity package. What range is budgeted for this role?”

## 10. Questions to ask

- “What is the most important engineering problem you want this person to own in the first six months?”

- “What does a typical working week look like for this team, including onsite, on-call, and weekend expectations?”

## Final rehearsal notes

Prioritize your one-minute introduction, your project story, and your reason for choosing Retell. Answer the question, give one concrete example, and pause for follow-up.

Lead with production adoption and traceability. Your evidence supports those outcomes; it does not establish a personal percentage improvement in accuracy, latency, or revenue. Distinguish your implementation from broader team results.

## Sources and preparation basis

Retell careers: https://www.retellai.com/careers — checked October 19, 2026 for voice-agent focus, ownership, office location, and technology stack. Confirm the interview format and working schedule directly with the recruiter.

Personal contributions: Expedia resume-support/interview-agent-impact-metrics.md and associated evidence portfolio. This preparation document generalizes internal details and excludes confidential performance figures.
