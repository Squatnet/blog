---
title: "Training that knows when to stop"
date: 2027-01-08T21:30:00+00:00
draft: true
tags: ["sysscheduler", "gpu", "training", "selfhosted"]
summary: "Filler jobs that only run when the GPU would otherwise be idle, a pause file instead of a kill signal, checkpoints that survive until morning, and reaching the box without opening it up."
---

Most of the jobs in this series want to finish by morning. Training runs want something different. A post-training run, a LoRA fine-tune over a prepared dataset, is useful whenever the card is free and harmful the moment it is in someone's way. The preference is simple: use the night, use the weekend, use any idle Tuesday evening, and stop the instant real work shows up.

That makes it the worst fit for a normal queue. A normal queue starts a job and runs it to completion or timeout. Run a training job that way and it either monopolises the GPU for hours past the point where anyone wants it, or it gets killed at the first interruption and loses everything since the last checkpoint. SysScheduler grew a second class of job for this, and it is the piece I am happiest with.

## Fill if idle means idle

A filler task is a standalone command task with two extra flags. The first, fill-if-idle, is stricter than low priority. Priority is still a contest the job could win; fill-if-idle means the job only starts when no other exclusive-GPU work is queued, running, or being held by a service. Nothing. The card would genuinely sit dark otherwise. A prompt submitted at midnight jumps it, an image batch jumps it, a pinned game server holding the card blocks it, and no priority setting on the training job changes any of that.

The second flag, preemptible, covers the other direction: the job is already running when work arrives. Service-bound jobs are never preempted, that rule from the handoff post still holds, but a standalone filler job can be asked to pause. Only standalone jobs, and only filler ones. The exception is fenced off so it cannot leak into the general batch behaviour.

Time windows do the rest of the daytime protection. The training task runs 18:00 to 08:00 on weekdays and all day at the weekend, with the interactive override off, which makes the window a hard edge rather than a start condition. If the run is still going at 08:00 on a Monday, the window closing pauses it, and it resumes the following evening. The working day never inherits an overnight training run by accident.

## Pause is a file, resume is a habit

The pause mechanism is deliberately dull. The scheduler creates a file called `pause` in the job's output directory. The training script polls for it, and when it appears the script saves a checkpoint, model and optimiser state and step number, into that same directory, and exits cleanly with success. The scheduler then requeues the same job row, marks it as preempted and to resume from checkpoint, deletes the marker, and relaunches it later when the GPU is idle again. The job's output directory survives the whole cycle, because the checkpoint lives there and the relaunch points back at it.

A grace period covers a script that ignores the marker. Ten minutes by default in my configuration: if the pause file has been sitting there that long with no exit, the process tree is killed and the job resumes from the last periodic checkpoint instead. Periodic checkpoints matter for exactly that reason, and they get capped, `save_total_limit` small, because a checkpoint is gigabytes and outputs are pruned by retention.

The contract sounds like a lot of faith to place in the script, so I tested it with a stand-in first. `smoke_train.py` simulates training steps with no ML dependencies at all: it writes a checkpoint file, checks for the pause marker before each step, and resumes from its last step on startup. Point a throwaway task at it on an evening, submit an image job, and you can watch the whole cycle in the job page: pausing, preempted, will resume from checkpoint, the image runs, training resumes and completes. Only once that behaved did the real trainer get the same task shape: a Hugging Face Trainer loop with PEFT LoRA, in its own virtual environment, because SysScheduler's own environment stays lean and the task entry point names the training interpreter by absolute path.

On a 12 GB card the sizing is honest rather than ambitious. Small models train in bf16 LoRA. A 7 or 8 billion parameter model needs QLoRA with 4-bit loading to fit at all. Models and datasets are placed on the box by an admin, one folder per model under a configured root, outside the output directory so retention pruning can never touch them, because the browser upload path caps at 25 MiB and nobody is uploading a dataset through it. The trainer is a scaffold with stated limits: completion-only loss, no packing, no DPO stage, no eval split yet. Those are follow-up tasks in the same queue, chained from a job's output.

## Reaching the box without opening it up

None of this is much use if I have to be on the LAN to submit a job, so the last piece was exposure, and the design goal was to not open the box up to do it. SysScheduler binds to loopback on the Windows machine only. PM2 supervises the app together with a Tailscale Serve tunnel, which publishes the app to the tailnet on port 8443, chosen because 443 on that box already belongs to another service. The public hostname, `scheduler.squatnet.co.uk`, is an nginx vhost on my main server terminating TLS and proxying over the tailnet to that endpoint. A browser needs nothing but the hostname and a squatnet login. There is no second account system, no IP allowlist to maintain, and the app itself never touches a network interface beyond loopback.

Production got its own OIDC client and its own session secret, separate from the development setup on the Linux box, because reusing development credentials on the machine that holds the GPU is the kind of shortcut that feels fine right up until it does not. The tunnel is also deliberately independent of the Minecraft tunnel on the same box: if the game server and its WSL plumbing die, the scheduler stays reachable, and if the scheduler dies, the game does not notice.

## What it still is not

SysScheduler is a single node with a SQLite database and an exclusive-GPU policy. It will not share a card between tenants, it will not spread work across machines, and it has no quotas and no billing. Windows still owns a couple of traps that the code can only respond to: a killed process leaving VRAM held, Docker Desktop memory the fit check cannot see, which is why RAM claims carry a six gigabyte headroom. Output retention is an admin pressing a button after checking the storage page, not a policy engine.

I can live with that list. A good GPU was idle for a third of its life and in everyone's way for another third, and the fix turned out to be a timetable rather than a bigger machine. The GPU has a night shift now. Batch work belongs to it, training fills its gaps and leaves when asked, and during the day the card is either doing interactive work or sitting quiet, which is the correct state for a card nobody is using. The work gets done by morning, the failures arrive as notifications with reasons attached, and I stopped timing my evenings around a terminal.

That was the whole reason to build it. The rest is bookkeeping.
