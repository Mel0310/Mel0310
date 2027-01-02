<div align="center">

# IRIS1414 · Écosystème de recherche

![IRIS1414 Matrix Cognitive System](assets/matrix-banner.svg)

**Melvin Michiels — Recherche et développement indépendants**

Intelligence artificielle · Mathématiques · Raisonnement algorithmique

[🇫🇷 Français](#découvrir-le-projet) · [🇬🇧 English / Detailed bilingual overview](README.en.md)

</div>

## Découvrir le projet

**Comment une intelligence artificielle peut-elle apprendre à raisonner, à vérifier ses réponses et à tirer parti de ses erreurs, plutôt que de solliciter systématiquement un modèle de langage ?**

Je développe des systèmes expérimentaux qui font coopérer des outils spécialisés : certains calculent, d'autres recherchent des preuves, examinent des hypothèses ou analysent des informations. Mon objectif est de rendre leurs décisions plus compréhensibles, de préserver les connaissances validées et de limiter les calculs inutiles.

[Comprendre le projet sans connaissances techniques](research/decouvrir.fr.md) · [Glossaire](research/glossaire.fr.md) · [Documentation scientifique](research/README.md)

## Les personnes derrière l'aventure

### Bastien Blocteur — Ami et collaborateur historique

Je tiens à remercier Bastien pour son accompagnement, son soutien humain et sa participation aux premières réflexions et initiatives entrepreneuriales depuis 2025. Son aide dépasse le cadre des recherches et mérite d'être reconnue.

### Carlos Chapman — Inspiration conceptuelle et soutien

Je remercie Carlos pour son accompagnement, son intérêt continu pour mes travaux et pour m'avoir donné l'idée d'intégrer le multiperspectivisme à ma démarche. Cette inspiration est devenue l'un des fondements méthodologiques d'IRIS1414 : confronter plusieurs perspectives, rechercher les contradictions et dépasser les limites d'une interprétation unique.

Même si je poursuis aujourd'hui mes recherches de manière indépendante, cette aventure s'est aussi construite grâce aux échanges, aux idées et au soutien de ces personnes. **Merci à tous les deux.**

— Melvin Michiels

[Histoire et attribution](research/history.md#attribution) · [Fondements philosophiques](research/philosophy.md)

## IRIS1414 dans l'histoire de l'intelligence artificielle

De la maintenance de la vérité (1979) aux architectures cognitives, au métaraisonnement, aux solveurs adaptatifs et aux systèmes neuro-symboliques, de nombreux travaux ont étudié des mécanismes proches de ceux explorés par IRIS1414.

| Quelques repères | Question commune |
|---|---|
| 1979–1994 · Doyle, Soar, Russell/Wefald, FORR | Comment réviser ses connaissances et choisir ses raisonnements ? |
| 2008 · SATzilla | Comment sélectionner la méthode de résolution adaptée ? |
| 2023–2025 · PAL, FrugalGPT, AlphaGeometry, The AI Scientist, RouteLLM | Comment associer calcul, langage, preuve, recherche et maîtrise des coûts ? |

**La différence recherchée par IRIS1414** est d'articuler sélection locale de moteurs hétérogènes, confrontation des représentations, mémoire révisable, coopération conditionnelle et reprise scientifique bornée, en ne sollicitant un LLM que lorsqu'il est utile. Cette combinaison et ses bénéfices restent à comparer expérimentalement aux approches existantes.

```mermaid
flowchart LR
    A["Comprendre"] --> B["Choisir la méthode"]
    B --> C["Confronter et vérifier"]
    C --> D["Mémoriser ou réviser"]
    D -. "Adapter sous contrôle" .-> B
```

**[Positionnement scientifique : chronologie, schémas, sources et différences à éprouver](research/scientific-positioning.fr.md)** · [English version](research/scientific-positioning.md)

Les rapprochements bibliographiques ne prouvent ni une filiation historique directe ni une nouveauté ou une supériorité générale.

## L'autonomie cognitive : au cœur d'IRIS1414

**L'objectif n'est pas seulement de répondre sans modèle de langage, mais de savoir quand et comment agir dans un cadre défini.** IRIS étudie trois formes distinctes d'autonomie :

- **D'exécution :** effectuer certains calculs, vérifications et traitements locaux sans appeler de LLM.
- **De décision :** sélectionner les moteurs adaptés, comparer des stratégies, détecter une limite, composer des méthodes existantes et vérifier les résultats.
- **De recherche :** mémoriser les problèmes non résolus, reprendre leur exploration lors d'un cycle ultérieur et proposer des corrections, sous contrôle de budget, d'arrêt et de validation.

| Jalon historique | Observation rapportée | Limite |
|---|---|---|
| MERA V2, 28 décembre | Changement adaptatif de méthode sur Collatz et A269304 | Pas de stratégie optimale générale |
| 51C67 | 72/72 contrôles d'apprentissage stratégique | Domaine expérimental borné |
| IRIS28.3, 27 décembre | 50/50 essais Linux sans LLM dans des copies isolées ; reprise différée | File persistante non raccordée ; cette version non vérifiée sous Windows dans ce rapport (distinct des certificats historiques du 28) |
| L17.4, 1er janvier | Reprise d'un cycle scientifique, arrêt et budget ; six catégories de contrôle réussies | Consolidation simulée, aucune promotion |
| L17.5, 1er janvier | Deux équations résolues par composition puis réutilisation de moteurs, zéro appel LLM | Validation globale de la candidate négative |

Ces résultats proviennent de rapports historiques, notamment trois rapports originaux inspectés lors de l'audit du 1er janvier. Ils ne constituent pas une nouvelle réplication indépendante ni une preuve d'intelligence générale, d'auto-modification ou de fonctionnement continu sans surveillance.

**[Autonomie cognitive : chronologie, expériences et limites](research/bounded-autonomy.fr.md)** · [English version](research/bounded-autonomy.md)

## Trois systèmes indépendants et coopérants

| Système | En quelques mots |
|---|---|
| **IRIS1414 / Personal AI** | Une IA locale qui cherche à comprendre une demande, choisir les outils adaptés, réutiliser ses connaissances et corriger ses erreurs. |
| **MathLab** | Un laboratoire de mathématiques : explorer, calculer, chercher des contre-exemples et vérifier des résultats. |
| **OBSCURA** | Un observatoire expérimental pour mieux comprendre les interactions économiques, politiques, sociales et environnementales, confronter les modèles et expliciter l'incertitude. |

**HyperNet** étudie les échanges conditionnels entre ces systèmes : chacun conserve son indépendance. Les recherches **LeftToSolve** permettent de confronter des pistes mathématiques à un corpus externe.

[Architecture détaillée](research/architecture.md) · [Coopération scientifique](research/ecosystem-cooperation.fr.md)

## Un exemple concret

Dans un échange historique, IRIS répond à « Combien font septante-deux plus vingt-huit ? » par **100**, puis à « Et si tu multiplies le résultat précédent par sept ? » par **700**.

L'intérêt n'est pas la difficulté du calcul : c'est l'interprétation de la demande, le contexte conservé et le choix d'un moteur de calcul local. Le fonctionnement dans la version actuelle doit être vérifié par des tests de non-régression.

[Exemples et limites des capacités conversationnelles](research/conversational-capabilities.fr.md)

## Une philosophie : la réalité prime sur la théorie

- **Esprit critique :** chercher aussi pourquoi une hypothèse pourrait être fausse.
- **Multiperspectivisme :** considérer plusieurs interprétations, sans supposer qu'elles se valent toutes.
- **Apprentissage par les erreurs :** conserver les échecs et vérifier les corrections.
- **Indépendance et contrôle humain :** ne pas imposer une conclusion ; examiner les preuves.
- **Efficience :** mesurer les bénéfices et coûts des méthodes plutôt que présumer la supériorité de la complexité.

[Fondements philosophiques](research/philosophy.md) · [Méthodologie](research/methodology.md)

## Si c'était vrai ? Si c'était faux ?

**La confrontation rétrograde et la recherche secondaire** constituent une démarche centrale : chercher pourquoi une hypothèse pourrait être vraie, puis pourquoi elle pourrait être fausse, et comparer les pistes révélées dans les deux branches. Si elles convergent vers une question commune, l'explorer indépendamment du verdict initial.

Cette méthode a été appliquée lors des échanges des 20–21 décembre 2026 sur P contre NP : les deux branches ont soulevé des questions communes sur la mutualisation des contraintes, la décomposition et la compression structurelle exacte. Ces travaux ont ensuite orienté la conception de moteurs d'IA locale. Ils ne constituent pas une résolution de P contre NP.

[Comprendre le protocole et le schéma de recherche secondaire](research/methodology.md#confrontation-rétrograde-et-recherche-secondaire) · [Retrouver le jalon historique des 20–21 décembre](research/origins-and-local-ai.fr.md)

## Quelques résultats historiques

| Expérience | Ce qui a été rapporté | Ce que cela ne démontre pas |
|---|---|---|
| Confrontation 51C66 | 80/80 essais sous cinq cadrages | Robustesse universelle |
| Apprentissage 51C67 | 72/72 contrôles | Apprentissage général |
| Coopération V14 | 810 → 418 candidats, même erreur moyenne 0,505 | Gain énergétique mesuré |
| MathLab cycle 617 | 960 réponses vérifiées, 300 classes disjointes | Avantage du transfert dans tous les cas |
| OBSCURA SIE1 | 72 576 échéances synthétiques recalculées | Précision des prévisions réelles |
| OBSCURA SME2 | Intervalles à 90 % : couverture observée de 25,3 à 75 % | Calibration suffisante |

Ces observations sont historiques et bornées à leurs protocoles ; elles ne constituent pas une nouvelle réplication indépendante. Les preuves mathématiques sont distinguées des observations finies et des hypothèses.

[Résultats scientifiques en français](research/research-highlights.fr.md) · [Résultats et limites](research/evidence.md) · [Validations à prioriser](research/validations.fr.md)

**Jalon de la nuit du 27 au 28 décembre 2026 :** les sorties techniques originales attestent la réutilisation de **4 certificats Lean valables** (sur quatre classes Collatz à profondeur 8), la concordance de 2 114 classes à profondeur 16, et un traitement A269304 via le cache MCP LeftToSolve avec 6/6 sous-résultats et cinq moteurs sans Qwen. L'accès direct à GitHub et à l'API LeftToSolve a également été constaté le 28 au matin. [Résultats documentés et limites](research/evidence.md#nuit-du-27-au-28-décembre-2026--certificats-lean-et-lefttosolve).

## Actualités de recherche

- **31 décembre 2026** — [Langage, métacognition et continuité des connaissances](research/2026-12-31-progress.fr.md).
- **1er janvier 2027** — [Autonomie cognitive : reprise différée, composition et réutilisation de moteurs](research/bounded-autonomy.fr.md) : résultats L17.4/L17.5 et limites de validation.
- **1er janvier 2027** — [Raccordements scientifiques expérimentaux](research/ecosystem-cooperation.fr.md) : six directions d'échange testées en isolation ; coopération et référence classique à égalité dans un nouveau banc synthétique. Le raccordement permanent reste à valider.

**OBSCURA : laboratoire public en construction.** Consolidation et sécurisation en cours ; aucun accès public définitif ni certification prédictive revendiqués.

## Aller plus loin

- [Genèse conceptuelle depuis 2024](research/history.md#genèse-conceptuelle-complémentaire)
- [Origines et histoire de l'IA locale](research/origins-and-local-ai.fr.md)
- [Autonomie cognitive bornée et vérifiable](research/bounded-autonomy.fr.md)
- [Journal Infini : mémoire et apprentissage](research/journal-infini.fr.md)
- [Recherches mathématiques et transfert](research/xor-research.fr.md)
- [Tout le portfolio scientifique, classé par sujet](research/README.md)
- [English / detailed bilingual overview](README.en.md)

Aucune résolution générale de P contre NP ou de Collatz, intelligence générale autonome, ni économie énergétique universelle n'est revendiquée. Les moteurs internes et archives privées ne sont pas publiés automatiquement.

<div align="center">

**Explorer · Confronter · Vérifier · Apprendre**

</div>

## ÆONLUCIRIS — Recherches en protection numérique

[Voir le contrat fictif comparé côte à côte](research/aeonluciris/README.md) et découvrir comment ÆONLUCIRIS aide à repérer les changements, à suivre les versions et à chiffrer une copie sur son ordinateur.

[![ÆONLUCIRIS](research/aeonluciris/aeonluciris.gif)](research/aeonluciris/README.md)

**Protéger. Préserver. Relier.** — [Voir la nouvelle animation et les versions du logo](research/aeonluciris/README.md#identité-visuelle) · [Vidéo MP4 (9,4 s)](research/aeonluciris/assets/AEONLUCIRIS_Logo_Anime.mp4).

[Guide et interface](research/aeonluciris/README.md) · [Carnet d’expériences](research/aeonluciris/essais.md) · [Résultats S11](research/aeonluciris/README.md#aeonwatch-s11) · [Télécharger la version HTML (ZIP)](https://raw.githubusercontent.com/Mel0310/Mel0310/main/research/aeonluciris/guide-html.zip)

**2 janvier 2027** — NR01 a retrouvé 94 fichiers identiques. S11 a réussi 13 contrôles sous Windows et Linux. Les simulations ne constituent pas une certification de sécurité.
