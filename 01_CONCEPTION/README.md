**État de version de la branche candidate — 30/11/2026**  
La matrice PO D1–D86 **v1.3.6** est disponible dans cette branche candidate à `../04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.6.md`. La branche `main` conserve la v1.3.5 jusqu'à une décision de promotion du PO. Les références v1.3.5 ci-dessous décrivent donc l'état de référence antérieur ou les addenda historiques ; elles ne doivent pas être confondues avec la candidate v1.3.6. La conception v1.2.16 reste une source d'archive non publiée individuellement et non validée dans son ensemble.

- [Audit documentaire global v0.73](../03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.73.md) — 29/11/2026 ; intégration dans EXT05 des décisions PO sur les avances et corrections financières, sans changement des statuts D.

# Référentiel de conception PHARM'OS

## Versions conservées

- [Dossier v1.1](CONCEPTION_PHARMOS_v1%20%281%29.md) — dossier de conception initial présent dans le dépôt avant récupération des versions consolidées.
- [Dossier consolidé v1.2](CONCEPTION_PHARMOS_v1.2.md) — 03/11/2026 ; consolidation soumise à validation humaine, non validée dans son ensemble.
- [Dossier consolidé v1.2.1](CONCEPTION_PHARMOS_v1.2.1.md) — 04/11/2026 ; correction documentaire de v1.2, notamment arbitrage D3 (base physiquement distincte par pharmacie) ; non validé dans son ensemble.
- [Addendum de réconciliation v1.2.1 / matrice PO v1.3.3](ADDENDUM_CONCEPTION_v1.2.1_MATRICE_PO_v1.3.3_20261127.md) — 27/11/2026 ; D40 actualisée (2 jours comptables, sans avance), compteurs courants et statut D37/D44 clarifiés sans réécriture de l'historique.
- **[Addendum de réconciliation PO v1.3.5](ADDENDUM_CONCEPTION_v1.2.1_MATRICE_PO_v1.3.5_20261127.md)** — 27/11/2026 ; matrice PO courante, correction de compteur sans changement de statut, cohérence des références INC-06 et EXT06.
- **[Addendum INC-06 / option B](ADDENDUM_CONCEPTION_v1.2.1_INC-06_OPTION_B_20261127.md)** — 27/11/2026 ; D6/D37/D44 arbitrées ; modèle complet, périmètre v1 limité au remboursement par l'assuré et aux conventions privées ; CNAM/mutuelles exclues de la v1 ; R23–R33 restent à instruire.
- **[Addendum sécurité et réconciliation option B](ADDENDUM_CONCEPTION_V1_2_1_RECONCILIATION_SECURITE_ET_OPTION_B_20261128.md)** — 28/11/2026 ; corrige la lecture obsolète INC-06 du §9.3 et formalise les contrats de sécurité, les preuves attendues et les limites On-Premises sans réécriture du dossier v1.2.1.

## Référence courante et règle de priorité (30/11/2026)

Le dossier consolidé [v1.2.1](CONCEPTION_PHARMOS_v1.2.1.md) est la base de conception courante publiée, mais demeure **non validé dans son ensemble**. Sa lecture doit intégrer les addenda de réconciliation, notamment l'addendum sécurité / option B du 28/11. Pour le statut des décisions, la matrice PO D1–D86 v1.3.5 et les décisions PO datées prévalent. Les versions v1.1 et v1.2 sont conservées comme sources historiques ; leurs renvois de sections ne constituent pas une base concurrente.

## Pièces associées à la conception v1.2.1 — état de disponibilité

- [Matrice D1–D86 v1.2.1 — copie source archivée](../07_SOURCES_ORIGINALES/EXPORT_SOURCES_AUDIT_PHARMOS_20261127/1_MATRICE_D1_D86/MATRICE_DECISIONS_D1_D86_v1.2.1.md) — retrouvée dans l'export original ; historique, non substitutive à la matrice PO courante v1.3.5.
- Les autres pièces citées dans l'en-tête de la conception v1.2.1 — journal des modifications, rapport de validation croisée, rapport d'audit de cohérence, matrice de déploiement SaaS/On-Premises et registre des points ouverts — n'ont pas été retrouvées dans l'arborescence actuelle de ce dépôt. Leur absence ici ne prouve pas qu'elles n'existent pas dans une autre source.

## Pièces complémentaires v1.2.1 retrouvées dans l'archive

Les cinq livrables complémentaires cités dans l'en-tête du dossier v1.2.1 ont été retrouvés dans l'archive source du 27/11/2026 et leurs empreintes SHA-256 ont été vérifiées. Une version ultérieure du registre, v1.2.13 (11/11/2026), a également été retrouvée dans cette archive ; son statut ARB-03 est historique et obsolète après l'arbitrage PO D6/D37/D44 du 27/11 (voir audit v0.50 et manifeste). Ils ne sont pas encore copiés individuellement dans ce dossier GitHub. Voir le [manifeste de récupération](MANIFESTE_RECUPERATION_LIVRABLES_V1_2_1_20261128.md). Leur publication devra conserver exactement les octets d'origine ; leur présence ne vaudra pas validation de la conception.

## Registre réglementaire historique R1–R55 — provenance vérifiée

L'archive complète `PHARMOS_SOURCE_EXPORT_20261127(1).zip` contient `REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md` (72 086 octets ; SHA-256 `5bd149551ce4d4ba7cfa1bb485d74f0cf8e0257b414b81025d557b29d7e65313`). Cette version du 11/11/2026 est historique : elle compte 55 points R tous ouverts, 8 PD, 14 ARB et 13 PT ; ARB-03 y apparaît encore ouvert et est supersédé depuis par INC-06 / D6-D37-D44 option B. Une copie de consultation normalisée est publiée dans `REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md` (479 lignes de contenu source, 481 lignes au total avec l'en-tête de provenance), sans garantie d'identité octet pour octet avec la source d'archive (480 lignes ; SHA-256 `5bd149551ce4d4ba7cfa1bb485d74f0cf8e0257b414b81025d557b29d7e65313`). L'archive complète reste la preuve d'intégrité. La réconciliation avec les décisions PO postérieures et les limites de provenance sont documentées dans l'[addendum de provenance EXT02–EXT06 et R1–R55](../02_EXTENSIONS/ADDENDUM_PROVENANCE_RECONCILIATION_SOURCES_EXT02_EXT04_EXT05_EXT06_20261129.md) et l'[audit global v0.67](../03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.67.md). Aucun point R n'est fermé par cette récupération.

## Rapprochement des points ouverts

- [Audit documentaire global v0.68](../03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.68.md) — 29/11/2026 ; comparaison détaillée des sources EXT02/EXT05 avec les copies publiées et rétablissement documentaire des annotations PO omises.

- [Audit documentaire global v0.62](../03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.62.md) — cohérence interne de la conception v1.2.1 et de ses addenda ; P10/P19 TVA, statuts D27–D40, compteurs historiques et pièces compagnons.

- [Audit documentaire global v0.56](../03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.56.md) — rapprochement des versions de conception et EXT02–EXT06 avec les décisions PO postérieures, notamment la clarification TVA du 27/11.
- [Audit documentaire global v0.50](../03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.50.md) — 29/11/2026 ; met en correspondance le registre historique v1.2.1 avec les décisions PO v1.3.5, les addenda et les statuts courants des points R/PD/ARB/PT. Il signale l'écart ARB-03 / INC-06 sans modifier la matrice PO.

## Règle de lecture

La v1.2.1 est la version actuellement copiée dans GitHub. Une version ultérieure du dossier maître, v1.2.16 du 23/11/2026, a été retrouvée dans l'archive source du 27/11 ; elle n'est pas encore copiée individuellement dans ce dépôt et reste explicitement **soumise à validation humaine — non validée dans son ensemble**. La v1.2.16 hérite de compléments documentaires des versions v1.2.2 à v1.2.15 ; elle ne doit donc pas être confondue avec la seule correction de titre/pied de page propre à v1.2.16. Voir [audit v0.51](../03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.51.md). La v1.2.1 demeure une source historique conservée, **pas déclarée automatiquement comme dossier actif**.

La clarification PO TVA du 27/11 prévaut sur les anciennes formulations « aucun taux par défaut » de la conception v1.2.16 et d'EXT06 : champ présent dès l'origine, 7 % prérempli par produit, modification réservée au titulaire, 0 % admis, historisation et taux figé sur chaque vente. Voir [la décision PO TVA](../04_DECISIONS_PO/CLARIFICATION_PO_TVA_20261127.md) et l'[audit v0.56](../03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.56.md), qui signale l'écart entre la règle « chaque produit » et l'implémentation P43.2 limitée à deux types. R44 reste réglementairement ouvert.

Avant de la promouvoir comme conception active, il faut :
1. réconcilier ses règles avec la matrice D1–D86 v1.3.5 et les addenda PO datés ;
2. intégrer les décisions PO et addenda P81–P91, notamment les règles stock ;
3. réintégrer les versions sources EXT03 v1.1 et EXT06 v1.1, puis réconcilier EXT02–EXT06 ;
4. faire trancher les contradictions et points ouverts restants par le PO.

Aucune version de ce dossier n'autorise à elle seule un développement, une migration ou un déploiement.


## Réconciliation détaillée de la source v1.2.16 (30/11/2026)

- [Rapport de réconciliation v1.2.16 — archive vs dépôt](../03_RAPPORTS_AUDIT/RECONCILIATION_CONCEPTION_V1_2_16_ARCHIVE_DEPOT_20261130.md) — confirme que la v1.2.16 est la dernière source retrouvée (23/11), mais que ses blocs hérités v1.2.5–v1.2.15 doivent être réconciliés avec la matrice PO v1.3.5 et les décisions du 20–30/11 avant toute promotion. La v1.2.1 publiée est conservée ; aucune substitution automatique.
