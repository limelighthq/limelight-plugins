---
name: handle-a-reply
description: Use when a creator has replied and the customer wants to respond or move them forward — "a creator replied", "handle this response", "what should I say back", "advance this creator", "counter their rate", "move them to the next stage". Reads the current negotiation state, then proposes exactly one next move — a negotiation update or a stage advance — that the customer approves before it fires.
version: 1.0.0
---

# handle-a-reply

**Outcome:** the customer responds to a creator reply with confidence — Ivy reads
where things stand and stages the single right next move (a negotiation update or
a pipeline advance) for approval.

## Approval checkpoints

Exactly **one write is staged per creator**, whichever the situation calls for:

1. **Before `update_negotiation`** — recording or countering terms (price, deliverables).
2. **Before `advance_creator`** — moving the creator forward one outreach stage.

Both stage an in-app approval and return `pending`. Propose one; never fire both
silently, and never claim the move landed before approval.

## Steps

1. **Read the state (read).** Call `get_negotiation_state` for the creator to see
   the current stage, last message, and any terms on the table.
2. **Decide the single next move.** Branch on the state:
   - The reply is about **terms** (rate, deliverables, timeline) → the next move is
     `update_negotiation` with the proposed counter/acceptance.
   - The reply is a **clean yes / ready to move forward** with no terms to settle →
     the next move is `advance_creator` to the next stage.
   - Ambiguous → ask the customer which they want rather than guessing.
3. **⚠️ Approval checkpoint.** Call the chosen tool (`update_negotiation` **or**
   `advance_creator`). Present the exact proposed move — "I'll stage countering at
   $X" / "I'll stage moving them to <stage>" — and report it as _staged for
   approval_, not done.
4. **Summarize.** "Next move staged — approve it in the app." Point back to
   `where-does-my-pipeline-stand` to confirm the move once approved.

## Tools used

| Tool                    | Purpose                                         | Write?            |
| ----------------------- | ----------------------------------------------- | ----------------- |
| `get_negotiation_state` | Current negotiation status for a creator (read) | —                 |
| `update_negotiation`    | Record / counter a negotiation move             | ⚠️ approval-gated |
| `advance_creator`       | Move a creator forward one outreach stage       | ⚠️ approval-gated |
