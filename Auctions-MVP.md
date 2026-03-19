# Auction Fundraising MVP

## Problem Description
Nonprofits running fundraising auctions lack a modern, purpose-built tool that connects auction data to their donor management systems. They either use expensive, siloed auction platforms that require manual data re-entry into their CRM, or resort to paper bid sheets and spreadsheets — losing donor insights, checkout speed, and fundraising revenue. (49 words)

## Overall Context

**Strategic Priority:** Launch a standalone auction product extending Neon One's portfolio into event fundraising, serving any nonprofit regardless of CRM, with first-class Neon ecosystem data binding. (20 words) [See /company-priorities skill for current strategic priorities]

**Job-to-be-Done:** Nonprofit event staff to address the problem of auction tools that trap fundraising data in silos disconnected from their donor records. (19 words)

A standalone auction platform built on microservices architecture, authenticated through Neon One SSO, with data interoperability mechanisms that enable CRM sync — optimized for Neon products but available to any nonprofit. (28 words)

## Opportunity by Stakeholder

| Stakeholder | Opportunity |
|---|---|
| **Neon One** | Enter the $400M+ nonprofit auction market with a standalone product that drives net-new revenue, expands the Neon ecosystem, and creates a CRM acquisition funnel. (20 words) |
| **Nonprofit Leadership** | Access a modern auction tool that flows data into their existing CRM — reducing software silos, manual reconciliation, and total cost of ownership. (20 words) |
| **Nonprofit Staff** | Run an auction with a purpose-built tool where data automatically transfers to their donor management system instead of living in a disconnected spreadsheet or platform. (20 words) |

## User Scenarios

| # | User Role | Use Case | Desired Outcome | Why it Matters | Core Need |
|---|---|---|---|---|---|
| 1 | Ezra (Events Coordinator) | Create and configure a silent auction for a fundraising gala | Auction items, bidding rules, and event details are set up in a dedicated tool designed for auction workflows | Ezra currently juggles 2-3 systems per event; existing tools are either enterprise-priced ($800-$3,000/yr) or lack auction-specific workflows. 50% of auction-holding nonprofits use no dedicated software at all | I need to create an auction catalog with items, starting bids, increments, FMV, categories, and images in a tool purpose-built for nonprofit auctions so that setup is fast and I don't have to adapt generic event software. |
| 2 | Ezra (Events Coordinator) | Manage night-of checkout and payment collection | All winning bids are settled with payment status tracked per bidder, and the data is ready to transfer to the CRM | Checkout chaos — long lines, missed bids, wrong totals — is the #1 operational pain point at auction events; post-event data entry into the CRM compounds the problem | I need to view each bidder's winning items, process payment, and mark items as paid/collected so that checkout is fast and accurate without manual tallying or post-event data re-entry. |
| 3 | Donna (Development Director) | Access auction donor data in her CRM after the event | Auction purchases, donor amounts, and FMV-adjusted tax-deductible values are available in constituent records via data transfer | When auction data lives in a disconnected tool, Development loses visibility into donor generosity signals; 70% of surveyed nonprofits rated CRM integration as the "Most Important" factor in choosing an auction tool | I need auction transaction data — including item purchased, amount paid, and tax-deductible amount — to transfer into my CRM constituent records so that I have a complete giving history for stewardship. |
| 4 | Smitha (Executive Director, Small Org) | Evaluate auction fundraising performance | A dashboard shows total raised, items sold, average bid, and goal progress within the auction platform | Small orgs (71% under $1M revenue) can't afford multiple platforms; Smitha needs clear reporting to justify the event to her Board | I need an auction summary report showing revenue, sell-through rate, and top items so that I can report event ROI to my Board without manually compiling data. |
| 5 | Daniela (Donor, One-Time) | Browse and bid on auction items from her phone | Find items, place bids, receive outbid notifications, and pay — all from a mobile browser without downloading an app | Self-service mobile bidding is table stakes — every competitor (GiveButter, QGiv, Zeffy) offers it; 77 surveyed orgs run auctions with no software at all, meaning their donors can't bid digitally | I need to browse the auction catalog, place bids, and get notified when outbid from my phone's browser so that I can participate without finding a volunteer or downloading an app. |
| 6 | Alex (Participant) | Check auction status and pay invoice at end of event | See what I've won, review my invoice, and pay from my phone without waiting in a checkout line | Long checkout lines cause donors to leave without paying; mobile self-checkout directly improves collection rates | I need to view my winning items and pay my invoice from my phone so that I can check out on my own time without standing in line. |
| 7 | Stella (System Administrator) | Configure auction settings, permissions, and data transfer | Control which staff can manage items, process payments, and view reports; configure how auction data flows to the CRM | Auction events involve volunteers and temporary staff who need scoped access; data transfer configuration must be set up correctly to avoid sync failures | I need to assign auction-specific permissions to staff and configure CRM data binding settings so that the right people have the right access and our donor records stay accurate. |
| 8 | Stella (System Administrator) | Connect the auction platform to the org's CRM | Auction contacts and transactions transfer to CRM constituent records — with a streamlined path for Neon CRM and a general mechanism for other CRMs | 70% rated CRM integration as #1 priority; Neon One customers get a first-class experience while the platform remains viable for non-Neon nonprofits | I need to configure data transfer from the auction platform to my CRM so that donor records are updated without manual export/import — and if I'm on Neon CRM, that process should be easier than the general path. |

## Acceptance Criteria

> Scope these to the MVP. If a requirement isn't needed for the core problem to be solved, move it to Out of Scope / Future Scope.

### Design
* Are there specific product-led growth needs? Yes — the bidder-facing auction catalog must be accessible via a public URL (no login required to browse; registration required to bid). The standalone product must have its own admin interface for auction management, discoverable post-SSO login. For Neon ecosystem customers, the product should be accessible from within the Neon One product suite navigation.
* Are there specific use cases that must be handled in a specific way? Yes — Use Case #5 (mobile bidding) must work entirely in a mobile browser without app download. Use Case #2 (checkout) must support both admin-driven checkout and bidder self-checkout. Use Case #8 (CRM connection) must provide a differentiated, streamlined experience for Neon CRM customers vs. a general-purpose data transfer mechanism for other CRMs.
* Are there specific mobile responsive requirements? Yes — the bidder-facing experience (catalog browsing, bidding, invoice payment) must be fully responsive and optimized for mobile. The admin experience (item management, checkout, reporting) must work on tablet and desktop.

### Technical, Compliance, and Performance
* Are there specific payment solution needs? Yes — checkout must support credit/debit card payments. Payment processing architecture should be designed as a composable service. Donor-covered fees option should be available at checkout. [NEEDS PM INPUT: Is Neon Pay the required processor, or does the standalone model require payment processor flexibility?]
* Are there any compliance requirements? Yes — Fair Market Value (FMV) must be tracked per item and tax-deductible amounts (bid minus FMV) must be calculated and displayed on receipts per IRS requirements (rated Critical by 19 UserVoice supporters). ADA/WCAG compliance for the bidder-facing experience. GDPR-compliant data handling for bidder PII.
* Are there any performance requirements? Yes — bid placement must confirm in under 2 seconds. Outbid notifications must deliver within 30 seconds. The catalog must load in under 3 seconds on a 4G mobile connection with up to 200 items.
* Are there any specific partnership/integration requirements? Yes — the platform must provide data interoperability mechanisms that allow auction data (contacts, transactions, item details) to transfer to external CRM systems. A first-class, streamlined integration for Neon CRM products should provide a differentiated experience (e.g., pre-built mapping, one-click setup). A general-purpose mechanism (e.g., API, webhooks, structured export) must exist for non-Neon CRMs. Architecture team defines the specific mechanism; this sub-goal specifies the requirement that data must be transferable. Additionally, the AI service is a separate microservice that the auction platform can consume (e.g., item description generation) — the interface must be designed for composability.
* Is this behind a feature flag? Yes (Level 2/3 by default).
* Is this part of BETA? Yes — initial release as Beta to gather feedback from early adopters before GA.

### Architecture
* **Standalone application** — not embedded within Neon Fundraise or any existing Neon product. Own admin interface, own data store, own URL.
* **Microservices architecture** — auction core, payment processing, notifications, AI services, and data sync are separate, composable services. Each service can evolve independently.
* **Neon One SSO** — authentication through existing Neon One identity infrastructure. Users log in with their Neon One credentials.
* **Data interoperability** — the platform must expose mechanisms for data to flow to external systems. The specific mechanism (API, webhooks, event bus, etc.) is an architecture team decision, but the sub-goal requires: (a) a first-class Neon CRM data binding that is easier/faster to configure than the general path, and (b) a general-purpose mechanism that enables any CRM to receive auction data.
* **AI service consumption** — the platform must be designed to consume external AI services (e.g., item description generation, image processing) via a defined service interface, not tightly coupled to a specific AI provider.

## AI Evaluation
* [Link to AI Evaluation] [NEEDS PM INPUT]

## Out of Scope / Future Scope

* **Live paddle auctions** — operator-driven bid entry for in-room live auctions (MVP covers silent auction only)
* **Native mobile app** — iOS/Android app for bidders (MVP uses mobile web)
* **Proxy/auto-bidding (max bid)** — automated bidding up to a bidder-set maximum
* **Raffle/drawing management** — lottery-style ticket sales and winner selection (32 UserVoice supporters — strong v2 candidate)
* **Fund-a-Need / Paddle Raise** — donation appeals during live events
* **Live streaming / hybrid auctions** — remote attendees watching and bidding on a live stream
* **QR code bidding** — scan-to-bid from printed display sheets
* **iPad kiosk mode** — dedicated kiosk interface for on-site self-service bidding
* **Multi-org federation** — parent/child org structure for chapters (e.g., CFF model from Handbid demo)
* **Scheduled auction open/close** — automatic status transitions at preset times
* **Extended bidding** — anti-sniping timer extensions on last-second bids
* **Item-level staggered close** — categories or items closing at different times
* **Split payments across bidders** — dividing a single item's cost across multiple winners
* **Recurring donations from auction flow** — converting auction donors to sustaining givers
* **Peer-to-peer fundraising integration** — connecting auctions to P2P campaigns (ranked least important in survey)
* **AI-powered item descriptions** — AI service exists separately; consuming it for item descriptions is a v2 feature that demonstrates composability
* **Wealth screening integration** — surfacing donor capacity data alongside bidder profiles
* **Sponsorship tiers on auction pages** — displaying sponsor logos by giving level
* **Guest list / seating management** — table assignments and guest check-in
* **SMS/text message bidding** — bid via text message short codes
* **White-label / custom domain** — fully branded auction experience under org's domain
* **Offline functionality** — bidding without internet connectivity
* **Buy-It-Now** — fixed-price instant purchase option on auction items
* **Ticketing integration** — selling event tickets through the auction platform (existing Neon Fundraise capability)
* **Non-Neon CRM pre-built connectors** — specific integrations for Salesforce, Bloomerang, etc. (general-purpose mechanism in MVP; specific connectors post-MVP)
* **Embeddable auction widget** — embedding auction catalog on external websites

## Analytics and Tracking Requirements

| Data Points to Track | Purpose / Intent | Tracking Mechanism |
|---|---|---|
| New auction accounts created (total, by week) | Measure product adoption and growth trajectory | SQL + Dashboard |
| Auction creation funnel: start setup > add first item > add 5+ items > publish auction | Identify where admins drop off during auction setup | Pendo funnel |
| Number of auction items per event (avg, median, max) | Understand catalog complexity and whether limits are hit | SQL Query |
| Bidder registration conversion: view catalog > register > place first bid | Measure bidder activation and friction points | Pendo funnel |
| Bids per auction (total), bids per item (avg), bids per bidder (avg) | Measure bidding engagement depth | SQL Query |
| Outbid notification > return bid rate | Measure notification effectiveness as re-engagement driver | Pendo + SQL |
| Checkout completion rate: invoice generated > payment initiated > payment completed | Measure collection funnel and identify checkout friction | Pendo funnel + Payment Service |
| Revenue per auction (avg, median) | Benchmark auction performance and product value | SQL Query + Scheduled Report |
| CRM data transfer configured (yes/no), by CRM type | Measure integration adoption and Neon CRM vs. other CRM split | SQL + Dashboard |
| CRM data transfer success rate: records sent, records matched, records failed | Ensure data interoperability is working reliably | SQL Query + Dashboard |
| Support ticket volume for auction-related issues | Monitor usability and identify common pain points | Zendesk |
| Time from account creation to first published auction | Measure time-to-value for the admin experience | SQL Query |
| % of auction customers who are also Neon CRM customers | Measure ecosystem cross-sell and standalone adoption mix | SQL Query |
| % of auction customers who previously used a third-party auction tool | Measure competitive displacement | SQL Query + Survey |

## Success Metrics

| Element | Definition |
|---|---|
| **Primary Outcome Metric** | **New Active Customers**: Number of nonprofits that create and publish at least one auction within the first 6 months of GA. Measures whether the standalone product achieves market traction as a net-new Neon One offering. |
| **Proxy Metrics** | 1. **Auction Publish Rate**: % of accounts that create an auction and successfully publish it (leading indicator of setup usability and time-to-value). 2. **Checkout Completion Rate**: % of winning-bid invoices that are paid within 7 days of auction close (leading indicator of operational value — does the tool work on event night?). 3. **CRM Data Transfer Adoption**: % of auction customers who configure CRM data transfer (leading indicator of integration value — the #1 differentiator). |
| **Counter-Metric** | **Support Ticket Rate**: Auction-related support tickets per auction created. Prevents gaming adoption by ensuring the product is usable without heavy support burden. |
| **Baseline / Target** | Baseline: 0 (new standalone product). Target: 200 nonprofits publish at least one auction within 6 months of GA. Auction Publish Rate target: 70% (accounts that start setup should finish). Checkout Completion Rate target: 85%. CRM Data Transfer Adoption target: 60% (with 80%+ among Neon CRM customers). |
| **Data Source** | Pendo (feature usage, funnels), SQL (auction data, CRM sync), Payment Service (payment completion), Zendesk (support tickets) |
| **Target Assumptions** | 66% of surveyed Neon customers (234 respondents) run auctions. 50% of those use no dedicated software — a large greenfield audience. 64% of current auction software users said they'd likely switch to a Neon-native tool. The standalone model expands the addressable market beyond Neon CRM customers. At $795-$2,295/yr (ClickBid pricing), even modest adoption generates meaningful revenue. The $427K combined MRR across UserVoice auction suggestions from existing Neon customers alone indicates strong demand, before counting non-Neon nonprofits. |
| **Why These Proxies?** | New Active Customers measures market entry success for a standalone product. Auction Publish Rate measures whether the setup experience is good enough to complete — critical for a product that must stand on its own. Checkout Completion measures event-night success. CRM Data Transfer Adoption measures whether the core differentiator (data interoperability) resonates, and the Neon CRM vs. general split reveals ecosystem value. |
| **Review Date** | 90 days post-GA launch, then monthly |

## Assumptions
* We believe a standalone auction product — not embedded in Neon Fundraise — can attract nonprofits regardless of their CRM because the core value (modern auction tool + data interoperability) is CRM-agnostic. We will know we are right if at least 20% of Beta users are non-Neon CRM customers.
* We believe a first-class Neon CRM data binding (easier setup than the general path) will drive Neon ecosystem adoption without limiting the product's standalone viability. We will know we are right if CRM Data Transfer Adoption among Neon CRM customers exceeds 80% while non-Neon customer acquisition still grows month-over-month.
* We believe silent auction is the right MVP scope (vs. live paddle auction) because silent auctions are the most common format at nonprofit galas and can run with self-service bidding. We will know we are right if fewer than 20% of Beta feedback requests specifically require live paddle auction support to adopt.
* We believe self-service mobile web bidding (no app download) is sufficient for MVP. We will know we are right if bidder registration-to-first-bid conversion exceeds 50% on mobile browsers.
* We believe a microservices architecture with composable services (payment, notifications, AI, data sync) is the right foundation even though it adds upfront complexity, because it enables independent service evolution and third-party system binding. We will know we are right if the architecture team can deliver MVP within the target timeline without the microservices boundaries creating blocking dependencies.
* We believe Neon One SSO is sufficient for admin authentication without limiting the product's ability to serve non-Neon customers. We will know we are right if non-Neon customers can create an SSO account and publish an auction without friction (measured by signup-to-publish conversion rate).

## Questions
1. **Architecture**: What is the preferred microservices communication pattern — REST APIs, event bus (e.g., Kafka/SQS), or a combination? This determines how the auction service, payment service, notification service, and data sync service interact.
2. **Architecture**: For CRM data transfer, what is the recommended approach for the first-class Neon CRM binding vs. the general-purpose mechanism? Options include: direct database writes, internal API, shared event bus for Neon; and REST API / webhooks / structured CSV export for general.
3. **Architecture**: How does the AI service interface work? Does the auction platform call an AI gateway, or does each AI capability (descriptions, image processing) have its own endpoint?
4. **Engineering**: What are the Neon One SSO constraints for non-Neon customers? Can someone who doesn't use Neon CRM create a Neon One SSO account just for the auction product?
5. **Engineering**: What is the expected load profile for a 200-item auction with 300 concurrent bidders? Do we need WebSocket infrastructure for real-time bid updates, or is polling sufficient for MVP?
6. **Design**: How should the standalone product relate visually to the Neon ecosystem? Same design system, or its own identity that signals "works with Neon but also works independently"?
7. **Design**: How should outbid notifications be delivered in the MVP — email only, or email + in-app? SMS adds cost and complexity but is the industry standard.
8. **Product Marketing**: Should this be branded as "Neon Auctions" (standalone product name) or something that signals both independence and ecosystem membership?
9. **Data/Analytics**: Do we have baseline data on how many current Neon customers also use ClickBid, OneCause, or other auction tools? Can we identify them for Beta recruitment?
10. **Legal/Compliance**: Are there state-specific regulations for online auction fundraising that we need to account for in MVP?
11. **Payment**: Is Neon Pay the required payment processor for the standalone product, or does the microservices model require payment processor flexibility (Stripe, etc.) to serve non-Neon customers?

## Resources
* **Research:** Auctions + CRM Survey (234 responses, C:/Users/daniel.woodcock/Downloads/Auctions + CRM Survey (Responses).xlsx), Auction Requirements and Comparisons (C:/Users/daniel.woodcock/Downloads/Auction Requirements and Comparisons.xlsx), Handbid/CFF demo transcript (C:/Users/daniel.woodcock/Documents/transcript for auctions.txt), Competitive analysis (C:/Users/daniel.woodcock/Projects/nonprofit-auction/COMPETITIVE-ANALYSIS.md)
* **UserVoice:** Suggestion #45664921 (38 supporters, $191K MRR), #46947142 Raffle Tickets (32 supporters, $159K MRR), #46806847 FMV Fields (19 supporters, closed), #45537637 Import Auction Sales (12 supporters, $51K MRR), #49424909 OneCause Integration (4 supporters, $24K MRR)
* **Prototype:** AuctionKit (C:/Users/daniel.woodcock/Projects/nonprofit-auction/) — functional Vue 3 prototype demonstrating item management, bidding, checkout, and reporting workflows. Informs UX patterns and feature scope but is not the production architecture.
* **Partner Contact Information:** [NEEDS PM INPUT]
* **Flow Diagrams:** [NEEDS PM INPUT]

## Organizational Readiness Impact
Connect with VP of Customer Success (Meaghan Misener) to discuss the organizational impacts of this sub-goal. Key considerations:
* **New standalone product** — CS, Support, and Sales need training on a product that exists outside the current Neon Fundraise/CRM interface. This is not a feature toggle; it's a new application.
* Customer Success needs training on auction setup, troubleshooting bidding issues, and checkout workflows
* Support team needs knowledge base articles for auction-specific scenarios (FMV questions, outbid notification issues, checkout problems, CRM data transfer troubleshooting)
* Professional Services may need to offer auction setup assistance and CRM data binding configuration for the initial Beta cohort
* Sales team needs positioning guidance: how to sell a standalone auction product to existing Neon customers vs. net-new customers who don't use Neon CRM
* Potential impact on event-night support SLA — auctions create time-sensitive, high-stakes support needs during live events

## GTM Launch Level
Align with Product Marketing on the level of GTM launch.

| Dimension | Rating |
|---|---|
| Market | [NEEDS PM INPUT] |
| Revenue | [NEEDS PM INPUT] |
| User Reach | [NEEDS PM INPUT] |
| Org Readiness | [NEEDS PM INPUT] |
| **Overall** | [NEEDS PM INPUT] |

## GTM Positioning

* **Persona(s):** Ezra (Events Coordinator), Donna (Development Director), Smitha (Executive Director, Small Org)
* **Problem(s):** Nonprofits running fundraising auctions either use expensive, siloed tools that trap data away from their CRM, or run auctions on paper and spreadsheets — losing donor insights and revenue. No modern auction tool is designed to flow data into existing nonprofit systems.
* **Solution(s):** A standalone auction platform built for nonprofits, with data interoperability that connects to any CRM — and a first-class experience for Neon One customers.
* **Product Description:** Neon Auctions is a standalone auction fundraising platform that lets nonprofits run silent auctions — from item catalog to mobile bidding to checkout — with built-in data transfer to their CRM. Purpose-built for nonprofit galas and events, it works with any CRM and provides a streamlined experience for Neon ecosystem customers.
* **Proof Point(s):** 70% of surveyed nonprofits rated CRM integration as the most important factor in choosing an auction tool. 64% of current auction software users said they'd likely switch to a Neon-offered solution. 50% of auction-holding nonprofits use no dedicated software — a large unserved market. Combined UserVoice demand represents $427K in supporter MRR across 5 related suggestions.
* **Problem-Oriented Feature(s):** Purpose-built auction catalog (eliminates adapting generic event tools), self-service mobile bidding (eliminates volunteer bid-running and paper bid sheets), integrated checkout (eliminates manual tallying and checkout lines), CRM data transfer (eliminates manual export/import/reconciliation)
* **GTM Approach:** [NEEDS PM INPUT]
* **Benefit(s):** Modern auction tool purpose-built for nonprofits. Auction data flows to your CRM automatically. Faster checkout with digital payments. Bidders participate from their phones. No app download required. Works with any CRM — best with Neon. Lower total cost than enterprise auction platforms.
* **Benefits in a Nutshell:** The auction platform that sends your donor data where it belongs — your CRM.
* **Use Cases:**
  * **Scenario:** Annual gala with 150 silent auction items (Neon CRM customer)
    * **Challenge:** Events Coordinator exports 400 attendees from Neon CRM into ClickBid, manages the auction in ClickBid, then spends 3+ hours post-event importing results back into Neon CRM — with 10-15% of records failing to match.
    * **Solution:** Run the auction in Neon Auctions. After the event, configure the Neon CRM data binding (streamlined one-click setup) and all transactions transfer to constituent records.
    * **Outcome:** Zero manual data transfer. Complete auction transaction history on constituent records. 3+ hours of reconciliation time eliminated per event.
  * **Scenario:** Small org ($300K revenue) hosting their first auction fundraiser (no CRM or non-Neon CRM)
    * **Challenge:** Executive Director can't justify $800-$2,300/year for ClickBid. Runs the auction on paper bid sheets, losing money to checkout chaos and missed bids. Post-event, manually enters winning bids into their CRM one by one.
    * **Solution:** Use Neon Auctions as a standalone tool. Set up items, share the auction link, attendees bid from their phones. Export auction data via the general-purpose mechanism to import into their CRM.
    * **Outcome:** Professional mobile auction experience at accessible pricing. Higher revenue from increased bid participation. Structured data export ready for CRM import — and if they ever move to Neon CRM, the integration gets even easier.
  * **Scenario:** Mid-size org evaluating a CRM switch alongside auction tool consolidation
    * **Challenge:** Uses OneCause for auctions and a non-Neon CRM. Considering Neon CRM but worried about switching costs and disruption.
    * **Solution:** Adopt Neon Auctions as a standalone tool first. When ready to switch CRM, the first-class Neon CRM data binding activates seamlessly — no re-implementation.
    * **Outcome:** Neon Auctions becomes a low-risk entry point into the Neon ecosystem. Auction data that previously required manual transfer now flows automatically, demonstrating Neon platform value before a full CRM migration.
