---
title: "Skills that make my client autonomous on their code"
description: "Init, task start, safe work, wrap-up, release: tailor-made skills so my client can iterate alone on simple tasks, safely, while I focus on the core."
pubDate: 2026-11-20
tags: ["ai-harnesses", "fractional"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7529588187078291456/
sources:
  - title: "Extend Claude with skills"
    author: "Anthropic"
    url: https://code.claude.com/docs/en/skills
draft: false
---

At one client, I work less and less... and they work more and more.

And that is a good thing for them (and for me)!

## A new way of working

We are testing a new way of working: I set up [skills](https://code.claude.com/docs/en/skills) for them, so they can be autonomous (as safely as possible) on tasks where:

- I add little value;
- they know what they want, and want to iterate alone, without pointless back-and-forth.

Examples: changing the design of a marketing landing page, changing wording, changing header/footer items...

## Tailor-made skills

Of course, to avoid going off in every direction, I frame things upfront and build something tailor-made:

- an init skill, to make sure they have everything they need on their machine (with instructions to install what is missing, without going through me);
- a skill to start a fresh task (updates the local repo, starts a clean branch);
- a skill to work safely: no business logic change, no side effect, a warning at the slightest doubt, and so on;
- a skill to finish a task, with [reviews](/blog/ai-review-loop-specialised-agents/) that head off the slightest risk and in-depth checks;
- a production release skill (yes, really), if the whole CI is green and they have confirmed in preview that everything is fine.

We go step by step, because there **is** some risk.

But it is promising!

## Everyone wins

They are happy: they move forward without waiting for me (I only come in [one day a week, as a fractional developer](/work-with-me/)), while keeping a senior to cover their back.

I am happy: I can focus on the core and the critical things.

PS: in reality, I don't work less :) But only on things where the client does not lose money needlessly.
