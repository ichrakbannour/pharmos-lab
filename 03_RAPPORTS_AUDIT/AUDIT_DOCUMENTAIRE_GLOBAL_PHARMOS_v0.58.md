# PHARM'OS — Audit documentaire global v0.58

**Date :** 29/11/2026  
**Périmètre :** résolution de l'ambiguïté EXT06 signalée en v0.57 par vérification de l'historique Git ; correction de la navigation du dossier Extensions.  
**Statut :** addendum documentaire ; aucune modification des sources d'extension, aucune décision PO nouvelle, aucune autorisation technique.

## 1. Conclusion

L'ambiguïté EXT06 signalée dans l'audit v0.57 est maintenant résolue par l'historique des commits GitHub :

- Le fichier `02_EXTENSIONS/EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md` a été explicitement archivé le 27/11/2026 (commit `336c28d55b5d41c7745a5ab5587c960370847e48`, message : « archiver la source historique EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md »).
- Le fichier `02_EXTENSIONS/EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md` a été actualisé le 27/11 pour aligner EXT06 sur la matrice PO v1.3.5 (commit `aa215f7877ac8b6d55753ef644fbbde4b13b2d68`).
- Ce même fichier a été mis à jour le 28/11 pour corriger la référence à la matrice PO courante (commit `8f2ad9b3fe238ad52a28d4707d96c09ec4d65f1d`).

**Conclusion de classement :** la copie `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md` est la version actuelle réconciliée avec les décisions PO ; son en-tête interne porte toujours « version 1.0 ». Le fichier `EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md` est la source historique archivée. La source archive v1.1.6 reste une version historique de la branche v1.1, antérieure aux arbitrages PO des 27–28/11.

Il n'y a pas lieu de renommer ou supprimer le fichier `(1)` dans le cadre de cet audit : le nom est peu lisible, mais l'historique permet d'établir la filiation et le statut.

## 2. Contrôle du contenu de la copie actuelle EXT06

La copie actuelle `(1).md` :
- annonce la matrice PO D1–D86 v1.3.5 relue, avec priorité de cette matrice en cas d'écart ;
- reprend les arbitrages courants D72–D86 au §11.1 ;
- intègre la clarification PO TVA du 27/11 au §4.5 : champ présent sur chaque produit, 7 % prérempli comme valeur opérationnelle, ajustement par produit par le titulaire, 0 % admis, historisation et taux figé sur chaque ligne de vente ;
- maintient les réserves réglementaires R42–R51, dont R44.

La copie historique v1.1 et le fichier archive v1.1.6 ne doivent pas être utilisés pour remplacer cette version réconciliée.

## 3. Correction documentaire effectuée

Le fichier `02_EXTENSIONS/README.md` a été mis à jour et relu après modification :
- lien EXT06 actuel dirigé vers `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md` ;
- v1.1 explicitement présentée comme historique archivée ;
- v1.1.6 archive qualifiée de source historique ;
- retrait de l'affirmation erronée selon laquelle la clarification TVA n'aurait pas encore été intégrée dans le corps d'EXT06 : elle est présente au §4.5 de la copie actuelle.

Aucun contenu de la source EXT06 actuelle ou historique n'a été modifié dans cette opération.

## 4. Portée par rapport aux audits précédents

- Le v0.57 signalait une ambiguïté de canonisation ; le présent v0.58 la résout grâce à l'historique Git.
- Le v0.52 et le v0.55 contiennent des descriptions historiques du classement EXT06 qui doivent être lues avec cette correction.
- Le v0.56 reste la référence de suivi de l'écart de réalisation P43.2 sur le préremplissage TVA (limité à MEDICAMENT et PARAPHARMACIE dans les sources de code archivées) ; cette divergence n'est pas corrigée par le simple classement documentaire d'EXT06.
- La conception v1.2.16 demeure une source plus récente mais antérieure aux arbitrages PO des 27–28/11 ; les écarts INC-06, compteurs D1–D86, TVA et STOCK P92 restent ceux décrits dans le v0.57.
- PR-0 STOCK reste NON VALIDÉ ; aucune réalisation technique n'est autorisée par cet addendum.

## 5. État de clôture

- EXT06 canonique actuelle : `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md`.
- EXT06 v1.1 : historique explicitement archivé.
- EXT06 v1.1.6 archive : historique, non substituable à la copie actuelle.
- README Extensions : corrigé et vérifié.
- Aucun fichier source supprimé, renommé ou réécrit.
- Aucun code, test, build, migration, DEMO/service, nettoyage ou réparation système touché.

---
**Fin de l'addendum documentaire global v0.58.**
