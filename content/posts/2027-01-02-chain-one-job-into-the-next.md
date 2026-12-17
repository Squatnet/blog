---
title: "Chain one job into the next"
date: 2027-01-02T09:05:00+00:00
draft: true
tags: ["sysscheduler", "batch", "images", "selfhosted"]
summary: "Variants that fan out into separate jobs, outputs that feed the next step, and seventy-three small tools in the queue. The sprite pipeline that made SysScheduler worth keeping open."
---

The first useful thing I did with SysScheduler, once the queue behaved, was make game sprites. A prompt in, an image out, background removed, trimmed, palette crushed, traced to SVG. Four or five steps, each one a small script, each one producing a file the next step consumes. Done by hand in a terminal that is an evening of copying paths around. Done through the queue it is a series of submissions where each step starts from the previous job's output, with no terminal open and no paths copied by hand.

That last part is the whole point of this post. A scheduler that only runs jobs is a faster terminal. A scheduler that lets outputs flow between jobs turns a pile of scripts into a pipeline a person can actually operate.

## A prompt is a parameter

The boundary from the previous post is worth restating because everything here leans on it. An admin defines a task once. For the image task that means the request shape, the result mapping that turns base64 in a JSON response into `image-0.png` files, and the list of things a user may change: `prompt`, model checkpoint, steps, width, height, negative prompt, and so on. Each of those becomes a field on the Submit page, validated by type before anything runs. A placeholder that makes up the whole of a JSON value keeps its type, so `"steps": "{steps}"` submits a number rather than the text of a number. The image server cares about that distinction more than you would expect.

Users fill in those fields and nothing else. Nobody edits a request body, nobody picks an executable, nobody writes a path by hand. It makes the Submit page a form rather than a command line, which is what lets a trusted user who has never opened a terminal on this box generate a sprite without being handed shell access to a Windows machine. Their login comes from my OIDC provider, their role decides what they may submit, and the tasks remain the whole surface.

## Variants fan out into real jobs

Batch generation has an obvious shape: one prompt, several angles. Three seeds, four style variants, a grid of "what if this sprite were holding different things". SysScheduler supports that as fan-out. A submission can carry a list of variants, each one a full parameter set overriding the shared values, and the server expands it into independent jobs sharing a batch id.

Independent is the word that matters. Each variant is its own row in the queue with its own resource claim, its own timeout, its own output directory, its own retry. They respect the same GPU ledger and the same time windows as a single job, and they batch per service exactly as before, so a fan-out of twelve image jobs starts the image server once. If variant seven fails at 03:00, variants one to six are already done and downloadable in the morning, and retrying the batch retries only what failed. A script loop failing looks very different: everything after the failure is missing, and the partial state is wherever the loop happened to stop.

## Feed one output into the next job

Two parameter types do the chaining. A `file` parameter picks from curated inputs on the box: a dropdown of what is under the configured input roots, plus an upload picker with a 25 MiB cap and a sanitised filename. For an HTTP task the file travels as base64 inside the JSON body, which is how a reference image becomes `init_images` for img2img or `images:` for a vision model, without anyone hand-encoding anything. For a command task the parameter becomes a resolved path in argv.

A `job_output` parameter is the same idea pointed backwards instead of at the filesystem. It offers your completed jobs' output files in a dropdown. The server checks that you own the job, resolves the path inside that job's output directory, and hands it over in the same two ways. The sprite pipeline is then just submissions: generate, then "Remove background" with the chain set to the generation job's output, then "Trim", then "Quantize", then "Raster to SVG", each consuming the last.

There is a small honesty to add here. This pipeline was chained by hand: submit a step, pick its output, submit the next. SysScheduler does have a workflow builder for saved multi-step pipelines that advance on their own and can run on a schedule, and I use that for chains that should run unattended. The sprite steps stayed manual submissions because each step is cheap to submit individually and each one staying a visible job, with its own log and failure state, has been worth more than the automation would save. A workflow does not remove the need to say which output feeds which parameter. It just removes me from the clicking.

## Seventy-three small tools

The standard tasks pack grew out of the same pipeline. There are now 73 standalone command tasks plus five Ollama tasks (two vision, three for transcripts), seeded into the database by an idempotent script. Image utilities cover resize, trim, classic upscale, quantize, flip and rotate, background replacement, sprite sheet slicing, compression with EXIF stripped, and a favicon mode. Media tools wrap `ffmpeg` for audio conversion, audio extraction, video to GIF, and video compression. Documents cover PDF to text, markdown, docx or page images. Then there is a long tail of the things I kept re-deriving in shell one-liners: JSON, YAML and TOML formatting and conversion, CSV merge, dedupe, sort and split, base64 and URL encoding, regex test and replace, cron validation, epoch conversion, SQL and Python formatting, file hashes, markdown to HTML, email, PDF, Slack and Jira, QR codes and calendar files.

Every command task is the same shape: a script taking an input and an output, seeded as a task with typed parameters, category grouped on the Submit page. The seed script is create-only by default, so re-running it never clobbers an admin's edits, and the Ollama tasks only seed when an Ollama service is found on the box to bind them to. One detail I like: the hashing and JWT tools take their HMAC and signing keys from a *file* parameter, first line of a file in the input roots. Secrets never appear as a text parameter, so they never land in job parameters, argv lists, or logs.

The pack is not glamorous, and that is roughly the point. Any one of those tools is five minutes in a terminal. Seventy-three of them behind one queue, with outputs that chain, is a working toolbox that can be submitted from a phone as easily as from the desk.

The remaining piece of the night shift is the job type with the opposite deadline to everything so far. Training runs want to use any idle hour that is going, and then get out of the way instantly. That is the last post.
