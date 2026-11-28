# PHARM'OS — Audit documentaire global v0.45

**Date :** 28/11/2026  
**Périmètre :** complétude du référentiel GitHub, traçabilité des sources originales, état des dossiers Architecture et Prompts Genspark, cohérence des index.  
**Statut :** audit documentaire en lecture seule des contenus et arborescences GitHub ; aucune validation technique ou fonctionnelle.

## 1. Constat — dossier Prompts Genspark non alimenté

Le dossier `06_PROMPTS_GENSPARK/` ne contient actuellement que son `README.md`. Aucun prompt, mission, version de prompt, rapport d'exécution ou historique d'envoi n'y est publié.

Le README décrit les catégories destinées à être centralisées (développement, audit, correction, validation et historique), mais ne précise pas que le dossier est encore vide de ces livrables. Il existe donc un écart entre la fonction annoncée et le contenu réellement disponible.

**Conséquence :** le dépôt ne permet pas aujourd'hui de retrouver, depuis un référentiel unique, le prompt exact transmis à Genspark, sa version, le résultat attendu et le rapport qui clôt la mission. Cela entretient le risque de dispersion entre conversations, environnements et dépôts.

**Correction documentaire :** le README du dossier est clarifié pour distinguer l'objectif futur de l'état réel. Aucun prompt n'est inventé ou reconstitué.

## 2. Constat — dossier Architecture : inventaire, pas architecture de réalisation

L'arborescence `05_ARCHITECTURE/` contient deux fichiers :
- `README.md` ;
- `ETAT_ARCHITECTURE_DOCUMENTAIRE_20261128.md`.

Ce dernier est explicitement une synthèse de traçabilité non validée comme architecture technique de réalisation. Il établit correctement D3 comme arbitrée, maintient D2/D15 et ARB-01 ouverts, et identifie l'absence de la matrice de déploiement SaaS/On-Premises citée par la conception.

**Conséquence :** le dossier Architecture est correctement amorcé, mais ne contient pas encore les contrats techniques détaillés ni les preuves d'architecture active (routage tenant, cycle de vie des bases, sauvegarde/restauration, migrations multi-bases, mode local autonome, licences et mise à jour).

**Règle maintenue :** ne pas présenter cette synthèse comme architecture approuvée ; ne choisir aucun moteur ni aucune technologie par déduction.

## 3. Contrôle du miroir des sources originales

L'arborescence du miroir `07_SOURCES_ORIGINALES/EXPORT_SOURCES_AUDIT_PHARMOS_20261127/` a été parcourue récursivement. Le décompte observé est :

| Sous-dossier | Fichiers |
|---|---:|
| `1_MATRICE_D1_D86` | 14 |
| `2_REGISTRE_P81` | 1 |
| `3_EXT03_v1.1_ET_AUDIT/AUDIT_EXT03_v1.1` | 8 |
| `4_DECISIONS_STOCK_P82_P91` | 19 |
| **Total** | **42** |

Le décompte correspond aux 42 entrées annoncées par le manifeste. Le manifeste rapporte également le contrôle des empreintes Git blob 42/42 ; le présent contrôle d'arborescence confirme le nombre et la présence des quatre groupes attendus, sans refaire un calcul SHA-256 à partir du ZIP source.

## 4. Index et navigation

- Le README racine renvoie correctement à l'audit v0.44 comme dernier audit.
- Le README `03_RAPPORTS_AUDIT` présente encore v0.42 en tête de son bloc d'historique, alors que v0.44 est référencé plus bas. L'ordre de navigation est donc trompeur.
- L'index de conception référence bien l'addendum du 28/11.
- L'index Architecture décrit correctement la synthèse disponible comme non validée.
- L'index Extensions distingue EXT06 v1.0 canonique de la copie historique v1.1.

**Correction documentaire :** ajout de v0.45 en tête de l'index des audits ; clarification de l'état vide du dossier Prompts Genspark.

## 5. État de référence consolidé

| Domaine | État au contrôle |
|---|---|
| Référentiel central | `pharmos-lab`, branche `main` |
| Sources originales | 42 fichiers présents dans le miroir |
| Prompts Genspark | Aucun prompt publié dans le dossier dédié |
| Architecture | Synthèse documentaire présente ; architecture technique non validée |
| Matrice de déploiement SaaS/On-Premises | Non retrouvée dans l'arborescence contrôlée |
| D3 | Arbitrée : une base physiquement distincte par pharmacie |
| D2 / D15 / ARB-01 | À réexaminer / ouverts selon les documents de référence |
| PR-0 STOCK | NON VALIDÉ |
| Phase 2 | SUSPENDUE |
| Migration 0022 | NON CRÉÉE |

## 6. Limites opérationnelles

Contrôle limité aux fichiers et arborescences accessibles sur GitHub. Aucun accès à l'environnement Genspark ni vérification du contenu réel de `/home/user/webapp` dans cette mission.

Aucun code, test, build, base, migration, DEMO, service, PM2/systemd, nettoyage ou réparation système n'a été modifié ou exécuté. Aucun pourcentage de progression fonctionnelle n'est modifié.

---
**Fin de l'audit v0.45.**
