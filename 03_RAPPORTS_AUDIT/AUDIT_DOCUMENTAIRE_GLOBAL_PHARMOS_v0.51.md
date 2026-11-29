# PHARM'OS — Audit documentaire global v0.51

**Date :** 29/11/2026  
**Périmètre :** comparaison ciblée des versions de conception et d'extensions présentes dans l'archive source du 27/11 avec les versions conservées dans le dépôt documentaire `pharmos-lab/main`.  
**Statut :** constat documentaire ; aucune promotion automatique de version, aucune validation globale de conception et aucune autorisation technique.

## 1. Conclusion exécutive

Le contrôle approfondi de l'archive de 47 582 269 octets montre que le dépôt GitHub ne contient pas encore toutes les versions documentaires plus récentes présentes dans cette archive.

Constat principal : le dossier maître de conception **v1.2.16 du 23/11/2026** existe dans l'archive, alors que le dépôt contient la v1.2.1 du 04/11/2026. La v1.2.16 n'est pas une nouvelle conception entièrement réécrite : sa note de version précise que le correctif propre à cette version ne change que le titre et le pied de page. Toutefois, son contenu hérite des enrichissements documentaires des versions v1.2.2 à v1.2.15, dont plusieurs blocs d'harmonisation du 10/11 et la mise à jour de D40. Elle n'est donc pas équivalente à la v1.2.1 actuellement copiée dans GitHub.

La v1.2.16 reste explicitement **soumise à validation humaine et non validée dans son ensemble**. Elle ne doit pas être déclarée conception active ni remplacer la matrice PO v1.3.5 et les addenda plus récents.

Le même écart de versions concerne plusieurs extensions : des versions plus récentes d'EXT02, EXT03, EXT05 et EXT06 ont été trouvées dans l'archive. Elles ne sont pas toutes présentes individuellement dans le dossier `02_EXTENSIONS` de GitHub. Leur intégration exige une comparaison contrôlée et la propagation des arbitrages PO v1.3.5 ; aucune copie aveugle n'est recommandée.

## 2. Dossier maître : v1.2.16 retrouvée

| Élément | Valeur |
|---|---|
| Fichier source | `CONCEPTION_PHARMOS_v1.2.16.md` |
| Emplacement archive | `PHARMOS_SOURCE_EXPORT_20261127/docs/` |
| Date/version | 23/11/2026 — v1.2.16 |
| Taille | 222 926 octets |
| SHA-256 | `0649386a0481bfbb5dc4d23660fe03a155f464214f5a629288b8b011d1cdb2d9` |
| Version présente dans GitHub | `01_CONCEPTION/CONCEPTION_PHARMOS_v1.2.1.md` |

La note de version v1.2.16 dit expressément que son propre correctif ne change que l'identification documentaire (titre, ligne de version et pied de page) par rapport à v1.2.15. Elle précise aussi que la v1.2.15 est conservée sans modification.

La comparaison de la v1.2.1 et de la v1.2.16 dans l'archive montre cependant un écart plus large que ce seul correctif final : la v1.2.16 comprend les enrichissements introduits par les versions intermédiaires, notamment des annotations d'arbitrages du 10/11, les harmonisations FINANCE et CONTROL & AUDIT, et l'intégration de D40 comme arbitrée. La version v1.2.16 compte 1 800 lignes contre 1 393 pour la v1.2.1 source ; le différentiel comporte des insertions et remplacements documentaires significatifs.

**Statut de la v1.2.16 :** toujours « CONSOLIDATION SOUMISE À VALIDATION HUMAINE — NON VALIDÉE DANS SON ENSEMBLE ». Sa présence dans l'archive ne vaut ni validation PO de l'ensemble de la conception, ni autorisation de développement.

## 3. Versions d'extensions plus récentes retrouvées

Les fichiers suivants sont présents dans l'archive et leurs empreintes ont été recalculées :

| Extension | Version retrouvée dans l'archive | Taille | SHA-256 |
|---|---|---:|---|
| EXT02 — RH | v1.0.6 | 94 301 | `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0` |
| EXT03 — Ordonnances | v1.1 (révision après audit) | 107 433 | `f1bddd6f9c2fd2274ac3fc5e6bda6c89d6945b4c1a72cda0c5c95e724001cd43` |
| EXT04 — CNAM | v1.0 (proposition) | 78 637 | `eb1993be0b5ccc1c7dd21bdf8ac11f83cdbde2b62972e0484ca7f067451846fe` |
| EXT05 — Retours/délégations | v1.0.7 | 94 849 | `8463d88484ca3dd9787236bd27aacfe6aea06fbb05c55ffabc66fb2cce577e96` |
| EXT06 — Gouvernance/finance | v1.1.6 | 215 399 | `7322bae07aafacd006980d35ae1370f9c71e8659061330aeea36dcaf0be34b88` |

Précisions d'emplacement :
- EXT02, EXT04, EXT05 et EXT06 sont dans le répertoire `docs/` de l'archive.
- EXT03 v1.1 est conservée dans `docs/archives/AUDIT_EXT03_v1.1/`, avec ses pièces d'audit associées ; elle n'est pas à la racine `docs/`.

Le dépôt GitHub conserve actuellement EXT02, EXT03 et EXT05 sous leurs fichiers v1.0 ; EXT06 v1.1 est également présente, mais l'archive contient une v1.1.6 plus récente. EXT04 de l'archive est une proposition v1.0 ; le fichier GitHub comporte des clarifications PO ultérieures sur l'option B et ne doit pas être remplacé par cette copie historique.

Ces versions d'archive sont des sources de comparaison, pas des versions automatiquement approuvées. En particulier :
- D6/D37/D44 et INC-06 sont arbitrées par la matrice PO v1.3.5 du 27/11 ; les anciens textes EXT03/EXT04 doivent être lus avec cet arbitrage.
- Les décisions D72–D86 et la clarification TVA doivent être confrontées aux addenda PO et aux textes EXT06 déjà présents dans GitHub.
- Les statuts réglementaires R23–R33 et R42–R55 ne deviennent pas validés par les enrichissements documentaires.
- Les statuts historiques et les propositions non arbitrées doivent rester distincts des décisions PO.

## 4. Correction de la navigation documentaire

La phrase du `01_CONCEPTION/README.md` qui présentait la v1.2.1 comme « la version consolidée la plus récente retrouvée dans les sources » est inexacte après ce contrôle.

La formulation corrigée doit distinguer :
1. la v1.2.1 actuellement copiée dans GitHub ;
2. la v1.2.16, version plus récente retrouvée dans l'archive, non encore copiée individuellement et non validée dans son ensemble ;
3. la matrice PO v1.3.5 et les addenda des 27–28/11, qui prévalent pour les décisions qu'ils tranchent.

Le présent rapport et le README corrigé ne remplacent aucun document source et ne modifient aucune décision.

## 5. Travaux documentaires restant à conduire

1. Comparer intégralement la conception v1.2.16 avec la conception GitHub v1.2.1 et les addenda PO des 27–28/11 ; isoler les passages encore compatibles, dépassés ou contradictoires.
2. Comparer EXT02 v1.0.6, EXT03 v1.1, EXT05 v1.0.7 et EXT06 v1.1.6 aux fichiers GitHub et aux arbitrages D1–D86 v1.3.5.
3. Vérifier les dépendances et pièces associées avant toute publication individuelle ; préserver les originaux et leurs empreintes.
4. Ne promouvoir aucune extension au statut « validée » sans décision PO explicite.
5. Conserver EXT04 GitHub avec ses clarifications postérieures ; ne pas la remplacer par la proposition d'archive.

## 6. État de clôture et limites

- Archive ZIP : intégrité et SHA-256 contrôlés dans l'audit v0.50.
- Conception v1.2.16 : retrouvée, empreinte vérifiée, non publiée individuellement dans GitHub et non validée dans son ensemble.
- EXT02 v1.0.6, EXT03 v1.1, EXT05 v1.0.7 et EXT06 v1.1.6 : retrouvées et empreintes vérifiées ; comparaison complète et publication non réalisées.
- EXT04 archive v1.0 : source historique ; ne prévaut pas sur la copie GitHub enrichie après arbitrage PO.
- PR-0 STOCK : NON VALIDÉ ; aucune modification de code, test, build, migration, DEMO/service, nettoyage ou réparation système.

---
**Fin de l'audit documentaire global v0.51.**
