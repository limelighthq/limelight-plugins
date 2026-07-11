---
name: where-does-my-pipeline-stand
description: Use when a customer wants a snapshot of their campaign funnel right now — "where does my pipeline stand", "who's in discovery", "what's the status of my outreach", "show me my funnel", "where are all my creators". Read-only — reports the current state of discovery and outreach without changing anything.
version: 1.0.0
---

# where-does-my-pipeline-stand

**Outcome:** a single "here's your funnel right now" snapshot — how many creators
sit in discovery vs. each outreach stage — so the customer knows where to act.

## Approval checkpoints

**None — this skill is read-only.** It only reads pipeline state; it never moves a
creator, sends anything, or edits a campaign.

## Steps

1. **Resolve the active campaign.** Call `list_campaigns` and pick the primary /
   most-recent campaign (or confirm with the customer if several are active).
2. **Read the discovery queue.** Call `get_discovery_queue` for that campaign —
   the creators surfaced but not yet added/contacted.
3. **Read the outreach pipeline.** Call `get_outreach_pipeline` — where each added
   creator stands across the outreach stages.
4. **Present the funnel.** Summarize as a funnel: `N in discovery → N queued → N
contacted → …`, then surface the one or two places that need attention
   (e.g. "3 replies waiting" or "discovery queue is empty — want to run
   discovery?"). Offer the natural next step: `run-the-outreach-loop` (to advance
   discovery) or `handle-a-reply` (if replies are waiting).

## Tools used

| Tool                    | Purpose                                                    |
| ----------------------- | ---------------------------------------------------------- |
| `list_campaigns`        | List the team's campaigns to resolve the active one (read) |
| `get_discovery_queue`   | Creators surfaced for the campaign, pre-outreach (read)    |
| `get_outreach_pipeline` | Stage of each creator already in outreach (read)           |
