# Réconciliation des sources de gouvernance et de sécurité — A-SEC-01 à A-SEC-05

**Date :** 30/11/2026  
**Statut :** rapprochement documentaire uniquement ; aucune action sécurité exécutée, aucun statut modifié.

## 1. Sources contrôlées

- CONCEPTION_PHARMOS_v1.2.1.md, source de la bibliothèque de travail : sections sécurité/confidentialité/IA, risques S-01 à S-07, exigences de confidentialité PAT/RH, séparation APEX, journalisation, sauvegardes et contrôles d'accès.
- RAPPORT_AUDIT_FINAL_COHERENCE_PHARMOS_v1.3.3.md, branche de travail : §8.1 règles de sécurité, §8.2 lacunes S-01 à S-07, risques RC-04/RC-05, recommandations RECO-05 à RECO-07, dépendances et matrice des actions.
- REGISTRE_ACTIONS_PHARMOS_v1.3.3.md : §5 actions de sécurité et tableau de priorité.
- PLAN_DIRECTEUR_FINALISATION_PHARMOS_v1.3.3.md : jalons J-B2/J-D/J-G, rôle attendu du responsable sécurité, critères de validation de l'architecture et du pilote.
- MATRICE_CORRESPONDANCE_REFERENTIEL_ANCS_V3_ET_PREUVES_DOCUMENTAIRES_PHARMOS_20261130.md : correspondance ANCS et preuves opérationnelles absentes.

### Recherche des politiques autonomes

La recherche dans l'arborescence GitHub et la bibliothèque a retrouvé les règles de conception, le registre d'actions, les analyses de risques et les rapports d'audit documentaire. Elle n'a pas fait ressortir de document autonome approuvé portant le titre PSSI, politique générale de sécurité, politique de gestion des clés, politique de sauvegarde, procédure de gestion des incidents, procédure de gestion des accès ou inventaire des actifs.

Ce constat est borné aux fichiers et résultats effectivement consultés ; il ne prouve pas qu'aucune pièce puisse exister dans un autre espace, dans un dossier non indexé ou dans un système externe. Aucun document de conception ou rapport d'audit n'est assimilé à une politique approuvée.

## 2. Réconciliation S-01 à S-07 avec les actions courantes

| Risque source | Objet et état | Action courante | Priorité courante | Dépendances / échéance | Conclusion |
|---|---|---|---|---|---|
| S-01 | Gestion des clés de chiffrement applicatif PAT/RH et clé privée de signature APEX non spécifiées | A-SEC-01 | P1 — ouverte ; adoption requise | Prérequis A-PRO-21 et A-TEC-17 ; PT-17 uniquement si accepté par A-PRO-17 | Pas de politique adoptée ni de preuve de génération, garde, rotation, sauvegarde, récupération ou révocation |
| S-02 | Accès exceptionnel éditeur : durée, périmètre, double journal, révocation et notification non spécifiés ; ARB-09 ouvert | A-PRO-04 et A-JUR-03 | A-PRO-04 P0-PARALLÈLE ; A-JUR-03 P2 | Arbitrage PO ARB-09 ; avis juridique R52/R53 | Pas de procédure d'accès exceptionnel approuvée ; la règle ne doit pas être inventée par l'audit |
| S-03 | Un déclencheur ne protège pas contre un administrateur système local ; risque d'altération non détectée | A-SEC-02 | P2 — ouverte | A-PRO-07 recommandée ; échéance ARB-05 / Lots 1 et 1b ; DI-08 reste à clarifier | Pas de note technique revue sur intégrité signée, journal et limites d'un administrateur système |
| S-04 | Identifiant public du Super Admin exposé au ciblage par hameçonnage | A-SEC-03 | P2 — ouverte | Pas de dépendance inscrite ; décision de mesures attendue | Pas d'analyse de risque ni de mesures approuvées retrouvées |
| S-05 | Liste blanche IA énoncée mais non établie ; champs, agrégats et seuil petits effectifs non arrêtés | A-SEC-04 | P2 — ouverte | A-JUR-09 ; R22 demeure ouvert ; avant Lot 13 | Pas de liste blanche validée ni de preuve de filtrage effectif ; l'exclusion de données nominatives en conception ne suffit pas |
| S-06 | Analyse de menaces formelle absente pour SaaS multi-bases sur serveur partagé, poste local, appareils mobiles et paquets signés | A-SEC-05 | P1 — ouverte | A-TEC-17 en dépend ; revue avant validation de l'architecture | Pas de modélisation formelle revue ; aucune validation d'architecture ne peut être présentée comme acquise |
| S-07 | Notification de violation de données non traitée dans l'audit source | A-JUR-08 | P2 — ouverte | Qualification juridique et procédure avant pilote | Le point relève d'abord de la qualification juridique ; aucune procédure opérationnelle ou validation INPDP n'est démontrée |

**Comptage courant :** A-SEC-01 à A-SEC-05 = 5 actions de sécurité, toutes ouvertes ; deux P1 (A-SEC-01 et A-SEC-05) et trois P2 (A-SEC-02 à A-SEC-04). S-02 est suivi par A-PRO-04/A-JUR-03 ; S-07 par A-JUR-08. Aucun statut n'a été changé.

## 3. Ce que les documents de conception établissent — et n'établissent pas

| Thème | Déjà écrit | Encore manquant |
|---|---|---|
| Confidentialité PAT/RH | Niveaux de sensibilité, cloisonnement PAT-N2/N3 et RH-N3/N4, chiffrement applicatif cible, lecture journalisée | Politique approuvée, preuve d'implémentation, gestion des clés, tests d'accès et preuve d'absence de fuite |
| Super Admin APEX | MFA/step-up, séparation des responsabilités, accès aux données métier limité par conception | Arbitrage ARB-09 ; procédure, double journal, approbation, durée, notification et révocation |
| Mode B / administrateur système | Limite structurelle d'un déclencheur local et besoin de détection par intégrité/journal | Note technique validée et mesures proportionnées |
| IA | IA en lecture seule/propositions, exclusion de catégories sensibles dans la conception, liste blanche attendue | Liste blanche exacte, seuil petits effectifs, règles d'agrégation et preuve du filtrage ; avis R22 |
| Sauvegardes | Archives chiffrées, manifeste signé, chaîne de hachage et restauration attendues | Politique formelle, gestion des clés, localisation, journaux d'exécution et preuves de restauration multi-pharmacies |
| Analyse de menaces | Scénarios et familles de risques identifiés ; RC-04/RC-05 et S-01 à S-06 décrits | Analyse actifs/menaces/vulnérabilités/impacts/mesures/risque résiduel, revue indépendante et validation |
| Incidents | S-07 et A-JUR-08 identifient la notification de violation comme point ouvert | Qualification juridique, rôles, détection, escalade, conservation de preuves, notification et exercice documenté |

## 4. Rapprochement avec les contrôles ANCS v3.0

| Contrôle / dossier ANCS | Action ou source PHARM’OS | État |
|---|---|---|
| Politique cryptographique et gestion des clés (§6 ; 8.24) | S-01 / A-SEC-01 ; RC-04, RC-05 | Action existante ouverte ; politique adoptée et preuves absentes |
| Gouvernance, accès privilégiés, séparation des tâches (5.1–5.3, 5.15–5.18) | S-02/S-03 ; A-PRO-04, A-JUR-03, A-SEC-02 | Arbitrage et note technique ouverts ; aucune procédure approuvée |
| Vie privée, transferts et services cloud (5.19–5.23) | S-05 ; A-SEC-04, A-JUR-09 ; R22 | Liste blanche non validée ; avis juridique non obtenu |
| Analyse de risques et architecture sécurisée (§6 ; 5.x ; 8.x) | S-06 / A-SEC-05 ; A-TEC-17 ; A-PRO-21 | Analyse de menaces non réalisée ; dépendance de validation d'architecture non satisfaite |
| Gestion des incidents et violations (§6 ; 5.24–5.28) | S-07 / A-JUR-08 | Qualification et procédure absentes |
| Sauvegardes, restauration et continuité (8.13) | RC-04/RC-05, BKP, PT-09/PT-17 selon acceptation | Exigences de conception, preuves opérationnelles insuffisantes |
| Journalisation et surveillance (8.15) | S-02/S-03, journal d'audit et journal plateforme | Architecture et exigences documentées ; fonctionnement, intégrité, centralisation, alertes et revue non vérifiés |

La correspondance ANCS ne crée aucune nouvelle action métier. Elle classe les preuves à collecter sous les actions et dépendances existantes.

## 5. Séquence de traitement documentaire proposée

1. **Avant validation d'architecture :** produire le projet de politique de clés A-SEC-01 et l'analyse de menaces A-SEC-05 ; relier les deux au dossier A-TEC-17. Cela ne vaut pas adoption par le PO ou validation de l'architecture.
2. **Avant décision ARB-05 / lots mode B :** documenter les limites d'immutabilité S-03/A-SEC-02, en coordination avec A-PRO-07 et DI-08.
3. **Avant tout accès exceptionnel éditeur :** obtenir l'arbitrage A-PRO-04/ARB-09 et le cadrage juridique A-JUR-03/R52–R53 ; ne pas créer de procédure provisoire qui anticiperait la décision.
4. **Avant tout flux IA externe ou Lot 13 :** liste blanche A-SEC-04 et avis A-JUR-09/R22 ; aucune transmission de données patient ou RH sensibles ne peut être déduite d'une formulation générale.
5. **Avant pilote :** qualifier S-07/A-JUR-08 et préparer une procédure d'incident/violation adaptée, sans présumer du délai ou du canal légal avant avis compétent.

Ces séquences reprennent les dépendances des maîtres v1.3.3 ; elles ne modifient ni priorité, ni statut, ni calendrier officiel.

## 6. Correction de lecture de la matrice ANCS

La matrice ANCS du 30/11 indique correctement que les preuves opérationnelles et les politiques approuvées ne sont pas établies. Il convient toutefois de préciser que :
- les lacunes ne sont pas des sujets découverts sans antécédent : elles sont déjà analysées S-01 à S-07 ;
- cinq actions A-SEC sont déjà inscrites dans le registre courant ; il ne faut pas créer d'identifiants concurrents ;
- A-SEC-01 et A-SEC-05 sont explicitement des prérequis du dossier de validation de l'architecture ;
- A-SEC-02/03/04 restent des actions ouvertes P2, sans être artificiellement remontées en P0 ;
- S-02 et S-07 sont suivis hors série A-SEC par les actions de gouvernance/juridique existantes.

## 7. Garde-fous et conclusion

- Aucun A-SEC, A-JUR, A-PRO, A-TEC, RC, S ou R n'a été fermé, créé, reclassé ou réécrit.
- Aucun rôle nominatif n'a été désigné ; le rôle « responsable sécurité » demeure à attribuer par A-PRO-20 pour P0 et A-PRO-24 pour les autres rôles.
- Aucun document n'est déclaré politique approuvée, procédure opérationnelle ou preuve technique.
- Aucun test, scan, test d'intrusion, prototype, build, migration, déploiement, service ou opération DEMO.
- Aucun contact, demande, devis, contrat ou dépense.
- Aucun GO P0, GO STOCK ou validation d'architecture.

**Conclusion :** le dépôt et les sources de conception contiennent déjà une analyse de sécurité structurée et un dispositif d'actions cohérent. Le manque principal n'est donc pas l'absence de sujets identifiés, mais l'absence de livrables adoptés, de validations, d'attribution des responsabilités et de preuves opérationnelles. La suite doit suivre les actions A-SEC/A-JUR/A-PRO/A-TEC existantes, sans ouvrir de doublons.
