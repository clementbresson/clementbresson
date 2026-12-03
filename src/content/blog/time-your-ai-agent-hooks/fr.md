---
title: "Agents de code lents ? Chronométrez vos hooks"
description: "Lint, tests, instances locales, reviews : branchés dans les hooks, ces garde-fous finissent par ralentir vos agents. Faites-les chronométrer leurs tâches."
pubDate: 2026-11-26
tags: ["ai-harnesses"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7531786761019260929/
sources:
  - title: "Hooks reference"
    author: "Anthropic"
    url: https://code.claude.com/docs/en/hooks
draft: false
---

Vos agents de code sont lents ? Avant d'accuser le modèle... regardez vos [hooks](https://code.claude.com/docs/en/hooks).

Pour cadrer les agents, on empile les garde-fous :

- [règles de lint custom](/fr/blog/architecture-rules-that-break-the-build/) ;
- tests en tout genre ;
- [instances locales](/fr/blog/fresh-local-instance-and-observability-for-ai-agents/) ;
- [rounds de review](/fr/blog/ai-review-loop-specialised-agents/) ;
- etc.

Le tout branché dans des hooks.

Et ça fonctionne très bien... jusqu'à ce que tout devienne **lent**.

![Où part le temps d'un agent de code ? 5 % pour le développement, 95 % pour les tests et les reviews (lint, e2e, hooks, rounds de review).](./agent-time-fr.svg)

## On n'observe pas nos agents

Le problème : on a de l'observabilité sur notre prod, mais rarement sur nos agents. On ne sait pas où part le temps.

## La solution est toute simple

Demandez à vos agents de compter leurs tâches, de les chronométrer, et d'analyser le résultat.

Vous tomberez peut-être sur quelques horreurs (par exemple : une batterie entière de tests end-to-end lancée à chaque mini-itération...).

À vous ensuite d'optimiser selon votre contexte. C'est typiquement le genre de réglage de harness que [je fais avec les équipes que j'accompagne](/fr/work-with-me/).

Mais au moins, vous saurez :)
