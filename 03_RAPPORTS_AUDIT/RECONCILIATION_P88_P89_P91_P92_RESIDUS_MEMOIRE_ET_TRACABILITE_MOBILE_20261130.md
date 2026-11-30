# PHARM'OS — Réconciliation P88 / P89 / P91 / P92 : mémoire, résidu et traçabilité mobile

**Date :** 30/11/2026  
**Périmètre :** revue documentaire des rapports P88, P89, P91, des pièces P92-STOCK-27NOV et de la décision PO de réconciliation du 28/11/2026.  
**Nature :** synthèse expurgée et contrôle de cohérence. Aucune intervention sur l'hôte, aucun accès au contenu du résidu, aucun test ou réalisation technique.

## 1. Résumé exécutif

La chronologie confirme quatre faits essentiels :

1. **P88** : tentative de test interrompue ; un seul fichier a commencé, aucun n'a terminé, aucun verdict n'a été produit. Un résidu temporaire a été signalé ; son contenu n'a pas été inspecté.
2. **P89** : le diagnostic mémoire confirme une contrainte structurelle importante liée au tmpfs `/tmp`, mais **infirme l'hypothèse selon laquelle cette occupation expliquerait les variations de mémoire observées pendant P88**. La cause des variations demeure non identifiée.
3. **P91** : mission préparatoire Option B, sans aucun palier exécuté. Le résidu P90 est examiné uniquement par métadonnées ; le fichier `codes.json` n'est ni lu, ni copié, ni haché, ni déplacé. Aucune action sur le résidu n'est autorisée par le rapport.
4. **P92-STOCK-27NOV et décision PO du 28/11** : les règles métier RES-1/RES-2, le séquencement R3b et les conditions de reprise sont clarifiés. Cela ne vaut pas autorisation de code, test, migration, DEMO, service, nettoyage, G6 ou G7.

## 2. Chronologie et portée des preuves

| Pièce | Ce qu'elle établit | Ce qu'elle n'établit pas |
|---|---|---|
| P88 — rapport d'exécution | Préflight bloqué ; reprise interrompue après le démarrage d'un fichier ; zéro fichier terminé ; zéro résultat ; résidu temporaire rapporté. | Aucun PASS/FAIL, aucune validation de migration, aucun état actuel du résidu. |
| P89 — diagnostic mémoire (25/11) | tmpfs rempli et immobilisant environ la moitié de la RAM ; pas de swap ; contenu du tmpfs stable pendant les relevés ; hypothèse causale P88 corrigée ; cause des variations non identifiée. | Aucun test de pression mémoire ; aucun essai de suppression ; aucune validation d'un gain réel après libération. |
| P91 — préparation Option B (25/11) | Inventaire préparatoire et conditions d'autorisation par paliers ; résidu P90 présent lors des relevés et inchangé ; métadonnées relevées sans lire le fichier de codes ; aucun palier exécuté. | Aucun nettoyage, aucune copie durable créée, aucune libération de mémoire, aucune relance P88. |
| P92-STOCK-27NOV | Référentiel documentaire pour RES-1/RES-2, plan révisé et matrice de traçabilité. | Aucun code, test exécuté, migration 0022, GO de reprise ou promotion. |
| Décision PO de réconciliation (28/11) | Canonisation des identifiants, clarification des collisions P92, correction de périmètre et rappel des autorisations ; phase 2 suspendue. | Aucune autorisation technique nouvelle, aucune permission d'intervenir sur le résidu. |

## 3. Correction importante apportée par P89 à P88

P89 confirme que le tmpfs `/tmp` immobilisait environ 1,02 Go de RAM (environ 50 % de la mémoire totale), sans swap. Cette situation réduit structurellement la marge mémoire.

Mais P89 constate également que `Shmem` et les fichiers de `/tmp` restent constants pendant les relevés alors que `MemAvailable` varie. En conséquence :

- l'occupation du tmpfs explique une partie du niveau structurellement bas de mémoire disponible ;
- elle **n'explique pas** la variation observée pendant P88 ;
- l'hypothèse de causalité avancée dans P88 est corrigée ;
- la cause des variations demeure **NON IDENTIFIÉE**.

Le rapport P89 ne recommande aucune suppression. Les risques de perte d'archives, d'absence de copie durable et de disque presque plein sont explicitement maintenus.

## 4. Résidu P88/P90 : statut de sécurité documentaire

Le rapport P91 décrit un examen limité aux métadonnées du résidu P90. Il indique notamment que le fichier `codes.json` n'a pas été lu.

**Statut consolidé à conserver :**
- existence rapportée et constatée à la date du relevé P91 ;
- état actuel sur l'hôte inconnu ;
- contenu du fichier de codes non inspecté ;
- aucune conclusion sur la présence ou l'absence de secrets ;
- aucune suppression, copie, ouverture, empreinte ou déplacement autorisé par cette mission ;
- toute action future exige une décision PO distincte et un périmètre opérationnel explicite.

Le rapport P91 est une source historique contenant des chemins d'environnement, des détails de fichiers et des mesures système. Il ne doit pas être recopié brut dans une documentation publique. La présente synthèse n'en reproduit pas les chemins locaux ni les inventaires sensibles.

## 5. Collision de numérotation P92 : résolution canonique

La décision PO du 28/11 établit que deux ensembles documentaires différents ont porté le numéro P92 :

- **P92-GS-PALIER3** : rapport Genspark du 25/11 relatif au palier 3 de préparation mémoire ;
- **P92-STOCK-27NOV** : ensemble documentaire publié sur GitHub le 27/11, constitué du plan STOCK v2, de l'addendum de réconciliation technique et de la matrice RES-1/RES-2.

Les nouveaux rapports et renvois doivent employer ces désignations afin d'éviter de confondre le diagnostic/libération mémoire avec les règles et le plan STOCK.

La décision PO canonise également :
- `RSV-1` à `RSV-7` pour les règles de réservation P84 ;
- `P87-RES-1` pour la protection du passage en PERTE ;
- `P87-RES-2` pour le suivi obligatoire par lot à la création/adoption ;
- `RES1-01…RES1-12` et `RES2-01…RES2-11` comme identifiants des cas de test de la matrice P92.

Ces exigences ne doivent pas être fusionnées sous prétexte qu'elles partageaient historiquement des numéros RES.

## 6. Écart de traçabilité mobile — correction documentaire

La décision PO de réconciliation du 28/11, §5.1, réintègre explicitement le contrôle mobile aux critères du suivi obligatoire par lot P87-RES-2 / RES2, en cohérence avec P88. Elle indique que l'absence de ce contrôle dans la formulation du plan P92 v2 est corrigée par cette décision.

Le contrôle croisé a constaté que la ligne RES2-10 de la matrice P92 mentionnait FR/EN/AR et RTL, mais pas explicitement l'affichage mobile. Pour éviter qu'un critère approuvé disparaisse entre la décision et sa matrice de preuve :

- la ligne **RES2-10** de `P92_MATRICE_TRACABILITE_RES1_RES2_STOCK.md` a été complétée ;
- le contrôle mobile est désormais inclus avec les langues et le sens d'écriture ;
- l'identifiant RES2-10 est conservé, sans créer un nouvel identifiant ni changer le périmètre ;
- aucun test n'a été exécuté : il s'agit d'une mise à jour de la spécification de preuve.

## 7. Statuts et autorisations à préserver

- Phase 2 / navigateur / validations visuelles mobiles : **SUSPENDUE / NON VÉRIFIÉES** selon la décision PO.
- Baseline STOCK : **NON EXÉCUTÉE**.
- PC-1 : **NON EXÉCUTÉ**.
- Migration 0022 : **NON CRÉÉE**.
- G6/G7 : aucune autorisation.
- Résidu P88/P90 : aucune intervention autorisée dans la présente mission.
- Aucun palier Option B exécuté par P91.
- Aucun statut D1–D86, R1–R55 ou A-PRO modifié par ce rapport.

**Conclusion :** la documentation distingue désormais le diagnostic mémoire, la préparation Option B et les décisions STOCK. Le seul correctif apporté au référentiel de preuve est l'ajout explicite du contrôle mobile à RES2-10, conformément à la décision PO existante. Aucune réalisation technique ou intervention système n'a été effectuée.
