---
title: "Un email n'est pas une string : le Value Object en DDD"
description: "Valider un email dans le controller, le service, avant la sauvegarde ? Un Value Object Email ne se crée que valide, et ses règles vivent à un seul endroit."
pubDate: 2026-12-01
tags: ["architecture"]
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7533611594837037056/
draft: false
---

Un email n'est pas une string.

Dans un type `string`, on peut mettre n'importe quoi...

Donc on doit valider que la string reçue est bien un email. Et on le fait où ?

- Dans le controller ?
- Dans le service ?
- Avant la sauvegarde ?
- Partout où c'est nécessaire ?

...et il y a toujours un endroit qu'on oublie.

## La solution : le Value Object

La solution dans ce cas : un **Value Object** ([DDD tactique](/fr/blog/strategic-ddd-matters-most/)).

Le concept est tout bête : un type `Email` qu'on ne peut créer **que** via une méthode `Email.of()`, qui prend une string et ne renvoie un `Email` que si toutes les validations passent (sinon : [erreur](/fr/blog/result-pattern-business-errors/)).

Exemple :

```ts
const email = Email.of(rawEmail);
```

À partir de là, partout où vous avez le type `Email`, vous savez que c'est vraiment un email. Les validations vivent à **un** seul endroit, et elles sont déjà passées.

## Ce qui définit un Value Object

- pas d'identité : deux `Email` de même valeur sont le même email ;
- immuable : on ne le modifie pas, on en crée un autre ;
- il porte ses propres règles.

Et ça va plus loin que la validation.

Prenez `Money` (un montant + une devise) : additionner 10 € et 10 $ devient impossible. C'est l'objet lui-même qui refuse (si vous avez mis les bonnes règles :)

Attention toutefois : un Value Object n'est justifié que s'il y a une règle à protéger, ou une confusion possible.

C'est le genre de modélisation que [je pose avec les équipes que j'accompagne](/fr/work-with-me/).

PS : suite de ma série de vulgarisation sur le DDD, commencée il y a quelque temps avec l'[agrégat](/fr/blog/ddd-aggregate-consistency-boundary/). C'est du survol pour vous donner envie de creuser. Foncez, c'est passionnant ;)
