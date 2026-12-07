# Headway Recruiter Screen Preparation

Vinit Asher • Prepared November 23, 2026 • Assumed role: Staff / Principal AI Engineer or AI engineering leader at Headway (mental health care network), most likely on the Patient team (AI-assisted intake and matching), the Provider team (AI-assisted notes in the EHR), or the internal AI platform "Eddy". **Confirm the exact title, team, level, and location on the call.**

[Headway brief](#brief)[Tell me about yourself](#q1)[Why Headway](#q2)[What you know](#q4)[AI experience](#q6)[Comp](#comp)[Logistics](#logistics)[Questions to ask](#ask)

## Headway in 2 minutes (read before the call)

[TABLE]

## 1. Tell me about yourself (60 seconds)

> Most recently, I was a **Principal Software Engineer at Expedia**, where I led architecture and development across our **agentic AI and engineering platforms**.  
>   
> My role spanned setting **technical strategy**, designing **scalable distributed systems**, staying **hands-on in the code**, and driving **alignment across multiple engineering and product teams**.  
>   
> One of my major initiatives was building a **suite of AI agents across Expedia, Hotels.com and Vrbo**, covering trip planning, search and customer service. Together, those agents contributed **over 50 million dollars in top-line impact** and **15 million dollars in cost savings**.  
>   
> Beyond customer-facing products, a big part of my role was building **reusable foundations**. For example, I led the **AI evaluation platform** that's now used by **more than 10 engineering teams** to test and ship agents with confidence.  
>   
> What I enjoy most is spotting problems that several teams are solving on their own, and turning them into **platform capabilities** that speed everyone up while making systems more reliable and consistent. Reliable, trustworthy AI is exactly the bar mental health care demands, which is why I was excited to talk with Headway.

For a leadership role, swap the last sentence for: "I lead by making the quality bar explicit and giving engineers real ownership, and I'd love to do that for a team building AI that clinicians and patients can trust."

## 2. Why Headway?

> Three reasons. First, the **mission and the model**. Most therapists don't take insurance because the paperwork is brutal, so people who need care can't afford it. Headway fixed that at the infrastructure level, and now it's the largest mental health network in the country with over seventy thousand providers. That's a problem I care about, and the scale means the work reaches a lot of people. Second, Headway is using AI in the **right place**: removing administrative friction around care, not replacing clinicians. AI-assisted notes, where the provider stays in control and the note is formatted for the insurer, went past two hundred thousand notes in under two months. That tells me the team ships carefully and providers trust it. Third, the **timing**. With Eddy as an internal AI platform and the Tezi team joining, Headway is building its AI foundation right now. Evaluation, guardrails, and agents that do operational work with a human in the loop are exactly what I've been building at Expedia, and I'd love to help shape that foundation early.

## 3. Why are you looking?

> I've had a great run at Expedia taking agentic AI from prototypes into production and building the evaluation and platform pieces around it. I'm looking for the next version of that problem, where AI quality really matters to people's lives and where I can own a meaningful part of the system. Healthcare raises the bar on safety, privacy, and evaluation, and that's the kind of challenge I want next.

Use only if it matches your real reason; add one factual sentence if something specific is driving the move.

## 4. What do you know about Headway?

> Headway is a mental health care network that makes it easy for therapists and psychiatric providers to take insurance. Headway handles credentialing, benefits verification, billing, and claims, so providers can focus on care and patients can usually book an in-network appointment within a couple of days. It's really a three-sided platform between patients, providers, and payers, and it's now the largest mental health network in the U.S. It also offers providers a free EHR with telehealth, scheduling, and AI-assisted notes. On the AI side, I read about Eddy, the internal healthcare-safe AI platform, and the acquisition of the Tezi team to bring AI agents to patient matching and provider operations. And I liked that the credentialing workflows were rebuilt on Temporal, because durable workflows are a great foundation for agents doing real operational work.

## 5. Tell me about a project you're proud of

> **Situation:** At Expedia, each AI agent team tested quality its own way, so we couldn't compare agents or catch regressions consistently before release. **Task:** I owned building shared evaluation infrastructure and proving it on our production itinerary-planning agent. **Action:** I defined common evaluator contracts, built offline runs on simulated multi-turn conversations, and added online scoring linked to production traces, so every score points back to the exact model, prompt, and configuration that produced it. I kept agent-specific checks with the agent team so the platform stayed general. Later I redesigned it from a heavy service into a Python-native SDK that teams run in their own repositories, which made adoption much easier. **Result:** The itinerary agent moved onto shared offline and online evaluation, we could see quality release over release and catch tool-selection and grounding regressions before customers did, and another team onboarded on its own from the reference integration.

Headway bridge: "The same approach fits AI-assisted notes or intake: a test set reviewed by clinicians, checks that a note is faithful to what the provider entered and meets payer requirements, and a release gate before anything reaches a provider."

## 6. What's your AI / agentic experience?

> My work is on the engineering that makes LLM agents reliable. On the trip-planning agent I implemented the **model-driven tool-selection workflow**, where the model chooses among tools like search, itinerary changes, and pricing, and a **comparison pipeline** that runs agent versions side by side on simulated conversations before a release. I worked on keeping **short-term and long-term memory** separate, so the agent remembers the conversation and the traveler's preferences without mixing them up. I built deterministic evaluators and LLM-as-judge scoring tied to traces. At Oracle I worked on Digital Assistant, so I've seen conversational AI go from intents and dialog flows to agents. At Headway I'd bring that to things like AI-assisted intake that hands off to a human whenever there's risk, provider matching that's explainable, notes that stay faithful to the provider's input, and agents that take admin work off providers' plates, all with evaluation and audit trails built in.

## 7. You haven't worked in healthcare. Why would you succeed?

> That's fair, I haven't shipped clinical software. But the hard parts of AI at Headway are ones I know well: getting an AI system to be measurably reliable, keeping a human in control, tracing every output back to its inputs, and protecting sensitive data. Travel has its own version of that with payments and personal data. HIPAA, payer rules, and clinical judgment are things I'd learn from the clinical, compliance, and operations experts, and I'd start by listening to providers. I've learned new domains quickly before, going from enterprise integration at Oracle to consumer travel at Expedia.

## 8. How do you think about AI safety in a sensitive domain?

> I start from the idea that AI should **support** the clinician and the patient, never make clinical decisions on its own. In practice that means three things. A human reviews anything that matters, like a provider editing an AI-drafted note before it's submitted. The system knows its limits: if intake detects risk signals, it hands off to a person and surfaces crisis resources immediately instead of trying to handle it. And everything is measured and auditable, with evaluation sets reviewed by clinicians, monitoring in production, and minimal PHI sent to any model, with access controls and logging. That's also how I'd earn providers' trust, which Headway clearly has done with the notes feature.

## 9. Leadership style / IC or manager?

> I lead with **clarity and ownership**. I make the goal and the quality bar explicit, give people real ownership of a component, and stay close enough to the code to unblock them and make good trade-off calls. In platform work I usually didn't have authority over the teams using my systems, so I learned to **influence with data, prototypes, and by making the other team's life easier**. I'm most energized by a senior technical leadership role that sets direction and stays hands-on, and I'm open to leading a team if the role needs it. How does Headway split technical leadership and people management at this level?

## 10. Pace, remote work, and ambiguity

> I like moving fast with discipline. In Expedia's AI work, models and frameworks changed month to month, so I'm used to making a decision with incomplete information, measuring it, and changing course when the data says to. I've also worked across time zones and distributed teams for years, so I'm comfortable writing things down, async design reviews, and keeping a remote team aligned.

## 11. Compensation

> I'm focused on finding the right role, and I'd like to understand the scope and level first. **Could you share the range budgeted for this position, including base, bonus, and equity?**

If pushed:

> Based on my experience leading AI engineering, I'm targeting a total package in the **\[\$X to \$Y\]** range, and I'm flexible on the mix of base and equity for the right role.

Reference points (historical postings, early 2026): **AI Staff Software Engineer (Patient)** base **\$224,000 to \$280,000**; **Staff Machine Learning Engineer** base **\$257,600 to \$322,000**; both plus equity. Headway is private (last valued at \$2.3B), so ask about equity type, the latest valuation or 409A, vesting, and refresh grants. A Principal or Director role should sit above Staff. Fill in your own number before the call.

## 12. Logistics

> I'm based in the **Bay Area**, so remote or the San Francisco office both work, and I'm happy to travel to New York when the team gets together. I'm **authorized to work in the US**. My notice period is about **three to four weeks**. I'm in conversations with a few other companies, so it would help to understand your timeline.

Confirm your work authorization, notice period, and travel limits before using this. Ask whether the next step is the live-coding round and which language it uses (Headway's stack is Python and TypeScript, so check whether Java is allowed).

## 13. Questions to ask

1.  Which team is this role on: Patient (intake and matching), Provider (EHR and notes), Payer, or the AI platform behind Eddy?
2.  What should this person accomplish in the first year, and how will success be measured?
3.  How does Headway evaluate AI quality and safety today, and how are clinicians involved in that?
4.  How is the Tezi team's agent work being folded into the roadmap?
5.  What's the level and reporting line, and how big is the team?
6.  Is the role fully remote, and how often do teams meet in person?
7.  What are the interview steps, what language can I use in the live-coding round, and what's the timeline?

## Quick lines to have ready

- **One-line pitch:** "I take agentic AI from demo to dependable production: clear tool contracts, evaluation, and guardrails."
- **Favorite Headway detail:** "AI-assisted notes keep the provider in control and format the note for the insurer. It's AI removing paperwork, not replacing judgment."
- **If asked about personal connection to mental health:** share only what you're comfortable with; "I've seen how hard it is for people to find affordable care" is enough.
- **Avoid:** "AI therapist", claiming HIPAA expertise you don't have, criticizing competitors (Alma, Grow Therapy, SonderMind, Rula), or guessing about confidential roadmap.

## Sources

- [PR Newswire: Headway acquires team behind Tezi (Mar 31, 2026)](https://www.prnewswire.com/news-releases/headway-acquires-team-behind-tezi-to-advance-human-centered-ai-in-mental-health-care-302729806.html)
- [Fierce Healthcare: EHR with AI-assisted notes and telehealth](https://www.fiercehealthcare.com/health-tech/headway-expands-ehr-ai-assisted-notes-embedded-telehealth)
- [Headway engineering blog (Eddy, Temporal credentialing, CTO)](https://headway.co/blog/tech)
- [AI Staff Software Engineer (Patient) posting](https://builtin.com/job/ai-staff-software-engineer-patient/8381956)
- [Staff Machine Learning Engineer posting](https://builtin.com/job/staff-machine-learning-engineer/7225905)
- [Perspective AI: Headway AI strategy (third-party analysis; funding figures)](https://getperspective.ai/blog/headway-ai-strategy-mental-health-network-intake-2026)
- [Headway jobs on Greenhouse](https://job-boards.greenhouse.io/headway/jobs/5789969004)

Provider counts differ by date (60,000+ in 2025 coverage, 70,000+ in March 2026). Funding total and valuation come from Built In and third-party coverage, not a Headway release.
