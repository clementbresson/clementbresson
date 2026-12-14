---
title: "The Domain Service in DDD: when a rule belongs to no one"
description: "A price that depends on both the order and the customer: neither should own the rule. That is the job of a Domain Service, which is not an application service."
pubDate: 2026-12-08
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7536150675710181376/
sources:
  - title: "Domain-Driven Design: Tackling Complexity in the Heart of Software"
    author: "Eric Evans"
    year: 2004
    url: https://www.domainlanguage.com/ddd/blue-book/
draft: false
---

`UserService`, `OrderService`, `InvoiceService`... we use the word Service for everything.

And it often means "unclear catch-all", only politically correct.

In DDD, a **Domain Service** has a real meaning.

## When it is neither an Entity nor a Value Object

We saw in my previous articles that:

- the [Value Object](/blog/ddd-value-object/) models values and their rules;
- the [Entity](/blog/ddd-entity-identity/) models an object with an identity and a lifecycle.

But sometimes, as [Eric Evans](https://www.domainlanguage.com/ddd/blue-book/) (the father of DDD) puts it: "it just isn't a thing".

A classic example: you want to compute the final price of an order (`Order`), in an application where that price depends on information about the customer (`Customer`).

Where do you put it?

In `Order`: `order.priceFor(customer)`?
Problem: `Order` then has to know the customer discount rules.

In `Customer`: `customer.priceOf(order)`?
Problem: same issue the other way round.

=> The rule is in neither one. It sits **between** the two. And that is where a Domain Service comes in:

```ts
const total = pricing.priceFor(order, customer);
```

## What defines a Domain Service

- it carries a business operation that is not the natural responsibility of any Entity or Value Object;
- it speaks the domain language: it takes and returns domain objects (here `Order` + `Customer` => `Money`);
- it is stateless.

## Not to be confused with an application service

And above all, do not confuse it with an application service (the "use case" of [Clean Architecture](/blog/what-is-clean-architecture/)):

- the application service **orchestrates**: it loads, calls the domain, saves. No business rule in it.
- the domain service **is** a business rule. It lives in the domain layer.

Also worth noting: the domain service is a "last resort". Everything that can go in an Entity or a Value Object should go there.

Putting each rule in the right place is a good part of [what I do when I work with a team](/work-with-me/).

PS: this continues my series popularising DDD. It is a quick overview to make you want to dig deeper. Go for it, it is fascinating ;)
