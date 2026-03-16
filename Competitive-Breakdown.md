# Competitive Feature Breakdown: Neon Auctions vs. GiveButter vs. QGiv vs. Zeffy

---

## Platform Overview

| | **Neon Auctions** | **GiveButter** | **QGiv (Bloomerang)** | **Zeffy** |
|---|---|---|---|---|
| **Type** | Client-side SPA (Vue 3) | Cloud SaaS | Cloud SaaS | Cloud SaaS |
| **Target** | Single-operator live events | All nonprofit fundraising | Sophisticated auction galas | Small-mid nonprofits |
| **Pricing** | Self-hosted (free) | $0 w/ tips; 3% w/o tips | $259/mo for auctions + 3.95%+$0.30/txn | 100% free (tip-funded) |
| **Infrastructure** | Browser localStorage, no backend | Full cloud infrastructure | Full cloud infrastructure | Full cloud infrastructure |

---

## Auction Types

| Feature | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|:---:|:---:|:---:|:---:|
| Silent Auction | Yes | Yes | Yes | Yes |
| Live Paddle Auction | Yes (core focus) | Yes | Yes | Basic |
| Online/Virtual Auction | Read-only public view | Yes (full remote bidding) | Yes (full remote bidding) | Yes (full remote bidding) |
| Hybrid (in-person + online) | Partial (per-item toggle) | Yes | Yes | Yes |
| Multi-Auction Management | Yes (unlimited) | Yes | Yes (unlimited year-round) | Yes |
| Fund-a-Need / Paddle Raise | -- | -- (community request) | Yes (built-in) | -- |
| Buy-It-Now | Yes | Yes | -- | -- |

---

## Bidding Features

| Feature | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|:---:|:---:|:---:|:---:|
| Real-Time Bid Entry | Yes (operator-driven) | Yes (self-service) | Yes (self-service) | Yes (self-service) |
| Self-Service Bidder Bidding | -- (operator enters bids) | Yes | Yes | Yes |
| Proxy / Auto-Bid (Max Bid) | -- | Yes | Yes | -- |
| Configurable Bid Increments | Yes | Yes | Yes | Yes |
| Minimum Bid / Starting Bid | Yes | Yes | Yes | Yes |
| Reserve Price | -- | Yes | -- | -- |
| Outbid Notifications | -- (config only) | Yes (email + SMS) | Yes (push + email + SMS) | Yes (email) |
| Win Notifications | -- (config only) | Yes | Yes | Yes |
| Bid History Tracking | Yes (full per-item) | Yes | Yes | Yes |
| Top Bid Cancellation | Yes | -- | -- | -- |
| QR Code Bidding | -- | Yes | Yes | Yes |
| Watch/Favorite Items | -- | Yes | Yes | -- |
| Swipe-to-Bid | -- | -- | Yes (mobile app) | -- |
| No Sign-Up Required for Bidders | N/A (operator model) | -- | -- | Yes |

---

## Item Management

| Feature | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|:---:|:---:|:---:|:---:|
| Full CRUD (Create/Edit/Delete) | Yes | Yes | Yes | Yes |
| Categories | Yes | Yes (with category URLs) | Yes (tags) | -- |
| Multi-Image Support | Yes | Yes (+ video) | Yes | Yes |
| Rich Text Descriptions | Yes (Quill editor) | Yes | Yes | Yes |
| Fair Market Value (FMV) | Yes | Yes | -- | -- |
| Donor Attribution | Yes | -- | -- | -- |
| CSV Import (Bulk) | Yes | Yes | Yes (bulk upload) | -- |
| CSV Export | Yes | Yes | Yes | Yes |
| Item Duplication | Yes | -- | -- | -- |
| Item Codes (Auto/Custom) | Yes | -- | -- | -- |
| Batch Item Entry | Yes (table editor) | -- | -- | -- |
| AI Description Generation | Yes (Claude API) | -- | -- | -- |
| Online Bidding Toggle (per-item) | Yes | -- | -- | -- |
| Scheduled Item Availability | -- | Yes (per-item start/end) | -- | -- |
| Unlimited Items | Practical ~500 | Yes | Yes | Yes |
| Fulfillment/Shipping Details | -- | Yes | -- | Yes |

---

## Bidder / Donor Management

| Feature | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|:---:|:---:|:---:|:---:|
| Bidder Registration | Yes | Yes | Yes | Yes |
| Paddle Number Assignment | Yes (auto/custom) | -- | -- | -- |
| Check-In Tracking | Yes | Yes (app + QR) | Yes (QR + app) | Yes (QR) |
| CSV Import | Yes | Yes (+ Magic Migration) | Yes | -- |
| Batch Entry | Yes | -- | -- | -- |
| Table/Seating Assignment | Yes | -- | Yes | -- |
| Meal Preferences | Yes | -- | -- | -- |
| Payment Method Tracking | Yes | -- | -- | -- |
| SMS/Email Opt-In | Yes | Yes | Yes | Yes |
| Full CRM | -- | Yes (unlimited contacts) | Yes (Bloomerang native) | Yes (basic) |
| Donor Segmentation | -- | Yes (advanced) | Yes | Yes |
| Wealth Screening | -- | Yes (DonorSearch) | -- | -- |
| Household/Relationship Tracking | -- | Yes | Yes | -- |
| Giving History & Summaries | -- | Yes | Yes | Yes |
| Custom Fields | -- | Yes | Yes | -- |

---

## Payment & Checkout

| Feature | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|:---:|:---:|:---:|:---:|
| Credit/Debit Card Processing | -- (tracking only) | Yes | Yes | Yes |
| ACH / Bank Transfer | -- | Yes | Yes (recurring) | Yes ($4,999+) |
| Apple Pay / Google Pay | -- | Yes | -- | Yes |
| Venmo / PayPal / Cash App | -- | Yes | -- | -- |
| Donor-Advised Funds | -- | Yes (Chariot) | -- | -- |
| Tap to Pay (mobile) | -- | Yes | -- | Yes (iOS) |
| Payment Terminal Integration | Yes (send to terminal) | -- | -- | -- |
| Manual Mark-as-Paid | Yes | -- | -- | -- |
| Payment Status Tracking | Yes (unpaid/paid/terminal/pending) | Yes | Yes | Yes |
| Batch Mark Paid | Yes (per bidder) | -- | -- | -- |
| Auto-Charge Winners | -- | Yes | Yes | Yes |
| Tax Deductible Calculation | Yes (bid - FMV) | Yes | -- | Yes (auto receipts) |
| Invoice Management | Yes | -- | -- | -- |
| Checkout by Bidder/Item | Yes (dual view) | Yes | Yes | Yes |
| GiftAssist (donor covers fees) | -- | -- (tips model) | Yes | -- (no fees) |
| Collection Rate Metrics | Yes | -- | -- | -- |

---

## Event Management

| Feature | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|:---:|:---:|:---:|:---:|
| Event Details (name, dates, etc.) | Yes | Yes | Yes | Yes |
| Fundraising Goal + Progress | Yes | Yes | Yes | Yes |
| Ticketing | -- | Yes (unlimited types, promo codes) | Yes | Yes |
| Branded PDF Tickets | -- | Yes | -- | Yes (e-tickets) |
| Guest Seating Management | Yes (table assignment) | -- | Yes | -- |
| Setup Checklist / Wizard | Yes (5-step guided) | -- | -- | -- |
| Publish Guardrails | Yes (warnings) | -- | -- | -- |
| Draft / Published / Archived Lifecycle | Yes | -- | -- | -- |
| Public Shareable URL | Yes | Yes | Yes | Yes |
| Timezone Selection | Yes | Yes | Yes | Yes |
| Terms & Conditions | Yes (customizable) | -- | -- | -- |
| Self-Service Kiosks | -- | -- | Yes | -- |

---

## Reporting & Analytics

| Feature | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|:---:|:---:|:---:|:---:|
| Real-Time Dashboard | Yes (KPIs + charts) | Yes | Yes | Yes |
| Total Raised vs. Goal | Yes | Yes | Yes | Yes |
| Sell-Through Rate | Yes | -- | -- | -- |
| FMV Recovery Rate | Yes | -- | -- | -- |
| Average Bid / Bids Per Item | Yes | -- | -- | -- |
| Bid Activity Timeline Chart | Yes (bar chart) | -- | -- | -- |
| Revenue by Category Chart | Yes (doughnut) | -- | -- | -- |
| Payment Status Chart | Yes (pie) | -- | -- | -- |
| Collection KPIs | Yes (collected/terminal/outstanding) | -- | -- | -- |
| Winner & Payment Ledger | Yes | Yes | Yes | Yes |
| Donor Receipt Export | Yes (CSV) | Yes | Yes | Yes (auto) |
| Item Performance Export | Yes (CSV) | Yes | Yes | Yes |
| Full JSON Data Export | Yes | -- | -- | -- |
| Custom Reports | -- | Yes (Plus tier) | Yes | -- |
| Google Analytics | -- | Yes | -- | -- |
| End-of-Year Statements | -- | Yes | Yes | -- |
| Email Analytics | -- | Yes | -- | Yes |

---

## Communication & Notifications

| Feature | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|:---:|:---:|:---:|:---:|
| Email Campaigns | -- (config only) | Yes (WYSIWYG + drag-and-drop) | Yes (templates) | Yes (drag-and-drop) |
| SMS / Text Messaging | -- (config only) | Yes (Plus tier) | Yes | -- |
| Push Notifications | -- | -- | Yes (mobile app) | -- |
| Automated Outbid Alerts | -- | Yes | Yes | Yes (email) |
| Automated Win Alerts | -- | Yes | Yes | Yes |
| Text-to-Donate | -- | Yes (keyword to 53-555) | Yes | -- |
| Direct Mail (physical) | -- | Yes (Plus) | -- | Yes (Donor Mail) |
| Unlimited Email Sends | -- | Yes | -- | Yes |

---

## Mobile Experience

| Feature | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|:---:|:---:|:---:|:---:|
| Dedicated Mobile App | -- | Yes (iOS/Android) | Yes (iOS/Android) | -- |
| Mobile-Responsive Web | Yes | Yes | Yes | Yes |
| Mobile Bidding | -- (operator tablet) | Yes (browser) | Yes (app + browser) | Yes (browser) |
| Mobile Check-In | -- | Yes (app) | Yes (app) | Yes (QR) |
| Mobile Tap to Pay | -- | Yes | -- | Yes (iOS) |
| Offline Functionality | Yes (full offline) | -- | Yes (app) | -- |

---

## Integrations

| Feature | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|:---:|:---:|:---:|:---:|
| Claude AI (descriptions) | Yes | -- | -- | -- |
| Salesforce | -- | Yes | Yes | Via Zapier |
| Bloomerang CRM | -- | Yes | Yes (native) | -- |
| HubSpot | -- | Yes | -- | Via Zapier |
| Mailchimp | -- | Yes | Yes | Via Zapier |
| QuickBooks | -- | Yes (native) | -- | Via Zapier |
| Zapier | -- | Yes | Yes | Yes (limited) |
| Open API | -- | Yes | -- | -- |
| Facebook/Meta | -- | Yes | -- | -- |
| Slack | -- | Yes | -- | -- |
| Webhooks | -- | -- | Yes | -- |

---

## Customization & Branding

| Feature | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|:---:|:---:|:---:|:---:|
| Logo & Colors | -- (PrimeVue Aura theme) | Yes | Yes | Yes |
| Custom Domain | Self-hosted (any domain) | Yes (Premium tier) | -- | -- |
| White-Label / Remove Branding | Yes (self-hosted) | Yes (Pro/Plus) | -- | -- |
| Branded Receipts | -- | Yes (Pro/Plus) | -- | -- |
| Custom URL Slugs | -- | Yes | -- | -- |
| Embeddable Widgets | -- | Yes | -- | -- |
| Video Embeds | -- | Yes | -- | -- |

---

## Pricing Comparison

| | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|---|---|---|---|
| **Monthly Cost** | $0 (self-hosted) | $0 (w/ tips) or $29+/mo | $259/mo (auctions) | $0 |
| **Transaction Fees** | None (no processing) | 0% w/ tips; 2.9%+$0.30 w/o | 3.95% + $0.30 | 0% |
| **Platform Fees** | None | 0% w/ tips; 3% w/o | Included in monthly | 0% |
| **Cost on $10K raised** | $0 + hosting | $0 (tips) or ~$600 | ~$650 + $259/mo | $0 |

---

## Unique Differentiators

### Neon Auctions
- **AI-powered item descriptions** (Claude API integration) -- no competitor offers this
- **Zero infrastructure** -- runs entirely in the browser, no backend needed
- **Full offline capability** -- works without internet
- **Operator-centric paddle auction** model purpose-built for live galas
- **Complete data sovereignty** -- all data stays in browser, no third-party storage
- **Self-hosted on any domain** -- true white-label with zero branding
- **Deep auction-specific analytics** -- sell-through rate, FMV recovery, collection KPIs, bid activity charts
- **Payment terminal workflow** -- send-to-terminal / confirm / cancel flow for physical card readers
- **Guided setup wizard** with publish guardrails and validation warnings
- **Item duplication, batch entry, and custom item codes** for fast catalog setup
- **Top bid cancellation** with automatic leader recalculation
- **No vendor lock-in** -- JSON export of all data at any time

### GiveButter
- **Tip-funded free model** (92% of donors tip; org keeps 100%)
- **Broadest payment methods** (Venmo, Cash App, PayPal, Apple Pay, Google Pay, ACH, DAFs)
- **Full all-in-one platform** (donations, events, auctions, CRM, email, SMS, P2P)
- **Proxy/auto-bidding** for unattended silent auctions
- **Magic Migration** tool for switching from other platforms
- **DonorSearch wealth screening** built-in
- **2.5% APY wallet** for held funds

### QGiv (Bloomerang)
- **Most sophisticated auction app** (swipe-to-bid, push notifications, kiosks)
- **Built-in Fund-a-Need / Paddle Raise** (only platform with this)
- **Dedicated iOS/Android bidder app** with offline support
- **Self-service kiosks** for event check-in and bidding
- **Guest seating management** tools
- **Native Bloomerang CRM** -- deepest nonprofit CRM integration
- **GiftAssist** donor-covers-fees model

### Zeffy
- **Only truly 100% free platform** -- no fees, no tiers, no gotchas
- **Frictionless bidder experience** -- no sign-up required
- **Automatic winner charging** at auction close
- **Built-in online store** with inventory and discount codes
- **Raffle/lottery management** integrated
- **Membership system** with digital cards and auto-renewal
- **Donor Mail** (physical letters) built-in
- **100,000+ organizations**, $2B+ processed

---

## Competitive Positioning Summary

| Strength | **Neon Auctions** | **GiveButter** | **QGiv** | **Zeffy** |
|---|---|---|---|---|
| **Best For** | Live paddle auction galas with single operator | All-in-one fundraising with modern UX | High-value sophisticated auction events | Budget-conscious orgs needing functional auctions |
| **Auction Depth** | Deep (operator model) | Moderate | Deepest (dedicated app) | Basic |
| **Platform Breadth** | Auction-only | Full suite | Full suite | Full suite |
| **Cost** | Free (self-hosted) | Free (tip model) | $259+/mo + fees | Free (tip model) |
| **Technical Barrier** | Moderate (needs hosting) | None | None | None |
| **Data Control** | Complete (local) | Vendor-managed | Vendor-managed | Vendor-managed |
| **Scalability** | Limited (~500 items) | Unlimited | Unlimited | Unlimited |
| **Self-Service Bidding** | No (operator-driven) | Yes | Yes | Yes |
