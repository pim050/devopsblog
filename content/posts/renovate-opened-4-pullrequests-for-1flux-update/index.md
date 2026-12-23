---
title: "Renovate opened 4 PRs for one Flux update. Here's why."
date: 2026-12-23T21:42:41+01:00
draft: false
categories: ["devops-blog"]
tags: ["homelab","kubernetes","gitops","fluxcd","renovate"]
---
I added Renovate to my homelab cluster this week. Flux runs the cluster from a Git repo, and Renovate opens pull requests when something in that repo can be updated.

On its first runs, it opened four PRs, all for Flux:

1. Flux v2.10.1 → v2.10.2
2. helm-controller v1.7.2 → v1.7.3
3. kustomize-controller v1.10.2 → v1.10.3
4. notification-controller v1.10.1 → v1.10.2

It looked like four separate updates. It was actually one update, found twice.

**Why:** Flux keeps its own install in a single file, `gotk-components.yaml`. Two Renovate managers were reading that file:

- The **flux manager** scans that file by default. It sees the whole Flux release and opens one PR that bumps all controllers together. That's PR 1.
- The **kubernetes manager** I configured to scan every `.yaml` file. It doesn't know this file belongs to Flux. It just sees four container images and opens a PR for each new tag. Those are PRs 2 to 4, duplicates of what's already in PR 1.

PR 1 is the one you want. Flux reads that file from Git and upgrades itself, which is GitOps working as intended.

**The fix:** keep the flux manager, and tell the kubernetes manager to skip the Flux folder:

```json
"packageRules": [
  {
    "matchManagers": ["kubernetes"],
    "matchFileNames": ["clusters/**/flux-system/**"],
    "enabled": false
  }
]
```

Don't ignore the whole folder with `ignorePaths`, or you lose the good PR too.

**Bonus lesson:** Renovate opens at most 2 PRs per hour by default (`prHourlyLimit`). Those duplicates were taking up the slots, so the update I was actually waiting for, my bookmark app, kept getting pushed back.
