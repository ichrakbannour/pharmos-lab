# PHARM'OS — Contrôle de cohérence des matrices de traçabilité R1–R55

**Date :** 30/11/2026. **Périmètre :** registre R1–R55 v1.2.13, quatre matrices EXT03/EXT04/EXT05/EXT06-transversal, index des rapports et tableau de pilotage courant.  
**Nature :** contrôle documentaire de couverture et de cohérence interne. Aucun contrôle juridique externe ni test applicatif n'a été exécuté.

## 1. Résultat du contrôle de couverture

| Tranche | Points attendus | Lignes retrouvées | Manquants | Doublons | Statut indiqué |
|---|---:|---:|---:|---:|---|
| EXT03 | R1–R22 (22) | 22 | 0 | 0 | Tous ouverts |
| EXT04 | R23–R33 (11) | 11 | 0 | 0 | Tous ouverts |
| EXT05 | R34–R41 (8) | 8 | 0 | 0 | Tous ouverts |
| EXT06 + transversal | R42–R55 (14) | 14 | 0 | 0 | Tous ouverts |
| **Total** | **R1–R55 (55)** | **55** | **0** | **0** | **55 ouverts** |

**Résultat documentaire :** les 55 identifiants sont présents une seule fois dans les quatre matrices ; aucun identifiant manquant, dupliqué ou hors plage n'a été détecté. Les quatre matrices sont référencées dans l'index du dossier audit et la tranche complète est signalée dans le tableau de pilotage.

## 2. Contrôle des dépendances transversales

| Dossier commun | Points rapprochés | Contrôle à préserver |
|---|---|---|
| Données de santé, sous-traitance, transferts et conservation | R1, R5, R10, R16, R20, R22, R29, R41, R50, R52, R53, R55 | Cartographier les flux SaaS/On-Prem, hébergeurs, OCR, LLM, assureurs, support, sauvegardes et fin de contrat ; une formalité ou durée ne vaut pas pour toutes les finalités. |
| Ordonnances et dispensation | R2–R9, R11, R14–R19, R34–R37 | Construire une matrice réglementaire par type d'ordonnance, catégorie de produit et opération ; distinguer retour patient, réglementé, rectification et délégation. |
| Tiers payant et remboursements | R23–R33 | R23 + R31 sont nécessaires avant toute activation CNAM ; remboursement par l'assuré (R30) distinct du tiers payant ; option B exclut CNAM/mutuelles de la V1. |
| Fiscalité, comptabilité et paiements | R26, R32, R38–R40, R44–R46, R49 | Séparer conformité fiscale, schéma comptable, contrat monétique et choix fonctionnels ; les règles PO ne valent pas avis fiscal/comptable. |
| Catalogue, référentiels et prix | R4, R31, R42, R43, R51 | Chaque référentiel doit avoir source, licence, version, date d'effet et procédure de mise à jour ; un catalogue métier ne prouve pas une source réglementaire. |
| Services pharmaceutiques | R47, R54 | D78 fixe une trace minimale et un paramétrage par l'administrateur ; cela ne confirme ni l'autorisation de chaque prestation ni sa tarification. |
| Gouvernance et accès | R37, R48, R52, R55 | Distinguer pouvoir du titulaire/ADMIN, gestion centrale SUPERADMIN et accès exceptionnel aux données ; aucune permission technique n'est créée par ce rapport. |

## 3. Concordance avec les décisions PO postérieures

- **R37** : R-4 du PO fixe le comportement produit autorisant une délégation au collaborateur sous alerte et traçabilité ; les limites légales restent à obtenir. Pas de blocage automatique réintroduit.
- **R44** : la clarification PO (champ TVA par produit, 7 % prérempli, titulaire modifiable y compris à 0 %, taux historisé) est intégrée ; elle ne confirme pas le taux légal applicable à chaque catégorie.
- **R47/R54** : D78 autorise la configuration des services et une trace minimale ; elle ne valide pas les prestations.
- **R48** : titulaire/ADMIN et SUPERADMIN restent deux responsabilités à distinguer ; ARB-11 demeure ouvert.
- **R52** : SUPERADMIN gère les accès sans droit d'accès libre aux données métier ; accès exceptionnel autorisé, limité et journalisé.
- **R23/R30/R31** : option B maintient CNAM/mutuelles hors V1 ; ne pas confondre remboursement par l'assuré et tiers payant.
- **R46** : D80/D83 préservent la pré-comptabilité indicative et le plan standard modifiable ; acceptabilité légale/comptable des exports reste à établir.

Aucun de ces rapprochements n'a été transformé en clôture de point R.

## 4. Limite majeure : la traçabilité n'est pas encore le dossier de preuves

Les quatre matrices décrivent **quelle preuve rechercher, auprès de qui et pour quelle dépendance**. Elles ne démontrent pas que les textes, conventions, autorisations ou avis ont déjà été collectés et vérifiés.

En conséquence :
- aucun point R n'est clos ;
- aucune autorisation INPDP, DPM, Ordre, CNAM ou fiscale n'est réputée obtenue ;
- aucun taux, seuil, durée de conservation ou règle de remboursement n'est confirmé par le présent contrôle ;
- PD-06 « Sources juridiques » reste **OUVERT** ;
- les preuves doivent être conservées avec référence exacte, article/annexe, version, date d'effet, source institutionnelle et champ d'application.

## 5. Étape suivante recommandée

Passer de la cartographie à un **dossier de sources officielles priorisé**, sans tenter de traiter 55 questions simultanément :

1. Priorité bloquante données de santé / SaaS / hébergement : R1, R5, R10, R16, R20, puis R52/R53/R55.
2. Priorité bloquante prescription et dispensation : R2–R7, R14–R19 et R34–R37.
3. Priorité catalogue et fiscalité produit : R42–R44/R51.
4. Priorité comptabilité, paiements et tiers payant futur : R23–R33, R38–R40, R45–R50.
5. Les sujets explicitement futurs (R11, R12, R13, R22, R33) restent documentés mais ne doivent pas retarder artificiellement la V1 s'ils ne sont pas activés.

Cette priorisation est un ordre de collecte documentaire, pas un GO de mise en production ni une modification de la roadmap technique.

**Conclusion : contrôle de couverture R1–R55 réussi au niveau documentaire.** Les 55 points restent ouverts ; PD-06 reste ouvert ; aucune validation externe ou technique n'est acquise.
