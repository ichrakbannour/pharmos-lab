# PHARM'OS — EXT03 : addendum de réconciliation documentaire v1.1 / PO v1.3.5

**Date :** 29/11/2026  
**Base publiée :** `02_EXTENSIONS/EXT03_ORDONNANCES_PRESCRIPTEURS.md`  
**Source historique :** EXT03 v1.1 et dossier de revue conservés dans `07_SOURCES_ORIGINALES/EXPORT_SOURCES_AUDIT_PHARMOS_20261127/3_EXT03_v1.1_ET_AUDIT/AUDIT_EXT03_v1.1/`.  
**Référence de statut :** matrice PO D1–D86 v1.3.5 et décisions PO datées.  
**Statut :** addendum de correction de lecture et de traçabilité ; aucune décision D nouvelle, aucune promotion d'une proposition au statut ARBITRÉ.

## 1. Objet et règle de priorité

La copie EXT03 publiée dans `02_EXTENSIONS/` est une version abrégée de la source archivée v1.1. Le contrôle comparatif v0.63 a confirmé que certaines précisions de sécurité et d'exploitation de la source ne sont pas reprises ou sont simplifiées dans la copie.

Le présent addendum rétablit les précisions nécessaires à la lecture de la proposition, tout en respectant les statuts PO :
- la matrice PO v1.3.5 prévaut sur toutes les propositions de l'extension ;
- D37 et D40 sont arbitrées et leur formulation courante est celle des décisions PO ;
- D27–D36, D38 et D39 restent proposées selon la matrice v1.3.5 ;
- les recommandations de la source EXT03 v1.1, y compris k=5 pour D34, ne deviennent pas des décisions PO ;
- les matrices de tests sont des spécifications, non des résultats de tests exécutés.

## 2. Précisions à rétablir dans la copie publiée

### 2.1 D28 — ordonnance sans patient identifié

La proposition complète de la source v1.1 est :
- autorisation seulement si le profil de conformité du pays permet ce cas pour le type d'ordonnance concerné ;
- interdiction pour les ordonnances réglementées et renouvelables ;
- interdiction dès qu'une ligne porte un produit réglementé ou une classe imposant l'identification ;
- contrôle côté serveur, non abaissable par un paramètre local moins strict.

Le libellé court « ordonnance simple autorisée / réglementée interdite » ne suffit pas à restituer toutes ces conditions.

**Statut :** D28 reste PROPOSÉE. Les exigences réglementaires correspondantes, notamment R2, restent à confirmer par les sources compétentes.

### 2.2 D29 — ordonnance incomplète et `A_COMPLETER`

La source v1.1 distingue trois catégories :
- **A — administrative :** différable ; seule cette catégorie peut justifier le statut `A_COMPLETER` ;
- **M — médicale/pharmaceutique :** bloquante tant que l'information n'est pas établie et documentée par un professionnel habilité ;
- **R — réglementaire :** blocage absolu, sans dérogation.

Le statut `A_COMPLETER` ne peut donc pas servir à contourner une mention légale, une information médicale indispensable ou une donnée obligatoire du profil pays. Un droit `rx.override` ne lève pas un blocage M/R. Une donnée OCR non confirmée est considérée manquante.

**Statut :** D29 reste PROPOSÉE. La classification A/M/R est une proposition de sécurité à conserver dans la conception, non une décision PO supplémentaire.

### 2.3 D33 — scan de l'ordonnance

La règle proposée dans la source v1.1 est :
- scan obligatoire lorsque le profil pays applicable l'exige ;
- scan facultatif sinon ;
- la présence d'un OCR ne rend jamais le scan obligatoire à elle seule ;
- le scan ne remplace pas l'original papier tant que la valeur probante et les conditions réglementaires correspondantes ne sont pas confirmées.

La formulation « scan obligatoire pour les réglementées » ne doit pas être généralisée sans tenir compte du profil pays et des exigences applicables.

**Statut :** D33 reste PROPOSÉE ; R6 et les autres points réglementaires applicables restent ouverts.

### 2.4 D34 — confidentialité statistique et petits effectifs

La source v1.1 recommande k=5, suppression secondaire et contrôles anti-croisement afin de limiter les réidentifications par recoupement, soustraction ou requêtes répétées. La copie publiée conserve encore k=3 à plusieurs endroits et contient une mention contradictoire de k=5 comme valeur proposée.

Pour éviter toute ambiguïté :
- k=3 est une formulation historique de la proposition v1.0 ; elle ne doit pas être reprise comme recommandation courante ;
- k=5 + contrôles anti-croisement est la recommandation documentaire portée par la source v1.1 ;
- **k=5 n'est pas une décision PO arbitrée** dans la matrice v1.3.5 ;
- aucune valeur ne doit être présentée comme paramètre légal ou comme règle validée avant arbitrage et vérification réglementaire.

**Statut :** D34 reste PROPOSÉE. Le présent addendum ne tranche pas D34.

### 2.5 D39 — ordonnances hors ligne

La source v1.1 précise la proposition restrictive suivante :
- seule la première délivrance d'une ordonnance SIMPLE peut être préparée hors ligne ;
- aucune ordonnance réglementée ;
- aucun renouvellement hors ligne ;
- aucun reliquat ni reprise d'une délivrance partielle hors ligne ;
- pas d'OCR serveur hors ligne ;
- revalidation complète par le serveur au retour de la connexion, avec traitement explicite des anomalies.

Le libellé court « ordonnances simples synchronisées » est insuffisant s'il n'énonce pas ces exclusions.

**Statut :** D39 reste PROPOSÉE selon la matrice PO v1.3.5.

## 3. Éléments à préserver sans réinterprétation

### D36 — journal des accès sensibles

La proposition décrit un journal dédié, immuable et chaîné, séparé du journal général, couvrant notamment les recherches, consultations, impressions, exports et téléchargements sensibles. Cette précision est cohérente entre la source v1.1 et la copie publiée. Elle demeure une exigence de conception à prouver, pas une preuve d'implémentation.

### D37 — tiers payant / option B

La source v1.1 est antérieure à l'arbitrage INC-06 du 27/11 et ne constitue pas la référence courante. Appliquer la décision PO :
- remboursement par l'assuré et conventions privées dans le périmètre v1 ;
- aucune convention ni aucun organisme payeur actif par défaut ;
- tiers payant CNAM et mutuelles hors v1 ;
- activation CNAM future seulement après vérification officielle et validation PO distincte ;
- D45–D58 et R23–R33 conservent leurs statuts propres.

### D40 — réservation des reliquats

La proposition historique de la source v1.1 mentionne 48 heures. Elle est dépassée. Appliquer exclusivement la décision PO :
- aucune avance ;
- durée par défaut de deux jours comptables ;
- durée configurable par l'administrateur ;
- échéance notifiée ;
- aucune annulation ou confiscation silencieuse ;
- détails de la matrice PO v1.3.5 prévalant sur toute formulation antérieure.

## 4. Tests et prérequis réglementaires

La matrice de tests EXT03 v1.1 contient des scénarios pertinents, notamment :
- refus d'une ordonnance renouvelable sans patient identifié ;
- acceptation/refus d'une ordonnance simple selon le profil pays ;
- différenciation des manques A/M/R ;
- contrôle des accès nominatifs par appels API directs ;
- absence de données médicales dans les réponses non autorisées ;
- tests de confidentialité statistique et de non-réidentification.

Ces scénarios doivent être conservés comme **spécifications de tests**. Leur présence dans le dépôt ne prouve ni leur implémentation ni leur exécution. Aucun test n'a été exécuté dans le cadre du présent addendum.

Les points réglementaires R1–R22 restent soumis à leur instruction et validation selon le registre applicable. Une recommandation technique, une grille de décision ou un scénario de test ne constitue pas une source réglementaire.

## 5. Mise à jour contrôlée de la copie EXT03 — réalisée le 29/11

La révision contrôlée de `EXT03_ORDONNANCES_PRESCRIPTEURS.md` a été publiée le 29/11/2026 (commit `fee6899e20067e18ffb7d928a2fc3df7e9e69f6d`) et relue depuis la branche `main`.

Les corrections réalisées :
1. D28 : restriction par profil pays, interdiction pour les ordonnances renouvelables/réglementées et les produits/classes exigeant l'identification ; contrôle serveur non abaissable localement.
2. D29 : distinction A/M/R ; seul le manque administratif différable peut justifier `A_COMPLETER` ; M bloque jusqu'à documentation par un professionnel habilité ; R bloque sans dérogation ; OCR non confirmé considéré manquant.
3. D33 : scan obligatoire seulement lorsque le profil pays l'exige ; OCR seul ne rend pas le scan obligatoire ; le scan ne remplace pas l'original sans confirmation de sa valeur probante.
4. D34 : suppression de k=3 comme règle courante ; k=5, suppression secondaire et anti-croisement présentés uniquement comme recommandation de la source v1.1, D34 non arbitrée.
5. D39 : hors ligne limité dans la proposition à la première délivrance SIMPLE ; exclusions explicites des réglementées, renouvellements, reliquats, reprises partielles et OCR serveur hors ligne ; revalidation complète au retour réseau.
6. D36, D37 option B et D40 deux jours comptables conservés sans réinterprétation ; scénarios de tests identifiés comme spécifications et non comme résultats.
7. Référence au présent addendum conservée dans l'en-tête de la copie.

La relecture a confirmé la présence des règles mises à jour et l'absence de k=3 présenté comme seuil courant. Les statuts PO n'ont pas été modifiés : D27–D36 et D38–D39 restent proposées ; D37 et D40 restent arbitrées.

La source EXT03 v1.1 et ses pièces de revue restent inchangées dans `07_SOURCES_ORIGINALES/`. Cette mise à jour ne vaut pas validation globale d'EXT03.

## 6. Limites

Cet addendum n'autorise ni développement, ni modification de code ou de schéma, ni test applicatif, ni migration, ni build, ni déploiement, ni activation d'un flux tiers payant, ni changement DEMO/service/PM2/systemd.

PR-0 STOCK reste **NON VALIDÉ** ; la phase 2 reste **SUSPENDUE**.

---
**Fin de l'addendum EXT03.**
