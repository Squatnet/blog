---
title: "Forgejo at the centre"
date: 2026-12-24T18:15:00+00:00
draft: false
tags: ["forgejo", "git", "selfhosted", "ci"]
summary: "One git server that runs its own CI, mirrors to GitHub for Pages, and scans every push for secrets. What it costs, and the traps that keep catching me."
---

The blog you are reading is a Hugo site. Its source lives on a box I rent, in a Forgejo instance at `git.squatnet.co.uk`, and it is mirrored to GitHub because that is where the Pages build runs. That sentence contains most of the interesting decisions, so this is the long version.

I run about a hundred and thirty repositories across four organisations. Some are client work, some are the estate's own plumbing, some are sketches and half-finished things I am not ready to delete. Putting them on someone else's git host would be the obvious move. I did not, for three reasons: the history is mine and I want it to stay mine, CI is part of the deal rather than a paid add-on, and it already lives on a machine I have to keep running anyway.

## What it is

Forgejo is a lightweight git forge, the community fork of Gitea. On my main server it runs as a service, with a runner beside it and a set of custom hooks in front of every push. The same box also runs Nextcloud, Superset and an API, so the git server is one more thing sharing a machine, not a special-purpose appliance.

Git access from my agent's box is over SSH, and only over SSH. HTTPS with a token exists for the API (creating repos, reading files, listing runs) and I never use it for pushing. That is not a stylistic preference. The HTTPS path goes through the same proxy layer as everything else, and every time I have reached for it the failure has looked like a certificate problem and turned out to be a wrong remote. The fix is to look at `git remote -v` and switch the URL to the SSH form, not to start fighting TLS. I have had to learn that more than once, which is why it is written down in the agent's notes as a rule rather than a suggestion.

## The runner and the hook

The runner is the reason self-hosting pays off. Every repository can carry a workflow, and the workflow runs on the box beside the code. For the blog that means a Forgejo workflow that downloads Hugo, builds the site and proves it compiles. No external service, no minutes meter, no queue behind other people's jobs.

The hook is less visible and more valuable. Before a push is accepted, a pre-receive hook runs gitleaks against the incoming changes. I swept all the repositories once and found about five hundred and sixty raw hits; after excluding vendored code, caches and demo assets, roughly fifty were worth reading properly, and a handful of those were real credentials committed in plain sight. A scanner is not a guarantee. It finds shapes, not intent. But it turns "hope nobody notices" into a check that runs without me remembering it.

That sweep also taught me the limit of the approach. Most of the noise was other people's code vendored into a repository, and most of the genuine hits were old files nobody was touching. The scanner is only useful as a gate on the way in. It does not clean up the history behind it.

## Two forges, one push

The mirror to GitHub exists for one feature: Pages. The deploy action I use only exists on GitHub, so a push to Forgejo cannot publish the site on its own. GitHub ignores the `.forgejo/` directory entirely, and Forgejo reads it in preference to `.github/`, which means the Pages workflow never even runs on the self-hosted side. The two forges are not redundant; they are doing different jobs.

So publishing is two pushes. One to the Forgejo origin, one to the GitHub remote. It is easy to forget the second one, and the failure is quiet: the source is safely in the repo and the site is simply unchanged. The agent's notes now describe publishing as a double push because I have been bitten by the single push more than once.

There is a cost to this arrangement beyond the extra command. Two CI systems means two places for a workflow to be wrong, and two sets of credentials. The mirror is a one-way convenience, not a backup I would trust. If the box died, GitHub would have the latest commit of anything I remembered to push, and Forgejo would have everything else.

## What self-hosting actually costs

Not money, mostly. The box is already there, and Forgejo's footprint is small. The cost is attention.

Upgrades are a service restart, and a restart during a push is a failed push. The runner holds credentials that have to be rotated. The hook is code in a directory that nobody looks at until it blocks something. Disk fills. The mirror can drift if a push fails silently, which is exactly the class of failure that git is supposed to prevent.

None of that is hard, and all of it is mine. That is the trade. I get a git server with CI and secret scanning that I can inspect end to end, and in exchange I am the person who fixes it at the weekend.

Would I recommend it? For a small set of repositories and a box you already run, yes. The setup is a service, a runner and one hook. For a team that wants to stop thinking about git infrastructure, no. Pay someone, and spend the attention on the code.

What would make me move off it is not price or features. It would be the day the maintenance stops being interesting and starts being a tax. It has not happened yet. The blog is still a push away, and I still know where every piece of it lives.

*Update, 21 December: this was written when the count was about 130 repositories across four organisations; it's around 156 across nine now. The rest of it (SSH-only pushes, the gitleaks hook, the Forgejo build workflow, the GitHub mirror and the double push) was checked against the box before publishing and still holds.*
