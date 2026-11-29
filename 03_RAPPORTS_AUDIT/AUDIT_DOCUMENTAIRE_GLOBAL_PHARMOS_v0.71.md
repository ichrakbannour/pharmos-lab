# PHARM'OS — Audit documentaire global v0.71

**Date :** 29/11/2026  
**Périmètre :** intégration sélective dans EXT02 des décisions PO présentes dans la source v1.0.6 et omises de la copie condensée.  
**Nature :** documentaire uniquement.

## 1. Résultat

La copie courante `02_EXTENSIONS/EXT02_RH_TEAM_MANAGEMENT.md` a été complétée par deux sections :

- **§7.7 — Journée comptable et clôture des sessions** : distinction journée comptable/session ; plusieurs sessions par journée ; blocages de clôture ; traitement de `A_REGULARISER` ; délégation nominative et révocable de la régularisation ; traçabilité ; solde physique des espèces et limites non spécifiées.
- **§9.4 — Alertes PHARM'OS CONTROL & AUDIT** : décisions PO E/F/I du 10/11/2026 sur les niveaux, le cycle de vie, la prise en charge, la clôture et les accès aux rapports.

La copie EXT02 compte désormais **866 lignes** (Git blob `64e88e3c42bffc5d01e222c77168d96ffafd9603`). L'intégration reprend des décisions PO déjà présentes dans la source EXT02 v1.0.6 ; elle ne crée aucun D, QPF, permission, table ou colonne.

## 2. Règles intégrées et limites conservées

### 2.1 Caisse et journée comptable

- Plusieurs sessions peuvent être rattachées à une journée comptable ; chaque collaborateur gère sa propre session.
- La clôture définitive est bloquée si une session est ouverte, suspendue, en comptage, `A_VALIDER`, `CONTESTEE`, ou porte `ecart_statut=A_REGULARISER`.
- `A_REGULARISER` reste un champ d'écart, jamais un statut de session.
- L'ADMIN conserve le droit de régularisation et peut le déléguer à un collaborateur nommément désigné ; délégation limitée par type d'écart, contrôlée et révocable.
- La trace de régularisation conserve les informations d'origine, montants, mode, auteur, date/heure, résultat et justificatif si requis.
- Le solde théorique des espèces est fond initial + entrées espèces − sorties espèces ; les dépôts sont immédiatement déduits du solde physique ; un paiement mixte ne fait entrer dans le tiroir que sa composante espèces.

**Non spécifié :** schéma de la journée comptable, relation avec `accounting_periods`, permission exacte de clôture, structure technique de la trace, typologie complète des écarts. QPF-19 reste OUVERT ; HAR-37 reste ouvert sur le contrôle des chèques et tickets carte.

### 2.2 Alertes

- Niveaux : `CRITIQUE`, `ÉLEVÉ`, `INFORMATION` ; chaque alerte explique sa source, date, priorité et action recommandée ; seuils quantitatifs configurables par l'ADMIN.
- Cycle : Nouvelle → Prise en charge → En cours d'analyse → Résolue → Clôturée ; historique, commentaires, preuves, responsable et dates conservés ; clôture motivée ; réouverture sans perte d'historique.
- Prise en charge par collaborateur autorisé ; clôture par le pharmacien responsable dans son périmètre ; ADMIN habilité à clôturer toutes les alertes ; alerte critique avec validation finale de l'ADMIN ou d'un pharmacien responsable explicitement habilité.
- Accès : ADMIN à tous les rapports de sa pharmacie ; pharmacien responsable selon périmètres ; collaborateurs à leurs propres indicateurs ou rapports autorisés.

**Non tranché :** définition/périmètre du pharmacien responsable, audience et articulation avec les règles antérieures d'anomalies de caisse, validation finale des alertes critiques, seuils numériques, permissions nommées et homonymie de « Clôturée ». Aucune réponse n'a été inventée.

## 3. Hiérarchie et statuts

- La matrice PO D1–D86 v1.3.5 reste normative.
- D17–D26 demeurent PROPOSÉES ; l'intégration de QPF et des décisions E/F/I ne vaut pas validation globale d'EXT02.
- La décision PO du 20/11 sur les droits de correction/annulation demeure distincte des permissions de régularisation et de clôture de journée.
- VEF-01 à VEF-13 restent NON OBTENUES selon le registre historique.
- R49 et les autres validations réglementaires/comptables applicables restent ouvertes.

## 4. Fichiers et index

- [EXT02 courante — §7.7 et §9.4 intégrés](../02_EXTENSIONS/EXT02_RH_TEAM_MANAGEMENT.md).
- [Addendum comparatif EXT02–EXT05](../02_EXTENSIONS/ADDENDUM_COMPARAISON_DETAILLEE_EXT02_EXT05_SOURCES_V1_0_6_V1_0_7_20261129.md) — §5 consigne l'intégration.
- [Addendum QPF EXT02](../02_EXTENSIONS/EXT02_ADDENDUM_RECONCILIATION_QPF_JOURNEE_COMPTABLE_V1_0_6_20261129.md) — QPF-19 reste ouvert.

## 5. État technique et autorisations

- Aucun code, schéma, migration, test, build ou prototype créé ou exécuté.
- Aucun déploiement, service DEMO, PM2, systemd ou intervention EXT4.
- PR-0 STOCK : **NON VALIDÉ** ; phase 2 : **SUSPENDUE** ; migration 0022 absente.
- Aucun D87 créé ; aucun statut de la matrice PO modifié.
- Aucun GO technique ou réglementaire ne découle de cet audit.

---
**Fin de l'audit documentaire global v0.71.**
