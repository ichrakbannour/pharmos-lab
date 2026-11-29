# PHARM'OS — Addendum de réconciliation EXT04 / option B / matrice PO v1.3.5

**Date :** 29/11/2026  
**Portée :** clarification documentaire de l'extension EXT04 publiée, sans réécriture du fichier historique.  
**Autorité :** matrice PO D1–D86 v1.3.5 et arbitrage INC-06 / option B du 27/11/2026.  
**Statut :** addendum de lecture et de signalétique ; aucune décision D nouvelle, aucun code, schéma, test, build, migration ou mise en service autorisé.

## 1. Hiérarchie et périmètre obligatoire

La matrice PO v1.3.5 et les décisions PO datées prévalent sur les propositions EXT04.

### V1 — périmètre métier retenu

1. **Remboursement par l'assuré** : le patient règle le prix intégral ; la pharmacie remet les justificatifs applicables ; aucune créance organisme n'est créée.
2. **Conventions privées** : possibilité de concevoir le support des conventions privées, sous réserve d'un contrat/source applicable et de validations explicites ; aucune convention n'est active par défaut.
3. **Référentiel d'organismes** : une fiche d'organisme n'active ni convention, ni couverture, ni règle, ni mode de prise en charge.
4. Le statut de proposition de l'extension demeure applicable : l'arbitrage du périmètre métier ne vaut pas autorisation de développement, de migration, de déploiement ou de mise en service.

### Hors V1 — désactivé

Le tiers payant CNAM **et mutuelles** est exclu de la V1. Sont donc hors périmètre activable en V1 :
- prise en charge directe par la CNAM ou une mutuelle ;
- tiers payant partagé / cascade obligatoire et complémentaire ;
- calcul et encaissement de parts organismes au comptoir ;
- naissance et gestion de créances de tiers payant, bordereaux de transmission, décomptes, règlements et lettrage liés à ces créances ;
- activation d'une convention CNAM ou mutuelle par simple paramétrage local.

Une convention privée ne doit pas être assimilée à une convention CNAM ou mutuelle. La présence d'un mode générique dans le modèle de données ou les diagrammes ne l'active pas.

### Futur conditionnel — CNAM

Toute activation ultérieure du tiers payant CNAM exige cumulativement :
1. vérification des textes, conventions, avenants et modalités officielles effectivement applicables à la date visée ;
2. clôture des vérifications réglementaires pertinentes ;
3. validation explicite et distincte du PO ;
4. autorisation technique distincte, avec périmètre et environnement définis.

Aucune annonce, source de presse, ancienne convention, valeur de démonstration ou paramètre de configuration ne remplace ces conditions.

## 2. Lecture à appliquer aux sections EXT04

| Emplacement EXT04 | Lecture correcte après option B |
|---|---|
| §1.1–1.3, architecture et modes | Modèle générique de compatibilité future. Les modes `TIERS_PAYANT` et `TIERS_PAYANT_PARTAGE` sont désactivés en V1. `REMBOURSEMENT_ASSURE` est le mode de remboursement du patient, sans créance pharmacie. |
| §2.1–2.2, écrans T1–T14 et panneau de caisse | Maquettes illustratives de cible complète. Les écrans, colonnes et contrôles qui proposent une part CNAM/mutuelle ou une cascade ne sont pas des parcours V1 activables. T14 relève du périmètre V1, sous réserve de R30 et des sources applicables. |
| §2.3–2.5, W1–W3 | Les workflows génériques de paramétrage, couverture et tiers payant décrivent une cible future. Aucun workflow ne doit permettre d'activer en V1 un tiers payant CNAM/mutuelle. |
| §2.6 et workflows de remboursement par l'assuré | Périmètre V1 de conception, sans présumer les formulaires, pièces, délais ou obligations : R24, R25 et R30 restent à instruire. |
| §3, tables et relations | Schéma conceptuel proposé uniquement. Les tables de créances, bordereaux, décomptes et règlements de tiers payant ne constituent ni schéma validé ni migration autorisée. Leur présence ne doit pas créer de créance en V1. |
| §4, moteur, calculs et cycle de créance | Les calculs de parts organismes et cycles de créance appartiennent à la cible future désactivée. En remboursement par l'assuré, la part patient est intégrale et aucune créance organisme n'est créée. |
| §5, permissions | Les permissions propres au tiers payant ne sont pas à exposer comme droits opérationnels V1. D57 (rôle dédié) reste une proposition, pas un rôle approuvé. |
| §6–7, dépendances et comptabilité | Les effets comptables du tiers payant sont futurs et inactifs. Ne pas créer de tiers organisme, de créance ou de flux comptable tiers payant sur la seule base de ce document. |
| §8, exigences R23–R33 | Tous les points réglementaires demeurent ouverts selon leur portée. R23 conditionne toute activation CNAM ; R24/R25/R26/R29/R30 notamment ne sont pas réputés validés. |
| §9, tests TP-01 à TP-42 | Spécifications de tests, non exécutées. TP-22 est le scénario directement pertinent au remboursement par l'assuré ; TP-20/21 et TP-42 décrivent des garanties de suspension/refus ou de compatibilité. Les tests de calcul, créances, bordereaux, décomptes et règlements de tiers payant ne prouvent pas leur activation en V1. |
| §10, décisions D44–D58 | D44 seule est arbitrée sur option B. D45–D58 restent proposées ; les recommandations dans le tableau ne valent pas arbitrages. |
| §11, lots de développement | Le lot 7b « Tiers payant » est une cible future, non autorisée et non activable en V1. Les autres ajouts de lots restent des propositions à réconcilier avec le plan général et les autorisations PO. |

## 3. Statuts des décisions et exigences

- **D6, D37 et D44** : arbitrages PO tels que consignés dans la matrice v1.3.5 ; pour EXT04, D44 fixe l'option B et le périmètre ci-dessus.
- **D45–D58** : PROPOSÉES / NON ARBITRÉES. Leur détail technique ne les rend pas applicables.
- **R23–R33** : points réglementaires à instruire ; aucune validation externe n'est acquise.
- **Tests TP-01 à TP-42** : cas de conception ; aucun résultat PASS ne peut en être déduit.

En particulier, les formulations de §11 qui présentent certains choix comme « prérequis bloquants » ou recommandent une valeur ne doivent pas être interprétées comme une approbation PO de D46, D48, D53 ou d'une autre décision D45–D58.

## 4. Précisions à ne pas perdre

1. Aucune convention n'est active par défaut, y compris les conventions privées.
2. Le catalogue des organismes ne vaut pas activation d'une relation contractuelle.
3. Une règle de prise en charge ne peut être active sans source applicable et validation requise ; cette règle de conception ne suffit toutefois pas à autoriser le tiers payant CNAM/mutuelle en V1.
4. Le remboursement par l'assuré ne crée pas de créance pour la pharmacie.
5. Les valeurs d'exemple et maquettes sont fictives ; elles ne sont ni des taux ni des modalités réglementaires.
6. L'option B n'autorise aucun développement ou déploiement.

## 5. Provenance et limite

La source EXT04 v1.0 a été retrouvée dans l'archive complète `PHARMOS_SOURCE_EXPORT_20261127(1).zip` : 78 637 octets, 847 lignes, SHA-256 `eb1993be0b5ccc1c7dd21bdf8ac11f83cdbde2b62972e0484ca7f067451846fe`. La copie GitHub publiée fait 84 294 octets et 855 lignes (Git blob `07fa87bd0a35d53411b4aff3300740bbe7fc8a53`) ; elle est enrichie après l'arbitrage option B et n'est pas identique octet pour octet à la source. La présente réconciliation porte sur la copie GitHub publiée et les décisions PO courantes. Voir l'[addendum de provenance complet EXT02–EXT06 / R1–R55](ADDENDUM_PROVENANCE_RECONCILIATION_SOURCES_EXT02_EXT04_EXT05_EXT06_20261129.md) pour l'identité de l'archive et la correction du constat v0.65.

---
**Fin de l'addendum EXT04.**
