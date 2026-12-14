---
title: "Ubiquitous language: does your code speak like the business?"
description: "subscription.setStatus(3) or subscription.cancel()? Code that speaks the language of the business, the stakeholders and your AI agents avoids endless confusion."
pubDate: 2026-12-11
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7537236068715380737/
draft: false
---

Code and development are, first and foremost, a language.

We spend our time finding names: folders, files, routes, classes, tables, objects, methods, variables, functions.

And if your code speaks exactly the same language as you, as every stakeholder on the project... and as [your AI agents](/blog/rigorous-codebase-best-ai-harness/)... you already remove a huge share of the confusion and communication problems.

[DDD](/blog/strategic-ddd-matters-most/) has a name for it: the **ubiquitous language**.

## A dead simple example

The business says "cancel a subscription".

In the code, would you rather read:

```ts
subscription.setStatus(3);
```

or

```ts
subscription.cancel();
```

## The most important point

It is probably **the** most important point if you are starting out.

And it has value far, far beyond DDD: even without doing any DDD at all, having that language well defined is already a huge advantage.

Defining that language with the business is often where [I start when I join a project](/work-with-me/).

PS: this continues my series popularising DDD. It is a quick overview to make you want to dig deeper. Go for it, it is fascinating ;)
