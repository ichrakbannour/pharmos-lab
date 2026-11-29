# Addendum de baseline — sources maîtresses de l'archive et copies du dépôt

**Date :** 30/11/2026  
**Périmètre :** comparaison d'identité/version entre les documents maîtres repérés dans l'archive source complète du 27/11/2026 et leurs correspondants dans `pharmos-lab/main`.  
**Nature :** inventaire de provenance et de risque de désynchronisation ; pas de fusion de contenu, pas de remplacement, pas de décision PO.

## 1. Conclusion exécutive

L'archive complète `PHARMOS_SOURCE_EXPORT_20261127(1).zip` contient 1 917 entrées, dont 716 fichiers sous `docs/` (456 directement à la racine de `docs/`, le reste dans les sous-dossiers). Le miroir GitHub `07_SOURCES_ORIGINALES/EXPORT_SOURCES_AUDIT_PHARMOS_20261127/` ne couvre qu'un sous-ensemble de 42 fichiers. Le manifeste source décrit désormais plusieurs compléments, mais **le miroir de 42 fichiers ne doit pas être présenté comme une copie exhaustive de l'archive**.

Le rapprochement des documents maîtres fait apparaître trois situations différentes :

1. **Copie du dépôt en retard sur une version d'archive :** conception v1.2.1 dans GitHub contre v1.2.16 dans l'archive ; registre d'actions v1.3.2 dans GitHub contre v1.3.11 dans l'archive.
2. **Version d'archive antérieure à une décision PO postérieure déjà intégrée au dépôt :** matrice v1.3.3 dans l'archive contre v1.3.5 dans GitHub ; EXT04 source v1.0 contre la copie enrichie par l'option B du 27/11.
3. **Documents de même famille mais de versions ou structures différentes :** EXT02, EXT03, EXT05 et EXT06. Les écarts de longueur sont démontrés, mais ils ne suffisent pas à établir une perte fonctionnelle : des addenda et arbitrages postérieurs sont présents dans le dépôt. Une réconciliation section par section est nécessaire avant tout import.

**Règle de sécurité documentaire :** ne remplacer aucun fichier actuel par une source d'archive au seul motif qu'elle est plus longue ou porte un numéro de version supérieur. Les décisions PO postérieures, notamment la matrice v1.3.5 et les addenda datés, prévalent dans leur périmètre.

## 2. Contrôle de l'archive

- Fichier : `PHARMOS_SOURCE_EXPORT_20261127(1).zip`
- Taille : 47 582 269 octets
- Entrées ZIP : 1 917
- Fichiers sous `docs/` : 716
- Fichiers directement sous `docs/` : 456
- SHA-256 de l'archive : `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`

Les empreintes SHA-256 des fichiers d'archive ci-dessous ont été calculées sur les octets extraits. Les SHA GitHub indiqués pour les copies du dépôt sont des **Git blob SHA-1**, et ne sont pas comparables directement aux SHA-256 des entrées ZIP.

## 3. Tableau de rapprochement

| Famille | Source la plus récente repérée dans l'archive | Empreinte SHA-256 source | Copie repérée dans GitHub/main | Constat documentaire |
|---|---|---|---|---|
| Conception principale | `docs/CONCEPTION_PHARMOS_v1.2.16.md` — 222 926 octets, 1 800 lignes | `0649386a0481bfbb5dc4d23660fe03a155f464214f5a629288b8b011d1cdb2d9` | `01_CONCEPTION/CONCEPTION_PHARMOS_v1.2.1.md` — blob `ebed00edabf2fcabd07da3cce3e4af83c52c78f9` | Écart de version confirmé ; v1.2.16 absente du dépôt. Voir l'addendum de baseline v1.2.16. |
| EXT02 RH | `docs/EXT02_RH_TEAM_MANAGEMENT_v1.0.6.md` — 94 301 octets, 947 lignes | `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0` | `02_EXTENSIONS/EXT02_RH_TEAM_MANAGEMENT.md` — 872 lignes, blob `58084f812f55bac8fb25302f051db2cb531730f0` | Versions et volumes différents. Le document courant inclut des clarifications ultérieures ; ne pas remplacer sans diff de contenu. |
| EXT03 prescriptions | `docs/archives/AUDIT_EXT03_v1.1/EXT03_ORDONNANCES_PRESCRIPTEURS_v1.1.md` — 107 433 octets, 1 232 lignes | `f1bddd6f9c2fd2274ac3fc5e6bda6c89d6945b4c1a72cda0c5c95e724001cd43` | `02_EXTENSIONS/EXT03_ORDONNANCES_PRESCRIPTEURS.md` — 747 lignes, blob `928b789a5094e6ba85ae7d5c2f48a1d21870d2e6`, plus addendum du 29/11 | Écart de structure/volume important ; l'addendum de réconciliation ne prouve pas à lui seul l'incorporation intégrale de la source v1.1. Diff section par section requis. |
| EXT04 CNAM | `docs/EXT04_CNAM_CONVENTIONS_ASSURANCES.md` — 78 637 octets, 847 lignes | `eb1993be0b5ccc1c7dd21bdf8ac11f83cdbde2b62972e0484ca7f067451846fe` | `02_EXTENSIONS/EXT04_CNAM_CONVENTIONS_ASSURANCES.md` — 855 lignes, blob `07fa87bd0a35d53411b4aff3300740bbe7fc8a53` | Copie actuelle enrichie après l'archive : option B du 27/11, tiers payant CNAM/mutuelles hors V1. La source d'archive ne doit pas remplacer la copie actuelle. |
| EXT05 annulations | `docs/EXT05_ANNULATIONS_RETOURS_DELEGATIONS_v1.0.7.md` — 94 849 octets, 917 lignes | `8463d88484ca3dd9787236bd27aacfe6aea06fbb05c55ffabc66fb2cce577e96` | `02_EXTENSIONS/EXT05_ANNULATIONS_RETOURS_DELEGATIONS.md` — 864 lignes, blob `6ae0446582516cac499268e2e391ceddcfed2de2`, plus addenda | Source v1.0.7 et copie v1.0 ne sont pas identiques par version/volume. La copie actuelle contient D74/D75 et des clarifications postérieures ; réconciliation requise, aucun remplacement. |
| EXT06 gouvernance/finance | `docs/EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.6.md` — 215 399 octets, 1 711 lignes | `7322bae07aafacd006980d35ae1370f9c71e8659061330aeea36dcaf0be34b88` | `02_EXTENSIONS/EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md` — 1 490 lignes, blob `55a9df1df1ad997d1e86534129611d215c7325f9`, et copie v1.0 enrichie | Écart de version/volume. La copie v1.1.6 source porte des annotations historiques de novembre ; la copie actuelle intègre aussi des clarifications PO ultérieures. Réconciliation requise, aucun remplacement. |
| Matrice D1–D86 | `docs/MATRICE_DECISIONS_D1_D86_v1.3.3.md` — 100 023 octets, 648 lignes | `c3df9bbcf5e3ff3e87eba6362eed5fc55721bb6d13f883699796885bb5c4617e` | `04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.5.md` — 685 lignes, blob `bd37f7aad422e27cdd20aa82a7d1733f3456994f` | La copie actuelle v1.3.5 est plus récente et contient l'arbitrage option B du 27/11 ; conserver v1.3.5 comme référence courante. |
| Registre d'actions | `docs/REGISTRE_ACTIONS_PHARMOS_v1.3.11.md` — 99 152 octets, 627 lignes | `3496fe348c205c6ccc652002e7236f6e71c9d9ad2049e65a41c8dfbc8ca10fbc` | `03_RAPPORTS_AUDIT/REGISTRE_ACTIONS_PHARMOS_v1.3.2.md` — 496 lignes, blob `8a25ebe391962147f5f79dd63a4241762a0bbb3f` | Écart de version confirmé. L'en-tête v1.3.11 décrit des annotations jusqu'au 11/11 et affirme qu'aucune action ni aucun statut n'est modifié ; le fichier source reste néanmoins à préserver/rapprocher. |
| Registre R1–R55 | `docs/REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md` — 72 086 octets, 479 lignes | `5bd149551ce4d4ba7cfa1bb485d74f0cf8e0257b414b81025d557b29d7e65313` | `01_CONCEPTION/REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md` — 481 lignes, blob `592e47bb364b7eb62cd6a282d7828f3a5aaf0442` | Même version annoncée ; copie normalisée avec provenance ajoutée. Les statuts historiques ne sont pas des statuts courants. |

## 4. Points d'attention et interprétation

### 4.1 Conception et registre d'actions

La conception v1.2.16 est le maître le plus récent retrouvé dans l'archive, mais sa copie est absente de GitHub. Le registre d'actions v1.3.11 est également absent ; il contient les annotations successives du 10–11/11 et se déclare sans changement d'action ou de statut. Ces deux fichiers sont des candidats à import exact comme **nouveaux fichiers versionnés**, pas des fichiers à substituer à la v1.2.1 ou v1.3.2.

### 4.2 Matrice PO

La matrice v1.3.3 d'archive ne doit pas être importée comme référence courante : la v1.3.5 du dépôt intègre l'arbitrage PO INC-06 / option B du 27/11 et est donc postérieure. La v1.3.3 reste une pièce d'historique utile pour retracer les arbitrages du 12/11.

### 4.3 Extensions

- **EXT02 :** l'archive v1.0.6 et le document GitHub v1.0 doivent être comparés sur les règles RH, les sessions de caisse, les permissions et les annotations QPF. Les clarifications connues sur la journée comptable et les sessions doivent rester intactes.
- **EXT03 :** la source d'audit v1.1 est beaucoup plus longue que le fichier courant. L'addendum de réconciliation EXT03 du 29/11 traite des arbitrages et des règles prioritaires, mais une table de correspondance des sections et exigences reste nécessaire pour démontrer que rien d'utile n'a été perdu.
- **EXT04 :** la copie actuelle a été enrichie par l'arbitrage option B du 27/11. Elle prévaut sur la source d'archive pour le périmètre V1.
- **EXT05 :** la source v1.0.7 est une base plus détaillée ; la copie actuelle a propagé D74/D75. Les règles postérieures doivent être conservées, et les éléments source non repris doivent être identifiés par diff.
- **EXT06 :** la source v1.1.6 comprend les annotations de décisions du 10/11 ; les copies du dépôt ont un statut documentaire différent et des clarifications ultérieures. Ne pas fusionner automatiquement les tables, permissions, workflows ou règles M20.

### 4.4 Limite des preuves

Les volumes, versions, chemins et empreintes des fichiers source ont été vérifiés. Pour EXT02, EXT03, EXT05 et EXT06, cet inventaire **n'est pas un diff sémantique exhaustif**. Une différence de nombre de lignes ne prouve pas qu'une règle manque ; inversement, la présence d'un addendum ne prouve pas que toutes les exigences de la source ont été reprises. Les points doivent rester « réconciliation requise » jusqu'à une table de correspondance complète.

## 5. Ordre de traitement recommandé

1. Préserver et importer exactement, en nouveaux fichiers versionnés, la conception v1.2.16 et le registre d'actions v1.3.11, lorsque le transfert des octets sources est possible. Ne pas écraser les versions présentes.
2. Construire la table de correspondance EXT02 / EXT03 / EXT05 / EXT06, en distinguant règles source, règles reprises, règles remplacées par une décision PO ultérieure, règles obsolètes et exigences non reprises.
3. Confirmer l'alignement du registre d'actions avec la matrice PO v1.3.5 et les décisions postérieures du 27–30/11 ; v1.3.11 ne doit pas être réputé courant sans ce rapprochement.
4. Conserver EXT04 et la matrice v1.3.5 du dépôt comme références actuelles ; ne pas les rétrograder vers les versions d'archive.
5. Mettre à jour le manifeste, le tableau de pilotage et le rapport final uniquement après preuve de chaque correspondance.

## 6. Statut

| Élément | Statut |
|---|---|
| Archive complète | SHA-256 vérifié |
| Inventaire de versions principales | ÉTABLI |
| Conception v1.2.16 dans GitHub | ABSENTE |
| Registre d'actions v1.3.11 dans GitHub | ABSENT |
| Matrice v1.3.5 | COURANTE dans le dépôt ; postérieure à la source v1.3.3 |
| EXT02 / EXT03 / EXT05 / EXT06 | RÉCONCILIATION SECTION PAR SECTION REQUISE |
| EXT04 | Copie actuelle enrichie après l'archive ; à conserver |
| Registre R1–R55 v1.2.13 | Même version annoncée ; copie normalisée |
| Statut technique, tests, GO, migration | Aucun changement |

**Conclusion :** la source archive et le dépôt ne sont pas deux copies équivalentes. Le dépôt contient des arbitrages PO postérieurs qui doivent prévaloir, mais plusieurs sources détaillées et versions historiques ne sont pas intégralement représentées. L'audit doit maintenant démontrer la filiation documentaire sans écraser les clarifications récentes. Aucun point R n'est fermé ; aucune décision métier, autorisation technique ou validation externe n'est créée.
