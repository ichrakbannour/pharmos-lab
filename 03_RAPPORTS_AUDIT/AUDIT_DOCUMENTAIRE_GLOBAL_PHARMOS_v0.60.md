# PHARM'OS — Audit documentaire global v0.60

**Date :** 29/11/2026  
**Périmètre :** rapprochement ciblé EXT05 v1.0.7 d'archive et EXT05 v1.0 publiée avec la décision PO gouvernance du 20/11, la matrice D1–D86 v1.3.5 et les décisions stock du 28/11.  
**Statut :** analyse documentaire ; aucune permission technique nouvelle, aucune décision PO nouvelle, aucune validation réglementaire et aucune autorisation de réalisation.

## 1. Conclusion exécutive

EXT05 v1.0.7 (11/11/2026) est une source historique enrichie de plusieurs harmonisations PO du 10/11. La copie EXT05 v1.0 actuellement publiée dans GitHub a déjà propagé D61/D66 comme caduques et D74/D75 comme arbitrées, mais son catalogue de permissions et ses matrices conservent encore des formulations historiques de proposition.

La décision PO du 20/11 précise l'autorité du titulaire et les droits des collaborateurs : un collaborateur ne peut corriger ou annuler sa propre opération que si la permission correspondante lui a été attribuée préalablement et explicitement ; l'action est ensuite immédiate, sans approbation transactionnelle supplémentaire. La décision laisse toutefois ouverts les noms/découpages des permissions, la portée propre/autrui, la durée et les limites, et la distinction exacte entre correction et annulation.

**Conséquence majeure :** les permissions `sale.void.request`, `sale.void.execute`, `sale.void.approve` et leurs matrices de rôle dans EXT05 ne peuvent pas être présentées comme le modèle PO définitivement arbitré. Elles restent un modèle historique/proposé à réconcilier. Ne pas les remplacer par des noms inventés, ne pas créer D87, et ne pas déduire leur statut du seul code P43.2.

## 2. Versions et provenance

| Élément | Dépôt GitHub | Archive source |
|---|---|---|
| Fichier | `02_EXTENSIONS/EXT05_ANNULATIONS_RETOURS_DELEGATIONS.md` | `docs/EXT05_ANNULATIONS_RETOURS_DELEGATIONS_v1.0.7.md` |
| Version affichée | v1.0 (proposition, avec propagations PO ultérieures) | v1.0.7 (11/11/2026) |
| Taille source | — | 94 849 octets |
| SHA-256 source | — | `8463d88484ca3dd9787236bd27aacfe6aea06fbb05c55ffabc66fb2cce577e96` |

La v1.0.7 archive ajoute des blocs d'harmonisation du 10/11 (v1.0.2 à v1.0.6) sans réécrire le texte historique. Elle précède la décision PO du 20/11 et l'arbitrage INC-06 du 27/11. Elle ne peut donc pas, seule, constituer l'état documentaire courant.

## 3. Éléments déjà repris dans EXT05 GitHub et statuts actuels

La copie GitHub comporte des corrections explicites :
- D61 est indiqué CADUQUE ; la règle de jour calendaire renvoie à D75 ;
- D66 est indiqué CADUQUE ; la gouvernance des délégations est à réconcilier avec l'administrateur unique et les décisions ultérieures ;
- D74 est ARBITRÉE : réintégration par un second collaborateur uniquement avec autorisation explicite de l'administrateur ;
- D75 est ARBITRÉE : jour calendaire par défaut ; option « jour d'exploitation » uniquement après activation explicite, documentée et versionnée par l'administrateur.

Ces statuts sont cohérents avec la matrice PO v1.3.5. Ils ne valident pas globalement EXT05 ni ses permissions de correction/annulation.

## 4. Écart de permissions avec la décision PO du 20/11

### 4.1 Modèle présent dans EXT05

EXT05 §5.1 conserve notamment :
- `sale.void.request` : demander une annulation ;
- `sale.void.execute` : annuler une vente dans les limites ;
- `sale.void.approve` : valider une annulation demandée par un autre ;
- une matrice de permissions par rôle au §5.2 ;
- des règles de validation supplémentaire au §5.4 ;
- une auto-correction par l'auteur de la vente selon une fenêtre historique, avec références D61/D75.

Les blocs d'harmonisation du 10/11 précisent certains aspects (notamment D75, délégation, réglementés, corrections financières) mais n'effectuent pas une réécriture complète du catalogue ni des matrices historiques.

### 4.2 Décision PO du 20/11

La décision PO du 20/11 établit :
- l'ADMIN-PHARMACIEN titulaire corrige ou annule ses propres opérations sans approbation d'un autre utilisateur ;
- un collaborateur corrige ou annule sa propre opération uniquement si la permission correspondante lui a été attribuée préalablement et explicitement ;
- correction et annulation sont des autorisations distinctes du droit d'exécuter ;
- une fois autorisé, le collaborateur agit sans approbation transactionnelle systématique ;
- le remplaçant temporaire reste un collaborateur et ne reçoit aucun pouvoir ADMIN implicite.

La décision laisse expressément non tranchés :
- noms et découpage des permissions de correction et d'annulation ;
- traitement des permissions `sale.void.request`, `sale.void.execute`, `sale.void.approve` ;
- portée « ses propres opérations » ou autres opérations ;
- durée et limites d'un droit attribué individuellement ;
- définition métier/technique de correction par rapport à annulation.

### 4.3 Conclusion de concordance

Le catalogue EXT05 ne peut pas être traité comme une décision PO finale sur les droits de correction/annulation. Ses noms, matrices par rôle et circuits d'approbation restent des éléments de conception à confronter à la décision du 20/11.

Il faut distinguer :
- l'autorisation préalable accordée par l'ADMIN (décision PO) ;
- l'exécution immédiate une fois autorisé (pas d'approbation transactionnelle systématique) ;
- les contrôles réglementaires et de sécurité propres au type d'opération ;
- la permission de correction d'une opération financière, qui ne se confond pas avec l'annulation d'une vente.

Aucun droit n'est créé ou supprimé par le présent audit.

## 5. Rapprochement avec les autres décisions

### 5.1 D74 / stock

D74 ne traite que la réintégration corrective : un second collaborateur peut réintégrer une opération corrective si l'administrateur lui a explicitement accordé cette autorisation. Ce droit ne résout pas la question générale des permissions d'annulation/correction d'une vente propre. D74 ne doit pas être utilisé pour fermer les points de la décision PO du 20/11.

### 5.2 D75 / fenêtre d'annulation

D75 fixe le jour calendaire par défaut et l'option « jour d'exploitation » sur activation explicite et tracée. Les mentions historiques de 15 minutes associées à D61 dans EXT05 doivent être lues comme historiques/caduques, non comme une règle actuelle autonome.

### 5.3 R37 et autres réserves réglementaires

La décision métier R-4 du 10/11 permet au titulaire de déléguer, sous sa responsabilité et avec alerte/traçabilité, certaines opérations concernant des médicaments réglementés. Elle ne vaut pas avis juridique. R37 reste ouverte. Les autres points R34–R41 restent soumis à leurs propres validations ; D74/D75 ne les ferment pas.

### 5.4 P92 / STOCK

La décision PO du 28/11 et les pièces P92 prévalent pour les portes et preuves STOCK, notamment le parcours PERTE complet, les contrôles serveur R4b, le contrôle DP2-R1 R4e et l'interdiction de toute transition sortante depuis PERTE. Les formulations génériques antérieures d'EXT05 ne prouvent pas que ces exigences sont réalisées ou testées.

## 6. Traitement documentaire retenu

1. Préserver EXT05 v1.0 et v1.0.7 d'archive sans écrasement.
2. Conserver D61/D66 comme caduques, D74/D75 comme arbitrées.
3. Ne pas présenter `sale.void.request/execute/approve` comme permissions PO définitivement confirmées.
4. Maintenir ouverts les points de la décision PO du 20/11 sur les noms, la portée, la durée et les limites.
5. Ne pas créer D87 ni de permission de substitution.
6. Ne pas confondre D74 (réintégration de stock) avec la correction/annulation de ventes.
7. Maintenir R37 et les autres réserves réglementaires ouvertes.
8. Ne pas déduire de la présence du code P43.2 que les permissions ont été arbitrées par le PO.

## 7. État de clôture

- EXT05 v1.0.7 : retrouvée et empreinte vérifiée ; source historique enrichie du 10/11, non publiée individuellement dans `02_EXTENSIONS`.
- EXT05 v1.0 GitHub : conservée ; D61/D66 caducs, D74/D75 arbitrées.
- Permissions `sale.void.*` : modèle de conception non définitivement confirmé par la décision PO du 20/11.
- Portée SELF/ALL, durée, limites, découpage correction/annulation : ouverts.
- D74 ne ferme pas ces questions.
- R37 et R34–R41 : réserves réglementaires maintenues.
- P92 : autorité sur les portes STOCK ; PR-0 reste NON VALIDÉ.
- Aucun code, permission, test, build, migration, DEMO/service, nettoyage ou réparation système touché.

---
**Fin de l'audit documentaire global v0.60.**
