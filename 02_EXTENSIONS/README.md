Extensions fonctionnelles PHARM'OS.

Ce dossier centralise les documents suivants :
- EXT02 : RH et gestion de l'équipe — référence PO actualisée v1.3.5 ; moteur de droits effectifs intégrant rôles, octrois individuels et délégations avec contrôles cumulatifs.
- EXT03 : Ordonnances et prescripteurs — matrice PO v1.3.5 ; D40 arbitrée intégrée ; D37 arbitrée (option B) ; remboursement par l'assuré et conventions privées en v1 ; tiers payant CNAM/mutuelles exclu de la v1 ; activation CNAM ultérieure sous conditions PO.
- EXT04 : CNAM, conventions et assurances — D44 arbitrée (option B) ; modèle complet, v1 limitée au remboursement par l'assuré et aux conventions privées ; aucune convention active par défaut ; tiers payant CNAM/mutuelles exclu de la v1 ; D45–D58 restent proposées.
- EXT05 : Annulations, retours et délégations — matrice de droits alignée sur D74 PO v1.3.5 (octroi explicite individuel de `stock.return.decide`, sans valeur par défaut de rôle).
- EXT06 : Catalogue, gouvernance et finance — version canonique v1.0 consolidée avec la matrice PO v1.3.5 ; D74/D75 recroisées avec EXT05 et cohérentes ; R42–R51 sourcées partiellement (audits v0.29/v0.30/v0.31) ; R44 : clarification PO du 27/11/2026 formalisée — champ TVA présent dès l'origine, valeur initiale 7 %, modifiable par produit par l'ADMIN-PHARMACIEN titulaire y compris à 0 %, historique et taux figé sur chaque vente ; 7 % est un défaut opérationnel, non une qualification fiscale universelle ; validation réglementaire R44 toujours ouverte ; D72 à D80 et D83–D84 propagées ; D78 : registre minimal sans données cliniques, sans habilitation obligatoire par service ni verrou réglementaire automatique ; D81–D86 contrôlées ; preuves applicatives encore à produire.

- EXT06 v1.0 : version canonique actuelle ; §11.1 contient la réconciliation D72–D86 et les sections fonctionnelles propagent désormais les arbitrages contrôlés. §4.5 formalise aussi la clarification PO TVA du 27/11/2026, consignée séparément dans [Clarification PO TVA](../04_DECISIONS_PO/CLARIFICATION_PO_TVA_20261127.md), sans création de D87.
- EXT06 v1.1 : [copie historique récupérée](EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md), accompagnée de son [rapport de revue](../03_RAPPORTS_AUDIT/EXT06_v1.1_RAPPORT_DE_REVUE.md). Cette version est soumise à revue documentaire et ne remplace pas automatiquement la v1.0.


## Versions plus récentes retrouvées dans l'archive source

L'audit v0.51 a retrouvé dans l'archive du 27/11/2026 des versions ultérieures à plusieurs fichiers actuellement conservés dans ce dossier : EXT02 v1.0.6, EXT03 v1.1, EXT05 v1.0.7 et EXT06 v1.1.6. Elles ne sont pas encore publiées individuellement dans ce dossier. Leur présence ne vaut pas validation ; une comparaison avec les arbitrages PO D1–D86 v1.3.5 et les addenda postérieurs est nécessaire avant toute promotion. EXT04 de l'archive reste une proposition v1.0 et ne remplace pas la copie GitHub enrichie après arbitrage option B. Voir [audit documentaire global v0.51](../03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.51.md).
