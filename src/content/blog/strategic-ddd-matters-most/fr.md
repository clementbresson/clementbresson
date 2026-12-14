---
title: "DDD : le plus important ne contient aucune ligne de code"
description: "On tombe vite dans le DDD tactique (entities, aggregates...) et on rate le stratégique : domaines, contextes, context map, ubiquitous language. Tout en découle."
pubDate: 2026-11-23
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7530714496651378689/
draft: false
---

Le plus important du DDD ne contient pas une seule ligne de code.

Et pourtant, en bons techs que nous sommes, on tombe naturellement dans le « comment » :

- [Entities](/fr/blog/ddd-entity-identity/) ;
- [Value Objects](/fr/blog/ddd-value-object/) ;
- [Aggregates](/fr/blog/ddd-aggregate-consistency-boundary/) ;
- Domain Events ;
- [Domain Services](/fr/blog/ddd-domain-service/) ;
- etc.

Soit le DDD **tactique**.

Et on rate la partie **stratégique** :

- analyse du domaine et des [sous-domaines](/fr/blog/core-supporting-generic-subdomains/) ;
- analyse des [contextes](/fr/blog/subdomains-vs-bounded-contexts/) ;
- relations entre contextes ([context map](/fr/blog/why-design-bounded-contexts/)) ;
- [ubiquitous language](/fr/blog/ubiquitous-language-in-code/) ;
- etc.

Alors que c'est, et de très loin, **le** plus important du DDD.

## Pourquoi on passe à côté ?

Je pense que c'est parce que, quand on survole, ça paraît « évident » (SPOILER : pas du tout). On connaît le projet, non ? La feature est claire ? Et on ne va quand même pas passer 2 jours à se demander comment nommer les choses ?

Et hop, des mois potentiellement perdus plus tard, faute d'avoir pris ce temps en amont.

## Du stratégique, tout découle

- les bons designs et abstractions ;
- les bonnes architectures ;
- les bonnes décisions ;
- une communication efficace ;
- le bon niveau d'effort selon les tâches ;
- etc.

Et quand le stratégique est carré, le tactique prend tout son sens.

D'ailleurs, quand quelqu'un trouve le DDD inutile, c'est souvent qu'il n'a connu que le tactique. Et le tactique sans le stratégique... fait plus de mal que de bien !

C'est par ce travail stratégique que [je commence quand je rejoins un projet](/fr/work-with-me/).
