# How do I set up early bird ticketing in Next Gen Events?

**Audience:** Organization Admin, Event Staff
**Last updated:** 2026-04-22
**Related code:** [`TicketType`](../src/app/Models/TicketType.php), [`PricingRule`](../src/app/Models/PricingRule.php)

---

## Summary

Early bird ticketing rewards buyers who commit before a deadline — either with a lower price or with access to a limited-quantity allocation. Next Gen Events does not ship a single feature called "early bird." Instead, you compose the behavior from two existing building blocks. Each works on its own, and they can be layered.

| Approach | Use when |
| --- | --- |
| **Early Bird Ticket Type** | You want a visibly distinct option on the storefront ("Early Bird — $50") or a hard cap on early-bird seats ("first 100 only"). |
| **Early Bird Pricing Rule** | The underlying ticket stays the same and you just want it cheaper during a window, or you want one discount to cover several ticket types / events. |

---

## Option A — Dedicated Early Bird ticket type

Best when early-bird should look different on the storefront, or when you want a hard cap on the number of early-bird seats sold.

### Steps

1. **Events → select your event → Tickets & Fees.**
2. **Click Add Ticket Type.**
3. **Fill in the ticket type form:**

   | Field | Notes |
   | --- | --- |
   | `name` *(required)* | e.g. `Early Bird` |
   | `description` | Shown on the public storefront. Explain the deadline or quantity cap. |
   | `price` *(required)* | Dollar price of the early-bird seat. Stored in cents on the backend. |
   | `capacity` *(required)* | Maximum number of early-bird seats. Once sold out the ticket type disappears automatically. |
   | `is_public` | `true` → shown in the portal; `false` → admin-only. |
   | `on_sale_interval_type` | `immediate` \| `minutes` \| `hours` \| `days` \| `specific`. Recommended: `immediate`. |
   | `off_sale_interval_type` *(required)* | Recommended: `specific`. This is the core early-bird deadline. |
   | `off_sale_interval_value` *(required)* | ISO datetime for `specific` (e.g. `2026-05-15T23:59:00`). For `minutes` / `hours` / `days` it is an integer meaning "N units before each occurrence start." |

4. **Save the ticket type.**
5. **Add your regular ticket type** (e.g. "General Admission — $75") alongside it. Set its `on_sale_interval_type` to either:
   - `immediate` — both ticket types sell in parallel until early bird sells out or hits its cutoff, **or**
   - `specific` on the same moment early bird ends — a clean hand-off.
6. **Validate capacity math.** Event capacity must be ≥ sum of ticket type capacities. If your event holds 500 and Early Bird is 100, General Admission can be up to 400.
7. **Publish the event** and run the checks in [Verification](#verification).

### Example — first 100 at $50, then $75 until event day

```yaml
- name: Early Bird
  price: 50.00
  capacity: 100
  is_public: true
  on_sale_interval_type: immediate
  off_sale_interval_type: specific
  off_sale_interval_value: 2026-05-15T23:59:00

- name: General Admission
  price: 75.00
  capacity: 400
  is_public: true
  on_sale_interval_type: immediate
  off_sale_interval_type: immediate
```

Buyers see both ticket types. Early Bird disappears when either (a) 100 are sold, or (b) 2026-05-15 passes — whichever comes first.

---

## Option B — Early Bird pricing rule (automatic discount)

Best when the same ticket should simply be cheaper during a window, or when you want the early-bird discount to span several ticket types, events in a category, or all events.

### Steps

1. **Pricing & Discounts → New Pricing Rule.**
2. **Fill in the rule form:**

   | Field | Notes |
   | --- | --- |
   | `name` *(required)* | Internal label, e.g. `Spring 2026 Early Bird`. |
   | `public_name` | Customer-facing label on the receipt, e.g. `Early Bird Discount`. |
   | `public_description` | Optional customer-facing explanation. |
   | `coupon_code` | **Leave blank** for automatic application. Set a code (e.g. `EARLYBIRD`) if customers must type it. |
   | `type` | `fixed` or `percent` — chooses which value field is used. |
   | `value_fixed` | Dollar amount off per qualifying item, e.g. `25.00`. |
   | `value_percent` | OR percent off, e.g. `20.00`. Use one or the other. |
   | `start_interval_type` | Recommended: `immediate`. |
   | `end_interval_type` *(required)* | Recommended: `specific`. |
   | `end_interval_value` *(required)* | ISO datetime when the early-bird window closes. |
   | `event_scope` | `single` \| `multiple` \| `all`. See [Allowed values](#allowed-values-reference). |
   | `all_ticket_types` | `true` discounts every ticket type; `false` restricts to types chosen via PricingRulesLookup. |
   | `all_occurrences` | `true` covers every occurrence; `false` uses `occurrence_criteria` (date range, weekday, time-of-day). |
   | `limit_total_uses_quantity` | Optional total redemption cap — e.g. `100` for "first 100 buyers." |
   | `limit_customer_uses_quantity` | Optional per-customer cap, e.g. `1`. |
   | `user_restrictions` | `public` \| `members` \| `specific_levels`. |
   | `active` | Must be `true` for the rule to fire. |

3. **Save the rule.**
4. **Preview checkout** with a test cart and confirm the discount applies.

> The discount is applied automatically using least-restrictive-rule logic. If a buyer has multiple applicable rules, the one producing the larger customer discount wins unless both are explicitly marked stackable.

### Example — 20% off all tickets, ends 2026-05-15, first 200 uses only

```yaml
name: Spring 2026 Early Bird
public_name: Early Bird Discount
type: percent
value_percent: 20.00
coupon_code:               # blank = automatic
start_interval_type: immediate
end_interval_type: specific
end_interval_value: 2026-05-15T23:59:00
event_scope: single
event_id: 1234
all_ticket_types: true
all_occurrences: true
limit_total_uses_quantity: 200
user_restrictions: public
active: true
```

---

## Combining both approaches

A common pattern for fundraising galas layers three windows:

1. **Member Early Bird** ticket type — `capacity: 50`, closes `2026-04-01`, `member_restrictions.access_type: members`. The quietest first window.
2. **Public Early Bird** ticket type — opens `2026-04-02` (`on_sale_interval_type: specific`), closes `2026-05-15`. Capacity 150.
3. **Gala Ticket** — `on_sale_interval_type: immediate`, `off_sale_interval_type: immediate`. Runs straight through to the event.

---

## Verification

### Storefront display
- Open the event in the public portal as a signed-out user.
- Confirm Early Bird shows before the cutoff and hides after.
- Test on mobile (iPhone-width viewport) — early-bird copy should not wrap awkwardly.

### Capacity exhaustion *(ticket-type approach)*
- Place test orders totalling the early-bird capacity.
- Confirm the option disappears and the regular ticket type takes over.

### Time cutoff
- Temporarily set `off_sale_interval_value` (or `end_interval_value`) to two minutes in the future.
- Refresh the storefront after the cutoff and confirm the early-bird option is gone. (The UI does not live-update across the boundary without a refresh.)

### Pricing rule application
- Add a qualifying ticket to the cart.
- Confirm the line-item subtotal shows the discount and the rule's `public_name` appears as the discount label on checkout and on the receipt.
- Check that `PricingRuleUsage` increments after checkout completes.

### Member restriction *(if used)*
- Sign in as a non-member — early bird should be hidden or the discount should not apply.
- Sign in as a qualifying member — opposite.

---

## Troubleshooting

### Early Bird ticket type still shows after the cutoff
**Cause.** `off_sale_interval_type` is `immediate`, which means "sell until the occurrence starts" — not "stop now."
**Fix.** Change to `specific` and set `off_sale_interval_value` to the exact cutoff, or use a relative interval like `days = 14` for "14 days before each occurrence."

### Discount is not applying at checkout
**Cause.** Rule is inactive, cutoff has passed, or scope does not include this event / ticket type.
**Fix.** Confirm `active = true`, `end_interval_value` is still in the future, and either `all_ticket_types = true` or this ticket type is explicitly linked via `PricingRulesLookup`. Also check `user_restrictions` against the buyer's account.

### A different (better) discount wins
**Cause.** Least-restrictive-rule logic picks the most beneficial non-stackable rule when two match.
**Fix.** Mark both rules stackable to allow combining, or narrow one of their scopes so they do not both match.

### Oversold early-bird seats
**Cause.** Event capacity was set lower than the sum of ticket type capacities, or occurrences inherited the wrong cap.
**Fix.** Ensure `event_capacity ≥ sum(ticket_type_capacities)` and that each occurrence's capacity is ≤ event capacity.

---

## Allowed values reference

### `interval_type`
Applies to `on_sale_interval_type`, `off_sale_interval_type`, `start_interval_type`, `end_interval_type`.

| Value | Meaning |
| --- | --- |
| `immediate` | Starts when the event is published (sale start) or runs through to the occurrence (sale end). No interval value needed. |
| `minutes` | Interval value = integer minutes relative to each occurrence start. |
| `hours` | Interval value = integer hours relative to each occurrence start. |
| `days` | Interval value = integer days relative to each occurrence start. |
| `specific` | Interval value = ISO datetime of the exact moment sales start/end. |

### `event_scope` *(PricingRule)*
| Value | Meaning |
| --- | --- |
| `single` | Applies only to the event identified by `event_id`. |
| `multiple` | Applies to the events listed in the associated `PricingRulesLookup` rows. |
| `all` | Applies to every published event in the instance, optionally filtered by `category_ids`. |

### `user_restrictions` *(PricingRule)*
| Value | Meaning |
| --- | --- |
| `public` | Any buyer. |
| `members` | Any active member at any level. |
| `specific_levels` | Only members whose level is listed in `member_levels`. |

---

## See also

- Code: [`src/app/Models/TicketType.php`](../src/app/Models/TicketType.php)
- Code: [`src/app/Models/PricingRule.php`](../src/app/Models/PricingRule.php)
- Code: [`src/app/Models/PricingRuleUsage.php`](../src/app/Models/PricingRuleUsage.php)
- Code: [`src/app/Models/PricingRulesLookup.php`](../src/app/Models/PricingRulesLookup.php)
- UI: [`src/resources/app/Admin/Events/EditAdd/Tickets/TicketConfig.vue`](../src/resources/app/Admin/Events/EditAdd/Tickets/TicketConfig.vue)
- UI: [`src/resources/app/Admin/Events/EditAdd/Tickets/TicketList.vue`](../src/resources/app/Admin/Events/EditAdd/Tickets/TicketList.vue)
- Product reference: [`prd.md`](../prd.md) — Pricing and Discount System