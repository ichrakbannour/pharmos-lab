# PHARM'OS — Audit documentaire global v0.47

**Date :** 28/11/2026  
**Périmètre :** récupération et authentification des cinq livrables complémentaires de la conception v1.2.1 ; correction du constat v0.46 ; traçabilité dans le dépôt documentaire.  
**Statut :** audit documentaire et contrôle d'intégrité des fichiers ; aucune validation technique ou fonctionnelle.

## 1. Correction du constat v0.46

L'audit v0.46 concluait que les cinq livrables cités par la conception v1.2.1 étaient absents de l'arborescence GitHub. Ce constat était exact pour le dépôt `pharmos-lab/main`, mais ne devait pas être interprété comme une perte des sources.

La recherche dans les archives utilisateur a retrouvé l'archive `PHARMOS_SOURCE_EXPORT_20261127(1).zip`. Son intégrité et les empreintes des cinq fichiers ont été contrôlées directement. **Les cinq documents sont présents et authentifiés dans cette archive.** Le v0.46 est donc supersédé sur le statut de récupération ; il reste exact sur leur absence de GitHub à la date de son contrôle.

## 2. Contrôle de l'archive source

| Contrôle | Résultat |
|---|---|
| Archive | `PHARMOS_SOURCE_EXPORT_20261127(1).zip` |
| Taille | 47 582 269 octets |
| Entrées ZIP | 1 917 |
| Test ZIP | OK |
| SHA-256 recalculé | `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef` |
| Répertoire interne | `PHARMOS_SOURCE_EXPORT_20261127/docs/` |

## 3. Cinq livrables retrouvés et authentifiés

Les SHA-256 recalculés sur les fichiers extraits correspondent exactement aux empreintes publiées dans les rapports d'audit historiques v1.3.1/v1.3.2.

| Fichier | Taille | SHA-256 |
|---|---:|---|
| `JOURNAL_MODIFICATIONS_v1.2.1.md` | 58 882 octets | `21d6276cd5a8c8c61ef60696492172f9f18addd44177ea557428c8f9db14448b` |
| `RAPPORT_VALIDATION_CROISEE_v1.2.1.md` | 10 771 octets | `f33a7908dc45c93a09e778eeccfbd57872641d661256092eb3c33e37333b6cb5` |
| `RAPPORT_AUDIT_COHERENCE_v1.2.1.md` | 38 248 octets | `8867bf8f0012f4c1e522c866566f6a4b11ec4432b411ee808f47fdbb721c7b35` |
| `MATRICE_DEPLOIEMENT_SAAS_ONPREMISE_v1.2.1.md` | 35 962 octets | `b14ffcf800bb710928835643f808cbc4443e7ba46bf1c5766ab6697548454308` |
| `REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.1.md` | 40 779 octets | `c9d4185914460d4c768256aa01474fe0bc58d8afe1623c3597ccec11c16c6a15` |

Le manifeste détaillé est publié ici : [Manifeste de récupération des livrables v1.2.1](../01_CONCEPTION/MANIFESTE_RECUPERATION_LIVRABLES_V1_2_1_20261128.md).

## 4. État de publication

- **Archive :** retrouvée, test ZIP réussi, empreinte globale vérifiée.
- **Fichiers :** 5/5 retrouvés, 5/5 empreintes SHA-256 conformes aux empreintes historiques.
- **Dépôt GitHub :** les cinq fichiers ne sont pas encore publiés individuellement dans `01_CONCEPTION/`.
- **Contenu :** aucune réécriture ni correction de ces sources n'a été effectuée pendant le contrôle.

La prochaine opération documentaire est leur copie octet pour octet dans le dossier canonique, suivie d'un nouveau calcul SHA-256 sur les fichiers publiés et d'un contrôle des liens. Une publication n'aurait pas pour effet de valider la conception v1.2.1 : les décisions PO et addenda postérieurs prévalent.

## 5. Rappels de gouvernance

- D3 reste arbitrée : base physiquement distincte par pharmacie.
- D2 et D15 restent à réexaminer selon la matrice PO v1.3.5.
- ARB-01 reste ouvert ; aucun moteur de base n'est choisi.
- Architecture technique non validée.
- PR-0 STOCK : NON VALIDÉ ; phase 2 SUSPENDUE ; migration 0022 NON CRÉÉE.

Aucun code, test, build, base, migration, DEMO, service, PM2/systemd, nettoyage ou réparation système n'a été modifié ou exécuté. Aucun pourcentage de progression fonctionnelle n'est modifié.

---
**Fin de l'audit v0.47.**
