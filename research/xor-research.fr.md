# IRIS1414 — XOR, raisonnement affine et transfert stratégique

[English / original source](xor-research.md) · [Portfolio français](README.md)

Échanges historiques du 24 décembre 2026. Bancs rapportés nécessitant protocoles originaux et reproduction indépendante.

## Étape 34 — Raisonnement affine
Élimination de Gauss sur GF(2) : 500/500 contrôles concordants rapportés. Exemple : 10 variables, 18 clauses CNF, 9 équations affines, rang 9, aucune affectation énumérée. Pour un système affine compatible de n variables et rang r, nombre de solutions 2^(n−r) ; ici 2. Périmètre : contraintes affines, pas CNF arbitraire ou SAT général. Les limites rapportées d'indices/clauses ne prouvent pas un solveur général à 64 variables.

## Étape 35 — Contradiction
Une équation réduite 0=1 certifie l'incompatibilité d'un système affine. Tentative de certification Lean échouée ; ne pas la présenter comme preuve formellement vérifiée.

## Étapes 40A et 50B — Confrontation et transfert
Comparaison des méthodes Horn, 2-SAT, affine et hybride ; Z3 2/2, Lean 0 rapportés. Budgets inégaux limitant la comparaison.
50B : CNF XOR [[1,2],[-1,-2]] deux solutions ; renommage [[9,10],[-9,-10]] également deux. UNSAT [[1],[-1]] zéro ; SAT [[1,2]] trois. Le renommage bijectif préserve la satisfaisabilité et les nombres de solutions. Périmètre rapporté ≤8 variables actives ; Lean/Z3 indisponibles dans cet environnement.

## Étape 51C67 — Apprentissage stratégique
72 instances d'apprentissage et 72 de test, aucun chevauchement canonique rapporté, 72/72 correctes. La politique apprise choisit la référence pour les petits XOR et l'hybride affine pour les grands. Durées moyennes rapportées : apprentissage 4,183 ms, référence 4,541 ms, systématique 44,713 ms. Banc fini ≤8 variables ; aucune revendication générale de complexité ou d'énergie.

## Étape 51C68 et intérêt pour l'écosystème
Graphe cible reliant hypothèses, preuves, réfutations, interprétations, stratégies et conditions de transfert, en conservant les mémoires indépendantes. MERA peut utiliser les preuves relatives aux stratégies ; HyperNet transférer des résultats bornés. Intégration comme objectif, non preuve de déploiement complet.

## Limites
XOR-SAT se résout en temps polynomial par élimination de Gauss ; SAT arbitraire est NP-complet. Ces expériences ne résolvent pas P contre NP. Publier générateurs, graines, matériel, protocole de chronométrage, certificats et comparaisons sur données réservées avant des affirmations plus fortes.
