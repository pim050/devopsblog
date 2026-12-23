---
title: AI is a crutch.
date: 2026-12-24T00:00:00+01:00
draft: false
toc:
  enabled: false
categories:
  - devops-blog
tags:
  - ai
  - devops
  - kubernetes
  - fluxcd
  - gitops
  - study
  - kubecraft
---

## From crutch to coach

The use of AI won't go away. It's always right around the corner, available like a best friend who always has your back.

But the further I got on my path into DevOps, the more it started to hurt my actual growth, whispering parts of the solution in my ear. This needed to stop. But how?

I've crossed off enough fundamentals that I should be able to set up a DevOps application through Flux, maintained by Git. A hard task, but one that will get easier through repetition, if I take the steps under my own steam, without AI.

So I didn't delete the agent. I made it get involved even more than it was.

## Claude Coach

After some thought on how I wanted to approach this, I came up with Claude Coach and set out on a capstone project for KubeCraft: implementing Audiobookshelf.

Claude Coach in short:

- **I'm the engineer:** I design, write, debug and fix everything in the assignment.
- **Claude keeps the logbook and helps with tools:** Claude records what I do and answers general Git and tooling questions.
- **No hints or solutions:** if I'm stuck, Claude points me to a Kubernetes docs page, nothing more.
- **Claude doesn't touch my solution:** no writing or reviewing the manifests, and no commands against the cluster.
- **Claude asks what I've learned** at each insight, fix or finished stage, and writes it down in my own words.
- **Explanations come only after a stage is solved**, marked as Claude's.
- **Everything is marked:** (c) from Claude, (d) from the docs, (m) from my memory or notes, and anything unmarked is in my own words.
- **No secrets** in the log or the chat.

## How it went

This resulted in a tough learning experience. I hadn't been visiting the official documentation as much as I should have.

The best example: getting the ports to connect from inside the pod to my localhost. Before, I would have asked AI and had a fix in a minute. Now Claude only pointed me to the docs, and I had to work it out myself.

It's been humbling, in a good way, and I realized that growth comes from repeating these steps.

I'll keep using Claude Coach in future projects, and hopefully the notes will show my growing understanding.