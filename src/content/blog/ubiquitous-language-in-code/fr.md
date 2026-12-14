---
title: "L'ubiquitous language : votre code parle-t-il comme le métier ?"
description: "subscription.setStatus(3) ou subscription.cancel() ? Un code qui parle le langage du métier, des stakeholders et des agents IA évite une foule de confusions."
pubDate: 2026-12-11
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7537236068715380737/
draft: false
---

Le code et le développement... c'est avant tout un langage.

On passe notre temps à trouver des noms : dossiers, fichiers, routes, classes, tables, objets, méthodes, variables, fonctions.

Et si votre code parle exactement le même langage que vous, que tous les stakeholders du projet... et que [vos agents IA](/fr/blog/rigorous-codebase-best-ai-harness/)... vous éliminez déjà une énorme part des confusions et des soucis de communication.

Ça a un nom en [DDD](/fr/blog/strategic-ddd-matters-most/) : l'**ubiquitous language**.

## Un exemple tout bête

Le métier dit « résilier un abonnement ».

Dans le code, vous préférez lire :

```ts
subscription.setStatus(3);
```

ou

```ts
subscription.cancel();
```

## Le point le plus important

C'est sûrement **le** point le plus important si vous commencez.

Et ça a de la valeur bien bien au-delà du DDD : même sans en faire du tout, avoir ce langage bien cadré est déjà un énorme avantage.

Cadrer ce langage avec le métier, c'est souvent ce par quoi [je commence en rejoignant un projet](/fr/work-with-me/).

PS : suite de ma série de vulgarisation DDD. C'est du survol pour vous donner envie de creuser. Foncez, c'est passionnant ;)
