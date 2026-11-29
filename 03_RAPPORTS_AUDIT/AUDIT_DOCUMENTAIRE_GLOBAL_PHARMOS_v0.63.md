# Audit documentaire global PHARM'OS — v0.63

**Date : 29/11/2026**  
**Périmètre :** comparaison de la source archivée EXT03 v1.1 avec la copie publiée `02_EXTENSIONS/EXT03_ORDONNANCES_PRESCRIPTEURS.md`, en tenant compte de la matrice PO D1–D86 v1.3.5 et des décisions postérieures sur D37/D40.  
**Nature :** audit documentaire en lecture des sources et écriture du seul rapport/index. Aucun code, schéma, test, build, migration, DEMO ou service modifié.

## 1. Sources exactes comparées

| Source | Chemin | SHA Git blob | Taille / lignes |
|---|---|---|---|
| Archive EXT03 v1.1 | `07_SOURCES_ORIGINALES/EXPORT_SOURCES_AUDIT_PHARMOS_20261127/3_EXT03_v1.1_ET_AUDIT/AUDIT_EXT03_v1.1/EXT03_ORDONNANCES_PRESCRIPTEURS_v1.1.md` | `85d9884d1d802e6b890f1571984f4c41f60c5244` | 107 433 octets / 1 233 lignes |
| Copie publiée | `02_EXTENSIONS/EXT03_ORDONNANCES_PRESCRIPTEURS.md` | `fcb1743918ccd6230436f59d084915b1a94c8b07` | 745 lignes |

Le dépôt contient également les six pièces de revue associées à EXT03 v1.1 : rapport d'audit, grille D27–D40, modifications de conception, matrice de dépendances, matrice de tests et points réglementaires. Leur présence permet de confirmer les précisions de la source sans les confondre avec des arbitrages PO.

La copie publiée n'est pas une copie intégrale de la source v1.1 : elle est plus courte de 488 lignes et ne reprend pas plusieurs développements, notamment les classifications détaillées, les scénarios de tests, les garde-fous de confidentialité et les dépendances. Aucune suppression de la source archivée n'est recommandée.

## 2. Écarts métier et sécurité confirmés

| Sujet | Source archivée v1.1 | Copie publiée actuelle | Évaluation selon PO v1.3.5 |
|---|---|---|---|
| D28 — patient non identifié | Seulement si le profil pays l'autorise ; jamais pour une ordonnance réglementée ou renouvelable ; produit réglementé → identité obligatoire (§4.1 et grille D28) | Résumé « ordonnance simple autorisée / réglementée interdite à confirmer R2 » ; la règle renouvelable et le contrôle de profil pays ne sont pas explicités partout | D28 reste PROPOSÉE. La source est une proposition plus complète, pas un arbitrage PO |
| D29 — ordonnance incomplète | Classification A/M/R ; seul A administratif est différable ; M médical/pharmaceutique et R réglementaire bloquants ; `rx.override` ne lève pas un blocage (§4.8) | Ancienne formulation générale `A_COMPLETER` avec exception réglementée ; la classification A/M/R n'est pas reprise dans le corps publié | D29 reste PROPOSÉE. Écart de sécurité documentaire important |
| D33 — scan | Scan obligatoire si profil pays l'exige ; facultatif sinon ; OCR ne rend pas le scan obligatoire ; scan ne remplace pas l'original (§4.8 et grille D33) | Présenté comme obligatoire pour les réglementées, facultatif sinon ; dépendance explicite au profil pays incomplète | D33 reste PROPOSÉE ; R6/R16 restent à valider |
| D34 — petits effectifs | k=5, suppression secondaire et contrôles anti-croisement ; journal des requêtes (§18, grille D34 et matrice tests) | Le corps publié conserve k=3 ; une phrase ultérieure mentionne k=5 comme valeur révisée proposée ; le tableau D34 en fin de fichier conserve aussi k=3 | D34 reste PROPOSÉE. La copie contient une contradiction interne ; ne pas présenter k=5 comme décision PO |
| D36 — journal sensible | Table dédiée, immuable et chaînée | Table dédiée immuable et chaînée reprise | Cohérent au niveau de la proposition |
| D39 — hors ligne | Première délivrance SIMPLE uniquement, sans renouvellement ni reliquat, sans OCR serveur ; revalidation complète au retour | Résumé plus court : ordonnances simples synchronisées et contrôlées au retour | D39 reste PROPOSÉE ; la copie perd les exclusions de renouvellement/reliquat |
| D37 — tiers payant | Source historique v1.1 : report du tiers payant et compatibilité réservée | Copie publiée : option B, remboursement par l'assuré et conventions privées en v1 ; CNAM/mutuelles hors v1 | La copie actuelle est plus récente sur ce point et conforme à l'arbitrage PO du 27/11 |
| D40 — réservation | Source v1.1 : proposition historique de réservation 48 h | Copie publiée : décision PO sans avance, deux jours comptables par défaut, configurable, détails de la matrice v1.3.5 prévalant | La décision PO ultérieure prévaut intégralement ; ne pas réintroduire 48 h |

## 3. Confirmation par les pièces d'audit associées

- Le rapport d'audit EXT03 v1.1 identifie comme risques élevés la confusion entre manques administratifs et obligations légales, l'absence de garde sur les ordonnances renouvelables sans patient et la réidentification statistique liée au seul seuil k=3. Il recommande les classes A/M/R et k=5 avec contrôles anti-croisement.
- La grille D27–D40 v1.1 formule D28 (profil pays, jamais réglementée/renouvelable), D29 (A/M/R), D33 (profil pays) et D34 (k=5 + anti-croisement) comme orientations proposées à soumettre au PO. Les cases de décision de la grille sont non signées/non cochées ; cette pièce n'est pas une preuve d'arbitrage.
- La matrice de tests v1.1 contient notamment le cas F-PAT-03 (ordonnance renouvelable sans patient → refus), les tests de complétude A/M/R, les contrôles d'accès directs et les protections de confidentialité. Il s'agit de spécifications de tests, pas de tests exécutés.
- Le document de modifications v1.2 indique explicitement que la liste est proposée et non appliquée ; son contenu ne doit pas être interprété comme une validation de la conception principale.
- Les points réglementaires R1–R21 de la pièce EXT03 restent à instruire selon leur portée ; l'existence d'une matrice ou d'un test ne constitue pas une validation réglementaire.

## 4. Décisions PO : séparation stricte des statuts

La matrice PO v1.3.5 reste la seule référence de statut pour D1–D86 :
- D37 est ARBITRÉE via INC-06 option B ;
- D40 est ARBITRÉE selon la règle des deux jours comptables, sans avance, avec les modalités détaillées de la matrice ;
- D27–D36, D38 et D39 restent proposées selon la matrice courante ; la source EXT03 v1.1 ne peut pas les promouvoir ;
- R1–R22 restent soumis aux validations réglementaires et documentaires correspondantes.

Les propositions plus strictes de la source v1.1 peuvent servir de base à une réconciliation éditoriale, mais pas de règle décidée. En particulier, le k=5 ne doit pas être décrit comme « arbitré » tant que le PO n'a pas tranché D34.

## 5. Action documentaire recommandée

Ne pas remplacer la copie publiée par la source archivée brute : elle contient des propositions historiques D37/D40 désormais dépassées et d'autres règles non arbitrées. Ne pas supprimer ni déplacer la source.

Créer une révision éditoriale contrôlée de la copie EXT03, ou un addendum de réconciliation, qui :
1. rétablit explicitement les garde-fous D28 (profil pays, réglementées et renouvelables) ;
2. expose la classification A/M/R de D29 et l'impossibilité de contourner M/R ;
3. conditionne D33 au profil pays et rappelle que le scan ne remplace pas l'original ;
4. supprime la contradiction k=3/k=5 en présentant k=5 comme proposition de la source v1.1, D34 restant non arbitrée ;
5. explicite toutes les restrictions D39 hors ligne ;
6. conserve les tests v1.1 comme scénarios spécifiés, jamais comme preuves exécutées ;
7. conserve les formulations PO actuelles de D37 et D40, sans reprendre les règles historiques de la source v1.1.

Cette révision n'autorise aucun développement ni exécution de tests. Les versions originales doivent rester accessibles et identifiées comme historiques.

## 6. État de clôture

| Sujet | État |
|---|---|
| Source EXT03 v1.1 retrouvée dans le dépôt | Confirmé |
| Six pièces d'audit associées retrouvées | Confirmé |
| Comparaison de provenance v1.1 / copie publiée | Effectuée sur les fichiers exacts |
| D28 / D29 / D33 / D34 / D39 | Écarts documentaires confirmés |
| D36 | Cohérence de principe |
| D37 / D40 | Copie actuelle postérieure conforme aux décisions PO |
| Tests EXT03 | Spécifiés dans la source ; aucune exécution démontrée par ces pièces |
| R1–R22 | À instruire selon leurs statuts |
| PR-0 STOCK | NON VALIDÉ ; hors périmètre de cet audit |

**Conclusion :** la copie publiée EXT03 est une version abrégée et partiellement réconciliée, non une intégration complète de la source v1.1. Elle conserve des règles anciennes ou incomplètes sur D28, D29, D33, D34 et D39. La source v1.1 est utile pour restaurer les détails, mais son contenu reste une proposition et ses règles historiques D37/D40 sont dépassées par les décisions PO postérieures. Une révision documentaire contrôlée est nécessaire ; aucun statut D n'est modifié et aucun GO technique n'en découle.
