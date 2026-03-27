# The AI-Native Product Process at Neon One

## What This Is

This is a practical process model — not a research document, not an org chart. It describes **how work actually flows** when a product team is AI-native, mapped to three real workstreams at Neon One:

1. **Flagship iteration** — evolving Neon CRM, Fundraise, Membership (the core revenue products)
2. **Greenfield** — building new products (e.g., Neon Launch, new capabilities, adjacent markets)
3. **Quality of life** — bugs, tech debt, performance, developer experience, small wins

The process is the same across all three. What changes is the **entry point**, the **depth of problem definition**, and the **speed of the loop**.

---

# The Core Loop: Specify → Build → Evaluate → Ship

Every piece of work, regardless of workstream, follows the same loop. This is not sprints. It is not waterfall. It is a **continuous flow of spec-driven iterations** where the spec is the source of truth and code is a generated artifact.

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   SPECIFY          BUILD           EVALUATE        SHIP     │
│   ───────          ─────           ────────        ────     │
│   Problem def  →   AI agents   →   Human review  → Deploy  │
│   Spec writing     generate        + AI-assisted    behind  │
│   Acceptance       code from       quality panel    feature │
│   criteria         spec                             flags   │
│                                                             │
│   ◄──────────── FEEDBACK ─────────────────────────────────► │
│   Evaluate informs next spec. Ship informs next problem.    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**The critical shift**: Building is no longer the expensive step. **Specifying and evaluating are.** The process invests human time where it has the highest leverage — defining the right problem and judging whether the solution is good enough — and delegates the middle to AI agents.

This is not theoretical. GitHub released [Spec Kit](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/) (72.7k stars, supports 22+ AI agent platforms including Claude Code). AWS built [Kiro](https://kiro.dev/), an entire IDE around spec-driven development using three structured markdown files (requirements, design, tasks). [Anthropic's 2026 Agentic Coding Trends Report](https://claude.com/blog/eight-trends-defining-how-software-gets-built-in-2026) documents agents now completing **20 autonomous actions** before requiring human input — double what was possible six months prior. The pattern is converging fast.

---

# How Each Workstream Enters the Loop

## Flagship Iteration (Neon CRM, Fundraise, Membership)

**Entry point: Evidence-driven problem definition.**

The flagship products have users, data, support tickets, and Pendo analytics. Work starts with a real signal — not a feature request, not an executive's idea, not a competitor feature.

| Step | What Happens | Who Leads |
|------|-------------|-----------|
| **Signal** | Pendo usage data, support ticket patterns, user interview insights, NPS/feedback surface a problem | PM + Data |
| **Specify** | PM writes a problem spec: what's broken, for whom, evidence, success metric, boundaries. AI assists with research synthesis but the judgment is human. | PM |
| **Design intent** | Designer reviews the spec, adds experience constraints and intent — not mockups, but design principles for this problem ("must work on mobile," "should feel lightweight," "don't break existing muscle memory") | Designer |
| **Technical spec** | Engineer reviews problem + design intent, writes implementation spec: approach, affected systems, risk tier, test strategy. AI generates initial draft from the problem spec; engineer refines. | Engineer |
| **Build** | AI agents generate code from spec. Engineer orchestrates, reviews, iterates. Multiple agents can run in parallel on decomposed tasks. | Engineer + AI |
| **Design-in-the-loop** | Designer reviews working software on preview deployment. Iterates on real UI, not mockups. Adjustments go back through the build step — fast, because rebuilding from a revised spec is cheap. | Designer |
| **Evaluate** | AI-assisted code review (specialist agents for correctness, security, performance). Human review focuses on architectural judgment and product fit. QA validates against acceptance criteria. | Engineer + QA |
| **Ship** | Deploy behind feature flag. Gradual rollout. Measure against the success metric from the spec. | PM + Engineer |
| **Learn** | Did it move the metric? What did users actually do? Feed back into the next signal. | PM |

**Cycle time target**: Days, not sprints. A well-specified problem can go from spec to flagged production in 2-5 days.

## Greenfield (New Products / New Capabilities)

**Entry point: Hypothesis + rapid spec-build-evaluate loops.**

Greenfield work has no existing users to observe. The loop is the same, but the **specify step is lighter and the loop is faster** — because the goal is learning, not shipping.

| Step | What Happens | Who Leads |
|------|-------------|-----------|
| **Hypothesis** | PM frames a bet: "We believe [audience] has [problem] and would pay for [solution category]." This is NOT a full spec — it's a testable assumption. | PM |
| **Rapid spec** | Enough spec for AI to build a functional prototype. User stories, key flows, acceptance criteria for the hypothesis test. Keep it lean — you're going to throw most of this away. | PM + Engineer |
| **Prototype build** | AI agents generate a working prototype from spec. Not a mockup — real software that a user can interact with. This is where Claude Code, Kiro, or Spec Kit shine. | Engineer + AI |
| **Design shaping** | Designer works directly on the prototype. This isn't polishing — it's shaping. Does the flow make sense? Is the information architecture right? Does it feel like a Neon One product? | Designer |
| **User exposure** | Put it in front of real nonprofits. Watch them use it. This is the evaluation step — not code review, but user validation. | PM + Designer |
| **Decide** | Kill it, pivot the spec, or graduate to flagship-level process for production hardening. | Team |

**Cycle time target**: Hypothesis to user exposure in 1-2 weeks. Multiple hypotheses running in parallel.

**Key difference from flagship**: Greenfield loops are **disposable by design**. The code from a prototype may never ship to production. The learning always ships. When something graduates, it enters the flagship process with a production-grade spec and proper engineering.

## Quality of Life (Bugs, Tech Debt, Performance, DX)

**Entry point: Signal from systems, not people.**

QoL work is triggered by monitoring, error rates, performance budgets, CI failure trends, developer friction, and support escalations. The spec is short. The loop is tight.

| Step | What Happens | Who Leads |
|------|-------------|-----------|
| **Signal** | Alert fires. CI success rate drops. Support tickets spike on a specific flow. Developer reports friction in a specific area. CircleCI/monitoring dashboards surface the issue. | Automated + Engineer |
| **Triage** | Engineer assesses: severity, blast radius, root cause hypothesis. Quick spec: "X is broken because Y. Fix by Z. Acceptance: metric returns to baseline." | Engineer |
| **Build + fix** | AI agent generates fix from spec. For well-defined bugs, this can be fully autonomous with human review at the end. | Engineer + AI |
| **Verify** | Automated test suite + AI-assisted review. For low-risk changes (copy, styling, config), this can be lightweight. For infrastructure/data changes, full review panel. | Engineer + QA |
| **Ship** | Deploy. No feature flag needed for fixes. Confirm metric recovery. | Engineer |

**Cycle time target**: Hours to a day. Many QoL items can be same-day from signal to ship.

---

# The Orchestration Layer

This is the infrastructure that makes the process work. Without it, you have individuals using AI tools. With it, you have an AI-native organization.

## Layer 1: The Spec System

**The spec is the new artifact.** Not Jira tickets. Not user stories in sprint backers. Structured specs in markdown that serve as both human communication AND agent instructions.

A spec at Neon One should contain:

```markdown
# Problem
[What's broken, for whom, evidence]

# Success Metric
[How we'll know it's solved — measurable]

# Boundaries
[What we're NOT solving. Explicit scope limits.]

# Design Intent
[Experience principles, not pixel specs]

# Technical Approach
[Architecture, affected systems, risk tier]

# Acceptance Criteria
[Testable conditions for "done"]

# Tasks
[Decomposed work items for agents — each independently implementable and testable]
```

This spec lives in the repo alongside the code. It's version-controlled. It evolves as the team learns. It's the source of truth that agents build from and reviewers evaluate against.

**Why this matters**: When building is cheap, the quality of the instruction becomes everything. A vague prompt produces plausible-looking garbage. A precise spec produces focused, testable, reviewable code. As [Addy Osmani writes](https://addyosmani.com/blog/good-spec/): "AI generates the artifacts; you ensure they're right."

## Layer 2: The Agent Harness

[Harness engineering](https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026) is the emerging discipline of designing the constraints and feedback loops around AI agents. At Neon One, this means:

### CLAUDE.md / Agent Configuration

Every major AI coding tool now reads a project-level config file — Claude Code uses `CLAUDE.md`, Codex CLI uses `AGENTS.md`, Cursor uses `.cursorrules`, Copilot uses `copilot-instructions.md`. [AGENTS.md is emerging as a cross-tool universal standard](https://www.deployhq.com/blog/ai-coding-config-files-guide). Best practice: maintain one canonical file and have tool-specific files reference it.

Every repo has a `CLAUDE.md` (or equivalent) that gives agents persistent context:
- Codebase architecture and conventions
- Tech stack with versions
- Testing requirements and patterns
- File organization rules
- Hard boundaries (never modify auth, never delete migrations, etc.)
- Code style examples (not descriptions — actual code)

This is not documentation for humans. It's the **operating manual for agents**. It's version-controlled and maintained as seriously as the code itself.

### Guardrails (Three-Tier Boundaries)

| Tier | Description | Examples |
|------|-------------|---------|
| **Always** | Agent can do autonomously | Run tests, lint, format, generate boilerplate, create feature branches |
| **Ask First** | Agent proposes, human approves | Modify database schemas, change API contracts, alter shared components |
| **Never** | Agent cannot touch | Production deployments, auth/security systems, data migrations, delete operations |

### Agent Decomposition

Complex work decomposes into focused agent tasks. Each task:
- Is independently implementable and testable
- References a specific section of the spec
- Has clear acceptance criteria
- Produces a reviewable artifact (PR, not just code changes)

Engineers orchestrate multiple agents in parallel — one working on the API endpoint, another on the UI component, another generating tests. This is the [OpenAI model](https://shiftmag.dev/openai-shares-how-theyre-turning-engineers-into-ai-team-leads-8262/) at a practical scale.

### The Autonomy Spectrum

Not everything needs the same level of human involvement. A progressive model is emerging:

| Level | Description | When to Use |
|-------|-------------|-------------|
| **Human in the loop** | Human approves every action | High-risk: auth, payments, data migrations |
| **Human on the loop** | Agent acts autonomously, human reviews critical decisions | Medium-risk: new features, business logic |
| **Human out of the loop** | Full autonomy for low-risk work | Low-risk: formatting, test generation, dependency updates, documentation |

The harness configuration (guardrails, risk tiers) determines where each type of work falls on this spectrum. Over time, as the team builds confidence and the harness matures, more work shifts rightward.

## Layer 3: The Quality Panel

The review bottleneck is real — [91% increase in review time](https://www.faros.ai/blog/ai-software-engineering) on high-AI teams. But the tooling has caught up. [GitHub Copilot code review](https://github.blog/ai-and-ml/github-copilot/60-million-copilot-code-reviews-and-counting/) has hit **60 million reviews** (10x growth since April 2025), now accounting for more than 1 in 5 code reviews on GitHub. It surfaces actionable feedback in 71% of reviews and stays silent in 29% (noise reduction). The answer is not "review harder." It's **tiered, AI-assisted quality orchestration across multiple layers**.

### Four-Layer Quality Architecture

Quality isn't a single gate — it's a pipeline that catches issues progressively earlier:

| Layer | When | What | Human Involvement |
|-------|------|------|-------------------|
| **IDE** | As code is written | Real-time semantic analysis, inline suggestions, instant lint/type errors | None — ambient |
| **CLI** | Before push | Developer runs AI review locally (e.g., CodeRabbit CLI). Catches 95%+ of bugs before the first commit. | Developer reads findings |
| **PR** | On pull request | Automated specialist agents run on every PR via CI. Auto-merge eligible for low-risk. | Varies by risk tier |
| **Human** | After AI triage | Risk-based human review focused on architecture and product fit, not syntax | Full judgment |

The emerging pattern: **one AI writes code, another AI reviews it, and the human orchestrates.** Critically, AI reviews do not count toward required human approvals — they inform and accelerate human review, not replace it.

### Risk-Tiered Review

Not all changes carry equal risk. The review process should match the risk:

| Risk Tier | What It Covers | Review Process |
|-----------|---------------|----------------|
| **Low** | Copy, styling, config, test additions | AI review panel + auto-merge if clean. Human spot-checks. |
| **Medium** | New features, UI components, business logic | AI review panel + one human reviewer focused on product fit and architecture |
| **High** | Database changes, API contracts, auth, payments, data handling | AI review panel + two human reviewers + explicit QA validation |
| **Critical** | Infrastructure, deployment config, security | Full team review. No AI auto-suggestions. |

### The Specialist Agent Review Panel

Instead of one generalist reviewer, deploy [specialized review agents](https://www.qodo.ai/blog/5-ai-code-review-pattern-predictions-in-2026/) in parallel:

- **Correctness agent**: Logic bugs, edge cases, null handling
- **Security agent**: Auth, injection, data exposure, secret leakage
- **Performance agent**: N+1 queries, algorithmic complexity, bundle size
- **Standards agent**: Neon One conventions, component patterns, naming
- **Requirements agent**: Does this actually satisfy the spec's acceptance criteria?

A coordinator consolidates findings into a single review with **severity-driven triage**: Action Required (blocks merge), Recommended (advisory), Minor (suggestions). Human reviewers inherit a pre-analyzed PR, not a raw diff.

### Attribution-Based Learning

Track what happens after review suggestions: accepted, modified, dismissed. Over time, this reveals which review patterns actually improve quality vs. generate noise. The system calibrates itself.

## Layer 4: The Design System as Agent Infrastructure

The Neon One design system isn't just for designers — it's **agent infrastructure**. When agents build UI, they should build with real components, real tokens, real patterns.

This means:
- **Design tokens** (colors, spacing, typography, shadows) are code — consumed by agents directly, following [DTCG standards](https://www.supernova.io/blog/the-future-of-enterprise-design-systems-2026-trends-and-tools-for-success) for interoperability
- **Component library** is the agent's palette — agents compose from existing components, not raw HTML
- **Pattern documentation** includes agent-readable examples — not just Storybook, but spec-compatible descriptions of when/how to use each pattern
- **Brand constraints** are encoded — agents can't generate off-brand UI if the system constrains them
- **MCP server for the design system** — tools like [Supernova](https://learn.supernova.io/latest/design-systems/getting-started/mcp-for-design-system-LIHAMhjr-LIHAMhjr) now provide MCP servers that give AI agents programmatic access to design tokens, components, documentation, and assets. The MCP server converts documentation into clean Markdown and fully resolves token references, so agents generate code that is 100% on-system.

When a designer reviews a preview deployment, they should be evaluating **composition and intent**, not catching the agent using the wrong shade of blue. The design system prevents that class of error entirely.

## Layer 5: Preview Environments as the Collaboration Surface

Every PR generates a live preview URL. This is where the team converges:

- **Designers** review and iterate on real software, not mockups
- **PMs** validate against the problem spec with real interactions
- **QA** tests acceptance criteria on a real deployment
- **Engineers** verify integration and performance

Preview environments replace the old handoff chain (spec → mockup → build → review → test). Everyone sees the same working software, simultaneously, and feedback loops are immediate.

This requires infrastructure investment: automated preview deployments, synthetic data seeding, feature flag integration in previews. It's the highest-ROI infrastructure investment for an AI-native team.

---

# What Changes About Each Role

This is not about new titles or new org charts. It's about what each person actually does differently.

## Product Manager → Problem Definer + Outcome Owner

**Before AI**: Wrote specs, managed backlogs, prioritized features, coordinated sprints.

**AI-native**: Spends the majority of time on **problem investigation** — user research, data analysis, support ticket patterns, Pendo analytics. Writes problem specs, not feature specs. Owns the success metric and the feedback loop after shipping. Uses AI to synthesize research and draft specs, but the judgment about what's worth solving is irreducibly human.

**Doesn't do**: Sprint management, ticket grooming, standup facilitation. These artifacts of slow-building don't survive in continuous flow.

**New skill**: Writing specs that are precise enough for agents to build from. This is the highest-leverage PM skill in 2026. A vague spec produces a plausible-looking wrong answer. A precise spec with clear acceptance criteria produces focused, testable, reviewable output.

## Designer → Experience Strategist + Quality Judge

**Before AI**: Created mockups and prototypes in Figma. Handed off to engineering. Reviewed implementation for fidelity.

**AI-native**: Sets design intent and experience constraints at the spec level. Reviews and iterates on working software via preview deployments. Uses AI tools to rapidly explore visual directions. Maintains and evolves the design system (which is now agent infrastructure). Evaluates whether AI-generated UI serves real user needs.

**Doesn't do**: Pixel-perfect mockups as handoff artifacts. Static Figma files that become instantly outdated.

**New skill**: Evaluating AI-generated interfaces against user needs and brand standards. Articulating design intent as constraints that agents can follow, not as pixel specifications. As [Teresa Torres has emphasized](https://www.producttalk.org/author/teresa/), the fundamentals of discovery — understanding users, defining opportunity spaces — matter more than ever when building is cheap.

**The Notion model**: Brian Lovin (designer at Notion AI) built a [Prototype Playground](https://www.lennysnewsletter.com/p/i-havent-written-a-single-line-of) — a shared Next.js repo where designers describe what they want to Claude Code, which generates the prototype. His setup: terminal with Claude Code on one side, code editor in the middle, live browser preview on the other. "I haven't written a single line of front-end code in 3 months." The key insight: "I don't think you can design a good chat experience in Figma... what you can't design in Figma is what it actually will feel like to use that thing." Custom skills and commands automate the repetitive parts. His rule: "Anytime the AI asks you to do something, try your best to see if you could teach the AI to answer that question for itself."

## Engineer → System Architect + Agent Orchestrator

**Before AI**: Wrote code. Reviewed code. Fixed bugs. Managed deployments.

**AI-native**: Writes technical specs and agent configurations. Orchestrates multiple AI agents working in parallel. Reviews AI-generated code for architectural fitness (not syntax or formatting — agents handle that). Maintains the harness: CLAUDE.md, guardrails, CI gates, the agent toolchain. Makes the architectural decisions that agents can't — service boundaries, data models, performance trade-offs, security posture.

**Doesn't do**: Write boilerplate, implement straightforward CRUD, manually format code, write routine test cases.

**New skill**: Harness engineering — designing the constraints, feedback loops, and configurations that make agents reliable. This is the [emerging discipline](https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026) that separates "person using Copilot" from "AI-native engineering."

## QA → Quality Strategist + Acceptance Validator

**Before AI**: Wrote test plans. Executed manual tests. Filed bugs. Wrote automated tests.

**AI-native**: Defines acceptance criteria in specs (these become both human checkpoints AND agent test targets). Reviews AI-generated test suites for coverage gaps, missing edge cases, and [fake test coverage](https://www.prnewswire.com/news-releases/ox-report-ai-generated-code-violates-engineering-best-practices-undermining-software-security-at-scale-302592642.html) (tests that pass but don't validate). Performs risk analysis — which changes need deep verification, which are safe for lightweight review. Validates on preview environments against real acceptance criteria.

**Doesn't do**: Write routine test cases from scratch (agents generate these from specs). Execute repetitive manual regression.

**New skill**: Detecting when AI-generated tests are superficial — when they check syntax but miss logic, when coverage numbers lie. This is the QA equivalent of "reviewing AI code" and it requires deep domain knowledge.

---

# Applying to Neon One: A Concrete Example

## Flagship Example: Improving Donor Retention Workflow in Neon CRM

**Signal**: Pendo data shows 34% of users who start creating a donor retention campaign abandon at step 3 (audience selection). Support tickets confirm: "I can't figure out how to segment my donors by giving history."

**Specify**:
```
Problem: Users can't effectively segment donors for retention campaigns.
Evidence: 34% abandonment at audience selection. 12 support tickets/month.
Success metric: Reduce step-3 abandonment to <15%.
Boundaries: Don't redesign the entire campaign flow. Focus on the audience selector.
Design intent: Must feel like a natural extension of the existing flow.
  Should surface common segments (lapsed donors, recurring donors)
  without requiring manual filter construction.
Technical approach: Extend existing segment builder.
  Add pre-built segment templates. Low risk — UI-only changes.
Risk tier: Medium (business logic in segment definitions).
```

**Build**: Engineer decomposes into 3 agent tasks: (1) pre-built segment template data model + API, (2) segment picker UI component, (3) integration into campaign flow. Three agents work in parallel. ~4 hours of agent work, ~2 hours of engineer orchestration and review.

**Design-in-the-loop**: Designer reviews preview deployment. "The segment picker feels buried — move it above the fold. The template names are too technical — use donor-friendly language like 'Donors who stopped giving' instead of 'Lapsed > 90 days'." Engineer updates spec, agents rebuild in ~30 minutes.

**Evaluate**: AI review panel catches a missing null check on empty segments. Standards agent flags a component that doesn't use the design system's dropdown. Engineer fixes both. QA validates the 5 acceptance criteria on the preview environment.

**Ship**: Deploy behind flag. Enable for 10% of users. Monitor abandonment rate.

**Learn**: After 2 weeks, step-3 abandonment drops to 11%. Ship to 100%. Close the loop.

**Total time: ~4 days from signal to flagged production.**

## Greenfield Example: Exploring AI-Powered Grant Writing Assistance

**Hypothesis**: "Small nonprofits struggle with grant writing. An AI assistant that understands their mission, programs, and financials (from Neon CRM data) could help them write better grant applications."

**Rapid spec**: 3 key flows — (1) connect to existing Neon CRM org data, (2) select a grant opportunity, (3) generate a draft application section with org-specific context. Acceptance: users rate generated drafts as "useful starting point" >60% of the time.

**Prototype build**: AI agents generate a functional prototype in ~3 days. Real API connecting to Neon CRM data. Real AI generation. Real UI — not a mockup.

**Design shaping**: Designer reviews prototype. "The grant draft feels generic — needs to surface specific program outcomes and financials from their CRM data to feel credible. Also, nonprofits won't trust a fully-generated draft — show them what data informed each section."

**User exposure**: 5 nonprofits test it. 3 love it. 2 say "the drafts miss our voice." Insight: the tool needs a "tone" input — let orgs describe their writing style.

**Decide**: Promising. Revise spec with tone input. Run another prototype cycle. If validated, graduate to flagship process for production hardening.

## QoL Example: CI Success Rate Recovery

**Signal**: CircleCI dashboard shows main branch success rate dropped from 88% to 72% over the past week. Alert fires.

**Triage**: Engineer investigates. Root cause: a new dependency introduced flaky timing-sensitive tests. 4 test files affected. Low blast radius, clear fix.

**Build**: Engineer writes a 5-line spec. AI agent generates fixes for all 4 test files (replace timing-dependent assertions with deterministic alternatives). ~20 minutes.

**Verify**: AI review panel confirms fix addresses the flakiness pattern. Automated test suite runs green 5x consecutively. Low risk tier — auto-merge eligible.

**Ship**: Merged. CI success rate recovers to 87% within 24 hours.

**Total time: ~2 hours from signal to fix.**

---

# The Orchestration Stack at Neon One

Putting it all together — the layers of infrastructure that make this process real:

```
┌──────────────────────────────────────────────────────────┐
│                    HUMAN LAYER                           │
│  Problem definition · Design intent · Architectural     │
│  judgment · User validation · Outcome evaluation         │
├──────────────────────────────────────────────────────────┤
│                    SPEC LAYER                            │
│  Problem specs · Technical specs · Acceptance criteria   │
│  Task decomposition · Living in the repo alongside code  │
├──────────────────────────────────────────────────────────┤
│                    AGENT LAYER                           │
│  Claude Code · Kiro · Copilot · Specialized agents       │
│  Orchestrated by engineers · Constrained by harness      │
├──────────────────────────────────────────────────────────┤
│                    HARNESS LAYER                         │
│  CLAUDE.md · Guardrails (Always/Ask/Never) · Agent       │
│  decomposition patterns · Token/cost management          │
├──────────────────────────────────────────────────────────┤
│                    QUALITY LAYER                         │
│  Specialist review agents · Risk-tiered review ·         │
│  Severity triage · Attribution learning · CI gates       │
├──────────────────────────────────────────────────────────┤
│                    PLATFORM LAYER                        │
│  Preview environments · Feature flags · Design system    │
│  as code · Monitoring · Pendo · Synthetic data           │
├──────────────────────────────────────────────────────────┤
│                    DELIVERY LAYER                        │
│  CI/CD · Automated deployment · Gradual rollout ·        │
│  Rollback · Metric dashboards                            │
└──────────────────────────────────────────────────────────┘
```

## What Neon One Needs to Invest In (Priority Order)

### 1. The Spec Practice (Low cost, high leverage)
Start writing structured specs today. No tooling required — just markdown in the repo. Train the team on the format. This is the single highest-leverage change because it improves AI output quality immediately.

### 2. Agent Harness Configuration (Low cost, high leverage)
Create and maintain CLAUDE.md files for every repo. Define the three-tier guardrails. Document conventions in agent-readable format. This is a week of work that pays dividends on every subsequent agent interaction.

### 3. Preview Environments (Medium cost, critical infrastructure)
Every PR gets a live preview URL with synthetic data. This becomes the collaboration surface — designers, PMs, QA, and engineers all converge on working software instead of passing artifacts.

### 4. AI-Assisted Code Review (Medium cost, addresses the bottleneck)
Deploy specialist review agents (CodeRabbit, Qodo, or equivalent). Configure risk-tiered review. This directly addresses the 91% review time increase that neutralizes AI productivity gains.

### 5. Design System as Agent Infrastructure (Medium cost, quality multiplier)
Ensure design tokens, components, and patterns are agent-consumable. This prevents the quality degradation that comes from agents generating off-system UI.

### 6. Feature Flag Infrastructure (Medium cost, safety net)
Every new feature ships behind a flag. Gradual rollout. Instant rollback. Metric measurement built into the flag system. This is what makes speed safe.

### 7. Spec-Driven Tooling (Higher cost, accelerator)
Evaluate Spec Kit, Kiro, or custom tooling that formalizes the specify → plan → tasks → implement workflow. This comes after the practice is established — tooling automates a process that already works manually.

---

# What This Process Kills

To be honest about what goes away:

- **Sprint ceremonies**: No sprint planning, no sprint review, no sprint retro in the traditional sense. Replace with continuous flow and regular (weekly) team retrospectives focused on process quality and learning.
- **Jira ticket grooming**: Specs in the repo replace ticket-based work management. Work is tracked by spec status (drafting → building → evaluating → shipped → measured), not by ticket movement across boards.
- **Design handoff**: There is no handoff. Designers and engineers work on the same preview deployment simultaneously.
- **Manual test execution**: Agents generate tests from specs. QA validates coverage quality, not test execution.
- **The "PM as project manager" pattern**: PMs are problem investigators and outcome owners, not coordinators. Coordination overhead drops dramatically when the build step takes hours instead of weeks.
- **Estimation**: When building from a spec takes days instead of weeks, estimation loses most of its value. The team commits to problems, not timelines.

---

# What This Requires

To be honest about the preconditions:

- **Spec-writing discipline**: The hardest cultural shift. People must slow down on problem definition precisely because everything after it is fast. This is counterintuitive and requires practice.
- **Trust in the process**: Managers must accept that "we shipped in 3 days" is normal, not suspicious. The work is in the spec and the evaluation, not the build.
- **Engineering investment in infrastructure**: Preview environments, CI gates, feature flags, agent configurations — this is real engineering work that pays off over months, not days.
- **Willingness to throw things away**: Especially in greenfield. Prototypes are disposable. The learning is the product. If an agent-generated solution doesn't work, respec and rebuild — it costs hours, not weeks.
- **Continuous learning**: The tools are moving fast. Claude Code, Kiro, Spec Kit, review agents — the team needs dedicated time to evaluate and adopt new capabilities. The Shopify model (AI fluency as a baseline expectation, everyone experimenting) is the cultural target.

---

# Sources

## Spec-Driven Development
- [GitHub Spec Kit](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/) — Open-source toolkit for spec-driven AI development
- [Kiro IDE](https://kiro.dev/) — AWS's agentic IDE built around spec-driven development
- [Addy Osmani - How to Write a Good Spec for AI Agents](https://addyosmani.com/blog/good-spec/) — Practical spec-writing guide
- [Allstacks - Spec-Driven Development Isn't Waterfall](https://www.allstacks.com/blog/spec-driven-development-isnt-waterfall-why-the-ai-coding-bottleneck-changed-everything)
- [Spec-Driven Development Is Eating Software Engineering](https://medium.com/@visrow/spec-driven-development-is-eating-software-engineering-a-map-of-30-agentic-coding-frameworks-6ac0b5e2b484) — Map of 30+ agentic coding frameworks

## Orchestration & Harness Engineering
- [What Is Harness Engineering?](https://www.nxcode.io/resources/news/what-is-harness-engineering-complete-guide-2026) — Complete guide for AI agent development
- [CLAUDE.md and Every AI Config File Explained](https://www.deployhq.com/blog/ai-coding-config-files-guide) — Configuration convergence across tools
- [Claude Code Agent Teams](https://code.claude.com/docs/en/agent-teams) — Orchestrating teams of Claude Code sessions
- [OpenAI Engineers as AI Team Leads](https://shiftmag.dev/openai-shares-how-theyre-turning-engineers-into-ai-team-leads-8262/) — Parallel agent supervision in practice
- [Anthropic: 8 Trends Defining How Software Gets Built in 2026](https://claude.com/blog/eight-trends-defining-how-software-gets-built-in-2026) — Agentic coding trends with case studies
- [Anthropic: Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices) — CLAUDE.md guidelines
- [BMAD Method](https://docs.bmad-method.org/) — AI-driven development framework with specialized agents

## Quality Orchestration
- [5 AI Code Review Pattern Predictions 2026](https://www.qodo.ai/blog/5-ai-code-review-pattern-predictions-in-2026/) — Specialist agents, severity triage, attribution learning
- [GitHub: 60 Million Copilot Code Reviews](https://github.blog/ai-and-ml/github-copilot/60-million-copilot-code-reviews-and-counting/) — Scale and agentic architecture
- [Faros AI Productivity Paradox](https://www.faros.ai/blog/ai-software-engineering) — 91% review time increase, the data behind the bottleneck
- [CodeRabbit State of AI Code Generation](https://www.coderabbit.ai/blog/state-of-ai-vs-human-code-generation-report) — AI vs human code quality data
- [Addy Osmani: Code Review in the Age of AI](https://addyo.substack.com/p/code-review-in-the-age-of-ai) — Practical review patterns

## Process & Culture
- [Shopify AI Cultural Adoption](https://www.firstround.com/ai/shopify) — Culture-first, not restructure-first
- [Stripe AI Engineering Culture](https://www.cjroth.com/blog/2026-02-18-building-an-elite-engineering-culture) — Small senior teams, writing-driven, AI with rigor
- [EY.ai PDLC](https://www.ey.com/en_us/newsroom/2026/03/ernst-young-llp-and-8090-launch-ey-ai-pdlc) — AI-native product development lifecycle
- [HBR - Overcoming Organizational Barriers to AI Adoption](https://hbr.org/2025/11/overcoming-the-organizational-barriers-to-ai-adoption) — People, process, politics > technology
- [The Future of Product Design: AI-Native Digital Services](https://startup-house.com/blog/future-of-product-design-ai-workflows-2026) — Designer workflow in 2026

## Design
- [Notion's Prototype Playground — Brian Lovin](https://www.lennysnewsletter.com/p/i-havent-written-a-single-line-of) — The best real-world example of design-in-the-loop with Claude Code
- [Supernova MCP for Design Systems](https://learn.supernova.io/latest/design-systems/getting-started/mcp-for-design-system-LIHAMhjr-LIHAMhjr) — AI agents with programmatic access to design tokens
- [Supernova - Future of Enterprise Design Systems 2026](https://www.supernova.io/blog/the-future-of-enterprise-design-systems-2026-trends-and-tools-for-success) — Design systems as agent infrastructure
- [Designer Fund - Shifts Designers Can't Ignore](https://designerfund.com/blog/four-shifts-designers-cant-ignore-in-the-age-of-ai) — From creation to strategic direction
