---
title: "DDD: the most important part has no code in it"
description: "We dive into tactical DDD (entities, aggregates...) and miss the strategic part: domains, contexts, context map, ubiquitous language. Everything flows from it."
pubDate: 2026-11-23
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7530714496651378689/
draft: false
---

The most important part of DDD does not contain a single line of code.

And yet, as the good techies we are, we naturally fall into the "how":

- [Entities](/blog/ddd-entity-identity/);
- [Value Objects](/blog/ddd-value-object/);
- [Aggregates](/blog/ddd-aggregate-consistency-boundary/);
- Domain Events;
- [Domain Services](/blog/ddd-domain-service/);
- and so on.

In other words, **tactical** DDD.

And we miss the **strategic** part:

- analysing the domain and [subdomains](/blog/core-supporting-generic-subdomains/);
- analysing the [contexts](/blog/subdomains-vs-bounded-contexts/);
- relationships between contexts (the [context map](/blog/why-design-bounded-contexts/));
- [ubiquitous language](/blog/ubiquitous-language-in-code/);
- and so on.

Even though it is, by far, **the** most important part of DDD.

## Why do we miss it?

I think it is because, at a glance, it looks "obvious" (SPOILER: not at all). We know the project, right? The feature is clear? And surely we are not going to spend 2 days wondering how to name things?

And there you go, possibly months lost later, for not taking that time upfront.

## Everything flows from the strategic part

- the right designs and abstractions;
- the right architectures;
- the right decisions;
- effective communication;
- the right level of effort for each task;
- and so on.

And when the strategic part is solid, the tactical part makes full sense.

By the way, when someone finds DDD useless, it is often because they have only known the tactical side. And tactics without strategy... does more harm than good!

This strategic work is where [I start when I join a project](/work-with-me/).
