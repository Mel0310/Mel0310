# ÆONLUCIRIS — Protection et résilience numériques

Bilan du 2 janvier 2027 · Recherche expérimentale indépendante · Nom de travail provisoire.

ÆONLUCIRIS aide à **vérifier et protéger des documents sur son ordinateur**. Son objectif est de permettre à chacun de repérer une modification, d’en garder une trace et de protéger une copie sans devoir maîtriser la cryptographie. D’après le guide 1.0 RC5, l’analyse reste locale.

## Que s’est-il passé entre les deux contrats ?

Vous recevez un contrat qui ressemble à celui que vous avez relu. Dans **Comparer**, choisissez l’original à gauche et le fichier reçu à droite, puis cliquez sur **Analyser**. Le filtre **Écarts seuls** permet de passer directement aux passages concernés.

![Deux contrats côte à côte dans ÆONLUCIRIS. Le texte retiré est barré à gauche et le nouveau texte est souligné à droite.](contrat-guide-rc5-p4.png)

*Extrait du Guide d’ÆONLUCIRIS, version 1.0 RC5, page 4, 1er janvier 2027. Contrat fictif.*

| Passage | Original | Version examinée |
|---|---|---|
| Article 2 · Montant | 1 500 € | **9 500 €** |
| Article 3 · Durée | 12 mois | **36 mois** |
| Article 4 · Résiliation | Sans indemnité. | Mention supprimée |
| Article 5 | Absent | Titre d’une nouvelle clause |

Le logiciel compte **deux modifications, un ajout et une suppression**. Il compare le texte extrait des fichiers Word (.docx), PDF et TXT. La mise en page, les images et les notes de bas de page restent hors comparaison. Un scan sans texte exploitable ne permet pas de conclure que les versions sont identiques.

## Que faire ensuite ?

- **Examiner les indices.** Les métadonnées indiquent ce que le fichier déclare sur son auteur ou ses dates. La page Parcours rassemble les traces locales disponibles. Ces indices seuls ne permettent pas d’attribuer la modification à une personne.
- **Documenter le constat.** Dans AeonVault, on peut regrouper les versions dans un dossier, suivre les observations et exporter un rapport. Un scellé signé sert à vérifier plus tard si les fichiers correspondent encore à la référence.
- **Protéger une copie.** AeonCrypt crée une copie chiffrée par mot de passe. Le coffre protège son contenu. Le scellé permet de vérifier son intégrité par rapport à la version scellée.

Le guide présente **AeonVault et AeonCrypt** comme utilisables dans le lanceur RC5. AeonWatch, AeonCivic et AeonGate y figurent encore à l’état de projets.

## Questions de recherche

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

## Architecture du programme

ÆONLUCIRIS — Protection · Vigilance · Souveraineté numérique. Le but est de rendre la protection des données accessible, compréhensible et adaptable, sans obliger les utilisateurs à maîtriser la cryptographie.

| Branche | Mission |
|---|---|
| AeonCrypt | Chiffrement et renouvellement des protections |
| AeonVault | Préservation documentaire et scientifique, comparaison et intégrité |
| AeonWatch | Veille défensive et adaptation aux menaces |
| AeonCivic | Signalement citoyen et coopération institutionnelle, objectif conceptuel |
| AeonGate | Authentification et gestion des accès |

AeonMesh, AeonRecovery et AeonMirror sont des pistes transversales expérimentales : stockage distribué volontaire, récupération et étude de représentations alternatives. Elles ne constituent pas des produits indépendants certifiés.

## Genèse et axes scientifiques

Les recherches reprennent des idées de PRISM-X et SIRIUS-AEON 01 (avril 2025). FOGSHIELD-X, BLACKBOX-V et IRIS-SHIELD sont des références conceptuelles historiques dont les implémentations originales restent à documenter. Les reconstructions récentes ne prouvent pas le fonctionnement des anciens codes.

- **Mathématiques et cryptographie (C, Q)** : permutations, nombre d'or, Fourier, matrices, transformations multicouches, fragmentation et seuils de reconstruction. Les transformations expérimentales n'apportent pas de gain de confidentialité démontré ; certaines sont beaucoup plus coûteuses que le chiffrement standard.
- **Temps (T)** : distinguer ordre, horodatage et preuve indépendante. Les projections vers un futur lointain ne créent pas un verrou temporel. T13 améliore la détection rétrospective, mais ne détecte pas les erreurs communes. T14 étudie les quorums de domaines simulés, pas des horloges indépendantes réelles.
- **Facteur humain (A, D, E)** : cadence, erreurs, corrections et confort. Les exercices A06–A09 totalisent 30 essais ; A14-F ajoute 16 essais selon un autre protocole. Les différences individuelles et les effets d'ordre restent à étudier. Une faute de frappe ne doit ni remplacer un secret ni bloquer définitivement un utilisateur.
- **Documents (J, P)** : comparaison, empreintes, signatures, métadonnées et ancrage des versions. Une empreinte détecte une différence par rapport à une référence fiable ; elle ne désigne pas l'auteur.
- **Stockage et récupération (H, Q, R, L)** : fragments chiffrés, reconstruction par quorum, archives hors ligne et moteur de secours. Les essais locaux ne démontrent pas la résistance à des pannes physiques indépendantes. Une empreinte seule ne permet pas de reconstruire un document perdu.
- **Mémoire et coûts (X)** : renouveler une enveloppe de clé plutôt qu'un document entier lorsque cela convient au modèle de menace ; compacter le journal avant chiffrement sans tronquer les données chiffrées. La réduction des octets traités ne prouve ni gain énergétique ni sécurité supplémentaire.
- **Veille et longévité (S)** : collecte de notices de vulnérabilité, vérification de leur applicabilité, comparaison de politiques de renouvellement sous risques simulés. Aucune date réelle de rupture cryptographique n'est prédite.

## Coopération scientifique envisagée

IRIS1414 doit contribuer à la sélection et à la confrontation des stratégies ; MathLab à leur validation mathématique ; AeonWatch à la veille défensive. Les systèmes restent indépendants, les transferts conditionnels et les changements de protection soumis à validation. Le raccordement opérationnel n'est pas démontré par S10.1.

## Critères d'évaluation

Sécurité, fiabilité et récupération, coût des ressources, simplicité d'utilisation, accessibilité et reproductibilité. Les résultats négatifs sont conservés au même titre que les réussites. Les noms de travail sont provisoires et leur disponibilité reste à vérifier.
