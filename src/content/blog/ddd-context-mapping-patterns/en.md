---
title: "Conformist, ACL, Open Host: who absorbs change in DDD?"
description: "When the upstream context changes, who adapts? Conformist, Customer / Supplier, Anti-Corruption Layer, Open Host Service: four answers and how to pick one."
pubDate: 2026-12-13
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7537958667388620800/
draft: false
---

A few days ago, I wrote an article explaining what an [upstream context and a downstream context](/blog/context-map-upstream-downstream/) are.

I used a made-up example with User upstream and Billing downstream: when User changes, Billing may break.

Now the question is: who carries the responsibility for the change?

There are 4 common answers to this problem in DDD.

## 1. Conformist

The downstream context uses the upstream model as is.

Billing reuses User's model without translating anything. It is simple and fast... but every change in User spreads into it.

It can be a good choice when the upstream model is solid and stable. You do not add complexity for a need that will not come (or too rarely to justify it).

## 2. Customer / Supplier

The upstream context takes the downstream's needs into account.

User stays upstream, but it factors in Billing's needs before changing. Billing is its "customer".

If you manage both sides, or if the teams of the 2 contexts communicate well, it can work very well. Same here: no added complexity, since communication does the job.

## 3. Anti-Corruption Layer

The downstream context protects itself.

Billing adds a translation layer between User and itself. User's model stops at that layer, and the rest of Billing speaks its own language.

User's model changes? Only the thin translation layer changes.

It costs code to write and maintain. So keep it for what deserves it: a [core domain](/blog/core-supporting-generic-subdomains/), or to protect yourself from a messy upstream context.

## 4. Open Host Service

The upstream context protects the downstream contexts.

User exposes a stable public interface, separate from its internal model. It can rework everything inside without anyone noticing.

Ideal for a context that many others depend on (even without knowing them).

## You can combine them

An Open Host Service on User's side does not rule out an Anti-Corruption Layer on Billing's side. That is maximum protection (but careful, it is not always justified. Each situation has its own solution).

## How to choose?

Three questions:

- who holds the power in the relationship? (Conformist or Customer / Supplier)
- how many contexts depend on the upstream? (Open Host Service)
- how much is the downstream worth to your business? (Anti-Corruption Layer)

Settling these questions with a team is a good part of [the work I do with clients](/work-with-me/).

PS: this continues my series popularising DDD. It is a quick overview to make you want to dig deeper. Go for it, it is fascinating ;)
