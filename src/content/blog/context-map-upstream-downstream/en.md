---
title: "Context map: upstream, downstream and one dependency too many"
description: "Billing depends on User, then User queries Billing: two lines of code and the map is broken. The context map is a decision tool, not a pretty diagram."
pubDate: 2026-12-10
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7536878731429052416/
draft: false
---

At the start of a project, everything is clean.

You do DDD, you have two well-modelled [bounded contexts](/blog/why-design-bounded-contexts/), with an [ubiquitous language](/blog/ubiquitous-language-in-code/) and business rules:

- **User**: roles, permissions, the project's user logic;
- **Billing**: subscriptions, invoices.

## Upstream and downstream

And one day (which comes very fast), Billing needs to know whether a user is allowed to see an invoice.

So Billing queries User. And that is normal.

We say User is **upstream** and Billing **downstream**: when User changes, Billing may break. The reverse is not true, User works perfectly well without knowing Billing exists. And that is very good.

(There are, by the way, [plenty of ways to handle an upstream/downstream relationship](/blog/ddd-context-mapping-patterns/).)

This relationship goes on the **context map** ([strategic DDD](/blog/strategic-ddd-matters-most/)): the map of your contexts, of who depends on whom, and how.

## The dependency that goes upstream

Some time later (which also comes fast), a new need: some permissions depend on the paid plan.

And then... the temptation: User queries Billing. Two lines of code, and it works.

Except that now:

- Billing depends on User.
- User depends on Billing.

And that is (often) not good.

=> There is no clear upstream or downstream relationship anymore.

A few lines were enough to go from a well-organised architecture... to the start of a [big ball of mud](/blog/coupling-is-the-worst-thing-in-a-codebase/) (see, it happens very fast!).

To be fair, DDD has a name for two mutually dependent contexts: the **Partnership**. And it can be a legitimate choice... if it is **chosen**, and you take on the coordination that comes with it. Not by accident.

## A few possible strategies

For our example:

1. Billing [tells](/blog/event-driven-account-deletion/) User that "this user is now entitled to that". Billing still knows User, but User still does not know what a subscription or a plan is.
2. You move plan-related permissions into a dedicated context (often called **Entitlements** in this precise example): Billing writes what the customer bought there, and the rest of the app reads it. Nobody asks "which plan?" anymore, only "is this user entitled to that?".
3. If it happens really often and for everything... it may be a sign that the boundary was drawn in the wrong place (it happens a lot!) and that there should have been a single context (here, in this case, not really I think).

## A decision tool

The context map is not just a pretty diagram for onboarding.

It is a decision tool: before adding a dependency, you look at which way it goes. If it goes upstream => you stop and think.

And if you decide to change the map, you do it on purpose.

Drawing that map with the team is something [I often do when I arrive on a project](/work-with-me/).

PS: this continues my series popularising DDD. It is a quick overview to make you want to dig deeper. Go for it, it is fascinating ;)
