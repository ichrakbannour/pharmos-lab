# PHARM'OS — Clarification architecturale de D3 : « base physiquement distincte, pouvant être hébergée sur un serveur partagé » (v1.0)

Date : 23/11/2026 — Mission P59, chantier D2 (autorisation PO du 23/11/2026). Document **d'analyse**. Données fictives uniquement. Aucun secret lu, écrit ou affiché.
Étiquettes : [ÉTABLI] fait observé dans le dépôt ou consigné dans un document · [PROPOSITION] jugement d'architecte, non mesuré · [HYPOTHÈSE] · [NT] non testé · [DÉCISION PO] · [JURISTE] dépend d'A-JUR-01.

> **Statut.** Ce document **ne tranche pas D3**, ne modifie pas le registre des décisions et **ne déclare pas D3 résolu**. Il explicite les **lectures possibles** de la formule et leurs conséquences, pour permettre au PO de décider. **ARB-01 reste OUVERT.** Aucune cote ci-dessous n'est une mesure : toutes relèvent de [PROPOSITION] jusqu'à l'exécution du protocole PT-13 (`PROTOCOLE_PT13_COMPARATIF_PHARMOS_v1.0.md`) et l'avis A-JUR-01.

## 1. Texte à clarifier [ÉTABLI]

- `PLAN_BASCULE_CONSTRUCTION_PHARMOS_v1.0.md` l.82 : « **D3** : une base **physiquement distincte par officine** dans les deux modes. Le `TenantRegistry` résout `pharmacyId → handle de base` ; aucune requête n'accepte un identifiant de base fourni par le client ; aucune requête ne traverse deux bases. Une base « plan de contrôle » séparée porte le registre des officines (SaaS) ou un registre à entrée unique (local). »
- `JOURNAL_MODIFICATIONS_v1.2.1.md` J011 et J056 : « une base physiquement distincte par pharmacie ; **serveur partagé possible** ; mêmes règles SaaS / local ; moteur non tranché (ARB-01) » ; suppression de l'alternative « base partagée + `tenant_id` ».
- Le point à clarifier (étude ARB-01, §8, question 3) : « base physiquement distincte » = fichier ou instance distincts uniquement, ou une *database* distincte dans un même serveur suffit-elle ?

**Ce que le texte exclut sans ambiguïté** [ÉTABLI] : une base partagée discriminée par `tenant_id`. **Ce qu'il laisse ouvert** : le sens de « physiquement » (fichier ? processus ? instance ? machine ?) lorsque plusieurs pharmacies partagent un serveur.

## 2. Ce que le code fait aujourd'hui [ÉTABLI — lecture seule]

- Un **fichier SQLite par pharmacie** (`SqliteFileProvider`) dans `db/dbs/<id>.db` ; une base de contrôle `db/control.db` qui ne porte pas les données métier ; un témoin de continuité (FileWitness) hors du répertoire de données.
- Le noyau dépend du **port `Database`**, pas du moteur : le moteur est injecté (fichier SQLite, mémoire, D1 local sous Miniflare).
- Un même **processus Node** ouvre les fichiers de plusieurs pharmacies en mode SaaS (un registre d'officines, un routage depuis la session authentifiée).
- Sauvegarde : outil `demo_env.ts backup` (API de sauvegarde SQLite, source ouverte en lecture seule), manifeste SHA-256 ; restauration : `restore` vers une cible absente ou vide. Observé en P59 : hot backup cohérent d'un environnement à une pharmacie, copie restaurée isolée.
- **Non observé / non testé** : l'exploitation simultanée de nombreuses pharmacies sur un même hôte, la restauration d'**une** pharmacie parmi plusieurs sans toucher aux autres (l'outil actuel traite un environnement à pharmacie unique), le comportement sous charge. [NT]

Conséquence : l'implémentation actuelle correspond à la lecture **L1** ci-dessous. Cela **n'établit pas** que L1 est l'interprétation voulue de D3 (PLAN_BASCULE D-3 : l'adaptateur SQLite est un adaptateur de référence de test, pas un arbitrage d'ARB-01).

## 3. Lectures possibles

| Code | Lecture | Unité d'isolation | Exemple concret |
|---|---|---|---|
| **L1** | **Fichier SQLite indépendant par pharmacie** | un fichier ; un processus peut en ouvrir plusieurs | état actuel du code |
| **L2** | **Instance de base indépendante par pharmacie** | un processus serveur de base (ou un conteneur) par pharmacie | une instance PostgreSQL ou un serveur compatible SQLite par pharmacie |
| **L3** | **Bases logiquement séparées dans une même instance** | une *database* (ou un schéma) par pharmacie dans un serveur unique | une instance PostgreSQL, une database par pharmacie ; D1 : une base par pharmacie dans un compte |
| **L4** | **Serveur physique dédié par pharmacie** | une machine (ou VM dédiée) par pharmacie | un hôte par officine ; le mode sur site en est le cas naturel |

Remarque : « pouvant être hébergée sur un serveur partagé » **écarte L4 comme exigence générale** (sinon le serveur ne serait pas partagé) mais ne l'interdit pas comme **option** (mode sur site, client exigeant). L1, L2 et L3 sont donc les lectures candidates ; L4 est l'option de durcissement. [PROPOSITION]

## 4. Analyse de chaque lecture [PROPOSITION — jugements, non mesurés]

Échelle : ++ très favorable · + favorable · ± mitigé · − défavorable · −− très défavorable · ? à prouver (PT-13).

| Critère | L1 fichier SQLite / pharmacie | L2 instance / pharmacie | L3 bases séparées, 1 instance | L4 serveur dédié / pharmacie |
|---|---|---|---|---|
| **Isolation** (données, panne, ressources) | ++ au niveau données ; ± ressources (processus partagé si plusieurs fichiers) | ++ données et ressources | + données (frontière = droits du moteur) ; − ressources (instance partagée) | ++ |
| **Sécurité** (surface, moindre privilège) | + : un fichier ouvert uniquement après résolution du registre ; chiffrement au repos à traiter au niveau disque [NT] | ++ : identifiants et réseau propres par instance | ± : un compte d'administration d'instance voit toutes les databases ; dépend de la rigueur des rôles | ++ |
| **Sauvegarde indépendante** | ++ : copie cohérente d'un fichier (outil existant, vérifié) | ++ : sauvegarde par instance | + : sauvegarde logique par database possible ; sauvegarde physique de l'instance couvre toutes les pharmacies | ++ |
| **Restauration indépendante** | ++ : remplacer un fichier ; **outil à adapter au multi-pharmacies** [NT] | ++ | ± : restauration d'une database sans toucher aux autres exige des outils adaptés ; la restauration à un instant (PITR) est en général à l'échelle de l'instance [NT] | ++ |
| **Risque de fuite inter-tenant** | faible par construction (aucune requête ne traverse deux bases) ; résiduel : erreur de routage du registre | très faible (frontière réseau et processus) | **plus élevé** : une erreur de connexion ou de droits donne accès à d'autres databases de la même instance ; la frontière est logique | très faible |
| **Coût d'exploitation** | faible (sur site) ; moyen à élevé en SaaS à grande échelle (orchestration de fichiers, stockage, HA maison) | **élevé** (nombre d'instances à superviser, mettre à jour, sauvegarder) | moyen (une instance à administrer, beaucoup de databases) | **très élevé** (matériel/VM par client) |
| **Compatibilité SaaS** | ± (à construire : orchestration, HA, réplication) [NT] | + (selon plateforme ; coût) | + (modèle courant des SaaS multi-clients) | − (sauf offre premium) |
| **Compatibilité On-Prem** | ++ (hors ligne, aucune dépendance) | ± (service à installer et maintenir) | ± (service à installer et maintenir) | ++ (cas naturel) |
| **Conformité à la lettre de D3 « physiquement distincte »** | ++ (un fichier distinct) | ++ | **? ouverte** : « physiquement » est-il satisfait par une database logiquement séparée ? | ++ |
| **Dépendance au moteur** (ARB-01) | `node:sqlite` expérimental [ÉTABLI] | moteur serveur au choix | moteur serveur au choix (PostgreSQL, D1…) | indifférente |

Points transversaux :
- **L3 est la seule lecture dont la conformité à D3 est réellement discutable** : une database logique d'une instance partagée n'est pas « physiquement » distincte au sens strict. Elle devient acceptable seulement si le PO ou le juriste admet une séparation **logique renforcée** (rôles par database, aucune connexion croisée, chiffrement par pharmacie). [DÉCISION PO] [JURISTE]
- L1 satisfait D3 à la lettre et sans ambiguïté ; sa limite est **opérationnelle** (haute disponibilité, orchestration à grande échelle), pas **d'isolation**.
- L2 et L4 augmentent l'isolation au prix de coûts d'exploitation proportionnels au nombre de pharmacies : peu compatibles avec un SaaS à grande échelle sauf automatisation poussée.
- La **restauration d'une seule pharmacie** est un critère commun à toutes les lectures ; elle n'est démontrée que pour un environnement à pharmacie unique (P59, copie restaurée) [ÉTABLI] et reste à prouver en multi-pharmacies [NT] — c'est un scénario de PT-13.

## 5. Lien avec les options d'architecture (étude ARB-01) [PROPOSITION]

| Option ARB-01 | Lecture(s) de D3 réalisée(s) | Remarque |
|---|---|---|
| O1 Node + SQLite fichier | L1 (+ L4 sur site) | conforme à la lettre ; HA SaaS à construire |
| O2 Workers + D1 (+ R2) | L3 (une base D1 par pharmacie, compte partagé) | conformité à confirmer ; exclue du mode sur site par D2 |
| O3 PostgreSQL, une database par pharmacie | L3 ; L2 si une instance par pharmacie | **dépend directement de la réponse sur L3** |
| O4 Hybride par ports/adaptateurs | L1 sur site ; L2 ou L3 en SaaS | deux lectures à qualifier |
| O5 SQLite « géré » | L1 ou L2 selon le produit | non étudiée |

## 6. Questions à trancher [DÉCISION PO — aucune n'est tranchée ici]

1. **Q-D3-1** : D3 est-elle satisfaite par L3 (databases logiquement séparées dans une instance partagée), ou faut-il L1/L2 au minimum ?
2. **Q-D3-2** : en mode SaaS, une instance de base **partagée** entre pharmacies est-elle admissible, ou chaque pharmacie exige-t-elle son propre processus de base (L2) ?
3. **Q-D3-3** : L4 (serveur dédié) est-il une option contractuelle (offre premium / exigence client) ou hors périmètre ?
4. **Q-D3-4** : l'avis A-JUR-01 est-il attendu **avant** de trancher Q-D3-1 et Q-D3-2 ? (les exigences de séparation ou de localisation peuvent imposer L2 ou L4) [JURISTE]
5. **Q-D3-5** : critère d'acceptation de la « restauration indépendante » : restauration d'**une** pharmacie sans effet sur les autres, avec quel délai cible (RTO) et quelle perte de données tolérée (RPO) ?

## 7. Conséquences selon la réponse [PROPOSITION]

- **Réponse « L1/L2 minimum »** : O1 et O4 restent pleinement ouvertes ; O3 exige une instance par pharmacie (coût), O2 se discute au cas par cas.
- **Réponse « L3 admissible »** : O3 et O2 deviennent des options de plein droit pour le SaaS ; exigence de tests d'isolation renforcés (PT-13, contrôles d'isolation) et de rôles par database.
- **Réponse « L4 requis dans certains cas »** : le mode sur site couvre le besoin ; en SaaS, une offre dédiée serait nécessaire (coût).
- Dans tous les cas : l'outillage de sauvegarde/restauration devra traiter **une pharmacie parmi plusieurs** (aujourd'hui : un environnement à pharmacie unique).

## 8. Ce que ce document ne fait pas

- Il ne modifie ni `MATRICE_DECISIONS_D1_D86_v1.3.3.md`, ni le registre des points ouverts, ni D3. **D3 n'est pas déclarée résolue.**
- Il ne modifie aucun code, schéma, migration, dépendance ou configuration.
- Il ne valide aucun moteur et ne tranche pas ARB-01.

*Fin de la clarification D3 v1.0 — analyse uniquement, aucune décision, aucun code.*
