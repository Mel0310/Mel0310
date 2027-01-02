# Autonomie cognitive adaptative et bornée

[English version](bounded-autonomy.md) · [Portfolio français](README.md) · [Matrice des validations](validations.fr.md)

## Qu'étudie IRIS1414 ?

L'autonomie d'un système ne se réduit ni à l'indépendance de ses applications, ni à l'absence de LLM. Ce programme étudie la progression suivante :

| Dimension | Exemple | État des preuves |
|---|---|---|
| Exécution locale | Résoudre un problème sans solliciter un LLM | Sorties Windows 27–28 décembre : A269304 6/6, cinq moteurs, Qwen inactif ; essais Linux distincts |
| Décision et planification | Choisir les moteurs et méthodes selon le but et les limites | Essais de coordination et sélection adaptative |
| Métacognition | Détecter un échec, distinguer une difficulté technique d'un problème scientifique ouvert | Essais MERA |
| Composition et apprentissage | Composer des méthodes existantes, vérifier puis réutiliser une configuration | Réutilisation de certificats Lean (4/4) documentée ; composition L17.5 fonctionnelle sur deux équations, validation globale négative |
| Recherche différée | Reprendre un problème mémorisé lors d'un cycle ultérieur | IRIS28.3 et L17.4, essais isolés |
| Coopération | Transférer des pistes, réfutations et résultats entre IRIS, MathLab et OBSCURA | Tests de transport et boucle scientifique isolés |
| Formation indépendante d'objectifs, croissance autonome, auto-modification et fonctionnement continu | Déterminer seul de nouveaux objectifs et transformer durablement son propre fonctionnement | Non démontrés |

Le mot « autonome » reste borné au protocole, au domaine, au budget et aux contrôles. Les systèmes demeurent indépendants ; aucune connaissance exploratoire ne doit être promue automatiquement.

```mermaid
flowchart TD
  A[Demande ou recherche mémorisée] --> B[Interpréter et définir le périmètre]
  B --> C[Choisir les moteurs utiles]
  C --> D[Exécuter et vérifier]
  D --> E{Résultat vérifié et applicable ?}
  E -->|Oui| F[Conserver avec provenance et limites]
  E -->|Non| G[Diagnostiquer : MERA]
  G --> H{Budget disponible ?}
  H -->|Oui| I[Confronter ou composer des méthodes existantes]
  I --> C
  H -->|Non| J[Arrêt et difficulté mémorisée]
  J -. cycle ultérieur autorisé .-> A
```

Schéma de l'architecture étudiée, non preuve qu'une seule version exploite déjà toutes ces branches en permanence.

## Acquis historiques de décembre 2026

Rapports historiques retrouvés, non nouvelle réplication indépendante.

- Rapport MERA V2 Windows (transcription archivée du 28 décembre) : lots Collatz 512, 2 048, 8 192 ; direct 12,545/51,413/204,143 ms, mutualisé 11,757/45,755/145,519 ms. Le choix initial direct est remplacé par le mutualisé sur les lots suivants ; écart final mesuré 28,7 %. A269304 direct/mutualisé/crible : 5,867/0,592/0,059 ms à 512, 77,728/4,799/0,291 ms à 2 048 ; direct et mutualisé exclus à 8 192, crible 1,360 ms. Mémoire persistante et vérifications indépendantes rapportées, sans LLM ni promotion scientifique automatique. Pas de preuve de politique optimale ou d'économie énergétique.
- Transfert MathLab V0.20 : appels aux filtres 1 044 à 797 en théorie des nombres, 464 à 437 en graphes, 9 à 9 en SAT ; dix scripts de validation rapportés, sans divergence d'exclusion sur ce banc borné.
- 51C67 : 72 instances d'apprentissage et 72 de test, aucun chevauchement canonique, 72/72 contrôles de confrontation appris ; sélection adaptative affine-hybride. MPE/MEE non sélectionnés automatiquement à ce stade.
- Rapport original IRIS28.3 : exploration différée reprenant les problèmes ouverts mémorisés au cycle de recherche suivant, processus isolé avec délai, budget et fichier d'arrêt ; aucune promotion. LeftToSolve repris uniquement si recherche mémorisée. Comparaison des stratégies directe/inverse et composition moteur d'équations historique/MERA. Copies Linux isolées, Lean 4.37.1, aucun LLM ; 50/50 nouveaux essais réels après correction d'une assertion d'affichage. Queue50F1 persistante non installée ; compression et mutualisation de la boucle encore à raccorder.
- Nuit des 27–28 décembre, rapports techniques originaux relus le 2 janvier : IRIS52 52.9 traite A269304 à partir du cache MCP LeftToSolve et du patrimoine (6/6 sous-résultats, cinq moteurs, Qwen inactif) et réutilise quatre certificats Lean valables de profondeur 8 lors d'une demande Collatz. L'accord à profondeur 16 (2 114 classes) et les deux hypothèses réfutées constituent des vérifications bornées distinctes. Le 28 au matin, l'accès direct à GitHub et à l'API LeftToSolve est confirmé séparément. Ces traces Windows sont indépendantes du rapport Linux IRIS28.3, dont la version et la couverture diffèrent. [Détails et limites](evidence.md#nuit-du-27-au-28-décembre-2026--certificats-lean-et-lefttosolve).
- R26.18.1, exercice synthétique Lucioles : huit calculs initiaux, cinq réutilisés et trois recalculés après correction, huit réutilisés en transfert ; contexte B bloqué si nécessaire.

Distinguer le choix adaptatif de méthode, la planification bornée, la réutilisation de mémoire et l'exploration différée de la formation autonome d'objectifs, d'un fonctionnement continu sans surveillance, d'une intelligence générale ou de l'auto-modification. Ces derniers ne sont pas établis. Rejouer sur tâches inédites avec références fixes, empreintes, traces d'exécution réelles, conditions d'arrêt et coûts. Aucun historique privé publié.

## Nouveaux éléments documentaires — 1er janvier 2027

Les rapports originaux privés `IRIS28_3_RAPPORT.md`, `BILAN_L174.json` et `BILAN_L175.json` ont été consultés. Les observations suivantes sont des synthèses expurgées ; aucun fichier brut, chemin local, historique personnel ni code moteur n'est publié.

### 27 décembre — IRIS28.3 : reprise et changement de stratégie

Le rapport décrit une reprise des problèmes ouverts mémorisés dans un cycle ultérieur, en copie isolée et processus séparé, avec budget, délai et fichier d'arrêt ; LeftToSolve est repris uniquement si une recherche a été mémorisée. Les méthodes directe/inverse et moteur historique/composition MERA sont comparées. Le vérificateur rapporte 50/50 nouveaux essais Linux (25 par application), après correction d'une assertion d'affichage, sans appel LLM.

**Limites :** la version n'était pas testée sous Windows dans ce rapport ; Queue50F1 non installée ; compression et mutualisation de la boucle encore à raccorder. La reprise conditionnelle n'établit pas une activité de fond continue ni la création autonome de nouveaux objectifs.

### L17.4 — reprise différée et limites d'exécution

Le rapport du 1er janvier présente six catégories de contrôles (vide, arrêt, budget, technique, mixte, P contre NP), toutes marquées réussies dans la version candidate. Les traces distinguent explicitement l'arrêt demandé et l'atteinte du budget de 0,5 s dans les cas prévus. La recherche P contre NP reprend un cycle mémorisé (cycle 1 vers cycle 2) dans une copie isolée, avec des expériences finies ; elle ne résout pas la conjecture.

Deux équations distinctes sont vérifiées par une combinaison de méthodes existantes. La règle de proposition d'une consolidation exige au moins deux énoncés distincts vérifiés par un oracle indépendant de MERA et zéro échec sur la signature. La consolidation demeure **une simulation**, les sources de production sont inchangées. Le rapport porte `validation_candidate: true`, ce qui désigne ce banc ciblé, pas l'intégralité de l'IA déployée.

### L17.5 — composition spontanée et réutilisation

| Cas | Version initiale | Version candidate | Temps candidat | Appels LLM |
|---|---|---|---:|---:|
| x³ − x² + x − 1 = 0 | Bloqué, aucun moteur applicable | Racine réelle 1, composition MERA | 92,10 ms | 0 |
| x³ − 2x² + x − 2 = 0 | Bloqué, aucun moteur applicable | Racine réelle 2, configuration réutilisée | 20,97 ms | 0 |

La stratégie associe l'extraction de racines rationnelles au moteur d'équations historique, puis vérifie la factorisation, le discriminant et la substitution indépendamment du moteur producteur. Le premier polynôme vaut (x−1)(x²+1), le second (x−2)(x²+1). Le facteur restant n'a aucune racine réelle. La seconde trace mentionne une configuration déjà vérifiée une fois pour les polynômes de degré 3. Il s'agit de composer des moteurs existants, pas d'en créer de nouveaux.

Les deux durées diffèrent de 77,2 % ; les problèmes étant distincts et les conditions non contrôlées comme un banc comparatif, cet écart ne démontre ni accélération causale par apprentissage ni gain énergétique.

**Résultat négatif préservé :** le rapport marque les contrôles fonctionnels individuels réussis dans la candidate, mais aussi deux appels à `subprocess.Popen` dans la liste des opérations interdites. Le verdict global `validation_candidate: false` prévaut. Les sources sont inchangées, aucune promotion de la candidate n'est revendiquée. Le rapprochement des résultats fonctionnels et des gardes reste à auditer et à rejouer.

## Ce qui reste à prouver

- Rejouer ces comportements dans les versions actives Windows et les interfaces Matrix, en distinguant mécanismes testés en laboratoire et moteur effectivement raccordé.
- Tester sur des tâches inédites, avec et sans mémoire, avec et sans composition, contre des méthodes fixes et en mesurant la totalité des coûts.
- Vérifier les déclencheurs, l'arrêt, les refus, la reprise après interruption et la persistance ; ne pas confondre reprise au cycle suivant et fonctionnement permanent.
- Joindre des traces expurgées, identifiants de protocole et empreintes versionnées, puis permettre une réplication indépendante. Les journaux originaux privés ne sont pas redistribués.
- Maintenir la séparation entre observations, preuves mathématiques, hypothèses, corrections candidates et promotion validée.

Provenance : rapport IRIS28.3 daté du 27 décembre 2026 ; rapports L17.4 et L17.5 datés du 1er janvier 2027 ; autres jalons historiques ci-dessus ; [coopération scientifique S04.33](ecosystem-cooperation.fr.md). Aucun nouveau test n'a été exécuté pour cette mise à jour documentaire.
