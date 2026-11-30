# PHARM'OS — Contrôle croisé permissions finance, clôture, annulations et délégations

**Date :** 30/11/2026  
**Sources :** EXT02 courant, EXT05 courant, EXT06 copie de consultation réconciliée, matrice PO candidate D1–D86 v1.3.6, addenda QPF et rapports transversaux EXT02/EXT05/EXT06.  
**Nature :** contrôle documentaire uniquement. Aucun droit, code de permission, rôle, paramètre ou workflow n'est créé, activé ou modifié.

## 1. Résultat exécutif

Les trois extensions partagent un principe cohérent : les droits effectifs sont évalués côté serveur à partir des sources d'habilitation autorisées, avec séparation entre rôle, octroi individuel et délégation temporaire. Toutefois, les permissions financières ne sont pas toutes arbitrées.

Trois niveaux doivent rester distincts :

1. **Règles PO déjà arbitrées** : D74, D75, D77, D79, D80, D83, D85 et D86, ainsi que D72/D73 selon leurs périmètres respectifs.
2. **Propositions fonctionnelles/techniques** : permissions telles que `finance.operations.correct`, `cash.accounting_day.close`, et les codes `sale.void.*`, `sale.return.*`, `refund.execute` lorsque leurs modalités restent non arbitrées.
3. **Questions de validation externe** : QPF-19/QPF-24, R38/R40/R46/R48/R49 et VEF associées. Un arbitrage fonctionnel PO ne ferme pas ces obligations externes.

## 2. Matrice de lecture des permissions

| Sujet | Source documentaire | État correct | Garde-fou |
|---|---|---|---|
| Moteur des droits effectifs | EXT02 §1.2 et §4.2 ; EXT05 §5.3 ; EXT06 gouvernance | Principe commun cohérent | Évaluation serveur ; aucune permission par simple présence dans un tableau |
| Octroi/retrait individuel | EXT02 §4.2 ; EXT05 `permission_overrides` ; EXT06 GV2 | Mécanisme de conception | ADMIN seul ; personne nommée ; portée, motif et durée tracés ; aucun schéma déclaré implémenté |
| Délégation temporaire | EXT05 §5.3 ; EXT06 GV2/GV4/GV5/GV6 | Gouvernance arbitrée dans ses principes | Délégation bornée, non sous-délégable ; ne remplace pas un octroi individuel obligatoire |
| Réintégration stock | D74 ; EXT05 `stock.return.decide` | **Arbitrée** | Droit individuel explicite par l'administrateur ; jamais hérité d'un rôle |
| Période d'annulation | D75 ; EXT05 / EXT06 | **Arbitrée** | Jour calendaire par défaut ; option GARDES/PERMANENTE activée explicitement, motif, MFA, versionnement, non-rétroactivité et journalisation |
| Accueil et navigation | D77 ; EXT06 | **Arbitrée** | Rôle ET permissions effectives ; préférence UI ne crée aucun droit |
| Consultation des marges | D79 ; EXT06 | **Arbitrée** | `analytics.margin.read` obligatoire sur UI, API, exports et réponses serveur |
| Pré-comptabilité | D80 ; EXT06 M20 | **Arbitrée fonctionnellement** | Partie double indicative ; libellé exact « Comptabilité à titre indicatif » ; écritures validées immuables ; correction par contre-passation liée et nouvelle écriture |
| Plan comptable initial | D83 ; EXT06 | **Arbitrée** | Modèle standard indicatif fourni ; adaptable par l'administrateur ; pas de validation préalable obligatoire d'un expert-comptable |
| Rapprochement bancaire | D85 ; EXT06 | **Arbitrée** | Proposition automatique puis confirmation humaine obligatoire |
| Seuil validation charges | D86 ; EXT06 | **Arbitrée** | Seuil paramétrable et tracé |
| Correction d'une opération financière finalisée | EXT05 §4.9.5/§5.1 | **Proposition non créée** | `finance.operations.correct` ne doit pas être confondue avec annulation de vente, remboursement ou contre-passation comptable |
| Clôture de journée comptable | EXT02 §7.7 et addendum QPF | **Proposition non créée / non finalisée** | `cash.accounting_day.close` distinct de `accounting.period.close` ; QPF-19/QPF-24 ouverts |
| Annulation de vente | EXT05 §5.1–§5.3 | **Codes et modalités proposés** | Portée propres/autrui, découpage, plafonds, durée et approbation non arbitrés ; décision PO du 20/11 sur les opérations propres maintenue |
| Retour et remboursement | EXT05 §5.1 | **Codes et modalités proposés selon cas** | Ne pas inférer un droit d'exécution ou d'approbation d'une coche de matrice indicative |

## 3. Distinctions sémantiques indispensables

### 3.1 Correction financière ≠ annulation de vente ≠ contre-passation

- `sale.void.*` décrit des propositions de droits liés à l'annulation d'une vente.
- `refund.execute` décrit l'exécution d'un remboursement financier ; ses modalités d'autorisation restent soumises aux décisions et règles applicables.
- `finance.operations.correct` vise la correction d'une opération financière finalisée par une nouvelle opération corrective liée, avec conservation de l'original et motif.
- `accounting.reverse` / contre-passation est le mécanisme comptable requis par D80 pour corriger une écriture validée ; il ne constitue pas à lui seul un droit métier d'autoriser une correction de paiement.
- Une correction de caisse, un remboursement client et une contre-passation comptable ne sont donc pas interchangeables.

Aucune de ces distinctions n'autorise à créer un code final ou à déduire une permission depuis un autre code.

### 3.2 Clôture de caisse / journée comptable ≠ clôture de période comptable

EXT02 propose `cash.accounting_day.close`, distinct de `accounting.period.close`. La proposition décrit une clôture opérationnelle de journée, avec contrôles des sessions et écarts, mais QPF-19/QPF-24 demeurent ouverts. Il serait incorrect de la traiter comme permission arbitrée ou comme équivalent de clôture de période.

La règle D80 d'immutabilité des écritures validées demeure arbitrée, mais ne résout pas la définition complète du processus opérationnel de clôture quotidienne ni les règles externes de tenue comptable.

### 3.3 D74 ne donne pas une permission générale de correction financière

D74 concerne la décision de réintégration corrective du stock après contrôle. Son octroi individuel explicite ne s'étend pas automatiquement à `finance.operations.correct`, `refund.execute` ou `sale.void.execute`.

### 3.4 D75 ne finalise pas les droits d'annulation

D75 fixe la période métier de référence (jour calendaire par défaut et option encadrée). Elle ne décide pas à elle seule qui peut annuler, pour quelles opérations, avec quels plafonds, ni si une validation par un autre utilisateur est nécessaire. La décision PO du 20/11 sur les opérations propres est à appliquer, tandis que le découpage des codes `sale.void.*` demeure proposé.

## 4. Incohérences et réserves documentaires à suivre

1. **Références de version dans les en-têtes :** EXT02/EXT05 et certains passages EXT06 citent encore la matrice v1.3.5 ; sur cette branche, la candidate courante est v1.3.6, tandis que `main` conserve v1.3.5. Les décisions pertinentes ne sont pas changées par cette différence d'en-tête. Une mise à jour des références doit être ciblée et contrôlée, pas un remplacement global.
2. **Matrice indicative EXT05 §5.2 :** même si la réserve éditoriale est présente, les coches peuvent encore être sorties de leur contexte. Elles ne constituent ni attribution réelle, ni valeur par défaut, ni validation PO.
3. **QPF-19/QPF-24 :** la clôture quotidienne et sa permission restent non finalisées ; ne pas créer la permission ou ses paramètres.
4. **HAR-33/HAR-34, QPF-21/QPF-24, R40 et VEF-13 :** le traitement d'une avance et le moyen de remboursement d'origine restent ouverts.
5. **R46 :** les limites de la pré-comptabilité indicative et les formalités applicables restent à confirmer par les sources compétentes.
6. **R48 :** la preuve réglementaire de validation à distance reste à confirmer ; les principes fonctionnels D73 ne remplacent pas cette validation.
7. **R49 :** D75 règle le comportement métier demandé par le PO, mais ne valide pas les exigences fiscales de correction de tickets, factures et avoirs.

## 5. Règles sûres pour toute révision future

- Ne créer aucun code de permission sur la base de ce rapport.
- Ne pas attribuer une permission par rôle lorsque le PO exige un octroi individuel.
- Ne pas confondre octroi permanent, délégation temporaire et rôle.
- Conserver les opérations originales et leurs liens de correction ; aucune écriture validée ne doit être éditée ou supprimée.
- Séparer clôture de caisse, clôture de journée comptable, clôture de période et validation d'écriture.
- Maintenir une confirmation humaine pour le rapprochement bancaire.
- Maintenir les contrôles côté serveur même si les éléments sont masqués dans l'interface.
- Laisser QPF, HAR, R et VEF ouverts jusqu'à obtention des preuves prévues.

## 6. Statut de ce contrôle

- Aucun statut D1–D86 modifié.
- Aucun QPF, HAR, R, ARB ou VEF clôturé.
- Aucune permission créée ou activée.
- Aucun code, schéma, test, build, migration, déploiement ou service touché.
- Aucun GO P0/GO STOCK ni flux CNAM/mutuelle autorisé.

**Conclusion :** la cohérence des principes transversaux est satisfaisante, mais les droits d'annulation et les permissions de clôture/correction financière restent des propositions distinctes. Les arbitrages D74/D75/D77/D79/D80/D83/D85/D86 doivent être appliqués exactement dans leur périmètre, sans les étendre par analogie.
