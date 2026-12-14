---
title: "Le Repository en DDD n'est pas la classe des requêtes SQL"
description: "Un Repository donne l'illusion d'une collection en mémoire : un par agrégat, toujours l'agrégat entier. Et pour alimenter vos écrans, une simple requête suffit."
pubDate: 2026-12-09
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7536515176708313089/
draft: false
---

En DDD, un Repository n'est pas « la classe qui fait les requêtes SQL ».

Oui, c'est assez souvent une de ses implémentations.

Mais le limiter à ça, c'est passer à côté du plus important.

## L'illusion d'une collection en mémoire

L'idée du Repository : donner l'illusion que vos objets métier vivent dans une simple collection en mémoire.

Par exemple, avec une instance `invoices` d'un `InvoiceRepository`, on peut faire :

```ts
invoices.findById(id);
invoices.save(invoice);
```

Le domaine demande une `Invoice`, il reçoit une `Invoice`. Il ne sait pas s'il y a du Postgres, du Mongo ou un fichier derrière. Il n'a pas à le savoir, ni à être pollué par ces [considérations techniques](/fr/blog/hexagonal-architecture-ports-and-adapters/).

## Ce qui définit un vrai Repository

- un repository par [**agrégat**](/fr/blog/ddd-aggregate-consistency-boundary/) (pas par table ! Un agrégat peut très bien être sauvegardé dans plusieurs tables) ;
- il renvoie toujours l'agrégat **entier**, prêt à protéger ses règles. Jamais un petit morceau ;
- son interface vit dans la couche domaine, son implémentation dans la couche infrastructure ;
- on fait appel à lui pour charger un agrégat afin de le **modifier**, ou pour **sauvegarder** un nouvel agrégat.

## Le piège classique

Ce qui nous amène au piège classique : utiliser le Repository pour alimenter des écrans.

Vous voyez cette fameuse méthode `findByStatusAndDateAndCustomerWithItems` ?

Elle n'a en général rien à faire là.

Pour de la lecture, pas besoin de passer par le Repository du domaine. Une simple requête SQL dédiée fait très bien le travail.

Séparer ainsi écriture et lecture, c'est typiquement ce que [je mets en place quand je rejoins une équipe](/fr/work-with-me/).

PS : suite de ma série de vulgarisation DDD. C'est du survol pour vous donner envie de creuser. Foncez, c'est passionnant ;)
