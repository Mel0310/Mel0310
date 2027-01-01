# Matrice priorisée des validations

[Portfolio](README.md) · [Autonomie cognitive](bounded-autonomy.fr.md) · [Résultats détaillés](research-highlights.fr.md) · [Avancées du 31 décembre](2026-12-31-progress.fr.md)

Proposition de feuille de route, pas un nouveau banc. **P0** : bloquant ; **P1** : majeur ; **P2** : consolidation.

| Système / sujet | Priorité | Preuve publique ou observation historique | Rejeu nécessaire | Données à retrouver / limite |
|---|---|---|---|---|
| IRIS — continuité | P0 | Écarts Matrix/console documentés | Rejouer les demandes exactes entre versions | Exports, identifiants, empreintes et traces |
| IRIS — langue et routage | P0 | L15.2 complémentarité MiniLM/E5 et erreurs communes | Corpus inédit, négations, ambiguïtés et fautes | Scores bruts, seuils et erreurs |
| IRIS — autonomie locale | P0 | Calculs bornés sans LLM ; IRIS28.3 : 50/50 essais Linux isolés | Désactiver le LLM et tracer tous les appels ; rejouer sous Windows et dans Matrix | Dépendances et moteur effectivement appelé |
| IRIS — sélection autonome et composition | P0 | L17.5 : deux problèmes auparavant bloqués, résolus puis stratégie réutilisée sans LLM | Rejouer sur cas inédits, comparer moteur seul, composition et référence ; corriger les contrôles de garde | Validation globale L17.5 négative ; aucun déploiement certifié |
| IRIS — exploration différée | P0 | IRIS28.3 et L17.4 : reprise mémorisée, budget et arrêt ; six catégories de contrôle L17.4 réussies | Rejouer reprise après interruption, absence de tâche, refus, budget et arrêt ; vérifier file persistante et déclencheur réel | Consolidation simulée ; fonctionnement continu non établi |
| IRIS — apprentissage stratégique et persistance | P1 | 51C67 : 72/72 ; MERA V2 : sélection adaptative rapportée | Tester après redémarrage, sans mémoire et sur familles inédites ; mesurer le coût complet | Journaux, domaines de validité et empreintes ; pas de généralisation |
| IRIS — MERA/confrontation | P1 | 20/20 MERA ; 80/80 essais 51C66 ; 72/72 51C67 | Ablations, tâches inédites, coût total | Protocoles versionnés ; pas de généralisation établie |
| MathLab — preuves | P0 | Divisibilité et identité du rang vérifiables publiquement | Contrôler énoncés, hypothèses et portée | Ne pas revendiquer leur nouveauté |
| MathLab — certification | P0 | Cycle 617 : 960 réponses, 300 classes disjointes ; cycle 613 rejet de preuve corrompue | Vérificateur indépendant et injection de certificats invalides | Instances, certificats, manifeste |
| MathLab — transfert | P1 | V0.20 : 1044→797, 464→437, 9→9 appels | Comparer direct, transfert, solveur seul et garde | Classes inédites, coût total |
| MathLab — Collatz/SAT | P1 | Résultats finis et réfutations rapportés | Recalcul exhaustif borné et solveur indépendant | Classes exactes, certificats ; problèmes ouverts |
| MathLab — LeftToSolve | P2 | Recherches historiques documentées | Vérifier contributions et attribution amont | Commits et décisions externes |
| OBSCURA — SIE1 | P0 | 72 576 échéances et 864 séries synthétiques recalculées | Recalcul indépendant | Générateurs, graines, séries et scores |
| OBSCURA — SME2 | P0 | Calibration observée 25,3–75 % au lieu de 90 % | Retrouver 55 tests, comparer modèle simple et complet | Code et résultats détaillés ; calibration insuffisante |
| OBSCURA — 70Q | P1 | −60 % d'évaluations, +0,96 % d'erreur relative | Comparer sélection fixe, adaptative et exhaustive | Coûts et résultats individuels |
| OBSCURA — observations réelles | P1 | Comparaisons limitées, aucune supériorité validée | Prévisions scellées, observations et références simples | Données datées, droits, calibration |
| Coopération — six directions | P0 | S04.27 : 9/9 isolés | Tester arrêt d'un système, refus et intégrité | Traces et versions actives ; indépendance maintenue |
| Coopération — boucle scientifique | P1 | V14 et AB.8 synthétiques ; AB.8 égale le comparateur classique | Test scellé indépendant, ablations, coûts | Protocoles et journaux ; aucune promotion automatique |
| Énergie | P2 | Nombres d'appels et durées seulement | Mesurer physiquement sur matériel comparable | Joules, conditions, répétitions ; aucune économie mesurée |

## Conditions de clôture
Pour chaque résultat : identifiant, hypothèse, domaine, version et empreinte, données et provenance, protocole, référence, mesures brutes, coûts, échecs, limites, état opérationnel. Séparer démonstration publique, rejeu identique, réplication indépendante et généralisation. Publier uniquement les éléments dont les droits et la confidentialité ont été vérifiés.

Les résultats historiques ne sont pas effacés parce qu'un nouveau rejeu est requis ; aucune nouvelle validation n'est revendiquée ici.
