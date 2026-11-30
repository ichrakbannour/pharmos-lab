# Vérification d'identité du référentiel commun GO P0 — quatre livrables v1.3.2

**Date : 30/11/2026**  
**Périmètre :** comparaison du bloc commun `RÉF-1` à `RÉF-10` dans les quatre livrables suivis dans `03_RAPPORTS_AUDIT`.  
**Verdict :** identité exacte confirmée dans les quatre copies GitHub contrôlées.

## 1. Fichiers et preuves

| Livrable | Fichier | Blob Git contrôlé |
|---|---|---|
| Rapport d'audit final de cohérence | `RAPPORT_AUDIT_FINAL_COHERENCE_PHARMOS_v1.3.2.md` | `fa765d183dc3346665587e8eecb678f8ad6b9886` |
| Plan directeur de finalisation | `PLAN_DIRECTEUR_FINALISATION_PHARMOS_v1.3.2.md` | `a5601d59d539b0babb8c9e8eef2d73ca9fc643c5` |
| Registre d'actions publié | `REGISTRE_ACTIONS_PHARMOS_v1.3.2.md` | `8a25ebe391962147f5f79dd63a4241762a0bbb3f` |
| Tableau de synthèse GO P0 | `TABLEAU_SYNTHESE_GO_P0_PHARMOS_v1.3.2.md` | `95f8ea8d057ed47b863d5265318f83c276fe5340` |

Le bloc comparé commence à `### RÉF-1 — Statut du GO P0` et se termine juste avant la section propre à chaque livrable qui suit `### RÉF-10`. Sa longueur est de **20 445 caractères** dans chacun des quatre fichiers. Comparaison exacte des chaînes récupérées depuis GitHub : **les quatre blocs sont identiques, caractère par caractère**.

## 2. Portée du référentiel commun

Le bloc commun contient :
- RÉF-1 : GO P0 conditionnel, proposé, non autorisé à la date des livrables ;
- RÉF-2 : conditions C-01 à C-08 et niveaux d'application N1 à N4 ;
- RÉF-3 à RÉF-10 : règles communes de séquencement, dépendances, critères, preuves, priorités et interprétation des conditions.

L'identité des quatre blocs élimine, pour ce périmètre, le risque de divergence rédactionnelle entre rapport, plan, registre et synthèse.

## 3. Limites et articulation avec les décisions postérieures

- Ce contrôle prouve l'identité documentaire des quatre blocs ; il ne valide pas les hypothèses métier, juridiques, techniques ou les preuves qu'ils décrivent.
- Les documents v1.3.2 sont des livrables historiques du référentiel P0. Les décisions PO des 20–28/11 et le tableau de pilotage du 30/11 restent applicables lorsqu'ils apportent des précisions ou des supersessions postérieures.
- La source du registre v1.3.11 retrouvée dans l'archive ajoute des annotations historiques, mais déclare ne modifier aucun statut ni créer d'action. Le référentiel commun qu'elle conserve est explicitement nommé « v1.3.2 ».
- Cette identité n'autorise ni P0, ni prototype, ni développement, ni Lot 0, ni migration, ni déploiement.

## 4. Conclusion

**Contrôle documentaire réussi sur le périmètre RÉF-1 à RÉF-10.** Les quatre copies du dépôt sont strictement alignées. Aucun correctif n'est nécessaire sur ce bloc. Aucun statut, décision PO ou GO technique n'est modifié.
