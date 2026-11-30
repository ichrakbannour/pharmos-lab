# PHARM’OS — Vérification de concordance EXT02 / EXT05 après intégrations PO

**Date :** 30/11/2026  
**Dépôt de référence :** `ichrakbannour/pharmos-lab`, branche `main`.  
**Périmètre :** vérification de la couverture structurelle des sources archivées EXT02 v1.0.6 et EXT05 v1.0.7 par les copies courantes, puis contrôle des intégrations documentaires déjà publiées.  
**Nature :** audit documentaire en lecture ; aucun changement fonctionnel ou technique.

## 1. Sources et empreintes

| Élément | Source archive | Copie courante vérifiée |
|---|---|---|
| EXT02 | `docs/EXT02_RH_TEAM_MANAGEMENT_v1.0.6.md` — 94 301 octets, 947 lignes, SHA-256 `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0` | `02_EXTENSIONS/EXT02_RH_TEAM_MANAGEMENT.md` — 872 lignes, Git blob `58084f812f55bac8fb25302f051db2cb531730f0` |
| EXT05 | `docs/EXT05_ANNULATIONS_RETOURS_DELEGATIONS_v1.0.7.md` — 94 849 octets, 917 lignes, SHA-256 `8463d88484ca3dd9787236bd27aacfe6aea06fbb05c55ffabc66fb2cce577e96` | `02_EXTENSIONS/EXT05_ANNULATIONS_RETOURS_DELEGATIONS.md` — 864 lignes, Git blob `6ae0446582516cac499268e2e391ceddcfed2de2` |

Les compteurs 805 lignes (EXT02) et 826 lignes (EXT05) encore visibles dans certains rapports/addenda décrivent un état antérieur aux intégrations sélectives du 29/11. Les compteurs actuels sont 872 et 864. Les Git blob SHA ci-dessus sont ceux des copies courantes vérifiées ; les SHA-256 sont ceux des fichiers bruts de l’archive et ne sont pas directement comparables.

## 2. Contrôle structurel des sections

### 2.1 EXT02 — 13 sections principales conservées

Les 13 sections principales de la source v1.0.6 sont présentes dans la copie courante :
1. Architecture fonctionnelle RH
2. Modèle de données
3. Relations avec les autres modules
4. Workflows
5. Système de planning
6. Gestion des congés et absences
7. Caisses nominatives
8. Système de KPI et d’évaluation
9. Intégration PHARM’OS AI
10. Tableau de bord RH
11. Sécurité, confidentialité et permissions RH
12. Plan de développement et de tests
13. Risques et décisions

Les sous-sections de référence sont également conservées. La copie courante comporte en plus :
- **§7.7 — Journée comptable et clôture des sessions — décisions PO QPF du 10/11/2026** ;
- **§9.4 — Alertes PHARM’OS CONTROL & AUDIT — décisions PO E, F et I du 10/11/2026**.

Ces ajouts sont l’intégration sélective des décisions déjà documentées, et non de nouvelles décisions D. Les points non arbitrés ne sont pas promus.

### 2.2 EXT05 — 11 sections principales conservées

Les 11 sections principales de la source v1.0.7 sont présentes dans la copie courante :
1. Architecture fonctionnelle
2. Écrans et workflows
3. Tables et relations
4. Règles métier
5. Permissions et délégation
6. Dépendances avec les autres modules
7. Impacts sur la comptabilité et les stocks
8. Exigences réglementaires
9. Matrice de tests
10. Décisions nécessitant arbitrage
11. Position dans le plan de développement

Les sous-sections de référence sont conservées. La copie courante comporte en plus **§4.9 et ses cinq sous-sections** :
- §4.9.1 — rupture fournisseur, vente payée mais non livrée ;
- §4.9.2 — opérations financières finalisées ;
- §4.9.3 — avances, annulation et non-retrait ;
- §4.9.4 — paiements fractionnés, montant affecté et rendu ;
- §4.9.5 — permission financière corrective proposée.

Ces compléments reflètent les clarifications PO consignées le 29/11. Ils ne ferment pas les permissions encore à arbitrer et ne valent pas preuve d’implémentation.

## 3. Concordance métier et priorité des décisions

### 3.1 EXT02

| Sujet | État dans la copie courante | Réserve maintenue |
|---|---|---|
| Personne / compte / droit et moteur de droits effectifs | Ossature source conservée | Les droits individuels et délégations doivent suivre les décisions PO ; aucun héritage automatique |
| RH, données collaborateur, compétences, planning, congés, laboratoire, KPI, IA | Sections correspondantes présentes | Spécifications, pas preuve de réalisation ; D17–D26 restent proposées |
| Caisses nominatives et sessions | Sections 2.5 et 7 présentes | Distinguer session, journée comptable et période comptable |
| Journée comptable, clôture, blocages, écarts `A_REGULARISER` | Intégrés en §7.7 et détaillés dans l’addendum QPF | QPF-19/QPF-24 ouverts ; nom de permission `cash.accounting_day.close` proposé, non créé ; modèle de données non spécifié |
| Espèces, chèques, cartes, dépôts | Intégrés dans le complément QPF | Contrôles chèques/cartes partiellement ouverts (dont HAR-37) ; aucune validation comptable externe |
| Alertes RH et CONTROL & AUDIT | Intégrées en §9.4 | Les niveaux, cycle et accès sont tracés ; périmètre du pharmacien responsable, audiences, seuils et permissions restent à préciser |
| Paie et conformité RH | Sections présentes | R50 et autres validations légales restent ouverts |

**Conclusion EXT02 :** l’écart métier majeur déjà identifié entre la source et la copie condensée — QPF et alertes E/F/I — est désormais repris dans le document principal et dans son addendum. Il n’est pas nécessaire de réimporter la source v1.0.6 en bloc. L’égalité octet pour octet n’est ni attendue ni revendiquée.

### 3.2 EXT05

| Sujet | État dans la copie courante | Réserve maintenue |
|---|---|---|
| Workflows A–F, opérations correctives, tables et relations | Sections correspondantes présentes | Modèle documentaire ; pas de schéma appliqué |
| Conditions d’éligibilité, transaction tout-ou-rien, idempotence, réintégration, réglementés, contrôle interne | Sections 4.1–4.8 conservées | Les contrôles proposés ne sont pas testés |
| D61 / D66 | Non réactivées | D61 et D66 caduques |
| D74 | Préserve l’octroi individuel explicite | Aucun droit `stock.return.decide` attribué par défaut |
| D75 | Préserve la règle du jour calendaire | Ne pas restaurer une fenêtre historique de 15/30 minutes |
| Décision PO du 20/11 | Exécution immédiate après permission explicite ; pas d’approbation transactionnelle systématique | Aucun pouvoir ADMIN implicite pour le remplaçant |
| Rupture fournisseur, corrections finalisées, avances, paiements fractionnés | Compléments §4.9.1–§4.9.4 intégrés | Règles limitées aux cas spécifiés ; pas d’extension implicite à tous les remboursements |
| `finance.operations.correct` | Présent comme permission proposée | Non créée ; nom, portée, délégation et plafonds à arbitrer |
| Tests et plan | Matrice de tests conservée | Scénarios et lots de développement ne sont pas des résultats de test ni un GO |
| CNAM / mutuelles | Option B maintenue | Tiers payant CNAM/mutuelles exclu de V1 |

**Conclusion EXT05 :** la copie courante conserve la structure de la source et ajoute les clarifications PO postérieures. La source v1.0.7 ne doit pas être réinjectée en bloc, car certaines formulations de délégation et de validation transactionnelle sont dépassées par D74/D75 et la décision PO du 20/11.

## 4. Livrables de référence déjà présents

- [Addendum de comparaison détaillée EXT02/EXT05](../02_EXTENSIONS/ADDENDUM_COMPARAISON_DETAILLEE_EXT02_EXT05_SOURCES_V1_0_6_V1_0_7_20261129.md) — détail des règles QPF omises initialement et des dispositions historiques EXT05 à ne pas réactiver.
- [Addendum QPF / journée comptable EXT02](../02_EXTENSIONS/EXT02_ADDENDUM_RECONCILIATION_QPF_JOURNEE_COMPTABLE_V1_0_6_20261129.md) — blocages de clôture, `A_REGULARISER`, permissions proposées et limites.
- [EXT02 courant](../02_EXTENSIONS/EXT02_RH_TEAM_MANAGEMENT.md).
- [EXT05 courant](../02_EXTENSIONS/EXT05_ANNULATIONS_RETOURS_DELEGATIONS.md).
- [Matrice PO D1–D86 v1.3.5](../04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.5.md).

## 5. Corrections de lecture et actions restantes

1. Les anciens rapports v0.68 et l’en-tête du tableau comparatif EXT02/EXT05 gardent des compteurs de l’état antérieur (805/826 lignes). Ils sont historiques ; les versions courantes vérifiées sont 872/864 lignes.
2. Les copies principales sont des versions condensées enrichies, pas des copies intégrales des fichiers d’archive.
3. Il reste à vérifier les renvois EXT02↔EXT05↔EXT06 sur les permissions de caisse, corrections financières et délégations, sans inventer de permission.
4. QPF-19/QPF-24, HAR-37, HAR-33/HAR-34, R38/R40, les VEF et les arbitrages de permissions restent ouverts selon leurs registres respectifs.
5. Les tests de conception n’ont pas été exécutés dans cette mission. Aucun statut D, R, ARB, PT, QPF, HAR ou VEF n’est modifié par ce rapport.

## 6. Conclusion

La réconciliation documentaire EXT02/EXT05 est **complète au niveau de la couverture des sections principales et de l’intégration des écarts métier déjà identifiés**. Elle ne constitue pas une comparaison textuelle caractère par caractère de chaque paragraphe et ne ferme aucune validation juridique, comptable, technique ou PO encore ouverte.

**Aucune source n’est substituée automatiquement ; aucune intervention technique n’a été effectuée.**
