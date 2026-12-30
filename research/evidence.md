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

## Compléments des dossiers cumulatifs

| Banc historique | Résultat rapporté | Périmètre |
|---|---|---|
| Cycle 613 | Cache exact, rejet de preuve corrompue, reconstruction sans partage | Compression spécialisée |
| Cycle 615 | 1 024 graphes, 34 classes, 990 réutilisations | Aucun gain temporel mesuré |
| Boucle endogène IRIS28 | 0/5 puis 5/5 exactes | Banc Windows ciblé, retrait possible |
| MERA | 20/20 | Banc historique ciblé |
| L05.1 | 12/18 puis 18/18 sur 51C69 | Linux, pas validation Windows |
| SIE1 | 72 576 échéances, 864 séries | Reproductibilité synthétique |
| SME2 | 0,0369 contre 0,0726 avec relations correctes | Liens faux dégradants ; couverture nominale 90 %, observée 25,3–75 % |
| Coopération V14 | Erreur 0,505 ; 418 candidats contre 810 en direct | Synthétique, distinct du banc R55 |

Ces résultats proviennent des dossiers de référence privés des 26 et 29 décembre. Aucun nouveau banc n'a été exécuté. Les mesures de candidats, appels et réutilisations ne sont pas des mesures de watts.

## 70Q-OBSCURA et FAE — efficacité expérimentale / Experimental efficiency

| Expérience | Résultat historique rapporté | Limite |
|---|---|---|
| 70Q-OBSCURA | 105 000 → 42 000 évaluations de groupes de variables (−60 %) | Banc synthétique |
| 70Q-OBSCURA | Erreur quadratique moyenne : 1,667516 → 1,683570 (+0,96 % relatif) | Sélection fixe et conditionnelle identiques ; adaptation contextuelle non démontrée |
| FAE V3 fractal | 88 573 → 65 appels, résultat identique rapporté | Démonstrateur visuel ; aucune mesure énergétique |

70Q rapporte 21 000 prévisions par méthode. La réduction concerne les évaluations de groupes, pas la consommation électrique ni la précision sur les marchés réels. Les résultats restent bornés à leurs protocoles respectifs.

| Experiment | Reported historical result | Limitation |
|---|---|---|
| 70Q-OBSCURA | 105,000 → 42,000 variable-group evaluations (60% fewer) | Synthetic benchmark |
| 70Q-OBSCURA | Mean squared error: 1.667516 → 1.683570 (+0.96% relative) | Fixed and conditional selections identical; contextual adaptation not demonstrated |
| FAE V3 fractal | 88,573 → 65 calls, identical output reported | Visual demonstrator; no energy measurement |

These are reported historical results, not a new independent replication. The 70Q benchmark reports 21,000 predictions per method. Evaluation counts do not measure electricity consumption or real-market forecasting accuracy.
