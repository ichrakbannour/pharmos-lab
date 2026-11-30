# PHARM’OS — Réconciliation documentaire EXT03 / EXT06 avec la baseline source et la matrice PO

**Date :** 30/11/2026  
**Périmètre :** audit documentaire en lecture des sources et des versions courantes du dépôt `pharmos-lab`, branche `main`.  
**Aucun code, schéma, test, build, migration, déploiement ou service n’a été exécuté ou modifié.**

## 1. Règle de lecture et limites de preuve

La source d’archive identifiée dans l’inventaire du 30/11 est une baseline historique, pas une autorité supérieure aux arbitrages PO postérieurs. Pour les décisions, la matrice `MATRICE_DECISIONS_D1_D86_v1.3.5.md` prévaut. Les extensions décrivent une proposition fonctionnelle ; elles ne transforment pas les statuts PROPOSÉE en règles validées.

L’inventaire antérieur a établi les tailles suivantes dans l’archive source : EXT03 v1.1 = 1 232 lignes ; EXT06 v1.1.6 = 1 711 lignes. Les copies du dépôt sont respectivement EXT03 = 747 lignes et EXT06 v1.1 = 1 490 lignes. **Ces écarts de longueur ne prouvent pas à eux seuls une omission fonctionnelle** : ils imposent une concordance par sections et par exigences. Le fichier d’archive n’étant pas actuellement monté dans la session de travail, les constats ci-dessous s’appuient sur les copies du dépôt, l’addendum EXT03 existant, la matrice PO v1.3.5 et les rapprochements déjà consignés dans le baseline du 30/11. Les éléments non vérifiables directement sont explicitement laissés en réserve.

## 2. EXT03 — Ordonnances et prescripteurs

Sources courantes vérifiées :
- [EXT03 courant](../02_EXTENSIONS/EXT03_ORDONNANCES_PRESCRIPTEURS.md) — blob `928b789a5094e6ba85ae7d5c2f48a1d21870d2e6`, 747 lignes.
- [Addendum de réconciliation du 29/11](../02_EXTENSIONS/EXT03_ADDENDUM_RECONCILIATION_V1_1_MATRICE_PO_V1_3_5_20261129.md) — blob `1c422a353783aaa48477c11bf94b75661065a44a`, 147 lignes.
- [Matrice PO D1–D86 v1.3.5](../04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.5.md) — blob `bd37f7aad422e27cdd20aa82a7d1733f3456994f`.

### 2.1 Concordance par section

| Source fonctionnelle / thème | Présence dans EXT03 courant ou addendum | Conclusion documentaire |
|---|---|---|
| Vision, principes et séparation ordonnance / vente | EXT03 §§1–2 | **Présent** dans la copie courante. |
| Écrans, première délivrance, reliquat, renouvellement, retour/annulation, rectification, prescripteurs, exports | EXT03 §2, W1–W6 | **Présent**. Les workflows restent une proposition fonctionnelle là où aucun arbitrage PO ne les a retenus. |
| Modèle de données patient, prescripteur, ordonnance, délivrance, analytique et confidentialité | EXT03 §3 | **Présent au niveau documentaire** ; aucune structure n’est déclarée implémentée. |
| Règles patient / prescripteur / ordonnance / substitution / états / doublons | EXT03 §4 | **Présent** ; les règles D28/D29 doivent être lues avec l’addendum et la matrice, pas isolément. |
| Permissions, impacts stock/vente/finance, rapports, tableau de bord, IA | EXT03 §§5–9 | **Présent** ; permissions et analyses proposées ne sont pas des autorisations actives. |
| Confidentialité, exigences tunisiennes, dépendances et plan/tests | EXT03 §§10–12 | **Présent comme exigences et scénarios** ; validation juridique/réglementaire et exécution des tests non acquises. |
| D28 — patient non identifié | EXT03 §2.2 + addendum §2.1 | **Rétabli avec réserve** : autorisé uniquement si le profil pays le permet ; interdit pour renouvelables, réglementés ou produits imposant l’identité ; contrôle serveur. D28 demeure PROPOSÉE dans la matrice. |
| D29 — complétude A/M/R | EXT03 §2.2 + addendum §2.2 | **Rétabli avec réserve** : A différable ; M bloque jusqu’à traitement par professionnel habilité ; R bloque sans dérogation ; OCR non confirmé = manquant. D29 demeure PROPOSÉE. |
| D33 — scan | EXT03 §2.2 + addendum §2.3 | **Rétabli** : obligatoire uniquement si profil pays l’exige ; le scan ne remplace pas l’original sans preuve juridique confirmée. D33 demeure PROPOSÉE. |
| D34 — confidentialité petits effectifs | Addendum §2.4 ; matrice D34 | **À appliquer comme proposition k=5**, avec contrôles anti-croisement ; l’ancienne valeur k=3 est remplacée. D34 demeure PROPOSÉE. |
| D36 — journal des accès sensibles | EXT03 §3 / §10 ; addendum §3 | **Présent comme conception** : journal dédié, immuable et chaîné ; pas de preuve de réalisation ni de test. D36 demeure PROPOSÉE. |
| D37 — tiers payant | EXT03 en-tête + addendum §3 + matrice D37 | **Arbitré par le PO (INC-06, 27/11)** : V1 limitée au remboursement par l’assuré et aux conventions privées ; aucune convention active par défaut ; tiers payant CNAM/mutuelles hors V1. Compatibilité future seulement, activation distincte après vérifications et décision PO. |
| D38 — posologie | EXT03 §1.2 / §13 ; matrice D38 | **Proposition non arbitrée** : facultative, chiffrée, exclue IA/rapports. Ne pas la présenter comme règle validée. |
| D39 — hors ligne | EXT03 §2 / §12 ; addendum §2.5 | **Précisé mais non arbitré** : première délivrance simple uniquement selon la proposition ; les cas réglementés restent exclus. D39 demeure PROPOSÉE. |
| D40 — réservation des reliquats | EXT03 en-tête + addendum §3 + matrice D40 | **Arbitré par le PO** : aucune avance ; durée par défaut de deux jours comptables, configurable ; échéance individuelle modifiable par personne autorisée et tracée ; notification ; aucune annulation/confiscation silencieuse. La matrice prévaut. |

### 2.2 Réserves EXT03 à conserver

1. Le fichier EXT03 courant porte encore dans son en-tête **« Version 1.0 (proposition) »**, alors que l’addendum confronte explicitement la copie à la source v1.1. Ce libellé est une **anomalie de métadonnée documentaire** ; il ne faut pas le corriger par simple renommage ou prétendre que la copie est intégralement v1.1 tant que la concordance ligne/section n’est pas achevée.
2. L’addendum du 29/11 couvre D28, D29, D33, D34, D39, D36, D37 et D40, mais ne constitue pas à lui seul une preuve que chaque paragraphe de la source v1.1 a été repris.
3. Le marqueur `TP-22` ne figure pas dans le texte courant EXT03 consulté ; la référence pertinente est dans le périmètre EXT04 / décision D44. Ne pas créer un test EXT03 fictif ni le déclarer exécuté.
4. La matrice v1.3.5 classe D37 et D40 comme ARBITRÉES ; D27–D36, D38–D39 restent PROPOSÉES (D37 étant la seule exception dans cette plage). Aucun autre statut n’est modifié par ce rapport.

## 3. EXT06 — Gouvernance, catalogue, services et finance

Sources courantes vérifiées :
- [EXT06 v1.1 courant](../02_EXTENSIONS/EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md) — blob `55a9df1df1ad997d1e86534129611d215c7325f9`, 1 490 lignes.
- [Matrice PO D1–D86 v1.3.5](../04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.5.md).

### 3.1 Concordance par section

| Source fonctionnelle | Section courante EXT06 | Conclusion documentaire |
|---|---|---|
| Architecture, principes, multi-officines | §1 | **Présent** ; multi-officines demeure une compatibilité future isolée, pas un partage des données. |
| Accueil opérationnel | §2.1 | **Présent**, mais la décision D77 de la matrice exige les permissions effectives, pas le seul rôle. |
| Gouvernance, droits, délégation, dérogation à distance | §§3.1–3.5, 5.1, 6 | **Présent** ; D72 et D74 de la source sont dépassées par les arbitrages PO. |
| Catalogue, substitutions, classification, fiscalité, lots/stock | §§3.6–3.7, 4.2–4.6, 5.3–5.4 | **Présent** ; les décisions D76 et D84 prévalent pour le compartiment de réservation et la classification. |
| Services pharmaceutiques | §3.8, §4.7, §5.5 | **Présent comme proposition** ; D78 PO réduit le périmètre à un enregistrement simple et écarte le dossier clinique/mesures structurées non demandées. R47 reste ouvert. |
| Finance, emprunts, paie importée, rapprochement | §§3.9–3.12, §4.8, §5.6–5.8 | **Présent** ; D81, D85 et D86 de la matrice prévalent. Les règles comptables et fiscales externes restent ouvertes. |
| Pré-comptabilité M20, brouillons, exceptions, immutabilité | §§3.13–3.15, §4.9, §§5.13–5.14 | **Présent** comme spécification ; D80 impose la mention « Comptabilité à titre indicatif », les écritures validées immuables et la correction par contre-passation + nouvelle écriture. Aucun test n’a été exécuté. |
| Jour d’exploitation pour annulations | §3.16, impacts et dépendances | **Présent** ; D75 arbitrée : jour calendaire par défaut, option jour d’exploitation activée explicitement, documentée et versionnée. |
| Couche métriques et rentabilité | §§4.10, 5.6 bis, 5.12 | **Présent** ; D79 impose permission dédiée `analytics.margin.read`. MT/S-MET/S-RNT sont des scénarios, pas des résultats de test. |
| Permissions | §6 | **Présent comme catalogue proposé** ; ne pas considérer les permissions comme créées dans le produit. |
| Dépendances, impacts, réglementation | §§7–9 | **Présent** ; R42–R55 restent ouverts selon le workboard. |
| Scénarios de test | §10.1–10.11 | **Présent comme spécification** ; aucune exécution démontrée par cet audit. |
| Arbitrages D72–D86 | §11 | **Présent historiquement**, mais les recommandations ne priment pas sur la matrice PO v1.3.5. |
| Plan de développement et tables | §12 | **Présent comme proposition** ; aucune autorisation de développement n’en découle. |

### 3.2 Écarts de source à arbitrages PO — à ne pas réintroduire

| Décision | Proposition EXT06 historique | Autorité courante | Traitement |
|---|---|---|---|
| D72 | Procédure de secours APEX sans compte Super Admin permanent | Matrice D72 arbitrée : Super Admin APEX permanent et immuable ; base physiquement distincte par pharmacie | **Écart résolu par PO** ; la matrice prévaut. |
| D73 | Validation à distance par administrateur avec MFA et journalisation | D73 arbitrée ; règles de MFA, confirmation, motif, empreinte, usage unique, expiration, audit ; exclusion réglementés | **Conservé et arbitré** ; validation R48 reste à confirmer pour la preuve à distance. |
| D74 | Décision immédiate par second collaborateur habilité | Matrice D74 arbitrée : uniquement si permission explicitement accordée par l’administrateur, non attribuée par défaut | **Écart résolu par PO** ; ne pas restaurer une habilitation par rôle. |
| D75 | Jour calendaire avec option jour d’exploitation | D75 arbitrée : jour calendaire par défaut ; option explicitement activée, documentée, versionnée | **Conservé et arbitré**. |
| D76 | Suppression du bucket physique RESERVE | D76 arbitrée : réservation logique distincte du stock physique | **Conservé et arbitré**. |
| D77 | Accueil selon le rôle | D77 arbitrée : accueil selon rôle **et permissions effectives** | **Précision PO obligatoire**. |
| D78 | Services avec mesures structurées/chiffrées et observations | D78 arbitrée : aucun catalogue universel ; enregistrement simple type d’opération, nom du client, date ; pas de dossier clinique ni mesures structurées non demandées | **Écart résolu par PO** ; ARB-13 reste ouvert sur l’identification du client. |
| D79 | Permission dédiée aux marges | D79 arbitrée : `analytics.margin.read`, y compris G25 | **Conservé et arbitré**. |
| D80 | Partie double M20 proposée | D80 arbitrée : M20 à titre indicatif ; écritures validées immuables ; corrections par contre-passation et nouvelle écriture | **Conservé avec libellé obligatoire**. |
| D81 | Import des montants de paie, sans moteur | D81 arbitrée | **Conservé et arbitré** ; R50 reste ouvert. |
| D82 | Réouverture avec motif, interdite après export définitif | D82 arbitrée | **Conservé et arbitré**. |
| D83 | Plan de comptes inactif avant validation d’un expert-comptable | D83 arbitrée : modèle standard indicatif, adaptable par l’administrateur, sans validation préalable obligatoire | **Écart résolu par PO** ; R46 reste ouvert. |
| D84 | Classification selon R43, à défaut APEX | D84 arbitrée : classification thérapeutique standard initiale, modifiable par l’administrateur, distincte des données réglementaires officielles | **Précision PO** ; R43 reste ouvert. |
| D85 | Rapprochement proposé puis confirmé | D85 arbitrée : confirmation humaine obligatoire ; écarts en exceptions tracées | **Conservé et arbitré**. |
| D86 | Seuil de validation des charges configurable | D86 arbitrée | **Conservé et arbitré**. |

### 3.3 Points structurants à maintenir ouverts

- La source EXT06 v1.1.6 est une baseline plus longue que la copie courante ; la différence de 221 lignes ne peut pas être qualifiée d’omission sans comparaison du texte intégral de l’archive. Les sections courantes §§1–12 couvrent les grands blocs fonctionnels identifiés, mais l’équivalence ligne à ligne n’est **pas certifiée**.
- Les tests S-GOV, S-ANN, S-CAT, S-SRV, S-FIN, S-NAV, S-ACC, S-EXC, S-MET, S-MOF et S-RNT sont des **scénarios attendus**, non des tests exécutés.
- Le choix du moteur de base de données reste non arbitré (ARB-01). Les mécanismes SQLite (triggers, FK, `RAISE(ABORT)`) restent des propositions techniques, pas une décision de moteur.
- Les exigences réglementaires et comptables liées à R42–R55 ne sont pas fermées par l’existence de la spécification EXT06.
- Les tables, permissions, événements, règles de passation et métriques décrits ne sont pas réputés créés ni opérationnels.

## 4. Conclusion consolidée

1. **EXT03 : concordance fonctionnelle partielle documentée.** Les sections principales sont présentes ; l’addendum du 29/11 rétablit les précisions identifiées. L’écart de version affichée (« 1.0 » contre source « 1.1 ») et la comparaison intégrale des 1 232 lignes restent à traiter. D37 et D40 sont les seuls arbitrages explicites identifiés dans la plage D27–D43 ; les autres règles proposées restent non arbitrées.
2. **EXT06 : concordance par grands blocs documentée, mais pas certifiée ligne à ligne.** Les 12 sections fonctionnelles et les 11 sous-ensembles de tests sont présents dans la copie courante. Les divergences D72, D74, D77, D78 et D83 sont résolues par la matrice PO ; les autres D72–D86 sont à appliquer conformément à la matrice.
3. **Aucune décision PO ne doit être écrasée par une version d’archive.** La matrice v1.3.5 prévaut ; les fichiers d’extension doivent rester des spécifications alignées, pas des sources autonomes d’arbitrage.
4. **Aucun point R n’est fermé par ce rapport.** Aucune conformité, implémentation ou réussite de test n’est affirmée.

## 5. Actions documentaires restantes

| Priorité | Action | Condition de clôture |
|---|---|---|
| P1 | Remonter le fichier ZIP source dans l’environnement de travail pour comparer intégralement EXT03 v1.1 et EXT06 v1.1.6 aux copies du dépôt | Diff textuel/sectionnel reproductible, omissions et ajouts qualifiés, hashes conservés |
| P1 | Décider si l’en-tête EXT03 doit être renommé/actualisé après concordance intégrale | Version affichée cohérente avec le contenu réellement repris, sans prétendre à une version non vérifiée |
| P2 | Vérifier les renvois EXT03 ↔ EXT04 sur TP-20/21/22 et les tests associés | Références cohérentes, aucun test déclaré exécuté sans preuve |
| P2 | Poursuivre la même réconciliation exhaustive pour EXT02 et EXT05 | Tableau source/courant/arbitrage/écart et références exactes |
| P3 | Vérifier les renvois des tables/permissions EXT06 vers le dossier principal et les extensions | Aucune permission/table proposée présentée comme déjà implémentée |

**Statut de ce livrable :** concordance documentaire structurée, avec réserves explicites ; **pas** une validation technique, réglementaire ou PO des propositions non arbitrées.
