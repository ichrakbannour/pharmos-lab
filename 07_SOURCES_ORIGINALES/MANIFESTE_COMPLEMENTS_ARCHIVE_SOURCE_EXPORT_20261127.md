# Manifeste de provenance — compléments documentaires de l'archive source PHARM'OS

**Archive de référence :** `PHARMOS_SOURCE_EXPORT_20261127(1).zip`  
**Taille :** 47 582 269 octets  
**Entrées ZIP :** 1 917  
**SHA-256 vérifié :** `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`  
**Contrôle :** archive relue dans l'environnement de travail ; empreinte calculée sur les octets matérialisés et concordante avec le relevé historique.

Ce manifeste complète le miroir de 42 fichiers déjà publié dans `07_SOURCES_ORIGINALES/EXPORT_SOURCES_AUDIT_PHARMOS_20261127/`. Il ne modifie pas ce miroir de 42 fichiers et ne prétend pas que l'intégralité des 1 917 entrées est copiée dans GitHub. Les chemins ci-dessous sont les chemins internes exacts de l'archive ZIP.

## 1. Sources directement utiles à la réconciliation PT-16 / PO-01 / HAR-36

| Fichier dans l'archive | Taille (octets) | Lignes | SHA-256 | Usage documentaire |
|---|---:|---:|---|---|
| `docs/CONSOLIDATION_GLOBALE_PHARMOS_2026-11-10_L3_ARBITRAGES_PO.md` | 49 488 | 379 | `0602e953dce01c402a0da9896d642085466a39e7d191ebc92476ac3c70ab4b48` | Fiche PO-01 et sources de gouvernance |
| `docs/COMPLEMENT_POSTAUDIT_PHARMOS_2026-11-10_C1_PROPOSITION_ARBITRAGE_PO-01.md` | 15 633 | 157 | `f6518e66c8f38abcdccdbfe51e2876947ffdbbebd23b17806787e75ee0618f7c` | Proposition d'arbitrage PO-01 ; cases non cochées |
| `docs/COMPLEMENT_POSTAUDIT_PHARMOS_2026-11-10_C7_QUESTIONS_AU_PO.md` | 11 441 | 127 | `47b4e1ea599ab7fc7c541be52c9694c1476a2d929f7fb4cc45dac6c3fc8b39ac` | C7 v1 : PO-01 reste ouvert, aucune réponse présumée |
| `docs/ENREGISTREMENT_ARBITRAGES_Q1_Q5_VENTE_HORS_STOCK_2026-11-10.md` | 40 159 | 294 | `800433f9d26d8ac16b96420488c58bcb0b4069d5a2d8b1d802254209fbfecb90` | Enregistrement DSP-15.1 à DSP-15.5 et définition de HAR-36 |
| `docs/CONCEPTION_PHARMOS_v1.2.8.md` | 163 433 | 1 548 | `ef800c9721148e61316b4edec9cd4f42f22d95a393b5ea62b150085d061a6374` | Conception harmonisée après DSP-15 ; contexte de D76 et affectation du stock reçu |

## 2. Portée et limites

- Les empreintes SHA-256 ci-dessus ont été calculées sur les entrées ZIP extraites, et non déduites des noms.
- Les documents originaux demeurent dans l'archive source de référence ; ce manifeste ne les remplace pas et n'en réécrit pas le contenu.
- Les autres pièces citées dans C1 (notamment `ENREGISTREMENT_Q-14_ET_PRESENTATION_Q-15.md`, `10_MATRICE_RESPONSABILITES_A-PRO-20_PROJET.md` et `RECTIFICATION_Q-14_MODELE_SUPERADMIN.md`) n'ont pas été retrouvées dans l'archive vérifiée. Leur absence dans cette archive n'établit pas qu'elles n'existent nulle part.
- Les documents cités par C1 sont des propositions, constats ou sources historiques ; ils ne valent pas décision du PO tant qu'une validation écrite n'est pas retrouvée.

**Nature :** manifeste d'intégrité et de provenance ; aucune décision métier, fermeture de point, autorisation technique ou validation externe.

## 3. Chaîne du dossier maître de conception

| Fichier dans l'archive | Taille (octets) | Lignes | SHA-256 | Relation au dépôt |
|---|---:|---:|---|---|
| `docs/CONCEPTION_PHARMOS_v1.2.1.md` | 129 283 | 1 393 | `05b3361bd29922b048554b4b09442b66950ed7986fc8a992b07b3e13ce359a9e` | Présent dans GitHub sous `01_CONCEPTION/CONCEPTION_PHARMOS_v1.2.1.md` ; blob Git identique après retrait du seul saut de ligne final |
| `docs/CONCEPTION_PHARMOS_v1.2.15.md` | 222 234 | 1 799 | `a53e4f8de8651ef4a94544ba6e45b6a87b140abdd2c24e76d5a08ee9ca7bb084` | Absent de GitHub ; dernier changement substantiel identifié (A2) |
| `docs/CONCEPTION_PHARMOS_v1.2.16.md` | 222 926 | 1 800 | `0649386a0481bfbb5dc4d23660fe03a155f464214f5a629288b8b011d1cdb2d9` | Absent de GitHub ; dernière version de conception retrouvée dans l'archive, correction d'identification seulement |

Le diff v1.2.15 → v1.2.16 ne porte que sur le titre, la ligne de version, la note d'identification et le pied de page. La v1.2.16 est donc le maître de conception le plus récent retrouvé dans l'archive ; la copie du dépôt reste la v1.2.1. Voir [l'addendum de baseline v1.2.16](../03_RAPPORTS_AUDIT/ADDENDUM_BASELINE_CONCEPTION_V1_2_16_ARCHIVE_20261130.md).

## 4. Autres sources maîtresses versionnées repérées

Le rapprochement de baseline du 30/11/2026 a également vérifié les fichiers suivants dans l'archive complète. Leurs empreintes et volumes sont consignés ici pour éviter de les confondre avec les copies courantes du dépôt.

| Fichier dans l'archive | Taille (octets) | Lignes | SHA-256 |
|---|---:|---:|---|
| `docs/EXT02_RH_TEAM_MANAGEMENT_v1.0.6.md` | 94 301 | 947 | `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0` |
| `docs/archives/AUDIT_EXT03_v1.1/EXT03_ORDONNANCES_PRESCRIPTEURS_v1.1.md` | 107 433 | 1 232 | `f1bddd6f9c2fd2274ac3fc5e6bda6c89d6945b4c1a72cda0c5c95e724001cd43` |
| `docs/EXT04_CNAM_CONVENTIONS_ASSURANCES.md` | 78 637 | 847 | `eb1993be0b5ccc1c7dd21bdf8ac11f83cdbde2b62972e0484ca7f067451846fe` |
| `docs/EXT05_ANNULATIONS_RETOURS_DELEGATIONS_v1.0.7.md` | 94 849 | 917 | `8463d88484ca3dd9787236bd27aacfe6aea06fbb05c55ffabc66fb2cce577e96` |
| `docs/EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.6.md` | 215 399 | 1 711 | `7322bae07aafacd006980d35ae1370f9c71e8659061330aeea36dcaf0be34b88` |
| `docs/MATRICE_DECISIONS_D1_D86_v1.3.3.md` | 100 023 | 648 | `c3df9bbcf5e3ff3e87eba6362eed5fc55721bb6d13f883699796885bb5c4617e` |
| `docs/REGISTRE_ACTIONS_PHARMOS_v1.3.11.md` | 99 152 | 627 | `3496fe348c205c6ccc652002e7236f6e71c9d9ad2049e65a41c8dfbc8ca10fbc` |
| `docs/REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md` | 72 086 | 479 | `5bd149551ce4d4ba7cfa1bb485d74f0cf8e0257b414b81025d557b29d7e65313` |
| `docs/RAPPORT_AUDIT_FINAL_COHERENCE_PHARMOS_v1.3.2.md` | 135 939 | 1 269 | `c6a4adcf00c26dd3b344893b1ebc2624f086872d9413e4a8799651573d37a2fd` |

**Attention :** ces empreintes attestent l'identité des fichiers source dans l'archive, pas l'identité avec les fichiers GitHub portant un nom voisin. Le [rapport de rapprochement archive/dépôt](../03_RAPPORTS_AUDIT/ADDENDUM_BASELINE_SOURCES_MAITRES_ARCHIVE_VS_DEPOT_20261130.md) décrit les versions courantes du dépôt, les écarts et les cas où un arbitrage postérieur prévaut.
