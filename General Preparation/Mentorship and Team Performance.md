# Mentorship and Team Performance

Vinit Asher · Hiring manager answer · December 7, 2026 · For "How do you mentor and grow engineers?", "How do you improve team performance?" and "How do you raise the bar?"

At a **Staff or Principal Engineer level**, mentorship should extend beyond mentoring individual engineers. Show how you raise the engineering maturity, operational excellence and productivity of the entire organization.

Position the answer around three dimensions: **individual development, team enablement and organizational engineering excellence.** Then back it with one concrete story: the mentoring story in [Behavioral Questions](Behavioral%20Questions.md#24-how-do-you-mentor-and-grow-engineers) for the individual level, and the examples below for the team and organization levels.

```mermaid
flowchart TB
    i["Individual development<br/>judgment, architecture, ownership"] --> t["Team enablement<br/>on-call, observability, toil, developer experience"]
    t --> o["Organizational excellence<br/>platforms, standards, reusable AI skills"]
    o --> m["Measured by how well the organization runs<br/>without my direct involvement"]
```

## Recommended consolidated answer

**How do you approach mentorship and improving overall team performance?**

> I think about mentorship at three different levels.
>
> **At the individual level**, I focus on developing technical judgment, architectural thinking and ownership. I tailor my mentorship to the individual's maturity and progressively give them more complex and ambiguous problems to solve.
>
> **At the team level**, I focus on identifying systemic bottlenecks that prevent engineers from operating effectively. This could involve improving production on-call, standardizing observability, reducing operational toil, improving developer experience or establishing better engineering practices.
>
> **At the organizational level**, I focus on scaling expertise through reusable platforms, common engineering standards, reference implementations and, increasingly, reusable AI skills that encapsulate institutional knowledge.
>
> For example, at Expedia, I worked on standardizing observability practices, building conversation debugging capabilities that reduced MTTD and MTTR by 70%, and creating an evaluation platform that enabled more than 10 teams to independently evaluate their AI applications, with onboarding taking less than a day when their evaluation data was ready.
>
> Ultimately, I measure my effectiveness not just by what I deliver personally, but by how much more effectively the organization can operate without requiring my direct involvement.

Your differentiator: **you don't just mentor engineers; you build mechanisms that continuously make engineers better.**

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

## 6. How to measure the impact of your mentorship

At the Principal level, articulate measurable outcomes beyond individual career progression.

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
| 6 | Individual mentorship of junior engineers | Talent development |
| 7 | Engineering standards and automated quality gates | Engineering culture |

## Before you use this

- The evaluation platform, conversation debugger, observability standardization and micro-frontend platform are grounded in your Expedia experience. The reusable AI skills and the other initiatives are talking points: present them as completed accomplishments only where you actually implemented them.
- The 70% MTTD and MTTR figure is from your resume. As the [Conversation Debugger](../Project%20Deep%20Dives/Expedia%20Conversation%20Debugger.md) deep dive notes, use it only if you can name where it came from.
