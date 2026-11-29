# Addendum — comparaison détaillée des sources EXT02 v1.0.6 et EXT05 v1.0.7 avec les copies publiées

**Date :** 29/11/2026  
**Périmètre :** comparaison documentaire des deux sources originales de l'archive complète avec les fichiers actuels de `02_EXTENSIONS`.  
**Aucune modification fonctionnelle, aucun développement et aucun test exécuté.**

## 1. Sources contrôlées

| Extension | Source archive | SHA-256 source | Lignes source | Copie GitHub actuelle | Lignes copie |
|---|---|---|---:|---|---:|
| EXT02 | `docs/EXT02_RH_TEAM_MANAGEMENT_v1.0.6.md` | `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0` | 947 | `02_EXTENSIONS/EXT02_RH_TEAM_MANAGEMENT.md` | 805 |
| EXT05 | `docs/EXT05_ANNULATIONS_RETOURS_DELEGATIONS_v1.0.7.md` | `8463d88484ca3dd9787236bd27aacfe6aea06fbb05c55ffabc66fb2cce577e96` | 917 | `02_EXTENSIONS/EXT05_ANNULATIONS_RETOURS_DELEGATIONS.md` | 826 |

Les copies publiées sont des versions condensées, non des reproductions octet pour octet. Les écarts de longueur ne prouvent pas à eux seuls une perte de règle : la comparaison porte sur les sections, annotations de décisions, conditions métier et réserves identifiables.

## 2. EXT02 — écarts importants à conserver dans la traçabilité

La copie GitHub conserve l'ossature fonctionnelle des treize sections et les sous-sections principales. En revanche, elle ne reprend pas plusieurs annotations de décisions PO présentes dans la source v1.0.6, principalement dans le chapitre 7 « Caisses nominatives ». Ces annotations ne doivent pas être confondues avec de simples propositions de conception.

### 2.1 Journée comptable et sessions de caisse — décisions métier à répercuter dans la documentation courante

La source v1.0.6 reprend les arbitrages PO du 10/11/2026 :

- La journée comptable est distincte des sessions de caisse ; une journée peut contenir plusieurs sessions de collaborateurs différents.
- Chaque collaborateur ouvre et clôture sa propre session ; clôturer une session ne clôture pas automatiquement la journée.
- Les sessions sont rattachées à une journée comptable ; les opérations hors session doivent être rattachées explicitement à cette journée.
- La clôture définitive est bloquée si une session concernée est ouverte, suspendue ou en comptage.
- Elle est également bloquée si une session est `A_VALIDER` ou `CONTESTEE`, ou si son `ecart_statut` vaut `A_REGULARISER`. Le système doit identifier la session, le collaborateur responsable et le motif ; aucun forçage silencieux.
- `A_REGULARISER` reste une valeur de `cash_sessions.ecart_statut`, et non un statut de session.
- La journée comptable est une entité métier indépendante des sessions, avec identifiant, date comptable, statut `OUVERTE`/`CLOTUREE` et horodatages. La source ne fournit toutefois aucun nom de table ou de colonne : ne pas en inventer.
- La date comptable appartient à la journée ; les sessions qui lui sont rattachées et leurs opérations héritent de cette date. La modification de date par l'ADMIN autorisé doit conserver ancienne date, nouvelle date, auteur, horodatage et motif ; après clôture, aucune réécriture directe.

**Point toujours ouvert : QPF-19.** La source indique expressément que le droit nommé autorisant la clôture de la journée et son attribution restent à préciser. Le nom `cash.accounting_day.close` apparaît comme proposition dans les annotations, pas comme permission déjà créée ou arbitrée dans le catalogue. Une délégation exceptionnelle à un collaborateur nommément désigné est évoquée dans les décisions résiduelles ; les modalités techniques et le nom de permission ne doivent pas être inventés. Le registre et les rapports antérieurs maintiennent QPF-19 ouvert.

### 2.2 Écarts de caisse `A_REGULARISER`

La source v1.0.6 ajoute des garanties absentes de la copie condensée :

- La session contenant un écart `A_REGULARISER` bloque la clôture définitive de la journée jusqu'à régularisation et enregistrement traçable de sa résolution.
- L'ADMIN conserve le droit de régularisation et peut le déléguer à un collaborateur nommément désigné ; la délégation peut être limitée à certains types d'écarts et doit rester contrôlable et révocable.
- La trace minimale doit conserver la nature et le motif de l'écart, le montant constaté et régularisé, le mode de régularisation, la référence d'origine, l'identité de l'exécutant, la date/heure, le résultat et, lorsque nécessaire, le justificatif.
- L'opération d'origine et son historique sont conservés ; aucune modification ou suppression silencieuse d'une régularisation exécutée.

La source précise aussi que le droit exact, les types d'écarts et la structure technique de cette traçabilité restent à préciser. **Aucune nouvelle permission, table ou colonne n'est donc créée par cet addendum.**

### 2.3 Solde théorique et moyens de paiement

Les annotations QPF de la source détaillent les règles métier sur les espèces, les dépôts, les paiements mixtes et la distinction chiffre d'affaires/trésorerie. La formule générale du §7.3 est conservée, mais les modalités de contrôle des chèques et paiements par carte restent partiellement ouvertes (notamment HAR-37). Ne pas transformer ces annotations en validation comptable ou fiscale : les VEF-01 à VEF-13 sont indiquées comme non obtenues dans la source.

### 2.4 Alertes RH et PHARM'OS CONTROL & AUDIT

La source inclut les décisions PO E, F et I du 10/11 :

- Niveaux d'alerte `CRITIQUE`, `ÉLEVÉ`, `INFORMATION`, avec explication, source, date, priorité et action recommandée ; seuils quantitatifs configurables par l'ADMIN.
- Cycle d'alerte historisé : nouvelle, prise en charge, analyse, résolue, clôturée ; commentaires, responsable, justificatifs et dates conservés ; clôture motivée ; réouverture sans perte d'historique.
- Prise en charge par un collaborateur autorisé ; clôture par le pharmacien responsable dans son périmètre ; ADMIN habilité à clôturer toutes les alertes ; alerte critique avec validation finale prévue.
- Accès aux rapports selon les périmètres et permissions attribués.

La source liste explicitement les questions encore non tranchées : définition/périmètre du « pharmacien responsable », articulation des audiences d'alertes avec les textes antérieurs, seuils numériques, permissions nommées et homonymie de « Clôturée ». Ces points ne sont pas clos par leur seule présence dans la source.

### 2.5 Statut des décisions D17–D26

Les D17–D26 de la source restent des propositions de conception. La copie courante et la matrice PO v1.3.5 prévalent pour les statuts. Aucun de ces points n'est arbitré par le présent addendum.

## 3. EXT05 — éléments de la source à ne pas réactiver automatiquement

La source v1.0.7 conserve les workflows détaillés A à F, les modèles d'opérations correctives, les règles de transaction tout-ou-rien, l'idempotence, la séparation des tâches, les contrôles de réintégration, les permissions, les tests spécifiés et la traçabilité comptable/stock. La copie actuelle conserve l'ossature de ces onze sections, sous une forme condensée.

### 3.1 Décisions historiques et statut actuel

- D61 est caduque et remplacée par la règle de jour calendaire portée par D75 ; ne pas réintroduire une fenêtre de 15/30 minutes.
- D66 est caduque ; ne pas réactiver une attribution de gestion des délégations au titulaire + adjoint.
- D74 prévaut : `stock.return.decide` n'est pas attribuée par défaut ; la réintégration exige l'octroi individuel explicite du pharmacien-administrateur. Aucun héritage automatique par rôle, habilitation ou délégation générique.
- D75 prévaut : l'annulation avant remise suit le jour calendaire, dans le cadre des droits et plafonds applicables.
- La décision PO du 20/11 prévaut sur les anciens circuits d'approbation : le titulaire ADMIN peut corriger/annuler ses propres opérations ; un collaborateur ne peut le faire pour ses propres opérations que si le droit correspondant lui a été préattribué explicitement. Une opération autorisée s'exécute immédiatement, sans approbation systématique transaction par transaction. Aucun droit ADMIN n'est hérité par le remplaçant.
- Les noms définitifs des permissions, leur portée « soi/autrui », leurs plafonds, leur durée et la distinction entre correction et annulation restent ouverts là où ils ne sont pas explicitement arbitrés. Ne pas créer de D87 ni de permissions par déduction.

### 3.2 Détails de délégation et contrôles

La source décrit notamment : droit détenu par le délégant, interdiction de sous-délégation, date de fin obligatoire, confirmation PIN/MFA, révocation immédiate, invalidation des caches, journal d'utilisation, rapport mensuel, séparation des tâches et primauté des limites du profil pays. Ces règles constituent un modèle de conception à confronter aux arbitrages plus récents ; elles ne valent pas preuve d'implémentation.

La source conserve également des propositions de validations supplémentaires (annulation après remise, retour au-delà du plafond, retour sans ticket, restitution du droit à délivrance, réglementés, remboursement espèces d'une vente carte, etc.). Elles ne doivent pas être lues comme une exigence d'approbation systématique : la décision PO du 20/11 et les permissions effectivement préattribuées prévalent.

### 3.3 Tests et plan de développement

Les scénarios AN/RE/DR/DB/AU/HL et les lots 5d/7b/10/11/13 sont des **spécifications et propositions de séquencement**, pas des tests exécutés ni une autorisation de développement. Les prérequis réglementaires R34, R37, R38 et R40 demeurent ouverts selon le registre. Le tiers payant CNAM/mutuelles reste exclu de la V1 selon l'arbitrage INC-06 option B ; la présence de régularisations d'organismes dans la source historique ne les rend pas actives en V1.

## 4. Hiérarchie documentaire appliquée

Pour les décisions et statuts actuels, appliquer l'ordre suivant :

1. Arbitrages PO et matrice maître v1.3.5, complétés par les clarifications PO datées ultérieures (dont la décision du 20/11 et INC-06 option B du 27/11).
2. Addenda de réconciliation explicitement publiés dans le dépôt.
3. Copies EXT02/EXT05 publiées, comme versions condensées de consultation.
4. Sources archivées v1.0.6/v1.0.7, utiles pour retrouver le détail et l'historique, mais non prioritaires sur les arbitrages postérieurs.

**Conclusion :** la comparaison met en évidence des annotations métier PO détaillées omises de la copie EXT02, notamment sur la journée comptable, les sessions et les alertes RH. Pour EXT05, les détails historiques restent utiles mais plusieurs formulations sont dépassées par D74/D75 et la décision PO du 20/11. Cet addendum sert de pont de traçabilité ; il ne remplace ni la matrice PO ni les fichiers principaux et n'autorise aucun travail technique.


## 5. Intégration sélective dans la copie EXT02 (29/11/2026)

À la suite de la comparaison, les règles métier PO absentes de la copie condensée ont été intégrées au document principal `EXT02_RH_TEAM_MANAGEMENT.md` :

- **§7.7** : journée comptable distincte des sessions ; sessions multiples par journée ; blocages de clôture ; traitement et traçabilité des écarts `A_REGULARISER` ; délégation nominative et révocable de la régularisation ; règle du solde physique des espèces et limites QPF-19 / HAR-37.
- **§9.4** : niveaux d'alertes E, cycle de vie F, prise en charge/clôture, accès I et points non tranchés.

La copie EXT02 courante fait désormais **872 lignes**, Git blob `58084f812f55bac8fb25302f051db2cb531730f0`. Les ajouts sont une intégration de décisions PO déjà présentes dans la source v1.0.6 ; ils ne créent aucune décision D, permission, table ou colonne. D17–D26 restent proposées. QPF-19 et les questions d'alertes non tranchées restent ouvertes.



## 6. Intégration sélective dans la copie EXT05 (29/11/2026)

La copie principale `EXT05_ANNULATIONS_RETOURS_DELEGATIONS.md` a été complétée par :

- **§4.9.1** : remboursement au moyen d'origine pour une vente hors stock payée mais non livrée en cas de rupture fournisseur ; règle limitée à ce scénario, autres cas ouverts.
- **§4.9.2** : aucune modification silencieuse d'une opération financière clôturée ou rapprochée ; correction liée, motivée, datée et attribuée ; origine conservée.
- **§4.9.3** : aucune confiscation automatique d'avance ; examen humain explicite en cas d'annulation client ou de non-retrait ; traçabilité.
- **§4.9.4** : contrôle des paiements sur les montants affectés, plafond du cumul affecté, rendu distinct en espèces.
- **§4.9.5** et catalogue §5.1 : permission proposée `finance.operations.correct`, distincte de `sale.void.*` et de la modification ordinaire ; octroi nominatif/délégable prévu dans la source, mais code non créé et périmètre/plafonds à préciser.
- **§4.8** : indicateurs de contrôle issus de la décision G (annulations, corrections, régularisations, délégations et opérations sous délégation) ; un volume élevé n'est pas une faute.

La décision PO du 20/11 demeure prioritaire pour l'exécution des opérations propres : droit correspondant préattribué explicitement au collaborateur ; aucune approbation transactionnelle systématique. D61/D66 restent caduques ; D74/D75 prévalent. Les points HAR-33/HAR-34, QPF-21/QPF-24, R38/R40 et VEF-13 restent ouverts selon leur portée.

La copie EXT05 courante compte désormais **864 lignes**, Git blob `6ae0446582516cac499268e2e391ceddcfed2de2`. Les ajouts n'autorisent ni implémentation ni test ; D59–D71 ne sont pas globalement arbitrées.

