---
title: "Des skills pour rendre mon client autonome sur son code"
description: "Init, démarrage de tâche, travail safe, finalisation, release : des skills sur mesure pour que mon client itère seul sur les tâches simples, sans risque."
pubDate: 2026-11-20
tags: ["ai-harnesses", "fractional"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7529588187078291456/
sources:
  - title: "Extend Claude with skills"
    author: "Anthropic"
    url: https://code.claude.com/docs/en/skills
draft: false
---

Chez un client, je travaille de moins en moins... et lui de plus en plus.

Et c'est une bonne chose pour lui (et pour moi) !

## Une nouvelle façon de fonctionner

On teste une nouvelle façon de fonctionner : je lui mets en place des [skills](https://code.claude.com/docs/en/skills), pour qu'il soit autonome (de la façon la plus sécurisée possible) sur les tâches où :

- je n'ai que peu de valeur ajoutée ;
- il sait ce qu'il veut, et veut itérer seul, sans allers-retours inutiles.

Exemples : changer le design d'une landing marketing, changer des wordings, changer des items de header/footer...

## Des skills sur mesure

Bien sûr, pour ne pas partir dans tous les sens, je cadre en amont et je crée du sur-mesure :

- un skill d'init, pour être sûr qu'il a tout ce qu'il faut sur sa machine (avec les instructions pour installer ce qui manque, sans passer par moi) ;
- un skill pour démarrer une tâche fraîche (met à jour le repo local, démarre une branche clean) ;
- un skill pour travailler de façon safe : aucun changement de logique métier, aucun side effect, warning au moindre doute, etc. ;
- un skill pour finaliser une tâche, avec des [reviews](/fr/blog/ai-review-loop-specialised-agents/) qui préviennent le moindre risque et des vérifications en profondeur ;
- un skill de release en prod (oui oui), si toute la CI est verte et qu'il a confirmé en preview que tout était bon.

On y va pas à pas, car il y a **une** part de risque.

Mais c'est prometteur !

## Tout le monde y gagne

Il est content : il avance sans m'attendre (je n'interviens qu'[un jour par semaine en fractionnel](/fr/work-with-me/)), tout en gardant un senior pour couvrir ses arrières.

Je suis content : je peux me concentrer sur le cœur et les choses critiques.

PS : en réalité, je ne travaille pas moins :) Mais uniquement sur des choses où le client ne perd pas d'argent inutilement.
