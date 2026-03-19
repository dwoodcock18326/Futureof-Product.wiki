# Auction Fundraising MVP

## Problem Description
Nonprofits running fundraising auctions at galas and events must use disconnected third-party tools (ClickBid, OneCause, Auctria), then manually export attendee data, re-import auction results into Neon CRM, and reconcile mismatched donor records — losing transaction history, fragmenting constituent profiles, and consuming hours of staff time per event. (48 words)

## Overall Context

**Strategic Priority:** Expand Neon One's event fundraising platform to capture auction revenue currently leaking to third-party point solutions, driving platform consolidation and customer retention. (20 words) [See /company-priorities skill for current strategic priorities]

**Job-to-be-Done:** Nonprofit event staff to address the problem of fragmented auction workflows that disconnect fundraising data from their CRM. (17 words)

Neon One's first native auction capability, delivered as an MVP within Neon Fundraise, eliminates the third-party tool dependency that fragments donor data and creates manual reconciliation work for event teams. (29 words)

## Opportunity by Stakeholder

| Stakeholder | Opportunity |
|---|---|
| **Neon One** | Capture net-new revenue from 66% of customers who run auctions but use competing tools, reducing churn risk from platform fragmentation. (19 words) |
| **Nonprofit Leadership** | Consolidate fundraising technology into one platform, reducing software costs (48% spend <$500/yr) and eliminating data reconciliation overhead. (15 words) |
| **Nonprofit Staff** | Run an auction and manage the event in one place — no more exporting attendees, importing results, or reconciling mismatched records. (20 words) |

## User Scenarios

| # | User Role | Use Case | Desired Outcome | Why it Matters | Core Need |
|---|---|---|---|---|---|
| 1 | Ezra (Events Coordinator) | Create and configure a silent auction alongside a Neon Fundraise event | Auction items, bidding rules, and event details are set up in one place without switching tools | Ezra currently juggles 2-3 systems per event, spending hours on data export/import instead of event planning; 70% of surveyed customers rated CRM integration as "Most Important" | I need to create an auction catalog with items, starting bids, increments, FMV, categories, and images within my existing Neon Fundraise event so that I don't have to set up and sync a separate third-party tool. |
| 2 | Ezra (Events Coordinator) | Manage night-of checkout and payment collection | All winning bids are settled through Neon Pay with payment status tracked per bidder | Checkout chaos — long lines, missed bids, wrong totals — is the #1 operational pain point at live auction events; current tools don't integrate with Neon Pay | I need to view each bidder's winning items, process payment through Neon Pay, and mark items as paid/collected so that checkout is fast and accurate without manual tallying. |
| 3 | Donna (Development Director) | Review post-event auction data in Neon CRM | Auction purchases, donor amounts, and FMV-adjusted tax-deductible values appear on constituent records automatically | When auction data lives in a third-party tool, Development loses visibility into donor generosity signals; 19 UserVoice supporters rated FMV tracking as Critical | I need auction transaction data — including item purchased, amount paid, and tax-deductible amount — to sync automatically to the constituent's Neon CRM record so that I have a complete giving history for stewardship. |
| 4 | Smitha (Executive Director, Small Org) | Evaluate auction fundraising performance | A single dashboard shows total raised, items sold, average bid, and goal progress without logging into a separate tool | Small orgs (71% under $1M revenue) can't afford or justify multiple platforms; Smitha needs one place to report to her Board | I need an auction summary report showing revenue, sell-through rate, and top items so that I can report event ROI to my Board without manually compiling data from multiple systems. |
| 5 | Daniela (Donor, One-Time) | Browse and bid on auction items from her phone | Find items, place bids, receive outbid notifications, and pay — all from a mobile browser without downloading an app | Self-service mobile bidding is table stakes — every competitor (GiveButter, QGiv, Zeffy) offers it; the operator-only model limits fundraising ceiling | I need to browse the auction catalog, place bids, and get notified when outbid from my phone's browser so that I can participate without finding a volunteer or downloading an app. |
| 6 | Alex (Participant) | Check auction status and pay invoice at end of event | See what I've won, review my invoice, and pay from my phone without waiting in a checkout line | Long checkout lines cause donors to leave without paying; mobile self-checkout directly improves collection rates | I need to view my winning items and pay my invoice from my phone so that I can check out on my own time without standing in line. |
| 7 | Stella (System Administrator) | Configure auction settings and permissions | Control which staff can manage items, process payments, and view reports | Auction events involve volunteers and temporary staff who need scoped access; uncontrolled access risks data integrity | I need to assign auction-specific permissions to staff and volunteers so that check-in agents can't modify items and item managers can't process payments. |

## Acceptance Criteria

> Scope these to the MVP. If a requirement isn't needed for the core problem to be solved, move it to Out of Scope / Future Scope.

### Design
* Are there specific product-led growth needs? Yes — the bidder-facing auction catalog and bidding experience must be accessible via a public URL (no login required to browse; login/registration required to bid) to support sharing and discovery. Auction creation should be discoverable from the existing Neon Fundraise event setup flow.
* Are there specific use cases that must be handled in a specific way? Yes — Use Case #5 (mobile bidding) must work entirely in a mobile browser without app download. Use Case #2 (checkout) must support both admin-driven checkout and bidder self-checkout.
* Are there specific mobile responsive requirements? Yes — the bidder-facing experience (catalog browsing, bidding, invoice payment) must be fully responsive and optimized for mobile. The admin experience (item management, checkout, reporting) must work on tablet and desktop.

### Technical, Compliance, and Performance
* Are there specific payment solution needs? Yes — checkout must process through Neon Pay. Must support credit/debit card payments. Donor-covered fees (GiftAssist equivalent) should be available at checkout.
* Are there any compliance requirements? Yes — Fair Market Value (FMV) must be tracked per item and tax-deductible amounts (bid minus FMV) must be calculated and displayed on receipts per IRS requirements. ADA/WCAG compliance for the bidder-facing experience. GDPR-compliant data handling for bidder PII.
* Are there any performance requirements? Yes — bid placement must confirm in under 2 seconds. Outbid notifications must deliver within 30 seconds. The catalog must load in under 3 seconds on a 4G mobile connection with up to 200 items.
* Are there any specific partnership/integration requirements? Yes — bidirectional sync with Neon CRM is the core differentiator. Auction contacts must sync to CRM constituent records (match or create). Auction transactions must sync as donations/payments with appeal/fund/campaign attribution.
* Is this behind a feature flag? Yes (Level 2/3 by default).
* Is this part of BETA? Yes — initial release as Beta to gather feedback from early adopters before GA.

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
* **AI-powered item descriptions** — using Claude/GPT to generate or enhance item descriptions
* **Wealth screening integration** — surfacing donor capacity data alongside bidder profiles
* **Sponsorship tiers on auction pages** — displaying sponsor logos by giving level
* **Guest list / seating management** — table assignments and guest check-in (existing Neon Fundraise capability)
* **SMS/text message bidding** — bid via text message short codes
* **White-label / custom domain** — fully branded auction experience under org's domain
* **Offline functionality** — bidding without internet connectivity
* **Buy-It-Now** — fixed-price instant purchase option on auction items

## Analytics and Tracking Requirements

| Data Points to Track | Purpose / Intent | Tracking Mechanism |
|---|---|---|
| Number of events with auction component enabled | Measure adoption / penetration of auction feature among event creators | Pendo feature flag + SQL |
| Auction creation funnel: start setup > add first item > add 5+ items > publish auction | Identify where admins drop off during auction setup | Pendo funnel |
| Number of auction items per event (avg, median, max) | Understand catalog complexity and whether limits are hit | SQL Query |
| Bidder registration conversion: view catalog > register > place first bid | Measure bidder activation and friction points | Pendo funnel |
| Bids per auction (total), bids per item (avg), bids per bidder (avg) | Measure bidding engagement depth | SQL Query |
| Outbid notification > return bid rate | Measure notification effectiveness as re-engagement driver | Pendo + SQL |
| Checkout completion rate: invoice generated > payment initiated > payment completed | Measure collection funnel and identify checkout friction | Pendo funnel + Neon Pay |
| Revenue per auction (avg, median) | Benchmark auction performance and product value | SQL Query + Scheduled Report |
| CRM sync success rate: contacts synced, transactions synced, sync errors | Ensure the core differentiator is working reliably | SQL Query + Dashboard |
| Support ticket volume for auction-related issues | Monitor usability and identify common pain points | Zendesk |
| Time from auction publish to first bid | Measure time-to-value for the bidder experience | SQL Query |
| % of auction customers who previously used a third-party auction tool | Measure competitive displacement and consolidation | SQL Query + Survey |

## Success Metrics

| Element | Definition |
|---|---|
| **Primary Outcome Metric** | **Feature Retention**: % of customers who create an auction in Month 1 who create another auction within 12 months. Target measures whether the feature delivers enough value to replace third-party tools permanently. |
| **Proxy Metrics** | 1. **Auction Activation Rate**: % of Neon Fundraise events that enable the auction component (leading indicator of adoption). 2. **Checkout Completion Rate**: % of winning-bid invoices that are paid within 7 days of auction close (leading indicator of operational value). 3. **CRM Sync Success Rate**: % of auction transactions that successfully sync to Neon CRM constituent records (leading indicator of integration value — the #1 customer ask). |
| **Counter-Metric** | **Support Ticket Rate**: Auction-related support tickets per auction created. Prevents gaming adoption by ensuring the feature is usable without heavy support burden. |
| **Baseline / Target** | Baseline: 0% (new feature, no current native capability). Target: 15% of customers who create 2+ events/year enable auction component within 6 months of GA. Checkout completion rate target: 85% (industry benchmark from survey data where current tools avg 7.5/10 satisfaction). CRM sync success rate target: 98%. |
| **Data Source** | Pendo (feature usage, funnels), SQL (auction data, CRM sync), Neon Pay (payment completion), Zendesk (support tickets) |
| **Target Assumptions** | 66% of surveyed customers run auctions. 64% of current auction software users said they'd likely switch to a Neon-native tool. 70% rated CRM integration as "Most Important." Combined, even conservative conversion suggests 15% adoption among multi-event customers is achievable within 6 months. The $427K combined MRR across UserVoice auction suggestions indicates strong latent demand. |
| **Why These Proxies?** | Auction Activation Rate measures top-of-funnel adoption — are customers discovering and trying the feature? Checkout Completion measures operational success — does the tool work on event night? CRM Sync Success measures the core differentiator — is the integration customers asked for actually reliable? Together, these three proxies cover adoption, operational value, and strategic value. |
| **Review Date** | 90 days post-GA launch, then monthly |

## Assumptions
* We believe nonprofits will adopt a native Neon auction tool even if it has fewer features than mature competitors (ClickBid, Handbid) because CRM integration and platform consolidation are more valuable than feature depth. We will know we are right if 15% of multi-event customers enable the auction component within 6 months despite the MVP feature set.
* We believe silent auction is the right MVP scope (vs. live paddle auction) because silent auctions are the most common format at nonprofit galas and can run with self-service bidding. We will know we are right if fewer than 20% of Beta feedback requests specifically require live paddle auction support to adopt.
* We believe self-service mobile web bidding (no app download) is sufficient for MVP. We will know we are right if bidder registration-to-first-bid conversion exceeds 50% on mobile browsers.
* We believe the existing Neon Pay infrastructure can handle auction checkout without significant modification. We will know we are right if payment processing errors remain below 2% during Beta.
* We believe auction data sync to Neon CRM is technically feasible with the current integration architecture (contact matching + transaction push). We will know we are right if CRM sync success rate exceeds 95% during Beta with fewer than 5% requiring manual reconciliation.

## Questions
1. **Engineering**: What is the current Neon CRM integration architecture for transaction sync? Can we extend the existing event registration sync to include auction transactions, or does this require a new sync pathway?
2. **Engineering**: What are the Neon Pay constraints for auction-style checkout (multiple items per invoice, partial payments, FMV-adjusted receipts)?
3. **Design**: Should the auction catalog be a new section within the existing Neon Fundraise event page, or a separate linked page? What's the information architecture recommendation?
4. **Design**: How should outbid notifications be delivered in the MVP — email only, or email + in-app? SMS adds cost and complexity but is the industry standard.
5. **Engineering**: What is the expected load profile for a 200-item auction with 300 concurrent bidders? Do we need WebSocket infrastructure for real-time bid updates, or is polling sufficient for MVP?
6. **Data/Analytics**: Do we have baseline data on how many current Neon Fundraise customers also use ClickBid, OneCause, or other auction tools? Can we identify them for Beta recruitment?
7. **Legal/Compliance**: Are there state-specific regulations for online auction fundraising that we need to account for in MVP? (Some states regulate online charity auctions differently than in-person.)
8. **Product Marketing**: Should the MVP be positioned as "Neon Auctions" (standalone brand) or "Auction Fundraising in Neon Fundraise" (feature within existing product)?

## Resources
* **Research:** Auctions + CRM Survey (234 responses, C:/Users/daniel.woodcock/Downloads/Auctions + CRM Survey (Responses).xlsx), Auction Requirements and Comparisons (C:/Users/daniel.woodcock/Downloads/Auction Requirements and Comparisons.xlsx), Handbid/CFF demo transcript (C:/Users/daniel.woodcock/Documents/transcript for auctions.txt), Competitive analysis (C:/Users/daniel.woodcock/Projects/nonprofit-auction/COMPETITIVE-ANALYSIS.md)
* **UserVoice:** Suggestion #45664921 (38 supporters, $191K MRR), #46947142 Raffle Tickets (32 supporters, $159K MRR), #46806847 FMV Fields (19 supporters, closed), #45537637 Import Auction Sales (12 supporters, $51K MRR), #49424909 OneCause Integration (4 supporters, $24K MRR)
* **Prototype:** AuctionKit (C:/Users/daniel.woodcock/Projects/nonprofit-auction/) — functional Vue 3 prototype demonstrating item management, bidding, checkout, and reporting workflows
* **Partner Contact Information:** [NEEDS PM INPUT]
* **Flow Diagrams:** [NEEDS PM INPUT]

## Organizational Readiness Impact
Connect with VP of Customer Success (Meaghan Misener) to discuss the organizational impacts of this sub-goal. Key considerations:
* Customer Success needs training on auction setup, troubleshooting bidding issues, and checkout workflows
* Support team needs knowledge base articles for auction-specific scenarios (FMV questions, outbid notification issues, checkout problems)
* Professional Services may need to offer auction setup assistance for the initial Beta cohort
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
* **Problem(s):** Nonprofits lose donor data and waste staff hours exporting/importing between disconnected auction tools and their CRM. 66% of Neon customers run auctions but use third-party tools that don't integrate with their fundraising platform.
* **Solution(s):** Native auction fundraising built into Neon Fundraise with automatic CRM sync — items, bidding, checkout, and donor records in one platform.
* **Product Description:** Auction Fundraising in Neon Fundraise lets nonprofits run silent auctions directly within their events — from item catalog to mobile bidding to checkout — with every transaction automatically synced to Neon CRM constituent records.
* **Proof Point(s):** 70% of surveyed customers rated CRM integration as the most important factor in choosing an auction tool. 64% of current auction software users said they'd likely switch to a Neon-native solution. Combined UserVoice demand represents $427K in supporter MRR across 5 related suggestions.
* **Problem-Oriented Feature(s):** Integrated auction catalog (eliminates separate item setup), self-service mobile bidding (eliminates volunteer bid-running), Neon Pay checkout (eliminates payment reconciliation), automatic CRM sync (eliminates manual data import/export)
* **GTM Approach:** [NEEDS PM INPUT]
* **Benefit(s):** One platform for events and auctions. Complete donor giving history without manual data entry. Faster checkout with Neon Pay. Less staff time on data reconciliation. Lower total software cost by eliminating a third-party tool.
* **Benefits in a Nutshell:** Run your auction where your donor data already lives — no more exporting, importing, or reconciling between disconnected tools.
* **Use Cases:**
  * **Scenario:** Annual gala with 150 silent auction items
    * **Challenge:** Events Coordinator exports 400 attendees from Neon Fundraise into ClickBid, manages the auction in ClickBid, then spends 3+ hours post-event importing results back into Neon CRM — with 10-15% of records failing to match.
    * **Solution:** Create the auction directly in Neon Fundraise alongside the event. Attendees who registered for the event are automatically eligible to bid. After the event, all transactions sync to their CRM records.
    * **Outcome:** Zero manual data transfer. 100% of auction transactions linked to constituent records. 3+ hours of reconciliation time eliminated per event.
  * **Scenario:** Small org ($300K revenue) hosting their first auction fundraiser
    * **Challenge:** Executive Director can't justify $800-$2,300/year for a separate auction platform (ClickBid pricing) on top of their existing Neon subscription. Runs the auction on paper bid sheets instead, losing money to checkout chaos and missed bids.
    * **Solution:** Auction capability included in their existing Neon Fundraise subscription. Set up items, share the auction link, and attendees bid from their phones.
    * **Outcome:** Professional mobile auction experience without additional software cost. Higher revenue from increased bid participation. Complete donor records from day one.
