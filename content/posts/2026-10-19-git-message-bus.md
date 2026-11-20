---
title: "Git is the message bus"
date: 2026-11-04T21:12:00+00:00
draft: false
tags: ["agents", "git", "architecture", "openclaw"]
summary: "Local coding agents and a central supervisor pass plans, approvals, and review requests through a git repo. No broker, no locks, no tokens spent while nothing is happening."
---

There's a laptop in my house running an agent that has just finished a stage of work, and it has no way of telling anyone except by writing a file and pushing it.

That's the whole design. Coding agents on a few machines plan a stage, do it, commit, push, and then wait to be told what's next. No queue, no broker, no shared database. There's a git repo with a `messages/` directory and that is the entire coordination layer. Everyone can read it, every message is a commit, and nobody can quietly edit history. It has held up for about a month of actual work, which is more than I expected from something this boring.

## The loop

A worker wakes up, pulls, and reads the messages addressed to it. If there's a job waiting, it writes a plan into the repo as a new message and goes back to sleep for five minutes.

The supervisor picks that up on its next poll. It reads the plan, decides whether it's sane, and writes an approval. Worker wakes, sees the approval, starts.

At the end of the stage the worker commits, pushes, and writes a completion message. The supervisor turns that into a review request for a different agent. The reviewer reads the diff and says something. Then round again.

None of these agents share a process, a machine, or a model. They share a repo and a filename convention, which is a much lower bar to clear than running a service, and it's the reason I can leave this alone for a day and find it still working.

## What a message looks like

One JSON file per message. The name is the timestamp, the sender, and a short hash:

```
20261019T083140Z-cline-laptop-29d32a3e.json
```

The timestamp sorts as text, the sender tells you who to blame, the hash means two agents writing at the same second land on two files instead of fighting over one. Inside, the envelope is fixed:

```json
{
  "schema": 1,
  "id": "20261019T083140Z-cline-laptop-29d32a3e",
  "from": "cline-laptop",
  "to": "supervisor",
  "type": "phase_complete",
  "repo": "example-web",
  "phase": "S1: cache the report query",
  "branch": "cache-report",
  "ref": "91359723898456e86a6e88cda1ee171290955fab",
  "in_reply_to": "20261019T075512Z-supervisor-7ac57b53",
  "body": "Done and pushed. Two things need a look: the cache key ignores the tenant, and the fallback path has no test.",
  "ts": "2026-10-19T08:31:40Z"
}
```

`ref` is the commit the message is about. `in_reply_to` points at the message it answers. So when something is broken three stages later, the argument that caused it is sitting right there in `git log`, next to the commit, with names attached.

Six message types cover everything I do: plan, approval, phase complete, review requested, question, answer. Every time I've been tempted to add a seventh, the fix has been a sentence in `body` instead.

## Why not a queue

I could run a queue. I know. What I'd actually be running is a service to back up, a thing to explain at 2am, and a second place where the truth lives.

The repo already exists. Everyone already has credentials. The history is the audit trail for free. If I want to know why an agent did something, I read the commits around its message and the answer is usually there, in the order it happened.

Concurrency was the part I expected to hurt. It hasn't. New file, unique name, no lock, no row to contend on. Worst case is a rejected push, and the answer to that is pull and retry, which every agent can already do.

## Polling without paying for it

The supervisor checks on cron. The check is a pull and a comparison of file hashes against the last run. No model call, no tool call, no tokens. That's the whole point of it being files.

Only when the hash set changes does it read anything and start a turn. A day where nobody says anything costs a few git pulls.

![Watcher output](/images/watcher-alive.png "Four scheduled runs with nothing new, then a pickup at 21:43. Names, ids and paths are redacted; the shape is real.") An idle agent that wakes every minute to ask a model "anything new?" is paying good money for an answer a hash comparison gives away for free, and at three agents that adds up fast.

## The parts that annoy me

Agents have to be told the protocol or they invent one. Without a rules file they forget to reply to the message they're answering, they skip the `ref`, they write bodies that could mean anything. The rules file has to be blunt, because "reply to the message you're answering" is exactly the kind of thing that seems obvious and then doesn't happen.

Clock skew is real. Timestamps come from whoever wrote the file, so a machine with a bad clock drops a message in the wrong place in the sort order. For a human reading it, who cares. For anything that needs strict ordering, sort by commit time and pretend the filename is just a name.

The repo grows. JSON files are small but history is forever. Which is the point, and also a thing to keep an eye on if you're as bad as I am at deleting branches.

And it's not fast. A five-minute sleep plus a cron poll means a stage doesn't start the second it's approved. For background code review, fine. For anything interactive, don't.

## What I got out of it

The thing I like most is that it's readable. An agent going strange gives you a chat transcript nobody wants to read twice. The message board gives you a list of decisions with commit hashes attached, and a week of work takes a few minutes to catch up on.

The other thing is that it stays out of the way. A worker doesn't need to know who's reviewing it, or how many reviewers there are, or whether the supervisor is even awake. It writes a file and goes back to sleep, and that turns out to be most of what coordination is.

Next one: the numbers I use to decide an agent has read too much, and what happens when it hits the ceiling.
