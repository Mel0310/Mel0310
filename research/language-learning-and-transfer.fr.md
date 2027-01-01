# IRIS1414 — Apprentissage du langage et transfert scientifique

[English / original source](language-learning-and-transfer.md) · [Portfolio français](README.md)

Note rétrospective issue des échanges du 29 au 31 décembre. Tous les chiffres ci-dessous sont historiques, rapportés et non reproduits indépendamment.

## Apprentissage du langage
51C4.2 : 7/11, environ 4,2 ms. 51C5.1 : 11/11 sans Qwen. 51C69 : IRIS 54/54 contre Qwen 37/54 sur le banc rapporté ; répartition des tâches et protocole comparatif à vérifier. EXP : assimilation 11/12, domaine nouveau 5/5, environ 20 ms, zéro appel LLM. Ces résultats n'établissent pas une compétence linguistique générale.

Architecture cible : Mistral comme professeur de langage facultatif ; IRIS valide les connaissances candidates ; représentations A/B, EXP, MiniLM/E5 et mémoire persistante soutiennent l'exécution locale. Généalogie exacte de l'entraînement par professeur non établie.
L15.2 : 16 demandes de routage, initialisation 3 256,945 ms, total 3 503,895 ms ; représentations vectorielles complémentaires mais erreurs communes. L15.5 : 6/7 contrôles, cas automate-vers-machine non résolu.

## Transfert scientifique et OBSCURA
OBSCURA reste indépendant de Personal AI. Expérience historique 70P-OBSCURA : 21 000 échéances synthétiques, 17 configurations, 3/3 contrôles Windows, 1,857 s rapportés. La sélection partielle échange une réduction du calcul contre environ 0,96 % d'augmentation d'erreur rapportée ; métrique à vérifier.

SIE1 rapporte une variation d'origine causale de −7,5 % et de diffusion causale de +39,8 % ; métriques et protocole exacts à retrouver avant interprétation. Résultats négatifs conservés. Les prévisions synthétiques ne démontrent pas la précision réelle.

R24.8 : appels de cache de 22 393 à 928 (−95,86 %), accélération rapportée ×12,75 ; indicateur de vérification resté faux. Ne pas confondre nombre d'appels et énergie.

## Métacognition et reproductibilité
MERA enregistre réussites, erreurs et limites. R62 contient selon le rapport 12 modules et 5 699 lignes ; activation configurée ne prouve pas l'exécution. R20 rapporte 80/80 validations, 74 archives vérifiées par SHA/CRC, 13 319 entrées et 833 sources après 281 ajouts. Inventaire et rapports de tests, non validation scientifique indépendante.

Suite : retrouver protocoles exacts, comparer composants isolés, réserver des tâches inédites, vérifier provenance inter-moteurs et publier des exemples reproductibles expurgés. Code et archives privés non publiés.
