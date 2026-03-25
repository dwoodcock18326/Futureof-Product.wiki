# Arts People — Problem Queue

> **Last updated:** 2026-03-25
> **Source:** UserVoice Forum 946000 (Arts People only — 319 open suggestions)
> **Owners:** PM + PO
> **Re-rank cadence:** Weekly (30 min)
> **Sorted by:** RICE Score (descending)

---

## RICE Scoring Reference

| Factor | Scale | Notes |
|--------|-------|-------|
| **R (Reach)** | Raw number | UserVoice supporters. Add support ticket volume + Pendo data when available. |
| **I (Impact)** | 3 / 2 / 1 / 0.25 | 3=Unblocks workflow they can't do, 2=Major pain reduction, 1=Quality of life, 0.25=Polish |
| **C (Confidence)** | 100% / 80% / 50% / 20% | 100%=Direct user evidence, 80%=Strong indirect, 50%=Gut feel, 20%=Speculation |
| **E (Effort)** | 0.5 / 2 / 5 | S=0.5 (DOGML/XML-only, AI vibe-codes), M=2 (XML+PHP or config), L=5 (schema/architecture/integration) |
| **Score** | (R × I × C) / E | Higher = do first |

### Sizing Guide for Arts People

- **S (E=0.5):** Adding/modifying DOGML page XML, adding dogs to pages, changing labels/tokens/show_if conditions, adding display fields from existing tables, reordering layouts. No PHP changes.
- **M (E=2):** New system email templates needing PHP handlers, dropdown queries needing new SQL views, UI changes that touch PHP action processing, minor config additions.
- **L (E=5):** New database tables, new external integrations, architectural changes (merging features), conditional logic engines, payment system work.

---

## Active Queue

### Tier 1: Quick Wins — S-sized, High Reach (PM + AI ships these)

| # | RICE | Problem | UV ID | Supporters | I | C | E | Status |
|---|------|---------|-------|------------|---|---|---|--------|
| 1 | **1256** | No "Event Follow Up" system email — orgs can't auto-thank attendees after events | 46005859 | 314 | 2 | 100% | 0.5 | Queued |
| 2 | **1004** | No soft credits list on Donations page — fundraisers can't see soft credit history alongside donations | 45537454 | 251 | 2 | 100% | 0.5 | Queued |
| 3 | **748** | Can't easily email all event attendees from Event Registration screen | 46452697 | 187 | 2 | 100% | 0.5 | Queued |
| 4 | **716** | No filter/tag for donor-covered fees — can't separate fee recovery from true donations in reports | 45593653 | 179 | 2 | 100% | 0.5 | Queued |
| 5 | **680** | Unsubscribe is all-or-nothing — donors can't opt out of specific email types | 45931801 | 170 | 2 | 100% | 0.5 | Queued |
| 6 | **576** | No dummy/test card number — admins can't test transaction flows without real money | 45537568 | 144 | 2 | 100% | 0.5 | Queued |
| 7 | **556** | Event registration tokens missing from custom emails — can't personalize event comms with session/attendee details | 45665155 | 139 | 2 | 100% | 0.5 | Queued |
| 8 | **520** | Event reg says "closed" when it hasn't opened yet — confuses constituents | 46093180 | 130 | 2 | 100% | 0.5 | Queued |
| 9 | **480** | Campaign Detail has no quick report — admins manually build reports per campaign | 45659347 | 120 | 2 | 100% | 0.5 | Queued |
| 10 | **480** | Form theme image sizes not published — admins waste time guessing dimensions | 45656107 | 120 | 2 | 100% | 0.5 | Queued |
| 11 | **388** | Volunteer approval sends no confirmation email — volunteers don't know status changed | 45537433 | 97 | 2 | 100% | 0.5 | Queued |
| 12 | **384** | No "Add to Calendar" for event registrants — can't add events to Outlook/Google | 46327480 | 96 | 2 | 100% | 0.5 | Queued |
| 13 | **356** | Donor Note token doesn't exist — can't include donor notes in acknowledgement emails | 48567902 | 89 | 2 | 100% | 0.5 | Queued |
| 14 | **348** | Generosity Indicator not optional — takes Account Page real estate, can't hide/move | 48153281 | 87 | 2 | 100% | 0.5 | Queued |
| 15 | **344** | System Email versions require copy/recreate — can't edit existing version | 45537724 | 86 | 2 | 100% | 0.5 | Queued |
| 16 | **268** | Custom fields guide missing — no simple reference for where fields appear in forms/reports | 45675322 | 67 | 2 | 100% | 0.5 | Queued |
| 17 | **264** | Can't see donor list by clicking donor count on campaign page | 45675538 | 66 | 2 | 100% | 0.5 | Queued |
| 18 | **260** | Can't see if event is full on event page — attendees discover at checkout | 45629044 | 65 | 2 | 100% | 0.5 | Queued |
| 19 | **248** | Add tokens to email subject lines | 45537418 | 62 | 2 | 100% | 0.5 | Queued |
| 20 | **248** | Bulk update event status — must update one at a time | 45655612 | 62 | 2 | 100% | 0.5 | Queued |
| 21 | **240** | Customize "Get Tickets" button text on Next Gen Events | 48903164 | 60 | 2 | 100% | 0.5 | Queued |
| 22 | **240** | Waitlist placement confirmation — registrants don't get confirmation when waitlisted | 45629065 | 60 | 2 | 100% | 0.5 | Queued |

### Tier 2: Medium Effort — M-sized (PM + Dev)

| # | RICE | Problem | UV ID | Supporters | I | C | E | Status |
|---|------|---------|-------|------------|---|---|---|--------|
| 23 | **544** | Can't customize system emails/letters before sending — must create multiple versions for conditions | 45633973 | 544 | 2 | 100% | 2 | Queued |
| 24 | **454** | Attendees can't receive registration confirmation email — only registrant gets it | 45537478 | 227 | 2 | 100% | 2 | Queued |
| 25 | **420** | All tokens not available on all system emails — arbitrary limitations per email type | 45669907 | 210 | 2 | 100% | 2 | Queued |
| 26 | **289** | System email receipts not attached/linked in transaction emails | 46218931 | 289 | 2 | 100% | 2 | Queued |
| 27 | **274** | Resend campaign emails to non-openers — basic email marketing feature missing | 45537550 | 137 | 2 | 100% | 2 | Queued |
| 28 | **258** | Resending system emails stuck on original (misspelled) email address | 45537451 | 129 | 2 | 100% | 2 | Queued |
| 29 | **249** | Connect event communications to event page — comms management disconnected from event setup | 45537505 | 249 | 2 | 80% | 2 | Queued |
| 30 | **236** | PDF receipt link in system emails | 45537643 | 233 | 2 | 100% | 2 | Queued |
| 31 | **236** | Consolidated Household Report — currently must pull separate reports for memberships, donations, pledges, soft credits | 45537712 | 118 | 2 | 100% | 2 | Queued |
| 32 | **216** | Account/custom fields not on Event Attendee page — forces duplicate fields | 45577438 | 108 | 2 | 100% | 2 | Queued |
| 33 | **212** | Event reg duplicate prevention checks registrant not attendee — attendees get double-booked | 45549880 | 106 | 2 | 100% | 2 | Queued |
| 34 | **166** | Event payment installments — can't split event fees across payments | 47210570 | 83 | 2 | 100% | 2 | Queued |
| 35 | **164** | Customize emails by session — same email for all sessions, can't differentiate | 45658963 | 82 | 2 | 100% | 2 | Queued |
| 36 | **160** | Send different email types to different ticket types | 45752986 | 80 | 2 | 100% | 2 | Queued |
| 37 | **160** | Transferring event registrations between attendees/events | 45671710 | 80 | 2 | 100% | 2 | Queued |
| 38 | **156** | Calendar feature for events — no visual calendar view | 45624472 | 78 | 2 | 100% | 2 | Queued |
| 39 | **152** | Auto-send emails after performances (post-show follow-up) | 46338622 | 76 | 2 | 100% | 2 | Queued |
| 40 | **152** | Auto-generate receipts for ALL transaction types (memberships, events, etc) — currently only some | 45658192 | 76 | 2 | 100% | 2 | Queued |
| 41 | **148** | Constituent event cancellation self-service — registrants can't cancel online | 46259056 | 74 | 2 | 100% | 2 | Queued |
| 42 | **148** | Event registration close time on day of event — can only close by date, not time | 45537559 | 74 | 2 | 100% | 2 | Queued |
| 43 | **142** | Invoice creation option — can't generate invoices from CRM | 45593671 | 71 | 2 | 100% | 2 | Queued |
| 44 | **140** | Simplify duplicate merging process — too many steps, confusing | 45748693 | 70 | 2 | 100% | 2 | Queued |
| 45 | **140** | Pull membership info in event reports — can't cross-reference member status with event attendance | 45659443 | 70 | 2 | 100% | 2 | Queued |
| 46 | **138** | Embeddable forms — can't embed forms directly on external websites | 45732205 | 69 | 2 | 100% | 2 | Queued |
| 47 | **128** | Bulk donation updates via Import Manager | 46416334 | 64 | 2 | 100% | 2 | Queued |
| 48 | **128** | Auto-send payment link when moved from waitlist to active registration | 46238092 | 64 | 2 | 100% | 2 | Queued |

### Tier 3: Heavy Lift — L-sized (Dev-led)

| # | RICE | Problem | UV ID | Supporters | I | C | E | Status |
|---|------|---------|-------|------------|---|---|---|--------|
| 49 | **120** | Missing reporting fields across all reports — key fields not available everywhere | 45572449 + 45690136 | 486 combined | 2 | 100% | 5 | Queued |
| 50 | **76** | Merge Forms and Surveys into single tool — confusing separation | 45593764 | 191 | 2 | 100% | 5 | Queued |
| 51 | **73** | Conditional forms / branching logic — can't show/hide questions based on answers | 49045418 + 46613422 | 275 combined | 2 | 100% | 5 | Queued |
| 52 | **67** | Event Registration Forms UX overhaul — not as polished as Donation/Membership forms | 45757906 | 167 | 2 | 80% | 5 | Queued |
| 53 | **55** | SMS/text communications — can't reach constituents via text | 45650575 | 138 | 2 | 100% | 5 | Queued |
| 54 | **54** | Customizable forms for Next Gen Events — themes, enhancements, exit pages | 48650147 | 135 | 2 | 100% | 5 | Queued |
| 55 | **42** | Mobile credit card swiper support for tablets/phones at events | 45647074 | 210 | 2 | 100% | 5 | Queued |
| 56 | **36** | Gift Membership Form — auto-create account + membership for gift recipients | 45537463 | 91 | 2 | 100% | 5 | Queued |
| 57 | **34** | Multi-day events not supported in New Events — forced back to Legacy | 47519528 | 85 | 2 | 100% | 5 | Queued |
| 58 | **34** | Volunteer registration forms can't be customized per project | 45566239 | 85 | 2 | 100% | 5 | Queued |
| 59 | **28** | New events: waiver support | 47392970 | 70 | 2 | 100% | 5 | Queued |
| 60 | **27** | Zoom integration | 45660040 | 67 | 2 | 100% | 5 | Queued |

---

## Queue Summary

| Tier | Size | Count | Who Ships It | Velocity Target |
|------|------|-------|--------------|-----------------|
| **Tier 1** | S | 22 | PM + AI | 3-5 per week → cleared in ~5 weeks |
| **Tier 2** | M | 26 | PM + Dev | 1-2 per week |
| **Tier 3** | L | 12 | Dev-led | 1 every 1-2 weeks |

---

## Themes

| Theme | Top Items | Combined Reach | Takeaway |
|-------|-----------|----------------|----------|
| **Email & Communications** | #1, 5, 7, 19, 23, 24, 25, 27, 28 | 1,700+ | System emails are the #1 pain area. Rigid templates, missing tokens, can't personalize or target. Many are S-sized. |
| **Event Registration** | #3, 8, 12, 18, 22, 33, 37, 41, 42 | 900+ | Event reg has accumulated friction across the workflow — confirmation, waitlist, cancellation, duplicate prevention. |
| **Reporting & Data** | #2, 4, 9, 17, 31, 49 | 900+ | Users can't find the data they need where they expect it. Soft credits, donor-covered fees, campaign details, household view. |
| **Forms & Customization** | #10, 14, 15, 16, 21 | 430+ | Forms and UI need more flexibility — image sizes, editable versions, optional widgets, customizable text. |
| **Payments & Transactions** | #6, 34, 40, 43, 55 | 450+ | Gaps in payment workflows — testing, installments, auto-receipts, invoicing, mobile. |

---

## How to Use This Queue

### PM + AI Workflow
1. Start at #1. Open Claude Code.
2. *"Build queue item #1: We need an Event Follow Up system email option. UserVoice #46005859 has 314 supporters requesting it. Search the codebase for how system emails are defined and add a new Event Follow Up email type following the same pattern."*
3. AI writes the feature brief, you review. Adjust Impact if needed. Say "Go."
4. AI builds, creates PR. Tag a dev for review.
5. Move to #2.

### Weekly Re-rank (PM + PO, 30 min)
1. Check UserVoice for new Arts People suggestions (forum 946000) or supporter count changes
2. Check support ticket themes
3. Add new problems, re-score RICE
4. Move shipped items to Completed
5. Identify next 3-5 items

### Dev Review Priority
Devs should prioritize reviewing PM's S-sized PRs first — the PM is blocked until review happens. A 24-hour review SLA keeps the pipeline moving.

---

## Completed

| # | Problem | RICE | Shipped | PR |
|---|---------|------|---------|----|
| — | *(none yet)* | — | — | — |

---

## Parking Lot

| Problem | Source | Notes | Added |
|---------|--------|-------|-------|
| *(unscored items, needs-research items, blocked items go here)* | | | |

---

## Assumptions

**All data is from the Arts People UserVoice forum (ID 946000).** The previous version of this queue incorrectly pulled from all product forums.

**Impact scores are estimates.** PM and PO should adjust based on:
- Customer tier (if top-revenue orgs are asking, Impact goes up)
- Support burden (if it generates tickets, Impact goes up)
- Strategic alignment (if it supports a current initiative, Impact goes up)

**Sizing is based on the DOGML architecture:**
- S = changes that can be made in DOGML XML page definitions only
- M = changes needing XML + PHP action handlers or new SQL
- L = schema changes, new subsystems, external integrations

**Some items may be mis-sized.** The AI estimated based on the request title and description. Devs should flag if something labeled S actually requires PHP changes (bump to M) or schema changes (bump to L).
