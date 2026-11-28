# PHARM'OS — Audit documentaire global v0.46

**Date :** 28/11/2026  
**Périmètre :** traçabilité des cinq livrables cités par la conception v1.2.1 ; cohérence des statuts D2/D3/D15 et ARB-01 ; mise à jour du dossier Architecture.  
**Méthode :** contrôle de l'arborescence GitHub complète de la branche `main`, puis lecture des documents canoniques concernés.  
**Statut :** audit documentaire uniquement ; aucune validation technique.

## 1. Résultat du contrôle d'arborescence

L'arbre GitHub récursif de `main` a retourné 147 chemins et n'était pas tronqué. Aucun des cinq fichiers suivants n'apparaît dans le dépôt :

| Fichier cité dans l'en-tête de `CONCEPTION_PHARMOS_v1.2.1.md` | Résultat |
|---|---|
| `JOURNAL_MODIFICATIONS_v1.2.1.md` | ABSENT |
| `RAPPORT_VALIDATION_CROISEE_v1.2.1.md` | ABSENT |
| `RAPPORT_AUDIT_COHERENCE_v1.2.1.md` | ABSENT |
| `MATRICE_DEPLOIEMENT_SAAS_ONPREMISE_v1.2.1.md` | ABSENT |
| `REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.1.md` | ABSENT |

Cette conclusion porte uniquement sur le dépôt `pharmos-lab` contrôlé. Elle ne permet pas de conclure que les fichiers n'existent dans aucune archive, sauvegarde ou autre source. Leur contenu n'a pas été reconstitué.

## 2. Contrôle croisé des décisions

La lecture de `04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.5.md` confirme les statuts repris dans le dossier Architecture :

- **D2 — À RÉEXAMINER :** le mode local est obligatoire ; les choix techniques d'hébergement ne sont pas clos.
- **D3 — ARBITRÉE :** une base physiquement distincte par pharmacie ; cela ne choisit pas le moteur.
- **D15 — À RÉEXAMINER (précision) :** `sites` correspond aux dépôts/annexes d'une même officine, pas à des pharmacies distinctes.
- **ARB-01 — OUVERT :** le moteur de base reste à choisir après comparatif technique PT-13.

Aucune contradiction n'a été constatée entre ces lignes de la matrice v1.3.5 et la synthèse Architecture sur ces quatre points. Aucun arbitrage nouveau n'est requis pour les reproduire fidèlement.

## 3. Corrections documentaires réalisées

1. Le document `05_ARCHITECTURE/ETAT_ARCHITECTURE_DOCUMENTAIRE_20261128.md` contient désormais la liste exacte des cinq pièces absentes, leur fonction annoncée et la méthode requise pour une récupération authentifiée.
2. Le README `05_ARCHITECTURE/README.md` signale explicitement ces cinq absences et rappelle les statuts D2/D3/D15/ARB-01.
3. La règle de provenance est explicite : ne pas reconstruire une source à partir de son titre ou d'une mention dans la conception.

## 4. Conséquences et prochaines actions

- Rechercher les cinq pièces dans une archive ou un export original authentifié, sans présumer qu'elles sont présentes dans les archives déjà versées.
- Si une pièce est retrouvée, comparer son empreinte, sa provenance, sa version et sa date avant publication.
- Si elle n'est pas retrouvée, maintenir l'absence comme lacune documentaire ; ne pas créer un faux document historique.
- Ne pas promouvoir la conception v1.2.1 au rang de référence active tant que les lacunes documentaires et les réconciliations métier/techniques restent ouvertes.
- Ne pas choisir le moteur de base, l'hébergement ou les composants techniques par inférence.

## 5. État de réalisation et limites

| Élément | État |
|---|---|
| Dépôt contrôlé | `ichrakbannour/pharmos-lab`, branche `main` |
| Cinq livrables cités | Absents de l'arborescence contrôlée |
| D2 / D15 | À réexaminer selon matrice v1.3.5 |
| D3 | Arbitrée |
| ARB-01 | Ouvert |
| Architecture technique | Non validée |
| PR-0 STOCK | NON VALIDÉ |
| Phase 2 | SUSPENDUE |
| Migration 0022 | NON CRÉÉE |

Aucun accès à l'environnement Genspark ou à `/home/user/webapp` n'a été réalisé. Aucun code, test, build, base, migration, DEMO, service, PM2/systemd, nettoyage ou réparation système n'a été modifié ou exécuté. Aucun pourcentage de progression fonctionnelle n'est modifié.

---
**Fin de l'audit v0.46.**
