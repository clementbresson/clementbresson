---
title: "Slow coding agents? Time your hooks"
description: "Lint, tests, local instances, reviews: the guardrails wired into hooks end up slowing your agents down. Have them count and time their tasks."
pubDate: 2026-11-26
tags: ["ai-harnesses"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7531786761019260929/
sources:
  - title: "Hooks reference"
    author: "Anthropic"
    url: https://code.claude.com/docs/en/hooks
draft: false
---

Are your coding agents slow? Before blaming the model... look at your [hooks](https://code.claude.com/docs/en/hooks).

To keep agents on track, we stack up guardrails:

- [custom lint rules](/blog/architecture-rules-that-break-the-build/);
- all kinds of tests;
- [local instances](/blog/fresh-local-instance-and-observability-for-ai-agents/);
- [review rounds](/blog/ai-review-loop-specialised-agents/);
- and so on.

All of it wired into hooks.

And it works really well... until everything becomes **slow**.

![Where does a coding agent's time go? 5% on development, 95% on tests and reviews (lint, e2e, hooks, review rounds).](./agent-time-en.svg)

## We don't observe our agents

The problem: we have observability on production, but rarely on our agents. We don't know where the time goes.

## The fix is very simple

Ask your agents to count their tasks, time them, and analyse the result.

You may stumble on a few horrors (for example: a whole battery of end-to-end tests run on every tiny iteration...).

Then it is up to you to optimise for your context. That is typically the kind of harness tuning [I do with the teams I work with](/work-with-me/).

But at least, you will know :)
