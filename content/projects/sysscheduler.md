---
title: "SysScheduler"
date: 2026-12-17
draft: true
tags: ["sysscheduler"]
summary: "A local scheduler for one GPU and a night shift of batch work."
---

**Status:** active

A small local web app that supervises long-lived services on one Windows box, keeps a priority queue of batch jobs, and schedules the single GPU between tenants. Jobs run in time windows, say why they are waiting, and chain their outputs into later jobs. Training runs fill idle hours and step aside when real work arrives.
