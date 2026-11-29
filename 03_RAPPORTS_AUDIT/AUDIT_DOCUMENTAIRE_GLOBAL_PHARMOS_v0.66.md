# PHARM'OS — Audit documentaire global v0.66

**Date :** 29/11/2026  
**Périmètre :** matrice PO D1–D86 v1.3.5 ; extensions EXT02 à EXT06 ; décisions PO du 20/11 et clarification TVA du 27/11 ; audits v0.58 à v0.65 et index du dépôt.  
**Nature :** consolidation documentaire et matrice unique des statuts, contradictions de lecture, lacunes de provenance et points ouverts.  
**Limite d'intervention :** aucune modification de code, schéma, test, build, migration, DEMO, service, PM2, systemd ou système.

## 1. Conclusion exécutive

La matrice PO D1–D86 v1.3.5 demeure la référence des statuts. Ses compteurs ne changent pas :

| Statut | Nombre | Portée |
|---|---:|---|
| ARBITRÉES | 20 | D3, D6, D37, D40, D44 et D72–D86 |
| PROPOSÉES | 61 | Non applicables comme décisions PO tant qu'elles ne sont pas arbitrées |
| À RÉEXAMINER | 3 | D2, D10, D15 |
| CADUQUES | 2 | D61, D66 |
| **Total** | **86** | Aucun D87 créé |

**Verdict global :** les extensions constituent des conceptions documentaires partiellement réconciliées, pas un ensemble fonctionnel intégralement validé ni une autorisation de réalisation. Les arbitrages confirmés doivent être appliqués ; les propositions, tests spécifiés et lots futurs ne doivent pas être présentés comme des fonctionnalités livrées ou autorisées.

Les audits v0.59 à v0.65 avaient traité séparément plusieurs écarts. Le présent v0.66 les rassemble dans une matrice unique afin d'éviter de poursuivre des réconciliations isolées sans vue d'ensemble.

## 2. Hiérarchie de référence

En cas de différence, appliquer cet ordre :

1. Décision PO datée et explicite, y compris ses compléments/supersessions.
2. Matrice PO D1–D86 v1.3.5 pour le statut des décisions numérotées.
3. Addendum de réconciliation lorsqu'il précise la lecture d'une extension sans créer de décision.
4. Copie courante d'une extension, dans les limites des décisions PO.
5. Versions d'archive, rapports, propositions, matrices de tests et plans : éléments de traçabilité, jamais arbitrages ni preuves d'exécution par eux-mêmes.

Une décision métier arbitrée ne vaut pas validation juridique, fiscale, comptable ou réglementaire externe. Une spécification de test ne vaut pas test exécuté. Un plan ou un rapport préparatoire ne vaut pas GO technique.

## 3. Matrice unique de réconciliation EXT02–EXT06

| Extension / plage D | Statut PO courant | Réconciliation et points de vigilance | Points ouverts / condition de clôture |
|---|---|---|---|
| **EXT02 — RH & équipes** (D17–D26) | **10 proposées, 0 arbitrée** | La copie publiée v1.0 est consultable. La source d'archive v1.0.6 du 10/11 (947 lignes, 94 301 octets, SHA-256 `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0`) contient des compléments PO QPF sur la journée comptable et les sessions nominatives. Leur lecture est maintenant rétablie dans l'[addendum QPF EXT02 du 29/11](../02_EXTENSIONS/EXT02_ADDENDUM_RECONCILIATION_QPF_JOURNEE_COMPTABLE_V1_0_6_20261129.md), sans remplacer la copie v1.0 ni valider globalement D17–D26. | **QPF-19 reste ouvert** : modèle de la journée comptable et permission exacte permettant à l'ADMIN de la clôturer non définis. Les valeurs de droit du travail, congés, majorations, pointage, conservation RH et exigences réglementaires doivent être instruites. Ne pas promouvoir l'archive v1.0.6 au rang de copie courante sans réconciliation contrôlée. |
| **EXT03 — Ordonnances et prescripteurs** (D27–D43) | **2 arbitrées : D37, D40 ; 15 proposées** | La source EXT03 v1.1 et ses pièces de revue sont dans l'archive miroir ; le contrôle v0.63 a comparé la source et la copie publiée. La révision contrôlée du 29/11 a réintégré dans la copie les précisions D28, D29, D33, D34 et D39 sans promouvoir ces décisions. D37 option B et D40 deux jours comptables prévalent sur les formulations historiques. | R1–R22 restent à instruire. k=5 + suppression secondaire + anti-croisement restent une recommandation documentaire, pas un arbitrage D34. Les scénarios de tests restent des spécifications ; aucun PASS n'est déduit. D27–D36 et D38–D39 restent proposées. |
| **EXT04 — CNAM, conventions, assurances** (D44–D58) | **D44 arbitrée ; D45–D58 proposées** | Option B : remboursement par l'assuré et support des conventions privées dans le périmètre métier V1 ; aucune convention active par défaut. Tiers payant CNAM et mutuelles hors V1. L'addendum v0.65 clarifie les sections détaillées, les écrans, tables, calculs, permissions, tests et lot 7b comme cible future/inactive lorsqu'ils concernent le tiers payant. | R23–R33 restent ouverts. La source d'archive EXT04 n'a pas été retrouvée dans les sources actuellement accessibles : aucune comparaison exacte archive/copie n'est revendiquée. TP-01 à TP-42 sont des spécifications, non des résultats. Toute activation CNAM exige vérifications officielles, clôture réglementaire, décision PO distincte et autorisation technique distincte. |
| **EXT05 — Annulations, retours, remboursements, délégations** (D59–D71) | **11 proposées ; D61 et D66 caduques** | La source historique v1.0.7 a été identifiée et son empreinte vérifiée dans l'audit v0.60 ; la copie publiée v1.0 a propagé D61/D66 caduques et D74/D75 arbitrées. D74 concerne exclusivement la décision de réintégration corrective : droit individuel explicitement accordé par l'ADMIN, jamais attribué par défaut à un rôle. D75 : jour calendaire par défaut ; jour d'exploitation seulement après activation explicite, documentée et versionnée. | **Réserve majeure :** la décision PO du 20/11 (§1 ter) autorise un collaborateur à corriger/annuler sa propre opération uniquement si l'ADMIN lui a préalablement accordé la permission correspondante ; le droit d'exécuter ne suffit pas. Les noms/découpages de permissions, portée « propres opérations »/« autres opérations », durée, limites et distinction correction/annulation restent ouverts. Les lignes `sale.void.request`, `sale.void.execute`, `sale.void.approve` ne sont pas validées par leur seule présence. La ligne `delegation.manage` a été clarifiée dans EXT05 le 29/11 : gestion réservée à l'ADMIN-PHARMACIEN titulaire selon D72 ; le nom et les modalités d'exposition de la permission restent à confirmer. R34–R41 restent ouverts. |
| **EXT06 — Gouvernance, catalogue, services, finance** (D72–D86) | **15 arbitrées** | La copie canonique est `EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md`, malgré son en-tête interne v1.0 ; v0.58 a vérifié l'historique Git et classé v1.1 comme historique. La copie actuelle reprend D72–D86 au §11.1 et la clarification TVA au §4.5. Le tableau §11 historique comporte un avertissement explicite sur l'ancien sens attribué à D72 ; seule la matrice PO et la section courante §11.1 font foi. | R42–R51 restent des validations externes à obtenir selon leur objet, notamment R44 fiscalité/TVA et R47 services. Les écrans, indicateurs, tests et écritures CNAM/mutuelles présents dans EXT06 restent conceptuels/inactifs en V1 conformément à D6/D37/D44 et à l'addendum EXT04. Une signalétique explicite a été ajoutée le 29/11 près des définitions financières, du tableau de bord G23 et des scénarios S-FIN ; les créances de conventions privées ne sont admises que si la convention est applicable et effectivement activée. |

## 4. Points transversaux à préserver

### 4.1 Autorité plateforme et autorité de pharmacie

- **SUPERADMIN APEX** : autorité globale de l'écosystème, comptes administrateurs de pharmacies, gouvernance plateforme et récupération sécurisée, conformément à D72.
- **ADMIN-PHARMACIEN TITULAIRE** : autorité locale de sa pharmacie ; il définit les droits et délégations des collaborateurs et conserve ses prérogatives propres.
- Le remplaçant temporaire reste un collaborateur : aucun droit général du titulaire ne lui est transféré automatiquement.
- L'isolation D3 demeure une base de données physiquement distincte par pharmacie, en SaaS comme en On-Prem. Le moteur de base reste non choisi (ARB-01).

Ne pas fusionner le compte SUPERADMIN APEX et l'administrateur local d'une pharmacie.

### 4.2 Corrections et annulations — règle PO du 20/11

La décision du 20/11 prévaut sur les formulations antérieures :
- l'ADMIN-PHARMACIEN titulaire peut corriger ou annuler ses propres opérations sans approbation d'un autre utilisateur ;
- un collaborateur ne peut corriger ou annuler sa propre opération que si la permission correspondante lui a été attribuée préalablement et explicitement ;
- le droit d'exécuter une opération n'emporte pas le droit de la corriger ou de l'annuler ;
- aucune approbation transactionnelle systématique n'est déduite de cette règle ;
- les noms exacts, la portée, la durée et les limites des permissions restent à arbitrer.

D74 ne règle que la réintégration corrective en stock. D75 règle la fenêtre calendaire. Ni D74 ni D75 ne clôturent les permissions générales de correction/annulation.

### 4.3 TVA — règle fonctionnelle PO courante

Le champ TVA existe sur chaque produit ; 7 % est la valeur initiale opérationnelle, non une affirmation de taux légal universel. L'ADMIN-PHARMACIEN titulaire peut modifier le taux par produit, y compris à 0 %. Les changements sont historisés et le taux appliqué est figé sur chaque ligne de vente. Aucun autre rôle ne peut modifier les taux. R44 reste ouvert pour la validation fiscale et comptable des taux effectivement applicables.

### 4.4 Tiers payant — portée V1 non négociable sans nouvelle décision

- Remboursement par l'assuré : le patient règle le prix intégral ; aucun solde ni créance organisme n'est créé de ce fait.
- Conventions privées : support de conception possible, aucune convention active par défaut.
- Tiers payant CNAM/mutuelles : hors V1, désactivé.
- Les mentions CNAM, créances organismes, bordereaux, décomptes, règlements et tests correspondants dans EXT06/EXT04 décrivent une compatibilité future ; elles ne doivent pas activer de flux V1.

## 5. Registre consolidé des actions documentaires

| ID | Action | Nature | Condition de clôture |
|---|---|---|---|
| DOC-01 | Compléter EXT02 avec les éléments QPF utiles de v1.0.6, sans promouvoir D17–D26 | **Réalisé par addendum le 29/11** | QPF-19 demeure ouvert ; aucune table/permission inventée ; D17–D26 restent proposés |
| DOC-02 | Clarifier EXT05 `delegation.manage` et les permissions de correction/annulation selon D72 et la décision du 20/11 | **Clarification documentaire réalisée le 29/11** | Le gestionnaire local est désormais explicitement l'ADMIN-PHARMACIEN titulaire ; le nom, le découpage, la portée et la durée des permissions de correction/annulation restent ouverts au PO |
| DOC-03 | Rendre visibles dans EXT06 les exclusions V1 des flux CNAM/mutuelles | **Signalétique documentaire réalisée le 29/11** | Les créances privées restent conditionnées à une convention applicable et activée ; CNAM/mutuelles sont futurs et désactivés |
| DOC-04 | Réviser la copie EXT03 selon son addendum | **Réalisé le 29/11** | D28/D29/D33/D34/D39 détaillées ; D37/D40 inchangées ; aucun statut D modifié ; tests explicitement qualifiés de spécifications |
| DOC-05 | Obtenir ou retrouver la source d'archive EXT04 si elle existe | Provenance | Comparaison seulement après disponibilité réelle de la source |
| DOC-06 | Maintenir un registre des validations réglementaires R1–R51 | Gouvernance documentaire | Chaque R porte source officielle, date, portée, responsable et statut ; aucune clôture par simple proposition |
| DOC-07 | Conserver les compteurs D1–D86 exacts dans les index et rapports | Contrôle de cohérence | 20 / 61 / 3 / 2 ; aucun D87 créé |

Ces actions sont des suites documentaires. Elles n'autorisent aucune modification technique et ne créent aucune décision PO.

## 6. État de provenance — ce qui est établi et ce qui ne l'est pas

- **EXT02** : la source v1.0.6 est identifiée dans l'export antérieur et son empreinte est consignée dans v0.59 ; elle n'est pas publiée individuellement comme copie courante. L'archive miroir de 42 fichiers du 27/11 n'est pas le conteneur de cette source.
- **EXT03** : source v1.1 et six pièces de revue présentes dans l'archive miroir ; comparaison exacte avec la copie publiée réalisée en v0.63.
- **EXT04** : copie publiée analysée ; source d'archive non retrouvée dans les éléments accessibles ; comparaison exacte impossible à ce stade.
- **EXT05** : source v1.0.7 identifiée dans l'export antérieur et empreinte consignée dans v0.60 ; copie publiée conservée et réconciliée partiellement.
- **EXT06** : historique Git utilisé pour distinguer la copie actuelle réconciliée de la version v1.1 historique ; v0.58 établit la canonisation. Ne pas revenir au fichier historique v1.1.

**Précision importante :** le contrôle 42/42 du miroir signifie que les 42 fichiers annoncés dans le manifeste correspondent exactement à leur archive source. Il ne signifie pas que l'archive contient toutes les versions originales EXT02–EXT06 ni que chaque extension a fait l'objet d'une comparaison octet par octet.

## 7. État technique et autorisations

Aucune action technique n'a été exécutée dans cette mission documentaire.

- PR-0 STOCK : **NON VALIDÉ**.
- Phase 2 : **SUSPENDUE**.
- Migration 0022 : non créée.
- Aucun test applicatif, build, déploiement, changement DEMO/service/PM2/systemd ou réparation EXT4 effectué ou autorisé.
- Aucun nouveau GO technique n'est créé par le présent rapport.

## 8. Verdict et prochaine étape

La vue consolidée permet de distinguer les arbitrages PO réellement acquis, les propositions toujours ouvertes, les éléments de compatibilité future et les écarts de traçabilité. Les priorités documentaires sont DOC-01 à DOC-07 ; les arbitrages qui relèvent du PO ne seront pas anticipés.

**La révision contrôlée EXT03 est clôturée sur le plan documentaire.** Les suites restantes sont DOC-05 à DOC-07 : retrouver la provenance EXT04 si elle existe, consolider les validations réglementaires R1–R51 à partir de sources officielles, puis contrôler la cohérence des index et compteurs. QPF-19 reste ouvert et nécessite une spécification/arbitrage explicite ; aucune table ni permission ne sera inventée. Pour EXT05, les arbitrages PO sur les noms, la portée et la durée des permissions restent en attente. Aucun nom de permission, modèle de données ou statut D nouveau ne sera inventé.

## 9. Traçabilité des mises à jour publiées le 29/11

Les modifications documentaires ciblées ont été publiées puis relues depuis la branche `main` :

| Fichier | Mise à jour | Commit Git |
|---|---|---|
| `02_EXTENSIONS/EXT03_ORDONNANCES_PRESCRIPTEURS.md` | Révision contrôlée D28/D29/D33/D34/D39 ; maintien des statuts PO et de D37/D40 | `fee6899e20067e18ffb7d928a2fc3df7e9e69f6d` |
| `02_EXTENSIONS/EXT03_ADDENDUM_RECONCILIATION_V1_1_MATRICE_PO_V1_3_5_20261129.md` | Consignes de révision clôturées et vérifiées | `970524c32de4a2d20aa8b5b8942bde6c10168df5` |
| `02_EXTENSIONS/EXT02_ADDENDUM_RECONCILIATION_QPF_JOURNEE_COMPTABLE_V1_0_6_20261129.md` | Règles QPF de journée comptable et clôture des sessions rétablies ; QPF-19 maintenu ouvert | `3089810bf486b56ac8569e6ca5bfe9a4a33f9ee3` |
| `02_EXTENSIONS/EXT05_ANNULATIONS_RETOURS_DELEGATIONS.md` | Gestion locale des délégations alignée sur D72 ; rappel de la décision PO du 20/11 et statut non arbitré des permissions `sale.void.*` | `962698d7a6ce25f56d91620408834f66484f906f` |
| `02_EXTENSIONS/EXT06_CATALOGUE_GOUVERNANCE_FINANCE (1).md` | CNAM/mutuelles signalés comme futurs et désactivés ; créances privées bornées aux conventions applicables et activées | `cfb68f1706c79d9f3be8b012678fa14e23681fb0` |
| `02_EXTENSIONS/README.md` | Index des extensions actualisé (EXT02 QPF, EXT03, EXT05, EXT06) | `840b1b27d08ddd7a4fb4464634af80dd4bdcbfa9` |
| `03_RAPPORTS_AUDIT/README.md` | Index des rapports actualisé | `321affabb6ce090388025bdd225ce480b385a9f6` |
| `README.md` | Pointeur racine vers v0.66 | `b4c439a5a6b1304dd8b15180fd5bbfcb6a8ea6e9` |

Le présent rapport a été créé puis actualisé après ces harmonisations ; dernière mise à jour du rapport : commit `a9bbfcc14824aeea2b0209a790766591d1cc97ca`. Les contrôles de relecture ont confirmé les passages attendus dans EXT02, EXT03, EXT05, EXT06, les addenda et les index. Les contrôles sont documentaires ; aucun test applicatif n'a été exécuté.

---
**Fin de l'audit documentaire global v0.66.**
