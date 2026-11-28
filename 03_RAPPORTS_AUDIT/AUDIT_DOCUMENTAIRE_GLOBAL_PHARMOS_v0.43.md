# PHARM'OS — Audit documentaire global v0.43

**Date :** 28/11/2026  
**Périmètre :** réconciliation des extensions EXT02–EXT06 avec la matrice PO D1–D86 v1.3.5 et les addenda PO du 27/11/2026.  
**Nature :** contrôle documentaire ciblé ; aucune validation réglementaire ou applicative.

## 1. Sources contrôlées

- Matrice PO `04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.5.md`.
- Arbitrage PO INC-06 option B et clarification PO TVA du 27/11/2026.
- EXT02 RH, EXT03 ordonnances, EXT04 organismes/conventions, EXT05 retours/annulations, EXT06 catalogue/gouvernance/finance.
- README des dossiers Conception, Extensions et Décisions PO.

## 2. Corrections effectuées et vérifiées

1. **Référence de matrice périmée dans INC-06** : l'addendum renvoyait encore à D1–D86 v1.3.4. Référence corrigée vers v1.3.5 du 27/11/2026 ; versions historiques conservées.
2. **Date erronée dans l'en-tête EXT06** : la matrice v1.3.5 y était datée du 12/11/2026. Correction en 27/11/2026.
3. **Index racine** : le README principal pointe désormais vers l'audit global v0.42, et non v0.38 (correction publiée au commit `e76df9589b8c88079f4c19813ea988b78455f207`).

Les deux corrections documentaires EXT06/INC-06 ont été relues après publication.

## 3. Cohérences confirmées

- **D6 / D37 / D44 — option B** : matrice v1.3.5, addendum INC-06, EXT03 et EXT04 convergent sur le périmètre v1 : remboursement par l'assuré et conventions privées ; aucune convention active par défaut ; tiers payant CNAM/mutuelles exclu de la v1. Toute activation CNAM ultérieure exige vérification officielle et validation PO distincte.
- **D74 / D75** : EXT05 et EXT06 reprennent l'octroi individuel explicite de `stock.return.decide` (aucun héritage par rôle) et le jour calendaire par défaut ; les comportements réels restent à tester.
- **TVA** : clarification PO et EXT06 convergent : champ présent dès l'origine, valeur initiale 7 %, modification par produit par le titulaire y compris à 0 %, historisation et taux figé sur chaque vente. 7 % est un défaut opérationnel, pas une qualification fiscale universelle.
- **D78** : EXT06 décrit les services configurés par la pharmacie, sans catalogue universel ni dossier clinique/mesures structurées ; R47 reste une validation externe distincte.
- **D3 / ARB-01** : séparation physique des bases arbitrée ; moteur de base toujours ouvert.

## 4. Réserves maintenues

1. **EXT04 contient encore des scénarios détaillés de tiers payant et de créances organismes** (notamment §4–7 et exemples de calcul). Son avertissement d'en-tête exclut bien le tiers payant CNAM/mutuelles de la v1. Pour éviter une lecture erronée lors d'une future réalisation, ces scénarios doivent rester explicitement compris comme modèle cible/futur, et non comme parcours v1 activé. D45–D58 et R23–R33 restent à leur statut ouvert/proposé respectif.
2. **EXT06 est le fichier `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md`**, version 1.0 ; le fichier `EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md` est une source historique soumise à revue. Ne pas confondre version de contenu et suffixe de nom de fichier.
3. **EXT03/EXT04** conservent des références à EXT03 v1.1 et à ses pièces d'audit. Le dossier d'audit original existe dans le miroir source ; les renvois historiques ne constituent pas une preuve d'implémentation.
4. Les arbitrages métier ne prouvent ni conformité réglementaire, ni réalisation applicative. R44 (fiscalité), R23–R33 (organismes/CNAM) et R47 (services) demeurent à instruire selon leurs propres sources et validations.

## 5. Statut et limites

- Aucun conflit métier nouveau nécessitant un arbitrage PO n'a été établi dans le périmètre ciblé.
- Les deux références documentaires périmées ont été corrigées.
- Aucun code, test, build, base, migration, DEMO, service, PM2/systemd ou système n'a été modifié.
- PR-0 STOCK reste **NON VALIDÉ** ; phase 2 **SUSPENDUE** ; migration 0022 **NON CRÉÉE**.
- Aucun pourcentage de progression fonctionnelle n'est modifié.

## 6. Suite du contrôle

Poursuivre la revue des contrats transverses de sécurité, droits effectifs, isolation multi-pharmacies, sauvegarde/restauration et mode On-Premises, en distinguant systématiquement décision PO, proposition technique et preuve d'exécution.

---
**Fin de l'audit v0.43.**
