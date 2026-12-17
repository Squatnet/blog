---
title: "One GPU, handed over cleanly"
date: 2026-12-29T19:20:00+00:00
draft: true
tags: ["sysscheduler", "gpu", "scheduling", "infrastructure"]
summary: "SysScheduler in three words, service, task and job, plus the batching rules that let one exclusive GPU serve several tenants without starting and stopping all night."
---

A priority queue tells you the order jobs would like to run in. It says nothing about the machine they have to share. On this box the machine is the whole problem: one RTX 3060, twelve gigabytes of VRAM, and a handful of services that each want the entire card.

Ollama wants it for text. The image server, a stable-diffusion.cpp build here, wants it for pictures. A game server pinned up for the weekend wants none of it and should be left alone. Somebody has to decide who holds the card, when they give it back, and how anyone can tell the memory really has been given back. That somebody is the scheduler, and it has to make those calls at two in the morning without me.

## Three words that carry the design

Everything in SysScheduler is a **service**, a **task**, or a **job**, and the split matters because the three change at different rates.

A service is a long-lived thing with a lifecycle. It is started, becomes ready, serves requests, and gets stopped. On this box that means a native Windows process for Ollama, the `sd-server` executable for images, and potentially Docker Compose stacks, WSL commands, or a game server. Services are defined by an admin in the UI. Each one carries its resource claim, expected ready and stop timeouts, and a crash policy chosen at setup time.

A task is a typed operation against a service, or a standalone command with no service at all. An Ollama task is an HTTP request: post to `/api/generate` with a prompt and a model, read the `response` field back as result text. An image task posts to `/sdapi/v1/txt2img` and writes the returned base64 images to files. A standalone task is an argv command, a script, an `ffmpeg` invocation, whatever the admin defined once.

A job is one submitted instance of a task. At submit time the job snapshots the task definition and its parameters. Editing or deleting the task afterwards cannot break work already queued or running, which sounds obvious until you have watched a queue corrupt itself because someone tidied a template mid-run.

Users interact with the middle layer only. They pick a task, fill in the prompt, the variant count, the model name from a dropdown, and submit. They never see a request body, and they never supply a command. That boundary is the security model as much as the convenience: the admin defines capabilities once, in argv lists and typed parameters, and a submitted value lands in exactly one argv element or one JSON field. There is no shell anywhere in the path, so a prompt containing `; rm -rf` is just a prompt containing `; rm -rf`.

![Services page showing service status, lifecycle and queue counts](/images/sysscheduler-services.png "The Services page: each service with its status, lifecycle, GPU claim and how many jobs are waiting behind it.")

## Start once, drain the queue, then hand over

Exclusive services are scheduled in batches. The scheduler starts a service once, runs everything queued for it, and only then stops it and offers the card to the next service. Starting the image server alone can take a couple of minutes before it answers its first request, and loading a model into VRAM is not free either. Paying that cost per job, all night, would turn the night shift into a loading screen.

Switching happens at job boundaries. A running job finishes, or fails, or hits its timeout. It is never preempted to make room, because a job halfway through writing an image file or a training checkpoint is worth more than the thirty seconds saved by killing it. Two things can end a batch early. A critical job arriving for another service stops the current batch accepting new work, and the same happens when the best waiting job elsewhere outranks the best job of the current service by a configured margin, twenty priority points in my setup. A starvation guard, two hours by default, stops one busy service holding the card forever: after that long, a waiting service may take its turn. Services marked pinned or manual ignore priority switching entirely, and an admin gets notified when one of them is the reason a critical job is still waiting.

The handoff itself needs proof. After stopping an exclusive service, the coordinator polls `nvidia-smi` until used VRAM falls back to a baseline plus a small headroom. One gigabyte of baseline and one of headroom in my configuration, which covers the desktop itself. If the memory does not come back within the release timeout, the service is marked failed and the next service is not started. Starting the next tenant on top of VRAM that may still be held is how you get a fresh process dying at "out of memory" with twelve gigabytes apparently free. Failing loudly and waiting for a human beats that failure mode, even though it means waking up to a stuck queue instead of finished work.

## Waiting should say why

The detail I did not expect to care about is the blocked reason. Every queued job carries a plain statement of what it is waiting for: the window is closed until a named time, the GPU is held by a named service, the RAM claim plus headroom does not fit what is free, the service is stopped or failed. The job page and the admin queue show it directly.

That sounds like polish. In practice it is the difference between a queue you trust and a queue you keep refreshing. "QUEUED" with no explanation is a state I would check; "WAITING_SERVICE, image server is stopped and a VRAM release timed out at 03:14" is a state I would fix in the morning. Most of the runbook is, in the end, a list of sentences of that second kind.

## Failure, with the policy chosen in advance

Things fail at night in a small number of predictable ways, and each one has a configured answer rather than an improvisation. A service crash fails the in-flight job, then applies its crash policy: restart once within a window, fail and wait for an admin, or stop. A job running far past its expected time raises a stall notification to admins once, and the hard timeout always exists behind that and always kills. The runner is a detached shim that writes its exit status to a file, so a scheduler restart mid-job reconciles from that file instead of guessing, and a job whose process died with no status is marked orphaned rather than left running forever on paper. Failed jobs get a retry button that creates a fresh job from the same snapshot.

None of this is clever. Clever would be preempting jobs, sharing the GPU between tenants, or guessing why a queue is stuck. The scheduler owns the card, finishes what it started, and says what happened. That turns out to be enough for one box and a handful of trusted users, which is the actual size of the problem.
