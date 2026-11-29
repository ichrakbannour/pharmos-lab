# PHARM'OS — Manifeste de récupération des livrables v1.2.1

**Date du contrôle :** 28/11/2026  
**Source :** archive utilisateur `PHARMOS_SOURCE_EXPORT_20261127(1).zip`, répertoire interne `PHARMOS_SOURCE_EXPORT_20261127/docs/`.  
**Statut :** fichiers retrouvés dans l'archive et empreintes SHA-256 vérifiées ; publication individuelle dans le dépôt documentaire restant à effectuer.

## 1. Intégrité de l'archive

| Contrôle | Résultat |
|---|---|
| Taille | 47 582 269 octets |
| Entrées ZIP | 1 917 |
| Test ZIP | OK, aucune entrée corrompue détectée |
| SHA-256 archive | `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef` |

## 2. Livrables v1.2.1 retrouvés et vérifiés

Pour chaque fichier, le SHA-256 recalculé sur les octets extraits correspond exactement à l'empreinte déjà enregistrée dans les rapports d'audit historiques v1.3.1/v1.3.2.

| Fichier | Taille (octets) | SHA-256 vérifié |
|---|---:|---|
| `JOURNAL_MODIFICATIONS_v1.2.1.md` | 58 882 | `21d6276cd5a8c8c61ef60696492172f9f18addd44177ea557428c8f9db14448b` |
| `RAPPORT_VALIDATION_CROISEE_v1.2.1.md` | 10 771 | `f33a7908dc45c93a09e778eeccfbd57872641d661256092eb3c33e37333b6cb5` |
| `RAPPORT_AUDIT_COHERENCE_v1.2.1.md` | 38 248 | `8867bf8f0012f4c1e522c866566f6a4b11ec4432b411ee808f47fdbb721c7b35` |
| `MATRICE_DEPLOIEMENT_SAAS_ONPREMISE_v1.2.1.md` | 35 962 | `b14ffcf800bb710928835643f808cbc4443e7ba46bf1c5766ab6697548454308` |
| `REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.1.md` | 40 779 | `c9d4185914460d4c768256aa01474fe0bc58d8afe1623c3597ccec11c16c6a15` |

## 3. Complément — version ultérieure du registre retrouvée

Le contrôle approfondi de la même archive a également retrouvé `REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md` dans le même répertoire `docs/` :
- taille : 72 086 octets ;
- SHA-256 : `5bd149551ce4d4ba7cfa1bb485d74f0cf8e0257b414b81025d557b29d7e65313` ;
- version datée du 11/11/2026, ultérieure à la v1.2.1 ;
- correctif terminologique uniquement, sans changement de règle, décision, statut ou identifiant ;
- totaux historiques inchangés : 90 points, 89 ouverts, 1 fermé.

Cette version maintient ARB-03 ouvert. Ce statut est devenu obsolète après l'arbitrage PO du 27/11/2026 sur D6/D37/D44 (option B). L'original v1.2.13 doit être préservé ; la matrice PO v1.3.5 et l'addendum INC-06/option B prévalent pour l'état courant. Cette pièce supplémentaire n'est pas déclarée publiée individuellement dans GitHub.

## 4. Interprétation

- Les cinq livrables ne sont pas perdus : ils sont présents dans l'archive source contrôlée.
- Ils restent absents de l'arborescence GitHub `pharmos-lab/main` au moment du contrôle.
- La récupération est authentifiée par les empreintes, et non par le seul nom des fichiers.
- Aucun contenu n'a été réécrit, corrigé ou reconstitué pendant ce contrôle.
- Leur publication individuelle dans `01_CONCEPTION/` devra conserver les octets et les empreintes SHA-256 ci-dessus.
- Leur récupération ne valide pas rétroactivement les conclusions techniques ou métier des documents : les statuts courants PO et les addenda postérieurs prévalent.

---
**Fin du manifeste.**
