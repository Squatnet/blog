---
title: "Why should the GPU sit idle overnight?"
date: 2026-12-21T07:40:00+00:00
draft: true
tags: ["sysscheduler", "gpu", "scheduling", "selfhosted"]
summary: "One Windows box, an RTX 3060, and work that kept waiting for the daytime. SysScheduler starts with a queue, a set of windows, and the idea that most batch work belongs to the night."
---

There is a Windows box in the house with an RTX 3060 in it. Twelve gigabytes of VRAM, Docker Desktop, Ollama for text, an image server for pictures, the usual collection of scripts that do one useful thing each. During the day it earns its keep. At two in the morning it sits there with the fans off, doing nothing at all.

That stuck in my head for longer than it should have. Why should the GPU sit idle overnight? And why, in the other direction, was I asking it to do heavy batch work at ten on a Tuesday morning, while I was trying to use the same machine for interactive work? Generating a pile of images, running a batch of prompts through a local model, converting media, trying out training runs: most of that work has a deadline of "by morning" rather than "right now". The daytime hours are the expensive hours to spend it in.

## The wrong shift for most of the work

Interactive work and batch work want opposite things from the same card. A prompt I am waiting on wants the GPU now, and wants it to itself. A batch of forty image variants wants nobody watching it, wants to run for three hours without me hovering, and wants to be finished by breakfast. Training wants even more time than that, and it wants to be interrupted without complaint whenever something more urgent shows up.

Putting all of that through one person remembering to start things in the right order at the right time is a poor arrangement. Somebody has to start the right service, remember to stop it afterwards, watch for failures, and check that the machine did not fall asleep halfway through. I was that somebody, intermittently, and intermittently is exactly how jobs get forgotten.

The shape I wanted was simpler. Submit the work once, during the day, whenever I happen to think of it. The queue holds it. Jobs that belong to the night run at night. A job that is waiting says why it is waiting. The card goes to whoever needs it next according to rules chosen in advance, rather than according to who remembered to click something. When the work finishes or fails, I get told, in the app and by email, without having to go and look.

## Windows, in the scheduling sense

The mechanism for "at night" is a time window on each task. The usual one for the heavy jobs is 18:00 to 08:00 on weekdays, and all day at the weekend. A job submitted at noon with that window shows as waiting on the window, with the next start time next to it. At 18:00 it becomes eligible and competes for the card on merit.

That sounds like a small thing, and it is, but it changes the daytime conversation completely. The box stops being a machine I have to time things on. I can submit a batch at lunch, close the lid of whatever I am actually working on, and know the batch will still be respected at six. An interactive override exists for the cases where waiting until evening is genuinely wrong, task by task, because a blanket rule with no exceptions tends to get switched off entirely the first time it is inconvenient.

## What SysScheduler is

SysScheduler is a small local web app for that one box. It supervises long-lived services, keeps a priority queue of batch jobs, tracks what each job claims in RAM and on the GPU, honours the time windows, and its notifications go to an in-app page and out through the central Squatnet notification service (inbox and email). Trusted users sign in through my existing OIDC provider, pick a task an admin defined, fill in its parameters, and watch the result land.

The stack is deliberately plain. A FastAPI backend with SQLite underneath, a single scheduler loop ticking every two seconds, and a SvelteKit frontend. The built frontend is served by the backend itself, so the Windows box needs Python and Docker and no Node at runtime. The same code runs on my Linux dev machine for development, with a different process supervisor underneath. On the Windows box it runs under the interactive user at logon, because a Windows service would lose the GPU and Docker Desktop context the jobs depend on.

It came together quickly. The scaffold went in on 9 December and the production runbook, covering how the box is reached from outside the house, the day after. There are 235 tests covering the scheduler logic, the window parser, parameter validation and the rest, all passing on the Linux dev box at the time of writing. The Windows specific behaviour, VRAM coming back to baseline after a kill and the machine staying awake under a running job, still gets checked by hand against the real box. A test suite on a machine with no GPU cannot prove those, and pretending otherwise would be a quiet lie waiting to happen.

## A queue alone does not fix the GPU

The queue was the easy half to describe. The hard half is that there is one GPU, it holds twelve gigabytes, and the main services on the box each want all of it while they are running. Ollama wants the card. The image server wants the card. They cannot have it at the same time, and starting and stopping either of them between individual jobs would burn minutes of the night on loading models in and out.

So the interesting questions are less about the queue and more about the handoff. Who owns the card right now? When does it move? What happens to a running job when something more important arrives? How do you know the previous tenant has actually given the memory back, on a Windows box where a killed process can leave VRAM held by something nobody can see?

That is the next post. The short version is that SysScheduler starts a service once, drains its queue, and hands the card over at job boundaries. The long version is worth writing down, because the handoff is where all the mistakes live.
