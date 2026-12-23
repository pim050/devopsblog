---
title: "Rolling back Flux, to test one PR."
date: 2026-12-23T22:07:47+01:00
draft: false
categories: ["devops-blog"]
tags: ["homelab","kubernetes","gitops","fluxcd","renovate"]
---
This is a follow-up to my last post, where Renovate opened four PRs for one Flux update. I explained that the single Flux PR was the only one you need. But I hadn't actually proven it. So tonight I rolled Flux back and let it update again.

**First, the fix.** I'd written about the Renovate fix, but it wasn't in my repo yet. Oops. I added the `packageRules` block to `renovate.json` and pushed it. This is the full file now:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "kubernetes": {
    "fileMatch": [
      "\\.yaml$"
    ]
  },
  "packageRules": [
    {
      "matchManagers": ["kubernetes"],
      "matchFileNames": ["clusters/**/flux-system/**"],
      "enabled": false
    }
  ]
}
```

The `kubernetes` part makes Renovate scan every `.yaml` file. The `packageRules` part makes it skip the Flux folder, so only the flux manager handles Flux.

**Then the rollback.** With GitOps you don't touch the cluster directly. You change Git, and Flux follows. So I reverted the commit from the old Flux PR:

```bash
git revert --no-edit d17275c
git push
flux reconcile kustomization flux-system --with-source
```

A few seconds later all four controllers restarted, on the old versions. Flux downgraded itself, just from a commit.

Then I waited for Renovate. It runs on the hour, and I pushed the revert at 21:59. The PR came in at 22:00. Lucky by about a minute, otherwise I'd have waited another hour.

This time there was **one** PR. No duplicates, so the fix works. I merged it, and Flux upgraded itself again:

| | before | rollback | after |
|---|---|---|---|
| Flux | v2.10.2 | v2.10.1 | v2.10.2 |
| helm-controller | v1.7.3 | v1.7.2 | v1.7.3 |
| kustomize-controller | v1.10.3 | v1.10.2 | v1.10.3 |
| notification-controller | v1.10.2 | v1.10.1 | v1.10.2 |
| source-controller | v1.10.3 | v1.10.2 | v1.10.3 |

One PR, all controllers updated. Even source-controller, which I'd missed in my last post.

**What I learned:**

- The single Flux PR really does cover everything. Looking back, PRs 2 to 4 from last time changed nothing when I merged them. PR 1 had already done the work.
- A rollback in GitOps is just a `git revert`. That's a nice feeling.
- Testing something this big needs even more care next time. Flux runs everything in my cluster, so one commit downgraded all of it at once. In my homelab that's fine. On a real cluster, I'd want a plan before pushing.
