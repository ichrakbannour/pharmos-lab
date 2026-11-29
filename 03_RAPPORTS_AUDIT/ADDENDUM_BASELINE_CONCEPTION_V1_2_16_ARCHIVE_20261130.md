# Addendum de baseline — dossier de conception v1.2.16 présent dans l'archive, absent du dépôt

**Date :** 30/11/2026  
**Périmètre :** comparaison de la conception actuellement présente dans GitHub avec les versions conservées dans l'archive source complète PHARM'OS.  
**Nature :** contrôle de provenance et de version ; aucune version n'est remplacée, aucun contenu n'est modifié.

## 1. Résultat exécutif

Un écart de baseline important est confirmé :

- Le dépôt GitHub contient `01_CONCEPTION/CONCEPTION_PHARMOS_v1.2.1.md`.
- L'archive source complète du 27/11 contient une chaîne de versions allant de v1.2.1 à v1.2.16 (14 fichiers versionnés présents).
- La version la plus récente de cette archive est **`CONCEPTION_PHARMOS_v1.2.16.md`**, datée du 23/11/2026. Elle remplace v1.2.15 et corrige uniquement l'identification du document (titre, ligne de version, note et pied de page).
- La version v1.2.15 contient le dernier changement substantiel identifié dans cette chaîne : le correctif terminologique A2 du PO du 11/11/2026.
- **La v1.2.16 n'est pas présente dans le dépôt GitHub.** Le dépôt conserve donc un maître v1.2.1 ancien alors que son registre R1–R55 est en v1.2.13, sa matrice PO en v1.3.5 et ses addenda intègrent des décisions ultérieures.

Il s'agit d'une incohérence documentaire de version, pas d'une contradiction métier démontrée. Pour les audits ultérieurs, la v1.2.16 de l'archive doit être consultée comme la dernière conception maîtresse retrouvée, avec son empreinte ci-dessous, sans écraser la v1.2.1 du dépôt.

## 2. Contrôle d'intégrité et comparaison

Archive vérifiée : `PHARMOS_SOURCE_EXPORT_20261127(1).zip`, 47 582 269 octets, 1 917 entrées, SHA-256 :

`9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`

| Version | Date / nature | Taille (octets) | Lignes | SHA-256 |
|---|---|---:|---:|---|
| v1.2.1 | 04/11/2026 — première consolidation après D3 | 129 283 | 1 393 | `05b3361bd29922b048554b4b09442b66950ed7986fc8a992b07b3e13ce359a9e` |
| v1.2.15 | 11/11/2026 — correctif terminologique A2 | 222 234 | 1 799 | `a53e4f8de8651ef4a94544ba6e45b6a87b140abdd2c24e76d5a08ee9ca7bb084` |
| v1.2.16 | 23/11/2026 — correction d'identification documentaire uniquement | 222 926 | 1 800 | `0649386a0481bfbb5dc4d23660fe03a155f464214f5a629288b8b011d1cdb2d9` |

La copie GitHub de `CONCEPTION_PHARMOS_v1.2.1.md` a le blob Git `ebed00edabf2fcabd07da3cce3e4af83c52c78f9`. Ce blob correspond exactement au contenu de l'entrée v1.2.1 de l'archive après retrait du seul saut de ligne final ; le fichier source de l'archive conserve ce saut de ligne. La copie du dépôt est donc le même contenu, à cette différence de terminaison près.

Le diff v1.2.15 → v1.2.16 ne montre que :
- le titre interne ;
- la ligne de version ;
- une note expliquant la correction d'identification ;
- le pied de page.

La note v1.2.16 affirme qu'aucune règle métier, décision fonctionnelle ou technique, exigence réglementaire ou statut n'est modifié. Le contenu substantiel de référence est donc celui de v1.2.15, repris sans changement de fond dans v1.2.16.

## 3. Conséquence sur la baseline du dépôt

La v1.2.16 de l'archive comporte 1 800 lignes contre 1 393 pour la v1.2.1. Les éléments suivants sont absents de la v1.2.1 mais présents dans la v1.2.16 :
- `DSP-15.5` (vente hors stock et affectation du stock reçu) ;
- `DSP-16.24` et les arbitrages `DSP-16` ;
- `QPF-24` ;
- `HAR-36` ;
- `VEF-13`.

Cela confirme que la v1.2.1 ne suffit plus comme document maître unique pour relire les arbitrages de novembre. Le dépôt possède déjà des pièces ultérieures (matrice D1–D86 v1.3.5, registre R1–R55 v1.2.13, addenda et décisions), mais ne possède pas le maître de conception v1.2.16 qui les rassemble.

**Réserve importante :** même la v1.2.16 ne constitue pas à elle seule une baseline intégrée de tous les documents courants. Son tableau des livrables en première page continue de citer la matrice D1–D86 v1.2.1 et le registre R1–R55 v1.2.1. Les versions courantes retrouvées dans le dépôt sont la matrice v1.3.5 et le registre v1.2.13 ; les clarifications PO et addenda postérieurs prévalent selon leurs propres périmètres. La v1.2.16 est donc la dernière conception maîtresse retrouvée dans l'archive, mais elle doit être lue avec la matrice, le registre et le tableau de pilotage courants, pas comme un document autosuffisant.

## 4. Recommandation documentaire

1. **Conserver** `CONCEPTION_PHARMOS_v1.2.1.md` sans modification comme version historique déjà publiée.
2. **Importer** la v1.2.16 comme nouveau fichier versionné dans `01_CONCEPTION` lorsque le transfert exact du fichier source est possible, sans écrasement ni réécriture.
3. D'ici là, utiliser la v1.2.16 de l'archive comme référence de lecture pour les décisions postérieures au 04/11, en contrôlant son SHA-256 à partir de l'archive.
4. Ne pas créer une v1.2.17 ni modifier la matrice, le registre ou les décisions à partir de ce seul constat.

Le présent addendum et le [manifeste des compléments de l'archive](../07_SOURCES_ORIGINALES/MANIFESTE_COMPLEMENTS_ARCHIVE_SOURCE_EXPORT_20261127.md) permettent de retrouver et vérifier la source. **La copie complète v1.2.16 n'est pas encore présente dans GitHub** : cette limite est explicite et ne doit pas être masquée par un lien vers la v1.2.1.

## 5. Statut

| Élément | Statut |
|---|---|
| Archive complète | Empreinte vérifiée |
| v1.2.1 GitHub | Concorde avec la source d'archive, sauf saut de ligne final |
| v1.2.15 | Source la plus récente avec changement substantiel identifié |
| v1.2.16 | Dernière version de conception retrouvée dans l'archive ; correction d'identification seulement |
| v1.2.16 dans GitHub | ABSENTE |
| Baseline de conception du dépôt | MIXTE / À RÉALIGNER DOCUMENTAIREMENT |
| Arbitrage PO ou décision métier | Aucun nouveau |
| Code, migration, test, déploiement | Aucun |

**Conclusion :** la source maîtresse la plus récente retrouvée est v1.2.16 dans l'archive, pas la v1.2.1 actuellement présente dans GitHub. Le dépôt doit conserver cette distinction jusqu'à l'import exact de la v1.2.16. Aucun point R n'est fermé et aucune autorisation technique n'est créée.
