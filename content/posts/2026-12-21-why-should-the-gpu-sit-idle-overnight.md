---
title: "Why should the GPU sit idle overnight?"
date: 2026-12-21T07:40:00+00:00
draft: false
tags: ["sysscheduler", "gpu", "scheduling", "selfhosted"]
summary: "I have got one Windows box with an RTX 3060 and it spends most nights doing nothing. So I wrote a queue for it."
---

I've got a Windows box in the house with an RTX 3060 in it. 12GB of VRAM, Docker Desktop, Ollama for text, an image server for pictures, and the usual pile of scripts that each do one useful thing. During the day it earns its keep. At two in the morning it's sat there with the fans off doing nothing.

That bugged me for longer than it should have. Why is the GPU sat idle all night? And why am I making it do heavy batch work at 10am on a Tuesday while I'm trying to actually use the machine? Generating images, running prompts through a local model, converting media, the odd training run — none of that needs doing right now. It needs doing by morning. Doing it at midday is just spending the expensive hours on it.

## Batch work and interactive work don't want the same thing

A prompt I'm waiting on wants the GPU now and wants all of it. A batch of forty image variants doesn't care, wants to run for three hours on its own and be done by breakfast. Training wants longer still and needs to be interruptible without falling over when something more urgent turns up.

Making me remember to start things in the right order isn't a system. Someone has to start the right service, stop it after, notice when it fails, and make sure the machine hasn't gone to sleep halfway through. That someone was me, occasionally, and occasionally means jobs get forgotten.

So: submit the work once during the day, whenever I think of it. The queue holds it. Night jobs run at night. If something's waiting it tells you why and when it'll start. The card goes to whatever needs it next by rules decided beforehand, not by whoever remembered to click. When a job finishes or dies I get told, in the app and by email, without going to look.

## Time windows

"At night" is just a window on each task. Heavy jobs get 18:00 to 08:00 on weekdays and all day at the weekend. Submit at noon and it sits there saying waiting on window, with the next start time. At 6pm it's eligible and takes its chances against everything else.

Small thing, but it changes the daytime completely. I can chuck a batch in at lunch and go back to what I'm actually working on, and it'll still be respected at six. There's an override per task for when waiting till evening is genuinely wrong, because a blanket rule with no exceptions gets switched off the first time it's annoying.

## What SysScheduler is

It's a small local web app for that one box. It supervises the long-running services, keeps a priority queue of batch jobs, tracks what each job claims in RAM and VRAM, respects the time windows, and sends notifications to an in-app page and out through the Squatnet notification service (inbox and email). Trusted users sign in with my OIDC provider, pick a task an admin set up, fill in parameters, and watch the result turn up.

Plain stack on purpose. FastAPI and SQLite behind it, one scheduler loop ticking every two seconds, SvelteKit in front. The backend serves the built frontend so the Windows box only needs Python and Docker, no Node at runtime. Same code runs on my Linux dev box, with a different supervisor underneath. On Windows it runs under my user at logon, because as a service it'd lose the GPU and Docker Desktop, which is what the jobs need.

It came together fast. Scaffold went in on 9 December, production runbook the day after. 235 tests on the Linux dev box, all passing when I wrote this, covering the scheduler, window parser, parameter validation and so on. The Windows-only bits — VRAM actually going back to baseline after a kill, the machine staying awake while a job runs — I still check by hand on the real box. Tests on a box with no GPU can't prove those, and pretending they do is a lie waiting to bite.

## A queue doesn't fix the hard bit

The queue was the easy half. The hard half is that there's one card, it's got 12GB, and the main services all want all of it when they're running. Ollama wants it. The image server wants it. They can't both have it, and starting and stopping them between individual jobs would eat the night in model loads.

So the questions that actually matter are about the handoff. Who's got the card now? When does it move? What happens to a running job when something more important turns up? How do you know the last tenant actually gave the memory back, on Windows, where a killed process can leave VRAM held by something you can't see?

That's the next post. Short version: SysScheduler starts a service once, drains its queue, and hands the card over at job boundaries. Long version is worth writing down, because that's where all the mistakes are.
