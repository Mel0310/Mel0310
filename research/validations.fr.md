# Matrice priorisée des validations

[Portfolio](README.md) · [Autonomie cognitive](bounded-autonomy.fr.md) · [Résultats détaillés](research-highlights.fr.md) · [Avancées du 31 décembre](2026-12-31-progress.fr.md)

Proposition de feuille de route, pas un nouveau banc. **P0** : bloquant ; **P1** : majeur ; **P2** : consolidation.

| Système / sujet | Priorité | Preuve publique ou observation historique | Rejeu nécessaire | Données à retrouver / limite |
|---|---|---|---|---|
| IRIS — continuité | P0 | Écarts Matrix/console documentés | Rejouer les demandes exactes entre versions | Exports, identifiants, empreintes et traces |
| IRIS — langue et routage | P0 | L15.2 complémentarité MiniLM/E5 et erreurs communes | Corpus inédit, négations, ambiguïtés et fautes | Scores bruts, seuils et erreurs |
| IRIS — autonomie locale | P0 | IRIS28.3 : 50/50 essais Linux isolés ; Windows 27–28 décembre : A269304 6/6, cinq moteurs sans Qwen | Rejouer ces références historiques dans la version Windows/Matrix active, désactiver le LLM et tracer les appels | Dépendances, moteur réellement appelé, persistance ; distinction entre versions |
| IRIS — sélection autonome et composition | P0 | L17.5 : deux problèmes auparavant bloqués, résolus puis stratégie réutilisée sans LLM | Rejouer sur cas inédits, comparer moteur seul, composition et référence ; corriger les contrôles de garde | Validation globale L17.5 négative ; aucun déploiement certifié |
| IRIS — exploration différée | P0 | IRIS28.3 et L17.4 : reprise mémorisée, budget et arrêt ; six catégories de contrôle L17.4 réussies | Rejouer reprise après interruption, absence de tâche, refus, budget et arrêt ; vérifier file persistante et déclencheur réel | Consolidation simulée ; fonctionnement continu non établi |
| IRIS — apprentissage stratégique et persistance | P1 | 51C67 : 72/72 ; MERA V2 : sélection adaptative rapportée | Tester après redémarrage, sans mémoire et sur familles inédites ; mesurer le coût complet | Journaux, domaines de validité et empreintes ; pas de généralisation |
| IRIS — MERA/confrontation | P1 | 20/20 MERA ; 80/80 essais 51C66 ; 72/72 51C67 | Ablations, tâches inédites, coût total | Protocoles versionnés ; pas de généralisation établie |
| MathLab — preuves | P0 | Divisibilité et identité du rang vérifiables publiquement | Contrôler énoncés, hypothèses et portée | Ne pas revendiquer leur nouveauté |
| MathLab — certification | P0 | Quatre certificats Lean 4.37.1 compilés valables réutilisés à profondeur 8 sous Windows ; compte rendu distinct du 21 décembre : 13/13 théorèmes compilés rapportés ; cycle 617 : 960 réponses, 300 classes disjointes ; cycle 613 rejet de preuve corrompue | Retrouver et recompiler les sources des 4 certificats, rejouer la décision réutiliser ; vérifier de nouveaux lots et injecter des certificats invalides | Sources, objets compilés, axiomes, versions, manifeste ; pas de certification générale |
| MathLab — transfert | P1 | V0.20 : 1044→797, 464→437, 9→9 appels | Comparer direct, transfert, solveur seul et garde | Classes inédites, coût total |
| MathLab — Collatz/SAT | P1 | Profondeur 16 : 2 114 classes concordantes et deux hypothèses réfutées ; quatre classes de profondeur 8 certifiées et réutilisées ; résultats SAT bornés | Rejouer la frontière finie et les contre-exemples, comparer au solveur indépendant | Classes exactes, certificats ; problèmes généraux ouverts |
| MathLab — LeftToSolve : raccordement et recherche | P1 | A269304 : 6/6 sous-résultats, cinq moteurs, cache MCP et traitement réel ; accès API et GitHub direct démontré le 28 décembre | Rejouer la chaîne de lecture/exécution sur la version active ; tester actualisation automatique, provenance et routage des nouveaux problèmes | Traces versions/cache/API ; collecte automatique dynamique et certification de nouvelles hypothèses à établir |
| MathLab — LeftToSolve : contributions externes | P2 | Recherches locales documentées ; accès externe constaté, distinct d'une acceptation | Vérifier contributions et attribution amont | Commits, PR et décisions externes |
| OBSCURA — SIE1 | P0 | 72 576 échéances et 864 séries synthétiques recalculées | Recalcul indépendant | Générateurs, graines, séries et scores |
| OBSCURA — SME2 | P0 | Calibration observée 25,3–75 % au lieu de 90 % | Retrouver 55 tests, comparer modèle simple et complet | Code et résultats détaillés ; calibration insuffisante |
| OBSCURA — 70Q | P1 | −60 % d'évaluations, +0,96 % d'erreur relative | Comparer sélection fixe, adaptative et exhaustive | Coûts et résultats individuels |
| OBSCURA — observations réelles | P1 | Comparaisons limitées, aucune supériorité validée | Prévisions scellées, observations et références simples | Données datées, droits, calibration |
| Coopération — six directions | P0 | S04.27 : 9/9 isolés | Tester arrêt d'un système, refus et intégrité | Traces et versions actives ; indépendance maintenue |
| Coopération — boucle scientifique | P1 | V14 et AB.8 synthétiques ; AB.8 égale le comparateur classique | Test scellé indépendant, ablations, coûts | Protocoles et journaux ; aucune promotion automatique |
| Énergie | P2 | Nombres d'appels et durées seulement | Mesurer physiquement sur matériel comparable | Joules, conditions, répétitions ; aucune économie mesurée |

Les [rapports originaux des 27–28 décembre](evidence.md#nuit-du-27-au-28-décembre-2026--certificats-lean-et-lefttosolve) sont intégrés aux références historiques des rejeux. Une opération déjà démontrée est classée comme acquise dans son périmètre, même si sa restauration actuelle reste une priorité.

## Conditions de clôture
Pour chaque résultat : identifiant, hypothèse, domaine, version et empreinte, données et provenance, protocole, référence, mesures brutes, coûts, échecs, limites, état opérationnel. Séparer démonstration publique, rejeu identique, réplication indépendante et généralisation. Publier uniquement les éléments dont les droits et la confidentialité ont été vérifiés.

Les résultats historiques ne sont pas effacés parce qu'un nouveau rejeu est requis ; aucune nouvelle validation n'est revendiquée ici.
