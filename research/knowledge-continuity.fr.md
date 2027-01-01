# Continuité des connaissances

[English / original source](knowledge-continuity.md) · [Portfolio français](README.md)

Une question centrale est d'acquérir de nouvelles capacités sans perdre les acquis validés. Conserver provenance, conditions d'application, résultats négatifs et tests de non-régression. Distinguer composants absents, inaccessibles ou désactivés. Valider les corrections isolément et de bout en bout avant promotion, avec retour arrière.

## Étude de cas historique du 29 au 31 décembre 2026
Audit L16.7 rapporté : 1 882 entrées récupérées ; 754 paires question-réponse absentes ou différentes dans R25, classées en 743 questions absentes, neuf réponses différentes et deux questions bloquées ailleurs. 46 liens explicites sur 25 ensembles de recherche rapportés. Un export Matrix distinct contiendrait dix fils et 273 échanges du 28 au 31 décembre, dont trois continuations de calcul. Ces nombres proviennent de synthèses d'audits antérieurs et attendent une vérification reproductible directe.

Une capacité peut être implémentée mais inaccessible depuis une interface, ou des connaissances historiques peuvent manquer à la mémoire active. Ces modes de défaillance se distinguent du raisonnement incorrect. Le 30 décembre, Matrix enchaîne les calculs (100 puis 900) tandis que la console échoue à les enchaîner. Un traitement de sortie aurait écrasé une réponse mathématique coopérative. La récupération LeftToSolve est indisponible dans un essai séparé.

Validation proposée : comparer les demandes identiques entre interfaces et versions ; journaliser séparément routage, provenance, récupération mémoire, exécution et rendu final ; rejouer réussites et échecs ; interdire toute promotion automatique des corrections non vérifiées.

Archives brutes, moteurs privés et historiques de conversation restent privés. Étude de cas technique bornée, non preuve de continuité cognitive générale. Voir [capacités conversationnelles](conversational-capabilities.fr.md) pour le détail des comptes distincts.
