# Plan de corrections documentaires contrôlées — registre d'actions et matrice PO

**Date : 30/11/2026**  
**Dépôt :** `ichrakbannour/pharmos-lab`  
**Branche de travail :** `audit/remediation-documentaire-20261130`  
**Base :** branche `main` au moment de la création de cette branche.  
**Nature :** proposition de patch documentaire — une candidate de matrice v1.3.6 est préparée sur cette branche ; aucun document maître de `main` n'est modifié.

## 1. Objet

Préparer la réconciliation de trois reliquats documentaires établis par les rapports d'audit du 30/11/2026, sans créer de décision PO, sans fermer de réserve réglementaire et sans modifier le périmètre produit.

La présente branche est isolée de `main`. Elle sert à préparer et contrôler les corrections avant toute intégration.

## 2. Sources courantes vérifiées

- Matrice PO publiée : `04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.5.md`, blob SHA `bd37f7aad422e27cdd20aa82a7d1733f3456994f`.
- Cartographie A-PRO : `03_RAPPORTS_AUDIT/CARTOGRAPHIE_ACTIONS_PO_APRO01_APRO24_ETAT_COURANT_20261130.md`, blob SHA `8509ce36a0c9fb6844b472daad87cd0e09ddff2b`.
- Addendum compteur A-PRO-18 : `03_RAPPORTS_AUDIT/ADDENDUM_COMPTEUR_APRO18_DECISIONS_NON_ARBITREES_20261130.md`, blob SHA `785febab053c7b9e664909d623d373b3e935254e`.
- Addendum incohérence ARB-03 : `03_RAPPORTS_AUDIT/ADDENDUM_INCOHERENCE_ARB03_CONTROLE_MATRICE_PO_V1_3_5_20261130.md`, blob SHA `2a1691ea9f07914480919a9569c41adf0c35e75e`.
- Tableau de pilotage courant : `03_RAPPORTS_AUDIT/TABLEAU_PILOTAGE_DOCUMENTAIRE_COURANT_PHARMOS_20261130.md`, blob SHA `4bbea1eae0a503629c5f57607c8456d743d937e5`.

La matrice v1.3.5 confirme dans son en-tête : 20 décisions arbitrées, 61 proposées, 3 à réexaminer, 2 caduques. Son §8 quaterdecies indique que l'arbitrage INC-06 est clos côté périmètre, tandis que les vérifications R23–R33 restent à instruire.

## 3. Patch proposé

### PATCH-01 — A-PRO-12 / INC-06 dans le registre d'actions

**Constat :** la cartographie courante indique que l'arbitrage du périmètre A-PRO-12 a été rendu le 27/11/2026 par l'option B sur INC-06 (D6, D37, D44). Le registre historique conserve une formulation ouverte qui n'est plus exacte si elle est lue comme une demande d'arbitrage à rendre.

**Correction proposée :**
- conserver l'identifiant A-PRO-12 et son historique ;
- remplacer son état courant par une mention du type : « Arbitrage de périmètre rendu le 27/11/2026 — INC-06 / option B ; reliquat documentaire à réconcilier » ;
- préciser que CNAM/mutuelles en tiers payant sont hors V1 ;
- maintenir explicitement R23–R33 ouverts pour les preuves réglementaires et conventionnelles ;
- ne pas déclarer les points R clos et ne pas autoriser de flux CNAM.

**Contrôle préalable obligatoire :** identifier le chemin exact et la version du registre maître dans le dépôt avant de préparer son remplacement. La présente proposition ne présume pas le chemin du fichier maître.

### PATCH-02 — A-PRO-18 / compteur historique

**Constat :** le texte historique mentionne 70 décisions non arbitrées ; l'archive v1.3.11 ajoute une annotation à 69 après D40 ; la matrice PO courante v1.3.5 indique 20 / 61 / 3 / 2.

**Correction proposée :**
- supprimer le compteur figé « 70 » de la formulation opérationnelle ;
- utiliser la formulation « décisions proposées ou à réexaminer, à traiter par lot selon leurs prérequis » ;
- si un compteur est utile, citer la photographie de la matrice v1.3.5 : 20 arbitrées, 61 proposées, 3 à réexaminer, 2 caduques ;
- indiquer que 64 décisions actives (61 + 3) sont à examiner selon les lots, et que les deux caduques ne sont pas à re-arbitrer ;
- maintenir A-PRO-18 ouverte : cette correction ne clôt pas l'action.

**Interdiction d'interprétation :** les 64 décisions actives ne constituent pas un blocage global de P0.

### PATCH-03 — §9.1 de la matrice PO v1.3.5 / ARB-03

**Constat :** le §8 quaterdecies enregistre la clôture de l'arbitrage de périmètre INC-06 ; le §9.1 conserve ARB-03 dans une liste d'arbitrages ouverts.

**Correction proposée pour une future version contrôlée :**
- conserver la trace historique de la formulation précédente ;
- retirer ARB-03 de la liste des arbitrages encore attendus ;
- inscrire explicitement : « ARB-03 supersédé pour son périmètre par INC-06 / option B du 27/11/2026 » ;
- conserver ARB-01 et ARB-04 à ARB-14 selon leurs états propres ;
- rappeler que R23–R33 restent ouverts et ne sont pas clos par l'arbitrage PO.

**Versionnement :** ne pas modifier silencieusement le fichier v1.3.5. Toute correction doit produire une nouvelle version de matrice avec historique, diff ciblé, compteurs revérifiés et conservation intacte de v1.3.5.

## 4. Séquence de réalisation proposée

1. Identifier et relire le registre maître exact et sa version courante dans le dépôt.
2. Préparer une nouvelle version du registre avec PATCH-01 et PATCH-02, en conservant l'historique.
3. Préparer une nouvelle version de la matrice avec PATCH-03, sans modifier les statuts D1–D86.
4. Mettre à jour les index et liens uniquement après validation des deux nouveaux fichiers.
5. Contrôler le diff, les liens locaux, les compteurs, les références croisées et la conservation des fichiers historiques.
6. Présenter les changements dans une PR distincte, sans fusion automatique.

## 5. Garde-fous

- Aucun arbitrage PO nouveau n'est créé ou supposé.
- Aucun statut D1–D86, R1–R55, ARB, PT, QPF, HAR ou VEF n'est changé par ce plan.
- R23–R33 restent ouverts ; aucune validation CNAM/conventionnelle n'est présumée.
- Aucune autorisation de P0, de prototype, de test, de build, de migration, de déploiement ou d'intervention DEMO/service n'est créée.
- PR-0 STOCK reste NON VALIDÉ ; phase 2 reste SUSPENDUE.
- Aucun document maître de `main` n'a été remplacé.

## 6. État de cette livraison

**Livré :**
- plan de patch documentaire contrôlé, publié sur la branche dédiée ;
- candidate `04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.6.md`, dérivée de la v1.3.5 ;
- correction ciblée du seul contrôle §9.1 : ARB-03 n'est plus listé parmi les arbitrages ouverts ;
- historique de version et README `04_DECISIONS_PO/README.md` mis à jour sur la branche ;
- vérification de relecture de la candidate : compteurs 20/61/3/2 inchangés, D1–D86 inchangés, R23–R33 toujours ouverts.

**Non effectué :** aucune modification de `main`, aucun remplacement du registre maître, aucune fusion de PR.

**Registre localisé et candidate préparée :** le chemin exact publié est `03_RAPPORTS_AUDIT/REGISTRE_ACTIONS_PHARMOS_v1.3.2.md`. La candidate `REGISTRE_ACTIONS_PHARMOS_v1.3.3.md` est créée sur la branche de travail. A-PRO-12 est clôturée uniquement pour l'arbitrage du périmètre INC-06 / option B du 27/11 ; les preuves réglementaires R23–R33 restent ouvertes. A-PRO-18 reste ouverte ; le suivi courant porte sur 64 décisions actives (61 proposées + 3 à réexaminer), par lot, avec D61/D66 exclues car caduques.

**Contrôle de cohérence :** le référentiel commun RÉF-1 à RÉF-10 est conservé sans modification dans la candidate du registre. La matrice candidate v1.3.6 corrige uniquement le contrôle §9.1, sans modifier les statuts D1–D86 ni les compteurs. Les deux candidates sont indexées dans leurs README respectifs sur la branche.

**Prochaine action :** contrôle comparatif complet des candidates, des blocs communs, des identifiants, des liens et des diffs ; compléter ensuite la PR brouillon. Aucune fusion n'est automatique.
