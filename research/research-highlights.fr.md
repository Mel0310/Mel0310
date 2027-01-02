# Résultats scientifiques marquants

[Mise à jour : 2 janvier 2027](research-highlights.md) · [English version](research-highlights.md)

Ce registre synthétise les expériences historiques et les travaux mathématiques. Les tests rapportés ne sont pas rejoués ici ; les archives et moteurs privés ne sont pas publiés.

## 1. De l'esprit critique au raisonnement exécutable

La question centrale est de savoir si un système peut examiner une proposition et sa négation, identifier les conditions nécessaires et suffisantes, comparer les représentations et conserver les méthodes validées plutôt que simplement mémoriser les réponses.

| Étape historique | Observation rapportée |
|---|---|
| 23 | 42/42 contradictions détectées |
| 26 | 84/84 certificats |
| 29A → 29B | Recherche rétrograde : 0/3 → 3/3 ; la recherche bidirectionnelle corrigée reste plus coûteuse que la recherche directe |
| 49C | 10 000 comparaisons sur 40 configurations |
| 51C65 | 48/48 contrôles métacognitifs stables |
| 51C66 | 16/16 contrôles, 80/80 essais ; verdicts invariants sous cinq cadrages testés |
| 51C67 | 72/72 contrôles rapportés d'apprentissage stratégique et de confrontation ; aucun chevauchement canonique rapporté |

Exemple : la clause x ∨ y possède trois affectations booléennes satisfaisantes. Son enveloppe affine sur F₂ contient quatre affectations. L'implication de la clause vers son enveloppe affine est vraie, mais la réciproque échoue en (0,0). Une représentation peut donc préserver une condition nécessaire sans préserver sa suffisance.

La confrontation rétrograde n'est pas présumée supérieure : le moteur direct demeure une référence. Les mécanismes RBE, MPE, MEE, MERA et l'apprentissage stratégique doivent être évalués séparément de leur raccordement actuel.

## 2. Mathématiques et transfert

- **P contre NP :** classes de résidus affines, décomposition structurelle, SAT, expériences de Tseitin et de parité, réfutation d'invariants candidats. Voir [Résultats et limites](evidence.md) pour l'identité du rang. Le problème général reste ouvert.
- **Collatz :** élimination finie de classes de résidus, expériences de collisions et de descente, suites associées. Un résultat historique à profondeur 20 rapporte environ 97,39 % d'élimination dans la classification testée ; ce n'est pas une preuve de convergence.
- **LeftToSolve :** les travaux historiques comprennent A262922, A182560, A351871 et A269304, la vérification formelle et l'analyse exploratoire de suites. Le statut des contributions et de leur acceptation doit être vérifié auprès du projet d'origine avant de revendiquer une validation externe.
- **Résultats de la nuit du 27–28 décembre vérifiés dans les sorties techniques originales :** Collatz, 2 114 classes concordantes à profondeur 16, deux hypothèses réfutées, quatre classes à profondeur 8 avec certificats Lean compilés valables réutilisés sous Windows ; A269304, 6/6 sous-résultats et cinq moteurs sans Qwen avec accès à l'énoncé depuis le cache MCP. Accès direct à l'API LeftToSolve confirmé séparément le 28 au matin. [Détail des preuves, domaines et limites](evidence.md#nuit-du-27-au-28-décembre-2026--certificats-lean-et-lefttosolve).
- **Cycle 617 :** le vérificateur historique rapporte 960 réponses à des instances de tâches, 300 classes de base disjointes et des contrôles de régression et d'intégrité par rapport au cycle 615. Le transfert est conditionnel ; le solveur seul peut être plus rapide.
- **MathLab V0.20 :** le nombre d'appels aux filtres est passé, selon les résultats rapportés, de 1 044 à 797 en théorie des nombres, de 464 à 437 en théorie des graphes et de 9 à 9 en SAT, sans divergence rapportée dans les exclusions. Aucun avantage universel du transfert n'en découle.

### Exemple mathématique démontré

Pour un entier k, 6 divise n(n²+k) pour tout entier naturel n si et seulement si k ≡ 5 (mod 6).

**Nécessité :** prendre n=1 ; 6 doit diviser 1+k.

**Suffisance :** écrire n(n²+k) = (n−1)n(n+1) + (k+1)n. Le produit de trois entiers consécutifs est divisible par 6, et le second terme l'est également lorsque k ≡ 5. Pour chaque valeur exclue de k, n=1 constitue un contre-exemple.

Cette démonstration élémentaire illustre la méthodologie ; elle n'est pas revendiquée comme un théorème mathématique inédit.

## 3. OBSCURA : les résultats négatifs comptent

Le contre-audit historique de SIE1 rapporte le recalcul de 72 576 échéances de prévision et de 864 séries, avec concordance des scores à environ 10⁻¹⁵ près. Il s'agit de mondes synthétiques, non de prévisions validées dans le monde réel.

Les liens croisés de SME2 améliorent les résultats lorsque leur orientation supposée est correcte, mais peuvent les dégrader autrement. La couverture des intervalles nominaux à 90 % est rapportée à 75 % même avec des liens corrects, et à environ 25–42 % dans les autres cas. Un score simple 40/30/30 égale le score SME plus complexe fondé sur les familles dans les quatre mondes testés. Le code source complet de SME2 et ses 55 tests n'étaient pas disponibles lors du contre-audit historique cité.

Conclusion : conserver l'indépendance des moteurs, la provenance, l'abstention et les échanges conditionnels. La complexité doit démontrer son utilité face aux méthodes de référence simples.

## 4. Architecture cognitive et ressources

Les développements historiques comprennent la correction linguistique contextuelle, le routage sémantique E5/MiniLM, la grammaire typée, le contexte persistant des sessions, l'apprentissage stratégique, la recherche externe avec provenance et les échanges conditionnels entre IRIS1414, MathLab et OBSCURA. Mistral a été étudié comme outil d'entraînement linguistique hors boucle de résolution, plutôt que comme solveur mathématique indispensable.

Les tests linguistiques rapportés comprennent 21/21 contrôles par application et 82/82 contrôles transversaux. Ces tests historiques sont bornés et ne démontrent pas que toutes les capacités restent raccordées à l'interface actuelle.

Les recherches sur les ressources distinguent la réutilisation exacte, la sélection adaptative, la compression et les mécanismes expérimentaux inspirés des fractales et de la synchronisation. Les nombres d'appels, de candidats et les durées ne constituent pas des mesures de consommation électrique ou d'émissions de carbone.

## 5. Feuille de route pour la reproductibilité

1. Conserver les sorties originales retrouvées des 27–28 décembre et compléter les protocoles versionnés, manifestes et fichiers Lean/objets compilés à rejouer.
2. Distinguer démonstrations, observations computationnelles finies, hypothèses réfutées et questions ouvertes.
3. Rejouer les méthodes de référence indépendantes et les tests sur données réservées ; rapporter les échecs et les coûts totaux.
4. Vérifier les contributions auprès des projets d'origine et les licences des tiers.
5. Publier uniquement les éléments examinés et autorisés ; préserver les moteurs privés et les sites.

Sources : historiques de développement IRIS1414 et MathLab de décembre 2026, notamment les étapes 29A–51C67, MathLab V0.20, le cycle 617 et le contre-audit SIE1/SME2. Les documents privés originaux ne sont pas redistribués. Voir également la [méthodologie](methodology.md), l'[historique](history.md) et les [limites scientifiques](research-limitations.md).
