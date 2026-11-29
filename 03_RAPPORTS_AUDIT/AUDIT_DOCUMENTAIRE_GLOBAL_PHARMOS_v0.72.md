# PHARM'OS — Audit documentaire global v0.72

**Date :** 29/11/2026  
**Périmètre :** approfondissement QPF EXT02 v1.0.6 et correction de la réconciliation du droit de clôture de la journée comptable.  
**Nature :** documentaire uniquement.

## 1. Compléments EXT02 intégrés

La copie courante `02_EXTENSIONS/EXT02_RH_TEAM_MANAGEMENT.md` a été complétée dans son §7.7 avec les détails QPF-01 à QPF-24 et les précisions résiduelles de la source v1.0.6 :

- contrôle des chèques et justificatifs carte à chaque session, puis consolidation au niveau de la journée ; ces moyens ne sont jamais inclus dans le solde physique des espèces ;
- dépôt d'espèces comme transfert interne en deux étapes : retrait rattaché à la journée de la session, crédit bancaire daté de son exécution/confirmation, état déclaré/en attente exclu des fonds bancaires disponibles ; jamais une dépense suivie d'un revenu ;
- date de la journée suivante normalement X+1, modifiable par l'ADMIN autorisé, sans journée obligatoire pour chaque jour civil ;
- journée ouverte proposée par défaut ; sélection d'un autre jour ouvert avec traçabilité ; ouverture par l'ADMIN si aucune journée n'est ouverte ;
- date comptable héritée par les sessions et opérations rattachées ; modification uniquement tant que la journée est ouverte, avec historique complet ; après clôture, correction liée distincte, sans réécriture directe ;
- proposition `cash.accounting_day.close`, distincte de `accounting.period.close`, non délégable par défaut mais exceptionnellement délégable par l'ADMIN à un collaborateur nommé, avec contrôle, modification, révocation et traçabilité.

La copie EXT02 compte désormais **872 lignes**, Git blob `58084f812f55bac8fb25302f051db2cb531730f0`.

## 2. Correction importante — statut de la permission de clôture

La source v1.0.6 propose bien le nom `cash.accounting_day.close`. Les documents précédents indiquaient à tort que le nom de permission n'était pas présent dans la source. Ce constat est corrigé :

- le nom est **proposé** dans la source, et non créé ;
- il est distinct de `accounting.period.close` ;
- son attribution finale, son périmètre et ses modalités exactes restent à confirmer ;
- QPF-19 et QPF-24 restent OUVERTS ;
- aucun schéma, code de permission, rôle ou paramétrage n'est créé par cette mise à jour.

L'addendum QPF EXT02 et l'addendum comparatif EXT02–EXT05 ont été corrigés pour refléter cette distinction.

## 3. Écarts et réserves maintenus

- `A_REGULARISER` reste une valeur de `cash_sessions.ecart_statut`, pas un statut de session ; la clôture définitive est bloquée jusqu'à régularisation tracée.
- L'ADMIN conserve le droit de régularisation ; délégation possible à un collaborateur nommé, limitée par type d'écart, contrôlée et révocable. La structure de la trace et les types restent à préciser.
- QPF-19 / QPF-24 restent ouverts ; HAR-37 est traité pour le principe et le niveau de contrôle des chèques/cartes, mais les méthodes détaillées ne sont pas définies.
- Les décisions E/F/I sur les alertes, intégrées en §9.4 au rapport v0.71, restent assorties de leurs points non tranchés : pharmacien responsable, audiences, alertes critiques, seuils et permissions nommées.
- D17–D26 restent PROPOSÉES ; aucune décision D nouvelle n'est créée.
- VEF-01 à VEF-13 restent NON OBTENUES dans le registre historique ; R49 et les validations externes pertinentes restent ouvertes.

## 4. Fichiers corrigés

- [EXT02 courante — §7.7 et §9.4](../02_EXTENSIONS/EXT02_RH_TEAM_MANAGEMENT.md).
- [Addendum QPF EXT02](../02_EXTENSIONS/EXT02_ADDENDUM_RECONCILIATION_QPF_JOURNEE_COMPTABLE_V1_0_6_20261129.md) — permission proposée clarifiée ; base courante et consignes de révision actualisées.
- [Addendum comparatif EXT02–EXT05](../02_EXTENSIONS/ADDENDUM_COMPARAISON_DETAILLEE_EXT02_EXT05_SOURCES_V1_0_6_V1_0_7_20261129.md) — provenance et nombre de lignes EXT02 actualisés.

## 5. État technique et autorisations

- Aucun code, schéma, migration, test, build ou prototype créé ou exécuté.
- Aucun déploiement, service DEMO, PM2, systemd ou intervention EXT4.
- PR-0 STOCK : **NON VALIDÉ** ; phase 2 : **SUSPENDUE** ; migration 0022 absente.
- Aucun D87 créé ; aucun statut de la matrice PO modifié.
- Aucun GO technique ou réglementaire ne découle de cet audit.

---
**Fin de l'audit documentaire global v0.72.**
