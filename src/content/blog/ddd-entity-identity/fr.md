---
title: "Un User n'est pas une liste de champs : l'Entity en DDD"
description: "En DDD tactique, une Entity se définit par son identité, pas par ses valeurs. Et elle protège ses règles : pas de setters, des méthodes qui parlent métier."
pubDate: 2026-12-02
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7533970681122693121/
draft: false
---

Un `User` n'est pas juste une liste de champs.

Dans une application, on peut avoir 2 personnes avec les mêmes prénom / nom / date de naissance... ce ne sont pas les mêmes personnes pour autant.

Et si l'une d'elles change de nom... elle reste quand même la même personne.

## Une identité, pas des valeurs

C'est exactement ça, une **Entity** (DDD tactique) : un objet défini par son **identité**, pas par ses valeurs.

Soit l'inverse du [Value Object](/fr/blog/ddd-value-object/) :

- Value Object : pas d'identité, immuable. Deux `Email` identiques **sont** le même email.
- Entity : une identité et un cycle de vie. Un `User` peut évoluer dans le temps, il reste le même.

## Une entity protège ses valeurs

Autre point : une bonne entity protège ses valeurs. Hors de question d'avoir des setters comme `user.email = newEmail`.

Ça laisse la porte ouverte à tout un tas de soucis.

À la place, toutes les modifications passent par des méthodes qui parlent métier :

```ts
user.changeEmail(newEmail);
```

Cette méthode est l'**unique** porte d'entrée pour changer l'email d'un `User`. Et c'est elle qui décide si c'est autorisé :

- user déjà soft deleted ?
- user bloqué ?

=> changement d'email refusé (c'est un exemple, vous faites bien comme vous voulez :)

## Entity et Value Object vont ensemble

Une Entity est souvent remplie de Value Objects (et parfois d'autres Entities). L'entity porte l'identité, les value objects portent les valeurs.

Les deux combinés, vous avez des outils solides pour modéliser énormément de choses dans votre [couche domaine](/fr/blog/solid-architecture-matters-more-with-ai/). C'est d'ailleurs ce socle que [je mets en place quand je rejoins une équipe](/fr/work-with-me/).

Et les règles métier qui ne rentrent naturellement dans aucune entity ni aucun value object ? Ce sont les [domain services](/fr/blog/ddd-domain-service/).

PS : suite de ma série de vulgarisation DDD. C'est du survol pour vous donner envie de creuser. Foncez, c'est passionnant ;)
