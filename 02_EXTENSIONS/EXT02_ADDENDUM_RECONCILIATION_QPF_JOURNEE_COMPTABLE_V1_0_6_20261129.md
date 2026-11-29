# PHARM'OS — EXT02 : addendum de réconciliation QPF / journée comptable

**Date :** 29/11/2026  
**Base publiée :** `02_EXTENSIONS/EXT02_RH_TEAM_MANAGEMENT.md` (v1.0 du 03/11/2026).  
**Source historique :** EXT02 v1.0.6 du 10/11/2026, `docs/EXT02_RH_TEAM_MANAGEMENT_v1.0.6.md`, empreinte SHA-256 `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0` (94 301 octets, 947 lignes), identifiée et vérifiée dans l'audit v0.59.  
**Autorité :** décisions PO QPF du 10/11, décision PO gouvernance ADMIN-PHARMACIEN titulaire du 20/11, matrice PO D1–D86 v1.3.5.  
**Statut :** addendum documentaire ; aucune décision D nouvelle, aucun schéma, aucune permission nommée, aucun code ou GO technique créé.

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
4. le nom exact de la permission permettant de clôturer la journée ;
5. le détail des droits et délégations techniques associés à cette permission.

**QPF-19 reste donc OUVERT.** Le présent addendum ne crée aucune table, colonne, relation, permission ou décision D87.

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
| Permission exacte de clôture | Non spécifiée — QPF-19 ouvert |
| D17–D26 | PROPOSÉES dans la matrice PO v1.3.5 |
| Droit du travail, congés, majorations, conservation RH | Validations propres à instruire |
| R49 et validations comptables/réglementaires externes | Non closes |

Les repères `DSP-16.x`, `HAR-xx` et `QPF-xx` sont des identifiants documentaires provisoires ; ils ne créent pas de nouvelles décisions numérotées.

## 6. Consignes pour la prochaine révision contrôlée d'EXT02

1. Intégrer les règles des §2.1 à §2.3 dans les sections de caisse et de clôture, avec renvoi au présent addendum.
2. Préserver la distinction entre journée comptable, session de caisse et période comptable M20.
3. Ne pas inventer le schéma de la journée ni la permission de clôture ; maintenir QPF-19 ouvert jusqu'à spécification/arbitrage explicite.
4. Ne pas transformer les QPF en arbitrage global de D17–D26.
5. Conserver la décision PO du 20/11 sans la confondre avec l'approbation d'écarts de caisse.
6. Ne pas publier EXT02 v1.0.6 comme version courante sans réconciliation contrôlée de ses autres sections et dépendances.

## 7. Limites

Cet addendum n'autorise ni développement, ni modification de code ou de schéma, ni test applicatif, ni migration, ni build, ni déploiement, ni changement DEMO/service/PM2/systemd.

PR-0 STOCK reste **NON VALIDÉ** ; la phase 2 reste **SUSPENDUE**.

---
**Fin de l'addendum EXT02.**
