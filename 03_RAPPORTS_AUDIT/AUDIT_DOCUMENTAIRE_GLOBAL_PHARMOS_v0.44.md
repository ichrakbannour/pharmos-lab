# PHARM'OS — Audit documentaire global v0.44

**Date :** 28/11/2026  
**Périmètre :** sécurité transversale, gouvernance, droits effectifs, isolation multi-pharmacies, sauvegardes/restaurations et mode On-Premises ; réconciliation conception v1.2.1 / matrice PO v1.3.5 / option B.  
**Statut :** audit documentaire sourcé ; aucune validation de réalisation ni conformité technique.

## 1. Constat nouveau : incohérence interne sur INC-06

La conception `01_CONCEPTION/CONCEPTION_PHARMOS_v1.2.1.md`, §9.3, conserve une ligne qui qualifie encore le tiers payant comme « [PROPOSÉ] ; conflit avec D6 / D37 (INC-06) ». Cette lecture est périmée depuis l'arbitrage PO option B du 27/11/2026.

La matrice PO v1.3.5 et l'addendum INC-06 arbitrent désormais D6, D37 et D44. Le conflit INC-06 est clos au niveau du périmètre métier : remboursement par l'assuré et conventions privées dans la v1, aucune convention active par défaut, tiers payant CNAM/mutuelles exclu de la v1. D45–D58 restent proposées et R23–R33 restent à instruire.

**Action documentaire :** addendum de réconciliation publié sans réécriture du dossier v1.2.1 :
`01_CONCEPTION/ADDENDUM_CONCEPTION_V1_2_1_RECONCILIATION_SECURITE_ET_OPTION_B_20261128.md`.

## 2. Contrats transverses de sécurité recroisés

La conception v1.2.1 §6, §7.2, §8.6 et §12 décrit les principes suivants :

- Super Admin APEX distinct de l'administrateur local ; gestion des accès plateforme sans accès libre aux données métier d'une pharmacie.
- Droits effectifs calculés côté serveur à chaque requête ; les permissions de gouvernance ne sont pas déduites d'un simple rôle.
- Base métier physiquement distincte par pharmacie (D3 arbitrée), en SaaS comme en On-Premises ; routage fondé sur la pharmacie de la session authentifiée, pas sur un identifiant tenant librement fourni par le client.
- Sauvegarde/restauration indépendantes par base ; migrations séparées, versionnées, sauvegarde préalable et fermeture en écriture de la base en échec.
- Mode local sans dépendance permanente à APEX ; connecteurs distants optionnels.
- MFA d'administration, protections CSRF/CSP, limitation de débit, gestion des secrets hors frontend/journaux et audit chaîné.

Ces éléments sont des exigences de conception, pas des preuves d'implémentation.

## 3. Preuves manquantes à obtenir avant toute validation

| Domaine | Preuve attendue | Statut |
|---|---|---|
| Droits effectifs | Tests API directs, cas positifs/négatifs, révocation, délégation, qualification et périmètre | Non établie |
| Isolation | Tests multi-pharmacies, substitution de tenant, accès croisés et fichiers | Non établie |
| Super Admin | Preuve d'absence d'accès métier non autorisé, séparation des accès et journalisation | Non établie |
| Sauvegarde/restauration | Sauvegarde réelle, restauration isolée, intégrité, non-impact sur les autres bases | Non établie |
| Migrations | Essais multi-bases, reprise après échec, fermeture en écriture et sauvegarde préalable | Non établie |
| On-Premises | Installation autonome hors Internet, licences, sauvegarde locale, mise à jour et reprise | Non établie |
| MFA / secrets / audit | Tests de récupération/rotation, non-exposition, chaîne d'intégrité et immutabilité | Non établie |

## 4. Points ouverts confirmés

- D3 est arbitrée : base physiquement distincte par pharmacie.
- ARB-01 (moteur de base) reste ouvert ; aucune technologie n'est choisie.
- D2 et D15 restent à réexaminer selon la matrice PO v1.3.5.
- L'architecture technique de réalisation n'est pas validée.
- La matrice de déploiement SaaS/On-Premises citée par la conception n'a pas été retrouvée dans l'arborescence vérifiée.
- Les validations réglementaires CNAM et TVA restent distinctes des arbitrages fonctionnels.

## 5. Corrections et livrables

- Addendum de conception v1.2.1 publié pour corriger la lecture INC-06 et expliciter les contrats de sécurité et leurs preuves attendues.
- Index de conception actualisé pour référencer cet addendum.
- Le présent audit est ajouté à l'index des audits et au README racine.

Les documents sources historiques ne sont pas réécrits.

## 6. Limites opérationnelles

Aucun code, test, build, base, migration, DEMO, service, PM2/systemd, nettoyage ou réparation système n'a été modifié ou exécuté. Aucun moteur de base n'a été choisi. Aucun arbitrage PO nouveau n'est requis par les constats de cet audit.

PR-0 STOCK reste **NON VALIDÉ** ; phase 2 **SUSPENDUE** ; migration 0022 **NON CRÉÉE**. Aucun pourcentage de progression fonctionnelle n'est modifié.

---
**Fin de l'audit v0.44.**
