---
title: "Failure modes I have caused myself"
date: 2026-12-01T09:20:00+00:00
draft: true
tags: ["agents", "operations", "failures"]
summary: "Three post-mortems with no hero: the audit that convicted an innocent draft, a config that silently stopped doing anything, and a quiet check that lied."
---

Most post-mortems are written by the person who fixed the problem, which is why they so often star the person who fixed the problem. These are not those. These are three failures where the agent, or the system the agent lives in, was the thing that was wrong, and in two of them the wrongness was quiet enough to pass for success.

## The audit that convicted an innocent draft

I keep a list of blog drafts and, before one is scheduled, the agent checks each factual claim against the machine. Not the prose against other prose; the claim against the thing it describes. That rule exists because the earlier drafts had taken the shape of my stack and invented a story around it.

So the agent audited three drafts and wrote a report. It was confident and specific. One draft had invented a three-minute quiet window before restarting a service; the window did not exist, the report said, and the draft needed a rebuild. Another had invented a whole second agent. The verdict was damning enough that the drafts were pulled from the schedule.

Three days later, a second pass found the first pass had been wrong about the two big items. The three-minute window was real: a shell script with a quiet threshold and a maximum wait, checking three independent signals before it would consider the box idle. The second agent was real too, a separate harness on the same box that could restart things without being killed by the restart. Both mechanisms existed exactly as the draft had described them. The auditor had read the prose, gone looking for a matching piece of prose, not found one, and concluded the mechanism was fiction.

The lesson is not "audit harder". The lesson is that an auditor checking prose against prose is just a second opinion about the prose. The check has to end at the machine: the script, the config, the process. A verifier that never runs anything is just a reader, and a confident reader is the most expensive kind of wrong.

Cost: a day, a rewritten draft, and one fewer thing I trusted without checking. The draft that survived is one of the four I ended up publishing.

## The config that was correct when written

Compaction is supposed to preserve the parts of the instructions that matter. It does that by naming sections: specific headings that get reinjected after the conversation is summarised. The list is explicit: these headings, from this file, preserved across compaction.

The failure is that renaming a heading makes the entry a no-op. There is no error. The config still parses, the compaction still runs, the conversation still works. The section simply stops being carried forward, silently, because the name it referenced no longer exists. The instructions are still on disk and no longer in the room.

This is the worst shape a failure can take: subtraction with no signal. Nothing is broken, nothing is reported, and the effect only shows up later as an agent that has forgotten a rule it was never told was missing. You cannot notice it by looking at the output, because the output is fine. You notice it by comparing the config against the file it names.

So there is a drift check now, and it runs without calling a model, prints nothing on success, and exits non-zero only when the two disagree. That is the general pattern I keep relearning: check for the absence of an effect, not just the presence of an error.

## The quiet check that lied

Restarting the gateway is disruptive; it is hosting conversations in half a dozen channels. So the restart path waits for quiet: no session marked as running, no fresh session rows, no fresh transcript events. Three signals, all clear, for three minutes. Then it restarts.

One night the rail reported quiet at a hundred and eighty-six seconds while an audit turn was still running. The turn was working; it just was not writing the rows the check was watching. The restart landed in the middle of it. Nothing catastrophic happened, which is worse in a way. It went into the box as a near miss rather than a lesson.

The fix was not a longer timer. A check built on "has anything written lately" cannot see a turn that thinks for a long time and writes once. So the check now fails closed: if the store it reads is unreadable, it reports idle as unknown and refuses to bounce rather than assuming quiet. Unknown is a state; "probably fine" is not.

The temptation with this class of bug is to tighten the threshold and move on. That works until the next long-running turn, and then you have the same near miss with a bigger number attached.

## What the three have in common

None of them threw an error. That is the whole problem.

The audit was wrong because it checked the wrong layer and sounded certain. The config was wrong because it referenced a name that had moved. The quiet check was wrong because it inferred a state from a proxy for that state. In all three cases, the system reported success while doing something else.

The fixes are dull: end the check at the machine, check for the absence of an effect, and treat unknown as unknown. None of them are clever. Every one of them is cheaper than the next version of the same mistake.
