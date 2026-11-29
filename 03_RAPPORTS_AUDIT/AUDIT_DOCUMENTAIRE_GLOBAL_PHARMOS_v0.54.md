# PHARM'OS — Audit documentaire global v0.54

**Date :** 29/11/2026  
**Périmètre :** récupération et hiérarchisation des sources d'architecture du 23/11/2026 relatives à D3, ARB-01, PT-13 et A-JUR-01.  
**Statut :** audit documentaire ; aucune validation d'architecture technique, aucun choix de moteur, aucune autorisation de prototype ou de développement.

## 1. Deux sources d'architecture retrouvées et publiées

Deux documents présents dans l'archive source ont été publiés individuellement dans `05_ARCHITECTURE/`, sans réécriture :

| Document | Taille source | SHA-256 source | Nature |
|---|---:|---|---|
| [Clarification architecturale D3 v1.0](../05_ARCHITECTURE/CLARIFICATION_ARCHITECTURALE_D3_PHARMOS_v1.0.md) | 11 400 octets | `02233934a773c6278f7fa6a4ba6297f896459665419440236181f354591ba2d1` | Analyse des lectures L1–L4 ; ne tranche pas D3 |
| [Recommandation technique d'architecture cible v1.0](../05_ARCHITECTURE/ARCHITECTURE_CIBLE_PHARMOS_RECOMMANDATION_v1.0.md) | 8 523 octets | `d6a7430993ba89fcf4f399172600caa33c46f710c601ff1af891de64ebe28e9e` | Recommandation technique de l'équipe sous délégation P61 ; pas une décision PO |

Les contenus publiés ont été relus après création ; caractères, lignes et fins de fichier correspondent aux sources extraites. Les empreintes SHA-256 ci-dessus sont celles des fichiers sources de l'archive.

## 2. D3 : décision de séparation, moteur toujours non choisi

La décision D3 demeure : **une base de données physiquement distincte par pharmacie**, en SaaS comme en On-Premises ; un serveur partagé est possible ; aucun serveur physique dédié n'est exigé.

La clarification D3 v1.0 décrit quatre lectures :
- L1 : un fichier SQLite indépendant par pharmacie ;
- L2 : une instance de base indépendante par pharmacie ;
- L3 : des bases logiquement séparées dans une instance partagée ;
- L4 : un serveur physique dédié par pharmacie.

Elle indique expressément qu'elle ne tranche pas D3. Elle identifie L3 comme la lecture dont la conformité au mot « physiquement » reste discutée. Ce document est une analyse, pas une nouvelle décision PO.

**Conclusion d'autorité :** D3 ne signifie pas « SQLite imposé ». Elle ne choisit pas le moteur, le type d'instance ni l'adaptateur. Le choix reste dans ARB-01.

## 3. Recommandation O4/O1 : ne pas la transformer en arbitrage

La recommandation technique v1.0 du 23/11 suggère :
- O4 : architecture à ports/adaptateurs, avec noyau indépendant du moteur ;
- O1 : Node.js + SQLite fichier par pharmacie comme socle de travail ;
- garder PostgreSQL ou D1 comme adaptateurs possibles, sous réserve d'études et de tests.

Cette recommandation est expressément révisable, ne modifie pas les documents historiques et précise que PT-13 n'est pas exécuté. Elle ne constitue pas un arbitrage PO. La matrice PO et la décision D3 prévalent sur toute lecture qui présenterait SQLite comme définitivement choisi.

**Statut à conserver :** ARB-01 OUVERT ; aucun moteur approuvé ; O4/O1 = recommandation technique non arbitrée.

## 4. Mesures P61 : preuves historiques, pas validations actuelles

La recommandation v1.0 cite des résultats P61 :
- tests V-7 et six officines entrelacées ;
- 93 tests de conformité ;
- mesures de sauvegarde/restauration sur une seule officine et un fichier d'environ 11 Mo ;
- restauration et vérification sur copies DEMO jetables.

Ces éléments sont rapportés par le document source du 23/11. Ils n'ont pas été rejoués dans cette mission. Ils ne prouvent pas :
- l'état actuel du code ou des services ;
- la restauration indépendante d'une pharmacie parmi plusieurs dans un parc réel ;
- les performances sous charge SaaS ;
- la conformité de PR-0 STOCK ;
- l'exécution ou le succès de PT-13.

Aucune de ces mesures historiques ne peut être présentée comme une validation actuelle ou comme un GO.

## 5. Dépendances non levées : PT-13 et A-JUR-01

Deux pièces supplémentaires ont été retrouvées dans l'archive mais ne sont pas encore publiées individuellement dans GitHub :

| Pièce | Taille | SHA-256 | Statut |
|---|---:|---|---|
| `ETUDE_ARCHITECTURE_ARB01_PHARMOS_v1.0.md` | 18 590 octets | `670f7ecc268316f1f080fd3c89ece0c07ec6020824de010c085a4195e1f6d621` | Étude comparative ; ARB-01 ouvert ; PT-13 non exécuté |
| `A-JUR-01_QUESTIONS_JURIDIQUES_PHARMOS_v1.0.md` | 14 815 octets | `e46627851fcfd920a1e43c0420cd5c78d5effc2fd057b56cc9b5003f1d604312` | Dossier préparatoire de questions ; pas un avis juridique |

L'étude ARB-01 rappelle que le choix du moteur dépend notamment :
- de l'exécution du comparatif PT-13 ;
- de la clarification des exigences D3 pour les bases dans une instance partagée ;
- de l'avis juridique A-JUR-01 sur hébergement, localisation et données de santé ;
- des objectifs d'exploitation, de sauvegarde/restauration et de charge.

A-JUR-01 indique qu'aucun avis juridique n'est acquis et qu'aucun juriste n'est désigné dans le dossier source. Le présent audit n'apporte aucun avis juridique et ne ferme aucune exigence R1/R10.

## 6. État de clôture

- Clarification D3 v1.0 : publiée, analyse seulement.
- Recommandation architecture v1.0 : publiée, recommandation non arbitrée.
- D3 : arbitrée pour la séparation physique des bases, sans choix du moteur.
- ARB-01 : OUVERT.
- PT-13 : NON EXÉCUTÉ dans les sources examinées.
- A-JUR-01 : avis juridique non obtenu dans les sources examinées ; dossier préparatoire non publié individuellement.
- Étude comparative ARB-01 : retrouvée mais non publiée individuellement.
- PR-0 STOCK : NON VALIDÉ ; aucune opération technique, test, build, migration, intervention DEMO/service, nettoyage ou réparation système n'a été effectuée par cet audit.

---
**Fin de l'audit documentaire global v0.54.**
