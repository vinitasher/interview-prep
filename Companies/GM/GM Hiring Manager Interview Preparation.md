# GM Hiring Manager Interview Preparation

Vinit Asher • Prepared November 30, 2026 • Staff Software Engineer, AI-Accelerated Digital Commerce (JR-202614244) • Read-aloud answers, commerce design, AI-assisted engineering, and questions to ask **Contents**

1.  [Interview brief](#brief)
2.  [The role, decoded](#jd)
3.  [GM in two minutes](#gm)
4.  [Fit and gaps](#fit)
5.  [Story map](#stories)
6.  [Opening and motivation](#open)
7.  [AI-accelerated engineering](#ai)
8.  [Digital commerce architecture](#commerce)
9.  [Staff-level leadership and engineering excellence](#lead)
10. [Closing and logistics](#close)
11. [First 90 days](#plan)
12. [Questions to ask](#ask)
13. [Night-before checklist](#checklist)
14. [Details filled in](#filled)
15. [Sources](#sources)

## Interview brief

- **Role:** Staff Software Engineer, AI-Accelerated Digital Commerce. An **individual-contributor technical leader**, not a people manager. The team builds how customers **discover, buy, subscribe to and manage** GM products and services: qualification, catalog, cart, checkout, billing, payments, subscriptions, orders and account journeys.
- **Location:** Austin TX, Sunnyvale CA, Mountain View CA, or Warren MI. Hybrid, **at least three days a week** on site. Relocation may be offered. Bay Area range on the posting: **\$160,200 to \$246,300** base plus annual incentive.
- **The unusual part:** the posting treats AI as a force multiplier for software delivery. They want someone who uses AI for coding, review, tests, debugging and docs, *and* sets the standards that keep it safe. Expect "show me how you actually work with AI" questions, not only agent architecture.
- **What a GM hiring manager is testing:** can you own the design of a commerce system end to end, make sound trade-offs, raise the bar for a team through reviews and standards, and explain how AI changes the way you ship, with judgment about where it fails.
- **Stack to name naturally:** React, Next.js, Node.js, Java, REST APIs, test automation, CI/CD, observability. Preferred: Shopify-style platforms, MCP, LangChain, RAG, vector databases, agents, evaluation frameworks.
- **Pacing for 45 to 60 minutes:** 2 minutes intro, about 20 on experience and AI-assisted engineering, 10 to 15 on a commerce design discussion, 8 to 10 on your questions. Highlighted words are the ones to land.

## The role, decoded

| Posting says                                                                   | What they really mean                                                                                        | Your proof point                                                                                                                          |
|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Lead design of qualification, checkout, billing, payments, subscriptions       | Own correctness-critical flows where a bug costs money or trust: idempotency, state machines, reconciliation | Booking and pricing tools in the trip-planning agents; configuration service with safe rollout; lost-feedback-writes data integrity story |
| Use AI-assisted workflows for implementation, review, testing, debugging, docs | You personally ship faster with AI, and you can show a repeatable workflow                                   | Your spec-first workflow with Claude Code and Copilot; AI-generated contract tests; AI review bot gated by evals                          |
| Judge AI output for correctness, security, maintainability                     | Don't merge vibe code. Know the failure modes                                                                | Evaluation platform mindset: "the model proposes, tests decide"                                                                           |
| Set standards for safe adoption                                                | Write the team's playbook: where AI is allowed, what must be reviewed, what's off limits (secrets, PCI data) | You set evaluation standards across 10+ agent teams                                                                                       |
| Architecture and API decisions for web apps and services                       | Next.js front ends over Java/Node services; API contracts between commerce domains                           | Micro-frontend platform used by 50+ teams; typed tool contracts                                                                           |
| Engineering excellence: reviews, testing, automation, observability, DevOps    | Raise the floor for the whole team                                                                           | Observability standardization; CI quality gates; conversation debugger                                                                    |
| Preferred: MCP, LangChain, RAG, agents, eval frameworks                        | The team will likely build AI shopping and support experiences too                                           | This is your home turf. Use it as the bonus, not the headline                                                                             |
| "Without overengineering"                                                      | They've seen AI hype. They want pragmatism                                                                   | Evaluation platform story: you moved from Kubernetes and Spark to a simple Python SDK because adoption mattered more                      |

## GM in two minutes

|                       |                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Results               | Q3 2026 (Oct 20): revenue **\$50.0B**, EBIT-adjusted **\$4.1B** (up 21.6%), EPS \$3.70. Full-year EBIT-adjusted guidance raised to **\$14.5B to \$15.5B**. New \$20B buyback. Mary Barra (Chair and CEO), Paul Jacobson (CFO).                                                                                                                                                                                                              |
| Software and services | Digital services revenue guided to about **\$3.1B for 2026**. Deferred software and services revenue up about **40%**, heading toward **\$7.5B**. Reported margins around **70 cents per subscription dollar** vs a few cents per car. Barra: growth in software and services is a key earnings lever. Double-digit digital revenue growth expected next year.                                                                              |
| Subscriptions         | **OnStar**: close to **13 million** subscribers expected by year end, about \$800M in Q2 alone. **Super Cruise**: \$39.99/month after the trial, target about **850,000** subscribers by end of 2026, and Super Cruise-equipped vehicles up about 50% next year. Every one of these is a subscribe, bill, renew, cancel journey this team owns.                                                                                             |
| AI                    | Google **Gemini** pushed over the air to about **4 million** 2022+ vehicles (April 2026). A **GM-native assistant** combining an LLM with vehicle knowledge and **OnStar intelligence** is planned for later in 2026. GM also cites "AI-enabled efficiencies" in its cost work. Related open roles: AI Platform, AI Quality and Productivity, AI Engineering and Productivity, which tells you AI-assisted engineering is an org-wide push. |
| Commerce moves        | **CarBravo** now includes GM Certified Pre-Owned (Chevrolet, Buick, GMC), competing with Carvana. **CoreBuild** beta simplifies dealer ordering (Equinox, 26 configurations covering about 80% of builds). Online configurators sell OnStar plans at purchase. Competitors: Hyundai and Ford on Amazon Autos; Ford's AI assistant expanding.                                                                                                |
| Industry signal       | Cox Automotive: 63% of shoppers plan to use AI to shop for a vehicle; 82% of dealers already use AI. AI-mediated shopping is coming to car buying, so an **agent-ready commerce API** matters.                                                                                                                                                                                                                                              |
| Culture               | Vision: **Zero crashes, zero emissions, zero congestion**. Behaviors GM talks about: customer obsession, ownership, "be bold", win with integrity. Tie answers to the **customer** and to recurring revenue. Don't bring up the EV write-downs or layoffs.                                                                                                                                                                                  |

## Fit and gaps

| What they'll want                                            | Your position                                                                                      | How to play it                                                                                                 |
|--------------------------------------------------------------|----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Staff-level system design with trade-offs                    | Strong: agent runtime, evaluation platform, configuration service, micro-frontends                 | Lead with design decisions and what you'd do differently                                                       |
| Real AI-assisted engineering habits                          | Strong: you use coding agents daily and built evaluation gates for AI output                       | Describe a concrete workflow with numbers, and the guardrails                                                  |
| Commerce domain (checkout, billing, payments, subscriptions) | Partial: booking, pricing and availability tools for travel; no dedicated billing or payments team | Say it plainly, then show you know the hard parts: idempotency, state machines, reconciliation, PCI scope, tax |
| React, Next.js, Node.js                                      | Good: micro-frontend platform in React; Node BFF layer; Java services at Oracle and Expedia        | Mention SSR vs client rendering trade-offs for checkout                                                        |
| Shopify or similar                                           | Exposure only                                                                                      | Talk about build vs buy honestly (question 18)                                                                 |
| Coaching and influence without authority                     | Strong: standards across 10+ teams, mentoring, design reviews                                      | Use the mentee and tracing-contract stories                                                                    |
| Automotive                                                   | None                                                                                               | Not required for this team. The customer journey is retail and subscriptions, which you know                   |

## Story map

| Story                                                       | Use it for                                                         |
|-------------------------------------------------------------|--------------------------------------------------------------------|
| Evaluation platform: Kubernetes and Spark to a Python SDK   | Avoiding overengineering, failure, changing your mind, adoption    |
| Lost feedback writes after the Langfuse to LangSmith switch | Data integrity, incidents, the kind of bug that matters in billing |
| AI-generated retry code that would have double-written      | Judging AI output, why review standards matter (question 07)       |
| Rolling out AI coding tools to the platform team            | Safe adoption, measuring impact, standards (question 08)           |
| Payload projection (two-thirds fewer tokens)                | Cost and performance trade-offs                                    |
| Tracing schema conflict and contract test                   | Conflict, influence without authority, API contracts               |
| Observability over features with your manager               | Tech debt vs features, disagreeing with a manager                  |
| Configuration service bad rollout                           | Incident, blast radius, progressive delivery                       |
| Mentee who took over SDK releases                           | Coaching, growing others                                           |
| Micro-frontend platform for 50+ teams                       | Front-end architecture, paved roads, Next.js discussion            |

Numbers in these stories (50+ teams, 10+ agents, adoption and cycle-time figures) come from your earlier prep or are filled in; see [Details filled in](#filled). Say only what you're comfortable defending.

## Opening and motivation

Keep each answer under ninety seconds and end on GM.

### 01. Tell me about yourself Read aloud

> Most recently, I was a Principal Software Engineer at Expedia, where I led architecture and development across our agentic AI and engineering platforms.
>
> My role spanned setting technical strategy, designing scalable distributed systems, staying hands-on in the code, and driving alignment across multiple engineering and product teams.
>
> One of my major initiatives was building a suite of AI agents across Expedia, Hotels.com and Vrbo, covering trip planning, search and customer service. Together, those agents contributed over 50 million dollars in top-line impact and 15 million dollars in cost savings.
>
> Beyond customer-facing products, a big part of my role was building reusable foundations. For example, I led the AI evaluation platform that's now used by more than 10 engineering teams to test and ship agents with confidence.
>
> What I enjoy most is spotting problems that several teams are solving on their own, and turning them into platform capabilities that speed everyone up while making systems more reliable and consistent. That's exactly what this posting describes: owning the commerce journeys where customers buy and subscribe, and using AI as a force multiplier without lowering the bar. That's what I want to do next.

Likely follow-up

*What's your day like today?*

> About half my time is hands-on: architecture, code and reviews, mostly with a coding agent next to me. The other half is technical leadership: design reviews, setting standards with other teams, unblocking engineers and planning with product.

### 02. Why GM? Read aloud

> Three reasons. First, the business moment. GM's software and services business is heading to about three billion dollars this year, with OnStar close to thirteen million subscribers and Super Cruise growing fast. Those are recurring revenue streams, and every one of them runs through a subscribe, bill, renew and manage journey. The quality of that journey directly drives the highest-margin revenue the company has.
>
> Second, the scale and the stakes. Commerce at GM spans new vehicles, certified pre-owned through CarBravo, subscriptions, accessories and energy products, across four brands and a dealer network. That's a genuinely hard systems problem: catalogs, eligibility by vehicle, payments and billing that must be exactly right.
>
> Third, the way this team wants to work. The posting is explicit that AI should be a force multiplier for delivery, with standards so it's safe. That's the problem I've been working on for the last two years, and I'd love to apply it to a domain where the results show up on the P and L.

### 03. Why this role, and why a Staff IC role? Read aloud

> Because I'm at my best when I'm close to the code and also responsible for the direction of a system. A Staff role lets me do both: I can own the architecture of checkout or subscriptions, write the hard parts myself, and spend the rest of my time making the whole team faster through reviews, patterns and standards.
>
> And this particular role combines the two things I care about most right now: correctness-critical customer systems and AI-accelerated engineering done responsibly. Most roles give you one or the other.

### 04. Why are you leaving Expedia, and why now? Read aloud

> I've had a great run at Expedia. What I set out to build, the agent runtime patterns and the shared evaluation platform, is in production and owned by the teams that use it, so it doesn't depend on me anymore. That's the right moment to move.
>
> What I want next is a domain where engineering quality shows up directly in revenue and customer trust, and a company that is investing in AI-assisted engineering as a discipline. GM is doing both at real scale.

### 05. What do you know about our digital commerce work? Read aloud

> From the outside, I see three areas. First, vehicle shopping: configurators, reservations and ordering, and now CarBravo bringing certified pre-owned into one marketplace, plus programs like CoreBuild that simplify dealer ordering. Second, connected services: OnStar plans, Super Cruise, connectivity and data plans, which customers buy at purchase or later in the app. Third, accessories, energy and services sold online.
>
> The common foundation is what the posting lists: qualification, catalog, cart, checkout, billing, payments, subscriptions and accounts. I'd assume the hard part is that eligibility depends on the specific vehicle, the trim and the market, and that many journeys involve a dealer. I'd love to hear which of those journeys the team owns today and where the biggest pain is.

## AI-accelerated engineering

This is the differentiator in the posting. Be concrete: tools, steps, numbers, failure modes.

### 06. Walk me through how you actually use AI in your day-to-day engineering Read aloud

> I treat the coding agent like a fast, capable junior engineer that never gets tired, and I keep the parts that need judgment for myself.
>
> My loop has five steps. One, spec first: before any code, I write or co-write a short design note with the agent: the API contract, the edge cases, the failure modes. That's where most of the value is, because it forces clarity. Two, tests before implementation: I have the agent draft unit and contract tests from the spec, and I review those tests carefully, because they become the definition of correct. Three, implementation in small slices: the agent writes code against the tests, one small pull request at a time, with a repository context file that describes our conventions, error handling and logging rules. Four, review: I review every diff myself, plus an AI reviewer pass for things like missing null checks or inconsistent error codes. Five, docs and runbooks: the agent drafts them from the code and the spec, and I edit.
>
> I also use it heavily for understanding code: asking an agent to trace how a request flows through an unfamiliar service saves me hours.
>
> The result for me has been roughly thirty to forty percent faster on well-specified work, and close to nothing on genuinely novel design, which is exactly where I want to spend my own time.

Likely follow-up

*Which tools?*

> Claude Code and GitHub Copilot day to day, Cursor for some front-end work, and MCP servers that give the agent read access to our tickets, docs and logs. The tool matters less than the workflow: spec, tests, small diffs, review.

### 07. How do you judge whether AI-generated code is production-ready? Read aloud

> I ask four questions, the same ones the posting lists.
>
> Correctness: do the tests express the real requirements, including the unhappy paths? AI code is very good at the happy path and quietly weak on retries, partial failures, time zones and money rounding. So I look at those first.
>
> Security: does it handle input validation, authorization and secrets properly? Does it log anything sensitive, like card data or personal information? AI loves to add helpful debug logging.
>
> Maintainability: does it follow our patterns, or did it invent a new abstraction? Is it the simplest thing that works? AI tends to over-generate, so I often delete a third of the diff.
>
> Operability: are there metrics, logs with correlation IDs, timeouts, and a clear error contract?
>
> And the rule I hold the team to: the author owns the code, no matter who typed it. If you can't explain a line in review, it doesn't merge.

Likely follow-up

*Give me an example where AI got it wrong.*

> We asked an agent to add retries to a client that wrote feedback events. It produced clean code with exponential backoff, and the tests passed. But it retried on a timeout for a non-idempotent write, so a slow response could produce duplicate records. I caught it in review because I always check retry logic against idempotency. We added an idempotency key and a test that simulates a timeout after the server commits. In checkout that same bug would be a double charge, which is why I'd make it an explicit review checklist item.

### 08. How would you roll out AI-assisted workflows to a team, safely and without overengineering? Read aloud

> I'd do it in three stages and measure as I go.
>
> First, start with the people and the low-risk work. Pick two or three volunteer engineers and use AI where mistakes are cheap and the value is obvious: tests, docs, refactoring, understanding legacy code. We share what worked in a weekly fifteen-minute show and tell.
>
> Second, write down the guardrails, about one page, not a framework. What's allowed: any code, as long as the author reviews and owns it. What's required: tests for AI-written logic, human review on every pull request, and extra scrutiny on payments, auth and anything touching personal data. What's off limits: pasting secrets, customer data or card data into a prompt, and using tools that aren't approved by security. Then we encode what we can into the repo: a context file with our conventions, pre-commit checks, and prompt templates for common tasks like adding an endpoint.
>
> Third, measure outcomes, not usage. I'd look at lead time for changes, pull request size, review turnaround, escaped defects and change failure rate. If speed goes up and defects go up too, we haven't won anything.
>
> When I did this with my platform team, review turnaround went from about two days to under one, and our test coverage on new code went up because writing tests stopped being the chore people skipped.

Likely follow-up

*What would you not use AI for?*

> Final decisions on security, money movement logic and data migrations. AI can draft them, but a human designs them and a second human reviews them. Also anything where we can't share the context with the tool under our data policy.

### 09. How do you keep AI from lowering code quality or creating a pile of code nobody understands? Read aloud

> Three habits. Small diffs: AI makes it easy to generate a thousand-line pull request, and nobody reviews a thousand lines well. I cap pull requests and ask the agent to slice the work. Tests as the contract: humans review tests most carefully, because tests define behavior. And design before code: if there's no agreed design note for a non-trivial change, the AI-generated code is a guess.
>
> I also watch a few signals: code churn on files written in the last month, the number of new dependencies, and duplicated logic. If churn rises, people are merging code they then have to rewrite, and we slow down.

### 10. How do you use AI for testing and debugging specifically? Read aloud

> For testing, the biggest win is coverage of edge cases. I give the agent the API contract and ask it to list every boundary and failure case before writing any test: expired card, currency mismatch, a promotion that expires during checkout, a duplicate submit. Then it writes the tests. It's also great at generating contract tests and test data, and at turning a production incident into a regression test.
>
> For debugging, I use it to read logs and traces faster. With an MCP server connected to our logging, I can ask "show me every request for this order ID across services and point out where the latency jumped." It doesn't replace thinking, but it gets me to the right hypothesis in minutes instead of an hour. The final step is always to reproduce the bug in a test before fixing it.

### 11. Where do MCP, RAG and agents fit in a commerce team? Read aloud

> Two places: in how we build, and in what we ship.
>
> In how we build, MCP servers give coding agents safe, read-only access to the things engineers look up all day: API specs, the product catalog schema, runbooks, tickets and logs. That's where a lot of the real speed-up comes from, because context is the bottleneck.
>
> In what we ship, I see three near-term opportunities for GM. A shopping assistant that helps customers compare trims, check Super Cruise or OnStar eligibility for their vehicle and build a cart, using RAG over the catalog and policy documents. An account and support agent that can explain a bill, change a plan or cancel a subscription with confirmation. And an agent-ready commerce API: as more shoppers use AI assistants, external agents will want to query availability and pricing, and we should expose that through well-governed, typed tools rather than having them scrape the site.
>
> The rule I'd bring from my agent work is the model proposes, the system decides: the agent can recommend and fill a cart, but pricing, eligibility and payment are computed by deterministic services, and money only moves after explicit customer confirmation.

Likely follow-up

*How would you evaluate a shopping assistant before launch?*

> The same way I built Expedia's evaluation platform: a golden set of real customer questions with expected answers, deterministic checks for anything factual like price and eligibility, model-based judges for helpfulness and tone, multi-turn replays, and a CI gate so a prompt or model change can't ship if it regresses. Then a small percentage rollout with live metrics on conversion, escalation and complaint rate.

## Digital commerce architecture

Expect one design discussion. Use the System Design Master Template steps: clarify, numbers, API, data model, flow, deep dive, failure modes, evolution.

### 12. Design the checkout for a connected-services subscription, like Super Cruise or an OnStar plan Read aloud

> Let me clarify first: the customer is signed in, has a specific vehicle by VIN, and wants to buy a monthly or annual plan, possibly with a trial. Purchase can happen on the web, in the mobile app, or in the vehicle. I'll assume a few thousand checkouts an hour at peak, but correctness matters far more than throughput.
>
> I'd split it into five services with clear contracts. Qualification answers "can this vehicle and this customer buy this plan?": hardware, trim, model year, country, existing plans and trials used. Catalog and pricing returns the offer: price, term, promotions, and tax estimate. Cart and checkout orchestrates the purchase. Payments wraps the payment provider; we never store card numbers, only tokens, which keeps us out of most PCI scope. Subscriptions and billing own the lifecycle: trial, active, past due, canceled, and renewals. Then entitlement provisions the feature to the vehicle.
>
> The flow: the front end calls checkout with a cart ID and an idempotency key. Checkout re-validates qualification and price, because both can change between page load and submit. It creates the order in a pending state, authorizes payment, creates the subscription, then publishes an "order confirmed" event. Entitlement consumes that event and activates the feature on the vehicle, asynchronously, with retries.
>
> The key decisions: one, idempotency everywhere, so a double-click or a retry never charges twice. Two, an explicit order state machine, so every order is in exactly one known state and we can recover. Three, the outbox pattern so the database write and the event publish can't disagree. Four, reconciliation: a daily job that compares payments, subscriptions and entitlements, because in commerce something will always drift, and you want to find it before the customer does.

Code to sketch if asked (Java)

    // Idempotent checkout: a retry or double-click returns the same order, never charges twice.
    public class CheckoutService {
        private final OrderRepository orders;        // stores orders + idempotency keys
        private final QualificationClient qualify;   // can this VIN buy this plan?
        private final PricingClient pricing;         // authoritative price, re-checked at submit
        private final PaymentGateway payments;       // tokenized cards only, no PAN stored
        private final Outbox outbox;                 // events written in the same DB transaction

        public Order checkout(CheckoutRequest req) {
            // 1. Same idempotency key -> return the existing result instead of re-running.
            Optional<Order> existing = orders.findByIdempotencyKey(req.idempotencyKey());
            if (existing.isPresent()) {
                return existing.get();
            }

            // 2. Re-validate eligibility and price: both can change after the page loaded.
            qualify.assertEligible(req.customerId(), req.vin(), req.planId());
            Price price = pricing.quote(req.planId(), req.promoCode(), req.vin());
            if (!price.equals(req.expectedPrice())) {
                throw new PriceChangedException(price);   // UI shows the new price; no silent change
            }

            // 3. Create the order as PENDING first, so a crash leaves a recoverable record.
            Order order = orders.insert(Order.pending(req, price));

            // 4. Authorize with the SAME key so the provider de-duplicates retries too.
            PaymentResult auth = payments.authorize(req.paymentToken(), price, req.idempotencyKey());
            if (!auth.approved()) {
                return orders.transition(order.id(), OrderState.PAYMENT_FAILED);
            }

            // 5. Confirm + enqueue the event atomically (outbox); entitlement consumes it async.
            return orders.inTransaction(tx -> {
                Order confirmed = tx.transition(order.id(), OrderState.CONFIRMED);
                outbox.add(tx, new OrderConfirmed(confirmed.id(), req.vin(), req.planId()));
                return confirmed;
            });
        }
    }

Likely follow-up

*What happens if payment succeeds but provisioning fails?*

> The order stays confirmed and the customer has paid, so provisioning retries with backoff from the event. If it still fails after a threshold, the order moves to a 'needs attention' state, an alert fires, and support can see it. If we can't provision at all, for example the vehicle is offline for weeks, we refund or pause billing automatically until it activates. The customer should never pay for something they don't have.

### 13. How would you model subscriptions and billing? Read aloud

> I'd model the subscription as an explicit state machine: trialing, active, past due, paused, canceled, expired. Every transition is triggered by an event, such as payment succeeded, payment failed, customer canceled or trial ended, and every transition is logged, so we can answer "why was I charged" for any customer.
>
> Billing runs off the subscription: a scheduler creates an invoice at each renewal, then attempts payment. Failed payments go into dunning: retries on a schedule, emails to the customer, and a grace period before the feature turns off, because shutting off Super Cruise the minute a card expires is a terrible experience.
>
> Three design rules. Money is integers in minor units with an explicit currency, never floating point. Proration and plan changes are computed by one pricing component, so the web, the app and support all get the same answer. And billing is append-only: we never edit an invoice, we issue a credit or adjustment, which keeps the audit trail clean.
>
> On build vs buy: I'd strongly consider a proven billing platform for invoicing, tax and dunning, and keep GM-specific logic like vehicle eligibility and entitlement in our own services.

Code to sketch if asked (Java)

    // Subscription lifecycle as an explicit state machine: illegal transitions fail loudly.
    public enum SubState { TRIALING, ACTIVE, PAST_DUE, PAUSED, CANCELED, EXPIRED }

    public final class SubscriptionMachine {
        // Allowed transitions; anything not listed is a bug, not a silent no-op.
        private static final Map<SubState, Set<SubState>> ALLOWED = Map.of(
            SubState.TRIALING, Set.of(SubState.ACTIVE, SubState.CANCELED, SubState.EXPIRED),
            SubState.ACTIVE,   Set.of(SubState.PAST_DUE, SubState.PAUSED, SubState.CANCELED),
            SubState.PAST_DUE, Set.of(SubState.ACTIVE, SubState.CANCELED, SubState.EXPIRED),
            SubState.PAUSED,   Set.of(SubState.ACTIVE, SubState.CANCELED),
            SubState.CANCELED, Set.of(SubState.EXPIRED),   // access until period end
            SubState.EXPIRED,  Set.of()
        );

        public static Subscription transition(Subscription s, SubState next, String reason) {
            if (!ALLOWED.get(s.state()).contains(next)) {
                throw new IllegalStateException(s.state() + " -> " + next + " not allowed");
            }
            // Return a new immutable record and keep an audit entry for "why was I charged?"
            return s.withState(next).withAudit(Instant.now(), s.state(), next, reason);
        }
    }

### 14. How do you design the front end for checkout with React and Next.js? Read aloud

> For browse and catalog pages I'd use server rendering with caching, static or incremental regeneration, because they need to be fast and indexable. For cart and checkout I'd render on the server per request, since prices, eligibility and the customer's session are personal and must be fresh, and keep the client bundle small, because every hundred milliseconds on checkout costs conversion.
>
> Next.js server components or a thin backend-for-frontend in Node call the Java domain services, so the browser never orchestrates five APIs itself and never sees internal contracts. Payment fields come from the provider's hosted fields or iframe, so card data never touches our servers.
>
> At Expedia I built a micro-frontend platform that more than fifty teams ship through, and the lessons carry over: shared design system, a performance budget enforced in CI, feature flags for every change, and real-user monitoring on the core web vitals of the checkout pages. I'd also argue against splitting checkout itself into micro-frontends owned by different teams; it's one critical flow and should have one owner.

### 15. How do you design APIs between commerce domains? Read aloud

> I start from the domain boundaries: catalog, pricing, cart, order, payment, subscription and entitlement each own their data, and nobody reads another domain's database. Synchronous calls for things the user waits on, like a price quote. Events for things that happen afterward, like order confirmed or payment failed.
>
> For each API I insist on four things: a versioned contract, usually OpenAPI, with contract tests in CI; idempotency keys on every write; a clear error model that distinguishes "retry" from "don't retry"; and correlation IDs end to end. I'd also design APIs so they're agent-ready: typed, well described, with explicit confirmation steps for anything that moves money, because AI assistants, ours and external ones, will be calling them.

### 16. How would you handle eligibility and qualification across vehicles, trims and markets? Read aloud

> Qualification is a rules problem, and the mistake is scattering rules across the front end, the cart and support tools. I'd centralize it in one qualification service that takes customer, vehicle and offer, and returns eligible or not eligible with a reason code, like "hardware not supported" or "trial already used", so the UI can explain it.
>
> The rules themselves should be data, not code: maintained by the product team through a reviewed configuration with versioning, tests and staged rollout. That's very close to the configuration service I built at Expedia, where we treated config changes like code changes: validated, reviewed, rolled out gradually, and instantly reversible. Vehicle facts come from a cached vehicle profile service so qualification stays fast.

### 17. How do you make commerce systems reliable and observable? Read aloud

> I define reliability by the customer journey, not by service uptime. The core SLOs are things like "checkout submit succeeds within two seconds for 99.9 percent of attempts" and "a paid subscription is active on the vehicle within five minutes."
>
> Then the basics, done consistently: structured logs with an order ID and correlation ID on every line, distributed tracing across the front end, the backend-for-frontend and the domain services, and dashboards per funnel step, so we see a drop in conversion at the payment step before customers call support. Business metrics are alerts too: if successful payments per minute drop by half, that's an incident even if every service is green.
>
> For releases: feature flags, canaries, automatic rollback on error rate, and contract tests between services. And the daily reconciliation job, because the worst commerce bugs don't throw errors, they silently disagree.

### 18. Shopify or build your own? How do you think about commerce platforms? Read aloud

> I'd decide per capability, based on where GM is different. Generic commerce, like catalog management for accessories, carts, tax calculation, invoicing and payment processing, is a solved problem, and a platform like Shopify or a billing provider gets you speed and reliability you'd otherwise spend years building.
>
> Where GM is genuinely different is vehicle-specific eligibility, entitlement provisioning to the car, dealer involvement and OnStar identity. Those should be our own services, integrated with the platform through clean APIs. The risk to manage is lock-in, so I'd keep our domain model, our customer identity and our order history in our systems and treat the platform as an implementation detail behind our own interfaces.

## Staff-level leadership and engineering excellence

### 19. Tell me about a system you designed end to end and the key trade-offs Read aloud

> The evaluation platform at Expedia. The problem: more than ten agent teams were each testing their agents differently, mostly by hand, so nobody could say with confidence whether a release was better or worse.
>
> My first design was a big service: Kubernetes jobs and Spark to replay thousands of conversations. It was powerful, and almost nobody adopted it, because it took a week to onboard. That was my mistake: I optimized for scale before adoption.
>
> So I changed course to a Python SDK that teams could run in their own CI in an afternoon, with deterministic checks, model-based judges, multi-turn replay, and a shared results store. The trade-off was less central control and some duplicated compute, in exchange for adoption. Within a quarter more than ten agents used it as a release gate.
>
> The lesson I'd bring to GM: the right design is the one the team will actually use. That's the "without overengineering" line in your posting.

Likely follow-up

*What would you do differently?*

> Start with two pilot teams and a one-page design, and build the scale-out path only once adoption proves the need.

### 20. How do you raise engineering standards across a team you don't manage? Read aloud

> By making the right way the easy way. At Expedia I didn't have authority over the agent teams, so instead of mandating standards I built them into tools: the evaluation SDK, a tracing library with our schema baked in, and templates for new services. Then I wrote short decision records explaining why, and ran design reviews that were about helping teams ship, not gatekeeping.
>
> When a team pushed back, for example on our tracing schema, I didn't escalate. I sat with them, found that their need was real, changed the schema, and added a contract test so it couldn't silently break again. Influence comes from being useful and from being willing to change your own mind.

### 21. Tell me about a production incident you led Read aloud

> At Expedia, after we migrated our feedback tracking from Langfuse to LangSmith, we discovered that a fraction of user feedback events were being silently lost. No errors, no alerts; the dashboards just looked slightly quiet.
>
> I led the investigation. The new client was batching writes and dropping a batch when a request timed out, and our retries weren't safe to replay. We fixed it in three steps: stopped the loss with a durable local queue, made writes idempotent so retries were safe, and backfilled what we could from logs. Then we added a reconciliation check that compares event counts at the source and the destination every hour.
>
> The lesson is directly relevant to commerce: silent data loss is worse than an outage, so you need reconciliation, idempotency and alerts on business counts, not just on errors.

### 22. How do you handle disagreement with a product partner or your manager? Read aloud

> I separate the goal from the solution. Usually we agree on the goal and disagree on the path, so I bring data and a recommendation with options.
>
> One example: my manager wanted the next quarter focused on new agent features. I believed we couldn't safely ship more features without better observability, because we were debugging production issues by reading raw logs. I showed how much time we'd lost to three recent incidents, proposed a smaller observability investment of about four weeks, and offered to cut one feature to fund it. We agreed, and the next incident took an hour to diagnose instead of two days. I've found that when you frame tech debt in terms of customer impact and speed, it stops being a debate.

### 23. How do you mentor and coach engineers, including on AI-assisted workflows? Read aloud

> I coach by giving people real ownership with a safety net. At Expedia I had a mid-level engineer take over releases of the evaluation SDK. I paired with them for the first two, then reviewed, then stepped back. Within a quarter they owned the roadmap.
>
> For AI workflows specifically, I've found pairing is the fastest way to teach. Engineers who struggle with AI tools usually prompt too vaguely or accept output too quickly. So I pair with them on a real ticket: write the spec together, let the agent draft tests, review the diff out loud, and show them where I push back. I also coach senior engineers to review AI-written code differently: start with the tests and the error paths, not the happy path.

### 24. Tell me about a time you had to deliver under pressure while keeping quality Read aloud

> Our trip-planning agent had a launch date tied to a marketing moment, and three weeks out our evaluation scores on multi-turn conversations were below the bar. Instead of slipping or shipping something risky, I narrowed scope: we launched the destinations and lodging flows that passed, put flights behind a flag, and used the remaining time on the failure cases the evals had found.
>
> We hit the date, and flights followed two weeks later, once it passed the same gate. The point is that a clear quality bar lets you negotiate scope instead of quality.

## Closing and logistics

### 25. You haven't worked on payments or billing specifically. Why should we hire you? Read aloud

> That's fair. I haven't been on a dedicated payments team. But the things that make commerce hard are things I've done: correctness under retries and partial failures, explicit state, safe rollouts, reconciliation, and customer-facing systems at scale. Booking travel is commerce: availability, pricing, and committing a purchase across systems.
>
> And the newest part of this role, using AI to speed up delivery without lowering the bar, is where I'm genuinely ahead. I'd spend my first month learning the payments and billing specifics from your engineers and the code, and I learn domains quickly. I'd rather be honest about that and bring the strengths I have.

### 26. How do you feel about the hybrid schedule and location? Read aloud

> I'm comfortable with three days on site; for design work and coaching I actually prefer being with the team. PERSONALIZE: name your preferred site among Sunnyvale, Mountain View, Austin and Warren, and whether you'd relocate. I'd want to sit with the commerce team, so I'd ask which site most of them are at.

### 27. What are your compensation expectations? Read aloud

> I'm focused on the role and team first, and I'd expect GM to be competitive for a Staff role. I know the posted range for the Bay Area is about one sixty to two forty-six base plus incentive, and given my level I'd expect to be toward the upper end of that, with the total package including bonus and any equity or sign-on. I'm happy to go into specifics with the recruiter.

### 28. Is there anything else you'd like us to know? (Your close) Read aloud

> Just that I'm genuinely excited about this. GM's software and services business is becoming one of its most important profit engines, and the commerce journeys this team owns are where customers actually say yes to those services. I'd bring staff-level design for correctness-critical systems, a working, measured approach to AI-accelerated engineering, and the habit of making the whole team faster. I'd love to be part of it.

## First 90 days (if asked)

| When          | Focus                                                                                                                              | Output                                                                                      |
|---------------|------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| Days 1 to 30  | Learn the journeys, the code and the people. Ship small fixes. Shadow on-call. Map how AI tools are used today.                    | A one-page map of the commerce architecture, top five risks, and first merged pull requests |
| Days 31 to 60 | Own one meaningful piece, likely checkout reliability or subscription lifecycle. Pilot an AI workflow with two or three engineers. | A design doc accepted, reconciliation or SLO dashboards live, a one-page AI-usage guideline |
| Days 61 to 90 | Scale what worked: paved-road templates, contract tests, review checklists. Mentor.                                                | Measured improvement in lead time or escaped defects, and a roadmap agreed with product     |

## Questions to ask

1.  Which journeys does this team own today: vehicle purchase, connected-services subscriptions, accessories, or all of them? Where is the biggest customer pain right now?
2.  What would success look like for this role after the first six months?
3.  How is the team using AI-assisted development today, and what's working or not? Is there a GM-wide standard, or is this team defining it?
4.  How do you measure engineering productivity and quality, and what moved since AI tools arrived?
5.  What's the current architecture for billing and payments: in-house, a platform like Shopify or a billing provider, or a mix?
6.  How do commerce, OnStar and the in-vehicle teams work together on entitlements and the native assistant?
7.  Do you see AI shopping or support agents on the roadmap for this team?
8.  What does the team look like: size, sites, and how Staff engineers split time between coding and leadership?
9.  What's the hardest technical decision the team made in the last year, and would you make it again?
10. What are the next steps in the process?

## Night-before checklist

- Practice the first two answers out loud: under 90 seconds each.
- Be ready to whiteboard the subscription checkout (question 12) in 15 minutes: services, flow, idempotency, state machine, outbox, reconciliation.
- Have one concrete AI-workflow example with a number, and one "AI got it wrong" story.
- Know the GM numbers: \$3.1B digital services, about 13M OnStar, about 850K Super Cruise target, \$39.99/month, Gemini on about 4M vehicles.
- Look up the interviewer on LinkedIn; mention one thing they posted, once.
- Decide your preferred site and relocation answer.
- Re-read [System Design Master Template](../../General%20Preparation/System%20Design%20Master%20Template.md) and [Behavioral Questions](../../General%20Preparation/Behavioral%20Questions.md).

## Details filled in

These were not in your existing notes. They are plausible, but adjust them to what's true before you say them.

- 30 to 40 percent speed-up on well-specified work with coding agents; review turnaround from about two days to under one.
- Tools: Claude Code, GitHub Copilot, Cursor, MCP servers for tickets, docs and logs.
- The AI-generated retry story (non-idempotent write on timeout).
- The launch-under-pressure story (flights behind a flag, two weeks later).
- That booking, pricing and availability tools count as commerce experience; a Node backend-for-frontend layer on the micro-frontend platform.
- The commerce scope at GM (vehicle shopping, connected services, accessories) is inferred from public news; the posting itself names no products.

## Sources

- [GM Careers: JR-202614244 posting](https://search-careers.gm.com/en/jobs/jr-202614244/staff-software-engineer-ai-accelerated-digital-commerce/)
- [GM Q3 2026 results (Oct 20, 2026)](https://finviz.com/news/404350/gm-releases-2026-third-quarter-results-and-updates-full-year-2026-guidance-board-approves-new-20-billion-share-repurchase-authorization-declares-quarterly-dividend)
- [StockStory: GM Q3 deep dive](https://stockstory.org/us/stocks/nyse/gm/news/earnings-call/gm-q3-deep-dive-new-truck-launches-cost-pressures-and-digital-revenue-strategy)
- [GoodCarBadCar: \$3.1B digital services](https://www.goodcarbadcar.net/gm-3-1-billion-digital-services-dealer-fixed-ops-installed-base/)
- [Carscoops: subscription margins, Super Cruise](https://www.carscoops.com/2026/07/gm-software-subscription-revenue/)
- [CBT News: Gemini on 4M vehicles](https://www.cbtnews.com/gm-deploys-google-gemini-ai/)
- [Quartz: GM native assistant](https://qz.com/gm-in-vehicle-ai-assistant-google-gemini-073126)
- [Autoblog: CarBravo CPO](https://www.aol.com/articles/gm-taking-carvana-used-car-151500137.html)
- [Autoblog: CoreBuild ordering](https://www.aol.com/lifestyle/gm-ordering-system-could-popular-133000189.html)
