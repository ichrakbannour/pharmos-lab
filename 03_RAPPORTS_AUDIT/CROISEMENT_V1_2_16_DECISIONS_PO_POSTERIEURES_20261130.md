# Croisement des blocs v1.2.16 avec les décisions PO postérieures — 30/11/2026

**Objet :** établir quelles parties du dossier maître source v1.2.16 peuvent être conservées comme historique, lesquelles sont complétées ou supersédées par les décisions PO déjà publiées dans le dépôt.  
**Nature :** contrôle documentaire ; aucune nouvelle décision ni validation technique.

## 1. Tableau de priorité

| Bloc de la conception v1.2.16 | Source plus récente dans le dépôt | Lecture à retenir au 30/11 |
|---|---|---|
| §6.10 — autorisations collaborateurs, opérations sensibles, absence de seconde validation systématique (annotation du 10/11) | Décision PO du 20/11/2026 sur l'ADMIN-PHARMACIEN TITULAIRE, le remplaçant temporaire et la correction/annulation par un collaborateur | Le bloc v1.2.16 reste historique et cohérent sur l'absence de validation transactionnelle systématique, mais la décision du 20/11 précise l'autorité du titulaire, l'absence de pouvoirs implicites du remplaçant et la séparation entre droit d'exécuter et permissions distinctes de corriger/annuler. Les noms et découpages finaux des permissions restent ouverts. |
| §9.3 — DSP-15.1 à DSP-15.5, vente hors stock et affectation du stock reçu | Addendum de réconciliation PT-16 / PO-01 / HAR-36 du 30/11 et documents de conception stock postérieurs | DSP-15.5 demeure une règle métier PO ; HAR-36 est un reliquat de conception sur l'exclusion du stock reçu non affecté du vendable, sans recréer un compartiment physique RESERVE. HAR-36 reste ouvert et ne constitue pas un arbitrage PO nouveau. |
| §9.3 — réservation avec avance DSP-16.15 / DSP-16.21 à DSP-16.24 | Matrice PO v1.3.5, décisions postérieures et addenda EXT05/finance | Conserver les règles métier consignées, mais ne pas déduire que les articulations encore explicitement ouvertes (HAR-27, HAR-33/34, HAR-48, QPF-19/QPF-24, VEF-13) sont résolues. Les annotations ne valent pas validation comptable/fiscale/juridique. |
| §18 — D40 et compteurs historiques 17/62/5/2 | Matrice D1–D86 v1.3.5 | La matrice v1.3.5 est la source de statut courante : **20 arbitrées, 61 proposées, 3 à réexaminer, 2 caduques**. Les compteurs imprimés dans le corps v1.2.16 ne sont pas la référence de pilotage. |
| §9.3 / §18 — D6, D37, D44 et tiers payant | Matrice PO v1.3.5 et addendum INC-06 / option B du 27/11 | D6, D37 et D44 sont arbitrées selon l'option B ; le modèle complet reste documenté, mais la V1 est limitée au remboursement par l'assuré et aux conventions privées ; tiers payant CNAM/mutuelles exclu de la V1. Cela ne signifie pas abrogation juridique des conventions ni validation réglementaire de R23–R33. |
| §9.5 — TVA et fiscalité | Clarification PO TVA du 27/11/2026 | Champ TVA présent sur chaque produit ; 7 % prérempli comme défaut opérationnel ; modification par produit réservée au titulaire ; 0 % admis ; historisation et taux figé sur chaque ligne de vente. R44 reste ouvert ; le taux initial de 7 % n'est pas une qualification fiscale universelle. |
| §9.5 / §9.6 — permissions et corrections financières | Workboard documentaire courant et décisions PO datées | `finance.operations.correct` et `cash.accounting_day.close` restent des permissions proposées, non créées. QPF-19/QPF-24 et HAR-37 restent ouverts selon le pilotage. Aucun droit ne peut être activé sur la seule base des propositions du dossier historique. |

## 2. Contrôle ciblé des sources PO

### Gouvernance du 20/11

La décision PO du 20/11 est explicitement qualifiée de complément et supersession partielle des documents du 17/11. Elle établit notamment :

- l'ADMIN-PHARMACIEN TITULAIRE est l'autorité suprême de sa pharmacie et corrige/annule ses propres opérations sans approbation tierce ;
- un remplaçant temporaire reste un collaborateur et ne reçoit aucun pouvoir ADMIN implicite ; ses droits sont explicitement attribués, limités en périmètre et en durée ;
- un collaborateur peut corriger/annuler sa propre opération uniquement si la permission correspondante, distincte du droit d'exécuter, lui a été attribuée préalablement et explicitement ; une fois autorisé, il agit sans approbation transactionnelle supplémentaire ;
- les noms et le découpage final des permissions, leur portée et certaines limites restent non tranchés.

Cette source prévaut sur toute formulation antérieure incompatible de la conception v1.2.16. Elle ne crée aucun D87.

### TVA du 27/11

La clarification TVA est une décision fonctionnelle postérieure et explicite. Elle prévaut sur les anciennes formulations d'absence de taux initial. Le taux de 7 % est un préremplissage opérationnel, et non une présomption fiscale générale. R44 reste ouvert.

### Matrice PO v1.3.5 du 27/11

La matrice v1.3.5 indique les totaux courants 20/61/3/2 et l'arbitrage INC-06 / option B. Elle prévaut sur les compteurs historiques v1.2.16 (17/62/5/2) et sur ses formulations de tiers payant antérieures à l'option B.

## 3. Réserves qui demeurent

- Les points R réglementaires ne sont pas fermés par les décisions métier.
- VEF-01 à VEF-13 restent NON OBTENUES.
- HAR-36 reste un point de conception ; QPF-19/QPF-24 et HAR-37 restent ouverts selon le tableau de pilotage.
- Les permissions financières proposées ne sont pas créées.
- Aucun test n'a été exécuté dans le cadre de ce croisement ; les scénarios décrits sont des spécifications.
- Aucune migration, build, modification de code, action DEMO ou mise en service n'a été réalisée.

## 4. Conclusion

La v1.2.16 peut être conservée comme **source historique de conception au 23/11/2026**, mais elle ne doit pas être promue sans réécriture contrôlée ou addenda de priorité. La lecture active résulte de la combinaison de la source historique, de la matrice PO v1.3.5, des décisions PO postérieures et des addenda datés du dépôt. Les conflits doivent être résolus par priorité documentaire explicite, jamais par simple ordre de version.
