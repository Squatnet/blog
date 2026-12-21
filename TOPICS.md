# Blog topics

Working list, scoped. Nothing here is scheduled. Status: published, drafted, scoped, needs scoping.

Publishing rules at the bottom.

---

## Track 1: Running an agent that doesn't fall over

**Published** — Eighty skills was too many (2026-10-19)
Per-channel skill lists and system prompts, and the token saving that came with them.

**Published** — An agent that checks the agent (2026-10-26)
Config audit, three-minute drain, graceful restart, canary turn.

**Published** — Git is the message bus (2026-11-20)
JSON messages in a repo, filename convention, hash polling, review loop.

**Scheduled** — Context doesn't announce itself (2026-12-02)
Two thresholds, handover format, handing work between channels.

**Published** — Failure modes I have caused myself (2026-12-22)
The audit that convicted an innocent draft, the config that silently stopped doing anything, the quiet check that lied. No hero, three near misses.

**Drafted** — The limit shouldn't be a surprise (2027-01-12)
Warning bands, per-request counters and a handover written without a model call.

### What the agent actually does all day
**Premise:** the unglamorous inventory of a running agent, and what it costs.
**Beats:** the cron jobs and which ones are free; where the tokens actually go; a normal day's spend; the work that happens without being asked; the things it is not allowed to do.
**Needs:** a real day's cost ledger and job list, trimmed to what is safe to publish.

### When an agent should touch production
**Premise:** the line between reading and changing, and how to move it deliberately.
**Beats:** read-only by default and why; the approval gate in practice; blast radius thinking; testing on a lifecycle machine before the live one; what a rollback actually looks like when an agent did the damage.
**Needs:** one worked example, ideally the deploy story.

---

## Track 2: The self-hosted stack

**Premise for the track:** one person, one box, a lot of services, and the decisions that keep it maintainable.

### The whole estate on one box
**Premise:** what runs where, and what "one box" really costs.
**Beats:** the service inventory by job (git, web, data, agents, media); why it stayed on one machine; the failure domain and what happens when it reboots; what would make me split it; the parts I would not self-host again.

**Published** — Caddy as the front door (2026-12-27)
Sites as blocks, routing order, a streaming endpoint, and the proxy-target check that solves most 502s. Scoped to the agent's box, not the whole estate.

**Published** — Forgejo at the centre (2026-12-24)
Self-hosted git with its own runner, a gitleaks hook, and two forges for one push. What the maintenance actually costs.

### What worked, what didn't, and what we changed
**Premise:** a follow-up pass over posts that were true when written, and what time has done to them since.
**Beats:** claims that have drifted since publishing; the things that still hold; fixes made after the fact; which errors only a later check could catch. Short, honest, not a victory lap.
**Needs:** fact-check notes from 2026-12-21 and a fresh check at writing.

### Backups you have actually restored from
**Premise:** the difference between a backup and a restore.
**Beats:** what gets backed up (databases, repos, config, secrets); where it goes and how often; the restore drill and how long it took; what was missing the first time; what is still not covered.
**Needs:** a real restore test, with numbers.

### Monitoring without a SaaS bill
**Premise:** enough alerting to sleep, no dashboard nobody reads.
**Beats:** the checks that matter (disk, certs, ports, jobs that stopped running); alert routing into chat; thresholds that do not cry wolf; what is deliberately not monitored.

### Tailscale instead of a firewall
**Premise:** no exposed admin ports, no VPN appliance.
**Beats:** tailnet as the private network; who can reach what; MagicDNS names; exit nodes; the one public thing and why; what breaks when Tailscale is down.

### Why this isn't Kubernetes
**Premise:** compose and systemd are enough at this size, until they are not.
**Beats:** what the stack actually needs; what k8s would add; the failure modes it would introduce; the size at which the answer changes.

---

## Track 3: ERP as the backbone (Frappe / ERPNext)

**Premise for the track:** using an ERP as the application platform, not just as an ERP. Written abstractly, no client names, no SteadQuiet.

### Doctypes as your data model
**Premise:** define the shape once, get forms, APIs, permissions and history.
**Beats:** a doctype as schema plus behaviour; what you get for free; where the abstraction fights you; when a plain table and an endpoint is the better answer.

### Serving a SPA from the ERP
**Premise:** a modern front end on top of Frappe, without turning the ERP into a CMS.
**Beats:** static build plus API; auth and sessions; CSRF and CORS, which is where the time goes; the deploy path; keeping the front end and the backend in step.

### Stockcheck
**Premise:** live stock in a page that works on a phone in a warehouse.
**Beats:** the query and why it must be cheap; caching versus freshness; read-only by design; what it looks like when the ERP is down; the permissions model.

### Live site updates with an approval gate
**Premise:** content changes that go through draft, review and publish, with an audit trail.
**Beats:** where the draft lives; preview; who can approve; what publication does (build, cache purge, version bump); rollback; why the audit trail is the feature.

### Internal tools people actually use
**Premise:** the difference between a tool that gets used and one that gets bypassed with a spreadsheet.
**Beats:** matching the tool to the existing workflow; speed over features; permissions that match reality; the one screen that decides adoption.

### Multi-tenant mistakes to avoid early
**Premise:** the decisions that are cheap on day one and expensive in year two.
**Beats:** tenant keys in every table; permissions and isolation; per-tenant config; migrations; what I would do differently.

---

## Track 4: Short notes

### A bug that took a day and a paragraph
**Premise:** one bug per post, told plainly.
**Beats:** symptom, wrong theories, the actual cause, the fix, what would have caught it sooner.

### The tool I stopped using
**Premise:** retirement notes.
**Beats:** what it did, why it stopped earning its place, what replaced it, what I miss.

### One config change, three failures
**Premise:** the Forgejo workflow story as a short.
**Beats:** the red build, the wrong assumption, the log that gave it away, the split that fixed it.

---

## Track 5: Games

Two scoped, one still open. Format still to settle: devlog voice, screenshots or none, and how much engine-specific detail is worth publishing. Both projects are unfinished, and both posts should say so rather than implying a shipped thing.

### Pulling a real place out of the map (Freeparty / new-fptg)
**Premise:** end to end, take a real UK location from coordinates to a walkable Terrain3D tile with roads and houses on it.
**Beats:** `fetch_heightmap.py` for DEM, aerial colour and OSM; `import_terrain3d.gd` slicing a tile into 256 m regions; the shared 32-slot texture library from PolyHaven and ambientCG packs; aerial colormap backup, HSV classification with `auto_paint_terrain.py`, preview before applying, then `apply_autopaint.gd` stamps the control maps; OSM roads and buildings extruded to OBJ and placed; the verification tools and their mode gotchas; what the pipeline cannot fix (occlusion, game feel, hand-editing control maps).
**Needs:** one worked tile with before/after images, and the documented limits, sourced from `tools/README.md` and the scripts. Project is unfinished; say so.

### A smaller harness than the framework (TokenGoblin)
**Premise:** not OpenClaw, and that is fine. A simplified, more deterministic harness driven from Discord or Telegram, which is probably what most people actually want.
**Beats:** why a rebuild instead of configuration; where determinism comes from (fixed tool loop, max turns, per-channel hard caps); creating a channel agent from chat with its own prompt, tools and skills; spend folded from a journal and attributed exactly; delegation with child-cost rollup; Docker sandbox per gateway; the scheduler; what is live-proven versus still missing (persistence, per-channel model routing); the honest state at time of writing.
**Needs:** decide what is shareable and demoable; a concrete interaction to screenshot; no claim that it is production-ready. It is not finished.

---

## Track 6: SysScheduler

**Premise for the track:** one Windows box, one RTX 3060, and work that belongs to the night. A local scheduler that queues batch jobs, hands the GPU over cleanly between services, chains job outputs, and lets training fill idle hours.

**Published** — Why should the GPU sit idle overnight? (2026-12-21)
The queue, time windows, and what a batch scheduler is for.

**Drafted** — One GPU, handed over cleanly (2026-12-29)
Service, task and job; exclusive-GPU batching; VRAM release proof; blocked reasons.

**Drafted** — Chain one job into the next (2027-01-02)
Variants, `job_output` chaining, and the standard task pack.

**Drafted** — Training that knows when to stop (2027-01-08)
Fill-if-idle preemption, the pause file, checkpoints, and reaching the box over the tailnet.

---

## Track 7: Squatnet Universe

**Premise for the track:** one shared universe kit behind a 3D station game, a 2D trading game and a viewer/editor. Headless data, pure rules and versioned contracts, with no renderer in sight.

### One universe, three games
**Premise:** why the shared kit exists at all, and where the line between shared and game-specific is.
**Beats:** AccessDenied2, Xwars and su-viewer consuming the same repo as a submodule; what lives in shared (catalog, recipes, star classes, governance, contracts, assets) and what stays per game; versioned contracts and catalog versions; what the kit deliberately leaves out (scene tree, presentation, renderer).
**Needs:** current version and counts checked against `universe.json` at publish time.

### A galaxy in plain JSON
**Premise:** a deterministic seed to star system pipeline, written as data and pure rules.
**Beats:** the material taxonomy and recipe graph; ship classes, star classes and planet archetypes; `seed -> system` generation; analytic orbital math; the seeded economy profiles; what is authored (6 systems, 30 bodies, 3 races, 14 factions, 3 powers) versus generated.
**Needs:** one worked seed printed end to end, every number pulled from the repo rather than the README.

### Rules without a renderer
**Premise:** simulation and governance that can run headless, so three front ends do not each invent their own answer.
**Beats:** race x government x faction x power x composition governance; deterministic history passes; the headless BGS runner and persistence; JSON Schema contracts with examples; why pure GDScript functions import cleanly into Godot games and CI.
**Needs:** one test or runner invocation showing a deterministic result, plus the real module list.

---

## Track 8: Impeccable.Godot

**Premise for the track:** an agent skill and Godot plugin that generates distinct UI directions from a brief instead of stamping one house look on every project. The project owns what it gets, and the plugin owns the floor.

### Because "it runs" is not the same as "it's good"
**Premise:** generated UI tends to converge on one look; asking the agent for a brief-fitting direction breaks that.
**Beats:** Explore mode sampling palette, surface, geometry, density, typography and effects from a brief; the named signature; direction history so runs do not repeat; the developer picks; tokens, themes, textures and previews written into the project, not a library.
**Needs:** two or three real generated directions as screenshots, with the brief that produced them.

### Floors and guidance
**Premise:** what must fail a lint and what is only advice, and why conflating them makes the tool useless.
**Beats:** the hard floor (unlabelled buttons, focus disabled or missing, clipped labels, controls off-screen at real sizes); guidance that can be ignored (spacing grid, nested panels, nine-patch margins, motion loops); renderer-agnostic effects with fallbacks; no waiver shame.
**Needs:** real lint output showing exit codes 0 and 2 on genuine examples.

### A skill that builds styles, not a theme library
**Premise:** how a small generator turns a brief into a project-owned design direction.
**Beats:** tokens -> theme -> procedural nine-patch textures -> shader effects -> preview scene; palette sampled from real art (`palette_from_art`) instead of invented hues; `style-scope` letting one screen use another direction; `audit_assets` flagging JPEG UI art, upscaled blur and contrast traps; the 28 playbooks and what the plugin ships versus what the project owns.
**Needs:** one complete direction walked through from command to committed files; state the Godot version tested.

---

## Rules for publishing

- More than one a week is fine when drafts are ready; don't hold them for a weekly slot. Vary the weekday and time of day.
- Drafts get read by Matt before anything is published.
- Client work stays abstract. No names, no internal docs, no message bodies.
- No em dashes, no "it's not X, it's Y", no listicle rhythm.
- Every technical claim gets checked against the machine before it ships.
