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

## Nuit du 27 au 28 décembre 2026 — certificats Lean et LeftToSolve

Des sorties techniques originales conservées pour cette nuit ont été relues le 2 janvier 2027. Elles documentent des réalisations historiques sous Windows distinctes des hypothèses de recherche et des versions ultérieures.

| Mécanisme | Résultat consigné | Périmètre précis |
|---|---|---|
| Confrontation Collatz | 2 114 survivants sur 65 536 mots de parité à la profondeur 16, concordant avec 2 114 classes affines ; deux hypothèses testées réfutées sur deux | Frontière finie, pas de preuve générale de Collatz |
| Lean 4.37.1 | 4 classes du lot 1 (profondeur 8), 4 certificats compilés valables, module mutualisé valide, décision de réutiliser ; aucun nouveau lancement nécessaire | Réutilisation de certificats existants sous Windows avec mêmes sources et version ; ne certifie pas les 2 114 classes de profondeur 16 |
| Réutilisation FAE | 22 393 appels de calcul contre 928, résultats identiques dans le banc rapporté | 95,9 % d'appels évités dans ce banc, pas une mesure de consommation électrique |
| LeftToSolve A269304 | Énoncé et formulation Lean récupérés par le lecteur de cache MCP ; patrimoine local, fusions exacte et asynchrone et composition affine mobilisés par IRIS52 52.9 | 6/6 sous-résultats, 5 moteurs, 439 ms, Qwen inactif dans un rapport de la nuit ; lecture du cache et traitement métier démontrés, pas nouvelle certification Lean de cette conjecture |
| Accès externe le 28 décembre au matin | Réponses effectives de GitHub CLI et de l'API statistique LeftToSolve depuis le PC (63 917 entrées et 131 agents au moment de la requête) | Accès réseau constaté séparément ; le lecteur historique de l'orchestrateur ne démontre pas à lui seul une collecte dynamique automatique ou une contribution acceptée |

Sur A269304, les calculs historiques rapportent une fusion de deux trajectoires testées (départs 1000 et 1003, terme commun 1225) et 13 transitions affines concordantes ; un registre local signale également une famille de collisions vérifiée sur 816 instances. Le succès de la lecture de l'énoncé et de son traitement ne signifie pas que l'énoncé Lean fourni par LeftToSolve a été démontré.

Ces résultats distinguent **validation formelle bornée, réutilisation de preuves, vérification numérique et raccordement opérationnel**. Ils ne sont pas de simples propositions de conception. Les sorties historiques des 27–28 décembre ont été inspectées ; les fichiers Lean sources et les objets compilés doivent encore être rejoués pour effectuer une nouvelle certification indépendante. Aucune publication ou acceptation externe ni résolution de Collatz, A269304 ou P contre NP n'est revendiquée.

**English summary:** original December 27–28, 2026 local outputs inspected on January 2 document agreement between parity words and affine classes at depth 16 (2,114 each), four valid compiled Lean 4.37.1 certificates reused at depth 8, and a working cached LeftToSolve A269304 workflow (6/6 sub-results, five engines, 439 ms, no Qwen). Direct GitHub and LeftToSolve API access was separately verified on December 28 in the user's terminal. These achievements are bounded; they are not new independent re-certifications or a general solution of the open problems.

Sources : sorties techniques originales de la nuit du 27 au 28 décembre (rapports Collatz / IRIS52 et coopération A269304) et trace terminal du 28 décembre à 09 h 53, heure belge ; archives privées consultées, non redistribuées. Voir [chronologie](origins-and-local-ai.fr.md) et [méthode](methodology.md).

## Autre jalon de certification : 21 décembre 2026

Le compte rendu d'échange du 21 décembre à 21 h 11 (heure belge), conservé dans le corpus historique, rapporte une recompilation de **13/13 théorèmes avec Lean 4.37.1** : quatre dans le module Chiffres, cinq dans Retours, trois dans Trajectoire et une extension. Pour A182560, il rapporte une preuve locale de l'existence d'indices de zéros arbitrairement grands, avec le témoin n = 6 × 4^B pour toute borne naturelle B. Le résultat était décrit comme déjà connu sur LeftToSolve, sans revendication de priorité.

Ce compte rendu est une trace historique de certification à conserver. Il est distinct des sorties techniques originales retrouvées pour les quatre certificats Collatz à profondeur 8 et ne doit pas être additionné à ces derniers comme un nouveau comptage de preuves distinctes. Les fichiers Lean, le journal de compilation exact et le manifeste correspondants n'ont pas été réinspectés ou recompilés lors de la présente révision. La preuve concerne la définition locale formalisée ; vérifier l'identité de l'énoncé et les axiomes avant tout transfert externe.

**English:** a recovered conversation report dated December 21 describes 13/13 Lean theorem compilations, including an A182560 extension (arbitrarily large zero indices, witness n = 6 × 4^B). The original Lean sources and compiler logs were not re-inspected in this revision. The four Collatz certificates documented by original later technical outputs are a distinct result; do not aggregate counts or claim external priority.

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
