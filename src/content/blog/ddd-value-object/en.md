---
title: "An email is not a string: the Value Object in DDD"
description: "Validate an email in the controller, the service, before saving? An Email Value Object can only be created valid, and its rules live in one single place."
pubDate: 2026-12-01
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7533611594837037056/
draft: false
---

An email is not a string.

You can put anything in a `string` type...

So you have to check that the string you received really is an email. And where do you do that?

- In the controller?
- In the service?
- Before saving?
- Everywhere it is needed?

...and there is always one place you forget.

## The fix: the Value Object

The fix in this case: a **Value Object** ([tactical DDD](/blog/strategic-ddd-matters-most/)).

The concept is dead simple: an `Email` type you can create **only** through an `Email.of()` method, which takes a string and returns an `Email` only if every validation passes (otherwise: an [error](/blog/result-pattern-business-errors/)).

Example:

```ts
const email = Email.of(rawEmail);
```

From then on, everywhere you have the `Email` type, you know it really is an email. The validations live in **one** single place, and they have already passed.

## What defines a Value Object

- no identity: two `Email` values that are equal are the same email;
- immutable: you do not modify it, you create another one;
- it carries its own rules.

And it goes further than validation.

Take `Money` (an amount + a currency): adding €10 and $10 becomes impossible. The object itself refuses (if you put the right rules in :)

One caveat though: a Value Object is only justified if there is a rule to protect, or a possible confusion.

This is the kind of modelling [I put in place with the teams I work with](/work-with-me/).

PS: this continues my series popularising DDD, which I started a while ago with the [aggregate](/blog/ddd-aggregate-consistency-boundary/). It is a quick overview to make you want to dig deeper. Go for it, it is fascinating ;)
