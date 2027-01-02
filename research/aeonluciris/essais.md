# ÆONLUCIRIS · Carnet d’expériences

[Retour au guide](README.md) · 2 janvier 2027

Ces essais partent de questions posées pendant le développement. Les chiffres proviennent des bilans de laboratoire. Chaque expérience teste une propriété précise et les prototypes restent séparés du logiciel RC5.

## Une faute de frappe doit-elle déclencher une mise à jour ?

**A06 à A09** réunissent 30 essais de saisie de phrases et 231 erreurs comptabilisées. **A14-F** étudie séparément 16 essais sur des codes fictifs. Ces exercices ne mesurent ni le vieillissement réel d’une personne, ni sa capacité à s’authentifier.

**X01** a simulé un événement par erreur. Renouveler l’enveloppe qui protège la clé du document a permis de conserver le même document chiffré. L’expérience suppose l’authentification déjà réussie. La faute ne sert pas de secret.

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
