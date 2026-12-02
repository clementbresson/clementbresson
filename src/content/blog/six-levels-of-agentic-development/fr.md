---
title: "Les 6 niveaux du développement agentique"
description: "Du niveau -1 (pas de bases) à la dark factory : les 6 niveaux du développement agentique, et les deux signaux qui disent quand passer au suivant."
pubDate: 2026-11-19
tags: ["ai-harnesses", "ai-era"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7529259712026951682/
sources:
  - title: "How Claude remembers your project (CLAUDE.md)"
    author: "Anthropic"
    url: https://code.claude.com/docs/en/claude-md
  - title: "Orca — The agent development environment"
    author: "Stably"
    year: 2026
    url: https://orca.dev/
draft: false
---

Le développement agentique, ce n'est pas tout ou rien. Voici les 6 niveaux que je distingue, et comment passer de l'un à l'autre.

## Niveau -1 : pas de bases

Règles métier éclatées, pas d'architecture, pas de tests, pas d'environnement de test propre...

Oubliez les agents. Travaillez les bases et [assainissez la codebase](/fr/blog/rigorous-codebase-best-ai-harness/). Sinon ils vont juste reproduire le pire (que vous ne savez peut-être même pas encore reconnaître).

## Niveau 0 : une codebase saine

Codebase saine, architecture solide, les devs livrent proprement. Chacun utilise les LLM par-ci par-là, à sa façon.

Posez un début de harness : fichiers [CLAUDE.md / AGENTS.md](https://code.claude.com/docs/en/claude-md), tests + lint + tsc dans les hooks. Formalisez vos règles d'architecture, ajoutez des [règles ESLint](/fr/blog/architecture-rules-that-break-the-build/) (ou équivalent) pour les rendre inviolables, ajoutez des [ADR](/fr/blog/architecture-decision-records/), etc.

## Niveau 1 : les agents font, vous surveillez

La majorité des features sont faites par agent, mais il faut surveiller en cours de route. Pas mal de petits problèmes ici et là, et une relecture fine est nécessaire à la fin.

Les premiers gains arrivent. **Chaque** écart d'un agent doit devenir impossible au tour suivant : chaque imprécision, chaque règle floue, chaque architecture bancale. Ne lâchez rien, vous êtes sur la bonne voie ! Prenez chaque petit souci comme une occasion de renforcer le harness.

## Niveau 2 : le vrai développement agentique

Les agents one-shotent des features entières, vous en lancez plusieurs en parallèle toute la journée (je le fais sur [Orca](https://orca.dev/) :). Vous vous concentrez sur le métier, l'architecture, la performance, la sécurité et le produit. Vous relisez en diagonale, avec des [agents de review](/fr/blog/ai-review-loop-specialised-agents/) qui ont déjà mâché le travail.

Mais votre cerveau commence à lâcher.

## Niveau 3 : la software factory

Vous ne lancez même plus les agents à la main : un ticket créé les déclenche. Certaines PR triviales sont mergées sans relecture, vous ne relisez que le critique. Là, les gains deviennent phénoménaux.

Pour la grande majorité des projets, s'arrêter ici est très bien. Et attention : vous restez garant du code. Vous savez comment tout fonctionne, car tout repose sur ce que vous avez designé, décidé, harnessé.

## Niveau 4 : la dark factory

Aucune relecture humaine pendant des jours, voire des semaines. L'humain donne les tickets et regarde le résultat final. Plus personne ne lit le code.

## Comment savoir si vous pouvez passer au niveau suivant ?

Deux signaux : le nombre de bugs, et la difficulté à avancer.

- Chaque feature est pénible : revenez aux bases. L'IA ne fera qu'accélérer les bêtises.
- C'est vraiment fluide : passez au suivant !

Faire monter une équipe d'un niveau, c'est exactement [ce que je fais en accompagnement](/fr/work-with-me/).

PS : ces « niveaux » dépendent totalement de la codebase. Vous pouvez travailler sur une codebase de niveau -1 en parallèle d'une autre au niveau 3 (ou 4 pour la science).

Pour la différence entre harness et software factory, voir [harness ou software factory](/fr/blog/harness-vs-software-factory/).
