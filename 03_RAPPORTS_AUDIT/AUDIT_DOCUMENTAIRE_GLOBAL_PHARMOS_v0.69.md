# PHARM'OS — Audit documentaire global v0.69

**Date :** 29/11/2026  
**Périmètre :** intégration sélective dans EXT06 des détails structurants de la source v1.1.6, après réconciliation avec la matrice PO D1–D86 v1.3.5.  
**Nature :** documentaire uniquement.

## 1. Résultat

La copie courante EXT06 a été complétée par une nouvelle section **§11.1.2**, sans réécriture du registre historique D72–D86 et sans modifier les statuts PO. Elle réintègre les spécifications de conception qui étaient décrites dans la source v1.1.6 mais pas reprises comme blocs autonomes dans la copie condensée :

- W4-D : garanties détaillées de validation à distance D73 ;
- W13 : clôture mensuelle de pré-comptabilité ;
- W14 : gestion des exceptions comptables ;
- W15 : cycle des brouillons d'écritures ;
- CP1–CP13 : invariants d'immutabilité, contre-passation, idempotence, atomicité, scellement, intégrité, numérotation, périodes et exports ;
- EX1–EX11 : contrôles de gestion des exceptions ;
- MT1–MT11 : granularité, définitions, corrections, recalculs et gel des métriques ;
- G25 : rentabilité commerciale soumise à D79 et `analytics.margin.read` ;
- MO1–MO10 : garde-fous de compatibilité multi-officines future ;
- séries S-ACC, S-EXC, S-MET, S-MOF et S-RNT, explicitement qualifiées de spécifications non exécutées.

## 2. Garde-fous conservés

1. **D72–D86 :** la matrice PO v1.3.5 reste normative. Aucune formulation historique de la source v1.1.6 n'a été réactivée lorsqu'elle est supersédée.
2. **D73 :** validation distante par l'administrateur actif, MFA renforcée, motif et confirmation explicites, opération immuable/identifiée, autorisation unique et expirante, consommation atomique, journalisation, aucune substitution et exclusion des produits réglementés.
3. **D75 :** les règles déjà présentes au §5.2 sont conservées ; aucun workflow concurrent W16 ni second paramétrage n'a été créé.
4. **D78 :** pas de dossier clinique, de mesures structurées, de catalogue universel ni de blocage réglementaire non arbitré.
5. **D80/D82 :** écritures validées immuables, correction par contre-passation ; réouverture de période selon D82 et interdite après export définitif.
6. **D83 :** le plan comptable standard indicatif est disponible dès l'origine et adaptable par l'administrateur, sans validation préalable obligatoire d'un expert-comptable. L'ancienne condition source « inactif jusqu'à validation expert » n'a pas été réintroduite.
7. **ARB-01/PT-13 :** moteur de base de données non choisi. Les éléments SQLite de la source (déclencheurs, contraintes différées, batch D1, `RAISE(ABORT)`) restent des exemples techniques conditionnels et non des choix.
8. **Multi-officines :** compatibilité future uniquement ; une officine = un tenant et une base physiquement distincte (D3) ; aucune base partagée, aucun stock partagé, aucune comptabilité consolidée, aucune table nouvelle.
9. **Réglementaire :** R44 et R46–R55 demeurent ouverts selon leur portée ; VEF-01 à VEF-13 restent NON OBTENUES dans le registre historique.
10. **Tests :** les séries de tests source restent des spécifications ; aucun test n'a été exécuté ni déclaré PASS.

## 3. Fichiers mis à jour

- [EXT06 — copie courante, §11.1.2 ajouté](../02_EXTENSIONS/EXT06_CATALOGUE_GOUVERNANCE_FINANCE%20(1).md) — 1 223 lignes, Git blob `122833eea1220d9dca6cc14456be06de2e4a8b2b`.
- [Addendum de réconciliation EXT06 v1.1.6](../02_EXTENSIONS/EXT06_ADDENDUM_RECONCILIATION_SOURCE_V1_1_6_MATRICE_PO_V1_3_5_20261129.md) — métadonnées de la copie courante actualisées.
- [Comparaison de provenance EXT02–EXT06 / R1–R55](../02_EXTENSIONS/ADDENDUM_PROVENANCE_RECONCILIATION_SOURCES_EXT02_EXT04_EXT05_EXT06_20261129.md).
- [Addendum comparatif EXT02–EXT05](../02_EXTENSIONS/ADDENDUM_COMPARAISON_DETAILLEE_EXT02_EXT05_SOURCES_V1_0_6_V1_0_7_20261129.md).

## 4. État de la mission documentaire

| Domaine | État |
|---|---|
| EXT02 | Sources comparées ; addenda QPF et comparatif publiés ; intégration dans le corps principal non encore faite |
| EXT03 | Comparaison source v1.1 / copie et corrections documentaires publiées |
| EXT04 | Option B et exclusions V1 explicitées ; comparaison détaillée résiduelle à poursuivre |
| EXT05 | Sources comparées ; règles D74/D75 et décision PO du 20/11 préservées |
| EXT06 | Compléments source v1.1.6 intégrés sélectivement en §11.1.2 |
| Registre R1–R55 | Source retrouvée ; copie de consultation normalisée publiée ; 55 points historiques ouverts |
| VEF-01 à VEF-13 | Non obtenues ; aucune validation externe revendiquée |

## 5. État technique et autorisations

- Aucun code, schéma, migration, test, build ou prototype créé ou exécuté.
- Aucun déploiement, service DEMO, PM2, systemd ou intervention EXT4.
- PR-0 STOCK : **NON VALIDÉ** ; phase 2 : **SUSPENDUE** ; migration 0022 absente.
- Aucun D87 créé ; aucun statut de la matrice PO modifié.
- Aucun GO technique ou réglementaire ne découle de cet audit.

---
**Fin de l'audit documentaire global v0.69.**
