---
title: "Context doesn't announce itself"
date: 2026-12-02T08:00:00+00:00
draft: false
tags: ["agents", "openclaw", "context", "operations"]
summary: "Long sessions get worse before they get full. Two thresholds, one handover format, and a supervisor with a stop button."
---

A long agent session has a problem that does not look like a problem. It keeps working. Replies still arrive, tools still run, and nothing errors. It just gets slower, more expensive, and slightly worse at the job, and by the time you notice you are three hours into a conversation that should have been reset two hours ago.

The model will not tell you. Context is not something it can feel. So I put the checks outside the model.

## The two thresholds

The first is sixty thousand tokens. At that point the session is told to offer a handover: write down what has been decided, what is in flight, and what is next, so the work can continue somewhere cleaner. It is an offer, not an order, and sometimes the honest answer is "not yet".

The second is a hundred and fifty thousand. At that point it stops offering and starts suggesting we finish the current thing and start a new session from the handover.

The numbers are tuned to the window I run. Change the model and they move. What matters is that there are two: one early enough that the summary is cheap and the session is still sharp, and one late enough that you are not resetting every twenty minutes.

The supervisor has its own limit, higher up, and a blunter response: past roughly a hundred and fifty thousand the session does not get asked any more, it gets its tools taken away. I have watched a session lose `exec` and its automations while a watcher kept ticking away beside it. That is a brutal way to end a conversation, and it exists precisely because a polite suggestion is not always enough. If the context is close to the wall, a clean stop is cheaper than an agent confidently answering from a half-remembered transcript.

## What goes in a handover

The format matters more than the length. A handover that says "we were working on the deploy" is worse than no handover, because the fresh session will assume it knows things it does not.

What I want in one:

- **State.** What is done, with commit hashes or file paths where they exist.
- **Next.** The immediate next action, specifically enough that someone could start it cold.
- **Decisions.** Choices that were made and the reason, including the options that were rejected and why.
- **Open questions.** Anything unresolved, flagged rather than quietly dropped.
- **Environment.** The branch, the host, the commands that are known to work.

The test is simple. Hand it to a fresh session with no other context and see if it can take the next step without asking a pile of questions. If it can't, the handover was a summary rather than a handover.

## Handing over to a different channel

Most of the time a handover is followed by a reset in the same channel: same job, clean context.

The more useful case is passing work between channels with different scopes. A research or planning channel works out what needs doing, writes the handover, and the next channel picks it up with a different skill set and a different system prompt. The planning channel keeps its notes and its history. The execution channel starts clean and only knows what the handover says.

That split is why the per-channel skill scoping works at all. If every channel had the full catalogue, moving work between them would gain nothing. With narrow scopes, the handoff is also a change of tools, and the new channel is not carrying the old one's assumptions.

## The cost of being interrupted

None of this is free. A reset throws away the conversational texture, which is sometimes exactly what you need to keep.

Handovers lose things. Anything not written down is gone, and the temptation is to write everything down, which produces a document nobody reads. The format above is the compromise: enough to continue, short enough to be read.

And the nudges become noise if you ignore them. A session that has been asked three times whether it wants a handover is not being helped any more. The fix is to treat the offer as a decision point: either write it or explicitly defer with a reason, and move on.

## Treat context like a budget

The mental shift that made all of this easier is that context is a budget, not a container. Every turn spends it, the price per turn rises as it fills, and the quality of the work degrades quietly along the way.

Once it is a budget, the questions become obvious. What is this session for? How much of the budget does that need? When does it stop being worth continuing?

The agent cannot answer those on its own. So I measure, I nudge, and at the top end something stops it whether it likes it or not.

That is the last of the four pieces I wanted to write down. The channels, the supervisor, the message bus, and this. None of them are clever individually, and together they are the difference between an agent that is fun for a day and one I can leave running for a month.
