# PHARM'OS — EXT02 : addendum de réconciliation QPF / journée comptable

**Date :** 29/11/2026  
**Base publiée :** `02_EXTENSIONS/EXT02_RH_TEAM_MANAGEMENT.md` (v1.0 du 03/11/2026, complétée par intégration sélective §7.7 et §9.4 le 29/11/2026 ; 872 lignes, Git blob `58084f812f55bac8fb25302f051db2cb531730f0`).  
**Source historique :** EXT02 v1.0.6 du 10/11/2026, `docs/EXT02_RH_TEAM_MANAGEMENT_v1.0.6.md`, empreinte SHA-256 `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0` (94 301 octets, 947 lignes), identifiée et vérifiée dans l'audit v0.59.  
**Autorité :** décisions PO QPF du 10/11, décision PO gouvernance ADMIN-PHARMACIEN titulaire du 20/11, matrice PO D1–D86 v1.3.5.  
**Statut :** addendum documentaire ; aucune décision D nouvelle, aucun schéma, aucune permission créée ou définitivement arrêtée, aucun code ou GO technique créé.

## 1. Objet et règle de priorité

La copie EXT02 v1.0 publiée ne reprend pas toutes les précisions métier présentes dans la source v1.0.6. Le présent addendum rétablit les règles QPF du 10/11 relatives à la journée comptable et à la clôture des sessions, sans remplacer la copie historique ni promouvoir D17–D26.

La matrice PO D1–D86 v1.3.5 reste la référence des statuts. D17–D26 demeurent **PROPOSÉES**. Les décisions QPF expressément consignées restent des règles métier distinctes ; elles ne valident pas globalement le module RH.

## 2. Journée comptable et sessions de caisse — règles à préserver

### 2.1 Deux objets distincts

- La **journée comptable** est distincte des sessions de caisse.
- Plusieurs sessions appartenant à des collaborateurs différents peuvent être rattachées à une même journée comptable.
- Chaque collaborateur ouvre et clôture sa propre session.
- La clôture d'une session ne clôture pas automatiquement la journée comptable.
- Les opérations réalisées hors session doivent être rattachées explicitement à la journée comptable concernée.

### 2.2 Sélection et ouverture de la journée

- La journée comptable ouverte est proposée par défaut.
- Un autre jour comptable déjà ouvert peut être sélectionné, avec traçabilité.
- S'il n'existe aucune journée comptable ouverte, l'ADMIN de la pharmacie en ouvre une.
- La clôture définitive de la journée relève de l'autorité de l'ADMIN-PHARMACIEN titulaire, dans le cadre des permissions applicables.

### 2.3 Conditions bloquantes de clôture définitive

La journée comptable ne peut pas être définitivement clôturée tant qu'une session concernée est dans l'une des situations suivantes :

- `cash_sessions.statut` = `OUVERTE`, `SUSPENDUE` ou `EN_COMPTAGE` ;
- `cash_sessions.statut` = `A_VALIDER` ou `CONTESTEE` ;
- `cash_sessions.ecart_statut` = `A_REGULARISER`.

L'application doit identifier précisément la session bloquante, le collaborateur responsable et le motif. Aucun forçage ou contournement silencieux n'est prévu. La clôture devient possible après examen, contrôle ou régularisation avec traçabilité.

**Distinction de champs :** `A_REGULARISER` est une valeur de `cash_sessions.ecart_statut`, et non de `cash_sessions.statut`.

## 3. Ce qui demeure explicitement non spécifié — QPF-19

La source v1.0.6 ne fournit pas les éléments suivants ; ils ne doivent pas être inventés :

1. le nom de la table ou de l'entité technique représentant la journée comptable ;
2. les colonnes, clés et relations de cette entité ;
3. son éventuel lien avec `accounting_periods` de M20 ;
4. la confirmation définitive du nom et de l'attribution de la permission proposée `cash.accounting_day.close` ;
5. les modalités précises de son éventuelle délégation et les contrôles techniques associés.

La source propose `cash.accounting_day.close`, distincte de `accounting.period.close`, comme permission de clôture de la journée : elle serait réservée à l'ADMIN, non délégable par défaut mais exceptionnellement délégable à un collaborateur nommément désigné, avec modification, révocation et traçabilité. Cette proposition n'est pas une permission créée ni un choix technique arrêté. **QPF-19 / QPF-24 restent OUVERTS** sur le nom final, l'attribution et les modalités d'exercice/délégation. Le présent addendum ne crée aucune table, colonne, relation, permission ou décision D87.

## 4. Articulation avec la décision PO du 20/11

La décision PO du 20/11 sur l'ADMIN-PHARMACIEN titulaire et les collaborateurs s'applique en complément, mais ne doit pas être fusionnée avec les règles de clôture de caisse :

- l'ADMIN-PHARMACIEN titulaire conserve son autorité locale et peut corriger/annuler ses propres opérations sans approbation d'un autre utilisateur ;
- un collaborateur ne peut corriger/annuler sa propre opération que si la permission correspondante lui a été attribuée préalablement et explicitement ;
- le droit d'exécuter une opération n'emporte pas celui de la corriger ou de l'annuler ;
- cette règle ne supprime pas les contrôles de session de caisse, l'examen d'un écart ni les conditions de clôture de la journée comptable ;
- les noms et découpages des permissions de correction/annulation restent ouverts indépendamment de QPF-19.

Ne pas confondre :
- la permission de corriger ou annuler une vente ;
- la permission de contrôler ou régulariser un écart de session ;
- la permission de clôturer la journée comptable.

## 5. Statuts et validations à conserver

| Élément | Statut |
|---|---|
| Journée comptable distincte des sessions | Règle métier PO documentée |
| Sessions individuelles et multiples par journée | Règle métier documentée |
| Blocages de clôture et identification de la session | Règle métier documentée |
| Modèle de données de la journée | Non spécifié — QPF-19 ouvert |
| Permission de clôture | `cash.accounting_day.close` proposée par la source, non créée ni définitivement arrêtée ; QPF-19 / QPF-24 ouverts |
| D17–D26 | PROPOSÉES dans la matrice PO v1.3.5 |
| Droit du travail, congés, majorations, conservation RH | Validations propres à instruire |
| R49 et validations comptables/réglementaires externes | Non closes |

Les repères `DSP-16.x`, `HAR-xx` et `QPF-xx` sont des identifiants documentaires provisoires ; ils ne créent pas de nouvelles décisions numérotées.

## 6. Consignes pour la prochaine révision contrôlée d'EXT02

1. Intégration effectuée dans EXT02 §7.7 ; conserver le renvoi au présent addendum pour les détails QPF.
2. Préserver la distinction entre journée comptable, session de caisse et période comptable M20.
3. Ne pas inventer le schéma de la journée ; conserver `cash.accounting_day.close` comme nom proposé uniquement, sans le présenter comme permission créée ou définitivement arrêtée ; maintenir QPF-19 / QPF-24 ouverts.
4. Ne pas transformer les QPF en arbitrage global de D17–D26.
5. Conserver la décision PO du 20/11 sans la confondre avec l'approbation d'écarts de caisse.
6. Ne pas publier EXT02 v1.0.6 comme version courante sans réconciliation contrôlée de ses autres sections et dépendances.



## 8. Contrôles de caisse et mouvements de trésorerie — compléments PO QPF

### 8.1 Espèces, chèques et paiements par carte

- Le solde théorique des espèces est : fond initial + entrées espèces − sorties espèces.
- Le comptage physique et la saisie du montant compté sont obligatoires ; l'écart est calculé automatiquement, jamais ajusté automatiquement, toujours visible et traçable.
- Toute sortie physique d'espèces est enregistrée ; pour un paiement mixte, seule la composante espèces entre dans le solde physique.
- Les chèques et justificatifs carte sont contrôlés séparément des espèces, à chaque session, puis consolidés et contrôlés au niveau de la journée comptable. Ils ne sont jamais inclus dans le solde physique des espèces.
- Les écarts entre paiements enregistrés et justificatifs disponibles sont visibles et traçables. La méthode détaillée de contrôle n'est pas définie.

### 8.2 Dépôt d'espèces — transfert interne en deux étapes

Le retrait physique est rattaché à la journée comptable de la session pendant laquelle l'argent quitte le tiroir. L'opération bancaire conserve sa date de déclaration ; sa date comptable correspond à la date réelle d'exécution ou de confirmation du crédit. Tant que le crédit n'est pas confirmé, le dépôt reste « déclaré / en attente » et n'entre pas dans les fonds bancaires disponibles. Le retrait et le crédit sont deux étapes d'un même transfert interne de trésorerie, jamais une dépense suivie d'un revenu. Le retrait est immédiatement déduit du solde physique du tiroir.

### 8.3 Date comptable et permission proposée

- La journée suivante est normalement datée X+1 ; l'ADMIN autorisé peut modifier cette date, sans obligation d'ouvrir une journée pour chaque jour civil.
- La date comptable appartient à la journée ; les sessions qui lui sont rattachées et leurs opérations héritent de cette date.
- La date n'est modifiable que tant que la journée est ouverte ; ancienne date, nouvelle date, auteur, horodatage et motif sont conservés.
- Après clôture, aucune modification directe : la correction passe par une opération corrective distincte et liée ; une opération clôturée ou rapprochée n'est pas réécrite.
- La source propose `cash.accounting_day.close`, distincte de `accounting.period.close`. La proposition prévoit un droit ADMIN, non délégable par défaut mais exceptionnellement délégable à un collaborateur nommé ; la délégation est modifiable, révocable et tracée. Le code et les modalités restent à confirmer, et aucun droit n'est créé par cet addendum.

Ces compléments sont des règles métier documentées. R49 et les validations comptables/fiscales externes restent ouvertes ; VEF-01 à VEF-13 demeurent NON OBTENUES dans le registre historique.

## 7. Limites

Cet addendum n'autorise ni développement, ni modification de code ou de schéma, ni test applicatif, ni migration, ni build, ni déploiement, ni changement DEMO/service/PM2/systemd.

PR-0 STOCK reste **NON VALIDÉ** ; la phase 2 reste **SUSPENDUE**.

---
**Fin de l'addendum EXT02.**
