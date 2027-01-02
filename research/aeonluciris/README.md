# ÆONLUCIRIS — Protection et résilience numériques

![Bouclier Æ animé · Comparer, vérifier, protéger](aeonluciris.gif)

[English](README.en.md) · [Guide pratique](#guide-pratique) · [Frappe et montre](essais.md#frappe-au-clavier-et-chiffrement) · [Expériences](#questions-de-recherche) · [Bilan S11](#aeonwatch-s11) · [Télécharger le HTML autonome (ZIP)](https://raw.githubusercontent.com/Mel0310/Mel0310/main/research/aeonluciris/guide-html.zip)

Bilan du 2 janvier 2027 · Recherche expérimentale indépendante · Nom de travail provisoire.

ÆONLUCIRIS aide à **vérifier et protéger des documents sur son ordinateur**. Son objectif est de permettre à chacun de repérer une modification, d’en garder une trace et de protéger une copie sans devoir maîtriser la cryptographie. D’après le guide 1.0 RC5, l’analyse reste locale.

## Identité visuelle

<p align="center">
  <img src="assets/AEONLUCIRIS_Logo_Anime.gif" width="256" alt="Animation ÆONLUCIRIS : les huit nœuds, l'œil et le bouclier se forment, puis la devise apparaît." />
</p>

**Protéger. Préserver. Relier.** — L'animation symbolise la protection, la continuité et la coopération. Elle ne représente pas une mesure ou une certification de sécurité.

[Animation originale MP4 (9,4 secondes, sans son)](assets/AEONLUCIRIS_Logo_Anime.mp4) · [Emblème statique PNG](assets/AEONLUCIRIS_Bouclier.png) · [Emblème vectoriel SVG](assets/AEONLUCIRIS_Bouclier.svg)

## Guide pratique

<details open>
<summary>Le lanceur sur Windows · version 1.0 RC5</summary>

![Lanceur ÆONLUCIRIS avec AeonCrypt et AeonVault accessibles. Trois autres modules sont en préparation.](lanceur.webp)

</details>

**Par où commencer ?** Ouvrez **AeonVault → Comparer → Exemple** pour essayer le contrat fictif sans utiliser de document personnel. Pour créer directement une copie protégée, ouvrez **AeonCrypt**.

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

### Comment relire un dossier plusieurs mois plus tard ?

1. **Conserver une référence.** Enregistrez une observation du fichier reçu. Elle réunit son empreinte SHA-256, sa taille et sa date. Pour suivre un ensemble de documents, créez un scellé et conservez séparément le dernier scellé de confiance et la clé publique.
2. **Vérifier la nouvelle version.** Dans l’essai J02, le montant a changé alors que le nom, la taille et la date de modification étaient identiques. L’empreinte a révélé un écart. La comparaison du texte a permis de lire le changement.
3. **Séparer les faits des suppositions.** Un nom d’auteur dans un document peut être modifié. Une trace de fichier sur une clé USB peut ne concerner qu’un homonyme. La date du scellé dépend de l’horloge locale. Le rapport doit préciser ce qui reste indéterminé.
4. **Vérifier la restauration.** Le coffre laisse l’original lisible à son emplacement. Restaurez la copie dans un autre dossier et comparez les empreintes. Gardez le mot de passe séparément. Relisez tout rapport HTML avant partage, car il peut contenir des passages du document en clair.

*Source de la présentation du logiciel — Guide d’ÆONLUCIRIS, pages 1 à 5 et 10 à 15. Le mode expert maintient l’accès aux anciens formats.*

## Questions de recherche

Comment protéger des documents, détecter leurs modifications et conserver leur lisibilité malgré les évolutions technologiques ? Les recherches combinent cryptographie standard, récupération, temporalité, ergonomie et veille défensive. Elles prolongent la méthodologie IRIS1414 : confronter les stratégies, mesurer leurs coûts et conserver les réfutations.

### La montre change-t-elle le rythme de frappe ?

Sur 16 essais de phrases, le temps médian entre caractères acceptés, résumé par essai, atteint **120 ms avec montre et 115 ms sans montre**. Les deux groupes ont une médiane de six erreurs. L’ordre et le confort ont varié. On ne peut donc pas isoler l’effet de la montre.

Sur 16 autres essais, cette fois avec des codes fictifs, les 13 erreurs se regroupent en six positions corrigées. Attendre la correction aurait réduit le nombre de mises à jour de la protection. Le gain de sécurité reste à démontrer.

[Voir le chronométrage, les conditions et les sept règles testées](essais.md#frappe-au-clavier-et-chiffrement)

## Résultats et limites
| Expérience | Observation | Limite |
|---|---|---|
| J14 | Contrat fictif : deux modifications, un ajout et une suppression | Texte extrait seulement ; auteur inconnu |
| T13 | 1 197 à 1 662 alertes correctes après relecture de 4 096 événements simulés | Information future disponible seulement après coup ; erreurs communes non détectées |
| A06–A14-F | Exercices locaux de frappe, posture et corrections | Pas de validation biométrique ni de clé dérivée des frappes |
| NR01 | 94 empreintes identiques, 79 scripts syntaxiquement valides, 960 rejeux S09/S10 identiques sous Windows | Pas de rejeu fonctionnel intégral |
| S10.1 | 10 contrôles réussis, huit stratégies sur 2 400 trajectoires de 516 mois | Simulation, pas de probabilité réelle de sécurité |
| S11 | 13 contrôles réussis sous Windows et Linux · 403 calendriers différents sur 3 300 | Bilan net nul sur la confidentialité simulée |

S10.1 compare des stratégies de renouvellement sur des risques artificiels. La fenêtre de 12 mois obtient 71,08 % de confidentialité simulée contre 70,83 % sans mémoire ; aucune supériorité statistique générale n'est établie. La stratégie de 18 mois utilise 28 renouvellements contre 43 pour les autres, avec un compromis différent.

## AeonWatch S11

**Réutiliser d’anciennes observations aide-t-il à choisir quand renouveler une protection ?** Pour isoler cet effet, deux stratégies prennent les mêmes décisions à partir des 36 derniers mois audités, sauf que la seconde peut réintroduire des observations plus anciennes. Les résultats d’audit arrivent avec trois mois de retard.

- **Témoin** — pour un même contexte, si a observations sur b indiquent un risque élevé, le score vaut (a + 1) / (b + 2).
- **Réactivation** — le score combine 80 % du score récent et 20 % du score ancien si au moins quatre observations récentes incluent deux alertes ou plus, si le score récent atteint 0,5 et si huit observations anciennes au moins sont disponibles. Sinon le score récent suffit.
- **Décision** — à partir de six mois, un score de 0,65 peut avancer le renouvellement si les signaux le permettent. À douze mois, il est demandé automatiquement. Le budget autorise au maximum 43 renouvellements en 516 mois.

Les huit stratégies antérieures et ces deux variantes parcourent les mêmes 11 scénarios, avec 300 trajectoires par scénario. Les trois nouveaux cas simulent le retour d’une période de risque élevé, l’inversion des signaux et l’apparition tardive de bruit.

| Indicateur simulé | Témoin récent | Avec réactivation |
|---|---:|---:|
| Confidentialité préservée | 70,27 % | 70,27 % |
| Intégrité préservée | 80,91 % | 81,09 % |
| Disponibilité moyenne | 86,82 % | 86,82 % |
| Renouvellements moyens | 43 | 43 |

Le calendrier change dans **403 trajectoires sur 3 300**. Sur la confidentialité, la réactivation gagne une fois lors de crises répétées et perd une fois lors d’un changement de régime. L’écart d’intégrité reste exploratoire. Les pourcentages de S10.1 portent sur huit scénarios et ceux de S11 sur onze. Les comparer directement ferait varier à la fois la méthode et les conditions du test.

**Contrôle de non-régression.** Les 64 lignes et 48 comparaisons historiques de S10.1 sont reproduites à l’identique. Les bilans S11 Windows et Linux concordent sur les 110 lignes, les 66 comparaisons historiques étendues et les 11 comparaisons des nouvelles variantes. Seule la description de Python change. NR01 n’a pas été relancé dans S11.

[Consulter les résultats S11 par scénario](s11.json) · [Lire les essais de stockage, de frappe et de récupération](essais.md)

Ce banc simule des incidents. Il ne chiffre aucun document et ne prédit aucun délai réel de compromission. AeonWatch reste un projet séparé du lanceur RC5.

## Périmètre public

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
