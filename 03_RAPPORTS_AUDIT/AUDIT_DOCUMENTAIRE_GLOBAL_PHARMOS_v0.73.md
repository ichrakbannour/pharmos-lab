# PHARM'OS — Audit documentaire global v0.73

**Date :** 29/11/2026  
**Périmètre :** intégration sélective dans EXT05 des clarifications PO de la source v1.0.7 relatives aux remboursements, avances, paiements fractionnés et corrections financières.  
**Nature :** documentaire uniquement.

## 1. Résultat

La copie courante `02_EXTENSIONS/EXT05_ANNULATIONS_RETOURS_DELEGATIONS.md` a été complétée par le §4.9 et par une ligne de catalogue en §5.1. Elle compte désormais **864 lignes**, Git blob `6ae0446582516cac499268e2e391ceddcfed2de2`.

Les éléments réintégrés depuis les annotations PO de la source v1.0.7 sont :

1. **Rupture fournisseur** : vente hors stock payée mais non livrée ; restitution obligatoire au moyen de paiement d'origine, sans remplacement par avoir commercial ou crédit client ; trace montant/date/moyen/responsable.
2. **Opération financière clôturée ou rapprochée** : aucune modification silencieuse ; correction liée, motivée, attribuée et datée ; origine conservée.
3. **Avances** : aucune confiscation ni conservation automatique ; annulation par la pharmacie selon la procédure autorisée ; annulation client ou non-retrait soumis à examen et décision humaine explicite.
4. **Paiements fractionnés** : contrôle sur le montant affecté, règlement par règlement et en cumul ; cumul affecté ≤ solde dû ; rendu séparé en espèces.
5. **Correction financière** : permission proposée `finance.operations.correct`, distincte de `sale.void.*` et de la modification ordinaire ; octroi nominatif et délégable prévu par la source, mais code non créé, périmètre et plafonds à préciser.
6. **Indicateurs de contrôle** : annulations, corrections, régularisations, délégations actives et opérations sous délégation ; un volume élevé ne constitue pas une faute.

## 2. Arbitrages et réserves préservés

- La décision PO du 20/11 reste prioritaire : un collaborateur ne corrige/annule sa propre opération que si le droit correspondant lui a été préattribué explicitement ; aucune approbation transactionnelle systématique.
- D61 et D66 restent **CADUQUES**.
- D74 prévaut : `stock.return.decide` exige un octroi individuel explicite ; aucun droit par défaut.
- D75 prévaut : jour calendaire par défaut, modes GARDES/PERMANENTE soumis aux conditions PO.
- D59–D71 ne sont pas globalement arbitrées par cette intégration.
- HAR-33/HAR-34 (moyen d'origine inutilisable/multiple), QPF-21/QPF-24 (avances et correction financière), R38/R40 et VEF-13 restent ouverts selon leur portée.
- La proposition `finance.operations.correct` ne doit pas être confondue avec un droit déjà créé. Le découpage et la portée des permissions `sale.void.*` restent soumis aux arbitrages et précisions PO existants.

## 3. Livrables

- [EXT05 courante — compléments §4.9 et catalogue §5.1](../02_EXTENSIONS/EXT05_ANNULATIONS_RETOURS_DELEGATIONS.md).
- [Addendum comparatif EXT02–EXT05 — §6 intégration EXT05](../02_EXTENSIONS/ADDENDUM_COMPARAISON_DETAILLEE_EXT02_EXT05_SOURCES_V1_0_6_V1_0_7_20261129.md).
- [Addendum comparatif EXT02–EXT05 — intégration EXT02 §5](../02_EXTENSIONS/ADDENDUM_COMPARAISON_DETAILLEE_EXT02_EXT05_SOURCES_V1_0_6_V1_0_7_20261129.md).

## 4. État technique et autorisations

- Aucun code, schéma, migration, test, build ou prototype créé ou exécuté.
- Aucun déploiement, service DEMO, PM2, systemd ou intervention EXT4.
- PR-0 STOCK : **NON VALIDÉ** ; phase 2 : **SUSPENDUE** ; migration 0022 absente.
- Aucun D87 créé ; aucun statut de la matrice PO modifié.
- Aucun GO technique, réglementaire ou contractuel ne découle de cet audit.

---
**Fin de l'audit documentaire global v0.73.**
