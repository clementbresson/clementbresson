---
title: "Conformist, ACL, Open Host : qui porte le changement en DDD ?"
description: "Quand le contexte upstream change, qui s'adapte ? Conformist, Customer / Supplier, Anti-Corruption Layer ou Open Host Service : quatre réponses."
pubDate: 2026-12-13
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7537958667388620800/
draft: false
---

Il y a quelques jours, j'ai écrit un article expliquant ce qu'étaient un [contexte upstream et un contexte downstream](/fr/blog/context-map-upstream-downstream/).

J'avais pris un exemple fictif avec User upstream et Billing downstream : quand User change, Billing peut casser.

Maintenant, la question est : qui porte la responsabilité du changement ?

Il y a 4 réponses courantes à ce problème en DDD.

## 1. Conformist

Le contexte downstream utilise le modèle upstream tel quel.

Billing réutilise le modèle de User sans rien traduire. C'est simple et rapide... mais chaque changement de User se propage chez lui.

Ça peut être un bon choix quand le modèle upstream est solide et stable. On ne rajoute pas de complexité pour un besoin qui n'arrivera pas (ou trop rarement pour la justifier).

## 2. Customer / Supplier

Le contexte upstream tient compte des besoins du downstream.

User reste upstream, mais il intègre les besoins de Billing avant de changer. Billing est son « client ».

Si vous gérez les 2 côtés, ou que les équipes des 2 contextes communiquent bien, ça peut très bien fonctionner. Idem : on ne rajoute pas de complexité, puisque la communication fait le travail.

## 3. Anti-Corruption Layer

Le contexte downstream se protège.

Billing rajoute une couche de traduction entre User et lui. Le modèle de User s'arrête à cette couche, et tout le reste de Billing parle son propre langage.

Le modèle de User change ? Seule la fine couche de traduction change.

Ça coûte du code à écrire et à maintenir. C'est donc à réserver à ce qui le mérite : un [core domain](/fr/blog/core-supporting-generic-subdomains/), ou pour se protéger d'un contexte upstream crado.

## 4. Open Host Service

Le contexte upstream protège les contextes downstream.

User expose une interface publique stable, séparée de son modèle interne. Il peut tout refondre à l'intérieur sans que personne ne le voie.

Idéal pour un contexte dont beaucoup d'autres dépendent (même sans les connaître).

## On peut combiner

Un Open Host Service côté User n'empêche pas un Anti-Corruption Layer côté Billing. C'est la protection maximale (mais attention, elle n'est pas forcément justifiée. À chaque situation sa solution).

## Comment choisir ?

Trois questions :

- qui a le pouvoir dans la relation ? (Conformist ou Customer / Supplier)
- combien de contextes dépendent de l'upstream ? (Open Host Service)
- quelle valeur a le downstream pour votre business ? (Anti-Corruption Layer)

Trancher ces questions avec une équipe, c'est une bonne partie de [mon travail d'accompagnement](/fr/work-with-me/).

PS : suite de ma série de vulgarisation DDD. C'est du survol pour vous donner envie de creuser. Foncez, c'est passionnant ;)
