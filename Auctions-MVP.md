# Auction Fundraising MVP

## Problem Description
The nonprofit auction market forces organizations into a false choice: all-in-one fundraising platforms where auction features are shallow afterthoughts (confusing guest UX, missing core bidding mechanics, live-event glitches), or dedicated auction tools that are powerful but operate as disconnected islands — siloed from the nonprofit's CRM, payments, and donor records. No modern auction product is both purpose-built for auction depth and designed to plug seamlessly into an existing nonprofit tech stack. (50 words)

## Overall Context

**Strategic Priority:** Better Fundraising Outcomes — enable nonprofits to maximize auction revenue and capture every donor touchpoint, strengthening the fundraising programs that sustain their missions. (20 words) [See /company-priorities skill for current strategic priorities]

**Job-to-be-Done:** When nonprofit event staff run a fundraising auction, they need to maximize bids, close checkout efficiently, and ensure every donor interaction feeds back into their fundraising program — so the event builds lasting relationships, not just one-night revenue. (20 words)

Nonprofits running auction fundraisers face a market where no tool delivers both the auction-specific depth needed to maximize event-night revenue and the connectivity needed to turn auction donors into long-term supporters. The result: money left on the table, donor relationships that start and end in a single evening, and staff time consumed by manual workarounds. (50 words)

## Opportunity by Stakeholder

| Stakeholder | Opportunity |
|---|---|
| **Neon One** | Expand into auction fundraising — a segment where 66% of customers are active but using third-party tools — driving net-new product revenue and reducing ecosystem churn risk. (20 words) |
| **Nonprofit Leadership** | Raise more from auction events while ensuring donor data feeds back into their fundraising program — without adding another siloed system or replacing their existing tech stack. (20 words) |
| **Nonprofit Staff** | Spend event night focused on donors and bids instead of fighting checkout chaos, login issues, and post-event data reconciliation that current tools create. (20 words) |

## User Scenarios

> Scenarios are ordered by journey phase: Admin Setup (1-7, 22-23) > Event Night Admin (8-10) > Post-Event Admin (11-13) > Bidder Experience (14-20, 24) > System Admin (21).

| # | User Role | Use Case | Desired Outcome | Why it Matters | Core Need |
|---|---|---|---|---|---|
| 1 | Ezra (Events Coordinator) | Create an auction event — set event name, date/time, venue, description, and branding | A new auction event exists in the system with all basic event details configured, ready for items and registration setup | This is the first thing an admin does — before items, before registration, before anything. The event is the container. If the first screen overwhelms a first-time user, they abandon setup entirely. Half of auction-holding nonprofits use no software today — the entry point determines whether they continue | I need to create a new auction event with basic details (name, date, venue, description, logo) in a clear, guided flow so that I have a foundation to build my auction on without getting lost in settings. |
| 2 | Ezra (Events Coordinator) | Configure event registration — define what information to collect, capacity, and when registration opens/closes | A registration page is live with the right fields, capacity limits, and schedule — ready to share with attendees | Registration is the front door for bidders. If it collects too much info, people abandon. If it doesn't collect enough (e.g., no payment method upfront), checkout is slower later. The admin needs control over this balance to match their event's needs | I need to configure what my registration form collects (name, email, phone, payment method), set capacity if needed, and schedule when registration opens and closes so that attendees have a smooth entry point and I capture the data I need. |
| 3 | Ezra (Events Coordinator) | Add and manage auction items — create item listings with photos, descriptions, FMV, starting bids, increments, categories, and buy-it-now pricing | A complete auction catalog with all items organized by category, each with correct bidding rules and compliance data (FMV) | Item setup is where admins spend the most time, and it's the step most likely to make them give up. A typical gala has 50-200 items — each needing a name, description, photo, FMV, starting bid, and increment. Without fast bulk workflows, this step alone can take hours. Setup complexity is the #1 reason nonprofits abandon auction software | I need to add auction items with all required details (name, description, photos, FMV, starting bid, bid increment, category, buy-it-now price) and organize them into categories so that my catalog is complete and compliant. |
| 4 | Ezra (Events Coordinator) | Configure auction timing — scheduled open/close and popcorn bidding | Auctions open and close automatically at preset times; last-second bids trigger time extensions to prevent sniping | Without scheduled timing, staff must manually open and close auctions during a hectic event night — a task that gets missed or delayed. Without anti-sniping extensions, bidders lose to last-second bids they never had a chance to counter, which feels unfair and discourages future participation. These are table-stakes bidding mechanics | I need to schedule when my auction opens and closes and have automatic bid extensions on last-second bids so that timing is fair and I don't have to manually manage auction state during a live event. |
| 5 | Ezra (Events Coordinator) | Preview the auction as bidders will see it, then publish | Ezra can see the public catalog, test registration, verify item details and images, and confirm everything looks right before any real bidder sees it | Mistakes in a live auction — wrong FMV, missing images, broken registration — are visible to donors on event night. The admin needs to catch errors before real bidders see them. Without preview, the first person to find a problem is an attendee | I need to preview my auction exactly as bidders will experience it — catalog, registration, item detail pages — and fix any issues before publishing so that the first impression is correct. |
| 6 | Ezra (Events Coordinator) | Generate and print item display cards with QR codes | Printable display cards (one per item or a batch PDF) with item name, description, starting bid, and a QR code linking to the item's bid page — ready to place on tables | At a physical event, guests walk past display tables. QR codes bridge the physical and digital experience — letting guests bid on what's in front of them without searching the catalog. But QR codes need to be generated, printed, and placed on tables before the event, which is a real prep workflow the admin needs to complete | I need to generate and print display cards with QR codes for each auction item so that I can place them on tables and guests can scan to bid directly. |
| 7 | Ezra (Events Coordinator) | Import bidders from an external list or CRM | Upload a CSV of pre-registered bidders or import from a connected CRM so they're ready to bid on event night without re-registering | Many orgs pre-sell tickets or maintain existing attendee lists before the auction tool is set up. Forcing these people to re-register creates friction and duplicate data. The admin needs to bring existing bidder data in so attendees are ready on event night without starting from scratch | I need to import bidders from a CSV or connected system so that pre-registered attendees can bid immediately without re-entering their information. |
| 8 | Ezra (Events Coordinator) | Monitor the auction in real-time during the event | A live dashboard showing active bidder count, running revenue total, bids per item, items about to close, items with no bids, and auction status — updated in real-time | On event night, Ezra needs to know what's happening: which items are getting attention, which have no bids, whether the auction is on track to hit its revenue goal, and if anything is going wrong. Without real-time visibility, Ezra is flying blind during the most high-stakes hours of the fundraising year | I need a real-time dashboard showing live auction activity — active bidders, revenue, bid activity, items closing soon — so that I can manage the event confidently and intervene if something needs attention. |
| 9 | Ezra (Events Coordinator) | Manage a live paddle auction during the event | An operator enters bids in real-time as the auctioneer calls them; bidders see live updates on screen | Most galas run both silent and live auctions. Live paddle auctions are the emotional centerpiece — the auctioneer, the energy, the big-ticket items. If live bids aren't captured in the same system as silent bids, checkout becomes two separate processes and revenue tracking is fragmented | I need to enter live paddle bids as they happen from an operator console so that live auction items are tracked in the same system as silent items and checkout is unified. |
| 10 | Ezra (Events Coordinator) | Run checkout at end of event without chaos | All winning bids settled with payment status tracked per bidder; no manual tallying, no long lines, no lost bids | Checkout is the highest-stakes moment of the event. Long lines cause donors to leave without paying — directly reducing revenue. Manual tallying leads to errors and disputes. If checkout breaks or lags under load, the org loses money and donor goodwill in a single evening. Event-night reliability is the most common reason nonprofits switch auction tools | I need to view each bidder's winning items, process payment, and mark items as collected so that checkout is fast, accurate, and reliable — even under load. |
| 11 | Donna (Development Director) | View post-event auction report with key performance metrics | A summary report showing total revenue raised, items sold vs. unsold, average bids per item, top bidders, checkout completion rate, and comparison to fundraising goals | After the event, leadership and the Board want results — how much did we raise, what worked, what didn't. Without a built-in report, staff spend hours exporting raw data into spreadsheets. The post-event report is also how the org evaluates whether to run the auction again next year and what to change | I need a post-event report showing total revenue, item performance, bidder engagement, and checkout completion so that I can report to the Board and improve future auctions — without building a spreadsheet from raw data. |
| 12 | Donna (Development Director) | Send post-event receipts with FMV and tax-deductible amounts | Every winning bidder receives a receipt showing item, purchase price, FMV, and tax-deductible amount — automatically after checkout | IRS requires nonprofits to provide written acknowledgment for contributions over $250 and disclose FMV for quid pro quo contributions over $75. Creating compliant receipts manually for dozens or hundreds of bidders is time-consuming and error-prone — and getting it wrong exposes the org to compliance risk. This is consistently rated a critical need by nonprofits (19 UserVoice supporters) | I need automated post-event receipts with FMV, purchase price, and calculated tax-deductible amounts so that donors get compliant documentation and I don't spend days creating them manually. |
| 13 | Donna (Development Director) | Review post-event auction donor data for stewardship | Auction purchases and giving amounts are visible on constituent records alongside other fundraising activity | Auction donors are often the org's most generous supporters, but when auction data lives in a separate tool, Development has no visibility into who bid, what they won, or how much they spent. That means missed stewardship opportunities — a bidder who spent $5,000 at the gala doesn't show up as a major donor in the CRM. 70% of surveyed nonprofits rated CRM integration as their most important factor in choosing an auction tool | I need auction transaction data — including item purchased, amount paid, and tax-deductible amount — available in my CRM so that I have a complete giving history for stewardship. |
| 14 | Smitha (Executive Director, Small Org) | Run a professional auction at an accessible price point | A modern mobile bidding experience with live and silent auction support without enterprise pricing or hidden fees | Small nonprofits (under $1M revenue) make up the majority of auction-holding orgs, but most auction software costs $800-$3,000/yr plus processing fees — pricing that's hard to justify when the event might raise $10,000-$30,000. Half of auction-holding nonprofits use no software at all, largely because the cost and complexity don't pencil out for smaller events | I need to run a professional auction without spending $800-$3,000/yr on enterprise software so that the event ROI justifies the investment for my Board. |
| 15 | Daniela (Donor, One-Time) | Register for an auction event in a single flow | Complete event registration and bidder setup in one unified experience — not two separate systems | Attendees expect one registration — not one for the event and another for the auction. Separate flows create confusion, data fragmentation, and drop-off. The unified flow is how real galas work: you register, get your bidder number, and you're ready to bid | I need to register for the event and be set up as a bidder in one step so that I don't have to go through two separate sign-up processes. |
| 16 | Daniela (Donor, One-Time) | Browse and bid on auction items from her phone | Find items, place bids, use buy-it-now, receive outbid notifications (SMS + email), and pay — all from a mobile browser without confusion or friction | Bidders are at a social event, not sitting at a desk. They need to browse, bid, and check status from their phone while socializing — without downloading an app, remembering a login, or figuring out confusing navigation. Every moment of friction is a lost bid. Bidder-side UX problems are the most commonly cited frustration in the auction software market | I need to browse the catalog, place bids or buy items outright, and get notified when outbid from my phone's browser so that I can participate without confusion, login issues, or needing to download an app. |
| 17 | Daniela (Donor, One-Time) | Track my bids and winning status during the auction | A "My Bids" view showing items I'm winning, items I've been outbid on, items I've purchased (buy-it-now), and my running total spend | Bidders check "am I winning?" constantly during the event — it's their primary engagement surface. Without a bid tracker, they rely solely on outbid notifications and have no proactive way to monitor their activity. Seeing you're outbid on 3 items drives re-engagement; not knowing means missed revenue for the org | I need to see all my active bids, which ones I'm winning or losing, and my total spend so far so that I can stay engaged and decide where to bid next without waiting for outbid notifications. |
| 18 | Alex (Participant) | Scan a QR code to bid on a displayed item | Scan a QR code on a physical display card, land directly on the item's bid page, and place a bid | Guests walking past display tables want to bid on what catches their eye — right now, not after searching through a digital catalog. QR codes eliminate the friction between seeing a physical item and placing a digital bid. Without them, guests must find the item in the app manually, and many won't bother | I need to scan a QR code next to an auction item and land directly on its bid page so that I can bid instantly without searching the catalog. |
| 19 | Alex (Participant) | Check auction status and pay invoice at end of event | See what I've won, review my invoice, add an optional donation, and pay from my phone without waiting in a checkout line | Long checkout lines cause donors to leave without paying — directly reducing the org's auction revenue. Self-service mobile checkout lets bidders pay on their own time, from their seat, without standing in line. Checkout is also the highest-intent moment to convert auction excitement into an additional gift | I need to view my winning items, optionally add a donation, and pay my invoice from my phone so that I can check out on my own time without standing in line. |
| 20 | Vanessa (Volunteer) | Check in walk-up attendees and register them as bidders on-site | Register a walk-up guest, assign a bidder number, and have them ready to bid in under 2 minutes | Walk-in attendees are a reality at every gala. If they can't be registered quickly, they either don't bid (lost revenue) or create manual tracking chaos. The volunteer at the check-in table needs a fast, simple flow — they're not a power user and they're handling a line of people | I need to register a walk-up attendee as a bidder on-site quickly so that they can start bidding immediately without a lengthy sign-up process. |
| 21 | Stella (System Administrator) | Configure auction permissions and CRM data transfer | Control which staff can manage items, process payments, and view reports; configure how auction data flows to the CRM | Nonprofits have different staff with different roles — not everyone should be able to process payments or edit items. And the CRM data transfer setup needs to be straightforward enough that a system admin can configure it without a developer. If permissions are confusing or data transfer requires technical expertise, adoption stalls | I need to assign auction-specific permissions to staff and configure CRM data binding so that the right people have the right access and our donor records stay accurate — without needing a developer. |
| 22 | Ezra (Events Coordinator) | Customize auction branding — org logo, colors, event banner, and public page appearance | The bidder-facing auction page, registration page, and item detail pages reflect the org's brand — not a generic template | The auction is an extension of the org's identity. Donors expect a polished, branded experience that matches the gala invitation, the event signage, and the org's website. A generic-looking auction page feels unprofessional and erodes donor confidence. Basic branding (logo, color, banner image) is table stakes — every competitor supports this at minimum | I need to add my org's logo, brand colors, and an event banner to the auction pages so that the bidder experience looks like it belongs to my organization, not a third-party tool. |
| 23 | Ezra (Events Coordinator) | Configure communication settings — outbid notifications, registration confirmations, auction reminders, and post-event emails | Ezra controls what automated messages go out, when, and through which channels (email, SMS) — with the ability to customize content and toggle notifications on/off | Automated communications drive bidder engagement and revenue: outbid notifications bring bidders back, auction-closing reminders create urgency, and registration confirmations set expectations. But if the admin can't control message content, timing, or channels, they can't match their event's tone or avoid over-messaging donors. Communication settings are a core event setup step, not an afterthought | I need to configure what automated messages my bidders receive (outbid alerts, registration confirmation, auction reminders, closing notices, post-event receipt/thank-you), customize their content, and choose delivery channels (email, SMS) so that communications match my event's voice and cadence. |
| 24 | Daniela (Donor, One-Time) | Add a donation on top of auction purchases at checkout | Include an additional gift — separate from auction item payments — during the checkout flow, with the donation amount clearly distinguished from auction purchases on the receipt | Checkout is the moment of peak donor engagement. Bidders who just won items are emotionally invested and primed to give more. Without a donation option at checkout, the org misses the highest-intent conversion moment of the entire event. This is standard in OneCause and Handbid checkout flows | I need to add a donation to my checkout total so that I can support the org beyond just my auction purchases — and see it clearly separated on my receipt for tax purposes. |

## Acceptance Criteria

> Scope these to the MVP. If a requirement isn't needed for the core problem to be solved, move it to Out of Scope / Future Scope.

### Design

* Are there specific product-led growth needs?
  * Bidder-facing auction catalog accessible via public URL — no login required to browse; registration required to bid
  * Event registration and bidder setup as a unified flow — one registration experience, not two systems (UC #15)
  * Standalone admin interface discoverable post-SSO login; accessible from Neon One product suite navigation for ecosystem customers
  * Admin setup flow (UC #1-7, 22-23) completable in under 30 minutes without training
  * Preview mode (UC #5) so admins can verify the bidder experience before publishing

* Are there specific use cases that must be handled in a specific way?
  * UC #1 (event creation) — clear, guided first step; not buried in a multi-tab setup
  * UC #2 (registration config) — admin chooses what fields to collect, whether to require payment info upfront, capacity limits, and registration open/close schedule
  * UC #3 (item management) — must support bulk operations for catalogs with 100+ items (bulk add, bulk edit, image upload)
  * UC #5 (preview) — shows the exact bidder experience: catalog, registration, item detail pages, and branding
  * UC #6 (QR codes) — generates printable display cards per-item or as a batch PDF
  * UC #8 (real-time monitoring) — live dashboard with active bidder count, running revenue, bid activity, and items closing soon; updated in real-time
  * UC #9 (live paddle) — dedicated operator interface for rapid bid entry with current-bid display and bidder identification
  * UC #10 (checkout) — supports both admin-driven checkout and bidder self-checkout (UC #19)
  * UC #11 (post-event report) — total revenue, items sold/unsold, avg bids per item, checkout completion rate, top bidders
  * UC #13 (CRM data transfer) — differentiated, streamlined experience for Neon CRM customers vs. general-purpose mechanism for other CRMs
  * UC #16 (mobile bidding) — works entirely in a mobile browser without app download; clear navigation
  * UC #17 (My Bids) — shows bidders their winning/outbid/bought items and running total spend in real-time
  * UC #19 (self-checkout) — includes optional donation add-on (UC #24); invoice shows auction items and donation as separate line items
  * UC #22 (branding) — org logo, brand colors, and event banner applied to public-facing pages (catalog, registration, item detail, checkout)
  * UC #23 (communications) — admin configures automated message content, timing, and channel (email/SMS) for each notification type
  * UC #24 (donation at checkout) — optional donation field during checkout; amount 100% tax-deductible (no FMV offset); clearly separated from auction purchases on receipt

* Are there specific branding and customization requirements?
  * Org logo displayed on all bidder-facing pages (catalog, registration, item detail, checkout, receipts)
  * Brand color applied to the auction page theme (primary color at minimum; MVP does not require full white-label/custom domain)
  * Event banner image on the auction landing page
  * Org name and event name in the browser tab/title and social sharing metadata (Open Graph)
  * Preview mode (UC #5) must reflect branding so admins can verify appearance before publishing

* Are there specific communication and notification requirements?
  * **Registration confirmation** — email sent automatically upon registration; includes event details, auction link, and bidder number
  * **Outbid notification** — SMS and email sent within 30 seconds when a bidder is outbid; includes item name, current bid, and direct link to the item's bid page
  * **Auction reminder** — configurable email/SMS reminder before auction opens and before auction closes (e.g., "15 minutes until close")
  * **Winning notification** — email/SMS sent when auction closes informing bidder of items won and checkout link
  * **Post-event receipt** — email with FMV, purchase price, and tax-deductible amount per item (UC #12)
  * **Admin controls** — Ezra can toggle each notification type on/off, choose channel (email, SMS, or both), and customize message content (UC #23)
  * **Unsubscribe/opt-out** — bidders can opt out of SMS notifications at registration or at any time; email notifications must include unsubscribe link (CAN-SPAM compliance)
  * [NEEDS PM INPUT: Should there be a post-event thank-you message separate from the receipt? Should admins be able to schedule custom one-off messages to all bidders?]

* Are there specific mobile responsive requirements?
  * Bidder-facing experience (catalog, bidding, buy-it-now, My Bids, invoice payment, QR code landing pages) — fully responsive and optimized for mobile
  * Admin experience (event creation, item management, checkout, live auction operator console, real-time dashboard, reporting) — tablet and desktop

### Technical, Compliance, and Performance

* Are there specific payment solution needs?
  * Checkout must support credit/debit card payments
  * Payment processing designed as a composable microservice
  * Donor-covered fees option at checkout
  * Buy-it-now items process payment immediately
  * Donation add-on at checkout — bidder can add an optional gift on top of auction purchases (UC #24); donation amount clearly separated from auction purchases on invoice and receipt for tax purposes
  * Pricing/fee transparency — no hidden fees or surprise charges
  * [NEEDS PM INPUT: Is Neon Pay the required processor, or does the standalone model require payment processor flexibility?]

* Are there any compliance requirements?
  * Fair Market Value (FMV) tracked per item; tax-deductible amounts (bid minus FMV) calculated and displayed on receipts per IRS requirements
  * ADA/WCAG compliance for bidder-facing experience
  * GDPR-compliant data handling for bidder PII
  * CAN-SPAM compliance for email notifications (unsubscribe link required)
  * SMS opt-in/opt-out compliance (TCPA)

* Are there any performance requirements?
  * Bid placement confirmed in under 2 seconds
  * Outbid notifications (SMS and email) delivered within 30 seconds
  * Catalog loads in under 3 seconds on 4G mobile with up to 200 items
  * Live paddle bid entry reflects in under 1 second for operator and display screens
  * Popcorn bidding timer extensions trigger reliably without race conditions
  * Event-night reliability is non-negotiable — the highest-stakes quality requirement

* Are there any specific partnership/integration requirements?
  * Data interoperability mechanisms for auction data (contacts, transactions, item details) to transfer to external CRM systems
  * First-class Neon CRM integration — streamlined experience (e.g., pre-built mapping, one-click setup)
  * General-purpose mechanism for non-Neon CRMs (e.g., API, webhooks, structured export)
  * Architecture team defines the specific mechanism; sub-goal specifies the requirement that data must be transferable
  * AI service is a separate microservice consumed via a defined service interface — not tightly coupled to a specific AI provider

* Is this behind a feature flag?
  * Yes (Level 2/3 by default)

* Is this part of BETA?
  * Yes — initial release as Beta to gather feedback from early adopters before GA

### Architecture

* **Standalone application**
  * Not embedded within Neon Fundraise or any existing Neon product
  * Own admin interface, own data store, own URL
  * This is the "a la carte" model that doesn't exist in the market today

* **Microservices architecture**
  * Auction core, payment processing, notifications, AI services, and data sync are separate, composable services
  * Each service can evolve independently
  * Notification service handles email and SMS delivery, template management, and channel routing

* **Neon One SSO**
  * Authentication through existing Neon One identity infrastructure
  * Users log in with their Neon One credentials

* **Data interoperability**
  * Platform exposes mechanisms for data to flow to external systems
  * Specific mechanism (API, webhooks, event bus, etc.) is an architecture team decision
  * Sub-goal requires: (a) first-class Neon CRM data binding that is easier/faster than the general path, and (b) general-purpose mechanism for any CRM
  * Two-tier model is the core differentiator

* **AI service consumption**
  * Platform designed to consume external AI services via a defined service interface
  * Not tightly coupled to a specific AI provider

## AI Evaluation
* [Link to AI Evaluation] [NEEDS PM INPUT]

## Out of Scope / Future Scope

> Be aggressive here. Anything beyond the MVP core goes on this list. This is where enhancements, edge cases, and "v2" ideas live.

* **Native mobile app** — iOS/Android app for bidders (MVP uses mobile web; Handbid's native app is their moat but adds significant build cost)
* **Proxy/auto-bidding (max bid)** — automated bidding up to a bidder-set maximum
* **Raffle/drawing management** — lottery-style ticket sales and winner selection (32 UserVoice supporters — strong v2 candidate)
* **Fund-a-Need / Paddle Raise** — donation appeals during live events (QGiv is the only all-in-one with this built in)
* **Live streaming / hybrid auctions** — remote attendees watching and bidding on a live stream
* **iPad kiosk mode** — dedicated kiosk interface for on-site self-service bidding
* **Multi-org federation** — parent/child org structure for chapters (e.g., CFF model from Handbid demo)
* **Item-level staggered close** — categories or items closing at different times (scheduled auction open/close is in MVP; per-item stagger is v2)
* **Split payments across bidders** — dividing a single item's cost across multiple winners
* **Recurring donations from auction flow** — converting auction donors to sustaining givers
* **Peer-to-peer fundraising integration** — connecting auctions to P2P campaigns (ranked least important in survey)
* **AI-powered item descriptions** — AI service exists separately; consuming it for item descriptions is a v2 feature that demonstrates composability (OneCause recently launched AI lot descriptions)
* **Wealth screening integration** — surfacing donor capacity data alongside bidder profiles
* **Sponsorship tiers on auction pages** — displaying sponsor logos by giving level
* **Guest list / seating management** — table assignments and guest check-in beyond basic registration
* **SMS bidding** — placing bids via text message short codes (MVP supports SMS outbid notifications with a web link back to the item; full SMS-based bidding is v2)
* **White-label / custom domain** — fully branded auction experience under org's domain (Handbid and OneCause both offer this for enterprise clients)
* **Offline functionality** — bidding without internet connectivity
* **Ticketing integration** — selling event tickets through the auction platform (MVP supports event registration; ticketing with pricing tiers and capacity management is v2)
* **Non-Neon CRM pre-built connectors** — specific integrations for Salesforce, Bloomerang, etc. (general-purpose mechanism in MVP; specific connectors post-MVP)
* **Embeddable auction widget** — embedding auction catalog on external websites
* **Gamification** — leaderboards, thermometers, countdown timers (Handbid's strength; engagement driver for v2)
* **Advanced reporting** — year-over-year comparison, custom report builder, exportable dashboards (MVP provides a standard post-event summary report; custom/comparative reporting is v2)
* **Advanced registration** — tiered ticket pricing, capacity management by tier, discount codes, group registration (MVP supports basic event registration with configurable fields; ticketing with pricing tiers is v2)
* **Registration form builder** — drag-and-drop custom field creation, conditional logic, multi-page forms (MVP provides a standard set of configurable fields; full form builder is v2)
* **Auction cloning / templates** — duplicate a past auction as a starting point for next year (strong v2 quality-of-life feature for repeat event orgs)

## Analytics and Tracking Requirements

| Data Points to Track | Purpose / Intent | Tracking Mechanism |
|---|---|---|
| New auction accounts created (total, by week) | Measure product adoption and growth trajectory | SQL + Dashboard |
| Auction creation funnel: create event > configure registration > add first item > add 5+ items > configure timing > preview > publish | Identify where admins drop off during setup; benchmark against competitor complaint that setup takes "hours". Separating event creation, registration config, and item management reveals which step causes the most friction | Pendo funnel |
| Time from account creation to first published auction | Measure time-to-value; target <30 min is a direct competitive differentiator | SQL Query |
| Number of auction items per event (avg, median, max) | Understand catalog complexity and whether limits are hit | SQL Query |
| Auction format mix: % silent-only, % live-only, % mixed (silent + live) | Understand which auction formats are most used; validate that live paddle was correct for MVP | SQL Query |
| Event registration funnel: view registration page > start registration > complete registration > place first bid | Measure unified registration-to-bidding conversion; benchmark against Handbid's 25% guest login failure rate | Pendo funnel |
| Bidder source: registered via event flow vs. imported via CSV/CRM vs. walk-up on-site | Understand how bidders enter the system; informs import and registration investment | SQL Query |
| Bids per auction (total), bids per item (avg), bids per bidder (avg) | Measure bidding engagement depth | SQL Query |
| Buy-it-now usage: % of items with buy-it-now enabled, % of buy-it-now items purchased, avg time to purchase | Measure buy-it-now feature adoption and effectiveness | SQL Query |
| Popcorn bidding triggers: % of items that triggered extensions, avg extensions per item | Measure anti-sniping effectiveness; validate popcorn bidding value | SQL Query |
| Preview-to-publish conversion: % of auctions that are previewed before publishing, and % that are edited after preview | Measure whether preview mode catches errors and improves publish confidence | Pendo funnel |
| QR code generation: % of auctions that generate display cards, avg cards generated per auction | Measure adoption of physical-to-digital bridge; informs print workflow investment | SQL + Pendo |
| QR code scan-to-bid conversion: QR scan > view item > place bid | Measure physical-to-digital bridge effectiveness from bidder side | Pendo + SQL |
| Live paddle auction usage: # of live auctions, bids per live auction, avg live item revenue vs. silent item revenue | Measure live auction adoption and revenue impact | SQL Query |
| Outbid notification > return bid rate (by channel: SMS vs. email) | Measure notification effectiveness as re-engagement driver; compare SMS vs. email performance | Pendo + SQL |
| Checkout completion rate: invoice generated > payment initiated > payment completed | Measure collection funnel; benchmark against event-night failure complaints across competitors | Pendo funnel + Payment Service |
| Self-checkout vs. admin-checkout split | Understand bidder self-service adoption | SQL Query |
| Donation add-on at checkout: % of checkouts that include a donation, avg donation amount, donation revenue as % of total auction revenue | Measure whether checkout donation upsell drives meaningful incremental revenue | SQL Query |
| Real-time dashboard usage during active auctions: views, time spent, actions taken from dashboard | Measure whether admins rely on the live dashboard during events; informs event-night UX investment | Pendo |
| "My Bids" bidder engagement: views per bidder per auction, return-to-bid rate after viewing My Bids | Measure whether bid tracking drives re-engagement and additional bidding | Pendo + SQL |
| Post-event report views: % of completed auctions where admin views the report, avg time to first report view | Measure reporting adoption; informs whether built-in reporting is valued or if admins export to spreadsheets instead | Pendo |
| Revenue per auction (avg, median) | Benchmark auction performance and product value | SQL Query + Scheduled Report |
| CRM data transfer configured (yes/no), by CRM type | Measure integration adoption and Neon CRM vs. other CRM split | SQL + Dashboard |
| CRM data transfer success rate: records sent, records matched, records failed | Ensure data interoperability is reliable; benchmark against Handbid's 30-min sync delay and QGiv's "clunky" integration | SQL Query + Dashboard |
| Support ticket volume for auction-related issues | Monitor usability; target lower per-auction ticket rate than competitors | Zendesk |
| % of auction customers who are also Neon CRM customers | Measure ecosystem cross-sell and standalone adoption mix | SQL Query |
| % of auction customers who previously used a third-party auction tool | Measure competitive displacement vs. greenfield adoption | SQL Query + Survey |
| Event-night error rate: bid failures, payment failures, notification failures during active auctions | Measure live-event reliability — the highest-stakes quality metric | SQL + Alerting Dashboard |

## Success Metrics

| Element | Definition |
|---|---|
| **Primary Outcome Metric** | **New Active Customers**: Number of nonprofits that create and publish at least one auction within the first 6 months of GA. Measures whether the standalone product achieves market traction by filling the gap between all-in-one platforms and siloed auction tools. |
| **Proxy Metrics** | 1. **Auction Publish Rate**: % of accounts that create an auction and successfully publish it. Leading indicator of setup usability — directly addresses the #1 competitor complaint (setup complexity). Target: 70%. 2. **Checkout Completion Rate**: % of winning-bid invoices paid within 7 days of auction close. Leading indicator of event-night reliability — directly addresses the highest-stakes competitor failure mode. Target: 85%. 3. **CRM Data Transfer Adoption**: % of auction customers who configure CRM data transfer. Leading indicator of whether the "seamless integration" differentiator resonates. Target: 60% overall, 80%+ among Neon CRM customers. |
| **Counter-Metric** | **Support Ticket Rate**: Auction-related support tickets per auction created. Prevents gaming adoption by ensuring the product is usable without heavy support — OneCause's steep learning curve and Handbid's setup complexity generate high support load. |
| **Baseline / Target** | Baseline: 0 (new standalone product). Target: 200 nonprofits publish at least one auction within 6 months of GA. |
| **Data Source** | Pendo (feature usage, funnels), SQL (auction data, CRM sync), Payment Service (payment completion), Zendesk (support tickets) |
| **Target Assumptions** | 66% of surveyed Neon customers (n=234) run auctions. 50% of those use no dedicated software — a large greenfield audience priced/complexitied out of current tools. 64% of current auction software users said they'd switch to a Neon-offered tool. The standalone model expands the addressable market beyond Neon CRM customers. At $795-$2,295/yr (ClickBid pricing), even modest adoption generates meaningful revenue. $427K combined MRR across UserVoice auction suggestions from existing Neon customers alone. The Bonterra/OneCause acquisition (Oct 2025) is consolidating the market toward all-in-ones, widening the gap for a modular, integration-first alternative. |
| **Why These Proxies?** | Auction Publish Rate measures whether we've solved the #1 competitor pain (setup complexity). Checkout Completion Rate measures whether we've solved the highest-stakes failure mode (event-night reliability). CRM Data Transfer Adoption measures whether our core differentiator (seamless tech stack integration) resonates. Together, these three proxies map directly to the three market failures this product addresses. |
| **Review Date** | 90 days post-GA launch, then monthly |

## Assumptions
* We believe the market gap between "shallow all-in-one auction features" and "powerful-but-siloed dedicated tools" is real and large enough to support a new product. We will know we are right if 200 nonprofits publish an auction within 6 months of GA, with at least 20% being non-Neon CRM customers.
* We believe setup simplicity is a stronger competitive differentiator than feature depth for MVP. We will know we are right if Auction Publish Rate exceeds 70% (meaning most orgs that start setup finish it) and time-to-first-published-auction averages under 30 minutes.
* We believe MVP must support both silent and live paddle auctions because most gala events run both formats, and a silent-only tool would be insufficient for real-world adoption. We will know we are right if more than 30% of Beta auctions use the live paddle feature.
* We believe self-service mobile web bidding (no app download) is sufficient for MVP. Handbid's native app is their moat, but it also creates guest login friction (25% failure rate reported). We will know we are right if bidder registration-to-first-bid conversion exceeds 50% on mobile browsers.
* We believe a unified event registration and bidder setup flow is essential — forcing separate registration creates friction and data fragmentation. We will know we are right if registration-to-first-bid conversion is higher than industry benchmarks (Handbid's 75% completion rate).
* We believe popcorn bidding (anti-sniping extensions), buy-it-now, and scheduled open/close are MVP requirements, not nice-to-haves — they are standard in every credible auction tool and their absence is GiveButter's most-cited gap (122 Canny votes, 3+ years unfulfilled). We will know we are right if fewer than 10% of Beta feedback requests cite missing bidding mechanics.
* We believe SMS outbid notifications (with a link back to the item on mobile web) are sufficient for MVP, and full SMS-based bidding is not required. We will know we are right if outbid-notification-to-return-bid rate via SMS exceeds email by at least 2x.
* We believe a first-class Neon CRM data binding (easier setup than the general path) will drive Neon ecosystem adoption without limiting the product's standalone viability. We will know we are right if CRM Data Transfer Adoption among Neon CRM customers exceeds 80% while non-Neon customer acquisition still grows month-over-month.
* We believe event-night reliability is a table-stakes differentiator, not a feature. Competitors lose customers over live-event failures. We will know we are right if event-night error rate stays below 1% during Beta events.
* We believe Neon One SSO is sufficient for admin authentication without limiting the product's ability to serve non-Neon customers. We will know we are right if non-Neon customers can create an SSO account and publish an auction without friction (measured by signup-to-publish conversion rate).
* We believe the Bonterra/OneCause acquisition (Oct 2025) and Bloomerang/QGiv acquisition (2024) are consolidating the market toward all-in-ones, which widens the gap for a modular alternative. We will know we are right if competitive displacement (customers switching from OneCause/QGiv) appears in Beta recruitment.

## Questions
1. **Architecture**: What is the preferred microservices communication pattern — REST APIs, event bus (e.g., Kafka/SQS), or a combination? This determines how the auction service, payment service, notification service, and data sync service interact.
2. **Architecture**: For CRM data transfer, what is the recommended approach for the first-class Neon CRM binding vs. the general-purpose mechanism? Options include: direct database writes, internal API, shared event bus for Neon; and REST API / webhooks / structured CSV export for general.
3. **Architecture**: How does the AI service interface work? Does the auction platform call an AI gateway, or does each AI capability (descriptions, image processing) have its own endpoint?
4. **Engineering**: What are the Neon One SSO constraints for non-Neon customers? Can someone who doesn't use Neon CRM create a Neon One SSO account just for the auction product?
5. **Engineering**: What is the expected load profile for a 200-item auction with 300 concurrent bidders? Do we need WebSocket infrastructure for real-time bid updates and live paddle auction display, or is polling sufficient? Event-night reliability failures are the #1 reputational risk in this market.
6. **Engineering**: What infrastructure is needed for SMS outbid notifications? Twilio or similar provider? What are the per-message cost implications at scale?
7. **Engineering**: What is the recommended approach for popcorn bidding timer management — server-side timers, client-side with server validation, or a dedicated timer service? Race conditions on timer extensions are a known risk.
8. **Design**: The #1 complaint across all competitors is setup complexity. How do we design the admin setup flow (UC #1-6: event creation > registration config > items > timing > preview > publish) to be completable in <30 minutes by a nonprofit staffer running 1-2 auctions/year with no training? Should it be a guided wizard or freeform?
9. **Design**: Bidder-side UX is broken across competitors (confusing navigation, login failures, discoverability issues). What are the specific UX principles for the bidder experience that avoid these traps?
10. **Design**: What is the optimal live paddle auction operator interface (UC #9)? Must support rapid bid entry, current-bid display, and bidder identification. OneCause and Handbid both have dedicated operator screens — what can we learn from them?
11. **Design**: How should the unified event registration + bidder setup flow work (UC #2 admin side, UC #15 bidder side)? What information is collected at registration, and what is deferred to first bid? What's the MVP set of configurable fields vs. future form builder?
12. **Design**: What does the real-time event monitoring dashboard look like (UC #8)? What metrics does Ezra need at a glance vs. drill-down? Should it include manual auction controls (close item early, extend auction, reopen bidding)?
13. **Design**: What should the post-event report include (UC #11)? What's the MVP report scope vs. advanced reporting in v2? Does Donna need a printable/exportable version for Board presentations?
14. **Design**: What does the "My Bids" bidder view look like (UC #17)? Real-time updates or pull-to-refresh? Does it include bid history per item or just current status?
15. **Design**: What is the QR code display card format (UC #6)? Single card per item or multi-item sheets? What info goes on each card (item name, photo, starting bid, QR code)?
16. **Product Marketing**: Should this be branded as "Neon Auctions" (standalone product name) or something that signals both independence and ecosystem membership? The market positioning is "modular auction tool that plugs into your stack" — the name should reinforce this.
17. **Data/Analytics**: Do we have baseline data on how many current Neon customers also use ClickBid, OneCause, or other auction tools? Can we identify them for Beta recruitment — especially those affected by the Bonterra/OneCause acquisition?
18. **Legal/Compliance**: Are there state-specific regulations for online auction fundraising? GiveButter's failure to collect sales tax on auction items creates IRS liability for orgs — we must understand the compliance landscape.
19. **Payment**: Is Neon Pay the required payment processor for the standalone product, or does the microservices model require payment processor flexibility (Stripe, etc.) to serve non-Neon customers? OneCause's opaque pricing and Handbid's surprise fees are major trust-breakers — our pricing/fee model must be transparent.

## Resources
* **Research:** Auctions + CRM Survey (234 responses, C:/Users/daniel.woodcock/Downloads/Auctions + CRM Survey (Responses).xlsx), Auction Requirements and Comparisons (C:/Users/daniel.woodcock/Downloads/Auction Requirements and Comparisons.xlsx), Handbid/CFF demo transcript (C:/Users/daniel.woodcock/Documents/transcript for auctions.txt), Competitive analysis (C:/Users/daniel.woodcock/Projects/nonprofit-auction/COMPETITIVE-ANALYSIS.md)
* **UserVoice:** Suggestion #45664921 (38 supporters, $191K MRR), #46947142 Raffle Tickets (32 supporters, $159K MRR), #46806847 FMV Fields (19 supporters, closed), #45537637 Import Auction Sales (12 supporters, $51K MRR), #49424909 OneCause Integration (4 supporters, $24K MRR)
* **Competitive G2 Reviews:** QGiv/Bloomerang Fundraising (G2, Capterra, SoftwareConnect), GiveButter (G2, Canny feature board, Capterra), OneCause (G2, Capterra, TrustRadius, Software Advice), Handbid (G2, Capterra, GetApp). Key competitor review themes synthesized in Competitive Evidence Appendix below.
* **Market Landscape:** Nonprofit fundraising software market growing at 7.9% CAGR ($4.56B to $7.24B by 2031). Auction segment growing at ~10.4% CAGR. Market consolidating: Bonterra acquired OneCause (Oct 2025), Bloomerang acquired QGiv (2024). Soapbox Engage is Salesforce-only modular auction tool. No multi-CRM modular auction product exists.
* **Prototype:** AuctionKit (C:/Users/daniel.woodcock/Projects/nonprofit-auction/) — functional Vue 3 prototype demonstrating item management, bidding, checkout, and reporting workflows. Informs UX patterns but is not the production architecture.
* **Partner Contact Information:** [NEEDS PM INPUT]
* **Flow Diagrams:** [NEEDS PM INPUT]

## Competitive Evidence Appendix

### Market Structure: The False Choice

| Dimension | All-in-One Platforms (GiveButter, Zeffy, Bloomerang/QGiv, Bonterra/OneCause) | Dedicated Auction Tools (Handbid, ClickBid, Auctria, 32Auctions) |
|---|---|---|
| **Auction depth** | Shallow — auctions added as a feature, not the core product | Deep — purpose-built for auction workflows |
| **Tech stack fit** | Must adopt the whole platform to access auction features | Siloed — limited/broken CRM integration |
| **Setup** | Varies (GiveButter easy, QGiv/OneCause steep learning curve) | Consistently complex (Handbid: "hours of prep"; OneCause: ~$5K to get operational) |
| **Bidder UX** | Mixed (GiveButter: navigation issues; QGiv: "confusing for guests") | Mixed (Handbid: native app is strong but 25% login failures; OneCause: web-only) |
| **Event-night reliability** | Problematic (QGiv: "long lines, lost bids, upset attendees") | Problematic (Handbid: WiFi-dependent lag; OneCause: display glitches) |
| **CRM integration** | Native if you adopt their CRM; clunky if acquired (QGiv+Bloomerang) | Shallow (Handbid: 30-min Salesforce delay; OneCause: Salesforce only) |
| **Pricing** | Free (GiveButter/Zeffy tip model) to $259/mo add-on (QGiv) | $795-$2,999/yr + 3.5-5% processing + surprise fees |

### Competitor-Specific Vulnerabilities

**QGiv/Bloomerang Fundraising:**
- Guest-facing auction UX is "confusing" (G2)
- Live-event glitches at ~400-person events (G2)
- Bloomerang CRM integration is "still pretty clunky" despite same-company acquisition (G2)
- Auction features were "a later introduction" — not auction-first (SoftwareConnect)
- $259/mo auction add-on + 3.95% + $0.30 processing

**GiveButter:**
- No popcorn bidding — requested for 3+ years, 122 votes on Canny, unfulfilled
- No native mobile app for bidders
- No live auction support, no paddle raise, no scoreboards
- Does not collect sales tax on auction items — orgs liable for IRS
- Donor tip confusion erodes trust
- Auction is an afterthought in a generalist platform

**OneCause (now Bonterra):**
- Admin backend is "counterintuitive" and "overwhelming" (G2)
- No published pricing; 5% platform fee + 4.35% + $0.35 processing (G2/Paybee)
- No CRM integration beyond Salesforce (G2)
- Being absorbed into Bonterra all-in-one suite — standalone future uncertain
- One org spent ~$5K just to get operational

**Handbid:**
- Native mobile app is their moat — but 25% guest login failure rate reported (G2)
- Setup is "not intuitive" with "hours of prep" required (G2)
- WiFi-dependent; system lags under load (G2)
- Pricing is opaque with surprise fees; "bait and switch" reported (G2)
- CRM integration: Salesforce 30-min delay, Bloomerang invoice mismatch (Handbid docs)
- No accounting system integration

### The Gap This Product Fills

No existing product offers all three:
1. **Auction-specific depth** (purpose-built for bidding workflows — silent, live paddle, popcorn bidding, buy-it-now, scheduled timing — not a donation form with bidding bolted on)
2. **Seamless multi-CRM data interoperability** (not Salesforce-only, not CSV export, not 30-minute batch sync)
3. **A la carte modularity** (works with your existing tech stack without forcing platform adoption)

Soapbox Engage comes closest but is locked to Salesforce/Dynamics. ClickBid has Neon/Bloomerang/Salesforce syncs but they're shallow one-directional pushes. The Bonterra/OneCause and Bloomerang/QGiv acquisitions are eliminating the standalone middle ground — creating an opening for a new entrant.

## Organizational Readiness Impact
Connect with VP of Customer Success (Meaghan Misener) to discuss the organizational impacts of this sub-goal. Key considerations:
* **New standalone product** — CS, Support, and Sales need training on a product that exists outside the current Neon Fundraise/CRM interface. This is not a feature toggle; it's a new application.
* Customer Success needs training on auction setup, troubleshooting bidding issues, live paddle operation, and checkout workflows
* Support team needs knowledge base articles for auction-specific scenarios (FMV questions, outbid notification issues, checkout problems, CRM data transfer troubleshooting, popcorn bidding questions, QR code issues). Event-night support is high-stakes and time-sensitive.
* Professional Services may need to offer auction setup assistance and CRM data binding configuration for the initial Beta cohort
* Sales team needs positioning guidance: how to sell a standalone auction product to existing Neon customers vs. net-new customers who don't use Neon CRM. The pitch is "best-of-breed auction tool that plugs into your stack" — not "another Neon module."
* Potential impact on event-night support SLA — auctions create time-sensitive, high-stakes support needs during live events (especially live paddle auctions where the auctioneer can't stop)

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
* **Problem(s):** The nonprofit auction market forces a false choice: all-in-one platforms where auctions are an afterthought (no popcorn bidding, confusing guest UX, live-event glitches), or dedicated tools that are powerful but disconnected from the org's CRM and donor records. No modern tool is both auction-deep and integration-ready.
* **Solution(s):** A standalone, modular auction platform purpose-built for nonprofits with seamless data interoperability — supporting silent auctions, live paddle auctions, buy-it-now, popcorn bidding, and unified event registration, designed to plug into any tech stack, with a first-class Neon ecosystem experience.
* **Product Description:** Neon Auctions is a standalone auction platform that lets nonprofits run silent and live auctions — from item catalog to mobile bidding to checkout — with built-in data transfer to their CRM. Purpose-built for auction depth. Designed for tech stack fit. Works with any CRM. Best with Neon.
* **Proof Point(s):** 70% of surveyed nonprofits rated CRM integration as the most important factor in choosing an auction tool (Neon One survey, n=234). 64% of current auction software users said they'd likely switch to a Neon-offered solution. 50% of auction-holding nonprofits use no dedicated software — priced or complexitied out of the market. Combined UserVoice demand represents $427K in supporter MRR. The #1 G2 complaint across all competitors is setup complexity; #2 is event-night reliability; #3 is CRM integration gaps.
* **Problem-Oriented Feature(s):**
  * Simple auction setup (<30 min, no training) — solves the #1 competitor complaint
  * Reliable event-night bidding and checkout — solves the highest-stakes failure mode
  * Silent + live paddle auctions in one platform — solves the "two separate systems" problem for galas running both formats
  * Popcorn bidding, buy-it-now, scheduled open/close — solves the missing mechanics that plague GiveButter and shallow all-in-ones
  * Unified event registration + bidder setup — solves the fragmented registration experience
  * QR code scan-to-bid — bridges physical display and digital bidding
  * Intuitive mobile bidder UX — solves the "confusing for guests" problem across competitors
  * CRM data transfer (first-class Neon, general-purpose for others) — solves the data silo problem
  * Transparent pricing — solves the trust-breaking opacity of OneCause and Handbid
  * FMV tracking and tax-deductible receipts — solves the compliance gap (GiveButter's missing sales tax, OneCause's limited FMV)
* **GTM Approach:** [NEEDS PM INPUT]
* **Benefit(s):** Purpose-built auction depth without platform lock-in. Silent and live auctions in one system. Data flows to your CRM automatically. Set up in 30 minutes, not hours. Reliable on event night. Bidders participate from their phones without app downloads or login walls. QR codes bridge physical and digital. Transparent pricing with no surprise fees. Works with any CRM — best with Neon.
* **Benefits in a Nutshell:** The auction platform built for depth, designed for fit — runs your silent and live auctions and sends the data where it belongs.
* **Use Cases:**
  * **Scenario:** Annual gala with 150 silent items and 10 live paddle items (Neon CRM customer)
    * **Challenge:** Events Coordinator exports 400 attendees from Neon CRM into ClickBid, manages silent and live auctions in separate workflows, then spends 3+ hours post-event importing results back — with 10-15% of records failing to match. ClickBid costs $795-$2,295/yr on top of Neon.
    * **Solution:** Run both silent and live auctions in Neon Auctions. Attendees register once. Silent bidding runs on phones with popcorn bidding and buy-it-now. Live paddle bids entered by operator. Unified checkout at end of night. Configure the Neon CRM data binding (streamlined one-click setup). All transactions transfer to constituent records after the event.
    * **Outcome:** Zero manual data transfer. Complete auction transaction history on constituent records. 3+ hours of reconciliation eliminated. One fewer vendor to manage. Both auction formats in one system.
  * **Scenario:** Small org ($300K revenue) hosting their first auction (no dedicated software)
    * **Challenge:** Executive Director can't justify $800-$3,000/yr for OneCause or Handbid. Tried GiveButter but hit walls on auction features (no popcorn bidding, confusing navigation). Falls back on paper bid sheets — losing money to checkout chaos, missed bids, and zero donor data capture.
    * **Solution:** Use Neon Auctions. Set up in under 30 minutes. Share the auction link. Attendees register and bid from their phones. QR codes on display tables. Export auction data to their CRM via the general-purpose mechanism.
    * **Outcome:** Professional mobile auction experience at accessible pricing. Higher revenue from increased bid participation. Structured data ready for CRM import — and if they move to Neon CRM, the integration becomes seamless.
  * **Scenario:** Mid-size org disrupted by the Bonterra/OneCause acquisition
    * **Challenge:** Used OneCause for auctions and a non-Salesforce CRM. Bonterra acquisition is pushing them toward an all-in-one platform they don't want. OneCause had no CRM integration beyond Salesforce anyway — data was always manually reconciled.
    * **Solution:** Switch to Neon Auctions as a modular tool that plugs into their existing CRM. No platform lock-in. General-purpose data transfer mechanism works with their current CRM.
    * **Outcome:** Escape the all-in-one consolidation pressure. Keep their existing tech stack. Get better CRM data transfer than OneCause ever offered. If they evaluate Neon CRM later, the first-class binding is ready.
