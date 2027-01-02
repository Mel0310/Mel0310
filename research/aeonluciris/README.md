# ÆONLUCIRIS — Protection et résilience numériques

Bilan du 2 janvier 2027 · Recherche expérimentale indépendante · Nom de travail provisoire.

## Comprendre le projet
Comment protéger des documents, détecter leurs modifications et conserver leur lisibilité malgré les évolutions technologiques ? Les recherches combinent cryptographie standard, récupération, temporalité, ergonomie et veille défensive. Elles prolongent la méthodologie IRIS1414 : confronter les stratégies, mesurer leurs coûts et conserver les réfutations.

## Résultats et limites
| Expérience | Observation | Limite |
|---|---|---|
| J14 | Contrat fictif : deux modifications, un ajout et une suppression | Texte extrait seulement ; auteur inconnu |
| T13 | 1 197 à 1 662 alertes correctes après relecture de 4 096 événements simulés | Information future disponible seulement après coup ; erreurs communes non détectées |
| A06–A14-F | Exercices locaux de frappe, posture et corrections | Pas de validation biométrique ni de clé dérivée des frappes |
| NR01 | 94 empreintes identiques, 79 scripts syntaxiquement valides, 960 rejeux S09/S10 identiques sous Windows | Pas de rejeu fonctionnel intégral |
| S10.1 | 10 contrôles réussis, huit stratégies sur 2 400 trajectoires de 516 mois | Simulation, pas de probabilité réelle de sécurité |
| S11 | Réactivation contextuelle historique proposée | Non exécutée |

S10.1 compare des stratégies de renouvellement sur des risques artificiels. La fenêtre de 12 mois obtient 71,08 % de confidentialité simulée contre 70,83 % sans mémoire ; aucune supériorité statistique générale n'est établie. La stratégie de 18 mois utilise 28 renouvellements contre 43 pour les autres, avec un compromis différent.

## Démonstration
[Document HTML de synthèse](index.html) — à télécharger et ouvrir localement si GitHub affiche le code source.

Les expériences ne constituent ni un produit certifié ni une nouvelle primitive cryptographique. Les archives privées, données individuelles et secrets ne sont pas publiés. Le raccordement réel à IRIS1414 et MathLab reste à valider.
