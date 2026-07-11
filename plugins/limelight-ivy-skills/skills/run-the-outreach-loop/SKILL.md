---
name: run-the-outreach-loop
description: Use when a customer wants to run the core outreach loop — "find creators and reach out", "add the best matches and message them", "run my outreach", "start outreach for my campaign", "discover and contact creators". Discovers on-ICP creators, then proposes adding the best and sending a first outreach — each write pauses for the customer's approval before it fires.
version: 1.0.0
---

# run-the-outreach-loop

**Outcome:** the core repeatable loop — discover → score → add → first outreach.
The customer ends with the best creators added to the campaign and first-touch
messages staged, having approved every add and every send.

## Approval checkpoints

Two, both surfaced as in-app approval cards; **nothing fires over MCP on its own**:

1. **Before `add_creator_to_campaign`** — adding a creator to the campaign.
2. **Before `send_outreach`** — sending a first-touch message.

Each approval-gated call stages a `chat_pending_actions` row and returns
`pending`; the mutation runs later, exactly once, only after the customer
approves in the app. This skill narrates what is _staged_; it never says an add
or send _happened_ until the approval is confirmed.

## Steps

1. **Discover (read).** Call `search_creators` (filters auto-filled from the
   campaign ICP) to surface candidates.
2. **Score & rank (read).** Call `score_creator` per candidate; keep the top few
   by ICP-overlap. Show the customer the ranked shortlist **before** proposing any
   write — reads first, always.
3. **⚠️ Approval checkpoint — add.** For each creator the customer wants, call
   `add_creator_to_campaign`. Present it as "I'll stage adding these N creators —
   approve each in the app." Report the result as _staged for approval_, not done.
4. **⚠️ Approval checkpoint — outreach.** For each added (approved) creator, call
   `send_outreach` with the drafted first-touch message. Present it as "first
   outreach staged for your approval — review the message and send." Never claim
   a message was sent until approval is confirmed.
5. **Summarize honestly.** Close with "N adds staged, N outreach messages staged —
   approve them in the app to fire." Point to `where-does-my-pipeline-stand` to
   watch them move, and `handle-a-reply` for when responses come in.

## Tools used

| Tool                      | Purpose                                        | Write?            |
| ------------------------- | ---------------------------------------------- | ----------------- |
| `search_creators`         | Discover ICP-matched creators (read)           | —                 |
| `score_creator`           | ICP-overlap score per candidate (read)         | —                 |
| `add_creator_to_campaign` | Add a discovered creator at the `queued` stage | ⚠️ approval-gated |
| `send_outreach`           | Send a staged first-touch message              | ⚠️ approval-gated |
