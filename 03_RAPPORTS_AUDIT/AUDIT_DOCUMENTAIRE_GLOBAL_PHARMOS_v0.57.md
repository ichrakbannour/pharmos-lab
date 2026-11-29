# PHARM'OS — Audit documentaire global v0.57

**Date :** 29/11/2026  
**Périmètre :** rapprochement ciblé des sections décisionnelles de la conception v1.2.16 avec la matrice PO v1.3.5 et la décision STOCK du 28/11 ; contrôle de l'index EXT06 après les rapports v0.52–v0.56.  
**Statut :** audit documentaire partiel ; aucune décision PO nouvelle, aucune validation technique/réglementaire et aucune autorisation de réalisation.

## 1. Résultat exécutif

La conception source v1.2.16 (23/11/2026) est plus récente que la v1.2.1 actuellement publiée dans `01_CONCEPTION`, mais elle est antérieure aux arbitrages PO des 27 et 28 novembre. Elle contient des enrichissements documentaires utiles, mais plusieurs états sont périmés ou contradictoires. Elle ne doit pas être copiée en remplacement ni présentée comme validée.

Le rapprochement confirme :
- INC-06 est marqué « tranché » dans le plan §16.2 mais l'ancien conflit D6/D37 et le statut proposé de D44 persistent au §9.3 ; la matrice PO v1.3.5 tranche l'option B et prévaut.
- Le tableau des décisions §18 conserve les compteurs historiques 16/63/5/2, puis une note D40 17/62/5/2 ; l'état courant v1.3.5 est 20/61/3/2.
- Le principe P19 et le catalogue v1.2.16 conservent « aucun taux par défaut » ; la clarification PO du 27/11 impose un préremplissage opérationnel de 7 % sur chaque produit, modifiable par le titulaire, y compris à 0 %. R44 demeure ouverte. Le rapport v0.56 traite séparément l'écart de réalisation P43.2 qui limite encore le préremplissage à deux types.
- Le flux stock v1.2.16 est générique et ne remplace pas les portes P92 du 28/11, notamment R3b/R4b/R4e, ni les contrôles serveur PERTE.
- D3 (base physiquement distincte par pharmacie) est cohérente avec la conception v1.2.16 ; ARB-01/PT-13 (choix du moteur) reste ouvert.

**Correction de classement EXT06 :** les éléments du dépôt ne permettent pas d'affirmer que `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md` est le fichier canonique. Le README `02_EXTENSIONS/README.md` désigne explicitement `EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md` comme fichier publié (v1.1), tandis que le fichier suffixé `(1)` porte v1.0 mais intègre la matrice v1.3.5 et la clarification TVA. Il existe donc une ambiguïté réelle entre l'index et un doublon non indexé. Le classement du fichier `(1)` comme « canonique » dans une analyse précédente n'était pas suffisamment fondé ; le présent rapport retire cette affirmation et laisse la désignation canonique à résoudre par vérification de provenance.

## 2. Contrôle de la conception v1.2.16

### 2.1 INC-06 / D6-D37-D44

- Source : conception v1.2.16 §9.3 et §16.2.
- Autorité : matrice PO D1–D86 v1.3.5 §8 quaterdecies, arbitrage du 27/11.
- Décision : option B ; D6, D37 et D44 arbitrées ; modèle complet préparé ; v1 limité au remboursement par l'assuré et aux conventions privées ; aucune convention active par défaut ; tiers payant CNAM/mutuelles exclu de la v1 ; aucune activation CNAM autorisée par cet arbitrage.
- Limite : D45–D58 restent proposées ; R23–R33 et les vérifications réglementaires ne sont pas closes.

Le conflit est clos au niveau de l'arbitrage du périmètre, pas au niveau de toutes les exigences du module. La conception consolidée devra corriger §9.3 et §18 sans promouvoir D45–D58.

### 2.2 D1–D86 et D40

La conception v1.2.16 §18 présente encore les états historiques 16/63/5/2 et 17/62/5/2 (après D40). La matrice PO v1.3.5 indique l'état courant : **20 arbitrées, 61 proposées, 3 à réexaminer, 2 caduques**. D3, D6, D37, D40, D44 et D72–D86 sont arbitrées. Les compteurs de la conception ne peuvent être repris comme état courant.

### 2.3 TVA : défaut opérationnel distinct du taux légal

La conception v1.2.16 §3.2 (P19) et §16.2 conservent l'absence de taux par défaut. La clarification PO du 27/11 prévaut pour le comportement fonctionnel : champ présent sur chaque fiche produit, valeur initiale 7 %, modification par produit par le titulaire, 0 % admis, historisation, taux figé sur chaque ligne de vente. R44 reste ouverte ; 7 % n'est pas présenté comme taux légal universel.

Le rapport v0.56 a déjà établi un écart distinct dans le code et le rapport P43.2 : préremplissage limité à MEDICAMENT et PARAPHARMACIE. Il s'agit d'une divergence de réalisation rapportée par les sources archivées, non d'une correction technique exécutée dans le cadre du présent audit.

### 2.4 STOCK : les portes P92 prévalent

La conception v1.2.16 §8.1 et §9.2 décrit un flux générique (mouvements, FEFO, réservations, buckets). La décision PO de réconciliation du 28/11 définit la séquence courante :
`R0 → R1 → R2 → R3 → R3b → R4a → R4b → R4c → R4d → R4e → R7a → R5 → PC-1 → R6 → G6`, G6 étant soumis à une décision PO distincte.

R3b concerne la préparation/validation des composants d'interface et parcours ; les contrôles serveur PERTE restent à R4b ; le contrôle final DP2-R1 côté service reste à R4e. PERTE est définitive, sans transition sortante ; confirmation, quantité, droits et état courant doivent être vérifiés côté serveur. Les tests navigateur/mobile ne sont pas réputés validés par des tests de composants. PR-0 reste NON VALIDÉ.

### 2.5 D3 / ARB-01

La séparation physique des bases par pharmacie décrite au §7.2 concorde avec D3. Le moteur reste non choisi (ARB-01/PT-13). D3 ne tranche ni SQLite, ni PostgreSQL, ni D1, ni le type d'instance.

## 3. EXT06 — ambiguïté de canonisation à résoudre

Contrôle direct du dossier `02_EXTENSIONS` :
- `EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md` : version 1.1 du 03/11 ; le README le désigne comme fichier publié.
- `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md` : version 1.0 du 03/11 ; son en-tête indique que la matrice PO v1.3.5 est relue et que la clarification TVA du 27/11 est intégrée au §4.5.
- `EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md` n'intègre pas dans son corps la clarification TVA du 27/11 et son README actuel renvoie à une v1.1.6 d'archive non publiée individuellement.

La présence de deux textes portant des versions différentes, dont l'un est suffixé « (1) », ne suffit pas à déterminer lequel est le fichier canonique ni l'origine de la copie. Le README et le contenu du doublon sont en contradiction sur l'état de publication.

**Traitement :**
1. ne supprimer, renommer ni écraser aucun des deux fichiers ;
2. ne qualifier aucun des deux de canonique tant que provenance, SHA-256, historique de commit et intention de publication ne sont pas réconciliés ;
3. conserver la clarification PO TVA comme source d'autorité ;
4. corriger ultérieurement le README après vérification de la provenance, sans créer une décision PO nouvelle.

## 4. Hiérarchie de référence appliquée

1. Décisions PO explicites postérieures (matrice D1–D86 v1.3.5, clarification TVA du 27/11).
2. Décision PO de réconciliation STOCK P84/P86/P87/P88/P92 du 28/11, dans son périmètre.
3. Documents canoniques confirmés par provenance et index — toute ambiguïté de fichier reste signalée.
4. Conception v1.2.16 et registres historiques, sources de détail et de traçabilité, non décisions postérieures.
5. Rapports d'audit, qui signalent les écarts sans créer d'arbitrage.

## 5. Travaux restant à conduire

1. Poursuivre la comparaison des sections 2–5, 6–7, 8–10, 13–16 et 17–20 de v1.2.16 avec les décisions PO et extensions courantes ; ce rapport ne prétend pas à l'exhaustivité ligne à ligne.
2. Réconcilier la provenance et le statut de publication des deux fichiers EXT06 avant de corriger le README.
3. Comparer les ajouts EXT02 v1.0.6 et EXT05 v1.0.7 avec les décisions PO du 17/20 novembre et les extensions publiées, sans copie aveugle.
4. Maintenir ouverts R44, R23–R33, ARB-01/PT-13 et les autres réserves réglementaires ou techniques non closes par une décision explicite.
5. Ne pas modifier le code, les migrations, les services ou l'environnement sans mandat technique explicite.

## 6. État de clôture

- Conception v1.2.16 : rapprochement ciblé réalisé ; non promue, non validée.
- INC-06 : option B prévaut ; D45–D58 et R23–R33 restent ouverts.
- TVA : règle PO 7 % pour chaque produit ; R44 ouverte ; divergence P43.2 documentée séparément en v0.56.
- STOCK : P92 prévaut ; PR-0 NON VALIDÉ.
- D3 confirmé ; ARB-01/PT-13 ouvert.
- EXT06 : doublon et index contradictoires ; canonisation non résolue.
- Aucun fichier historique réécrit ; aucune décision PO créée ; aucun code, test, build, migration, DEMO/service, nettoyage ou réparation système touché.

---
**Fin de l'audit documentaire global v0.57.**
