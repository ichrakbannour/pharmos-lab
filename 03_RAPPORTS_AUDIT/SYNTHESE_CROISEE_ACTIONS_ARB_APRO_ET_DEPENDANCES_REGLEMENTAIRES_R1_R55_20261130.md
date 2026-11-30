# PHARM'OS — Synthèse croisée des actions ARB/A-PRO et des dépendances réglementaires R1–R55

**Date :** 30/11/2026  
**Version :** candidate v1.0 — branche de réconciliation documentaire  
**Périmètre :** concordance ARB-04 à ARB-14, cartographie A-PRO-01 à A-PRO-24 et traçabilité R1–R55.  
**Nature :** analyse documentaire. Ce document ne constitue ni un avis juridique, ni une validation réglementaire, ni une décision PO, ni une autorisation technique.

## 1. Conclusion exécutive

Le rapprochement confirme que les décisions PO postérieures ont réduit plusieurs ambiguïtés de conception, mais qu'elles ne ferment pas par elles-mêmes les questions réglementaires ou contractuelles.

- Les ARB-04 à ARB-14 ont des niveaux de couverture différents. Aucun ARB de cette plage n'est déclaré clos par la présente synthèse.
- A-PRO-03/04/07/09/10/11/16 sont partiellement couvertes ; leurs reliquats sont circonscrits ci-dessous. A-PRO-15 et A-PRO-21 restent bloquées par leurs dépendances ; A-PRO-22 doit être explicitement intégrée au périmètre P0 si PT-13 est retenu.
- R1–R55 restent ouverts dans le suivi documentaire. Les points hors V1/futurs restent ouverts mais ne sont pas des fonctionnalités V1 autorisées.
- VEF-01 à VEF-13 ne sont pas obtenues selon les pièces de suivi consultées.
- Aucun statut D/R/ARB/PT/VEF n'est modifié. Aucun GO P0, GO STOCK, validation d'architecture, activation CNAM/mutuelle ou réalisation technique n'est accordé.

## 2. Concordance ARB-04 à ARB-14

| ARB | Couverture PO postérieure | Résiduel à traiter | Position de suivi |
|---|---|---|---|
| ARB-04 — récupération du compte SUPERADMIN | D72 fixe le cadre de gouvernance du SUPERADMIN APEX | Procédure complète de récupération d'identité, facteurs MFA, preuves, séparation récupération de compte / accès aux données officines | Partiel ; maintenir ouvert |
| ARB-05 — SUPERADMIN en On-Prem | Principes de gouvernance globale et autonomie locale documentés | Modèle précis d'intervention locale/distante, continuité hors connexion, limites de supervision et responsabilités | Ouvert |
| ARB-06 — fin d'abonnement/licence/module | Principes de gestion des licences présents | Effets complets : lecture seule, export, durée de grâce, réactivation, suppression, sort des sauvegardes et clauses contractuelles | Ouvert ; décision explicite nécessaire |
| ARB-07 — validation à distance en mode B | D73 encadre la validation distante d'une opération : MFA, motif, empreinte, autorisation unique/expirante et journalisation, avec exclusions | Distinguer cette validation opérationnelle de l'accès distant à l'installation On-Prem et de l'assistance éditeur | Partiel ; maintenir ouvert |
| ARB-08 — matériel/OS On-Prem | PT-07 et architecture locale définissent le besoin de preuve | Configuration matérielle/OS de référence et protocole autorisé ; dépend d'un cadrage technique distinct | Ouvert |
| ARB-09 — accès éditeur aux données métier | D72 et principes d'accès exceptionnel : autorisation pharmacie, temporaire, nominatif, MFA, motif et journalisation | Parcours opérationnel, clauses, formalités INPDP, périmètre des données et durées de conservation des journaux | Partiel ; R52/R53 ouverts |
| ARB-10 — « second collaborateur » D74 | D74 précise l'octroi explicite d'un droit dédié par l'ADMIN, sans droit par défaut lié au rôle | Relire la formulation intégrale pour déterminer si le second intervenant doit être distinct de l'exécutant seul ou aussi du demandeur | Partiel ; ne pas inventer la règle |
| ARB-11 — titulaire et ADMIN distincts | Décision PO du 20/11 fixe l'autorité locale du titulaire et le statut du remplaçant sans héritage implicite | Conditions légales permettant au titulaire et à l'administrateur d'être deux personnes distinctes ; limites de délégation | Ouvert ; R48 reste ouvert |
| ARB-12 — code d'accès initial D72 | Cadre de gouvernance et d'authentification précisé | Canal d'émission initial, durée de validité, remise, renouvellement et preuve de réception | Partiel ; maintenir ouvert |
| ARB-13 — « nom du client » D78 | D78 fixe une trace minimale : type d'opération, nom du client et date, sans dossier clinique ni mesure structurée | Vérifier les finalités, base légale, information, durée et accès ; aucune clôture R47/R54 | Couverture fonctionnelle forte ; suivi résiduel, R47/R54 ouverts |
| ARB-14 — ordre de validation/intégration des extensions | Réconciliations documentaires EXT02–EXT06 et décisions PO intégrées | Décision formelle de validation globale des extensions, critères d'acceptation et autorisation d'intégration technique | Ouvert ; audit documentaire ≠ validation produit |

**Règle de lecture :** ARB-02 demeure fermé par D3 ; ARB-03 est supersédé par l'arbitrage INC-06 / option B (D6, D37, D44) pour le périmètre tiers payant V1. Cette supersession ne ferme pas R23–R33. La présente synthèse ne renumérote ni ne clôt aucun autre ARB.

## 3. Actions A-PRO : couverture partielle et prochaines preuves

| Action | État de couverture | Résiduel / preuve de sortie |
|---|---|---|
| A-PRO-03 — ARB-14 | Partielle | Décision formelle sur ordre, critères et autorité de validation des extensions ; ne pas assimiler réconciliation documentaire à validation technique |
| A-PRO-04 — ARB-09 | Partielle | Décision de périmètre d'accès éditeur et preuves juridiques/contractuelles R52/R53 ; aucun accès général aux données |
| A-PRO-07 — ARB-05 | Partielle | Clarifier le rôle du SUPERADMIN APEX en On-Prem, les limites d'intervention distante et l'autonomie de l'officine |
| A-PRO-09 — ARB-04 | Partielle | Procédure de récupération complète, MFA, preuve d'identité et séparation avec les accès aux données |
| A-PRO-10 — ARB-07 | Partielle | Séparer validation distante D73, accès distant à l'installation et assistance technique |
| A-PRO-11 — ARB-11/12 | Partielle | Résoudre la question d'identité titulaire/ADMIN au regard de R48 et fixer le canal/code initial D72 |
| A-PRO-15 — ARB-01 | Bloquée | PT-13 clos selon RÉF-4, A-PRO-05 (candidats moteur) et avis R10/R1 (A-JUR-01), puis décision écrite PO |
| A-PRO-16 — ARB-10/13 | Partielle | Relire D74 pour la séparation des intervenants ; D78 couvre le contenu fonctionnel minimal mais R47/R54 restent ouverts |
| A-PRO-21 — validation architecture | Bloquée | J-C, ARB-01, A-PRO-14/INC-27, dossier A-TEC-17, politique de clés A-SEC-01 et décision écrite |
| A-PRO-22 — inscription PT-13 | Ouverte ; bloque PT-13 seulement | Inscrire explicitement PT-13 dans la liste des prototypes autorisés par A-PRO-01 ; éviter une décision redondante distincte si le même écrit le couvre clairement |
| A-PRO-24 — rôles de gouvernance | Ouverte P2 | Dépend d'A-PRO-20 ; n'est pas un prérequis d'ouverture P0 |

Les quatre conditions actuellement retenues comme bloquantes pour l'ouverture de P0 restent A-PRO-01, A-PRO-02, A-PRO-20 et A-TEC-02. A-PRO-05 dépend du scénario S1/S2/S3 et des prototypes concernés ; A-PRO-24 ne doit pas être remontée artificiellement en blocage P0.

## 4. Vue consolidée des dépendances réglementaires R1–R55

Les 55 points sont conservés ouverts. Les regroupements ci-dessous servent à organiser la collecte de preuves ; ils ne changent pas leur statut individuel.

| Groupe | Points | Thèmes dominants | État et traitement attendu |
|---|---|---|---|
| Données de santé, prescriptions et dispensation | R1–R10, R14–R22 | Régime données santé, mentions/validité ordonnance, substitution, conservation, valeur probante, hébergement/transferts, retours, OCR, médicaments réglementés, droits des personnes, statistiques et LLM | À obtenir/qualifier auprès des autorités et juristes compétents ; plusieurs points bloquent les lots 5b/5c/10. Ne pas coder une règle légale sans source officielle datée |
| Fonctionnalités futures / autres pays | R11, R13, R22 (partie futur), R33 | Ordonnance électronique, ouverture internationale, transferts et tiers payant par pays | Futur ou conditionnel ; points ouverts, sans échéance ni pays supporté présumé |
| CNAM, mutuelles et remboursement assuré | R12, R23–R33 | Convention, justificatifs, rétention, factures, droits, refacturation, transmission de données, remboursement assuré, référentiels, comptabilité, pays | Option B exclut le tiers payant CNAM/mutuelles de V1 ; remboursement par l'assuré et conventions privées restent soumis à vérifications propres. R23–R33 ouverts ; aucune transmission ou activation présumée |
| Retours, réglementés, annulations et avoirs | R14–R15, R34–R41 | Réintégration, quarantaine, registre réglementé, rectification, délégation, TVA/timbre des avoirs, validité, remboursement carte, conservation | Décisions métier de workflow ne remplacent pas les textes et contrats ; R34–R41 ouverts, notamment R36 après ajout de sources complémentaires |
| Référentiels, fiscalité, comptabilité et services | R42–R51 | Classification produits, référentiels thérapeutiques, TVA, immobilisations, comptabilité, prestations, délégations, journée d'exploitation, paie, prix/marges | D84/D78/D80/D83/D75 et clarification TVA précisent la conception, pas la conformité externe ; R42–R51 ouverts |
| Gouvernance éditeur, suppression et On-Prem | R52–R55 | Accès APEX, suppression et sauvegardes, services nominatifs, responsabilités On-Prem | D72/D78 et les principes d'autonomie locale réduisent les ambiguïtés fonctionnelles ; formalités, contrats, durées et responsabilités restent à prouver ; R52–R55 ouverts |

### 4.1 Points à prioriser par dépendance produit

- **Avant conformité SaaS / lot 5b :** R1, R2–R7, R10, R14–R15, R19 et les points de conservation/droits associés R5/R20.
- **Avant OCR / lot 5c :** R16 et les dépendances données/transferts R1/R10/R20/R22.
- **Avant produits réglementés / lot 10 :** R17, R18, R35, R36 et l'avis externe sur R37.
- **Avant retours/annulations / lot 5d :** R34–R41, avec preuves fiscales et contractuelles selon le moyen de paiement.
- **Avant finance/comptabilité / lot 7c et fiscalité / lot 2 :** R42–R46, R50–R51 selon périmètre.
- **Avant services / lot 9c :** R47 et R54 ; D78 ne suffit pas à autoriser les prestations.
- **Avant gouvernance SaaS/On-Prem / lots 1 et 1b :** R48, R52, R53, R55 et leur articulation avec R1/R10.

Ces priorités sont une lecture des dépendances du registre et des dossiers de traçabilité ; elles ne constituent pas une autorisation de démarrer les lots.

## 5. VEF et standard minimal de preuve

VEF-01 à VEF-13 sont indiquées comme non obtenues dans les pièces de suivi examinées. Pour chaque R, la clôture documentaire exige au minimum :

1. une source primaire officielle, publiée ou émise par l'autorité compétente ;
2. sa version, sa date d'effet et son champ d'application ;
3. une réponse écrite datée lorsque le texte ne tranche pas le cas opérationnel ;
4. l'analyse de portée pour SaaS, On-Prem, sous-traitants, données et flux réellement concernés ;
5. la décision de conception/PO distincte, si un arbitrage produit reste nécessaire ;
6. une référence de preuve archivée et reliée au point R exact.

Une pratique professionnelle, une page informative, un échange oral, une décision produit ou un document de conception ne suffit pas à lui seul à établir une conformité réglementaire.

## 6. Écarts et précautions à préserver

- L'état « traité documentairement » de HAR/QPF ou une couverture fonctionnelle par D ne ferme pas un point R.
- La TVA par produit, préremplie à 7 % et modifiable par le titulaire, n'établit pas les taux légaux applicables ; R44 reste ouvert.
- D78 ne valide pas légalement chaque prestation de service ; R47/R54 restent ouverts.
- D72 ne confère pas à APEX un accès libre aux données métier ; R52 reste ouvert.
- D73 ne valide pas juridiquement l'accès distant On-Prem ; ARB-07/ARB-05 et R55 restent à traiter.
- Option B ne clôt pas R23–R33 et n'active aucun tiers payant CNAM/mutuelle.
- La présente synthèse ne déclare aucune fonctionnalité, permission, prototype, test, migration, build, déploiement ou service comme réalisé.

## 7. Actions documentaires proposées

| ID | Action | Critère de sortie |
|---|---|---|
| DOC-R-01 | Tenir un dossier de preuve par point R, avec source primaire, date d'effet, portée et interlocuteur | Pièce officielle ou réponse écrite archivée, rattachée au R exact |
| DOC-R-02 | Établir le tableau de correspondance VEF-01 à VEF-13 ↔ points R ↔ dossiers de preuve | Correspondance sourcée ; aucun VEF marqué obtenu sans pièce |
| DOC-ARB-01 | Maintenir le reliquat des ARB partiellement couverts dans une liste de questions précises, sans rouvrir les décisions déjà prises | Questions résiduelles distinctes, autorité attendue et preuve de sortie |
| DOC-ARB-02 | Préparer une décision de validation globale des extensions seulement après critères d'acceptation et revue des réserves | Décision PO explicite ; pas d'intégration technique implicite |
| DOC-ARCH-01 | Conserver la chaîne PT-13 → avis R10/A-JUR-01 → ARB-01 → A-PRO-21 | Toutes les preuves et validations écrites sont présentes avant chaque jalon |

## 8. Sources de référence

- `CONCORDANCE_ARB04_ARB14_DECISIONS_PO_POSTERIEURES_20261130.md`
- `CARTOGRAPHIE_ACTIONS_PO_APRO01_APRO24_ETAT_COURANT_v1.1_20261130.md`
- `TABLEAU_PILOTAGE_DOCUMENTAIRE_COURANT_PHARMOS_v1.1_20261130.md`
- `TRAÇABILITE_REGLEMENTAIRE_R1_R22_EXT03_20261130.md`
- `TRAÇABILITE_REGLEMENTAIRE_R23_R33_EXT04_20261130.md`
- `TRAÇABILITE_REGLEMENTAIRE_R34_R41_EXT05_20261130.md`
- `TRAÇABILITE_REGLEMENTAIRE_R42_R55_EXT06_TRANSVERSAL_20261130.md`
- `CONTROLE_INTEGRITE_REGISTRE_R1_R55_ET_REFERENCES_20261129.md`
- Décision PO option B du 27/11/2026 ; décision PO gouvernance ADMIN-PHARMACIEN TITULAIRE du 20/11/2026 ; clarification PO TVA du 27/11/2026.

**Limite de source :** le registre R1–R55 v1.2.13 est historique. Les dossiers de traçabilité datés du 30/11 et les décisions PO postérieures précisent le suivi sans modifier les statuts réglementaires. Toute conclusion juridique doit être vérifiée auprès de la source officielle compétente.

**Verdict :** la cartographie permet de poursuivre par preuves et questions résiduelles ciblées, sans redemander les arbitrages déjà rendus et sans transformer des décisions de conception en validations réglementaires. Aucune clôture R, ARB supplémentaire ou autorisation GO n'est prononcée.
