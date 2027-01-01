# Provenance SHA-256 et audit des régressions historiques

[English / original source](sha256-provenance.md) · [Portfolio français](README.md)

Source : transcription archivée de l'audit du 31 décembre (Texte collé (2)(20261231-003401).txt), retrouvée pendant l'audit. Empreintes transcrites des éléments historiques, non recalculées durant cette session.

| Archive | SHA-256 |
|---|---|
| IRIS_OPERATIONNEL_20261228_005549.zip | aa9b7c14ca599ee99487d52d620a225207bf07a344bd12888a7dd690d69250b6 |
| IRIS_R31_PATRIMOINE_LANGAGE.zip | e910dfd6785c9d71807b5d2d9ec320ded352aeae0bd7ac970d6580efc205119d |
| IRIS_R15_MERA_HISTORIQUE.zip | 521b222e0d5552325d372ec5a8310962012957861be805aba3872226aa2c8761 |

Audit historique R31/R15 : CRC 2/2 et empreintes internes 51/51 ; 351 occurrences de modules, 45 contenus distincts, 30 archives imbriquées. R31 contient K44 avant/après entraînement, modèles sémantiques, restauration Matrix, pont V6, MERA V1–V5 et quatre bases SQLite. K44 Linux rapporte 6/21 avant et 21/21 après entraînement par application.

La comparaison du 29 décembre avec la référence du 28 rapporte des modules coordination, représentation, langage, coopération et MERA identiques, orchestrateur différent. Empreintes complètes par module non retrouvées ici ; préfixes C39D3B, A6B163, 485C6B, 369F91 insuffisants à établir l'identité.

Le CSV IRIS_comparaison_sources.csv du 25 décembre compare les versions 22, 42C, 50E9.1 et MathLab alors courant. Exemple d'empreinte historique arith_v04/orchestrator.py : 2cf0f52f0c892cb96ca7d15bb05da878b2112b1c26484d76718cfd00ba3c837f, identique dans les quatre colonnes pour la copie du laboratoire V10 original. Ce n'est pas l'orchestrateur Personal AI.

Manquent : archive exacte avant Liaison01/02 du 30 décembre et empreintes, manifeste Windows actuel, archives C617 complètes et empreintes, rapports originaux L166/L167 et empreintes des exports Matrix, pièces d'octobre/novembre. Comparer source, configuration, bases, routage et exécution réelle séparément. Égalité d'empreintes = identité des octets, non preuve du fonctionnement ; identifiants Git et SHA-256 de fichiers non interchangeables. Aucun code privé ni contenu de conversation publié.
