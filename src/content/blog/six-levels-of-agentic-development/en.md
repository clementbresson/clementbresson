---
title: "The 6 levels of agentic development"
description: "From level -1 (no foundations) to the dark factory: the 6 levels of agentic development, and the two signals that tell you when to move up a level."
pubDate: 2026-11-19
tags: ["ai-harnesses", "ai-era"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7529259712026951682/
sources:
  - title: "How Claude remembers your project (CLAUDE.md)"
    author: "Anthropic"
    url: https://code.claude.com/docs/en/claude-md
  - title: "Orca — The agent development environment"
    author: "Stably"
    year: 2026
    url: https://orca.dev/
draft: false
---

Agentic development is not all or nothing. Here are the 6 levels I see, and how to move from one to the next.

## Level -1: no foundations

Scattered business rules, no architecture, no tests, no clean test environment...

Forget agents. Work on the foundations and [clean up the codebase](/blog/rigorous-codebase-best-ai-harness/). Otherwise they will just reproduce the worst (which you may not even know how to recognise yet).

## Level 0: a healthy codebase

Healthy codebase, solid architecture, developers ship cleanly. Everyone uses LLMs here and there, in their own way.

Lay down the start of a harness: [CLAUDE.md / AGENTS.md](https://code.claude.com/docs/en/claude-md) files, tests + lint + tsc in the hooks. Formalise your architecture rules, add [ESLint rules](/blog/architecture-rules-that-break-the-build/) (or equivalent) to make them unbreakable, add [ADRs](/blog/architecture-decision-records/), and so on.

## Level 1: agents do, you watch

Most features are done by agents, but you have to watch along the way. Quite a few small problems here and there, and a careful review is needed at the end.

The first gains arrive. **Every** deviation by an agent must become impossible the next time: every imprecision, every vague rule, every shaky architecture. Don't let go, you are on the right track! Take every small problem as a chance to strengthen the harness.

## Level 2: real agentic development

Agents one-shot whole features, you run several in parallel all day long (I do it on [Orca](https://orca.dev/) :). You focus on the business, architecture, performance, security and product. You skim the code, with [review agents](/blog/ai-review-loop-specialised-agents/) that have already done the groundwork.

But your brain starts to give out.

## Level 3: the software factory

You no longer even start agents by hand: creating a ticket triggers them. Some trivial PRs are merged without review, you only review what is critical. Here, the gains become phenomenal.

For the vast majority of projects, stopping here is perfectly fine. And be careful: you remain responsible for the code. You know how everything works, because everything rests on what you designed, decided, harnessed.

## Level 4: the dark factory

No human review for days, even weeks. The human hands out tickets and looks at the final result. Nobody reads the code anymore.

## How do you know you can move to the next level?

Two signals: the number of bugs, and how hard it is to move forward.

- Every feature is painful: go back to the foundations. AI will only speed up the mistakes.
- It is really smooth: move to the next one!

Moving a team up a level is exactly [what I do when I work with one](/work-with-me/).

PS: these "levels" depend entirely on the codebase. You can work on a level -1 codebase alongside another at level 3 (or 4, for science).

For the difference between a harness and a software factory, see [harness or software factory](/blog/harness-vs-software-factory/).
