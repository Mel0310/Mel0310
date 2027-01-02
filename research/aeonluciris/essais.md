# ÆONLUCIRIS · Carnet d’expériences

[Retour au guide](README.md) · 2 janvier 2027

Ces essais partent de questions posées pendant le développement. Les chiffres proviennent des bilans de laboratoire. Chaque expérience teste une propriété précise et les prototypes restent séparés du logiciel RC5.

## Frappe au clavier et chiffrement

Une personne tape-t-elle de la même façon quand elle porte une montre, change de position ou reprend une phrase déjà connue ? Pour ÆONLUCIRIS, la question pratique est de savoir ce qui se passerait si une correction déclenchait une opération de protection. Un simple changement de confort pourrait-il multiplier ces opérations ?

### Du premier essai à la comparaison avec et sans montre

- **A06** — deux séries de trois essais pour observer la variation du rythme lors de la répétition d’une phrase.
- **A07** — deux phrases de 76 caractères, présentées dans les ordres A–B–B–A et B–A–A–B. Inverser l’ordre permet d’examiner si la place d’une phrase dans la série compte.
- **A08** — deux séries de quatre essais sur les phrases A–B–B–A. Le protocole propose d’alterner le port de la montre, en commençant une fois avec et une fois sans. Après chaque essai, le participant précise s’il portait effectivement la montre et s’il ressentait une gêne. La montre ne fournit aucune mesure.
- **A09** — deux séries de quatre essais. Le participant décrit son confort avant et après la saisie et indique s’il a changé de position. La page recommande de travailler sans montre, mais une série entière a été déclarée avec montre.

Les quatre protocoles totalisent **30 essais de phrases**. Seuls les 16 essais A08 et A09 renseignent le port de la montre. Le tableau utilise la déclaration de chaque essai. Dans la seconde série A08, trois essais ont été déclarés sans montre et un seul avec, malgré l’alternance prévue.

### Que mesure une milliseconde ici ?

La page HTML utilise l’horloge du navigateur, `performance.now()`, au traitement de l’événement `keydown` dans la zone d’exercice. Elle ne mesure ni le contact physique du doigt ni la durée de maintien de la touche.

- **Durée A06–A09.** Le premier caractère correct lance la mesure. Le dernier l’arrête. Le temps de lecture avant de commencer et les erreurs avant le premier caractère accepté sont exclus de la durée.
- **Intervalle.** On soustrait l’instant du caractère accepté précédent à celui du suivant. Une erreur laisse le curseur au même endroit. Le temps passé à se corriger allonge donc l’intervalle.
- **Rythme et pauses.** Chaque essai produit une médiane des intervalles. À partir de 1 000 ms, l’intervalle compte aussi comme pause. A09 additionne la durée entière de ces pauses et mesure la dispersion par la médiane des distances absolues à l’intervalle médian.
- **Erreur ou position ?** Trois essais incorrects sur la même lettre comptent pour trois erreurs à une seule position. Dans A06, un essai concentre 85 des 231 erreurs comptées sur les 30 phrases. Ce total ne représente donc pas 231 lettres distinctes à corriger.

**Exemple fictif, en millisecondes**

| Instant | Événement | Ce que le logiciel compte |
|---:|---|---|
| 0 | Première lettre acceptée | Départ |
| 120 | Deuxième lettre acceptée | Intervalle de 120 ms |
| 230 | Erreur sur la troisième lettre | Première tentative incorrecte |
| 340 | Nouvelle erreur au même endroit | Deux erreurs, une seule position |
| 650 | Troisième lettre acceptée | Intervalle de 530 ms depuis la précédente, correction en 420 ms depuis la première erreur |
| 1 750 | Quatrième lettre acceptée | Intervalle de 1 100 ms et une pause |

La médiane de 120, 530 et 1 100 ms vaut **530 ms**. Le délai de correction de 420 ms est déjà compris dans cet intervalle. Seul le protocole A14-F détaille séparément ces délais de correction.

### Ce que montrent les essais de phrases

Chaque essai pèse une fois. Le rythme du groupe est la médiane des intervalles médians de ses essais. Une valeur plus élevée correspond à un espacement plus long entre caractères acceptés.

| Série | Montre | Essais | Rythme | Erreurs médianes par essai |
|---|---|---:|---:|---:|
| A08 | Avec | 3 | 123 ms | 6 |
| A08 | Sans | 5 | 118 ms | 1 |
| A09 | Avec | 4 | 119 ms | 8,5 |
| A09 | Sans | 4 | 113 ms | 6 |
| A08 et A09 | Avec | 7 | 120 ms | 6 |
| A08 et A09 | Sans | 9 | 115 ms | 6 |

Dans la première série A08, la phrase A passe de 130 ms avec montre à 113 ms sans montre. Pour la phrase B, les valeurs sont de 123 et 118 ms. **L’écart varie donc même à l’intérieur d’une série.**

Dans A09, les trois essais terminés avec une gêne déclarée donnent une médiane de 11 erreurs, contre 4 pour les deux essais terminés confortablement et 6 pour les trois jugés acceptables. Le sens de la relation reste ouvert. Une position inconfortable pourrait gêner la frappe, et une succession d’erreurs pourrait aussi modifier le ressenti final.

Ces mesures répétées chez une seule personne ne permettent pas d’attribuer les 5 ms d’écart global à la montre. L’ordre, la phrase, la posture, la fatigue et l’entraînement varient ensemble.

### A14-F · Quand déclencher une opération ?

Pour 16 essais de codes fictifs, le chronomètre part de la première tentative de caractère prise en compte, même incorrecte. Il s’arrête au dernier caractère correct. Les intervalles restent calculés entre caractères acceptés. La page conserve les instants relatifs et positions des erreurs et des corrections sans exporter les lettres réellement tapées.

Les six essais avec montre précèdent les dix sans montre. Les médianes des rythmes sont respectivement de 208,25 et 160,5 ms. L’effet éventuel de l’entraînement se confond ici avec le retrait de la montre. Les codes courts et les phrases restent analysés séparément.

Les 13 erreurs concernent **six positions corrigées**. Le délai médian entre la première erreur d’une position et sa correction est de **1 573 ms**. Voici combien d’opérations chaque règle aurait demandées sur les mêmes essais terminés.

| Règle simulée | Déclenchements |
|---|---:|
| Aucune opération liée à la frappe | 0 |
| Chaque tentative incorrecte | 13 |
| Première erreur à chaque position | 6 |
| Correction réussie de chaque position | 6 |
| Une fois par tranche fixe d’une seconde contenant une erreur | 7 |
| Par groupe complet de huit erreurs dans un même essai | 0 |
| Chaque seconde complète de saisie | 54 |

Attendre la correction ramène le nombre d’opérations de 13 à 6. Déclencher dès la première erreur de chaque position donne aussi 6 opérations, mais plus tôt. Un essai abandonné avant correction pourrait départager ces règles. A14-F écarte les essais annulés.

### Trois hypothèses pour protéger les données

1. **Changer la représentation des caractères selon leur position et le contexte temporel.** C13 a testé des transformations sur des octets fictifs. L’expérience ne vérifie pas ce qui se passe sur un clavier réel avant la réception de la frappe par le logiciel. Elle n’établit aucun gain de confidentialité.
2. **Renouveler la protection qui entoure la clé du fichier.** Le document est chiffré avec une clé. Une seconde opération protège cette clé dans une enveloppe. X01 a testé le renouvellement de cette enveloppe après une authentification supposée réussie. Dans le microbanc X02, renouveler l’enveloppe traitait 32 octets contre 4 128 pour le renouvellement incluant le document fictif. Ces volumes excluent les frais de stockage et ne mesurent pas l’énergie.
3. **Utiliser le rythme comme signal de gestion.** Une hypothèse serait de regrouper les mises à jour lorsque les corrections se répètent. Il reste à comparer ce choix à un calendrier fixe, à budget égal, en mesurant délais, opérations inutiles et récupération après interruption. Le comportement de frappe ne doit pas conditionner à lui seul l’accès aux archives.

Les exercices HTML n’ont chiffré aucun mot de passe. Ils ne valident ni une identité biométrique ni une clé issue des erreurs ou des millisecondes. Aucun de ces automatismes n’est annoncé comme fonction du coffre RC5.

*Sources internes vérifiées pour les mesures de frappe — pages HTML A06 à A09 et A14-F, tableau ESSAIS_A10 et bilan A14-F. Les résultats publiés sont agrégés. Les événements individuels restent privés.*

### Comment limiter la taille du journal ?

**X08** a rééchantillonné les essais dans quatre scénarios. Pour le scénario stable, voici ce que les méthodes conservent sous une limite commune de 4 096 octets pour le journal chiffré.

| Méthode | Sessions récentes détaillées | Taille finale | Temps du banc |
|---|---:|---:|---:|
| M4 · résumés | 212 | 3 495 octets | 214 ms |
| M6 · compression et résumés | 1 049 | 3 286 octets | 1 485 ms |
| Compression conditionnelle | 1 049 | 3 286 octets | 1 483 ms |

Les trois variantes ont préservé les statistiques vérifiées sur 20 blocs. Pour réduire le journal, on résume des enregistrements anciens avant de chiffrer le nouvel état. Les détails individuels résumés sont perdus. La limite exclut la mémoire vive et les fragments. Les temps ne mesurent pas la consommation électrique.

## Peut-on restaurer un document sans Internet ?

**C15 et H01** ont comparé le stockage brut et la compression conditionnelle avant chiffrement. Sur les données synthétiques, le volume compté passe de 2 203 525 à 1 175 055 octets. Les deux modes restaurent 64 documents sur 64 avec les trois nœuds locaux disponibles. Le texte répétitif se compresse bien. Les données aléatoires ou déjà compressées profitent peu de cette étape.

**H02** a prolongé le test avec 16 documents et 512 combinaisons de disponibilité. Les nœuds étaient des dossiers du même disque. **R03** a testé un décodeur autonome sur 32 combinaisons de disponibilité, avec cinq cas de corruption et quatre documents restaurés. Le déchiffrement dépend encore de Python, de sa bibliothèque cryptographique et du secret. Une empreinte permet de contrôler le résultat. Retrouver les données exige des copies ou des fragments suffisants.

**À vérifier ensuite** — refaire la restauration sur une seconde machine déconnectée, avec des supports distincts et une référence de confiance conservée séparément.

## Quels coûts apparaissent à long terme ?

**L01** suit 1 000 trajectoires fictives pendant dix ans. La réplication atteint 99,87 % de disponibilité cumulée et perd une archive. La variante hybride atteint 99,73 % et ne perd aucune archive dans ce modèle. Son archive hors ligne est supposée intacte et accessible. Cette hypothèse favorise la variante hybride. Une stratégie qui perd les documents tôt consomme ensuite moins de stockage, ce qui fausse une comparaison fondée sur le volume seul.

**X04–X05** étend la simulation à vingt ans. Les trois politiques hybrides donnent 13 pertes sur 200 et 96,56 % de disponibilité, malgré des fréquences de renouvellement différentes. Les pannes et le vieillissement sont hypothétiques. Une mesure sur du matériel réel reste nécessaire pour estimer l’énergie.

## Ce que les autres pistes ont appris

- **C13–C14** — changer la représentation selon la position ou le contexte modifie les mesures de diffusion. Dans C14, les variantes avec redondance ont récupéré les mêmes 960 cas de perte. Le traitement complet a pris 1,59 ms en médiane contre 0,043 ms pour AES avec redondance sur ces petits blocs. Aucun avantage supplémentaire de confidentialité n’est démontré.
- **Miroir01** — sur 64 documents fictifs, les substitutions ont été refusées. La copie artificielle a accru le stockage mesuré de 19,62 %. Aucune résistance particulière à une IA n’a été évaluée.
- **T13** — sur 4 096 événements simulés, la relecture avec des repères ultérieurs a signalé 465 décalages corrects de plus. Ce gain exige d’attendre ces repères. Une erreur commune à toutes les horloges reste invisible.
- **S11** — l’historique change parfois le calendrier de renouvellement. Le bilan global sur la confidentialité simulée reste neutre. [Voir les conditions et les résultats](README.md#aeonwatch-s11).

Ces résultats décrivent des essais distincts. Aucune expérience ne valide encore l’ensemble sur plusieurs appareils en conditions réelles.
