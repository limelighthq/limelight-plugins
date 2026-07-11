---
name: refine-icp-and-rediscover
description: Use when a customer wants to sharpen their targeting from what they've learned and see the effect — "refine my ICP", "tighten my targeting", "update my ideal customer profile and find new creators", "my discovery isn't quite right, adjust it". Shows the current ICP, stages the edit for approval, then re-runs discovery against the updated profile.
version: 1.0.0
---

# refine-icp-and-rediscover

**Outcome:** a closed learning loop — the customer refines their campaign ICP based
on real results, approves the change, and immediately sees a fresh, better-targeted
shortlist.

## Approval checkpoints

**One:** before `update_campaign_icp` (persisting the refined ICP to the primary
campaign). It stages an in-app approval and returns `pending`; the ICP is not
changed until the customer approves. The re-discovery that follows is read-only.

## Steps

1. **Show the current ICP (read).** Call `show_icp` so the customer sees exactly
   what they're changing.
2. **Propose the refinement.** Work out the edit with the customer (tighter
   filters, new attributes, adjusted weights). Restate the proposed ICP clearly.
3. **⚠️ Approval checkpoint.** Call `update_campaign_icp` with the refined profile.
   Present it as "I'll stage this ICP change — approve it in the app." Report it as
   _staged_, not applied, until approval is confirmed.
4. **Re-discover (read).** Once the ICP is approved/applied, call `search_creators`
   (now filtered by the updated ICP) and `score_creator` on the results, so the
   customer immediately sees the effect of the refinement.
5. **Present.** Show the new shortlist with fit scores and a one-line "what
   changed vs. before". Offer `run-the-outreach-loop` to act on the fresh matches.

## Tools used

| Tool                  | Purpose                                             | Write?            |
| --------------------- | --------------------------------------------------- | ----------------- |
| `show_icp`            | Load the campaign's current active ICP (read)       | —                 |
| `update_campaign_icp` | Persist a refined ICP to the primary campaign       | ⚠️ approval-gated |
| `search_creators`     | Re-discover against the updated ICP (read)          | —                 |
| `score_creator`       | ICP-overlap score for re-discovered creators (read) | —                 |
