# Découvrir IRIS1414 — sans prérequis techniques

[Accueil](../README.md) · [Glossaire](glossaire.fr.md) · [Portfolio scientifique](README.md) · [English overview](../README.en.md)

## Le point de départ

Une réponse plausible n'est pas forcément vraie, et résoudre un problème ne nécessite pas toujours un grand modèle de langage. IRIS1414 explore une autre organisation : interpréter la demande, choisir l'outil approprié, confronter le résultat à une preuve ou une observation, puis conserver ce qui a été validé.

Un modèle de langage peut aider à comprendre une phrase ; un calculateur spécialisé peut fournir un résultat exact ; une méthode de vérification peut contrôler ce résultat. Ces rôles ne sont pas interchangeables.

## Que signifie « autonomie » ?

Un outil qui calcule sans modèle de langage n'est pas nécessairement capable de choisir une autre méthode lorsque la première échoue. IRIS étudie précisément cette seconde capacité : décider quels outils utiliser, confronter les résultats, apprendre des essais passés, puis reprendre une difficulté mémorisée dans un cadre défini.

En janvier 2027, un essai L17.5 rapporte deux équations que la version initiale ne traitait pas. La candidate a combiné deux méthodes existantes, vérifié ses solutions, puis réutilisé la configuration sur la deuxième équation, sans appel à un modèle de langage. Le test global de la candidate n'a toutefois pas été validé. Ce n'est ni une création de nouveau moteur, ni une intelligence générale autonome.

[Les expériences et leurs limites](bounded-autonomy.fr.md).

## D'où vient cette démarche ?

Selon les archives historiques du projet, les réflexions commencent en 2024 autour des influences, des réseaux et des boucles de rétroaction. Elles se prolongent en 2025 par des outils mathématiques, puis en 2026 par des prototypes d'analyse, des laboratoires et des expériences d'IA locale. Cette généalogie reste partielle : les sources anciennes doivent encore être consolidées. [Chronologie documentée](history.md).

## Trois systèmes indépendants

| Projet | Exemple simple |
|---|---|
| IRIS1414 / Personal AI | Comprendre « multiplie le résultat précédent par sept », retrouver le contexte et choisir le moteur de calcul. |
| MathLab | Chercher si une règle mathématique est toujours vraie ou trouver un contre-exemple. |
| OBSCURA | Comparer plusieurs explications d'une évolution sociale ou économique et indiquer les informations manquantes. |

HyperNet étudie les échanges entre ces systèmes. MERA étudie le diagnostic des erreurs et le choix des corrections. Le Journal Infini organise une mémoire datée des connaissances, hypothèses et échecs. Aucun moteur ne doit dépendre automatiquement d'un autre.

## Comment fonctionne la démarche ?

```mermaid
flowchart TD
  A[Une question ou une hypothèse] --> B[Examiner plusieurs interprétations]
  B --> C[Choisir les outils utiles]
  C --> D[Calculer, comparer ou vérifier]
  D --> E{Résultat suffisamment étayé ?}
  E -->|Oui| F[Conserver avec ses limites]
  E -->|Non| G[Corriger, réfuter ou rester incertain]
  G --> B
```

Schéma de la méthode recherchée : ce n'est pas une certification du fonctionnement intégral actuel.

## Exemple 1 — Calculer n'est pas interpréter

Une activité rassemble 150 personnes sur 300 inscrites. Une autre, 140 sur 200.

- Le taux passe de 50 % à 70 % : +20 points de pourcentage.
- Le nombre de participants baisse pourtant de 10.
- Est-ce que l'activité suscite davantage d'intérêt ? On ne peut pas conclure sans connaître le public, la période et d'autres facteurs.

Cet exemple repris d'un échange historique illustre la complémentarité : un moteur peut calculer exactement, un autre examiner le sens et les limites du calcul. [Audit original](2026-12-29-to-31-audit.fr.md).

## Exemple 2 — Apprendre d'une erreur

Imaginons un outil qui choisit une méthode trop coûteuse pour un problème. Au lieu d'enregistrer uniquement la réponse finale, il conserve la méthode, son coût, son domaine et la raison de son échec. Lors d'un problème apparenté, il peut envisager une autre stratégie et la vérifier. C'est l'objectif étudié par MERA ; le bénéfice doit être mesuré, car mémoriser les échecs peut aussi coûter plus cher.

## Exemple 3 — Réutiliser plutôt que recalculer

Dans le banc historique de coopération V14, MathLab direct examine 810 candidats. Avec coordination IRIS, 418 suffisent pour la même erreur moyenne rapportée de 0,505, soit 48,4 % de candidats en moins. Sans mémoire des échecs, 324 candidats suffisent dans ce banc.

Cela ne signifie pas que l'IA consomme 48,4 % d'électricité en moins, ni qu'elle sera meilleure sur toutes les tâches. [Résultats détaillés](2026-12-31-progress.fr.md).

## Pourquoi conserver les résultats négatifs ?

Dans des essais OBSCURA, des relations supposées entre variables améliorent une prévision lorsqu'elles sont correctement orientées, mais la dégradent lorsqu'elles sont inversées. Un modèle simple égale aussi un modèle plus complexe sur quatre mondes testés. Un système doit pouvoir reconnaître que sa propre méthode n'apporte rien de plus. [Résultats scientifiques](research-highlights.fr.md).

## Où en est le projet ?

Les travaux historiques étudient ces mécanismes sur des tâches bornées. Certaines propositions mathématiques sont publiées avec une démonstration ; de nombreux essais rapportés nécessitent encore un rejeu, et la continuité des fonctions locales doit être vérifiée. Le projet ne revendique pas d'intelligence générale, de résolution des grandes conjectures ouvertes ni de précision prédictive universelle.

Le portfolio public présente les recherches sans diffuser automatiquement les moteurs et archives privés.

- Pour suivre les validations : [matrice priorisée](validations.fr.md).
- Pour comprendre les termes : [glossaire](glossaire.fr.md).
- Pour consulter les recherches : [index scientifique](README.md).
