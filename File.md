<?xml version="1.0" encoding="UTF-8"?>
<document>
  <metadata>
    <title>How do I set up early bird ticketing in Next Gen Events?</title>
    <product>Next Gen Events</product>
    <audience>Organization Admin, Event Staff</audience>
    <lastUpdated>2026-04-22</lastUpdated>
    <relatedModels>
      <model path="src/app/Models/TicketType.php">TicketType</model>
      <model path="src/app/Models/PricingRule.php">PricingRule</model>
    </relatedModels>
  </metadata>

  <summary>
    <paragraph>
      Early bird ticketing rewards buyers who commit before a deadline, either with a lower price or with
      access to a limited-quantity allocation. Next Gen Events does not ship a single feature called
      "early bird" — instead, you compose the behavior from two existing building blocks that both
      work on their own or together.
    </paragraph>
    <approaches>
      <approach id="ticket-type">Early Bird Ticket Type — a separate ticket type with its own price, capacity, and off-sale time.</approach>
      <approach id="pricing-rule">Early Bird Pricing Rule — an automatic discount against an existing ticket type that ends on a given date or after N uses.</approach>
    </approaches>
    <decisionGuide>
      <useTicketType>
        Use a ticket type when you want a visibly distinct option on the purchase page ("Early Bird — $50")
        or want a hard cap on the number of early-bird seats (first 100 only).
      </useTicketType>
      <usePricingRule>
        Use a pricing rule when the underlying ticket stays the same and you simply want to discount it
        during a window, or when you want the discount to apply to several ticket types at once.
      </usePricingRule>
    </decisionGuide>
  </summary>

  <approach id="ticket-type" title="Option A: Dedicated Early Bird ticket type">
    <whenToUse>
      Best when early-bird should look different on the storefront, or when you want to cap the number
      of early-bird seats sold (e.g. "First 100 seats at $50, then $75").
    </whenToUse>

    <steps>
      <step number="1">
        <action>Navigate to Events → select your event → Tickets &amp; Fees.</action>
      </step>
      <step number="2">
        <action>Click Add Ticket Type.</action>
      </step>
      <step number="3">
        <action>Fill in the ticket type form.</action>
        <fields>
          <field name="name" required="true">Early Bird</field>
          <field name="description">Displayed on the public storefront. Explain the deadline or quantity cap.</field>
          <field name="price" required="true">Dollar price of the early-bird seat. Stored in cents on the backend.</field>
          <field name="capacity" required="true">
            Set the maximum number of early-bird seats. Once sold out, this ticket type becomes unavailable
            automatically — buyers see only the standard ticket type.
          </field>
          <field name="is_public">
            Set to <value>true</value> so it appears in the public portal. Set <value>false</value> to make
            it admin-only (useful for a presale to members via a separate page).
          </field>
          <field name="on_sale_interval_type">
            <allowed>immediate | minutes | hours | days | specific</allowed>
            <recommended>immediate</recommended>
            <notes>Controls when the ticket type becomes available for sale.</notes>
          </field>
          <field name="off_sale_interval_type" required="true">
            <allowed>immediate | minutes | hours | days | specific</allowed>
            <recommended>specific</recommended>
            <notes>Controls when the ticket type stops selling. This is the core early-bird deadline.</notes>
          </field>
          <field name="off_sale_interval_value" required="true">
            <whenType>specific</whenType>
            <value>An ISO datetime, e.g. 2026-05-15T23:59:00 — the exact cutoff.</value>
            <whenTypeRelative>minutes | hours | days</whenTypeRelative>
            <valueRelative>An integer N, meaning "N &lt;unit&gt; before each occurrence start time."</valueRelative>
          </field>
        </fields>
      </step>
      <step number="4">
        <action>Save the ticket type.</action>
      </step>
      <step number="5">
        <action>Add your regular Ticket Type (e.g. "General Admission — $75") alongside it.</action>
        <notes>
          Make sure the regular ticket type's <fieldRef>on_sale_interval_type</fieldRef> is either
          <value>immediate</value> (both sell in parallel until early bird sells out or hits its cutoff)
          or set to start <value>specific</value> on the same moment the early bird ends (clean hand-off).
        </notes>
      </step>
      <step number="6">
        <action>Validate capacity math.</action>
        <notes>
          Event capacity must be ≥ sum of ticket type capacities. If your event holds 500 and you set
          Early Bird to 100, your General Admission capacity can be up to 400 (or keep unbounded up to
          the event cap).
        </notes>
      </step>
      <step number="7">
        <action>Publish the event and verify.</action>
        <notes>See the Verification section below.</notes>
      </step>
    </steps>

    <example title="First 100 seats at $50, then General Admission at $75 until event day">
      <ticketType>
        <name>Early Bird</name>
        <price>50.00</price>
        <capacity>100</capacity>
        <is_public>true</is_public>
        <on_sale_interval_type>immediate</on_sale_interval_type>
        <off_sale_interval_type>specific</off_sale_interval_type>
        <off_sale_interval_value>2026-05-15T23:59:00</off_sale_interval_value>
      </ticketType>
      <ticketType>
        <name>General Admission</name>
        <price>75.00</price>
        <capacity>400</capacity>
        <is_public>true</is_public>
        <on_sale_interval_type>immediate</on_sale_interval_type>
        <off_sale_interval_type>immediate</off_sale_interval_type>
      </ticketType>
      <notes>
        Buyers see both ticket types. Early Bird disappears when either (a) 100 are sold, or
        (b) 2026-05-15 passes — whichever comes first.
      </notes>
    </example>
  </approach>

  <approach id="pricing-rule" title="Option B: Early Bird pricing rule (automatic discount)">
    <whenToUse>
      Best when the same ticket should simply be cheaper during a window, or when you want to apply the
      early-bird discount across multiple ticket types, several events in a category, or all events.
    </whenToUse>

    <steps>
      <step number="1">
        <action>Navigate to Pricing &amp; Discounts → New Pricing Rule.</action>
      </step>
      <step number="2">
        <action>Fill in the rule form.</action>
        <fields>
          <field name="name" required="true">Internal label, e.g. "Spring 2026 Early Bird".</field>
          <field name="public_name">Name shown on the receipt and storefront, e.g. "Early Bird Discount".</field>
          <field name="public_description">Optional customer-facing explanation.</field>
          <field name="coupon_code">
            Leave blank so the discount applies automatically. Set a code (e.g. EARLYBIRD) if you want
            customers to enter it manually.
          </field>
          <field name="type">Discount type (fixed or percent — sets which value field is used).</field>
          <field name="value_fixed">Dollar amount off per qualifying item, e.g. 25.00.</field>
          <field name="value_percent">OR percent off, e.g. 20.00 for 20%. Use one or the other — not both.</field>
          <field name="start_interval_type">
            <allowed>immediate | minutes | hours | days | specific</allowed>
            <recommended>immediate</recommended>
          </field>
          <field name="end_interval_type" required="true">
            <allowed>immediate | minutes | hours | days | specific</allowed>
            <recommended>specific</recommended>
          </field>
          <field name="end_interval_value" required="true">
            ISO datetime when the early-bird window closes, e.g. 2026-05-15T23:59:00.
          </field>
          <field name="event_scope">
            <allowed>single | multiple | all</allowed>
            <notes>
              "single" = applies to one event (set <fieldRef>event_id</fieldRef>). "multiple" = applies to
              events selected in PricingRulesLookup. "all" = applies to every published event in the instance
              (optionally filtered by <fieldRef>category_ids</fieldRef>).
            </notes>
          </field>
          <field name="all_ticket_types">
            Set <value>true</value> to discount every ticket type on the event, or <value>false</value>
            and pick specific ticket types via PricingRulesLookup (e.g. discount "General Admission"
            but not "VIP").
          </field>
          <field name="all_occurrences">
            Set <value>true</value> to apply to every occurrence, or <value>false</value> and use
            <fieldRef>occurrence_criteria</fieldRef> to target by date range, weekday, or time of day.
          </field>
          <field name="limit_total_uses_quantity">
            Optional cap on total redemptions — set to <value>100</value> for "first 100 buyers get the
            discount." Leave null for unlimited during the window.
          </field>
          <field name="limit_customer_uses_quantity">
            Optional per-customer cap, e.g. <value>1</value> means one early-bird use per account.
          </field>
          <field name="user_restrictions">
            <allowed>public | members | specific_levels</allowed>
            <notes>
              Use "members" to make the early bird a member-only perk, or "specific_levels" combined with
              <fieldRef>member_levels</fieldRef> to restrict to named tiers.
            </notes>
          </field>
          <field name="active">Must be <value>true</value> for the rule to fire.</field>
        </fields>
      </step>
      <step number="3">
        <action>Save the rule.</action>
      </step>
      <step number="4">
        <action>Verify by previewing checkout.</action>
        <notes>
          The discount is applied automatically using the least-restrictive-rule logic — if a buyer
          also has another applicable discount, the system picks the most beneficial one unless both
          are explicitly stackable.
        </notes>
      </step>
    </steps>

    <example title="20% off all tickets, ends 2026-05-15, first 200 uses only">
      <pricingRule>
        <name>Spring 2026 Early Bird</name>
        <public_name>Early Bird Discount</public_name>
        <type>percent</type>
        <value_percent>20.00</value_percent>
        <coupon_code/>
        <start_interval_type>immediate</start_interval_type>
        <end_interval_type>specific</end_interval_type>
        <end_interval_value>2026-05-15T23:59:00</end_interval_value>
        <event_scope>single</event_scope>
        <event_id>1234</event_id>
        <all_ticket_types>true</all_ticket_types>
        <all_occurrences>true</all_occurrences>
        <limit_total_uses_quantity>200</limit_total_uses_quantity>
        <user_restrictions>public</user_restrictions>
        <active>true</active>
      </pricingRule>
    </example>
  </approach>

  <combinedPattern title="Combining both approaches">
    <description>
      The two approaches are independent and can be layered. A common pattern for fundraising galas:
    </description>
    <pattern>
      <step>Create a "Member Early Bird" ticket type with <field>capacity = 50</field> and
        <field>off_sale_interval_value = 2026-04-01</field>, restricted via
        <field>member_restrictions.access_type = members</field>. This is the quietest first window.</step>
      <step>Create a "Public Early Bird" ticket type opening <field>on_sale_interval_type = specific</field>
        on 2026-04-02 and closing 2026-05-15. Capacity 150.</step>
      <step>Add a general "Gala Ticket" with <field>on_sale_interval_type = immediate</field> and
        <field>off_sale_interval_type = immediate</field> so it runs straight through to the event.</step>
    </pattern>
  </combinedPattern>

  <verification title="How to confirm it is working">
    <check id="storefront">
      <description>Storefront display.</description>
      <steps>
        <step>Open the event on the public portal as a signed-out user.</step>
        <step>Confirm Early Bird shows before the cutoff and hides after.</step>
        <step>Test on mobile (iPhone-width viewport) — early-bird copy should not wrap awkwardly.</step>
      </steps>
    </check>
    <check id="capacity">
      <description>Capacity exhaustion (ticket-type approach).</description>
      <steps>
        <step>Place test orders totalling the early-bird capacity.</step>
        <step>Confirm the option disappears and the regular ticket type takes over seamlessly.</step>
      </steps>
    </check>
    <check id="cutoff">
      <description>Time cutoff.</description>
      <steps>
        <step>Temporarily set <field>off_sale_interval_value</field> (or <field>end_interval_value</field>)
          to a time two minutes in the future.</step>
        <step>Watch the storefront cross that boundary without a page refresh is not guaranteed —
          refresh after the cutoff and confirm the early-bird option is gone.</step>
      </steps>
    </check>
    <check id="pricing-rule-application">
      <description>Pricing rule application.</description>
      <steps>
        <step>Add a qualifying ticket to the cart.</step>
        <step>Confirm the line-item subtotal shows the discount and the rule's <field>public_name</field>
          appears as the discount label on checkout and in the order receipt.</step>
        <step>Check <code>PricingRuleUsage</code> increments after checkout completes.</step>
      </steps>
    </check>
    <check id="member-gate">
      <description>Member restriction (if used).</description>
      <steps>
        <step>Sign in as a non-member and confirm the early-bird ticket type is hidden or the discount
          does not apply.</step>
        <step>Sign in as a member at the required level and confirm the opposite.</step>
      </steps>
    </check>
  </verification>

  <troubleshooting>
    <issue title="Early Bird ticket type still shows after the cutoff">
      <cause>
        <fieldRef>off_sale_interval_type</fieldRef> is set to <value>immediate</value>, which means
        "the ticket sells until the event occurrence starts" — not "stop now."
      </cause>
      <fix>
        Change to <value>specific</value> and set <fieldRef>off_sale_interval_value</fieldRef> to the
        exact cutoff datetime, or use a relative interval like <value>days</value> + <value>14</value>
        for "14 days before each occurrence."
      </fix>
    </issue>
    <issue title="Discount is not applying at checkout">
      <cause>Rule is inactive, cutoff has passed, or scope does not include this event/ticket type.</cause>
      <fix>
        Confirm <fieldRef>active</fieldRef> = true, <fieldRef>end_interval_value</fieldRef> is still in
        the future, and that either <fieldRef>all_ticket_types</fieldRef> = true or this ticket type is
        explicitly linked via PricingRulesLookup. Also check <fieldRef>user_restrictions</fieldRef>
        against the buyer's account.
      </fix>
    </issue>
    <issue title="Discount applied when I expected a different (better) one to win">
      <cause>
        The platform uses least-restrictive-rule logic and picks the most beneficial non-stackable rule.
        If two rules both apply, the one producing the larger customer discount wins unless explicitly
        marked as stackable.
      </cause>
      <fix>
        Review the conflicting rule's dates, scope, and discount amount. To allow both, mark both rules
        as stackable; otherwise narrow one of their scopes so they do not both match.
      </fix>
    </issue>
    <issue title="Capacity exceeded — oversold early-bird seats">
      <cause>
        Event capacity was set lower than the sum of ticket type capacities, or occurrences inherited
        the wrong cap.
      </cause>
      <fix>
        Validate that event_capacity ≥ sum(ticket_type_capacities) and that each occurrence's capacity
        is ≤ event capacity.
      </fix>
    </issue>
  </troubleshooting>

  <referenceData title="Allowed values reference">
    <enum name="interval_type" appliesTo="on_sale_interval_type, off_sale_interval_type, start_interval_type, end_interval_type">
      <value name="immediate">Starts when the event is published (for sale start) or runs through to the
        occurrence start (for sale end). No interval value needed.</value>
      <value name="minutes">Interval value = integer minutes, relative to each occurrence start.</value>
      <value name="hours">Interval value = integer hours, relative to each occurrence start.</value>
      <value name="days">Interval value = integer days, relative to each occurrence start.</value>
      <value name="specific">Interval value = ISO datetime of the exact moment sales start/end.</value>
    </enum>
    <enum name="event_scope" appliesTo="PricingRule.event_scope">
      <value name="single">Applies only to the event identified by event_id.</value>
      <value name="multiple">Applies to the events listed in the associated PricingRulesLookup rows.</value>
      <value name="all">Applies to every published event in the instance, optionally filtered by category_ids.</value>
    </enum>
    <enum name="user_restrictions" appliesTo="PricingRule.user_restrictions">
      <value name="public">Any buyer.</value>
      <value name="members">Any active member at any level.</value>
      <value name="specific_levels">Only members whose level is listed in member_levels.</value>
    </enum>
  </referenceData>

  <seeAlso>
    <link type="codeModel" path="src/app/Models/TicketType.php"/>
    <link type="codeModel" path="src/app/Models/PricingRule.php"/>
    <link type="codeModel" path="src/app/Models/PricingRuleUsage.php"/>
    <link type="codeModel" path="src/app/Models/PricingRulesLookup.php"/>
    <link type="uiComponent" path="src/resources/app/Admin/Events/EditAdd/Tickets/TicketConfig.vue"/>
    <link type="uiComponent" path="src/resources/app/Admin/Events/EditAdd/Tickets/TicketList.vue"/>
    <link type="relatedDoc" path="prd.md" anchor="pricing-and-discount-system"/>
  </seeAlso>
</document>
