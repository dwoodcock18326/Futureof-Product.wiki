# Arts People Vibe-Coding Roadmap

## Context

Arts People is a legacy ticketing, patron management, and box office platform serving nonprofit performing arts organizations. The app runs on a PHP backend with URLs like `arts-people.com/index.php?actions=42&p=115` and Angular-based admin pages at `arts-people.com/admin/app/#/...`. The UI is dated — form-heavy layouts, minimal responsiveness, and workflows that frequently require support team intervention on behalf of customers. Neon Pay is the integrated payment processor, with in-person terminal/chip reader support currently in development.

This roadmap is informed by **317 open UserVoice suggestions** in the Arts People forum (946000), cross-referenced with the broader Neon CRM feedback (3,100+ open suggestions where many relate to shared infrastructure like events, forms, and payments), and Pendo page instrumentation across 54+ Arts People pages. The roadmap prioritizes work that dev teams can "vibe-code" — meaning projects where AI-assisted development can move fast because the problem space is well-defined, the UX patterns are common, and the backend logic is straightforward.

---

## Phase 1: Reduce Support Dependency (Months 1-3)
*Goal: Eliminate the top reasons customers call support to do things they should be able to do themselves.*

### 1.1 — Patron Self-Service Ticket Exchange Portal
**Supporter signal:** Exchange Shows (25), subscriber ticket exchange (2), restore different exchange fees (3), wheelchair exchanges (3), exchange policy controls (4) = ~37 combined supporters across 5+ requests
**Pages affected:** Box Office Sales (`actions=42&p=115`), public ticket exchange page

Right now, ticket exchanges are one of the heaviest support burdens. Patrons cannot exchange their own tickets between shows without calling the box office. The current exchange workflow lives entirely in the admin-side box office screen where staff must look up the patron, find the original order, cancel seats, and rebook — a multi-step process that ties up phone lines on show days. Building a patron-facing exchange portal (accessible from the patron's online account) where they can select their existing tickets, see available performances, and complete the swap would dramatically cut inbound support volume. The system should enforce configurable rules: exchange fees, same-price-or-higher restrictions, blackout dates, and whether to send confirmation emails. This is high-value vibe-coding territory because the seat availability logic already exists in the box office module — it just needs a patron-facing UI wrapper.

### 1.2 — Patron Ticket History & Order Dashboard
**Supporter signal:** 49 supporters (2nd highest Arts People request), patron account history (2)

Patrons currently have no way to view their past ticket purchases online. Every time someone needs to confirm a booking, check a seat assignment, or reprint a ticket, they contact support. A simple order history page in the patron portal showing past and upcoming events, seat assignments, ticket PDFs, and donation receipts would be one of the highest-impact self-service features possible. This is ideal for vibe-coding: it's a read-only view pulling from existing order/purchase data, with straightforward table and card layouts. The Order Details page (`admin/orderdetails/index/purchase_id/...`) already has the data model — this is about exposing it patron-side.

### 1.3 — Streamlined Check-In & Volunteer Ticket Scanning
**Supporter signal:** Streamlined Check-in (31), Volunteer ticket scanning (32), QR codes (1), Add will call name to check-in (7) = 71 combined supporters

Check-in at the door is a pain point that generates support tickets and delays. The current check-in page (`admin/checkin`) and ticket scanner (`admin/scanner`) need modernization: faster search, clearer will-call name display, and the ability for volunteers (not just staff) to scan tickets via a mobile-friendly interface. Switching from barcodes to QR codes would speed door entry. This is a contained, well-scoped project — the data (attendee lists, ticket validity) already exists, it just needs a better mobile-first UI and a volunteer-permission tier that doesn't require full admin access.

---

## Phase 2: Box Office & Sales Modernization (Months 3-6)
*Goal: Make the daily box office workflow faster and less error-prone, especially as Neon Pay terminals come online.*

### 2.1 — Box Office Sales Screen Redesign
**Supporter signal:** Prevent show from box office sale (34), login verification removal (26), show name for publication on screen (1), collapsible flex pass lists (3), HTML cleanup (2) = 66 combined
**Page:** `index.php?actions=42&p=115` (Box Office Sales), `index.php?actions=8&p=310` (Door Sales)

The box office sales screen (visible in the screenshots) is the most-used page in Arts People and it shows its age. The patron lookup is on the left, show/seat selection on the right, with no responsive layout and dense form fields. With Neon Pay chip readers coming online, this screen needs to support a fluid POS-like flow: patron lookup → show selection → seat picking → payment (card tap/insert) → ticket print/email, all without page reloads. Key improvements: ability to prevent specific shows from appearing in box office (34 supporters), removing the disruptive login re-verification (26 supporters), and cleaning up stray HTML artifacts. This is the centerpiece of the Arts People experience and modernizing it will have outsized impact on daily operations. Vibe-coding works here because POS patterns are well-established — the challenge is working within the existing PHP/jQuery architecture or progressively migrating to a SPA panel.

### 2.2 — Neon Pay Terminal Integration for In-Person Sales
**Supporter signal:** Credit card swipers for tablets/mobile (209 supporters cross-product), update credit card reader (1)
**Context:** Terminal/chip reader work is already in progress

This is already underway but deserves roadmap placement because it's the bridge between the box office redesign and real-world usability. The integration needs to support: tap-to-pay, chip insert, and contactless payments through the redesigned box office flow. A test/dummy card mode (143 cross-product supporters) should be included so theaters can train staff without processing real transactions. The terminal SDK integration is well-suited to vibe-coding since Neon Pay already has API documentation and the payment flow is a standard request/response pattern.

### 2.3 — Door Sales & Day-Of Operations
**Supporter signal:** Door Sales (2), Day tickets for festivals (1), registration close time on day of event (related cross-product: 74 supporters)
**Page:** `index.php?actions=10025&p=311` (Door Sales 2)

Door sales need a simplified, speed-optimized interface for day-of-show operations. Currently it's a separate page from box office sales with its own patron entry flow. Consolidating or streamlining this into a quick-sale mode — patron name or "walk-up anonymous", select seats, tap card, done — would save minutes per transaction during the pre-show rush. Festival and multi-day event support is a natural extension.

---

## Phase 3: Ticketing Features & Flexibility (Months 4-7)
*Goal: Give theaters the ticket type and pricing flexibility they need without custom workarounds.*

### 3.1 — Ticket Type Limits & Access Controls
**Supporter signal:** Ticket Limits on Ticket Types New Events (25), Ticket Limits Next Gen (16), Hiding ticket sales (14), Ticket Access Code (3), Improve Restricted Access (4) = 62 combined

Theaters need per-ticket-type quantity limits (e.g., max 50 student tickets per performance), the ability to hide certain ticket types until a code is entered, and time-based visibility rules. These are all configuration-level features that don't require new data models — they add constraint fields to existing ticket type setup. This is classic vibe-coding: well-defined business rules, existing data structures, and UI that's mostly form fields and validation logic.

### 3.2 — Raffle Tickets & Add-Ons
**Supporter signal:** Raffle tickets (32), Ticket Add-Ons (2), Add-On Ticket Pricing (2) = 36 combined

Nonprofits frequently run raffles alongside performances and currently have no native way to sell raffle tickets through Arts People. They also want add-on items (parking, dinner, program book) attached to ticket purchases. Both features extend the existing cart/order model with a non-seated item type. Raffle tickets in particular are high-value for nonprofit fundraising events and the implementation is straightforward: a ticket type that doesn't require a seat, with quantity tracking and a drawing/winner mechanism.

### 3.3 — Subscription & Season Package Improvements
**Supporter signal:** Subscriptions (8), rolling expiration (3), custom questions on subscription (5), subscription package on tickets (3), mobile full season fix (1), alternate plans (1), performance series restrictions (2) = 23 combined
**Pages:** `admin/seasons`, Subscription Seat Map, Subscription Rollover/Sales reports

Season subscriptions are core to performing arts organizations but the current system has gaps: no rolling expiration dates, no custom checkout questions, and broken mobile flows where patrons must manually check all concerts even after selecting a full season. Fixing these and adding flexibility for choose-your-own subscription packages would modernize a critical revenue stream.

---

## Phase 4: Communications & Automation (Months 5-8)
*Goal: Reduce manual email work and enable automated patron communications.*

### 4.1 — Automatic Post-Performance Emails
**Supporter signal:** 76 supporters (#1 Arts People request), post-show email for attendees (1) = 77 combined

This is the single highest-voted Arts People feature request. Theaters want to automatically email patrons after a performance — thank you notes, surveys, donation asks, or next-show promotions. Currently there is no trigger-based email system tied to performance dates. The implementation requires: a cron/scheduler that fires after a performance's end time, a template system with patron and show tokens, and attendance-aware targeting (only email people who actually attended, not no-shows). This is excellent vibe-coding work: the email infrastructure exists in the platform, the patron-performance attendance data exists in check-in records, and the template/token pattern is established.

### 4.2 — Abandoned Cart Recovery
**Supporter signal:** 8 supporters

Patrons who add tickets to their cart but don't complete purchase represent lost revenue. An automated abandoned cart email (sent 1-2 hours after cart abandonment) with a link back to complete the purchase is a proven e-commerce pattern. The cart data already exists server-side; this feature adds a scheduled job to detect stale carts and trigger an email. Simple, high-ROI, and well-suited to AI-assisted development.

### 4.3 — Marketing List Auto-Population
**Supporter signal:** Add to Marketing List Automatically with Sale (6), show publication date honoring (6)
**Page:** Marketing lists page (`actions=3&p=116`)

Currently, staff must manually add buyers to marketing lists. Auto-populating lists based on purchase behavior (bought tickets to Show X → add to Show X marketing list) eliminates a tedious manual step and ensures communications reach the right audience. The marketing list infrastructure exists; this adds trigger rules.

---

## Phase 5: Reporting & Analytics Modernization (Months 6-9)
*Goal: Make reporting self-service so theaters stop asking support to pull data for them.*

### 5.1 — Cross-Show Patron Activity Reports
**Supporter signal:** Reports Comparing Patron Activity Across Shows (10), LYBUNT/SYBUNT reports (3), Last Activity for Household (1), last online login date (1) = 15 combined
**Pages:** Report Builder (`admin/app/#/reportbuilder`), Standard Reports (`admin/app/#/reports/standard`), 30+ standard report pages

The existing report builder and 30+ standard reports cover individual shows well but fail at cross-show analysis. Theaters want to know: which patrons attended Show A but not Show B? Who bought last year but not this year (LYBUNT)? What's a patron's lifetime value across all shows? These are SQL queries against existing data but currently require support team intervention or manual Excel work. Adding cross-show comparison as a report type — with patron overlap/falloff visualization — would be a significant analytics upgrade. The report builder Angular app at `admin/app/#/reportbuilder` is the right place to extend.

### 5.2 — Donation & Revenue Dashboard Improvements
**Supporter signal:** Related cross-product requests for reporting fields (297), campaign detail reports (120), household reports (116)
**Page:** `admin/dashboard`

The dashboard page needs widgets that surface key metrics at a glance: today's sales, week-over-week trends, upcoming performance fill rates, and donation totals. Currently the dashboard exists but lacks the real-time, actionable data that would prevent staff from running reports just to answer basic questions.

---

## Phase 6: Platform & UX Foundation (Months 7-12)
*Goal: Address the underlying UX debt that makes everything else harder.*

### 6.1 — Mobile-Responsive Admin Interface
**Supporter signal:** Mobile site effectiveness (1), help low visibility patrons (2), credit card swipers for tablets (209 cross-product)

The admin interface (visible in screenshots) is desktop-only with fixed-width layouts. As Neon Pay terminals bring tablets into the box office, the admin UI must work on smaller screens. This is a large effort but can be done incrementally — starting with the box office sales screen (Phase 2.1), then check-in, then reports. A responsive CSS layer or progressive migration to a component framework would pay dividends across every other roadmap item.

### 6.2 — Patron-Facing Public Pages Refresh
**Supporter signal:** Sexier Event Registration Forms (167 cross-product), form themes/image sizes (120), WYSIWYG (86), conditional forms (182 cross-product)
**Page:** Public Pages (`admin/app4/#/publicpages`)

The patron-facing ticket purchase and event pages need a modern, accessible design. Current forms are functional but aesthetically dated, which hurts conversion rates. A theme system with responsive layouts, better imagery support, and conditional field logic would bring the public-facing experience up to modern e-commerce standards. This benefits from the existing Public Pages admin tool but needs significant frontend work.

### 6.3 — Neon CRM Data Sync & Integration
**Supporter signal:** Tickets pushed to NeonCRM (8), Improve Eventbrite data share (1)

Arts People and Neon CRM are sibling products but patron data doesn't flow seamlessly between them. Ensuring that ticket purchases, donations, and attendance data sync to CRM records (and vice versa) eliminates duplicate data entry and gives organizations a unified view of their constituents. This is integration plumbing — API calls between existing systems — but it's foundational for organizations using both products.

---

## Summary Priority Matrix

| Phase | Theme | Timeline | Key Metric | Vibe-Code Fit |
|-------|-------|----------|------------|---------------|
| 1.1 | Ticket Exchange Portal | Month 1-2 | Support ticket reduction | High — existing logic, new UI |
| 1.2 | Patron Ticket History | Month 1-2 | Support ticket reduction | Very High — read-only views |
| 1.3 | Check-in & Scanning | Month 2-3 | Door speed, volunteer enablement | High — mobile UI + permissions |
| 2.1 | Box Office Redesign | Month 3-5 | Staff efficiency | Medium — complex existing page |
| 2.2 | Neon Pay Terminals | Month 3-5 | Payment modernization | High — API integration |
| 2.3 | Door Sales Streamline | Month 5-6 | Day-of speed | High — simplified flow |
| 3.1 | Ticket Limits & Access | Month 4-5 | Feature gap closure | Very High — config fields |
| 3.2 | Raffle & Add-Ons | Month 5-6 | Revenue per event | High — new item type |
| 3.3 | Subscription Fixes | Month 6-7 | Subscriber retention | Medium — multiple touch points |
| 4.1 | Post-Performance Emails | Month 5-6 | Patron engagement | Very High — cron + templates |
| 4.2 | Abandoned Cart | Month 6-7 | Revenue recovery | Very High — standard pattern |
| 4.3 | Marketing Auto-Lists | Month 7-8 | Staff time savings | High — trigger rules |
| 5.1 | Cross-Show Reports | Month 6-8 | Analytics self-service | Medium — report builder extension |
| 5.2 | Dashboard Widgets | Month 8-9 | At-a-glance insights | High — widget components |
| 6.1 | Mobile Responsive | Month 7-12 | Tablet/mobile usability | Medium — incremental CSS |
| 6.2 | Public Pages Refresh | Month 9-12 | Patron conversion rates | Medium — frontend heavy |
| 6.3 | CRM Sync | Month 10-12 | Data unification | High — API plumbing |

---

## Verification / How to Validate

- **Phase 1 items:** Measure support ticket volume for exchanges, order lookups, and check-in issues before/after launch
- **Phase 2 items:** Time box office transactions end-to-end; measure terminal payment success rates
- **Phase 3 items:** Count theaters using ticket limits, raffle tickets, and subscription features post-launch
- **Phase 4 items:** Track automated email sends, abandoned cart recovery revenue, and marketing list growth
- **Phase 5 items:** Monitor report builder usage and support requests for custom data pulls
- **Phase 6 items:** Track mobile/tablet session share and patron-facing conversion rates
