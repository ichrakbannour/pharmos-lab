# Cahier de préparation des livrables A-SEC-01 et A-SEC-05

**Date :** 30/11/2026  
**Nature :** cadrage documentaire préparatoire ; ni politique adoptée, ni analyse de risques validée, ni autorisation de test.  
**Références :** registre PHARM’OS v1.3.3 §5 ; plan directeur v1.3.3 §8.4, §10 et §14 ; rapport d'audit final v1.3.3 §8.2, §14, §15 ; matrice ANCS v3.0 et sa correspondance PHARM’OS.

## 1. Objet et limites

Ce document transforme les critères existants des actions A-SEC-01 et A-SEC-05 en structure de livrables, questions à résoudre et preuves attendues. Il n'invente aucune valeur cryptographique, aucun fournisseur, aucune architecture d'hébergement, aucun rôle nominatif, aucun choix de technologie et aucune mesure déjà implémentée.

Les deux livrables restent à rédiger, faire relire puis soumettre à l'autorité compétente. A-SEC-01 requiert une adoption du propriétaire. A-SEC-05 requiert une revue avant validation de l'architecture. Leur priorité est P1, mais ils ne sont pas des bloqueurs de P0. Ils sont en revanche des prérequis à la validation formelle de l'architecture (A-PRO-21) et au dossier A-TEC-17.

## 2. A-SEC-01 — politique de gestion des clés

### 2.1 Périmètre obligatoire issu du registre

La politique doit couvrir deux familles distinctes :
1. **Chiffrement applicatif des données PAT et RH** : clés servant au chiffrement/déchiffrement des données sensibles, séparation des contextes, accès opérationnels et conséquences d'une perte.
2. **Signature APEX** : clé privée utilisée pour signer les mises à jour, licences et référentiels ; vérification par clé publique et chaîne de confiance, avec séparation stricte de la clé de signature des clés de chiffrement des données.

Le registre exige explicitement : génération, garde hors ligne, double contrôle, rotation, sauvegarde, révocation et gestion de la perte.

### 2.2 Structure minimale du document à rédiger

| Section de politique | Décisions / contenu à établir | Preuves minimales |
|---|---|---|
| Gouvernance et périmètre | Responsable, propriétaire de chaque famille de clés, approbateur, séparation des fonctions ; périmètre SaaS, On-Prem, APEX | RACI nominatif à faire désigner ; décision d'adoption |
| Inventaire et classification | Identifiant logique, usage, environnement, propriétaire, données/actifs protégés, criticité ; jamais la valeur secrète elle-même | Registre de clés expurgé de tout secret |
| Génération | Origine, générateur approuvé, entropie et paramètres selon standards à valider, cérémonie et vérification | Procès-verbal de génération, métadonnées et empreinte publique |
| Stockage et garde | Coffre ou HSM éventuel, garde hors ligne de la clé de signature, séparation des clés, protection des copies et supports | Architecture de garde, contrôle d'accès, preuve d'inventaire physique/logique |
| Double contrôle | Opérations exigeant deux personnes, indépendance des approbateurs, procédure de secours | Matrice de séparation des tâches, journal des approbations |
| Accès et usage | Identités autorisées, moindre privilège, authentification forte, usages automatisés, interdiction d'export en clair | Matrice d'habilitation, journaux de consultation et d'usage |
| Rotation | Déclencheurs périodiques et événementiels, coexistence ancien/nouveau, re-chiffrement, versions et retour arrière | Procédure et compte rendu de rotation |
| Sauvegarde et restauration | Sauvegarde protégée, séparation géographique/juridique conforme, récupération et contrôle d'intégrité | Procédure, preuve de sauvegarde/restauration, séparation des approbateurs |
| Révocation et compromission | Détection, décision, invalidation, propagation, remplacement, blocage des paquets/licences compromis | Procédure d'urgence, journaux et exercice |
| Perte et continuité | Perte de clé, perte de détenteur, indisponibilité du coffre, récupération ou perte irréversible ; décision explicite sur données non récupérables | Analyse d'impact, procédure de récupération, risque résiduel accepté le cas échéant |
| Fin de vie | Retrait, destruction vérifiable, conservation des preuves et traitement des archives | PV de destruction et inventaire mis à jour |
| Contrôle et audit | Revue périodique, alertes, anomalies, séparation des environnements, preuves | Registre des contrôles et compte rendu de revue |

### 2.3 Questions qui doivent rester ouvertes jusqu'à preuve ou décision

- Le chiffrement applicatif PAT/RH est-il effectivement prévu par la pile retenue, et à quel niveau (champ, objet, base, service) ? L'architecture cible signale que le fichier SQLite vivant n'a pas de chiffrement natif dans la solution décrite ; le chiffrement du volume hébergeur et des sauvegardes ne doit pas être présenté comme chiffrement applicatif.
- Où les clés résident-elles en SaaS et en On-Prem, et qui peut techniquement les lire, les sauvegarder, les restaurer ou les révoquer ?
- Comment garantir qu'un opérateur d'hébergement ou administrateur système ne puisse pas obtenir simultanément les données et les clés ?
- Qui détient la clé privée APEX, où est-elle générée, comment son usage est-il autorisé et comment la révocation est-elle propagée aux clients ?
- Comment gérer les mises à jour déjà installées, les licences hors ligne et les référentiels signés après révocation ?
- Quel mécanisme de récupération évite qu'une rotation rende les données PAT/RH définitivement illisibles ?
- Quelles exigences de localisation, d'hébergement et de transfert découlent de l'avis juridique R10 et des décisions INPDP applicables ?

Aucune réponse ne doit être transformée en décision technique ou juridique sans preuve, arbitrage ou avis requis.

### 2.4 Relation avec PT-17

PT-17 est un complément facultatif, soumis à A-PRO-17. Si le propriétaire l'accepte, son protocole doit couvrir la chaîne de clés, la génération, la garde, la rotation, la sauvegarde et la perte ; le plan directeur attend notamment une restauration possible après rotation et une perte simulée documentée.

Si PT-17 est refusé, A-SEC-01 reste obligatoire : la politique doit être rédigée, revue et adoptée ; le risque RC-04 demeure explicitement ouvert et la restauration après rotation n'est pas déclarée démontrée. Le refus de PT-17 ne peut être interprété comme une clôture d'A-SEC-01 ni comme une preuve de résilience.

### 2.5 Critère de clôture A-SEC-01

- Politique complète sur les deux familles de clés et tous les cycles de vie requis.
- Revue documentée par les compétences sécurité et architecture appropriées.
- Adoption écrite du propriétaire.
- Toute épreuve PT-17 uniquement si acceptée par A-PRO-17 ; sinon mention explicite du risque RC-04 maintenu ouvert.
- Aucun secret réel inclus dans la politique, les journaux, les rapports ou le dépôt GitHub.

## 3. A-SEC-05 — analyse formelle des menaces

### 3.1 Périmètre obligatoire issu du registre

L'analyse doit couvrir explicitement :
- SaaS multi-bases sur serveur partagé ;
- poste local / On-Prem ;
- appareils mobiles ;
- chaîne de paquets signés.

Elle doit également intégrer les scénarios déjà identifiés dans le dossier documentaire : isolation entre pharmacies, accès APEX/support, données de santé, stockage objet et sauvegardes, gestion des clés, journaux, services cloud, CI/CD et dépendances logicielles.

### 3.2 Structure minimale de l'analyse

| Étape | Travail attendu | Sortie vérifiable |
|---|---|---|
| Périmètre et hypothèses | Versions, modes, composants, frontières de confiance ; distinguer architecture cible et déployée | Schéma versionné et hypothèses explicites |
| Actifs | Données PAT/RH, bases, pièces/scans, clés, identités, paquets, sauvegardes, journaux, disponibilité officinale | Registre d'actifs et propriétaires à désigner |
| Acteurs et capacités | Pharmacien titulaire, personnel, administrateur local, opérateur cloud, support APEX, fournisseur, attaquant externe/interne | Modèle d'acteurs et privilèges |
| Flux et frontières | Client, navigateur, API, DB par pharmacie, objets, sauvegardes, support, IA, CI/CD, mobiles, réseau local | Diagrammes de flux annotés avec pays, protocoles et identités à confirmer |
| Menaces | Usurpation, élévation de privilèges, fuite inter-pharmacies, exfiltration, altération, indisponibilité, rançongiciel, compromission de dépendance/paquet, perte de clé | Scénarios de menace rattachés aux actifs et frontières |
| Vulnérabilités / préconditions | Mauvaise configuration, contrôle d'accès, faille applicative, secret exposé, sauvegarde non restaurable, absence de journal fiable | Hypothèses et preuves nécessaires, sans déclarer une vulnérabilité réelle non testée |
| Impacts | Confidentialité, intégrité, disponibilité, sécurité patient, obligations, continuité et réputation | Évaluation motivée par scénario |
| Mesures existantes | Distinguer « spécifiée », « arbitrée », « implémentée », « testée », « auditée » | Matrice de preuves avec statut précis |
| Risque résiduel | Probabilité/impact selon méthode explicitée, incertitude, dépendances | Registre des risques et critères d'acceptation |
| Plan de traitement | Mesure, responsable, échéance, preuve, dépendance, décision requise | Plan d'action sans doublonner A-SEC/A-PRO/A-TEC |
| Revue et validation | Relecteurs compétents, désaccords, version, décision d'architecture | Rapport de revue signé ; propriétaire décide ensuite de l'architecture |

### 3.3 Scénarios minimum à instruire

1. **SaaS — cloisonnement** : accès d'une pharmacie aux données d'une autre par erreur de routage, identifiant prévisible, défaut de filtrage, cache, export, restauration ou tâche asynchrone.
2. **SaaS — privilèges** : abus d'un compte d'exploitation, support ou Super Admin ; accès exceptionnel non autorisé ; compromission d'identité ; journaux modifiables par l'acteur contrôlé.
3. **Données de santé — stockage et transferts** : base, objet, sauvegarde, réplication, télémétrie, support ou accès distant localisé hors Tunisie ou accessible depuis l'étranger ; qualification réglementaire à confirmer.
4. **Clés** : fuite, perte, rotation incomplète, restauration impossible, confusion entre clés de données et clé de signature.
5. **On-Prem — administrateur local** : altération des données, du binaire ou des journaux par un administrateur ayant accès à la machine ; limite de l'immutabilité locale et capacité de détection.
6. **Mobiles et postes** : perte/vol, session persistante, cache local, captures, stockage de pièces, accès hors réseau, compromission du terminal.
7. **Paquets signés** : clé privée compromise, paquet altéré, retour à une version vulnérable, révocation non propagée, référentiel ou licence falsifié.
8. **CI/CD et dépendances** : compte de build compromis, dépendance malveillante, artefact non reproductible, secret de pipeline, publication d'un paquet non signé.
9. **Sauvegarde et continuité** : sauvegarde chiffrée mais clé perdue, restauration inter-pharmacies, suppression/ransomware, sauvegarde non isolée, reprise incohérente.
10. **IA et tiers** : données de santé transmises par erreur, agrégats ré-identifiants, petit effectif, sous-traitant ou télémétrie non recensés.

Les scénarios sont des hypothèses à analyser ; ils ne constituent pas des constats de vulnérabilité ni des résultats de test.

### 3.4 Critère de clôture A-SEC-05

- Analyse formelle couvrant les quatre périmètres explicitement requis et les scénarios pertinents transversaux.
- Hypothèses, actifs, flux, acteurs, menaces, impacts, mesures et risques résiduels explicités.
- Chaque mesure qualifiée selon son niveau de preuve (conception / décision / implémentation / test / audit).
- Actions rattachées aux identifiants existants, sans doublons.
- Revue datée et documentée avant la validation formelle de l'architecture.
- Les risques non démontrés restent explicitement ouverts ; aucune conformité ou absence de vulnérabilité n'est inférée de l'analyse documentaire.

## 4. Dépendances et ordre d'exécution documentaire

| Ordre | Travail | Autorité / dépendance | Résultat |
|---|---|---|---|
| 1 | Désigner les responsables et relecteurs compétents | A-PRO-20 (gouvernance P0) et organisation à confirmer ; aucun nom présumé | Responsabilités attribuées |
| 2 | Rassembler les décisions d'architecture et les preuves déjà disponibles | A-TEC-17 ; corpus documentaire validé ; aucune inspection technique dans le présent cahier | Baseline des faits et inconnues |
| 3 | Rédiger A-SEC-01 et A-SEC-05 comme projets contrôlés | Responsable sécurité à désigner ; architecte pour revue technique | Deux projets distincts, versionnés |
| 4 | Réconcilier la politique de clés avec l'architecture, R10 et INPDP | A-JUR-01/R10, A-PRO-15, A-PRO-21 ; aucun choix d'hébergeur anticipé | Questions juridiques/techniques résolues ou explicitement réservées |
| 5 | Revue formelle des deux documents | Relecteurs à désigner ; indépendance adaptée | Avis et réserves consignés |
| 6 | Adoption de la politique de clés | Décision du propriétaire (A-SEC-01) | Politique adoptée ou refus motivé |
| 7 | Dossier A-TEC-17 et validation d'architecture | A-SEC-01, A-SEC-05, autres preuves du plan §10, A-PRO-21 | Validation écrite possible seulement si toutes conditions remplies |

PT-17 reste facultatif et conditionné par A-PRO-17. Aucun test de clé, test d'intrusion, audit technique ou essai d'exploitation n'est autorisé par le présent document.

## 5. Alignement ANCS et protection des données de santé

Les structures ci-dessus facilitent le rapprochement avec le référentiel ANCS v3.0, notamment politique cryptographique, gestion des identités et privilèges, services cloud, sauvegardes, journalisation, vulnérabilités et sécurité applicative. Elles ne constituent pas à elles seules une conformité ANCS.

Pour les données de santé, la politique et l'analyse doivent intégrer les exigences de la décision INPDP n°4/2018 telles qu'identifiées dans les rapports du dépôt : autorisation préalable, sécurité, audit, hébergement, communications, transferts et droits des personnes. La qualification exacte des hébergeurs, régions, accès distants et contrats reste à établir. Une politique de clés ne remplace ni autorisation INPDP ni qualification d'hébergement.

## 6. État de contrôle

- A-SEC-01 : ouverte, P1 ; adoption PO requise.
- A-SEC-05 : ouverte, P1 ; revue avant validation de l'architecture.
- A-TEC-17 : bloquée par ses dépendances et preuves ; aucune préparation technique réalisée ici.
- A-PRO-21 : bloquée ; aucune validation d'architecture.
- PT-17 : facultatif, décision A-PRO-17 non présumée.
- RC-04 / RC-05 : risques maintenus ouverts jusqu'aux preuves et décisions applicables.
- Aucun responsable nominatif désigné.
- Aucun document de politique adopté ; ce cahier n'est qu'un guide de rédaction et de revue.
- Aucun statut d'action, décision PO, point R ou GO modifié.
- Aucun code, infrastructure, compte, journal ou service inspecté ; aucun test, scan, build, prototype, migration, déploiement, service ou opération DEMO exécuté.
- Aucun contact externe, demande, devis, contrat ou dépense.

**Conclusion :** A-SEC-01 et A-SEC-05 ont maintenant un périmètre de rédaction, une structure, des questions ouvertes et des critères de clôture exploitables. La prochaine production documentaire doit être deux projets séparés, élaborés par les responsables désignés et soumis à revue ; il serait prématuré de les déclarer adoptés ou de renseigner les choix techniques non établis.
