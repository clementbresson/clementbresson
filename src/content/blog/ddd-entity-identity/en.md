---
title: "A User is not a list of fields: the Entity in DDD"
description: "In tactical DDD, an Entity is defined by its identity, not its values. And it protects its rules: no setters, only methods that speak the business language."
pubDate: 2026-12-02
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7533970681122693121/
draft: false
---

A `User` is not just a list of fields.

In an application, you can have 2 people with the same first name / last name / date of birth... they are still not the same people.

And if one of them changes their name... they are still the same person.

## An identity, not values

That is exactly what an **Entity** is (tactical DDD): an object defined by its **identity**, not by its values.

In other words, the opposite of the [Value Object](/blog/ddd-value-object/):

- Value Object: no identity, immutable. Two identical `Email` values **are** the same email.
- Entity: an identity and a lifecycle. A `User` can change over time, it stays the same user.

## An entity protects its values

Another point: a good entity protects its values. No way you get setters like `user.email = newEmail`.

That opens the door to a whole lot of trouble.

Instead, every change goes through methods that speak the business language:

```ts
user.changeEmail(newEmail);
```

This method is the **only** way in to change a `User`'s email. And it is the one deciding whether it is allowed:

- user already soft deleted?
- user blocked?

=> email change refused (it is an example, do as you see fit :)

## Entity and Value Object go together

An Entity is often filled with Value Objects (and sometimes other Entities). The entity carries the identity, the value objects carry the values.

Combine the two and you have solid tools to model a great many things in your [domain layer](/blog/solid-architecture-matters-more-with-ai/). It is also the foundation [I put in place when I join a team](/work-with-me/).

And the business rules that fit naturally in no entity and no value object? Those are [domain services](/blog/ddd-domain-service/).

PS: this continues my series popularising DDD. It is a quick overview to make you want to dig deeper. Go for it, it is fascinating ;)
