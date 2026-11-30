# PHARM'OS — Complément de couverture EXT03 v1.1 : sections 14 à 19

**Date :** 30/11/2026  
**Sources comparées :**
- Source EXT03 v1.1 archivée : `07_SOURCES_ORIGINALES/EXPORT_SOURCES_AUDIT_PHARMOS_20261127/3_EXT03_v1.1_ET_AUDIT/AUDIT_EXT03_v1.1/EXT03_ORDONNANCES_PRESCRIPTEURS_v1.1.md` — 1 233 lignes.
- Copie de consultation : `02_EXTENSIONS/EXT03_ORDONNANCES_PRESCRIPTEURS.md` — 749 lignes.
- Référence de statut : `04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.6.md` (candidate sur la branche).
- Pièces de revue associées : rapport d'audit EXT03, grille D27–D40, modifications de conception v1.2, matrice de dépendances, matrice de tests et points réglementaires.

**Nature :** contrôle documentaire ciblé de couverture, sans fusion de texte, sans modification de statut PO, sans code, schéma, test, migration ou GO.

## 1. Résultat exécutif

La source EXT03 v1.1 comporte six sections supplémentaires (§14 à §19) qui ne sont pas reproduites comme sections autonomes dans la copie de consultation actuelle. Plusieurs principes sont déjà évoqués ailleurs dans la copie — confidentialité, journaux, délivrances, contrôles, tests — mais ces mentions ne restituent pas à elles seules les garanties détaillées de la source.

Le présent contrôle distingue :
- **absent comme bloc détaillé** : aucun équivalent structuré n'a été retrouvé dans la copie ;
- **partiel / dispersé** : certains principes existent, mais les mécanismes et critères de la source ne sont pas tous repris ;
- **spécification historique** : le texte source reste une proposition de conception, non une autorisation d'implémenter.

La copie actuelle demeure une copie de consultation réconciliée, pas une reproduction intégrale de la v1.1. La source archivée et ses pièces d'audit doivent être conservées.

## 2. Couverture des sections §14–§19

| Source v1.1 | Couverture dans la copie actuelle | Éléments à préserver dans une future révision contrôlée |
|---|---|---|
| **§14 — OCR** | **Partiel très limité.** La copie mentionne l'OCR dans quelques passages, mais ne reprend pas le workflow détaillé de capture, extraction, confirmation humaine, seuils de confiance, interdiction d'acceptation groupée pour certains champs, gestion des erreurs et indisponibilité du service. | L'OCR reste une aide à la saisie, jamais un validateur médical/réglementaire. Confirmation humaine champ par champ selon criticité ; aucune création automatique de patient/prescripteur ; aucun LLM généraliste ; image originale protégée ; fonctionnement manuel possible sans OCR. |
| **§15 — Soldes, reliquats et renouvellements** | **Partiel.** Les délivrances et reliquats sont présents dans la copie, mais le registre immuable `prescription_adjustments`, les contre-écritures, la distinction neutralisation/abandon, les formules de solde par occurrence et le cache reconstructible ne sont pas restitués dans leur ensemble. | Aucun solde éditable ; sources de vérité séparées ; délivrances liées aux transactions de vente/annulation/retour ; régularisations motivées et traçables ; projections reconstructibles. Ne pas créer de compteur manuel. |
| **§16 — Médicaments réglementés** | **Partiel / à rapprocher avec EXT05.** La copie renvoie aux contrôles et au registre réglementé, mais le séquencement complet des contrôles et la réconciliation quotidienne décrits par la source ne sont pas reproduits comme bloc cohérent. | Contrôles serveur sur tous les chemins de validation ; registre réglementé cohérent avec les événements de vente, annulation et retour ; réconciliation quotidienne et traitement explicite des anomalies. Les obligations applicables restent subordonnées aux validations réglementaires R concernées. |
| **§17 — Audit des modifications** | **Partiel.** La copie contient déjà `sensitive_access_log`, `audit_log` et `prescriber_history`, mais ne reprend pas toute la spécification de contenu des traces, la couverture exhaustive des événements et l'interdiction de suppression physique. | Identité de l'acteur, horodatage, objet, action, motif, avant/après ou empreinte, corrélation ; traçabilité des consultations sensibles, modifications, rectifications, exports et fusions ; pas de suppression physique des traces. |
| **§18 — Confidentialité renforcée** | **Partiel.** La copie mentionne agrégation, seuil de petits effectifs, accès restreint et protection de l'IA. Les protections combinées contre la réidentification (suppression secondaire, contrôles anti-croisement, journalisation des requêtes et limites de filtres) ne sont pas toutes consolidées dans un seul ensemble. | Les protections doivent être cumulatives : seuil de petits effectifs, suppression secondaire, prévention des requêtes croisées/différentielles, contrôle des exports et journal des requêtes. Les données individuelles, scans et identifiants patients ne sont jamais transmis au LLM externe. |
| **§19 — Atomicité et intégration** | **Partiel.** La copie contient des exigences générales de validation et des tests d'atomicité/idempotence, mais ne restitue pas les scénarios d'intégration S01–S14 ni l'ensemble des comportements de perte de connexion, reprise et cohérence transactionnelle. | Transaction atomique couvrant vente, stock, délivrance, registre réglementé et journal ; idempotence ; résultat déterministe en cas de perte de connexion ; aucun état partiel ; scénarios d'intégration à conserver comme spécifications de tests, non comme preuves d'exécution. |

## 3. Statuts PO : ne pas réactiver les propositions historiques

La source v1.1 est datée du 03/11/2026 et précède les arbitrages et clarifications ultérieurs. Ses recommandations ne deviennent pas des règles par leur présence dans l'archive.

- **D41 — moteur OCR : PROPOSÉE** dans la matrice candidate v1.3.6. La description historique (APEX ou appareil, LLM généraliste exclu) ne vaut pas choix technique autorisé.
- **D42 — effet d'un retour sur le droit à délivrance : PROPOSÉE**. La neutralisation et la restitution décrites par la source restent une proposition, à lire avec EXT05 et la matrice PO courante.
- **D43 — délai de complétion A_COMPLETER : PROPOSÉE**. Les sept jours et le blocage ultérieur restent une proposition, pas une règle activée.
- **D37 / D40 :** appliquer exclusivement les clarifications et arbitrages PO postérieurs consignés dans la matrice et les addenda courants. Ne pas réintroduire les formulations historiques de la source v1.1.
- **D28, D29, D33, D34, D39 :** conserver leur statut courant dans la matrice candidate ; les recommandations v1.1 (profil pays, classes A/M/R, seuil k=5, restrictions hors ligne) ne sont pas des arbitrages supplémentaires.
- **R1–R22 :** aucun point réglementaire n'est fermé par cette comparaison.

Aucun statut D1–D86 n'est modifié par le présent rapport.

## 4. Éléments à conserver dans le dossier documentaire

1. La source EXT03 v1.1 et ses six pièces compagnons restent conservées dans `07_SOURCES_ORIGINALES/`.
2. L'audit ciblé antérieur `AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.63.md` conserve sa valeur pour les écarts D28/D29/D33/D34/D39 et les clarifications D37/D40.
3. L'addendum `EXT03_ADDENDUM_RECONCILIATION_V1_1_MATRICE_PO_V1_3_5_20261129.md` reste le pont de lecture des arbitrages et précisions déjà réconciliés.
4. Le présent rapport complète ces documents sur la couverture structurelle des sections 14–19 ; il ne remplace ni la source ni l'addendum.
5. Toute reprise future des sections manquantes devra être une nouvelle version explicitement identifiée de la copie de consultation, avec table de correspondance et historique des changements. Ne pas écraser la source ni renommer automatiquement la copie actuelle en v1.1.

## 5. Conséquences et limites

- Aucune section n'est copiée automatiquement dans EXT03.
- Aucun moteur OCR, registre, endpoint, schéma, permission ou workflow n'est choisi ou activé.
- Aucun test n'est exécuté ; les scénarios S01–S14 restent des spécifications.
- Aucune conclusion de conformité réglementaire n'est tirée.
- Aucun changement de périmètre V1, aucun GO P0/GO STOCK et aucune autorisation technique ne résulte de ce contrôle.

**Conclusion :** l'écart de couverture EXT03 est désormais explicité pour les sections 14 à 19. Les mécanismes de sécurité et d'intégrité les plus importants doivent être préservés lors d'une future révision, mais leurs formulations historiques ne peuvent pas être promues sans contrôle de la matrice PO et des validations réglementaires.
