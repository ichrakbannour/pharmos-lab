# PHARM’OS — Contrôle transversal des permissions EXT02 / EXT05 / EXT06

**Date :** 30/11/2026  
**Références :** EXT02 courant, EXT05 courant, EXT06 v1.1 courant, matrice PO D1–D86 v1.3.5.  
**Nature :** contrôle documentaire ; aucun droit, code de permission, rôle ou paramètre n’a été créé, modifié ou activé.

## 1. Résultat exécutif

Le modèle transversal est globalement cohérent sur les principes suivants :
- calcul serveur des droits effectifs ;
- rôle, octroi individuel et délégation comme sources distinctes ;
- habilitations, qualifications, statut, présence, portée et plafonds comme conditions cumulatives ;
- permissions réservées à un octroi individuel exclues des attributions par rôle ;
- gestion des délégations et overrides par l’administrateur unique de l’officine ;
- validation à distance D73 réservée à l’administrateur actif, sans substitution par délégation ou override ;
- isolation stricte des permissions et délégations par officine.

**Une ambiguïté documentaire importante subsiste dans EXT05 §5.2** : son tableau « Matrice par rôle (valeurs par défaut, configurables par pharmacie et par collaborateur) » affiche des coches pour plusieurs permissions de correction/annulation, alors que le texte immédiatement voisin précise que les codes et leur portée restent des propositions non arbitrées et que le collaborateur ne peut corriger/annuler sa propre opération que si la permission correspondante lui a été explicitement préattribuée. Le tableau ne doit donc pas être interprété comme une attribution active ou approuvée.

## 2. Concordance par composant

| Composant | EXT02 | EXT05 | EXT06 / matrice PO | Verdict |
|---|---|---|---|---|
| Moteur de droits effectifs | §1.2 : rôle OU override individuel OU délégation valide, avec conditions cumulatives | §5.3 : même logique, avec plafonds et périmètre | EXT06 §5.1 ajoute licence et coupure de module avant l’évaluation de l’action | **Cohérent** : EXT06 complète l’ordre d’évaluation sans contredire le principe EXT02 |
| Octroi individuel | `permission_overrides`, jamais déduit d’une affectation ou d’un rôle | §5.3 : octroi/retrait nominatif, motivé et tracé | EXT06 §4.1/GV2 : création/modification/révocation par l’administrateur | **Cohérent** |
| Délégation temporaire | Régie par l’extension concernée | §5.3 : bornée, date de fin, plafonds, périmètre, pas de sous-délégation | EXT06 GV2/GV4/GV5/GV6 : administrateur seul, opérations explicites, révocation et audit | **Cohérent sous réserve** des paramètres et codes encore non arbitrés |
| Réintégration stock | Conditions d’habilitation et droits effectifs | §5.1/§5.2/§5.3 : `stock.return.decide` octroi individuel explicite | D74 arbitrée : aucun droit par défaut ; octroi explicite par l’administrateur | **Cohérent et arbitré** ; aucun héritage de rôle |
| Gestion des délégations | Moteur effectif générique | `delegation.manage` réservé à l’ADMIN, code/modalités à confirmer | D72/GV2 : administrateur unique de l’officine | **Cohérent** ; le code final reste à confirmer |
| Dérogation/validation à distance | Contrôles supplémentaires requis | Workflow de demande et de décision décrit | D73/GV13 : administrateur actif seul, MFA, confirmation, motif, empreinte, usage unique et expiration ; pas de substitution | **Cohérent et arbitré**, avec R48 encore ouvert pour la preuve réglementaire |
| Correction/annulation de vente | Le catalogue RH générique ne finalise pas les codes | §5.1 propose `sale.void.request/execute/approve` et autres codes ; §5.2 affiche une matrice par rôle | Décision PO du 20/11 reprise dans EXT05 : titulaire sur ses propres opérations ; collaborateur uniquement avec permission préattribuée explicitement ; pas d’approbation systématique | **Ambiguïté d’affichage dans EXT05 §5.2**, détaillée ci-dessous |
| Correction financière clôturée | Non spécifiée par EXT02 | §4.9.5/§5.1 : `finance.operations.correct` proposée | Aucun arbitrage de création/activation constaté dans la matrice | **Proposition non créée** ; portée et plafonds à arbitrer |
| Clôture de journée comptable | §7.7 : `cash.accounting_day.close` proposée | Hors catalogue de correction EXT05 | QPF-19/QPF-24 ouverts ; aucune permission créée | **Proposition non créée** |
| Accueil / interface | Moteur de droits effectifs | — | D77 arbitrée : rôle ET permissions effectives | **Cohérent et arbitré** |

## 3. Ambiguïté EXT05 §5.2 — matrice par rôle

La section §5.2 présente une matrice de permissions par rôle avec les intitulés « Titulaire », « Adjoint », « Préparateur », « Caissier », etc. Plusieurs lignes portent des coches ou des niveaux d’accès pour `sale.void.execute`, `sale.void.approve`, `sale.return.execute` et `refund.execute`.

Or :
1. EXT05 en tête précise que D59, D60, D62–D65 et D67–D71 restent proposées ;
2. EXT05 §5.1 indique explicitement que les codes `sale.void.request`, `sale.void.execute` et `sale.void.approve`, leur portée « propres/autrui », leur durée et leurs plafonds ne sont pas arbitrés ;
3. le texte PO du 20/11 impose un octroi préalable et explicite au collaborateur pour corriger/annuler sa propre opération ;
4. D74 confirme, pour `stock.return.decide`, qu’un droit réservé à l’octroi individuel ne peut être attribué par rôle.

**Lecture sûre à retenir :** la matrice §5.2 est une proposition de conception illustrative, pas une matrice d’autorisations actives, pas une décision PO et pas une configuration par défaut à importer. Les coches ne peuvent pas être utilisées pour créer des entrées `role_permissions`.

**Action documentaire recommandée :** lors de la prochaine révision contrôlée d’EXT05, renommer le titre du tableau en « Matrice indicative proposée — non arbitrée et non activée » et ajouter une note immédiatement au-dessus indiquant que les coches ne constituent aucune attribution réelle. Ne pas modifier les codes, rôles ou droits avant arbitrage PO.

## 4. Points non arbitrés à ne pas inventer

- Codes finaux, portée soi/autrui, durée et plafonds des permissions de vente/retour/remboursement.
- Permission finale et périmètre de `delegation.manage`.
- Création et périmètre de `finance.operations.correct`.
- Création et périmètre de `cash.accounting_day.close`.
- Délégabilité de chaque permission autre que les interdictions déjà explicitement arbitrées.
- Correspondance des libellés de rôles (titulaire, adjoint, préparateur, caissier, comptable, auditeur) avec les comptes et qualifications réels.
- Application réglementaire de D73 et statut de R48.

## 5. Consignes de priorité

1. La matrice PO v1.3.5 et les décisions PO postérieures priment sur les tableaux historiques ou indicatifs des extensions.
2. D72/D73/D74/D75/D77 priment pour gouvernance, validation à distance, réintégration, journée d’annulation et interface.
3. Une permission décrite dans une extension n’est pas réputée créée, testée ou activée.
4. Une permission proposée ne peut être transformée en attribution par rôle par simple lecture d’une matrice illustrative.
5. Les permissions proposées `finance.operations.correct` et `cash.accounting_day.close` restent non créées.

## 6. Statut

- **Cohérence générale :** satisfaisante sur les principes du moteur de droits et de gouvernance.
- **Réserve documentaire :** EXT05 §5.2 doit être clarifiée avant toute reprise technique.
- **Arbitrage PO requis :** aucun nouvel arbitrage demandé à ce stade ; l’action recommandée est une clarification éditoriale qui ne change pas les droits.
- **Statuts :** aucun D, R, ARB, QPF, HAR ou VEF modifié.
- **Technique :** aucun code, schéma, test, build, migration, déploiement ou service touché.

**Fin du contrôle transversal des permissions.**
