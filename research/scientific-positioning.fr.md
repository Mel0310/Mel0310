# IRIS1414 — Positionnement scientifique et originalité à éprouver

[Accueil](../README.md) · [Portfolio](README.md) · [English version](scientific-positioning.md)

*Synthèse bibliographique comparative — 2 janvier 2027. Recherche indépendante dirigée par Melvin Michiels, avec assistance IA à la synthèse, à l'implémentation et à l'audit.*

## La question centrale

**Un système peut-il apprendre à choisir, confronter, vérifier, réutiliser et réviser ses propres méthodes de raisonnement, sans solliciter systématiquement un modèle de langage ?**

IRIS1414 explore cette question en associant une IA locale, des moteurs mathématiques, un observatoire de systèmes complexes et des échanges conditionnels. La démarche part également de principes philosophiques : antidogmatisme, multiperspectivisme, confrontation rétrograde, liberté de jugement et révision face aux preuves. Voir [philosophie](philosophy.md) et [méthodologie](methodology.md).

Cette note situe les idées dans la littérature ; elle n'établit aucune filiation historique directe, priorité d'invention, supériorité générale ni équivalence entre architectures. Les rapprochements sont fonctionnels et constituent des hypothèses de comparaison.

## 1. Quelques jalons scientifiques (1979–2025)

| Année | Publication de référence | Idée établie dans la littérature | Rapprochement IRIS1414 |
|---|---|---|---|
| 1979 | [Doyle — A Truth Maintenance System][tms] | Mémoriser les justifications et réviser les croyances en cas de contradiction | Mémoire révisable, dépendances, provenance |
| 1987 | [Laird, Newell, Rosenbloom — SOAR][soar] | Architecture cognitive avec résolution de problèmes et apprentissage | Orchestration locale, apprentissage stratégique |
| 1991 | [Russell, Wefald — Principles of Metareasoning][meta] | Sélection des calculs en fonction de leur utilité et du coût | MERA, choix des moteurs, budget et arrêt |
| 1994 | [Epstein — FORR][forr] | Apprentissage à partir de plusieurs agents heuristiques pouvant se contredire | Multiperspectivisme et confrontation de stratégies |
| 2000 | [Tashman — Out-of-sample tests of forecasting accuracy][tashman] | Évaluation chronologique hors échantillon, origines glissantes | Journal Infini et prévisions scellées |
| 2006–2008 | [Solar-Lezama et al. — CEGIS][cegis] | Synthèse guidée par les contre-exemples issus d'un vérificateur | Exploration, réfutation et adaptation dans MathLab |
| 2008 | [Xu et al. — SATzilla][sat] | Sélection d'un solveur selon les caractéristiques d'une instance SAT | MERA et sélection de méthodes affines, directes ou hybrides |
| 2023 | [Gao et al. — PAL][pal] | Le LLM produit un programme, un interpréteur réalise le calcul | Séparation du langage et du calcul |
| 2023 | [Chen, Zaharia, Zou — FrugalGPT][frugal] | Cascade de LLM pour améliorer le compromis coût/qualité | Sobriété et appel conditionnel d'un LLM |
| 2024 | [Trinh et al. — AlphaGeometry][alpha] | Modèle neuronal guidant un moteur de déduction symbolique | Coopération entre représentation et preuve mathématique |
| 2024 | [Lu et al. — The AI Scientist][scientist] | Automatisation expérimentale de plusieurs étapes de la recherche grâce aux LLM | Exploration différée et boucle scientifique bornée |
| 2025 | [Ong et al. — RouteLLM][route] | Routage entre LLM selon qualité et coût | Routage adaptatif, mais entre moteurs de nature diverse |

Ces travaux ne sont pas un classement et ne couvrent pas exhaustivement le domaine. Les publications antérieures ne sont pas présumées être les sources d'inspiration de Melvin Michiels ; la [chronologie propre au projet](history.md) est documentée séparément.

## 2. Schéma : du jugement critique au mécanisme exécutable

```mermaid
flowchart TD
    P["Philosophie : confronter les cadres, réviser face aux preuves"] --> A["Comprendre la demande et préserver le contexte"]
    A --> B["Choisir des moteurs selon utilité, coût et domaine"]
    B --> C["Explorer les hypothèses, leur négation et les représentations"]
    C --> D["Vérifier par preuves, tests ou contre-exemples"]
    D --> E{"Résultat applicable et vérifié ?"}
    E -->|Oui| F["Conserver résultat, provenance et limites"]
    E -->|Non| G["MERA : diagnostiquer l'erreur ou la limite"]
    G --> H{"Budget et nouvelle piste ?"}
    H -->|Oui| B
    H -->|Non| I["Arrêter et mémoriser la difficulté"]
    I -. "Reprise ultérieure autorisée" .-> A
    F -. "Réutilisation conditionnelle" .-> A
```

Schéma de l'architecture étudiée : les branches ne sont pas toutes certifiées dans une version de production. Une hypothèse réfutée peut contenir un sous-résultat valide, mais celui-ci doit être justifié séparément.

## 3. Où se situe la différence potentielle ?

| Approche de référence | IRIS1414 : distinction recherchée | Expérience discriminante |
|---|---|---|
| Maintenance de la vérité | Réviser aussi la stratégie de résolution, avec coût et domaine de transfert, pas seulement la conclusion | Comparer une mémoire de faits à une mémoire de stratégies sur des tâches inédites |
| FORR / architectures cognitives | Confronter les représentations, conditions nécessaires et suffisantes, puis autoriser ou refuser les transferts entre applications indépendantes | Ablation de la confrontation et test de transferts trompeurs |
| Métaraisonnement / SATzilla | Choisir, composer et réutiliser des moteurs locaux de nature différente ; mémoriser les blocages pour une reprise ultérieure | Comparer choix fixe, oracle de sélection, portefeuille adaptatif et composition, coûts complets inclus |
| PAL / systèmes centrés sur des LLM | Tester le parcours où la compréhension et le routage local permettent de ne jamais appeler le LLM si la tâche s'y prête | Comparer précision, couverture, abstentions, appels LLM et coût de bout en bout |
| AlphaGeometry / synthèse guidée par contre-exemples | Exploiter les erreurs de recherche mathématique pour réviser les stratégies d'autres moteurs dans un cadre borné | Vérifier le transfert sur classes réservées, avec et sans mémoire d'échecs |
| The AI Scientist | Recherche différée avec budget, arrêt, validation indépendante et absence de promotion automatique | Tester persistance, reprise après interruption, refus, non-régression et intervention humaine |
| Prévision hors échantillon | Relier la mémoire datée des hypothèses aux diagnostics de stratégie et à la coopération scientifique | Prévisions scellées, comparaison à des références simples et tests sur périodes réservées |

Les approches de référence peuvent aussi contenir d'autres mécanismes proches. Il ne s'agit pas de leur attribuer une limitation générale. Ces distinctions décrivent les **hypothèses spécifiques à tester** dans IRIS1414.

### Un changement de centre de gravité

```mermaid
flowchart LR
    subgraph A["Exemple : orchestration centrée sur un LLM"]
      U1["Demande"] --> L1["LLM"]
      L1 --> O1["Outils / calcul"]
      O1 --> L1
    end
    subgraph B["IRIS1414 : orchestration locale étudiée"]
      U2["Demande"] --> R["Diagnostic et routage"]
      R --> M["Moteurs spécialisés"]
      R -. "Appui facultatif" .-> L2["LLM"]
      M --> V["Validation"]
      V --> J["Mémoire révisable"]
      J -. "Adaptation" .-> R
    end
```

Il existe déjà de nombreuses architectures hybrides. La comparaison illustre une différence de conception possible, pas une opposition entre toutes les IA existantes et IRIS1414.

## 4. Un principe transversal : quand réutiliser une connaissance ?

```mermaid
flowchart TD
    Q["Conserver, réutiliser, modifier ou abandonner ?"]
    Q --> I["IRIS1414 : stratégie de raisonnement"]
    Q --> M["MathLab : invariants et représentations"]
    Q --> O["OBSCURA : modèles et contextes"]
    Q --> E["ÆONLUCIRIS : politiques de protection simulées"]
    I --> V["Comparer validité, coût, incertitude et domaine"]
    M --> V
    O --> V
    E --> V
    V --> R["Réutiliser, recalculer, s'abstenir ou réfuter"]
```

Cette convergence méthodologique ne signifie pas que les quatre systèmes constituent une seule application ni que leurs ponts sont tous opérationnels.

Un exemple mathématique : la clause x ∨ y accepte trois affectations binaires ; son enveloppe affine contient les quatre affectations. Le transfert vers la représentation affine préserve une condition nécessaire mais pas une condition suffisante ; (0,0) est un contre-exemple à la réciproque. Ce résultat élémentaire illustre pourquoi un transfert de connaissances doit préserver le domaine de validité. [Détails mathématiques](xor-research.fr.md).

## 5. Indices expérimentaux publics et hypothèses de recherche

| Expérience | Observation publique rapportée | Question scientifique |
|---|---|---|
| V14 | 810 candidats en direct, 418 avec IRIS, 324 sans mémoire des échecs ; même erreur 0,505 | Quand la mémoire et le diagnostic font-ils économiser des calculs, ou au contraire les augmentent-ils ? |
| AB.8 | Erreur quadratique 1,529250 en référence ; 0,493259 avec méthode classique et avec coopération | Quand la coopération dépasse-t-elle réellement une méthode simple ? |
| 70Q-OBSCURA | 105 000 → 42 000 évaluations de groupes, erreur quadratique +0,96 % ; sélection fixe et conditionnelle équivalentes | Une adaptation contextuelle apporte-t-elle un bénéfice supplémentaire ? |
| 51C67 | 72/72 contrôles ; classes d'apprentissage et de test distinctes rapportées | La sélection stratégique se généralise-t-elle hors distribution ? |
| L17.5 | Deux polynômes résolus par composition/réutilisation sans LLM ; validation globale négative | La composition est-elle généralisable et sûre sous contraintes d'exécution ? |
| S11 | 403/3 300 calendriers simulés modifiés ; confidentialité nette inchangée | Quand réactiver une observation ancienne est-il utile en régime changeant ? |

Aucun de ces chiffres ne constitue une mesure de consommation électrique. Les résultats sont historiques et bornés ; les preuves complètes nécessitent des rejeux avec données, implémentations et références versionnées. Les [résultats et limites](evidence.md), la [coopération](ecosystem-cooperation.fr.md), l'[autonomie](bounded-autonomy.fr.md) et le [JSON public S11](aeonluciris/s11.json) donnent les éléments disponibles.

## 6. Programme de recherche comparatif proposé

- **H1 — sélection :** un routeur local adaptatif peut réduire les coûts à exactitude et couverture comparables sur des familles inédites.
- **H2 — mémoire :** le bénéfice de la mémoire dépend de la stabilité du contexte, de la pertinence des observations et du coût de récupération.
- **H3 — confrontation :** la recherche de contre-exemples et le contrôle des conditions de transfert peuvent réduire les erreurs silencieuses ; leur surcoût doit être mesuré.
- **H4 — autonomie bornée :** la composition et la reprise de stratégies peuvent traiter certaines tâches initialement non couvertes sans appels LLM, sous contraintes de validation, budget et arrêt.

Un protocole de comparaison devrait prévoir des références directes simples, des ablations, des familles de tâches disjointes, un jeu final indépendant, des mesures de coût complet, des échecs et abstentions, ainsi que des traces publiques expurgées. Ces hypothèses peuvent être réfutées ; aucune n'est déclarée démontrée universellement. Voir la [matrice des validations](validations.fr.md).

## Bibliographie — sources primaires

- Doyle, J. (1979). *A Truth Maintenance System*. Artificial Intelligence. [DOI][tms].
- Laird, J. E., Newell, A., Rosenbloom, P. S. (1987). *SOAR: An architecture for general intelligence*. Artificial Intelligence. [DOI][soar].
- Russell, S., Wefald, E. (1991). *Principles of metareasoning*. Artificial Intelligence. [DOI][meta].
- Epstein, S. L. (1994). *For the right reasons: The FORR architecture for learning in a skill domain*. Cognitive Science. [DOI][forr].
- Tashman, L. J. (2000). *Out-of-sample tests of forecasting accuracy: an analysis and review*. International Journal of Forecasting. [DOI][tashman].
- Solar-Lezama, A. et al. (2006–2008). Synthèse guidée par contre-exemples ; [cours MIT de l'auteur retraçant les publications originales][cegis].
- Xu, L., Hutter, F., Hoos, H. H., Leyton-Brown, K. (2008). *SATzilla: Portfolio-based Algorithm Selection for SAT*. JAIR 32, 565–606. [Article][sat].
- Gao, L. et al. (2023). *PAL: Program-aided Language Models*. ICML. [PMLR][pal].
- Chen, L., Zaharia, M., Zou, J. (2023). *FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance*. [Prépublication][frugal].
- Trinh, T. H. et al. (2024). *Solving olympiad geometry without human demonstrations*. Nature. [DOI][alpha].
- Lu, C. et al. (2024). *The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery*. [Prépublication][scientist].
- Ong, I. et al. (2025). *RouteLLM: Learning to Route LLMs from Preference Data*. ICLR. [Article][route].

[tms]: https://doi.org/10.1016/0004-3702(79)90008-0
[soar]: https://doi.org/10.1016/0004-3702(87)90050-6
[meta]: https://doi.org/10.1016/0004-3702(91)90015-C
[forr]: https://doi.org/10.1016/0364-0213(94)90017-5
[tashman]: https://doi.org/10.1016/S0169-2070(00)00065-0
[cegis]: https://people.csail.mit.edu/asolar/SynthesisCourse2020/Lecture10.htm
[sat]: https://s.aaai.org/Papers/JAIR/Vol32/JAIR-3214.pdf
[pal]: https://proceedings.mlr.press/v202/gao23f
[frugal]: https://arxiv.org/abs/2305.05176
[alpha]: https://doi.org/10.1038/s41586-023-06747-5
[scientist]: https://arxiv.org/abs/2408.06292
[route]: https://proceedings.iclr.cc/paper_files/paper/2025/hash/5503a7c69d48a2f86fc00b3dc09de686-Abstract-Conference.html
