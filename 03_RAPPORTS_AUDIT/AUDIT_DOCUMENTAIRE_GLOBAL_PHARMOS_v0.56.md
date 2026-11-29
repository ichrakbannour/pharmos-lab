# PHARM'OS — Audit documentaire global v0.56

**Date :** 29/11/2026  
**Périmètre :** rectification ciblée de l'état des tests P43.2 ; publication du rapport source P43.2 ; maintien du constat de divergence TVA.  
**Statut :** addendum correctif à v0.55 ; lecture documentaire uniquement, aucun test rejoué par cette mission.

## 1. Rectification du rapport v0.55

Le rapport v0.55 indiquait que la suite complète n'avait pas été relancée après les trois corrections mentionnées dans la première partie de P43.2. Cette lecture était incomplète : le même rapport comporte une continuation **P43.2-B**, qui rapporte une nouvelle exécution complète après toutes les modifications, y compris le correctif CSS.

**Résultat final rapporté par P43.2-B :**
- 975 tests ;
- 971 réussis ;
- 4 échecs ;
- 0 annulé, 0 ignoré ;
- durée 2 586 secondes (environ 43 minutes) ;
- les 4 échecs sont les quatre échecs déjà connus : V-10, 1-B.3, `[d1-local] 19`, `[d1-local] 20` ;
- aucun nouvel échec n'est rapporté ;
- les 4 échecs connus ne sont pas déclarés résolus.

**Formulation correcte :** P43.2-B rapporte une suite complète rejouée après toutes ses modifications, avec 971/975 réussis et 4 échecs connus non résolus. Il ne faut donc pas écrire que la suite complète n'a pas été relancée après corrections. Le contrôle de types `tsc` n'a pas été fait ; ESLint V3 n'a pas été lancé.

Ce résultat reste une déclaration du rapport historique, pas un test rejoué ou vérifié par l'audit actuel.

## 2. Rapport source P43.2 publié

Le rapport `RAPPORT_P43_2_TVA_PRIX_RESPONSIVE_PM2_v1.0.md` a été copié individuellement dans `03_RAPPORTS_AUDIT/` :
- taille source : 19 377 octets ;
- SHA-256 source : `27d6348acc437f9b9449e9c713c65621a44fb3b2e8a7677edc2442ad531aac4a` ;
- 18 802 caractères et 147 lignes ; le contenu GitHub relu après publication correspond aux mêmes nombres de caractères et lignes que le texte source extrait.

[Consulter le rapport P43.2 publié](RAPPORT_P43_2_TVA_PRIX_RESPONSIVE_PM2_v1.0.md).

La publication conserve ses limites et contradictions historiques. Elle ne vaut pas validation actuelle de la migration 0017, de la DEMO, des interfaces ou de la règle TVA postérieure du 27/11.

## 3. L'écart TVA demeure inchangé

La publication du rapport source confirme la restriction historique :
- 7 % prérempli seulement pour `MEDICAMENT` et `PARAPHARMACIE` ;
- absence de taux par défaut pour les autres familles ;
- vente bloquée jusqu'à saisie manuelle de l'ADMIN ;
- bloc d'interface TVA affiché seulement pour ces deux types.

La clarification PO du 27/11 prévoit le champ et le préremplissage initial à 7 % pour **chaque produit**. Elle prévaut. L'écart reste à corriger dans un mandat technique distinct, avec traitement contrôlé des produits déjà existants. R44 reste ouvert.

## 4. État de clôture

- v0.55 est rectifié sur un seul point : la suite complète P43.2-B a bien été relancée et rapporte 975/971/4.
- Les 4 échecs connus restent non résolus.
- Le rapport P43.2 est maintenant publié individuellement et vérifié après publication.
- Le périmètre TVA restreint à deux types dans P43.2 reste incompatible avec la clarification PO « chaque produit / 7 % ».
- Aucun test n'a été exécuté par cette mission ; aucun code, migration, configuration, DEMO/service ou environnement n'a été modifié.
- PR-0 STOCK : NON VALIDÉ ; phase 2 SUSPENDUE ; migration 0022 NON CRÉÉE.

---
**Fin de l'addendum correctif v0.56.**
