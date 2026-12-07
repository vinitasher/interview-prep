# Improving the Team Day to Day

Vinit Asher · Hiring manager answer · December 7, 2026 · For "Beyond mentoring, what do you do to make the team better?", "How do you improve team productivity?", "How do you raise the bar?" and "What do you do outside your own deliverables?"

Mentoring individual engineers is its own answer: see the story in [Behavioral Questions](Behavioral%20Questions.md#24-how-do-you-mentor-and-grow-engineers). This answer is about everything else you do to improve the day-to-day life of the team: fewer pages and faster debugging, less toil, shared tools, and standards that make the right choice the default. At a **Staff or Principal Engineer level**, that's the stronger signal: you raise the engineering maturity, operational excellence and productivity of the whole organization, not just one engineer.

```mermaid
flowchart LR
    pain["Day-to-day friction<br/>noisy on-call, slow debugging, toil, repeated reviews"] --> mech["Mechanisms I build<br/>runbooks and SLOs, shared observability,<br/>debugging tools, reusable AI skills, quality gates"]
    mech --> out["Team runs better without me<br/>faster recovery, less toil, consistent quality"]
```

## Recommended consolidated answer

**Beyond mentoring, what do you do to improve your team's day-to-day work?**

> I look for the things that make every engineer's week harder, and I fix them with mechanisms rather than heroics.
>
> **On-call is the first place I look.** I treat it as a feedback loop, not just support duty: cut noisy and non-actionable alerts, write runbooks for the incidents that keep coming back, set SLO-based alerts, and run blameless postmortems with tracked actions. The goal is that any engineer on the team can diagnose and fix a production issue without waiting for one of two experts.
>
> **Then I make the system easy to understand.** At Expedia I standardized observability context, metrics and dashboards across teams, and built conversation debugging tooling that reduced MTTD and MTTR by 70%.
>
> **I turn repeated expert work into shared tools.** That's what the evaluation platform was: more than 10 teams evaluate their AI applications on their own, and onboarding takes less than a day once their evaluation data is ready. Increasingly I do the same with reusable AI skills, encoding how our best engineers review a design or debug an incident so the whole team gets that help, while people stay accountable for the decisions.
>
> **And I make quality the default.** Review checklists, production-readiness reviews and automated CI quality gates mean good engineering doesn't depend on whether I was in the room.
>
> I measure it by how the team works without me: fewer pages, faster recovery, shorter lead times and fewer escalations to the same few people.

Your differentiator: **you don't just help engineers one at a time; you build mechanisms that make every engineer's day better.**

## 1. Improving production on-call maturity

A strong example of technical leadership because it directly affects engineering productivity, customer experience and team morale.

- Analyzing recurring production incidents and identifying systemic problems.
- Improving signal-to-noise ratio by eliminating noisy and non-actionable alerts.
- Creating standardized troubleshooting runbooks.
- Establishing incident severity classifications and escalation mechanisms.
- Conducting blameless postmortems and tracking corrective actions.
- Mentoring engineers on production debugging and incident management.
- Establishing SLOs and actionable alerts rather than relying exclusively on infrastructure metrics.

**Interview talking point:**

> One area where I actively invest in improving team performance is operational excellence. I look at on-call not simply as a production support responsibility, but as a feedback mechanism for identifying architectural and operational deficiencies. My objective is to make every engineer capable of independently diagnosing and resolving production issues without relying on a handful of subject matter experts.

Connect this to the [Conversation Debugger](../Project%20Deep%20Dives/Expedia%20Conversation%20Debugger.md), which helped reduce MTTD and MTTR by 70%.

## 2. Creating reusable AI skills to improve developer productivity

Particularly relevant for engineering leadership interviews today: reusable AI skills, workflows and contextual instructions that encapsulate team-specific engineering knowledge.

| AI skill | Purpose |
|---|---|
| Code review | Enforce team-specific engineering standards and identify common issues. |
| System design review | Evaluate scalability, reliability and architectural trade-offs. |
| Production debugging | Analyze logs, traces and metrics to identify potential root causes. |
| Test generation | Generate unit, integration and failure-scenario tests. |
| Service bootstrapping | Create services that follow established architectural patterns. |
| Security review | Identify common vulnerabilities and insecure implementations. |
| Agent evaluation | Generate evaluation datasets, failure scenarios and evaluation metrics. |
| Documentation | Generate and maintain technical documentation from codebases. |
| Incident investigation | Correlate deployments, infrastructure changes and production anomalies. |

**Interview talking point:**

> Rather than limiting AI adoption to individual developer productivity, I think about institutionalizing engineering knowledge through reusable AI skills. For example, a senior engineer's expertise in reviewing distributed systems or debugging production incidents can be encoded into reusable workflows that benefit the entire team.
>
> This allows us to democratize expertise, improve consistency and reduce the dependency on senior engineers for repetitive activities, while still maintaining human accountability for critical decisions.

## 3. Standardizing observability across teams

Directly aligned with the [Observability Standardization](../Project%20Deep%20Dives/Expedia%20Observability%20Standardization.md) work at Expedia.

- Establishing a common observability context across distributed services.
- Standardizing logging, metrics and distributed tracing.
- Creating reusable Grafana dashboard templates.
- Establishing correlation IDs across service boundaries.
- Defining business-level and system-level health metrics.
- Providing production-readiness guidelines for new services.
- Teaching engineers how to investigate issues using telemetry.

For agentic AI systems, extend this to monitoring tool execution, token consumption, model latency, agent handoffs, conversation failures and response quality.

**Interview talking point:**

> I noticed that individual teams often implemented observability differently, which made debugging cross-service issues challenging. I worked on standardizing observability context, metrics and dashboards so that engineers had a consistent way to understand system behavior.
>
> The larger objective was not just improving observability but enabling engineers to independently troubleshoot complex distributed systems and make data-driven engineering decisions.

## 4. Establishing engineering quality standards

Instead of personally reviewing every implementation, create mechanisms that continuously enforce engineering excellence: architecture review checklists, API design guidelines, production-readiness reviews, backward-compatibility standards, testing strategies, reliability patterns and automated CI/CD quality gates.

**Interview talking point:**

> As a Principal Engineer, I don't want engineering quality to depend on whether I participated in a particular design or code review. I want to establish standards and automated guardrails that make the right engineering decisions the default behavior across the organization.

The [AI Evaluation Platform](../Project%20Deep%20Dives/Expedia%20AI%20Evaluation%20Platform.md) is a particularly good example: standardized evaluation contracts, CI/CD integration, judge calibration and adoption across more than 10 engineering teams.

## 5. Other engineering leadership initiatives worth discussing

| Initiative | How it improves team performance |
|---|---|
| **Engineering onboarding** | Reduce time for new engineers to become productive through templates, documentation and starter projects. |
| **Architecture review forums** | Develop architectural thinking and expose engineers to problems outside their immediate scope. |
| **Technical debt management** | Establish a systematic approach to identifying, prioritizing and addressing technical debt. |
| **Developer experience** | Reduce local setup time, build times, testing friction and deployment complexity. |
| **Knowledge-sharing sessions** | Create opportunities for engineers to share expertise across teams. |
| **Engineering metrics** | Identify bottlenecks using deployment frequency, change lead time, failed deployment recovery time and change failure rate. |
| **Ownership development** | Develop engineers into domain owners and subject matter experts. |
| **Platform enablement** | Build reusable abstractions rather than having teams independently solve the same problems. |
| **Cost optimization** | Help engineers understand infrastructure costs, model consumption and unit economics. |
| **Incident simulation** | Conduct game days and failure simulations to improve operational preparedness. |
| **Experimentation culture** | Encourage hypothesis-driven development, measurable outcomes and incremental delivery. |
| **Succession planning** | Reduce knowledge concentration and eliminate single points of human dependency. |
| **Reducing toil** | Automate repetitive operational tasks so engineers can focus on higher-value work. |
| **Technical decision-making** | Introduce RFCs and architecture decision records to improve transparency and alignment. |

## 6. How to measure the impact

At the Principal level, articulate measurable outcomes, not just activity.

| Dimension | Success metrics |
|---|---|
| Operational excellence | MTTD, MTTR, incident frequency, actionable alerts |
| Developer productivity | Lead time, build time, onboarding time, PR turnaround |
| Engineering quality | Escaped defects, change failure rate, regression frequency |
| Knowledge distribution | Number of independent domain owners, reduced escalations |
| Platform adoption | Number of teams onboarded, integration time |
| AI adoption | Task completion time, review effectiveness, defect rates |
| Individual growth | Increased scope, independent decision-making, ownership |

## Your strongest examples, in order

| Rank | Example | Leadership signal |
|---|---|---|
| 1 | Evaluation platform adopted by more than 10 teams | Organizational enablement |
| 2 | Production debugging and on-call improvements | Operational excellence |
| 3 | Reusable AI skills and workflows | AI-driven engineering productivity |
| 4 | Observability standardization | Cross-team technical leadership |
| 5 | Micro-frontend platform adopted by 50+ teams | Engineering leverage at scale |
| 6 | Engineering standards and automated quality gates | Engineering culture |

## Before you use this

- The evaluation platform, conversation debugger, observability standardization and micro-frontend platform are grounded in your Expedia experience. The reusable AI skills and the other initiatives are talking points: present them as completed accomplishments only where you actually implemented them.
- The 70% MTTD and MTTR figure is from your resume. As the [Conversation Debugger](../Project%20Deep%20Dives/Expedia%20Conversation%20Debugger.md) deep dive notes, use it only if you can name where it came from.
