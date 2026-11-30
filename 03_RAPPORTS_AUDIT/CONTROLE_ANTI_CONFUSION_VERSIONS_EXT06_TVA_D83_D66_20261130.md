# PHARM'OS — Contrôle anti-confusion des versions EXT06 et des règles TVA / D83 / D66

**Date :** 30/11/2026  
**Périmètre :** deux copies EXT06 publiées, addendum de réconciliation v1.1.6, matrice PO candidate v1.3.6 et clarification PO TVA du 27/11/2026.  
**Nature :** contrôle documentaire et de provenance. Aucun arbitrage nouveau, aucun changement de statut D/R, aucun code, test, migration, prototype ou GO technique.

## 1. Conclusion opérationnelle

Trois objets doivent être distingués :

1. `EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md` : copie historique de revue du 03/11/2026. Elle ne constitue pas la référence courante.
2. `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md` : copie de consultation réconciliée, avec des clarifications postérieures, notamment TVA et D83. Le suffixe « (1) » est un artefact de nommage, pas une version.
3. `EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.6.md` : source la plus récente identifiée dans l'archive complète, 215 399 octets, 1 711 lignes, SHA-256 `7322bae07aafacd006980d35ae1370f9c71e8659061330aeea36dcaf0be34b88`. Cette source n'est pas publiée comme fichier autonome dans le dépôt ; ses apports sont partiellement restitués dans la copie courante et l'addendum du 29/11.

**Règle de lecture :** décisions PO et matrice courante d'abord ; clarification TVA datée ; copie de consultation EXT06 (1) avec l'addendum v1.1.6 ; enfin seulement les copies historiques. Ne pas utiliser EXT06 v1.1 pour déduire les règles actuelles.

## 2. Divergences de fond confirmées

| Sujet | Copie historique v1.1 du 03/11 | Référence PO / copie réconciliée | Conclusion |
|---|---|---|---|
| TVA | §1.2 indique qu'aucune valeur fiscale n'est fournie par défaut ; §4.5 renvoie la saisie des taux à des sources et validations. | Clarification PO du 27/11 : champ présent dès l'origine, prérempli à 7 %, modifiable produit par produit par l'ADMIN-PHARMACIEN titulaire, y compris à 0 %, historisé ; taux appliqué figé sur chaque ligne de vente. La copie EXT06 (1) reprend cette règle. | La formulation historique est supersédée sur le fonctionnement par défaut. R44 demeure ouvert pour la validation fiscale externe ; le défaut opérationnel de 7 % ne signifie pas que ce taux est légalement applicable à tous les produits. |
| D83 — plan de comptes | Le tableau historique D83 dit que le modèle indicatif reste inactif tant que l'expert-comptable ne l'a pas validé. | La matrice PO courante indique un modèle standard indicatif, adaptable par l'administrateur, sans validation préalable obligatoire d'un expert-comptable. L'addendum EXT06 v1.1.6 §2 confirme explicitement que l'ancienne condition est supersédée. | Ne pas réintroduire le verrou historique. R46 reste ouvert ; le caractère indicatif ne vaut pas validation des comptes officiels. |
| D66 — délégations | La copie v1.1 rattache le pouvoir de gestion des délégations à D66 et formule l'administrateur comme gestionnaire unique. | D66 est caduque dans la matrice PO ; elle ne confère aucun droit. La copie EXT06 (1) et les addenda signalent cette caducité. | Toute lecture qui présente D66 comme arbitrée est erronée. Ne pas déduire de D66 un droit effectif, une délégation automatique ou un régime de gouvernance supplémentaire. |
| D72–D86 | La copie v1.1 expose des propositions et formulations du 03/11, avant les arbitrages PO ultérieurs. | L'addendum v1.1.6 §2 réconcilie les décisions D72–D86 avec la matrice PO v1.3.5 ; la matrice candidate v1.3.6 corrige ensuite uniquement le contrôle §9 sur ARB-03, sans modifier les statuts D. | Les statuts courants doivent être lus dans la matrice PO candidate v1.3.6 et les clarifications PO, pas dans les tableaux historiques EXT06 v1.1. |

## 3. Contrôles de cohérence complémentaires

- La copie EXT06 (1) mentionne explicitement la TVA à 7 % et la possibilité de 0 % au §1.2 et §4.5 ; elle décrit D83 comme un plan comptable standard indicatif utilisable sans validation préalable obligatoire.
- La copie historique EXT06 v1.1 contient encore les anciennes formulations TVA et D83 ; elles ne doivent pas être recopiées dans une révision actuelle.
- L'addendum du 29/11 rétablit les détails de conception W4-D, W13–W15, CP1–CP13, EX1–EX11, MT1–MT11 et les suites de tests de la source v1.1.6. Ces éléments restent des spécifications documentaires : ils ne prouvent ni implémentation ni tests exécutés.
- ARB-01 demeure ouvert ; les détails techniques liés à SQLite, aux déclencheurs et aux mécanismes de stockage de la source v1.1.6 ne sont pas un choix de moteur.
- Les validations externes R44 et R46 restent ouvertes. Aucun statut réglementaire n'est fermé par cette clarification.

## 4. Actions documentaires et limites

1. Conserver les deux copies existantes sans suppression ni renommage ; leur rôle historique/courant est désormais explicitement distingué.
2. Conserver l'addendum v1.1.6 comme pont de provenance ; ne pas prétendre que la source complète est publiée individuellement dans le dépôt.
3. Pour toute révision future d'EXT06, partir de la copie de consultation réconciliée et de l'addendum, puis contrôler chaque divergence contre la matrice PO candidate et les clarifications datées.
4. Mettre à jour l'index EXTENSIONS pour faire apparaître la hiérarchie candidate v1.3.6, sans réécrire rétroactivement les références v1.3.5 des addenda historiques.

**Aucun statut D1–D86 ou R1–R55 n'est modifié. Aucun GO P0, GO STOCK, GO réglementaire ou GO technique n'est accordé. Aucun flux CNAM/mutuelle n'est activé.**
