---
title: "L'event-driven par l'exemple : supprimer un compte"
description: "Supprimer un compte touche commandes, factures, messages... Appeler chaque contexte, ou émettre un event AccountDeleted ? Le cas d'école de l'event-driven."
pubDate: 2026-11-30
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7533249699982737408/
draft: false
---

Petit exemple concret pour comprendre l'event-driven.

Un user demande la suppression de son compte.

Combien de bouts de votre code doivent être au courant ?

Souvent... beaucoup. La table `accounts` (ou `users`, ou quel que soit son nom) est à la base de tout dans de nombreux projets : commandes, factures, messages, analytics, préférences, documents...

Et impossible de tout régler avec un `DELETE CASCADE` : il faut garder des archives, des logs légaux, des stats anonymisées.

Il y a alors deux mondes.

## 1. Le use case appelle tout le monde

Le use case `DeleteAccount` appelle lui-même tous les autres contextes : `AnonymizeOrders`, `DeleteMessages`, `ArchiveInvoices`, etc.

- Account devient [couplé](/fr/blog/coupling-is-the-worst-thing-in-a-codebase/) à **tout** le reste. Chaque nouveau contexte oblige à le modifier. Et inversement, ces autres contextes ne savent au final même pas vraiment quand ils doivent se gérer.
- Et si ça crashe au milieu ? Des données à moitié effacées, à droite à gauche.

## 2. Account émet un event

Account ne s'occupe que de lui-même, puis émet un event : `AccountDeleted`.

Chaque [contexte](/fr/blog/why-design-bounded-contexts/) y réagit, et gère ses propres données comme il l'entend.

- Account ne connaît plus personne. Les autres ne connaissent que l'event.
- Avec un [outbox](/fr/blog/outbox-pattern-consistency-between-aggregates/) côté émetteur et des handlers idempotents côté récepteurs, un crash n'est plus un drame : l'event sera rejoué jusqu'à ce que chacun ait fini (ou alors tout ça finira dans une Dead Letter Queue pour tirer la sonnette d'alarme).

C'est le cas d'école de l'event-driven.

## Deux contreparties à connaître

- La suppression n'est plus instantanée (eventual consistency). Il faut pouvoir vérifier que chaque contexte a bien fait sa part.
- Évitez les réactions en chaîne de plus de 2-3 niveaux. Au-delà, plus personne ne sait qui déclenche quoi, et c'est difficile à débuguer. À noter que dans mon exemple de suppression de compte, on est sur un seul niveau, même si plusieurs contextes réagissent.

Dans ce dernier cas, un petit process manager qui orchestre et suit l'avancement est préférable.

Ce genre de découpage, c'est ce que [je pose quand j'accompagne une équipe](/fr/work-with-me/) sur son architecture.
