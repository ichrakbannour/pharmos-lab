# Croisement des dépendances des actions — P0, PT-13, ARB-01 et Lot 0

**Date : 30/11/2026**  
**Périmètre :** plan directeur PHARM'OS v1.3.2, registre d'actions v1.3.2 et tableau de pilotage documentaire courant du 30/11/2026. Contrôle documentaire uniquement.

## 1. Conclusion

Le chemin de dépendances défini par le plan directeur est globalement cohérent avec le registre. Il reste toutefois plusieurs prérequis de gouvernance non satisfaits et une ambiguïté de répartition des rôles dans l'approbation des protocoles. **Aucune action examinée ne peut être déclarée réalisée sur la seule base de sa présence dans le plan.**

Le GO P0 demeure **NON AUTORISÉ**. Les prototypes PT-01 à PT-13 restent des spécifications sans preuve d'exécution. ARB-01, le choix du moteur, reste ouvert.

## 2. Chaîne critique et état documentaire

| Étape | Action(s) | Dépendance / condition | État relevé |
|---|---|---|---|
| Ouverture P0 | A-PRO-01 | C-01 : autorisation écrite du propriétaire, périmètre et prototypes explicitement listés | Ouverte ; C-01 non remplie |
| Choix du séquencement | A-PRO-02 | C-02 : décision écrite S1, S2 ou S3 | Ouverte ; aucun scénario retenu |
| Attribution des rôles P0 | A-PRO-20 | Désignation nominative des approbateur, relecteur, responsable qualité, architecte et responsable sécurité | Ouverte ; aucune attribution nominative établie |
| Protocoles | A-TEC-02 | A-PRO-20 ; C-04 ; protocoles approuvés avant toute exécution | Bloquée par A-PRO-20 ; aucune exécution autorisée |
| Moteurs candidats | A-PRO-05 → A-TEC-01 | C-03 ; nécessaire pour G2, G3 et PT-13 ; sous S1, condition supplémentaire d'ouverture | A-PRO-05 ouverte ; liste non fixée |
| PT-13 | A-PRO-22, A-TEC-13 | A-PRO-01, A-PRO-22, A-PRO-05, A-TEC-02 et prototypes principaux selon RÉF-4 | Aucun rapport ni résultat ; inscription écrite non confirmée dans le registre |
| Avis juridique | A-JUR-01 | R10/R1 ; avis conditionnel pour la clôture documentaire de PT-13, obligatoire avant ARB-01 | Ouverte ; VEF-01 à VEF-13 non obtenues |
| ARB-01 | A-PRO-15 | Après J-C/PT-13 et avis R10 (A-JUR-01), avec A-PRO-05 | Bloquée ; moteur non choisi |
| Validation architecture | A-PRO-21 | Après J-C, ARB-01, INC-27, dossier A-TEC-17 et politique de clés A-SEC-01 | Bloquée ; aucune validation écrite |
| Lot 0 | J-E | J-D, rapports PT-01 à PT-13 dont PT-07, et autres prérequis du plan | Non ouvert ; aucun GO |

## 3. Ambiguïté à lever avant A-PRO-20 / A-TEC-02

Le plan et le registre utilisent plusieurs désignations proches :
- C-04 demande un protocole signé par **l'approbateur et le relecteur** ;
- A-PRO-20 demande de désigner nominativement l'**approbateur des protocoles**, le **relecteur (second intervenant, CA-5)**, le **responsable qualité**, l'**architecte** et le **responsable sécurité** ;
- A-TEC-02 nomme comme rôles attendus **l'architecte et le responsable qualité**, et exige une approbation écrite (CA-1) ;
- le plan §13 décrit l'architecte comme responsable des protocoles et le responsable qualité comme approbateur conjoint.

Ces formulations ne précisent pas complètement si le responsable qualité est l'approbateur, le relecteur, ou un co-approbateur ; elles ne précisent pas non plus si l'architecte peut être l'auteur du protocole tout en participant à son approbation. La séparation attendue entre rédaction, approbation et relecture doit être explicite, en cohérence avec CA-1 et CA-5.

**Recommandation documentaire :** avant de clore A-PRO-20, établir un tableau nominatif avec, pour chaque personne, un rôle unique ou des cumuls explicitement justifiés, la fonction exercée (rédaction / approbation / relecture / contrôle qualité), les limites de responsabilité et la preuve d'acceptation. Le PO reste seul responsable de la désignation. Cette recommandation ne désigne personne à sa place et n'autorise aucun protocole.

## 4. Distinctions de dépendances à préserver

1. **A-PRO-24 n'est pas un prérequis d'ouverture P0.** Cette action P2 concerne les autres rôles de gouvernance et dépend d'A-PRO-20. Ne pas la confondre avec A-PRO-20, qui est P0-BLOQUANT.
2. **A-PRO-05 est P0-PARALLÈLE**, sauf scénario S1 où elle devient condition d'ouverture ; sous S2/S3, elle bloque G2, G3 et PT-13, mais pas G1 (PT-08, PT-12).
3. **A-JUR-01 ne bloque pas l'ouverture P0 ni la clôture documentaire de PT-13.** L'avis peut être indiqué « non renseigné » avec motif dans PT-13. Il reste toutefois obligatoire pour arbitrer ARB-01.
4. **ARB-08 / PT-07 ne bloque pas la clôture documentaire de PT-13.** Le critère « fonctionnement local » peut être déclaré « non mesuré » avec motif. Le rapport PT-07 reste exigé avant le Lot 0.
5. **A-DOC-01 dépend d'A-PRO-02.** Elle aligne les documents sur le scénario une fois celui-ci choisi ; elle ne doit pas être présentée comme une condition supplémentaire indépendante d'ouverture P0.
6. **A-DOC-10 est une action documentaire P1, pas une action technique.** Son livrable est un schéma documentaire par lot, sans fichier SQL. Son blocage actuel n'est pas un motif pour retarder l'ouverture P0.

## 5. Actions de suivi proposées

| Réf. | Suivi | Responsable attendu | État |
|---|---|---|---|
| ACT-01 | Maintenir A-PRO-01 et A-PRO-02 ouvertes jusqu'à décision écrite du PO | PO | Arbitrage requis |
| ACT-02 | Compléter A-PRO-20 avec la séparation rédaction / approbation / relecture / contrôle qualité et attribution nominative | PO | Non attribué |
| ACT-03 | Maintenir A-TEC-02 bloquée jusqu'à A-PRO-20 et approbation de chaque protocole | Architecte / qualité après désignation | Bloquée |
| ACT-04 | Préserver le séquencement A-PRO-05 → A-TEC-01 → A-TEC-02 pour les prototypes dépendants du moteur | PO / architecte après désignation | Non démarré |
| ACT-05 | Conserver A-JUR-01 comme dépendance obligatoire d'ARB-01, mais non comme condition d'ouverture P0 | Juriste / PO | Avis non obtenu |
| ACT-06 | Ne pas transformer PT-13, PT-07, ARB-01 ou A-PRO-21 en résultats ou décisions sans leurs preuves et validations écrites | Pilotage documentaire | Règle de contrôle |

## 6. Limites

- Les statuts d'actions sont repris du registre v1.3.2 et du tableau de pilotage du 30/11 ; ce contrôle n'a pas exécuté les actions.
- Le plan directeur v1.3.2 est une baseline documentaire datée du 04/11 ; les décisions PO postérieures priment sur ses formulations historiques lorsqu'elles portent sur le même sujet.
- Aucun statut D, R, ARB, PT, QPF, HAR ou VEF n'est modifié.
- Aucun prototype, test, build, migration, déploiement, accès DEMO ou service système n'a été exécuté ou modifié.
- Aucun moteur, scénario P0, rôle nominatif, permission ou GO n'est choisi ou autorisé par ce rapport.

**Verdict :** chemin de dépendances utilisable pour le pilotage documentaire, sous réserve de lever l'ambiguïté de séparation des rôles avant toute approbation de protocole. Les blocages actuels sont explicites ; aucun n'est levé par ce contrôle.
