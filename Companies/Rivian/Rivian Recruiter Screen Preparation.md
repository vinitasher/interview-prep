# Rivian Recruiter Screen Preparation

Vinit Asher • Prepared November 16, 2026 • Assumed role: Staff / Principal AI Engineer or AI engineering leader in Rivian's software org (Palo Alto), most likely on Rivian Assistant, the agentic framework, or Enterprise Applied AI. **Confirm the exact title, team, and level on the call.**

[Rivian brief](#rivian-in-2-minutes-read-before-the-call)[Tell me about yourself](#1-tell-me-about-yourself-60-seconds)[Why Rivian](#2-why-rivian)[What you know](#4-what-do-you-know-about-rivian)[Comp](#10-compensation)[Logistics](#11-logistics)[Questions to ask](#12-questions-to-ask)

## Rivian in 2 minutes (read before the call)

|                              |                                                                                                                                                                                                                                                                                                                                                                                       |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Mission                      | "Keep the world adventurous forever." EVs for adventure plus a sustainability mission. Founder and CEO **RJ Scaringe**.                                                                                                                                                                                                                                                               |
| Products                     | **R1T** truck, **R1S** SUV, **EDV** commercial van (Amazon), and the new mid-size **R2** SUV (deliveries began ~June 10, 2026; Launch Edition \$57,990, ~\$45K versions coming). R3 / R3X to follow.                                                                                                                                                                                  |
| Q3 2026 (Oct 29)             | Record **19,248 deliveries**; revenue **\$2.155B (+38% YoY)**; **R2 is now the best seller**. Software & services revenue **\$605M at 42% margin**. 2026 delivery guidance raised to **67K to 70K**. Still loss-making on EBITDA; automotive gross loss due to R2 ramp.                                                                                                               |
| CEO framing (Nov 10)         | RJ calls **2027 an "inflection year"** because of R2 scale and autonomy.                                                                                                                                                                                                                                                                                                              |
| Autonomy & AI Day (Dec 2025) | In-house chip **RAP1** and **Gen 3 Autonomy Computer** (1,600 TOPS); LiDAR on future R2; end-to-end **Large Driving Model** with a fleet **data flywheel**; **Universal Hands-Free** on 3.5M+ miles of roads; **Autonomy+** at \$2,500 or \$49.99/month; goal of eyes-off driving in 2027 and "personal L4".                                                                          |
| Rivian Assistant             | Agentic voice assistant ("Hey Rivian") that **talks to every vehicle system**, keeps conversation context, does multi-step tasks, and uses an **in-house agentic framework** to call third-party apps (first: **Google Calendar**). Mixes in-house edge models with frontier LLMs. Rolled out to R1 on May 12, 2026; on R2 it can run **fully offline** on the infotainment computer. |
| Rivian Unified Intelligence  | Company-wide multi-modal data foundation behind new features, predictive maintenance, and an **AI diagnostic assistant** for service technicians (coming to the app for self-service).                                                                                                                                                                                                |
| Partners                     | **Volkswagen JV** (Rivian and VW Group Technology, up to \$5.8B), co-led by Rivian CSO **Wassym Bensaid**; builds the zonal software/electrical architecture for VW, Audi, Porsche, Scout, first VW cars ~2027. **Uber**: up to \$1.25B, 10K autonomous R2 robotaxis (option for 40K more), SF and Miami in 2028.                                                                     |
| Headwinds to know            | Not yet profitable; small layoffs in June 2026 (\<2%, service and customer teams); Georgia plant still under construction; autonomy execution risk. Don't raise these; just don't be surprised.                                                                                                                                                                                       |
| Software hub                 | **Palo Alto** (software, autonomy, AI, JV). Other sites: Irvine (HQ), Normal IL (plant), Georgia (plant).                                                                                                                                                                                                                                                                             |

## 1. Tell me about yourself (60 seconds)

> Most recently, I was a **Principal Software Engineer at Expedia**, where I led architecture and development across our **agentic AI and engineering platforms**.  
>   
> My role spanned setting **technical strategy**, designing **scalable distributed systems**, staying **hands-on in the code**, and driving **alignment across multiple engineering and product teams**.  
>   
> One of my major initiatives was building a **suite of AI agents across Expedia, Hotels.com and Vrbo**, covering trip planning, search and customer service. Together, those agents contributed **over 50 million dollars in top-line impact** and **15 million dollars in cost savings**.  
>   
> Beyond customer-facing products, a big part of my role was building **reusable foundations**. For example, I led the **AI evaluation platform** that's now used by **more than 10 engineering teams** to test and ship agents with confidence.  
>   
> What I enjoy most is spotting problems that several teams are solving on their own, and turning them into **platform capabilities** that speed everyone up while making systems more reliable and consistent. That's exactly the problem Rivian is solving with Rivian Assistant and its agentic framework, which is why I was excited to talk.

If the role is a people-manager role, swap the last sentence for: "I lead by setting a clear quality bar and giving engineers real ownership, and I'd love to do that for a team building AI that runs in the car."

## 2. Why Rivian?

> Three reasons. First, the **product moment**. R2 just became Rivian's best seller and RJ has called 2027 an inflection year, so the software you build now reaches far more people very quickly. Second, Rivian is doing **agentic AI in a place where it really has to work**. Rivian Assistant talks to every system in the vehicle, does multi-step tasks, calls apps like Google Calendar through an in-house agentic framework, and on R2 it can even run offline. Getting tool selection, context, latency, and safety right in a moving car is the hardest and most interesting version of the problem I've been working on at Expedia. Third, the **mission and the vertical integration**. Rivian owns its silicon, its software stack, and its data, from the autonomy computer to Rivian Unified Intelligence, and it's sharing that architecture with Volkswagen. I want to build AI where engineering decisions matter end to end, for a company whose mission I believe in.

## 3. Why are you looking?

> I've had a great run at Expedia taking agentic AI from prototypes into production and building the evaluation and platform pieces around it. I'm looking for the next, harder version of that problem: AI that's part of a physical product, where quality, latency, and safety really matter and where I can own a meaningful piece of the system. Rivian is one of very few places doing that at real scale.

## 4. What do you know about Rivian?

> Rivian started with the R1T and R1S, built the electric delivery van with Amazon, and this June started delivering R2, which in Q3 already outsold both R1 and the van and helped drive record deliveries and 38 percent revenue growth. What stands out to me is how much Rivian is a **software and AI company**: software and services were over 600 million dollars last quarter, it designed its own autonomy chip, it's training a Large Driving Model from fleet data, and it launched Rivian Assistant as a truly agentic in-car assistant. The Volkswagen joint venture and the Uber robotaxi deal tell me other companies see Rivian's architecture as best in class too.

## 5. Tell me about a project you're proud of

> **Situation:** At Expedia, each AI agent team tested quality its own way, so nobody could compare agents or catch regressions before release. **Task:** I owned building one shared evaluation platform and proving it on our production trip-planning agent. **Action:** I defined common evaluator contracts, built offline runs on simulated multi-turn conversations, and added online scoring linked to production traces, so every score points back to the exact model, prompt, and configuration that produced it. I kept agent-specific checks with the agent team so the platform stayed general. **Result:** The trip-planning agent adopted it first; we could see quality per release, catch tool-selection and grounding regressions before customers did, and other teams had a working reference to adopt.

Rivian bridge, if there's time: "The same approach maps directly to an in-car assistant: simulate conversations, check that the right vehicle function was called with the right arguments, and gate releases on it before an over-the-air update ships."

## 6. What's your AI / agentic experience?

> My work sits on the engineering around LLM agents. On the trip-planning agent I worked on the **model-driven tool-selection workflow**, where the model chooses among tools like search, itinerary changes, and pricing, and on how **short-term and long-term memory** are kept separate so the agent remembers the conversation and the traveler's preferences without mixing them. I built deterministic evaluators and LLM-as-judge scoring, tracing, and a pipeline that compares agent versions on simulated conversations. At Oracle I worked on Digital Assistant, which was intent, dialog, and skill routing for enterprises, so I've seen conversational AI from the rule-based era to agents. For Rivian, I'd bring that to things like reliable tool calls into vehicle systems, guardrails on what the assistant is allowed to do while driving, and evaluation that runs before every OTA release.

## 7. No automotive experience. Why would you succeed here?

> That's fair, I haven't shipped car software. But the hard parts of Rivian Assistant are the parts I know well: an agent that has to pick the right tool, keep context, respect permissions, and be measurably reliable. The vehicle-specific pieces, like functional safety, hardware constraints, and on-device models, are things I'd learn from experts on the team, and I've learned new domains quickly before, going from enterprise integration at Oracle to consumer travel at Expedia. I'd spend my first months listening and shipping something small.

## 8. Leadership style / IC or manager?

> I lead with **clarity and ownership**. I make the goal and the quality bar explicit, give people real ownership of a component, and stay close enough to the code to unblock them and make good calls on trade-offs. In platform work I usually didn't have authority over the teams using my systems, so I learned to **influence with data, prototypes, and making the other team's life easier**. I'm most energized by a senior technical leadership role that shapes direction and stays hands-on, and I'm open to leading a team if that's what this role needs. How does Rivian split technical leadership and people management at this level?

## 9. Pace and ambiguity

> I like it. Expedia's AI work moved fast, with models and frameworks changing month to month, so I'm used to making a decision with incomplete information, building in a way to measure it, and changing course when the data says to. A company ramping a new vehicle while shipping AI over the air needs exactly that mix of speed and discipline.

## 10. Compensation

> I'm focused on finding the right role, and I'd like to understand the scope and level first. **Could you share the range budgeted for this position, including base, bonus, and equity?**

If pushed:

> Based on my experience leading AI engineering in the Bay Area, I'm targeting a total package in the **\[\$X to \$Y\]** range, and I'm flexible on the mix of base and equity for the right role.

Reference point: Rivian's posted range for a **Staff AI Engineer, Commercial Technology** in California is **\$206,500 to \$258,100 base**, plus annual bonus and equity (RSUs). Principal or Director roles should sit above that; ask the recruiter to confirm the level. Fill in your own number before the call.

## 11. Logistics

> I'm based in the **Bay Area**, so **Palo Alto** works well, and I'm happy to be in the office as the team needs. I'm **authorized to work in the US**. My notice period is about **three to four weeks**. I'm in conversations with a few other companies, so it would help to understand your timeline.

Confirm your own work-authorization details, notice period, and in-office expectations before using this. Rivian software roles in Palo Alto are typically listed as on-site; ask how many days.

## 12. Questions to ask

1.  Which team is this role on: Rivian Assistant and the agentic framework, Rivian Unified Intelligence, autonomy, Enterprise AI, or the Volkswagen joint venture?
2.  What problem should this person solve in the first year, and how will success be measured?
3.  How does the team evaluate assistant quality and safety before an over-the-air release today?
4.  How is work split between on-device models on R2 and cloud models, and between in-house and frontier LLMs?
5.  What's the level and reporting line, and how big is the team?
6.  Is the role on-site in Palo Alto, and how many days a week?
7.  What are the interview steps and the timeline?

## Quick lines to have ready

- **One-line pitch:** "I take agentic AI from demo to dependable production: tool contracts, evaluation, and guardrails."
- **Favorite thing about Rivian Assistant:** "It's a real agent, not voice commands. It talks to every vehicle system and can do multi-step tasks, like texting a friend a restaurant with your ETA."
- **If asked if you own a Rivian:** answer honestly; if not, "Not yet, but I've test-driven / followed the R2 closely." Only say test-driven if true.
- **Avoid:** criticizing Tesla or other OEMs, guessing about confidential roadmap, or bringing up layoffs or losses.

## Sources

- [RivianTrackr: Q3 2026 earnings](https://riviantrackr.com/news/rivian-q3-2026-earnings/)
- [CNBC: RJ Scaringe on 2027 as an inflection year (Nov 10, 2026)](https://www.cnbc.com/2026/11/10/rivian-r2-autonomy-2027-rj-scaringe.html)
- [Rivian: Autonomy & AI Day](https://rivian.com/stories/rivian-autonomy-ai-day)
- [InsideEVs: Rivian Assistant rollout](https://insideevs.com/news/795539/rivian-assistant-launch-r1-r2-2026/)
- [TechCrunch: Uber and Rivian robotaxi deal](https://techcrunch.com/2026/03/19/uber-taps-rivian-to-build-robotaxis-in-deal-worth-up-to-1-25b/)
- [Rivian and VW joint venture](https://driveteslacanada.ca/news/volkswagen-and-rivian-kick-off-5-8-billion-joint-venture/)
- [electrive: June 2026 restructuring and R2 launch](https://www.electrive.com/2026/06/17/rivian-cuts-hundreds-of-jobs-despite-r2-launch/)
- [Rivian Staff AI Engineer posting (salary range)](https://ev.careers/jobs/321201276-staff-ai-engineer-commercial-technology)
