---
title: "The limit shouldn't be a surprise"
date: 2027-01-12T07:40:00+00:00
draft: true
tags: ["agents", "harness", "context", "operations"]
summary: "The harness warns at bands, keeps the counters in front of the model, and writes a handover when a limit stops it. No wall should be a surprise."
---

The worst way to hit a limit is to find out about it at the moment it fires. The context gate in my harness does its job — at the ceiling it takes the tools away and stops the turn — but the model only finds out when the tools go. By then the only useful thing it could have done, write down where the work got to, is the one thing it can no longer do.

So the rule is simple now: the model should never meet a limit for the first time at the moment the limit fires. Every limit I've got does three things: warns before it, puts the counter in front of the model on every request, and saves state on the way down. If one of the three is missing I count it as a bug.

## Bands, not a cliff

Each limit has bands. Context runs at 60, 75, 85, 92 and 97% of the ceiling. Turn calls (40 per message) at 50, 70, 85, 95%. Spend at the same four. The message changes as it goes — "about 75% used, plan a handover if this won't finish soon" near the bottom, "this is the last call with tools, write the handover now" at 97%.

The note is rebuilt for every request and never appended to session history. A warning kept in history just sits there going stale and eating the context it's warning about. The numbers are all approximate too — "about", "~". An estimate that looks exact is worse than one that admits it's rough.

Two small bits do more than they look. The note carries the first user message as an anchor, because history trimming drops old messages without saying anything and after that the anchor is the only reliable statement of what the job is. And the bands have hysteresis: it only speaks when it moves up a band, and repeats a high band every five calls, so the point survives a trim without turning into a nag.

## Every stop leaves a file

When a limit stops a turn there's no model call in the help. If the model is the thing that's out of budget, asking it for a tidy summary is the one thing you can't do. So the harness writes `handover/turn-<ts>.md` itself: the objective, what was done, what failed, anything still running, the next step, and which limit hit. Then it sends a fixed short status naming the file and how to resume.

Context is the awkward one, because it never resets on a new message — a new message just re-sends it and grows it. The only way out is a handover, not "keep going".

## Spend the cautious way

The money cap used to throw before a call and leave a one-line budget message with no handover. Worse, failed calls that I'm still billed for were invisible. So every attempt now opens a ledger row with a reserve before the request goes out: worst-case input times the miss price, plus max output times the completion price. When the call closes the reserve becomes the actual number. If it errors with no usage it closes at a conservative estimate marked estimated, never at zero.

Cap checks use realised spend plus open reserves plus failed estimates, then multiply the lot by 1.4. If the projection says the next call would cross the cap, it refuses before the call and writes the handover. Pull early, while a retry is still possible, rather than find out about the overshoot on the bill.

## The other walls

Same rule for the smaller limits:

- Turn calls: 40 per inbound message, retries included.
- Tool invocations: a separate ceiling of 200 per turn. Parallel calls are fine and don't touch the model-call budget — twenty file edits in one call is cheaper than twenty calls — but there still has to be a blast-radius backstop.
- Wall clock: warn at 2 minutes, stop starting new work at 5, hard stop at 8. Checked before every model call and every tool dispatch, and a `run` timeout is clamped to whatever is left of the deadline. A hung command doesn't get to hold the turn for half an hour.
- Loops: three identical consecutive calls gets a warning, five gets a stop and a handover.
- Subagents: child counters bubble up into the parent's note, and a child that hits a wall returns a summary and the handover path instead of going quiet.

If the output cap fires because reasoning ate the whole completion budget, the next note says so. The retry ladder is double the budget once, then one toolless attempt for a short answer, then fail loudly.

## What's actually proven

196 tests pass, covering the band table, hysteresis, spend reserves and the estimated close, wall clock with a fake clock, the loop guard and the child bubbling.

The context gate itself has fired for real at an 8k ceiling and handed the turn over. The pre-warning bands haven't been watched live yet when I wrote this — the tests prove the logic, not what a real turn feels like when it's running out of room. I'd rather say that than pretend I've seen it work end to end.

The aim is boring. The agent should know it's near a wall long before it's against one, and whatever happens when it stops, there's a file saying where it got to.
