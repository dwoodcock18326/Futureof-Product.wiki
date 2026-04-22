# How do I set up early bird ticketing in Next Gen Events?

**Audience:** Organization Admin, Event Staff
**Last updated:** 2026-04-22

---

## Summary

Early bird ticketing rewards buyers who commit before a deadline — either with a lower price or with access to a limited-quantity allocation. Next Gen Events does not ship a single feature called "early bird." Instead, you compose the behavior from two existing building blocks. Each works on its own, and they can be layered.

| Approach | Use when |
| --- | --- |
| **Early Bird ticket type** | You want a visibly distinct option on the storefront ("Early Bird — $50") or a hard cap on early-bird seats ("first 100 only"). |
| **Early Bird discount** | The underlying ticket stays the same and you just want it cheaper during a window, or you want one discount to cover several ticket types or events. |

---

## Option A — Dedicated Early Bird ticket type

Best when early-bird should look different on the storefront, or when you want a hard cap on the number of early-bird seats sold.

### Steps

1. Go to **Events** and open the event you want to edit.
2. Open the **Tickets & Fees** section.
3. Click **Add Ticket Type**. The ticket builder opens as a multi-step panel on the right.
4. **Ticket Details step** — fill in:
   - **Ticket Name** — e.g. `Early Bird`. Required.
   - **Ticket Description** — a short line shown under the ticket name on the storefront. Use it to explain the deadline, e.g. *"Available until May 15 or while supplies last."*
   - **Capacity** — the hard cap on early-bird seats (e.g. `100`). Once these sell out the ticket type is hidden automatically.
5. **Price step** — make sure the **Paid** toggle is selected, then enter the early-bird price (e.g. `50.00`) in the **Price** field.
6. **Purchase Settings step** — under **Who can purchase this ticket?** choose:
   - **Public** — anyone can buy (typical early bird).
   - **All Member Levels** — only signed-in members (for a members-only early bird).
   - **Specific Member Levels** — then pick the qualifying levels from the multiselect.
   - If you want the ticket hidden from the public storefront and sellable only by staff, tick **Hide Ticket Type**.
7. **On-sale window step** — this is where you set the early-bird cutoff:
   - **Ticket sales start** — choose **Immediately** so the early bird is available as soon as the event is published. (You can also pick a specific date/time or "X days/hours/minutes before the occurrence" if you want a delayed opening.)
   - **Ticket sales end** — choose **Specific date and time** and pick the early-bird deadline (e.g. `05/15/2026` at `11:59 PM`). This is the core early-bird cutoff.
8. **Save the ticket type.**
9. **Add a second ticket type for your regular price** (e.g. "General Admission — $75"). Two common setups:
   - Set its **Ticket sales start** to **Immediately** so both tickets sell in parallel — whichever runs out first takes itself off sale.
   - Or set its **Ticket sales start** to **Specific date and time** on the same moment early bird ends — a clean hand-off where only one ticket is visible at a time.
10. **Check capacity math.** Your event's overall capacity must be at least the sum of your ticket type capacities. If your event holds 500 and Early Bird is 100, General Admission can be up to 400.
11. **Publish the event** and run through the checks in [Verification](#verification).

### Example — first 100 at $50, then $75 until event day

| Ticket | Price | Capacity | Sales start | Sales end |
| --- | --- | --- | --- | --- |
| Early Bird | $50.00 | 100 | Immediately | Specific — 2026-05-15 at 11:59 PM |
| General Admission | $75.00 | 400 | Immediately | Immediately (runs through to event) |

Buyers see both ticket types. Early Bird disappears when either (a) 100 are sold, or (b) May 15 passes — whichever comes first.

---

## Option B — Early Bird discount (automatic price cut)

Best when the same ticket should simply be cheaper during a window, or when you want the early-bird price cut to span several ticket types or events.

### Steps

1. Go to **Pricing & Discounts** (or **Discounts** in the left nav) and click **New Discount**.
2. **Internal Name** — an admin-only label, e.g. `Spring 2026 Early Bird`. Not shown to customers.
3. **Discount activation method** — choose **Automatic** so the discount applies on its own during the window. (Pick **Code** instead if you want customers to type something like `EARLYBIRD` at checkout — a code field will appear.)
4. **Public Name** — customer-facing label shown at checkout and on receipts, e.g. `Early Bird Discount`.
5. **Public Description** — optional one-liner explaining the offer. Appears to customers on the storefront.
6. **Amount** — under **Amount off each ticket**, enter either:
   - a dollar amount in the **$** field (e.g. `25.00` for $25 off per ticket), **or**
   - a percent in the **%** field (e.g. `20.00` for 20% off).
7. **Active dates:**
   - **Starts** — choose **Immediately** (available as soon as the event is published), a relative window (e.g. **Days before the occurrence/session** = `30`), or **Specific date and time** for a hard start.
   - **Ends** — choose **Specific date and time** and pick the early-bird cutoff (e.g. `05/15/2026` at `11:59 PM`). Leave this on **Does not expire** only if you genuinely never want it to end.
8. **Scope** — choose how broadly the discount applies:
   - A single event — select the event.
   - Multiple events — pick them from the list.
   - All events, optionally filtered by category.
   - Within that, either apply to **all ticket types** or check the specific ticket types that qualify.
9. **Who can use this discount?** — set to **Public** for an open early bird, or restrict to members / specific member levels.
10. **Minimum requirements** *(optional)* — tick **Minimum purchase amount ($)** or **Minimum quantity of items** if the discount should only fire on larger carts.
11. **Usage limits** *(optional)* — a common early-bird pattern:
    - Tick **Limit total times discount can be used** and enter e.g. `200` for "first 200 buyers only."
    - Tick **Limit discount usage per customer** if you want `1 per customer` (available when the activation method is **Code**).
12. Make sure the discount is **Active**, then **Save**.
13. **Preview checkout** with a test cart and confirm the discount applies and the **Public Name** shows as the line-item label.

> When two discounts could apply to the same cart, the one that benefits the customer most wins — unless both are explicitly marked stackable.

### Example — 20% off all tickets until May 15, first 200 uses only

| Field | Value |
| --- | --- |
| Internal Name | `Spring 2026 Early Bird` |
| Discount activation method | **Automatic** |
| Public Name | `Early Bird Discount` |
| Amount off each ticket | `20` in the **%** field |
| Starts | **Immediately** |
| Ends | **Specific date and time** — 2026-05-15 at 11:59 PM |
| Scope | This event, all ticket types |
| Who can use | **Public** |
| Usage limits | **Limit total times discount can be used** — `200` |
| Active | Yes |

---

## Combining both approaches

A common pattern for fundraising galas layers three windows:

1. **Member Early Bird** ticket type — capacity `50`, sales end `2026-04-01`, **Who can purchase this ticket? → All Member Levels**. The quietest first window.
2. **Public Early Bird** ticket type — sales start **Specific** on `2026-04-02`, sales end **Specific** on `2026-05-15`, capacity `150`, **Public**.
3. **Gala Ticket** — sales start and end both **Immediately**, so it runs straight through to the event.

---

## Verification

### Storefront display
- Open the event in the public portal as a signed-out user.
- Confirm **Early Bird** shows before the cutoff and hides after.
- Test on mobile (iPhone-width viewport) — early-bird copy should not wrap awkwardly.

### Capacity exhaustion *(ticket-type approach)*
- Place test orders totalling the early-bird capacity.
- Confirm the option disappears and the regular ticket type takes over.

### Time cutoff
- Temporarily set the ticket's **Ticket sales end** (or the discount's **Ends** date) to two minutes in the future.
- Refresh the storefront after the cutoff and confirm the early-bird option is gone. (The page doesn't live-update across the boundary without a refresh.)

### Discount application
- Add a qualifying ticket to the cart.
- Confirm the line-item subtotal shows the price cut and the discount's **Public Name** appears as the label on checkout and on the receipt.

### Member restriction *(if used)*
- Sign in as a non-member — Early Bird should be hidden, or the discount should not apply.
- Sign in as a qualifying member — opposite.

---

## Troubleshooting

### Early Bird ticket type still shows after the cutoff
**Cause.** **Ticket sales end** is set to **Immediately**, which means "sell until the event itself starts" — not "stop right now."
**Fix.** Change **Ticket sales end** to **Specific date and time** and pick the exact cutoff, or pick **Days/Hours/Minutes before the occurrence** with a value like `14` days.

### Discount is not applying at checkout
**Cause.** The discount is inactive, its **Ends** date has passed, or its scope doesn't include the event/ticket type the customer is buying.
**Fix.** Confirm the discount is marked **Active**, **Ends** is still in the future, and either all ticket types are included or the ticket type you're testing is explicitly in the list. Also double-check **Who can use this discount?** against the buyer's account.

### A different (better) discount wins
**Cause.** When two discounts match, the one that benefits the customer most takes priority unless both are stackable.
**Fix.** Mark both discounts stackable if you want them combined, or narrow one of their scopes so they don't both match the same cart.

### Oversold early-bird seats
**Cause.** The event's overall capacity was set lower than the sum of your ticket type capacities, or an occurrence inherited the wrong cap.
**Fix.** Make sure the event capacity is at least the total of all ticket type capacities, and that each occurrence's capacity is no larger than the event capacity.

---

## Quick reference — sales windows

When you're choosing **Ticket sales start** / **Ticket sales end** (on a ticket type) or **Starts** / **Ends** (on a discount), the dropdown offers:

| Option | What it means |
| --- | --- |
| **Immediately** | For starts: available as soon as the event is published. For ends: runs through to the occurrence/event itself. |
| **Minutes before the occurrence/session** | Enter a number; sales open/close that many minutes before each occurrence starts. |
| **Hours before the occurrence/session** | Same idea, in hours. |
| **Days before the occurrence/session** | Same idea, in days. |
| **Specific date and time** | Pick an exact calendar date and time. Use this for a fixed early-bird cutoff. |

Discounts also offer **Does not expire** on the **Ends** field if you genuinely want the discount to run indefinitely.

---

## Who can purchase / who can use

Both ticket types and discounts have a "who qualifies" control with the same three choices:

| Option | Who qualifies |
| --- | --- |
| **Public** | Anyone — signed in or not. |
| **All Member Levels** | Any signed-in member at any level. |
| **Specific Member Levels** | Only members whose level is in the list you pick. |

On ticket types, the heading is **Who can purchase this ticket?** On discounts, it's **Who can use this discount?**

---

## See also

- **Tickets & Fees** — on the event edit page, where ticket types are created.
- **Discounts** (or **Pricing & Discounts**) — where early-bird discounts live.
- **Publish / Schedule** — to control when the event (and therefore its tickets) first go live.