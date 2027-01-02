# IRIS1414 — Capacités historiques et observations de régression

[English / original source](historical-capabilities.md) · [Portfolio français](README.md)

Audit rétrospectif des échanges du 19 au 31 décembre 2026. Le registre associe des rapports historiques et des sorties originales retrouvées, dont celles des 27–28 décembre relues le 2 janvier. Il ne constitue pas un nouveau rejeu indépendant ou une certification du déploiement actuel.

## Développement historique
- 19–23 décembre : matrices d'influence multidomaines OBSCURA, HyperNet/TGIE, SIE/SME, calibration des prévisions, abstention et résultats négatifs entre matrices ; confrontation d'hypothèses MathLab. V28/V29 rapportent 19 identités et respectivement 47/51 réfutations parmi 70 hypothèses. Protocoles exacts originaux en attente.
- 24–26 décembre : raisonnement XOR/affine, transfert stratégique, MERA et reproductibilité scellée. V14 corrige un rejeu non déterministe en publiant le sel engagé après ouverture et en ordonnant les messages de façon déterministe ; 10/10 campagnes identiques rapportées. Phase F indexe 142 changements sourcés.
- 27–31 décembre : routage sémantique, représentations du langage, récupération externe, coopération indépendante, restauration historique et diagnostic des régressions.

## Registre historique
| Capacité | Résultat historique rapporté | Limite |
|---|---|---|
| MERA | R20 20/20 | Activation dans chaque route actuelle non vérifiée |
| Journaux | 12/12 et 8/8 | Tests distincts |
| Routage | 23/23 ; autre essai Windows 21/23 | Environnements/lots différents |
| Langage C3 | 82/82 | Pas une compétence générale |
| Personal AI/MathLab | 62/62 | Historique |
| Interfaces | 44/44 | Écarts ultérieurs Matrix/console |
| SQLite | 26/26 | Historique |
| MiniLM/E5 51C44 | 35/39, inédit 15/16, zéro fausse acceptation rapportée | Routage général non confirmé |
| Recherche externe V7.2 | 7 notices, 3 requêtes | Restriction de sélection et résumés insuffisants observés |
| V7.2 OBSCURA | 3/3 contrôles historiques | Pas de promotion |
| C617 | 46/46, 384 évaluations, 90 transferts, gain rapporté 25,43 % | Copies expérimentales, pas déploiement complet |
| Confrontation Collatz | 2 114 mots de parité/classes affines concordants à profondeur 16 ; deux hypothèses réfutées (sorties originales) | Domaine fini, pas de preuve générale de Collatz |
| Lean — réutilisation | 4 certificats compilés valables réutilisés pour quatre classes de profondeur 8, sous Windows Lean 4.37.1 | Recompilation indépendante, certification de nouveaux lots et routes actuelles à contrôler |
| FAE — cache | 22 393 → 928 appels, résultat identique (banc historique documenté) | Coût complet et énergie non établis universellement |
| LeftToSolve | 27–28 décembre : A269304, cache MCP, 6/6 sous-résultats, 5 moteurs sans Qwen ; 28 décembre : accès HTTPS/API direct attesté | Une indisponibilité ultérieure ne remet pas en cause ces succès ; collecte automatique dynamique et état actuel à vérifier |

[Sorties originales des 27–28 décembre : synthèse et périmètre](evidence.md#nuit-du-27-au-28-décembre-2026--certificats-lean-et-lefttosolve)

## Cas de régression
Audit du 30 décembre : empreintes SHA-256 différentes des modules LeftToSolve V6 et R25/G1. V6 conserve selon le rapport trois archives HTTP, une collecte date/étape, un cache HTTP de 31 663 octets et le suivi des différences, absents de R25/G1. Une différence d'empreinte seule ne prouve pas une régression fonctionnelle ; rejeu comportemental nécessaire.

Interface V7.2 : les questions de recherche libre n'étaient selon le rapport pas transmises au panneau Web malgré la prise en charge côté serveur. Distinguer panne d'interface et panne de récupération.

29 décembre : routeur sémantique désactivé selon le rapport, représentations vectorielles surtout en repli, cascade stoppée après correspondance exacte. Distinguer modèles chargés et réellement appelés.

Comparaison site/labo HyperNet : fenêtre de 28 jours, 4 000 documents, 288 observations, actualisation désactivée et aucun pont IRIS/MathLab vérifié dans cet instantané. Le prototype isolé R10 échoue sur A269304 et P contre NP ; cela ne prouve pas la perte de la capacité MathLab sous-jacente.

## Restauration
Préserver interfaces d'origine et systèmes indépendants. Comparer versions et requêtes exactes ; journaliser provenance, exécution et rendu séparément ; conserver résultats négatifs, vérifier empreintes et rejouer avant promotion. Ne pas coder les réponses en dur à la place du raisonnement.

Le protocole structuré de révision/provenance IRIS-RCP reste une proposition. IrisQL/ALPHEUS/PRISM, RBE/MPE/MEE et les hypothèses astrophysiques de Fermi nécessitent des audits de sources séparés ; FAE dispose déjà d'un banc de réutilisation documenté, dont les autres variantes et le raccordement actuel restent à auditer. Aucune revendication générale en complexité, prévision financière ou énergie. Code privé et historiques bruts non publiés.
