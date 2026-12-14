---
title: "A DDD Repository is not the class that runs SQL queries"
description: "A Repository gives the illusion of an in-memory collection: one per aggregate, always the whole aggregate. And to feed your screens, a plain query is enough."
pubDate: 2026-12-09
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7536515176708313089/
draft: false
---

In DDD, a Repository is not "the class that runs the SQL queries".

Yes, that is quite often one of its implementations.

But reducing it to that misses the most important part.

## The illusion of an in-memory collection

The idea behind the Repository: giving the illusion that your business objects live in a simple in-memory collection.

For example, with an `invoices` instance of an `InvoiceRepository`, you can do:

```ts
invoices.findById(id);
invoices.save(invoice);
```

The domain asks for an `Invoice`, it gets an `Invoice`. It does not know whether there is Postgres, Mongo or a file behind it. It does not need to know, nor to be polluted by those [technical concerns](/blog/hexagonal-architecture-ports-and-adapters/).

## What defines a real Repository

- one repository per [**aggregate**](/blog/ddd-aggregate-consistency-boundary/) (not per table! An aggregate can perfectly well be saved across several tables);
- it always returns the **whole** aggregate, ready to protect its rules. Never a small piece of it;
- its interface lives in the domain layer, its implementation in the infrastructure layer;
- you call it to load an aggregate in order to **modify** it, or to **save** a new aggregate.

## The classic trap

Which brings us to the classic trap: using the Repository to feed screens.

You know that famous `findByStatusAndDateAndCustomerWithItems` method?

It usually has no business being there.

For reads, there is no need to go through the domain Repository. A simple dedicated SQL query does the job very well.

Separating writes and reads this way is typically what [I put in place when I join a team](/work-with-me/).

PS: this continues my series popularising DDD. It is a quick overview to make you want to dig deeper. Go for it, it is fascinating ;)
