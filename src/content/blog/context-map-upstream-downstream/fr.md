---
title: "Context map : upstream, downstream et la dépendance de trop"
description: "Billing dépend de User, puis User interroge Billing : deux lignes de code et la carte est cassée. La context map est un outil de décision, pas un joli schéma."
pubDate: 2026-12-10
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7536878731429052416/
draft: false
---

Au début d'un projet, tout est propre.

Vous faites du DDD, vous avez deux [bounded contexts](/fr/blog/why-design-bounded-contexts/) bien modélisés, avec [ubiquitous language](/fr/blog/ubiquitous-language-in-code/) et règles métier :

- **User** : les rôles, les permissions, la logique users du projet ;
- **Billing** : les abonnements, factures.

## Upstream et downstream

Et un jour (qui arrive très vite), Billing a besoin de savoir si un user a le droit de voir une facture.

Donc Billing interroge User. Et c'est normal.

On dit que User est **upstream** et Billing **downstream** : quand User change, Billing peut casser. L'inverse n'est pas vrai, User fonctionne très bien sans savoir que Billing existe. Et ça, c'est très bien.

(Il y a d'ailleurs [plein de façons de gérer une relation upstream/downstream](/fr/blog/ddd-context-mapping-patterns/).)

Cette relation se note sur la **context map** ([DDD stratégique](/fr/blog/strategic-ddd-matters-most/)) : la carte de vos contextes, de qui dépend de qui, et de quelle façon.

## La dépendance qui remonte le courant

Quelque temps plus tard (qui arrive vite aussi), nouveau besoin : certains droits dépendent du plan payé.

Et là... la tentation : User interroge Billing. Deux lignes de code, et ça marche.

Sauf que maintenant :

- Billing dépend de User.
- User dépend de Billing.

Et ça c'est (souvent) pas bien.

=> Il n'y a plus de relation claire d'upstream ni de downstream.

Quelques lignes ont suffi pour passer d'une architecture bien organisée... à un début de [big ball of mud](/fr/blog/coupling-is-the-worst-thing-in-a-codebase/) (vous avez vu, ça arrive très vite !).

Pour être honnête, le DDD a un nom pour deux contextes mutuellement dépendants : le **Partnership**. Et ça peut être un choix légitime... si c'est **choisi**, et qu'on assume la coordination qui va avec. Pas par accident.

## Quelques stratégies possibles

Pour notre exemple :

1. Billing [prévient](/fr/blog/event-driven-account-deletion/) User que « tel user a maintenant droit à ça ». Billing continue de connaître User, mais User ne sait toujours pas ce qu'est un abonnement ou un plan.
2. On sort les droits liés aux plans dans un contexte dédié (d'ailleurs souvent appelé **Entitlements** dans cet exemple précis) : Billing y écrit ce que le client a acheté, et le reste de l'app le consulte. Plus personne ne demande « quel plan ? », seulement « a-t-il droit à ça ? ».
3. Si ça arrive vraiment souvent et pour tout... c'est peut-être le signe que la frontière était mal tracée (ça arrive souvent !) et qu'il ne fallait qu'un seul contexte (bon ici en l'occurrence pas vraiment je pense).

## Un outil de décision

La context map n'est pas juste un joli schéma pour l'onboarding.

C'est un outil de décision : avant d'ajouter une dépendance, on regarde dans quel sens elle va. Si elle remonte le courant => on s'arrête et on réfléchit.

Et si on décide de changer la carte, on le fait exprès.

Tracer cette carte avec l'équipe, c'est ce que [je fais souvent en arrivant sur un projet](/fr/work-with-me/).

PS : suite de ma série de vulgarisation DDD. C'est du survol pour vous donner envie de creuser. Foncez, c'est passionnant ;)
