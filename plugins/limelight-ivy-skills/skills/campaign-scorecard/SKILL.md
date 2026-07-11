---
name: campaign-scorecard
description: Use when a customer wants a KPI readout of a campaign — "how's my campaign doing", "give me a scorecard", "campaign KPIs", "what are my numbers", "show me campaign performance". Read-only — assembles headline metrics and funnel detail without changing anything.
version: 1.0.0
---

# campaign-scorecard

**Outcome:** a clean KPI readout — headline campaign numbers plus the funnel and
negotiation detail behind them — so the customer can judge performance at a glance.

## Approval checkpoints

**None — this skill is read-only.** It only reads campaign and pipeline data.

## Steps

1. **Headline KPIs (read).** Call `get_campaign_data` for the campaign's rollup
   metrics.
2. **Funnel detail (read).** Call `get_outreach_pipeline` to break the numbers
   down by stage.
3. **Negotiation detail (read).** For creators in active negotiation, call
   `get_negotiation_state` to surface deals in flight.
4. **Present the scorecard.** Lead with the headline KPIs, then the funnel
   breakdown, then deals-in-flight. Flag anything notable (stalled stage, drop-off)
   and offer the next action — `handle-a-reply` for waiting replies, or
   `refine-icp-and-rediscover` if discovery quality looks low.

## Tools used

| Tool                    | Purpose                               |
| ----------------------- | ------------------------------------- |
| `get_campaign_data`     | Campaign KPIs / rollup numbers (read) |
| `get_outreach_pipeline` | Per-stage funnel breakdown (read)     |
| `get_negotiation_state` | Deals currently in negotiation (read) |
