# Décision PO du 17/11/2026 — Rôle double ADMIN–PHARMACIEN (titulaire)

Statut : enregistrement de décision (code, tests et documentation). Non relu indépendamment. Données fictives (DEMO) uniquement.
Complète la décision PO du 17/11/2026 « droits métier automatiques ADMIN » (P16). Les migrations appliquées (dont 0002) ne sont pas modifiées : leurs commentaires « jamais accordé par défaut à l'administrateur » sont historiques et remplacés par la présente décision.

## Règle

> L'ADMIN est le pharmacien titulaire de sa pharmacie. Son statut ADMIN–PHARMACIEN lui confère automatiquement les droits métier et les prérogatives professionnelles correspondantes, dans les limites des contrôles réglementaires et de sécurité applicables.

Il s'agit d'un rôle double, et non de deux comptes ou de deux rôles indépendants. Aucun accès aux autres pharmacies, aucun privilège APEX.

## Mise en œuvre (`pharmos/src/governance/authorize.ts`)

- Cause de l'ancienne restriction : l'étape 5 du moteur gelé `lot0a/src/rights.ts` exige, pour une permission portant `requiresHabilitation: 'pharmacien'` (ex. `catalog.substitution.validate`), un fait d'habilitation ACTIVE dans `employee.habilitations`. Ce fait n'est alimenté que par la table `employee_habilitations` ; l'ADMIN n'y avait aucune ligne, d'où `rights.habilitation_missing`.
- Solution : pour l'ADMIN actif (`tenant_administrators`, statut `active`), hors session PIN et hors permission de gouvernance, un fait d'habilitation virtuel `pharmacien` est ajouté en mémoire à l'entrée du moteur, à chaque évaluation. Seules les habilitations de `TITULAR_HABILITATIONS` (`pharmacien`) sont concernées.
- Rien n'est persisté : aucune ligne dans `employee_habilitations` ni `employee_qualifications`. Les habilitations des autres employés ne sont pas modifiées. Le fondement de la décision est `ADMINISTRATOR`.
- Le moteur gelé n'est pas modifié.

## Contrôles conservés

Isolation entre pharmacies ; session de plateforme (APEX) refusée ; session PIN jamais élargie ; ADMIN suspendu : perte immédiate ; module désactivé ; licence (politique DENY du moteur) ; statut de l'employé ; périmètre ; plafonds ; audit ; interdiction d'auto-délégation ; non-délégabilité de `catalog.substitution.validate` ; tout retrait ciblant l'ADMIN refusé et audité. Le droit d'exécuter une opération n'est pas un droit d'approuver sa propre opération.

## Hors périmètre

La délégation sélective des fonctions de l'ADMIN–PHARMACIEN est un chantier distinct (voir `NOTE_CONCEPTION_PRELIMINAIRE_DELEGATION_ADMIN_PHARMACIEN_2026-11-17.md`). Rien n'est implémenté à ce stade.
