---
title: "Event-driven design by example: deleting an account"
description: "Deleting an account touches orders, invoices, messages... Call every context, or emit an AccountDeleted event? The textbook case for event-driven design."
pubDate: 2026-11-30
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7533249699982737408/
draft: false
---

A small concrete example to understand event-driven design.

A user asks to delete their account.

How many parts of your code need to know about it?

Often... a lot. The `accounts` table (or `users`, or whatever it is called) is the foundation of everything in many projects: orders, invoices, messages, analytics, preferences, documents...

And you cannot settle it all with a `DELETE CASCADE`: you have to keep archives, legal logs, anonymised stats.

So there are two worlds.

## 1. The use case calls everyone

The `DeleteAccount` use case itself calls every other context: `AnonymizeOrders`, `DeleteMessages`, `ArchiveInvoices`, and so on.

- Account becomes [coupled](/blog/coupling-is-the-worst-thing-in-a-codebase/) to **everything** else. Every new context forces you to change it. And the other way round, those contexts never really know when they should handle themselves.
- And what if it crashes halfway? Half-deleted data, here and there.

## 2. Account emits an event

Account only takes care of itself, then emits an event: `AccountDeleted`.

Each [context](/blog/why-design-bounded-contexts/) reacts to it and handles its own data the way it sees fit.

- Account no longer knows anyone. The others only know the event.
- With an [outbox](/blog/outbox-pattern-consistency-between-aggregates/) on the emitting side and idempotent handlers on the receiving side, a crash is no longer a disaster: the event is replayed until everyone has finished (or it all ends up in a Dead Letter Queue to sound the alarm).

That is the textbook case for event-driven design.

## Two trade-offs to know

- Deletion is no longer instantaneous (eventual consistency). You need a way to check that every context did its part.
- Avoid chain reactions deeper than 2-3 levels. Beyond that, nobody knows what triggers what anymore, and it is hard to debug. Note that in my account deletion example, there is only one level, even though several contexts react.

In that last case, a small process manager that orchestrates and tracks progress is preferable.

This kind of split is what [I put in place when I help a team](/work-with-me/) with its architecture.
