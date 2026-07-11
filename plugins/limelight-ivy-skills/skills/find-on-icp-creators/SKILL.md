---
name: find-on-icp-creators
description: Use when a customer wants a shortlist of creators who fit their campaign's ideal-customer profile — "find creators for my campaign", "who should I reach out to", "show me on-ICP creators", "find 10 influencers that match my ICP". Read-only discovery — surfaces and ranks candidates without adding, contacting, or changing anything. The 5-minute first win.
version: 1.0.0
---

# find-on-icp-creators

**Outcome:** the customer gets a ranked shortlist of ~10 creators who fit their
campaign's ICP — the fastest way to see Ivy's discovery work for the first time.

## Approval checkpoints

**None — this skill is read-only.** It calls only Ivy read tools, so there is no
code path that adds a creator, sends a message, or changes campaign data. Safe to
run the moment the MCP connects.

## Steps

1. **Read the ICP.** Call `show_icp` to load the primary campaign's active ICP
   profile. This grounds discovery in the customer's real targeting, not guesses.
   - If there is no primary campaign or no ICP yet, stop and tell the customer to
     finish campaign onboarding first — do **not** invent filters. (This skill
     never writes, so it cannot create one.)
2. **Discover.** Call `search_creators`, letting its filters auto-fill from the
   ICP returned in step 1. Request a modest page (aim for ~10–20 candidates) so
   the first result is fast and readable.
3. **Score & rank.** For each promising candidate, call `score_creator` to get
   its ICP-overlap score. Rank the shortlist by score and present the top ~10.
4. **Present.** Show name/handle, platform, and the fit score per creator, with a
   one-line "why they fit" drawn from the ICP overlap. Close by offering the
   obvious next step: "Want me to add the top few to your campaign?" — which is
   the `run-the-outreach-loop` skill (and its first approval checkpoint).

## Tools used

| Tool              | Purpose                                               |
| ----------------- | ----------------------------------------------------- |
| `show_icp`        | Load the primary campaign's active ICP profile (read) |
| `search_creators` | Find creators matching the ICP-derived filters (read) |
| `score_creator`   | ICP-overlap score for a single creator (read)         |
