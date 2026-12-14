---
title: "Le Domain Service en DDD : quand une règle n'est à personne"
description: "Un prix qui dépend de la commande et du client : ni Order ni Customer ne doit porter la règle. C'est le rôle du Domain Service, pas d'un use case."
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

`UserService`, `OrderService`, `InvoiceService`... on utilise le terme Service à tout va.

Et souvent, ça veut dire « fourre-tout pas clair », mais politiquement correct.

En DDD, un **Domain Service** a un vrai sens.

## Quand ce n'est ni une Entity ni un Value Object

On a vu dans mes articles précédents que :

- le [Value Object](/fr/blog/ddd-value-object/) sert à modéliser des valeurs et leurs règles ;
- l'[Entity](/fr/blog/ddd-entity-identity/) sert à modéliser un objet ayant une identité et un cycle de vie.

Mais parfois, comme le dit [Eric Evans](https://www.domainlanguage.com/ddd/blue-book/) (papa du DDD) : « it just isn't a thing ».

Un exemple classique : on veut calculer le prix final d'une commande (`Order`), dans une application où ce prix dépend d'informations du client (`Customer`).

On met ça où ?

Dans `Order` : `order.priceFor(customer)` ?
Souci : `Order` doit alors connaître les règles de remise client.

Dans `Customer` : `customer.priceOf(order)` ?
Souci : même problème dans l'autre sens.

=> La règle n'est ni dans l'un ni dans l'autre. Elle est **entre** les deux. Et c'est là qu'intervient un Domain Service :

```ts
const total = pricing.priceFor(order, customer);
```

## Ce qui définit un Domain Service

- il porte une opération métier qui n'est la responsabilité naturelle d'aucune Entity ni d'aucun Value Object ;
- il parle le langage du domaine : il prend et renvoie des objets du domaine (ici `Order` + `Customer` => `Money`) ;
- il est stateless.

## À ne pas confondre avec un application service

Et il ne faut surtout pas le confondre avec un application service (le « use case » de la [Clean Architecture](/fr/blog/what-is-clean-architecture/)) :

- l'application service **orchestre** : il charge, appelle le domaine, sauvegarde. Aucune règle métier dedans.
- le domain service **est** une règle métier. Il vit dans la couche domaine.

À noter également : le domain service est un « dernier recours ». Tout ce qui peut aller dans une Entity ou un Value Object doit y aller.

Placer chaque règle au bon endroit, c'est une bonne partie de ce que [je fais quand j'accompagne une équipe](/fr/work-with-me/).

PS : suite de ma série de vulgarisation DDD. C'est du survol pour vous donner envie de creuser. Foncez, c'est passionnant ;)
