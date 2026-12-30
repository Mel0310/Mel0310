# Résultats et limites / Evidence and limitations

Les chiffres ci-dessous proviennent des archives et journaux historiques examinés. Ils ne constituent pas une nouvelle campagne indépendante de benchmarks.

| Expérience | Observation | Limite |
|---|---|---|
| Luciole, rejeu R55 | 11 nouveaux calculs, 29 réutilisations | Banc spécialisé, correction de routage écrite par assistant |
| FAE V3 visuel | 88 573 appels contre 65, résultat identique rapporté | Pas de mesure énergétique, pas d'effet démontré sur le noyau |
| R26.15 | 44/44 contrôles rapportés | Périmètre borné |
| MathLab cycles P vs NP | Formule du rang, expériences Tseitin et parité, réfutations | Pas de résolution de P vs NP |
| Collatz et suites associées | Lots exploratoires, collisions et contre-exemples | Pas de preuve générale |
| Coopération R55 | Échange conditionnel testé | Pas de supériorité sur la méthode classique dans ce banc |

## Exemple mathématique
Pour un système affine compatible sur F₂, avec matrice A = [A_X A_Y], le nombre de classes de résidus distinctes et réalisables de A_X x dans l'image de A_Y (après translation par un résidu réalisable) est 2^(rang(A_X)+rang(A_Y)-rang(A)). Cela découle de la dimension de l'intersection des images. Le résultat ne s'étend pas automatiquement aux contraintes non linéaires.

## Validation future
Publier les protocoles reproductibles après contrôle des droits et des dépendances. Comparer les coûts de bout en bout, y compris le routage, la mémoire et les contrôles. Les économies d'appels ne sont pas des économies électriques mesurées.

Luciole est un scénario de test statistique et contextuel, pas un projet indépendant.
