# PHARM'OS — État documentaire de l'architecture cible

**Date :** 28/11/2026  
**Statut :** synthèse de traçabilité documentaire — **NON VALIDÉE comme architecture technique de réalisation**.  
**Autorité :** ne remplace ni les décisions PO ni le dossier de conception v1.2.1.

## 1. Sources de référence contrôlées

1. `01_CONCEPTION/CONCEPTION_PHARMOS_v1.2.1.md`, notamment §5.1, §7.2, §12 et §13.1–13.4.
2. `04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.5.md`, notamment D2, D3, D15 et D72.
3. `02_EXTENSIONS/EXT06_CATALOGUE_GOUVERNANCE_FINANCE_v1.1.md`, notamment §1.4 et §10.10, à lire comme version historique soumise à revue.
4. Les addenda PO plus récents, dont la décision de réconciliation du 28/11/2026, lorsqu'ils traitent explicitement le sujet.

Le dossier de conception v1.2.1 indique lui-même qu'il est soumis à validation humaine et **non validé dans son ensemble**. La présente synthèse conserve cette limite.

## 2. Socle métier et de déploiement

### 2.1 Deux modes, un même cœur

La conception §5.1 décide deux modes :

- **Mode A — SaaS :** hébergement centralisé APEX, multi-pharmacies, abonnements/licences, sauvegardes et mises à jour centralisées, console Super Admin.
- **Mode B — local / On-Premises :** installation sur poste ou serveur de la pharmacie, base et fichiers locaux, sauvegardes locales, administration locale et mises à jour contrôlées ; aucune dépendance permanente à APEX.

La règle de produit indiquée est une seule base de code, un même cœur, les mêmes règles fonctionnelles et les mêmes mécanismes de sécurité. L'architecture Cloudflare de la v1.1 est signalée comme non compatible en l'état avec le mode local (§5.1 et INC-39).

### 2.2 Isolation des pharmacies — décision PO

**D3 est ARBITRÉE** dans la matrice PO v1.3.5 :

- chaque pharmacie possède sa propre base de données physiquement distincte ;
- aucune mutualisation des tables métier entre pharmacies ;
- plusieurs bases peuvent résider sur un même serveur ou une même infrastructure ;
- aucun serveur physique dédié par pharmacie n'est exigé ;
- la même règle s'applique en SaaS et en installation locale.

La colonne `tenant_id` est conservée en défense en profondeur et pour la portabilité entre modes. Cette décision porte sur la séparation des bases ; elle ne choisit pas le moteur.

### 2.3 Répartition proposée des bases

La conception §7.2 décrit le modèle documentaire suivant :

- une **base d'instance** pour les tenants, utilisateurs, memberships, sessions, abonnements/licences et journaux de plateforme ;
- une **base d'officine par pharmacie** pour les données métier, paramètres, appareils, journaux et événements métier ;
- des référentiels APEX diffusés sous forme de paquets versionnés/signés.

En mode SaaS, la base d'instance est centrale et chaque pharmacie dispose de sa base distincte. En mode local, une base d'instance locale et une base distincte par pharmacie installée sont décrites.

Ce schéma est la répartition proposée par la conception ; ses modalités techniques restent soumises aux points ouverts indiqués ci-dessous.

## 3. Décisions, propositions et points ouverts

| Sujet | État documentaire | Conséquence |
|---|---|---|
| D3 — séparation physique des bases par pharmacie | **ARBITRÉE** (matrice PO v1.3.5) | Exigence de conception à respecter dans les deux modes |
| D2 — choix d'hébergement | **À RÉEXAMINER** | Le mode local est obligatoire ; l'architecture Cloudflare v1.1 ne suffit pas pour le couvrir |
| D15 — précision multi-officines / `sites` | **À RÉEXAMINER (précision)** | Ne pas assimiler dépôts/annexes d'une pharmacie à des pharmacies distinctes |
| ARB-01 — moteur de base | **OUVERT** | Aucun moteur ne peut être présenté comme décision PO |
| PT-13 — comparatif technique du moteur | **À instruire** | Comparaison et prototypes requis avant choix |
| §13.2 — architecture technique portable | **[TECH, à valider]** dans la conception | Schéma cible, non architecture validée |
| T1–T3, T5–T10 | **TECH / RECO / prototype ou validations requis** selon la ligne | Ne pas les transformer en décisions métier arbitrées |

La recommandation Node.js + SQLite évoquée dans la conception n'est pas une décision. PostgreSQL ou une autre option restent possibles selon l'arbitrage ARB-01 et les résultats de PT-13.

## 4. Principes de sécurité et d'exploitation décrits

La conception §12 décrit notamment :

- MFA TOTP obligatoire pour le Super Admin et les administrateurs ;
- droits effectifs contrôlés côté serveur et tests d'API directs ;
- routage de la base à partir de la pharmacie de la session authentifiée, jamais d'un identifiant de pharmacie fourni librement par le client ;
- refus si la pharmacie de session est inconnue, suspendue ou non autorisée ;
- sauvegarde indépendante par base, restauration sans effet sur les autres bases et vérification d'intégrité ;
- migrations exécutées séparément sur chaque base, avec version par base et sauvegarde préalable ;
- journaux chaînés, contrôle d'immutabilité, protection CSRF/CSP, limitation de débit et gestion des secrets hors frontend/journaux.

Ces éléments sont des exigences et propositions consignées dans le dossier de conception. Leur présence documentaire ne constitue pas une preuve de réalisation, de test ni de conformité de l'application actuelle.

## 5. Lacunes documentaires et techniques identifiées

1. Le dossier autonome `05_ARCHITECTURE/` ne contenait jusqu'ici que son README ; la présente synthèse est le premier inventaire source-backed de ce dossier, pas une architecture technique approuvée.
2. La conception v1.2.1 cite une `MATRICE_DEPLOIEMENT_SAAS_ONPREMISE_v1.2.1.md` qui n'a pas été retrouvée dans l'arborescence GitHub contrôlée.
3. Les preuves attendues pour le routage, l'isolation, les sauvegardes/restaurations et les migrations (MOF, DEP, BKP, UPD, PT) ne sont pas établies par la seule conception.
4. L'architecture technique cible (§13.2) et l'organisation du code (§13.4) restent marquées [TECH] ; elles ne doivent pas être interprétées comme l'architecture effectivement déployée.
5. Le statut D15 et le choix du moteur restent ouverts ; aucun arbitrage ne doit être inféré de la représentation graphique ou des exemples de la conception.

## 5 bis. Pièces v1.2.1 citées : retrouvées dans l'archive source

Le contrôle récursif de `pharmos-lab/main` avait confirmé l'absence des cinq fichiers dans le dépôt. Une vérification complémentaire de l'archive utilisateur `PHARMOS_SOURCE_EXPORT_20261127(1).zip` les a ensuite retrouvés dans `PHARMOS_SOURCE_EXPORT_20261127/docs/`.

L'archive compte 1 917 entrées, passe le test ZIP et son SHA-256 recalculé est `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`. Les empreintes SHA-256 de chacun des cinq fichiers extraits correspondent aux empreintes publiées dans les rapports d'audit historiques v1.3.1/v1.3.2.

| Fichier cité par la conception | État vérifié dans l'archive | SHA-256 |
|---|---|---|
| `JOURNAL_MODIFICATIONS_v1.2.1.md` | RETROUVÉ — 58 882 octets | `21d6276cd5a8c8c61ef60696492172f9f18addd44177ea557428c8f9db14448b` |
| `RAPPORT_VALIDATION_CROISEE_v1.2.1.md` | RETROUVÉ — 10 771 octets | `f33a7908dc45c93a09e778eeccfbd57872641d661256092eb3c33e37333b6cb5` |
| `RAPPORT_AUDIT_COHERENCE_v1.2.1.md` | RETROUVÉ — 38 248 octets | `8867bf8f0012f4c1e522c866566f6a4b11ec4432b411ee808f47fdbb721c7b35` |
| `MATRICE_DEPLOIEMENT_SAAS_ONPREMISE_v1.2.1.md` | RETROUVÉ — 35 962 octets | `b14ffcf800bb710928835643f808cbc4443e7ba46bf1c5766ab6697548454308` |
| `REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.1.md` | RETROUVÉ — 40 779 octets | `c9d4185914460d4c768256aa01474fe0bc58d8afe1623c3597ccec11c16c6a15` |

**État précis :** les sources sont retrouvées et authentifiées dans l'archive, mais ne sont pas encore publiées individuellement dans `pharmos-lab`. Le [manifeste de récupération](../01_CONCEPTION/MANIFESTE_RECUPERATION_LIVRABLES_V1_2_1_20261128.md) conserve les tailles et empreintes vérifiées.

La publication dans le dépôt devra être une copie octet pour octet, sans réécriture. La récupération n'emporte aucune validation du contenu : les décisions PO et addenda postérieurs prévalent toujours.

## 6. Conditions avant toute promotion en architecture active

- retrouver ou reconstruire, à partir de sources authentifiées, la matrice de déploiement et les pièces de validation manquantes ;
- résoudre ARB-01 après comparatif PT-13, sans préjuger du moteur ;
- préciser D15 et les frontières instance/officine/référentiels ;
- produire les contrats de routage, isolation, migration, sauvegarde/restauration, licences et mode local ;
- rattacher chaque exigence à une preuve réelle et à un statut explicite ;
- obtenir les validations PO et techniques requises.

Aucune de ces étapes n'est réputée accomplie par la présente synthèse.

## 7. Gouvernance

Cette synthèse :

- ne modifie aucune décision D1–D86 ;
- ne ferme pas D2, D15 ou ARB-01 ;
- ne choisit pas SQLite, PostgreSQL, Cloudflare ou Node.js ;
- n'autorise aucun développement, prototype, test, migration, build, déploiement ou intervention DEMO ;
- ne remplace pas le dossier de conception v1.2.1, qui reste historique et non validé dans son ensemble.

---
**Fin de la synthèse documentaire architecture.**


## 8. Addendum de contrôle des versions sources — 29/11/2026

Un contrôle plus approfondi de l'archive source du 27/11 a retrouvé le dossier maître `CONCEPTION_PHARMOS_v1.2.16.md` (23/11/2026, 222 926 octets, SHA-256 `0649386a0481bfbb5dc4d23660fe03a155f464214f5a629288b8b011d1cdb2d9`). Il est plus récent que la v1.2.1 actuellement copiée dans GitHub. La v1.2.16 reste explicitement soumise à validation humaine et non validée dans son ensemble ; elle n'est pas encore publiée individuellement dans le dépôt. Elle contient les harmonisations documentaires des versions intermédiaires v1.2.2 à v1.2.15, dont la mise à jour de D40, et ne doit pas être assimilée à la seule correction d'identification documentaire de sa propre version v1.2.16.

Le même contrôle a identifié dans l'archive des versions plus récentes d'EXT02 (v1.0.6), EXT03 (v1.1), EXT05 (v1.0.7) et EXT06 (v1.1.6). Leur comparaison avec les fichiers GitHub et les arbitrages PO v1.3.5 reste à conduire avant toute publication ou promotion. EXT04 de l'archive reste une proposition v1.0 et ne remplace pas le fichier GitHub enrichi après arbitrage option B.

En conséquence, les sections précédentes de la présente synthèse restent une analyse documentaire construite sur les sources alors contrôlées ; elles ne doivent pas être considérées comme un différentiel exhaustif de toutes les versions retrouvées dans l'archive. Voir [audit documentaire global v0.51](../03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.51.md). Aucune validation de conception ni autorisation technique nouvelle n'en découle.


## 9. Sources d'architecture du 23/11 retrouvées et publiées — statut d'autorité

Deux documents présents dans l'archive source ont été publiés individuellement dans ce dossier après contrôle de provenance :

1. [Clarification architecturale D3 v1.0](CLARIFICATION_ARCHITECTURALE_D3_PHARMOS_v1.0.md), source du 23/11/2026, 11 400 octets, SHA-256 `02233934a773c6278f7fa6a4ba6297f896459665419440236181f354591ba2d1`. Il s'agit d'une analyse des lectures L1–L4 ; elle indique expressément qu'elle ne tranche pas D3 et ne ferme pas ARB-01.
2. [Recommandation technique d'architecture cible v1.0](ARCHITECTURE_CIBLE_PHARMOS_RECOMMANDATION_v1.0.md), source du 23/11/2026, 8 523 octets, SHA-256 `d6a7430993ba89fcf4f399172600caa33c46f710c601ff1af891de64ebe28e9e`. Elle recommande O4 (ports/adaptateurs) avec O1 (Node + SQLite fichier) comme socle de travail, mais précise que PT-13 n'est pas exécuté et que la recommandation doit être consignée par le PO.

**Lecture impérative :** ces documents sont des analyses/recommandations techniques sous délégation, pas des arbitrages PO. La recommandation SQLite n'est pas un choix de moteur approuvé. La décision D3 porte sur une base physiquement distincte par pharmacie et ne choisit pas SQLite, PostgreSQL ou D1. **ARB-01 reste OUVERT ; PT-13 NON EXÉCUTÉ ; A-JUR-01 non obtenu** dans les sources examinées.

Les chiffres P61 cités dans la recommandation (93 tests, tests V-7, six officines entrelacées, mesures de sauvegarde/restauration sur un fichier de 11 Mo) restent des constats historiques de cette pièce. Ils n'ont pas été rejoués dans cette mission et ne valent ni validation actuelle de PR-0, ni résultat PT-13, ni preuve de restauration indépendante d'une officine au sein d'un parc multi-officines.

Deux autres pièces citées restent non publiées individuellement : `ETUDE_ARCHITECTURE_ARB01_PHARMOS_v1.0.md` (étude comparative, 18 590 octets, SHA-256 `670f7ecc268316f1f080fd3c89ece0c07ec6020824de010c085a4195e1f6d621`) et `A-JUR-01_QUESTIONS_JURIDIQUES_PHARMOS_v1.0.md` (dossier préparatoire, 14 815 octets, SHA-256 `e46627851fcfd920a1e43c0420cd5c78d5effc2fd057b56cc9b5003f1d604312`). Le second n'est pas un avis juridique ; aucun juriste désigné ni avis obtenu n'est attesté par ce document.

Voir [audit documentaire global v0.54](../03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.54.md) et le [README Architecture](README.md).
