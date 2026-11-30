# Croisement gouvernance P0 — décisions PO, plan directeur et registre

**Date : 30/11/2026**  
**Périmètre :** plan directeur v1.3.2, tableau GO/P0 v1.3.2, registre d'actions v1.3.2, tableau de pilotage du 30/11, matrice PO D1–D86 v1.3.5 et décision PO de gouvernance du 20/11/2026.

## 1. Verdict

**Cohérence de fond globalement préservée, mais clarification de gouvernance nécessaire avant toute ouverture de P0.** Aucun document examiné ne permet de considérer P0 comme autorisé. Le référentiel commun RÉF-1 à RÉF-10 est identique dans les quatre livrables v1.3.2, mais son identité rédactionnelle ne prouve pas que ses conditions sont satisfaites.

## 2. Constats vérifiés

### GOUV-P0-01 — Ne pas confondre PO et SUPERADMIN APEX

Le plan directeur définit le « propriétaire du projet » comme détenteur des décisions et autorisations P0 (RÉF-2, RÉF-9, C-01, C-02, C-08). La décision PO du 20/11 définit séparément l'ADMIN-PHARMACIEN TITULAIRE comme autorité suprême **dans sa pharmacie**. La matrice D72 définit le SUPERADMIN APEX comme compte permanent de gouvernance de la plateforme et des comptes administrateurs de pharmacies.

Ces fonctions appartiennent à deux niveaux distincts :
- **PO / propriétaire du projet PHARM'OS** : arbitrages du projet, autorisation P0, choix du scénario, validation d'architecture et décisions de passage de phase.
- **SUPERADMIN APEX** : rôle de plateforme, supervision et administration globale selon D72, sans transfert automatique de l'autorité PO.
- **ADMIN-PHARMACIEN TITULAIRE** : autorité métier locale dans sa pharmacie, selon la décision du 20/11.

Toute formulation abrégée « PO/SUPERADMIN » dans les annotations historiques du registre v1.3.11 doit donc être lue comme une ambiguïté rédactionnelle à lever, et non comme une équivalence de rôles. Aucune délégation de l'autorité PO au SUPERADMIN APEX n'est établie par les sources examinées.

### GOUV-P0-02 — A-PRO-20 ne vaut pas attribution effective des rôles

Le plan directeur rattache A-PRO-20 à la désignation des rôles nécessaires à P0 : approbateur, relecteur et responsable des preuves. La RÉF-9 précise que les rôles sont proposés et que leur attribution nominative relève du propriétaire. La présence d'un rôle dans le plan ou le registre ne constitue donc ni une nomination, ni une délégation, ni une autorisation d'exécuter un prototype.

À ce stade, aucune attribution nominative complète des rôles P0 n'est établie dans les documents comparés. Le point reste à traiter dans A-PRO-20 avant toute exécution.

### GOUV-P0-03 — Genspark : exécutant documentaire ≠ autorité technique

Les annotations du registre v1.3.11 décrivent Genspark comme exécutant documentaire. Cette qualification ne lui confère ni pouvoir d'approbation, ni rôle d'approbateur qualité, ni autorisation d'exécuter les prototypes. Le plan directeur réserve l'approbation préalable des protocoles et l'acceptation des preuves aux rôles désignés. Toute mission technique future reste soumise à un mandat et aux conditions C-01 à C-08.

### GOUV-P0-04 — La décision du 20/11 doit primer sur les formulations de gouvernance antérieures

La décision PO du 20/11 tranche notamment :
- le remplaçant temporaire reste un collaborateur et ne reçoit aucun pouvoir implicite ;
- l'exécution autorisée est immédiate, sans approbation transactionnelle systématique ;
- les droits de correction et d'annulation sont distincts et doivent être attribués explicitement ;
- les noms et le découpage techniques des permissions restent non tranchés ;
- la compatibilité des permissions `sale.void.request`, `sale.void.execute` et `sale.void.approve` reste à arbitrer avant tout mandat technique.

La matrice D1–D86 v1.3.5 n'intègre pas ces arbitrages comme de nouvelles décisions D : le document du 20/11 indique explicitement qu'aucun numéro D n'est créé. Les anciens textes et commentaires de code cités comme contradictoires restent historiques et non corrigés. Le tableau de pilotage doit conserver ces réserves ouvertes.

### GOUV-P0-05 — Les statuts datés du plan v1.3.2 sont historiques, pas une preuve d'état au 30/11

Le plan v1.3.2 est daté du 04/11/2026 et son RÉF-1 indique qu'à la date du document aucune condition C-01 à C-08 n'était remplie. Ce constat est historique. Le tableau de pilotage du 30/11 demeure la référence de suivi courant ; les contrôles documentaires réalisés depuis n'ont pas satisfait C-01, C-02 ni les conditions d'exécution des prototypes. Le GO P0 reste donc **NON AUTORISÉ**. Les préparatifs documentaires restent permis, mais aucune exécution de prototype n'est autorisée par le seul fait de ces préparatifs.

## 3. Actions de clarification recommandées — sans création d'autorisation

| Réf. | Action documentaire | Responsable / niveau | Statut |
|---|---|---|---|
| GOUV-P0-01 | Remplacer dans les prochaines versions toute notation ambiguë « PO/SUPERADMIN » par des rôles distincts et explicites | Rédacteur documentaire, sous contrôle PO | À faire |
| GOUV-P0-02 | Compléter A-PRO-20 par les noms, fonctions et limites des rôles P0 ; conserver l'approbation finale au propriétaire | PO | Non attribué |
| GOUV-P0-03 | Maintenir Genspark dans le périmètre d'exécution documentaire uniquement, sauf mandat distinct | PO / rédacteur | Clarification de lecture |
| GOUV-P0-04 | Conserver les permissions de correction/annulation comme point d'arbitrage séparé ; ne pas inventer de noms ni modifier le catalogue | PO | Ouvert |
| GOUV-P0-05 | Continuer à utiliser le tableau de pilotage daté comme suivi courant et signaler explicitement la date historique du plan v1.3.2 | Rédacteur documentaire | À maintenir |

## 4. Limites et décisions non prises

- Aucun scénario S1/S2/S3 n'est choisi.
- Aucune autorisation écrite C-01 n'est identifiée.
- Aucune attribution nominative A-PRO-20 n'est validée.
- Aucun protocole C-04 n'est approuvé pour exécution.
- Aucun prototype, test, build, migration, déploiement ou service système n'a été exécuté ou modifié dans ce contrôle.
- Aucun statut D, R, ARB, PT, QPF, HAR ou VEF n'est modifié.
- Aucun GO P0, GO STOCK, validation d'architecture ou Lot 0 n'est accordé.

**Conclusion :** le point de vigilance principal n'est pas une contradiction métier nouvelle, mais une séparation insuffisamment explicite entre autorité de propriétaire du projet, rôle SUPERADMIN APEX et autorité locale du titulaire. Cette clarification est nécessaire pour éviter qu'une annotation du registre ou une désignation d'exécutant soit interprétée comme une délégation de pouvoir.
