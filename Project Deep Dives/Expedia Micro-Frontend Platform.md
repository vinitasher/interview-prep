# Expedia Micro-Frontend Platform

[← All projects](Project%20Documents%20Index.md)

Vinit Asher · Project deep dive · Expedia Group · 2021 to 2023

Use this project for **developer platform**, **frontend architecture**, **adoption at scale** and **"tell me about something you scaled"** questions.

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

|                    |                                                                                                                                                               |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **What it is**     | An internal micro-frontend platform where teams build, deploy and host developer and partner applications inside one shared shell                             |
| **My role**        | Architect and lead engineer; designed the shell, the module contract and the deployment pipeline                                                              |
| **Team**           | Me plus 4 engineers on the platform; 50+ consuming teams                                                                                                      |
| **Stack**          | React, TypeScript, Webpack Module Federation, Node.js, Express, a CDN, a module registry service in Java Spring Boot, PostgreSQL, GitHub Actions, Datadog RUM |
| **Scale**          | 50+ teams, 150+ micro-apps, 3M+ monthly page views                                                                                                            |
| **Outcomes**       | New app from about three weeks to about two days; independent deploys in minutes; shared shell cut duplicated auth and navigation code                        |
| **Signature idea** | **Teams own their app; the platform owns the seams** (auth, navigation, design system, telemetry, deploys)                                                    |

------------------------------------------------------------------------

## 30-second version

I built and scaled an internal **micro-frontend platform** at Expedia. Developer and partner teams each needed web tools, and each team was rebuilding **auth, navigation, layout and deployment** from scratch. I designed a **shared shell** with a small **module contract**, so a team ships its app as an independently deployed module and gets **single sign-on, navigation, the design system and telemetry** for free. It grew to **more than fifty teams** and **three million monthly page views**, and a new app went from about **three weeks to two days**.

------------------------------------------------------------------------

## Two-minute walkthrough

Expedia has many internal and partner-facing tools: partner onboarding, content management, conversation tooling like **Conversation Studio**, reporting consoles. Each team built its own web app, with its **own login**, **own navigation** and **own deployment**. Partners saw a dozen different-looking portals, and every team spent weeks on plumbing before writing a feature.

I designed a **micro-frontend platform** around one rule: **teams own their app, the platform owns the seams**. There's a **shell application** that handles **single sign-on**, **permissions**, **navigation**, **theming** and **telemetry**. Each team builds a **micro-app** that implements a small **module contract**: a manifest with its routes, required permissions and version, and a mount and unmount function. Micro-apps are loaded at runtime with **Module Federation** from a **CDN**, so each team **deploys independently**, in minutes, without touching anyone else.

A **module registry** service holds which version of each app is live in each environment, so **rollback is a pointer change**, not a redeploy. And the shell gives every app **real-user monitoring** and **error tracking** tagged with the owning team.

The hard part was **isolation**: one bad app shouldn't take down the shell. So each app mounts inside an **error boundary**, shared libraries like React are **singletons with version ranges**, and the registry runs a **compatibility check** before an app goes live.

It grew to more than **fifty teams**, more than **a hundred and fifty micro-apps** and **three million page views a month**, and a new team could go from nothing to a deployed app in about **two days**.

------------------------------------------------------------------------

## The problem

- **Duplicated plumbing.** Every team rebuilt login, permissions, navigation and deployment. A new tool took about **three weeks** before the first feature.
- **Inconsistent partner experience.** Partners juggled separate portals with different looks and separate logins.
- **Coupled releases.** Teams that had tried to share one big frontend repo were blocked on each other's releases.
- **No visibility.** No common telemetry, so nobody knew which tools were used or broken.

------------------------------------------------------------------------

## What I owned and what the team owned

**I owned:** the architecture, the **module contract**, the **shell** core (auth, routing, error isolation), the **registry and release model**, the shared-dependency strategy, and the **onboarding template**. I also ran the design reviews with the first five adopting teams.

**The platform team owned:** the CLI and template generator, the design-system integration, the CDN and pipeline automation, and the documentation site.

**Consuming teams owned:** their apps, their APIs and their release decisions.

------------------------------------------------------------------------

## Architecture

### Diagram 1: System architecture

![Diagram 1](expedia-micro-frontend-platform-assets/diagram-1.svg)

### Diagram 2: Build, promote and roll back

![Diagram 2](expedia-micro-frontend-platform-assets/diagram-2.svg)

### Diagram 3: Page load and isolation

![Diagram 3](expedia-micro-frontend-platform-assets/diagram-3.svg)

**Components, in words you can say aloud:**

- **Shell.** Owns everything every app needs: login, permissions, navigation, theming, telemetry and error isolation.
- **Module contract.** Small on purpose: a **manifest** and **mount and unmount**. The shell passes a **context** with the user, permissions, locale and an event bus. Apps never reach into the shell's internals.
- **Runtime loading.** Apps are fetched from **immutable, versioned CDN paths**, so a deployed version never changes underneath anyone.
- **Registry.** The source of truth for **which version is live where**. Promotion and rollback are **pointer moves** with an audit log.
- **Shared dependencies.** React, the router and the design system are **singletons with semver ranges**; the registry rejects an app whose ranges conflict with the shell.
- **Isolation.** Each app mounts inside an **error boundary**, CSS is **scoped**, and a crashing app shows a fallback panel while the rest of the page keeps working.

------------------------------------------------------------------------

## Key decisions and trade-offs

### Jump to a decision or story

- [Runtime composition, not a monorepo or build-time composition](#1-runtime-composition-not-a-monorepo-or-build-time-composition)
- [A tiny contract](#2-a-tiny-contract)
- [Rollback as a pointer move](#3-rollback-as-a-pointer-move)
- [Server-side checks for permissions](#4-server-side-checks-for-permissions)
- [Hardest technical challenge](#hardest-technical-challenge)

### 1. Runtime composition, not a monorepo or build-time composition

**Alternatives:** one shared repo, or apps composed as npm packages at build time. Both **couple releases**: one team's change means rebuilding everyone. Runtime composition lets each team **deploy alone**. The trade-off is **runtime risk**, like version conflicts, which I handled with the registry's **compatibility checks** and singleton ranges.

### 2. A tiny contract

I kept the contract to a manifest plus mount and unmount, and resisted adding framework features to it. A **small contract** is easy to keep **backward compatible**, which matters when fifty teams depend on it. Everything else is opt-in libraries.

### 3. Rollback as a pointer move

Because bundles are immutable on the CDN, **rollback is changing one pointer** in the registry, which takes seconds and needs no rebuild. That made teams comfortable deploying **many times a day**.

### 4. Server-side checks for permissions

The shell hides routes a user can't access, but that's only **convenience**. Every app's **API still checks permissions** server-side. I made that explicit in the onboarding checklist, because a frontend check alone isn't security.

------------------------------------------------------------------------

## Hardest technical challenge

**Situation:** About eight months in, with around thirty teams on the platform, a team upgraded to a **new major version of React** in their app. Because React was a shared singleton, the shell loaded their version for everyone, and **several other apps broke** in production.

**Task:** Fix the incident and make sure **one team's dependency choice** could never break other teams again.

**Action:** I **rolled the app back** with a registry pointer change, which restored everything in under **five minutes**. Then I changed the model. Every manifest now declares **semver ranges** for shared dependencies, and the registry runs a **compatibility check** at promotion time: if an app's range doesn't overlap the shell's, it **can't go live**. For major upgrades, I added a **dual-version window**: the shell can host the old and new major side by side for one release cycle, with apps opting in. And every app gets a **smoke test in a real shell** in CI before promotion.

**Result:** We did the next React major upgrade across **all apps over six weeks** with **no cross-app breakage**.

**Learning:** In a shared platform, the most dangerous changes are the ones **one team can make for everybody**. Make those changes **checked by the platform**, not by goodwill.

------------------------------------------------------------------------

## Results and how we measured them

| Metric                     | Result                                                        | How it's measured                |
|----------------------------|---------------------------------------------------------------|----------------------------------|
| Adoption                   | **50+ teams**, **150+ micro-apps**                            | Registry                         |
| Traffic                    | **3M+ monthly page views**                                    | RUM telemetry in the shell       |
| Time to first deployed app | **About 3 weeks to about 2 days**                             | Onboarding tracker for new teams |
| Deploy frequency           | From about weekly to **several times a day** for active teams | Registry promotion log           |
| Rollback time              | **Seconds**, by pointer move                                  | Registry                         |
| Page load                  | p75 under **2.5 seconds** for the shell plus first app        | RUM                              |

------------------------------------------------------------------------

## What I'd do differently

1.  **Bundle-size budgets from day one.** Some apps shipped huge bundles before we enforced budgets in CI.
2.  **Contract tests owned by consumers.** Like the tracing-schema story later, consumer-owned tests in the shell's CI would have caught breaking shell changes sooner.
3.  **Fewer shared singletons.** I'd share only React, the router and the design system, and let everything else be bundled per app.

------------------------------------------------------------------------

## Interviewer follow-up questions

### Browse questions by topic

- **Design**
  - [Why micro-frontends? Aren't they overkill?](#why-micro-frontends-arent-they-overkill)
  - [How do micro-apps communicate?](#how-do-micro-apps-communicate)
- **Quality and reliability**
  - [How do you stop one app from slowing the whole page?](#how-do-you-stop-one-app-from-slowing-the-whole-page)
  - [How do you handle auth?](#how-do-you-handle-auth)
  - [How do you test it?](#how-do-you-test-it)
- **Ownership and adoption**
  - [How did you get fifty teams onto it?](#how-did-you-get-fifty-teams-onto-it)

#### Why micro-frontends? Aren't they overkill?

Related section · [Runtime composition, not a monorepo or build-time composition](#1-runtime-composition-not-a-monorepo-or-build-time-composition)

For one team, yes. We had **fifty teams** with **different release schedules** building tools for the **same users**. The main benefit was **independent deployment** with a **consistent experience**. If teams didn't need to deploy independently, I'd use a single app with good module boundaries.

##### How do micro-apps communicate?

Related section · [A tiny contract](#2-a-tiny-contract)

As little as possible. The shell provides a **typed event bus** for a few cross-app events, like "user changed partner account", and **URL state** for navigation. Apps don't import each other's code; if two apps share logic, it becomes a **library** with its own version.

###### How do you stop one app from slowing the whole page?

Related section · [Diagram 3: Page load and isolation](#diagram-3-page-load-and-isolation)

**Lazy loading**, so an app's code loads only when its route is opened; **bundle-size budgets** in CI; and **RUM per app**, so the owning team sees their own load time. An app over budget gets flagged before promotion.

###### How do you handle auth?

Related section · [Server-side checks for permissions](#4-server-side-checks-for-permissions)

The shell does **OIDC single sign-on** and holds the session. Apps get a **short-lived token** through the context for their API calls. The shell hides routes the user can't access, but every API **checks permissions server-side**.

###### How do you test it?

Related section · [Diagram 2: Build, promote and roll back](#diagram-2-build-promote-and-roll-back)

Each app has its own unit tests. Before promotion, CI loads the app **in a real shell** and runs a **smoke test**. The shell itself has **contract tests** for the mount API, so a shell change that would break apps fails in our CI.

###### How did you get fifty teams onto it?

Related section · [Results and how we measured them](#results-and-how-we-measured-them)

The first five were teams with the most pain, and I **worked with them directly**. Then a **template generator** that produced a deployable app in one command, and a docs site with examples. After that, adoption was mostly **word of mouth**: two days to a working app is a hard offer to turn down.

------------------------------------------------------------------------

## Details to verify

These are reasonable assumptions written into the answers. Adjust any that differ: the 2021 to 2023 dates, Module Federation and the Spring Boot registry, team size (you plus four), 150+ micro-apps, three weeks to two days, the React major-version incident, and the 2.5-second p75.

## Updates

Record substantive corrections with the date and a link to the updated section. See [how to maintain the guides](Project%20Documents%20Index.md#maintaining-the-guides).
