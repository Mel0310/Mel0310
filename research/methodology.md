# Méthodologie / Research methodology

La confrontation rétrograde examine une proposition et sa négation, leurs conditions nécessaires et suffisantes, les contre-exemples et les limites des représentations utilisées.

## Confrontation rétrograde et recherche secondaire

> Si c'était vrai, pourquoi cela serait-il vrai ?  
> Si c'était faux, pourquoi cela serait-il faux ?

La confrontation ne s'arrête pas au choix entre les deux branches. Chacune peut faire émerger des questions, des conditions, des mécanismes ou des pistes d'exploration. Lorsqu'une même question se retrouve dans les deux raisonnements, elle constitue une **piste commune pour une recherche secondaire**, même si l'hypothèse initiale demeure indéterminée avec les informations disponibles.

```mermaid
flowchart TD
    H["Hypothèse H et domaine"] --> V["Si H est vraie : pourquoi ?"]
    H --> F["Si H est fausse : pourquoi ?"]
    V --> A["Conditions, mécanismes, prédictions"]
    F --> B["Obstacles, contre-exemples, alternatives"]
    A --> C["Comparer les pistes et chercher le noyau commun"]
    B --> C
    C --> S["Recherche secondaire indépendante"]
    C --> D["Pistes propres aux branches à conserver"]
    S --> T["Preuves, tests, sources et coûts"]
    D --> T
    T --> R{"Statut du résultat"}
    R --> P["Validé dans un domaine"]
    R --> N["Réfuté ou à réviser"]
    R --> I["Indéterminé : suspendre ou reprendre"]
    P --> M["Mémoire, transfert conditionnel et rejeu"]
    N --> M
    I --> M
    M -. "Nouvelle question si justifiée" .-> H
```

### Le protocole à appliquer

1. **Cadrer** la proposition H, son domaine, les définitions, les données et le niveau de preuve requis.
2. **Explorer indépendamment** H et sa négation : pourquoi chacune pourrait être vraie, quelles conditions seraient nécessaires ou suffisantes, quelles conséquences observables en découleraient, et qu'est-ce qui pourrait l'infirmer ?
3. **Confronter** les résultats et isoler les questions communes, les contradictions, les présupposés et les pistes propres à chaque branche. La convergence n'est ni un vote ni une preuve en soi.
4. **Lancer une recherche secondaire** sur le noyau commun et sur les questions nouvelles : preuves, contre-exemples, recherche documentaire de sources indépendantes, calculs ou expériences, comparaisons de représentations. Tester également une explication alternative lorsque cela est pertinent.
5. **Valider séparément** les sous-résultats : distinguer une condition nécessaire d'une condition suffisante, un résultat local d'un résultat global et une observation finie d'une preuve. Une conclusion valable dans les deux branches exige une justification dans chacune, sous des définitions et conditions compatibles ; un thème commun n'est qu'une piste.
6. **Capitaliser** les résultats démontrés, réfutations, coûts, domaines et provenances, sans transformer une hypothèse non vérifiée en fait. Les pistes propres à une branche ne sont pas supprimées.
7. **Adapter et rejouer** : intégrer seulement les mécanismes validés dans les moteurs appropriés ; évaluer le coût complet, le gain et les régressions sur des tests indépendants. Suspendre la boucle si le budget est épuisé ou qu'aucune nouveauté vérifiable n'émerge.

Cette description formalise, pour les recherches futures, une démarche reconstruite à partir des échanges datés de décembre 2026 et de la formulation rappelée par Melvin Michiels le 2 janvier 2027. Elle ne prétend pas reproduire mot pour mot une ancienne spécification de « recherche secondaire ».

### Exemple fondateur : P contre NP, 20–21 décembre 2026

Le 20 décembre, les échanges historiques ont examiné les deux hypothèses opposées.

| Branche | Piste explorée |
|---|---|
| P = NP | Chercher une transformation exacte des contraintes et une décomposition permettant une décision en temps polynomial pour des instances SAT arbitraires. |
| P ≠ NP | Étudier des familles de problèmes qui résistent à de telles transformations et les obstacles à des algorithmes polynomiaux. |
| Recherche secondaire commune | Identifier les propriétés qui rendent une décomposition exploitable et les conditions qui empêchent la compression ou reportent la difficulté sur la recombinaison. |

Les échanges ont notamment étudié la mutualisation des contraintes, les graphes, les matrices et les représentations équivalentes. Une transformation proposée doit préserver la satisfaisabilité ; cela ne suffit pas à démontrer qu'elle accélère la décision. Les coûts de construction, de résolution et de recombinaison doivent être comptés ensemble.

Un verrou a été explicité le 20 décembre : **la validité locale ne garantit pas la validité globale**. Le 21 décembre, une piste de décomposition à interface limitée a été formulée. Si les interfaces sont de taille logarithmique et si la décomposition, les sous-problèmes et la recombinaison sont polynomiaux, une énumération des interfaces binaires peut rester polynomiale. Ces conditions doivent être établies pour les familles considérées ; leur existence générale n'a pas été démontrée.

Un terrain élémentaire ultérieur illustre l'enjeu : XOR-SAT admet une résolution affine efficace, mais cette propriété ne se transfère pas automatiquement à SAT arbitraire. Dans les échanges du 20 décembre, Melvin a demandé de transformer les recherches en mécanismes d'une IA locale ; des versions et moteurs spécialisés ont ensuite été annoncés (voir la [chronologie des origines](origins-and-local-ai.fr.md)). P contre NP reste ouvert.

### De la recherche au moteur

| Composant | Rôle étudié |
|---|---|
| IRIS1414 / Personal AI | Cadrer, confronter, choisir les outils adaptés, réutiliser les connaissances et détecter les limites. |
| MathLab | Décomposer, vérifier, chercher des contre-exemples, des invariants et des généralisations. |
| OBSCURA | Confronter les représentations et modèles aux données admissibles, anomalies et observations disponibles. |
| MERA | Exploiter les limites et stratégies passées pour proposer des adaptations à vérifier. |
| HyperNet | Transférer conditionnellement résultats et réfutations, avec provenance et domaine de validité, sans supprimer l'indépendance des systèmes. |
| Journal Infini | Préserver le cheminement : hypothèses, divergences, preuves, réfutations, recherches ouvertes, et décisions de reprise. |

Les expérimentations historiques donnent des exemples bornés : 29A–29B (0/3 puis 3/3, mais méthode rétrograde corrigée plus coûteuse que la référence directe), 51C66 (80/80 essais et cinq cadrages), 51C67 (72/72 contrôles rapportés). Voir les [résultats historiques et leurs limites](research-highlights.fr.md) et les [recherches XOR](xor-research.fr.md). Le raccordement complet dans une version locale actuelle doit être vérifié par des rejeux ; aucune efficacité universelle n'est revendiquée.

### Mise en œuvre documentée : nuit du 27 au 28 décembre 2026

Les rapports techniques originaux retrouvés et relus le 2 janvier 2027 documentent une application de la démarche à Collatz : 2 114 mots de parité et 2 114 classes affines concordent à la profondeur 16, deux hypothèses sont réfutées, puis le moteur réutilise quatre certificats Lean 4.37.1 compilés et valables pour le lot de profondeur 8. La politique de certification décide de ne pas recompiler lorsque les sources et la version de Lean sont identiques. Ces résultats illustrent une confrontation effective et la réutilisation de preuves, au-delà d'une proposition conceptuelle.

Le raccordement LeftToSolve a aussi été utilisé : récupération de l'énoncé A269304 et sa formulation Lean depuis le cache MCP, consultation du patrimoine et exécution de moteurs de fusion et de composition affine ; 6/6 sous-résultats, cinq moteurs et Qwen inactif dans une trace de la nuit. L'accès réseau direct à GitHub et à l'API LeftToSolve est confirmé séparément le 28 décembre au matin. Les quatre certificats concernent Collatz à profondeur 8, non le théorème général A269304 ni celui de Collatz ; la certification automatique de toute nouvelle hypothèse et le raccordement des versions actuelles doivent être contrôlés séparément.

[Résultats précis, sources et périmètre](evidence.md#nuit-du-27-au-28-décembre-2026--certificats-lean-et-lefttosolve).

### English summary — Retrograde confrontation and secondary investigation

Ask: **If the hypothesis were true, why would it be true? If it were false, why would it be false?** Explore both branches, their conditions, predicted consequences, obstacles and counterexamples independently. Identify shared research questions as well as branch-specific findings. A shared question is a candidate for a secondary investigation, not proof of either hypothesis. Test the candidate independently, preserve evidence and costs, and integrate only validated mechanisms within their domains. The December 20–21, 2026 P versus NP discussions illustrate this process: both branches led to questions about exact structural compression, constraint decomposition and local-to-global validity. These questions subsequently informed the proposed design of local AI engines without resolving P versus NP. See the [English historical chronology](origins-and-local-ai.md).

## Principes de validation déjà documentés

1. Formuler une hypothèse et préciser son domaine.
2. Examiner les branches vraie et fausse et les explications concurrentes.
3. Mobiliser des moteurs adaptés et comparer leurs coûts.
4. Conserver les preuves, réfutations, erreurs et incertitudes.
5. Réviser sélectivement les connaissances dépendantes.
6. Tester les corrections hors échantillon avant consolidation.
7. Confronter les résultats aux travaux externes avec provenance.

La thèse, l'antithèse et la synthèse sont des principes de travail, non une garantie de vérité. Les biais statistiques, méthodologiques et humains doivent être examinés sans écarter arbitrairement des hypothèses ni supprimer les protections légitimes.

Une preuve formelle, une preuve sur papier, une observation numérique et une hypothèse ouverte ont des statuts distincts. L'assistance IA et les contributions externes doivent être attribuées explicitement.
