# Three Models for AI-Native Product Teams

## The Premise

Coding has shifted left. Tools like Claude Code mean that anyone with clear intent can build working software. Deployment pipelines are fast, infrastructure is abstracted, and the cost of shipping a change has dropped to near zero.

This changes what product teams are for.

When implementation was the bottleneck, product teams existed to make sure the expensive thing got built correctly. Roles were organized around reducing waste in a slow, costly process: product managers wrote specs so developers didn't build the wrong thing, designers created mockups so developers didn't build ugly things, QA caught defects so users didn't see broken things.

**That sequencing assumed implementation was scarce. It no longer is.**

But that shift creates a new, more dangerous failure mode: **building the wrong thing, faster.** When it took two weeks to implement a feature, there was time to catch bad assumptions. When it takes two hours, bad assumptions ship to production before anyone questions them.

The new bottlenecks are:

* Knowing what's actually worth building — not what seems interesting, but what solves a real, validated problem
* Defining problems precisely enough that AI-generated solutions actually address root causes instead of symptoms
* Maintaining architectural integrity when the rate of change accelerates dramatically
* Ensuring quality and safety when the team can ship dozens of changes per day

These three models each propose a different answer to the question: **If building is no longer the hard part, what should a product team look like?**

But before the models, two foundational concerns apply to all of them.

---

# The Problem Definition Imperative

When implementation was expensive, bad problem definition was costly but self-correcting. The slow pace of building created natural checkpoints — sprint planning, design reviews, code reviews — where someone could say "wait, are we solving the right problem?"

When implementation is cheap and fast, those natural checkpoints vanish. A poorly defined problem can go from vague idea to production code in a single afternoon. AI doesn't question whether the problem is real. It doesn't push back on flawed assumptions. It doesn't ask "have you talked to users about this?" It just builds what you tell it to build.

**This makes problem definition the single highest-leverage activity on a product team.**

## What Good Problem Definition Looks Like

Good problem definition is not a spec. It is not a user story. It is a rigorous answer to a specific set of questions:

1. **What is the actual user behavior we've observed?** Not what we think users want. What we've seen them do, struggle with, or ask for. Evidence, not intuition.

2. **What is the root cause, not the symptom?** Users complaining about slow search might actually have a data organization problem. AI will happily optimize search performance while the real issue goes unaddressed.

3. **What outcome would tell us this problem is solved?** A measurable change in behavior, not a feature shipped. "Users complete onboarding 30% faster" not "we added a progress bar to onboarding."

4. **What are we explicitly NOT solving?** Boundaries prevent scope creep, which accelerates exponentially when building is cheap. It's easy to keep adding "while we're at it" features that dilute the solution.

5. **What constraints exist?** Technical constraints (this must work within our existing auth system), business constraints (this cannot change the pricing model), user constraints (our users are on low-bandwidth connections).

## Why AI Makes This Harder, Not Easier

AI tools create an illusion of progress. You can describe a vague idea, get working code in minutes, see something on screen, and feel productive. But building a plausible-looking solution to a poorly understood problem is worse than building nothing — it creates organizational momentum behind the wrong direction.

The speed of AI execution means the team must **slow down on problem definition precisely because everything after it goes fast.** This is counterintuitive and requires discipline.

Every model below assigns explicit responsibility for problem definition. It is never assumed to happen automatically. It is never delegated to AI.

---

# Codebase Architecture and Safety

Across all three models, the codebase must be structured to answer a critical question: **Who can change what, where, and through what mechanism?**

When only engineers touched code, this was simple — everyone with commit access was a trained professional. When AI enables non-engineers to generate working code, or when the team ships multiple times per day, the codebase itself needs to enforce safety.

## The Principle: Environments as Boundaries

Not everyone should touch production code. But that doesn't mean non-engineers can't build things. The answer is **environment separation with clear promotion paths.**

### Exploration Environment

An isolated space where anyone on the team can build, experiment, and validate ideas using AI. This is where:

* PMs build prototypes to test hypotheses with real users
* Designers build interactive concepts beyond what Figma can express
* QA builds reproduction cases for bugs
* Engineers spike on architectural approaches

The Exploration Environment runs against **realistic but synthetic data**. It is connected to the design system and component library. It produces working software that looks and feels real. But it is **not connected to production infrastructure, real user data, or live services.**

Think of it as a first-class sandbox — not a neglected staging environment, but a purpose-built space with its own CI, its own data seeding, and its own deployment target (preview URLs, internal tools, user testing sessions).

**Key rule**: Nothing moves from Exploration to Production automatically. There is always a human gate.

### Production Codebase

The system that real users interact with. Changes here require:

* Code review by someone with architectural context (typically an engineer)
* Automated test suites passing
* Deployment through CI/CD pipelines with rollback capability

This is not bureaucracy — it is the recognition that **production systems have consequences.** A PM's prototype might validate a hypothesis brilliantly, but the code that implements it in production needs to handle error states, edge cases, concurrent users, data migrations, accessibility, and performance at scale. These are engineering concerns.

### The Promotion Path

When something built in Exploration is validated and ready for production:

1. **Problem owner** (varies by model) confirms the solution addresses the validated problem
2. **Engineer** reviews the Exploration code — not to rewrite it, but to assess: Can this be promoted as-is? Does it need hardening? Does it conflict with the system architecture?
3. **Three outcomes**:
   * **Promote directly**: The Exploration code is clean enough to merge. Engineer approves, automated checks pass, it ships. This works for frontend changes, copy updates, configuration changes, and simple features.
   * **Harden then promote**: The Exploration code works but needs engineering attention — error handling, performance optimization, security review, data migration. Engineer takes it from working prototype to production-ready.
   * **Rebuild with context**: The Exploration code validated the idea, but the production implementation needs a fundamentally different approach (different data model, different service boundaries, etc.). The Exploration code served its purpose — it proved the idea works — but production requires fresh implementation informed by system constraints.

## Branching and Access Strategy

### Repository Structure

The choice between monorepo and multi-repo matters less than the access model within it:

* **Protected main branch**: No direct commits. All changes via pull request, regardless of who authored them.
* **Automated CI gates**: Linting, type checking, test suites, security scanning. These run on every PR. They are non-negotiable and non-bypassable.
* **CODEOWNERS by directory**: Different parts of the codebase have designated reviewers. Changes to `/api/`, `/infrastructure/`, `/auth/` require engineer review. Changes to `/components/`, `/styles/`, `/copy/` might have lower review requirements.

### Branch Conventions

* **Exploration branches**: Prefixed `explore/`. Anyone can create these. They deploy to preview URLs automatically. They never merge to main directly.
* **Feature branches**: Prefixed `feature/`. Created when an explored solution is ready for production promotion. Require standard review process.
* **Hotfix branches**: Prefixed `hotfix/`. Engineer-owned. Fast-tracked review for production issues.

### Who Has Access to What

| Role | Exploration Repo/Branch | Production PR Creation | Production PR Merge |
|---|---|---|---|
| Product / Problem Definition | Full access | Can create | Cannot merge |
| Design | Full access | Can create | Cannot merge (except CODEOWNERS areas) |
| Engineering | Full access | Can create | Can merge (with review) |
| QA / Quality | Full access | Can create | Cannot merge (except test files) |

This is not about trust. It's about **blast radius**. A mistake in Exploration costs nothing. A mistake in Production costs users. The access model reflects that reality.

## Feature Flags and Incremental Rollout

When the team ships multiple times per day, feature flags become essential infrastructure:

* **New features** launch behind flags, enabled for internal users first, then percentage rollout
* **PM prototypes** that get promoted can launch to a small user segment for real-world validation before full rollout
* **Rollback** is instant — flip the flag, not revert the code
* **Measurement** is built into the flag system — every flag has associated metrics

The engineer's responsibility is to build and maintain this infrastructure so the rest of the team can ship safely and measure outcomes.

## Automated Quality Gates

The CI pipeline is the team's most important safety mechanism:

* **Type checking and linting**: Catches structural issues before review
* **Unit and integration tests**: Must pass before merge. AI can help write them, but they must exist.
* **Accessibility checks**: Automated a11y scanning on every PR
* **Security scanning**: Dependency vulnerabilities, secret detection, common vulnerability patterns
* **Preview deployments**: Every PR gets a live preview URL for visual review and testing
* **Performance budgets**: Page weight, load time, and core web vitals checked automatically

These gates apply to everyone equally. They exist so that code review can focus on design decisions and user impact rather than catching mechanical errors.

---
---

# Model 1: The Solver Team

## Core Idea

**Organize around problems, not functions.**

The Solver Team eliminates traditional functional roles. There are no product managers, no designers, no developers in the conventional sense. There are **Solvers** — people who own a problem space end-to-end — and there is a **Systems Engineer** who owns the production codebase and infrastructure.

The critical distinction from naive "everyone codes" thinking: Solvers are responsible for **understanding problems deeply and validating solutions** using Exploration environments. The Systems Engineer is responsible for **production code quality and architectural integrity.** These are different jobs with different skill sets.

## Why This Model Exists

Traditional product teams separate understanding the problem (product), designing the experience (design), building the thing (engineering), and verifying it works (QA). Each handoff loses fidelity. The person who talked to the user is not the person who writes the code. The person who writes the code is not the person who watches users struggle.

When AI can handle implementation, the most valuable thing a person brings is **context** — deep knowledge of users, the domain, and the problem space. The Solver Team maximizes context density by keeping problem understanding and solution exploration in one head.

But it respects that **production systems require engineering discipline** that is a separate skill from problem-solving.

## Roles

### Solver

The primary role. A Solver owns a problem space (e.g., onboarding, checkout, reporting, integrations). They are responsible for:

* **Deep problem investigation**: Talking to users, analyzing behavioral data, reading support tickets, observing user sessions. This is their primary job — understanding what's actually broken and why.
* **Root cause analysis**: Not "users want a search filter" but "users can't find relevant items because the default sort doesn't match their mental model." The Solver's job is to get to the real problem beneath the surface request.
* **Solution exploration**: Building working prototypes in the Exploration environment using AI to validate whether a proposed solution actually addresses the root cause. Testing with real users. Iterating.
* **Outcome measurement**: After a solution ships to production, measuring whether it actually moved the target metric. Talking to users again. Owning the feedback loop.

A Solver does not need to be a traditional developer. They need to be someone who can think rigorously about problems, communicate intent to AI tools, judge whether generated output is good, and — crucially — maintain the discipline to validate before shipping.

**What a Solver does NOT do**: Push directly to production. A Solver builds in Exploration, validates with users, and then works with the Systems Engineer to promote validated solutions.

### Systems Engineer

The architectural backbone of the team. One Systems Engineer supports 3–5 Solvers. They are responsible for:

* **Production code ownership**: Reviewing and merging (or rebuilding) solutions that Solvers validate in Exploration
* **Architectural integrity**: Ensuring that independent Solvers' solutions work together coherently within the production system
* **Infrastructure and tooling**: Building and maintaining the Exploration environment, CI/CD pipelines, feature flags, monitoring, and automated quality gates
* **Hardening**: Taking validated prototypes and making them production-ready — error handling, performance, security, data integrity, edge cases
* **Technical mentorship**: Helping Solvers write better prompts, structure their explorations, and understand system constraints

The Systems Engineer is not a bottleneck — they are a quality multiplier. They make it safe for Solvers to move fast by ensuring the production system remains sound.

### Problem Strategist (Team Lead)

One person across the team who maintains:

* **Problem portfolio**: Which problem spaces matter most? Where should Solvers focus? This requires synthesizing user research, business strategy, and competitive context.
* **Coherence**: As individual Solvers ship solutions to their problem spaces, does the overall product still make sense? Are we creating a coherent experience or a patchwork?
* **Prioritization**: When a Solver's validated solution competes with another Solver's for engineering time, the Problem Strategist makes the call.
* **Problem quality review**: Before a Solver dives into building, the Problem Strategist reviews their problem definition. Is this the right problem? Is the root cause analysis rigorous? Is the proposed outcome metric meaningful?

### Specialist (on-call)

Some problems require deep expertise — security, accessibility, performance, compliance, complex infrastructure. Specialists exist as a shared resource, consulted when the Systems Engineer or a Solver identifies a need.

## How Work Flows

1. **Problem Strategist identifies or prioritizes a problem** — from user research, data, support tickets, or strategic priorities.
2. **Solver investigates deeply** — talks to users, looks at data, understands the current experience. Produces a clear problem definition (root cause, not symptom).
3. **Problem Strategist reviews the problem definition** — challenges assumptions, asks for evidence, ensures the root cause analysis is rigorous. This is a gate. Sloppy problem definitions don't proceed.
4. **Solver explores solutions** — builds working prototypes in the Exploration environment using AI. Tests with real users. Iterates until the solution demonstrably addresses the root cause.
5. **Solver + Systems Engineer promote** — Systems Engineer reviews the exploration code, decides the promotion path (direct promote, harden, or rebuild), and gets the solution into production behind a feature flag.
6. **Solver measures** — watches the outcome metric as the feature rolls out. Talks to users again. Reports back to the Problem Strategist.
7. **Solver iterates** — if the metric didn't move, goes back to step 2. The problem definition may have been wrong.

### What Coordination Looks Like

* **Weekly problem review**: Problem Strategist and Solvers review the problem portfolio. What's validated? What's stuck? What should we stop pursuing?
* **Daily async standup**: Solvers post what they learned (not what they built). Focus on user insights and problem understanding.
* **Promotion queue**: Systems Engineer maintains visibility into what's ready for production and what needs hardening. Solvers can see where their work is in the pipeline.
* **Specialist consults**: Scheduled as needed when a problem touches areas requiring deep expertise.

## Codebase Architecture for This Model

```
/exploration/              ← Solver sandbox, deploys to preview URLs
  /onboarding/             ← Solver A's problem space
  /checkout/               ← Solver B's problem space
  /reporting/              ← Solver C's problem space
  /shared/                 ← Design system, component library, utilities

/production/               ← Systems Engineer owned, standard review process
  /src/
  /tests/
  /infrastructure/

/.github/
  CODEOWNERS               ← Systems Engineer required for /production/
  workflows/               ← CI gates for both environments
```

Solvers have full commit access to `/exploration/`. They can only create PRs (not merge) against `/production/`. The Systems Engineer reviews and merges.

## When This Works Best

* Teams building user-facing products where user empathy is the primary advantage
* Products in fast-moving markets where speed of iteration matters more than scale of execution
* Organizations willing to hire or develop rigorous problem-thinkers (not just "full-stack" generalists)
* Teams of 4–7 people (3–5 Solvers + 1 Systems Engineer + 1 Problem Strategist, with overlap)

## Risks

* **Systems Engineer bottleneck**: If every Solver solution needs engineering promotion, the Systems Engineer becomes a chokepoint. Mitigate by investing in automated quality gates and establishing a "direct promote" path for low-risk changes.
* **Exploration theater**: Solvers may enjoy building prototypes more than doing the hard work of talking to users and defining problems. Mitigate with Problem Strategist review gate and outcome accountability.
* **Architectural drift in exploration**: Without engineering guidance, Solvers' exploration code may drift far from production patterns, making promotion costly. Mitigate by building the Exploration environment on the same stack and component library as production.
* **Hiring**: The "Solver" profile — rigorous problem-thinker who can also use AI effectively — requires investment to develop.

---
---

# Model 2: The Rapid Cycles Team

## Core Idea

**Keep specialized roles, but compress the cycle to hours instead of weeks. Problem definition is a dedicated phase, not an afterthought.**

The Rapid Cycles Team preserves the traditional product-design-engineering-QA structure but operates in two distinct modes: **Define** and **Build**. The team alternates between deep problem definition work and rapid build-test-ship cycles.

AI is the accelerant that makes the Build phase fast enough to justify investing serious time in the Define phase. When building takes two weeks, you can't afford to spend a week defining the problem. When building takes two hours, you absolutely can.

## Why This Model Exists

Not every organization can or should abandon specialized roles. Deep design expertise, engineering craftsmanship, and dedicated quality thinking have real value. The problem was never the roles themselves — it was that the slow build cycle compressed problem definition into a rushed sprint planning session.

The Rapid Cycles Team inverts this. Because AI makes building fast, the team can spend **more** time understanding problems than they ever could before — and still ship faster than a traditional team.

## Roles

### Problem Lead (evolved Product Manager)

The Problem Lead's primary job is not writing specs or managing backlogs. It is **ensuring the team solves the right problems.**

In the Define phase, the Problem Lead:

* Conducts and synthesizes user research — interviews, behavioral data, support analysis
* Produces problem definitions with root cause analysis, evidence, outcome metrics, and explicit boundaries
* Challenges the team's assumptions — "Are we sure this is the real problem?"
* Prioritizes which validated problems enter the Build phase

In the Build phase, the Problem Lead:

* Stays available for real-time tradeoff decisions
* Validates that the emerging solution addresses the defined problem (not a different, easier one)
* Uses AI to draft acceptance criteria, build data analysis scripts, and set up measurement
* Does NOT write code, even in exploration — their attention is on the problem, not the solution

**Key discipline**: The Problem Lead must resist the temptation to jump to solutions. When AI can build anything in hours, the urge to say "just build it and see" is strong. The Problem Lead's job is to ensure the "see" part is rigorous — define what success looks like before building starts.

### Designer

Owns the experience. The Designer operates primarily in the Exploration environment during early Build cycles, then transitions changes to production through the standard review process.

In the Define phase:

* Participates in user research and usability testing
* Maps current user journeys and identifies experience-level root causes
* Establishes design constraints and principles for the upcoming build

In the Build phase:

* Works directly in the Exploration environment using AI to build interactive prototypes
* Collaborates with the Builder on production implementation — reviews, adjusts, refines in real time
* Ships frontend changes (component updates, styling, micro-interactions) via PR to production, reviewed by the Builder for system impact
* Ensures coherence with the broader design system

**What the Designer ships directly to production** (via reviewed PR): Component library updates, design system changes, styling refinements, animation and interaction polish, accessibility improvements.

**What the Designer hands to the Builder for production**: Changes that touch data flow, API integration, state management, or complex conditional logic.

### Builder (Engineer)

Owns the production system. In the Rapid Cycles model, the Builder is the person who ensures that everything that reaches users is sound.

In the Define phase:

* Provides technical context — what's feasible, what's expensive, what has hidden dependencies
* Identifies system constraints that should shape the problem definition
* Invests in tooling, infrastructure, and automated quality gates
* Pays down technical debt

In the Build phase:

* Takes the Problem Lead's definition and the Designer's direction and builds it — using AI for implementation speed
* Owns the production codebase — all merges to main go through the Builder
* Reviews and promotes changes from the Exploration environment
* Makes architectural decisions within established guardrails
* Manages feature flags and rollout strategy

**Key responsibility**: The Builder builds and maintains the "safety infrastructure" — CI/CD, feature flags, automated testing, preview deployments, rollback mechanisms — that makes the whole team's pace sustainable.

### Quality Partner

Owns correctness and confidence. The Quality Partner's job becomes more important, not less, when the team ships faster.

In the Define phase:

* Reviews problem definitions for testability — "How will we know this is solved?"
* Identifies edge cases and risk areas in the current system related to the defined problem
* Builds test strategies and automated test scaffolding in advance

In the Build phase:

* Begins testing as soon as there's something to test — often in the Exploration environment
* Uses AI to generate comprehensive test cases, including edge cases the team hasn't considered
* Flags issues in real time so they're fixed within the same cycle
* Validates the final production state before feature flag rollout expands
* Adds regression tests for every issue found

The Quality Partner does not gate production merges (that's the Builder's job), but they **gate feature flag rollout**. A feature doesn't go from 0% to 100% until the Quality Partner confirms it's solid.

## How Work Flows

### The Define Phase (half-day to full day)

```
Problem Lead runs user research synthesis → shares findings
Team reviews evidence together → challenges assumptions
Problem Lead drafts problem definition → root cause, outcome metric, boundaries
Designer maps experience impact → where does this touch the user journey?
Builder assesses technical landscape → constraints, dependencies, opportunities
Quality Partner identifies risk areas → edge cases, testability concerns
Team aligns on problem definition → explicit agreement before building starts
```

The Define phase is not a meeting. It's a series of activities that may span a day or more, with async artifacts (documents, recordings, data analysis) shared between synchronous discussions. The output is a clear, evidence-based problem definition that the whole team has pressure-tested.

### The Build Phase (micro-cycles of 2–4 hours)

```
0:00  — Problem Lead restates the problem and success criteria (all present)
0:15  — Designer sketches approach in Exploration, Builder sets up in production
0:30  — Builder implements with AI, Designer reviews live in Exploration
1:00  — Quality Partner begins testing, flags issues
1:30  — Builder fixes issues, Designer refines
2:00  — Problem Lead validates: "Does this address the root cause we defined?"
2:30  — Team decides: ship, iterate, or park
3:00  — Deploy behind feature flag (if shipping) or document learnings (if parking)
```

A team runs 2–3 micro-cycles per day during the Build phase. The Build phase for a well-defined problem typically lasts 1–2 days.

### The Week

* **Monday**: Define phase for the week's top problems
* **Tuesday–Thursday**: Build phase — micro-cycles
* **Friday morning**: Measure outcomes from the prior week's shipped features. Review feature flag rollout data. Problem Lead synthesizes learnings.
* **Friday afternoon**: Invest in tooling, infrastructure, test automation, and exploration of next week's problem space.

## Codebase Architecture for This Model

The Exploration and Production environments share the same component library and design system, but are otherwise separate:

* **Exploration branch pattern**: `explore/{problem-name}` — Designer and Problem Lead can commit freely. Deploys to preview URL automatically.
* **Production branch pattern**: `feature/{problem-name}` — Builder creates from the validated Exploration work. Standard PR review process.
* **CI gates**: Both environments have automated checks. Production has additional gates (security scanning, performance budgets, integration tests).
* **CODEOWNERS**: Builder is required reviewer for all production changes. Designer is required reviewer for component library changes. Quality Partner is required reviewer for test files.

## When This Works Best

* Teams that already have strong specialists who enjoy their disciplines
* Products where both design quality and engineering rigor matter significantly
* Organizations that want to invest more in problem definition without slowing down shipping
* Teams of 4–6 people
* Environments where real-time collaboration is feasible during Build phases

## Risks

* **Synchronous dependency**: The Build phase requires everyone available simultaneously. Mitigate with async Define phases and flexible scheduling.
* **Define phase skipped under pressure**: When leadership wants features fast, the temptation to skip problem definition is immense. The Problem Lead must protect this time fiercely.
* **Small-problem bias**: The micro-cycle format favors problems that can be solved in hours. Larger initiatives need deliberate decomposition during the Define phase.
* **Problem Lead overload**: If one person is responsible for all problem definition, they become a bottleneck. Mitigate by distributing research across the team and having the Problem Lead synthesize rather than do everything.

---
---

# Model 3: The Amplified Specialist Team

## Core Idea

**Expand each specialist's range into validated exploration, but keep production ownership with engineering. Elevate problem definition as a team-wide discipline, not a PM monopoly.**

The Amplified Specialist Team redefines what each role can do while being precise about where each role's authority ends. A PM can build prototypes — in Exploration. A Designer can ship UI — via reviewed PR. A QA engineer can ship fixes — for specific, bounded code areas. But the production system has clear ownership and clear gates.

The key insight: **AI doesn't turn everyone into an engineer. It turns everyone into someone who can demonstrate their ideas as working software.** The difference between "demonstrating an idea" and "shipping to production" is the difference between a concept car and a road-legal vehicle.

## Why This Model Exists

The Solver Team asks people to be generalists. The Rapid Cycles Team asks people to collaborate intensely in synchronized sessions. Both work, but both require significant organizational change.

The Amplified Specialist Team is designed for the reality that **most product people already have a strong identity in their discipline.** A great PM thinks in terms of user problems and business outcomes. A great designer thinks in terms of interaction patterns and information hierarchy. A great engineer thinks in terms of system behavior and maintainability.

AI doesn't erase these differences — it removes the implementation barrier that prevented each specialist from **proving their ideas work** before asking engineering to build them. This changes the conversation from "trust me, this is the right solution" to "look, I built it, tested it with users, and here's the data."

## Roles

### Product Manager → Problem Definer and Validator

**Core expertise**: User understanding, market context, root cause analysis, outcome definition.

**Primary responsibilities**:

* **Problem definition**: The PM's highest-value activity. Conducting user research, analyzing behavioral data, identifying root causes, and producing rigorous problem definitions. This is not a document exercise — it's an investigative discipline.
* **Hypothesis validation**: Using the Exploration environment to build working prototypes that test whether a proposed solution addresses the defined problem. Testing with real users. Gathering evidence.
* **Outcome ownership**: Defining success metrics, monitoring them after launch, and closing the loop — did the solution actually solve the problem?

**What the PM builds in Exploration**:

* Working prototypes to validate ideas with users before committing engineering resources
* Data analysis scripts and dashboards to measure outcomes
* Simple experiments (A/B test configurations, feature flag setups) for validation

**What the PM does NOT do**:

* Push any code to production — not even "simple" changes. The PM's prototype code serves one purpose: proving an idea works. Production code has different requirements.
* Skip problem definition because "it's easy to just build it." The ease of building makes problem discipline more important, not less.
* Define solutions. The PM defines problems and validates that solutions address them. The how is a collaboration with design and engineering.

**Why PMs shouldn't touch production code**: A PM's incentive is to ship features that move metrics. An engineer's incentive includes system health, maintainability, security, and long-term velocity. These incentives sometimes conflict. Production code ownership by engineering ensures that short-term feature pressure doesn't degrade the system that makes long-term speed possible. PMs should be thrilled that their prototype code works — and equally comfortable when an engineer says "the production version needs to work differently."

### Designer → Experience Owner

**Core expertise**: Interaction design, information architecture, visual coherence, user experience.

**Primary responsibilities**:

* **Experience-level problem analysis**: When the PM identifies a user problem, the Designer maps how it manifests in the user experience. Sometimes the root cause is a design problem, not a feature gap.
* **Solution shaping**: Working in the Exploration environment to build interactive prototypes that demonstrate the right experience.
* **Production UI ownership**: Shipping frontend code — components, styles, interactions, animations — via PR to the production codebase. The Designer has meaningful production access for their domain.

**What the Designer ships to production** (via reviewed PR):

* Component library updates and design system changes
* Styling, layout, and responsive behavior
* Micro-interactions, animations, and transitions
* Accessibility improvements
* Copy and content changes within existing templates

**What the Designer hands to Engineering for production**:

* Changes requiring new API endpoints or data model changes
* Complex state management or business logic
* Anything touching authentication, payments, or sensitive data flows

**CODEOWNERS setup**: The Designer is a required reviewer for `/components/`, `/styles/`, `/design-system/`. Engineering is a required reviewer for everything else. Changes to shared areas require both.

### Engineer → Systems Owner

**Core expertise**: Architecture, system design, performance, reliability, data modeling, security.

**Primary responsibilities**:

* **Production codebase ownership**: The Engineer is the final authority on what merges to production and how. Not as a power trip — as a responsibility. The production system is a shared resource with real consequences.
* **Hard problem solving**: Architecture, data pipelines, infrastructure, performance, security — the work that requires deep system understanding.
* **Promotion and hardening**: Reviewing Exploration code from PMs and Designers, deciding the promotion path, and ensuring production implementations are robust.
* **Safety infrastructure**: Building and maintaining CI/CD, feature flags, automated testing, preview environments, monitoring, alerting, and rollback mechanisms.
* **Velocity multiplication**: The engineer's job is to make every other role more effective. Better Exploration tooling. Better component libraries. Better automated checks. Better deployment pipelines.

**New critical responsibility**: The Engineer is responsible for **making the Exploration environment excellent.** If the sandbox is a pain to use, people won't use it, and they'll pressure to skip straight to production. A first-class Exploration environment — fast, realistic, well-tooled — is infrastructure that protects production quality.

### QA → Quality and Confidence Owner

**Core expertise**: Edge case thinking, test strategy, adversarial perspective, regression awareness.

**Primary responsibilities**:

* **Problem definition input**: "How will we know this is solved?" and "What could go wrong?" are quality questions that should shape the problem definition before building starts.
* **Continuous validation**: Testing in Exploration alongside PMs and Designers. Testing in production after promotion. Testing under feature flags before rollout expansion.
* **Automated test ownership**: Building and maintaining test suites using AI. Every bug found becomes a regression test.
* **Rollout gating**: The Quality Owner gates feature flag rollout progression. A feature doesn't expand from 5% to 50% to 100% without quality sign-off.

**What QA ships to production** (via reviewed PR):

* Test files and test utilities
* Bug fixes within bounded, well-understood areas (with engineer review for anything touching core logic)
* Monitoring and alerting configurations
* Error handling improvements (loading states, fallback behavior, error messages)

**What QA hands to Engineering**: Fixes touching core business logic, data models, or security-sensitive areas.

## How Work Flows

Multiple flows operate in parallel, but all share a common starting point: a defined problem.

### The Problem Definition Flow (required starting point)

1. PM identifies a potential problem — from user research, data, support tickets, or strategic priorities
2. PM investigates the root cause — gathers evidence, talks to users, analyzes data
3. PM produces a problem definition — root cause, evidence, outcome metric, boundaries, constraints
4. Team reviews the problem definition:
   * Designer: "How does this manifest in the experience? Is this a design problem or a feature gap?"
   * Engineer: "What are the technical constraints? What's feasible? What has hidden costs?"
   * QA: "How will we test this? What are the risk areas? What edge cases exist?"
5. Problem definition is refined until the team has a shared, evidence-based understanding
6. Only then does building begin

### PM Validation Flow (Problem → Validated Prototype)

1. PM builds a working prototype in Exploration using AI
2. PM tests with real users — observes behavior, gathers feedback
3. PM measures: does the prototype address the defined root cause?
4. If validated → PM presents evidence to the team and solution enters the Build flow
5. If not validated → PM revisits the problem definition (was the root cause wrong?) or the solution approach

### Build Flow (Validated Idea → Production)

1. Engineer reviews the Exploration code alongside the PM and Designer
2. Engineer determines promotion path: direct promote, harden, or rebuild
3. Engineer (and Designer, for UI work) implements in the production codebase
4. QA validates in the production preview environment
5. Feature launches behind a flag at small percentage
6. QA and PM monitor — metrics, error rates, user feedback
7. Gradual rollout as confidence increases

### Designer-Initiated Flow (Experience Improvement)

1. Designer identifies a UX issue (from testing, analytics, heuristic review)
2. Designer builds improvement in Exploration, validates the experience
3. Designer creates PR to production for frontend-scoped changes
4. Engineer reviews for system impact. QA verifies no regressions.
5. Ships behind feature flag if the change is significant; direct if it's minor (copy, styling)

### QA-Initiated Flow (Defect → Fix → Prevention)

1. QA finds a bug — from testing, monitoring, or user report
2. QA assesses scope: Is this a bounded fix or does it touch core logic?
3. For bounded fixes: QA creates PR with fix and regression test. Engineer reviews.
4. For core logic: QA documents the root cause and reproduction. Engineer implements fix.
5. Regression test added either way.

### Coordination Mechanisms

* **Problem board**: PM maintains a ranked list of defined, evidence-backed problems. This replaces the traditional backlog of solutions.
* **Ship log**: Every change is logged automatically. Team reviews async daily to stay aware.
* **Review norms by risk tier**:
  * **Tier 1 (high risk)**: Data model, auth, payments, infrastructure → Engineer review required before merge
  * **Tier 2 (medium risk)**: Business logic, API changes, new features → Engineer review required, can be async
  * **Tier 3 (low risk)**: UI components, styling, copy, test files → CODEOWNERS review (may be Designer or QA), engineer review optional
* **Weekly outcome review**: PM presents metrics on shipped features. Did they solve the defined problems? What did we learn? This closes the loop and prevents "ship and forget."

## Codebase Architecture for This Model

```
/exploration/                    ← Full team access, preview deployments
  /{problem-name}/               ← Organized by problem, not by role
  /shared/                       ← Design system, components, utilities

/src/                            ← Production source
  /components/                   ← CODEOWNERS: Designer + Engineer
  /styles/                       ← CODEOWNERS: Designer
  /features/                     ← CODEOWNERS: Engineer
  /api/                          ← CODEOWNERS: Engineer
  /infrastructure/               ← CODEOWNERS: Engineer
  /auth/                         ← CODEOWNERS: Engineer (security review)

/tests/                          ← CODEOWNERS: QA + Engineer
  /unit/
  /integration/
  /e2e/

/.github/
  CODEOWNERS
  workflows/
    ci.yml                       ← Runs on all PRs: lint, type check, test, a11y, security
    exploration-deploy.yml       ← Auto-deploys exploration branches to preview URLs
    production-deploy.yml        ← Deploys main to production with feature flags
```

## When This Works Best

* Organizations with strong existing specialists who want to expand their impact without losing their identity
* Products where each discipline's perspective creates distinct, measurable value
* Teams that need a clear answer to "who owns what" for compliance, audit, or regulatory reasons
* Teams transitioning from traditional structures — this model can be adopted incrementally
* Teams of 4–8 people

## Risks

* **Problem definition bottleneck**: If only the PM can define problems, they become the constraint. Mitigate by having the whole team participate in problem identification and evidence gathering, with the PM as synthesizer and quality gate.
* **Exploration becomes a toy**: If the Exploration environment is too far from production, prototypes won't translate. Mitigate by building Exploration on the same stack, components, and data shapes as production.
* **Engineer as bottleneck**: If every promotion requires deep engineering review, speed advantages disappear. Mitigate with risk-tiered review (not everything is Tier 1) and investment in automated quality gates.
* **Role tension**: A Designer who can ship production UI may clash with an Engineer about code quality. Establish clear, shared standards and CODEOWNERS conventions.
* **Metric gaming**: When PMs own outcome metrics, there's temptation to define problems in terms of easily-movable metrics. The weekly outcome review should include qualitative user feedback, not just numbers.

---
---

# Comparing the Three Models

| Dimension | Solver Team | Rapid Cycles Team | Amplified Specialist Team |
|---|---|---|---|
| **Organizing principle** | Problems | Alternating Define/Build phases | Expertise with expanded range |
| **Who defines problems** | Solver (with Strategist review) | Problem Lead (dedicated role) | PM as synthesizer, team contributes |
| **Who touches production code** | Systems Engineer only | Builder (Engineer) only | Engineer + Designer (scoped) + QA (scoped) |
| **Exploration environment** | Heavy use (Solver primary workspace) | Used during Build phase | Used for validation, PM prototypes |
| **Handoffs** | Solver → Systems Engineer | Define → Build (team transition) | Exploration → Production (via review) |
| **Biggest strength** | Maximum problem context density | Protects problem definition time | Incremental to adopt, clear ownership |
| **Biggest risk** | Systems Engineer bottleneck | Define phase gets skipped | PM skips problem work to build prototypes |
| **Best for** | Small, empowered teams | Teams investing in research discipline | Teams transitioning from traditional models |
| **Team size** | 4–7 | 4–6 | 4–8 |

---

# What All Three Models Share

Despite their structural differences, these models share common convictions:

1. **Problem definition is the highest-leverage activity.** When building is fast, the quality of what gets built depends entirely on how well the problem was understood. Every model assigns explicit ownership and gates for problem definition quality.

2. **Not everyone should touch production code — and that's fine.** The value of a PM prototype is proving an idea works. The value of production code is serving users reliably. These are different things with different requirements. Every model separates exploration from production with clear promotion paths.

3. **AI amplifies judgment, not just output.** AI doesn't just make building faster — it makes it possible to validate ideas faster. The real power is in rapid exploration and evidence gathering, not in skipping the thinking.

4. **The engineer's role shifts from "builder" to "systems owner."** Engineers spend less time on routine implementation (AI handles that) and more on architecture, hardening, safety infrastructure, and enabling the rest of the team to explore safely.

5. **Quality is continuous and gated, not sequential.** When the team ships frequently, quality gates must be automated (CI), incremental (feature flags), and owned (someone gates rollout expansion).

6. **The codebase must enforce the operating model.** Branch protections, CODEOWNERS, CI gates, environment separation — these aren't bureaucracy, they're the mechanism that makes speed safe. Without them, "move fast" becomes "break things."

7. **Process should be proportional to blast radius.** An exploration prototype needs minimal process. A production change to the payment system needs significant process. The same team operates at different speeds for different risk levels.

---

# Choosing Your Model

**Choose the Solver Team if**: You want maximum speed with clear problem ownership, you can hire people who are both rigorous thinkers and effective AI users, and you're willing to invest heavily in a Systems Engineer who enables everyone else.

**Choose the Rapid Cycles Team if**: You want to structurally protect problem definition time, you have strong specialists who work well together in focused sessions, and you believe the biggest risk is building the wrong thing fast.

**Choose the Amplified Specialist Team if**: You want to evolve from a traditional structure, your people have strong discipline identities they want to expand (not abandon), and you need clear ownership boundaries for compliance or organizational clarity.

Or combine elements. These are thinking tools, not religions.

---

# One Sentence Summaries

**Solver Team**: Problem owners explore and validate end-to-end using AI, while a Systems Engineer ensures production remains sound.

**Rapid Cycles Team**: Dedicated problem definition phases feed rapid build cycles, ensuring the team solves the right problems before AI accelerates execution.

**Amplified Specialist Team**: Every specialist can explore and validate in a sandbox, but production code flows through clear ownership gates that match each role's expertise to its blast radius.
