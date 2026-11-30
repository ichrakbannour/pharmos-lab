# Vérification d'intégrité des liens — index et tableau de pilotage

**Date : 30/11/2026**  
**Périmètre :** `03_RAPPORTS_AUDIT/README.md` et `03_RAPPORTS_AUDIT/TABLEAU_PILOTAGE_DOCUMENTAIRE_COURANT_PHARMOS_20261130.md), comparés à l'arbre Git complet de la branche `main`.

## 1. Résultat

**Tous les liens Markdown locaux contrôlés pointent vers un fichier existant dans le dépôt.**

| Fichier contrôlé | Liens Markdown locaux | Liens manquants |
|---|---:|---:|
| README d'audit | 129 | 0 |
| Tableau de pilotage | 31 | 0 |
| **Total des occurrences** | **160** | **0** |

Le contrôle a pris en compte les chemins relatifs et les segments URL-encodés (notamment les noms commençant par « TRAÇABILITÉ »). Les quatre chemins accentués qui apparaissaient absents lors d'une première comparaison non décodée ont été vérifiés après décodage URI : les quatre fichiers existent bien. Un second passage après ajout du bilan de clôture porte le total vérifié à 160 liens, toujours sans cible manquante.

## 2. Contrôle de présentation associé

- Les séquences de caractères `\n` qui remplaçaient accidentellement des séparateurs de lignes dans le README et le tableau ont été normalisées en vrais retours à la ligne Markdown.
- Une ancienne entrée redondante du contrôle des renvois a été retirée du README.
- Deux entrées d'index pointant vers le même addendum EXT05 ont été regroupées sous une seule référence couvrant R38–R41.
- Les renvois contextuels répétés dans le tableau de pilotage ont été conservés lorsqu'ils servent à documenter plusieurs sections distinctes.

## 3. Limites

Ce contrôle vérifie l'existence des fichiers cibles, pas leur exhaustivité sémantique, leur validité réglementaire, ni la satisfaction des exigences qu'ils décrivent. Il n'exécute aucun test logiciel et ne valide aucun GO.

Aucun statut D, R, ARB, PT, QPF, HAR ou VEF n'est modifié. Aucun document maître métier n'est remplacé.

**Conclusion :** l'index et le tableau de pilotage ne comportent aucun lien local cassé parmi les 160 occurrences contrôlées ; leur mise en forme a été assainie sans modification métier.


## 4. Couverture de l'index des rapports

Un contrôle complémentaire de l'arbre Git complet de la branche `main` a recensé **125 fichiers Markdown au total** dans `03_RAPPORTS_AUDIT/`, dont le README. Les **124 rapports** (README exclu) sont tous référencés dans le README : **0 rapport non indexé**. Le contrôle final des liens compte 129 occurrences dans le README et 31 dans le tableau de pilotage, soit 160, sans cible manquante.


## 5. Recontrôle sur la branche de réconciliation (30/11/2026, après lot CNAM)

Le contrôle a été rejoué sur l'arbre complet de `audit/remediation-documentaire-20261130`, après les ajouts CNAM et la mise à jour des index :
- README d'audit : **148 occurrences** de liens Markdown locaux, **0 cible manquante** ; 139 cibles uniques.
- Arbre Git : **231 fichiers Markdown** dans l'ensemble du dépôt ; arbre non tronqué.
- Branche candidate : 75 commits en avance sur `main`, 0 en retard ; PR #1 toujours ouverte, en brouillon et non fusionnée.

Ce contrôle confirme la résolution des liens locaux du README dans la branche candidate ; il ne valide ni le contenu juridique des pièces, ni leur exhaustivité, ni un GO.
