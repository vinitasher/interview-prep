# Scout AI Recruiter Screen Preparation

Recruiter-screen drafts for Scout AI, moved here from the [Expedia Agent Project Interview Guide](../../Project%20Deep%20Dives/Expedia%20Agent%20Guide/Expedia%20Agent%20Project%20Interview%20Guide.md). Shared answers live in [Behavioral Questions](../../General%20Preparation/Behavioral%20Questions.md).

Choose the emphasis that sounds most like me, then rehearse it naturally. These are practice prompts, not a confirmed Scout interview script. The core project answers remain the source for deeper follow-ups.

Company assumption: Scout AI at scoutco.ai. Its [company page](https://scoutco.ai/company/) describes defense robotics and its Fury foundation model. The actual role and my reasons for pursuing it are still to confirm. Motivation options below are proposed directions, not established personal convictions.

## Tell me about yourself

> **Answer:** use the standard intro in [Tell Me About Yourself](../../General%20Preparation/Tell%20Me%20About%20Yourself.md).

## Why Scout AI

Question Q53

**Preferred combined answer** What interests me about Scout is the opportunity to work on AI systems that move from understanding a request to taking useful actions. At Expedia, I worked on agent workflows, tool selection, and evaluation, and redesigned evaluation infrastructure so other teams could own their pipelines. Scout brings together the areas I want to build on: hands-on agent engineering, reliability and evaluation, and technical decisions that help multiple teams deliver. I’d like to apply that experience while developing a deeper understanding of the constraints of physical systems.

The preferred answer combines my selected technical interests. The role remains unconfirmed, and no personal defense-mission motivation is assumed. The alternatives below remain rehearsal choices; use additional motivations only if accurate.

**Reliable agent execution** What interests me technically is the challenge of making agent decisions reliable when they lead to actions in the physical world. My experience is in orchestration, state, tool boundaries, and evaluation, and I’d like to understand how those responsibilities fit this role at Scout. My personal reason for pursuing the defense mission is \[honest reason, after deciding whether this mission is a fit\].

**Shared agent infrastructure** I’m interested in the infrastructure that lets teams build, evaluate, and operate agents consistently. At Expedia, I worked on both agent workflows and an evaluation SDK that let teams own their pipelines. If this role has a similar platform focus, that is a connection I’d like to explore; the mission and role fit I would emphasize are \[my actual reasons\].

**A deliberate domain transition** Scout would be a move into a different domain for me, so I’d want to be clear about both the attraction and the learning involved. The technical connection is reliable agent software, while the physical-system requirements would need domain expertise and different validation. I’m considering that move because \[specific true motivation\], and I’d like to understand the role’s boundaries and expectations.

## Why consider leaving Expedia

Question Q54

The actual reason is not supplied. Choose a structure that fits the truth; do not imply dissatisfaction, a planned departure, or a particular career goal unless accurate.

**Growth in scope** I’ve valued the chance to work on agent systems and evaluation at Expedia. I’m exploring a next step because \[actual reason\], and I’m looking for \[specific scope or responsibility\]. I’d like to understand whether this role offers that fit.

**Work I want to focus on** The part of my recent work I’d like to build on is \[agent reliability, shared infrastructure, developer productivity, or another true priority\]. My reason for considering a change is \[actual reason\]. I’m evaluating opportunities against that priority rather than assuming every agent role is the same.

**Direct and neutral** My reason for exploring is \[brief factual explanation\]. At Expedia, I can point to meaningful work in agent workflows and evaluation; for my next role, the factors I’m weighing are \[actual priorities\]. I’d be happy to discuss how those line up with this team.

## The most relevant system I built

Question Q55

Use the existing architecture and evaluation stories for detail: Q08 Q20 Q50 and Q03 Q35 Q47.

**Agent workflow** The closest example is Expedia’s travel-planning agent. I implemented a model-centered tool-selection workflow to handle evolving requests and cross-turn references that the earlier fixed workflow struggled with. I built the comparison pipeline on common simulated conversations and participated in the gradual rollout.

**Evaluation platform** I’d highlight the evaluation platform redesign. The earlier Kubernetes and Spark approach became awkward for setup and local execution as more squads worked in parallel, so I revisited the requirements and designed a Python-native pipeline and SDK. Teams could reuse datasets and own their evaluation pipelines in their agent repositories.

**Context and correctness** I’d use the travel agent’s context and personalization work. The challenge was keeping current intent, trip facts, conversation state, and historical preferences distinct as the traveler changed their mind. That provides a concrete discussion of state, freshness, and correctness, including the stale-hotel incident and the transition test added with its fix.

## What I personally owned

Question Q56

Use Q01 Q37 Q48 for the full ownership boundaries. Preserve the difference between implemented, designed, influenced, and participated in.

**Implementation ownership** I personally implemented the updated model-centered tool-selection workflow and built the evaluation comparison pipeline. I participated in the production rollout. I would separate those changes from the domain services and broader platform work owned by other teams.

**Platform design ownership** In evaluation-platform work, I chose the earlier Kubernetes and Spark approach and later revisited that decision. I designed the Python-native pipeline and SDK around easier integration and team-owned pipelines. For implementation or deployment details beyond that, I’d be precise about the parts I personally delivered.

**Cross team decision making** One contribution was helping the data and ML teams align on personalization behavior. I brought the conversation back to the traveler journey and the freshness requirement, and we agreed on loading at conversation start with periodic refresh. I’d distinguish that influence from the exact implementation work, which I still need to pin down for this story.

## How I make agents reliable

Question Q57

Existing depth: Q07, Q03 Q35 Q47, Q10, and Q32. Do not turn suggested controls into deployed guarantees.

**Evaluation before rollout** I combine representative conversations with checks on task completion and actual behavior, rather than judging the fluency of a few responses. For the workflow change, I built a pipeline comparing the same simulated cases against the earlier approach and participated in gradual production rollout. I’d explain the failure slices and evidence behind a release decision before claiming an improvement.

**State transitions and regression cases** A concrete failure was recommendations using an earlier hotel after the traveler changed the selection. The confirmed cause was stale context; the response updated context handling and added a transition regression test. My investigation included traces and dependency behavior, and I’d be clear about which fix and rollout steps I personally owned.

**Execution boundaries** I look at state authority, tool contracts, bounded execution, and the difference between provisional output and confirmed completion. I distinguish a prompt instruction from a control enforced in code, then use evaluation and traces to test what actually happens. The existing guide separates implemented mechanisms from stronger controls I would propose.

## Ambiguity and changing requirements

Question Q58

Existing depth: Q02 Q06 Q38 and Q42. These are two distinct stories, not separate claims about one event.

**A shared user scenario** In the personalization discussion, teams differed on whether to retrieve preferences every turn or reuse context. I used a traveler changing from museums to outdoor activities to separate the immediate intent requirement from stored-preference freshness. We agreed on conversation-start loading with periodic refresh, which let us ship without per-turn retrieval.

**Revisiting requirements as adoption grows** My initial evaluation-platform choice worked for one agent with close collaboration. As more squads worked in parallel, setup and local execution became more important than I had appreciated. I revisited the requirements and designed a Python-native SDK approach that let teams own their pipelines instead of making the platform team build each one.

**A repeatable approach** I first make the user outcome and acceptance criteria concrete, then separate a requirement from someone’s preferred implementation. I use representative scenarios to expose tradeoffs and keep the next step small enough to revisit. The personalization decision and evaluation SDK redesign are examples I can use to explain that approach.

## How my experience transfers to robotics

Question Q59

The transfer is software experience. Direct robotics, control, perception, embedded, or hardware experience is not established here; add it only if independently confirmed.

**Orchestration and state** The clearest transfer is orchestration: explicit state, clear tool contracts, and handling failures and changing inputs. I’ve worked on those problems in conversational agents. Physical actions bring different consequences, so I’d work with robotics specialists on the operational and safety requirements rather than assume the same validation is sufficient.

**Evaluation and feedback** I can bring experience comparing agent versions on common cases, inspecting failures, and connecting results to rollout decisions. For robotics, that would need domain-specific scenarios, simulation or hardware evidence as appropriate, and operational validation. My contribution would be the software evaluation discipline while learning the team’s physical-system requirements.

**Team interfaces and learning** My strongest contribution would be at the software boundaries: how an agent receives trusted context, chooses permitted tools, reports outcomes, and exposes enough evidence to debug a failure. I’d first clarify where this role interfaces with perception, control, hardware, and operations. I’d describe any direct experience in those areas separately rather than imply that travel-agent work covers them.

## Location availability compensation and authorization

Question Q60

Fill in verified personal facts before using any option. No location flexibility, start date, compensation target, authorization, sponsorship, or clearance status is assumed.

**Direct facts** I’m based in \[city and state\], and my work-arrangement preference is \[onsite, hybrid, or remote; actual constraints\]. My earliest realistic start is \[date or notice period\]. My compensation expectation is \[range and base-versus-total basis\]. My work authorization is \[status\], and I \[do or do not\] need sponsorship \[now or later\].

**Constraints first** My location and work-arrangement constraints are \[facts\], and I could start \[timing\]. For compensation, my target is \[range and basis\], with \[actual flexibility, if any\]. My authorization and sponsorship situation is \[precise facts\]. I’d like to compare those with the role’s requirements.

**Clarify the role before completing the discussion** My confirmed logistics are \[location\], \[work-arrangement constraints\], \[start timing\], and \[authorization and sponsorship facts\]. Before giving a compensation expectation, I’d like to understand the level, location requirements, and package structure. My answer after that discussion would be \[honest expectation or decision\].

## Personal inputs to finish these drafts

Confirm the exact Scout role and which responsibilities attract me; my genuine reason for exploring and comfort with the defense mission; and the logistics above. Choose one emphasis per question after filling those gaps. Keep unverified metrics and responsibilities out of the spoken answer.
