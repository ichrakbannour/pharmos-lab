# Réconciliation du dossier maître CONCEPTION_PHARMOS v1.2.16 — archive vs dépôt

**Date du contrôle : 30/11/2026**  
**Périmètre :** dossier maître uniquement ; comparaison de la copie GitHub v1.2.1 avec les sources v1.2.15 et v1.2.16 contenues dans l'archive complète.  
**Verdict :** écart de baseline confirmé. La v1.2.16 est la dernière version source retrouvée, mais elle n'est pas une référence active prête à remplacer le dossier publié. Aucune substitution n'est effectuée.

## 1. Preuves de provenance

Archive examinée : `PHARMOS_SOURCE_EXPORT_20261127(1).zip`  
SHA-256 de l'archive : `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`

| Fichier dans l'archive | Taille | Lignes | SHA-256 |
|---|---:|---:|---|
| `docs/CONCEPTION_PHARMOS_v1.2.1.md` | 129 283 octets | 1 393 | `05b3361bd29922b048554b4b09442b66950ed7986fc8a992b07b3e13ce359a9e` |
| `docs/CONCEPTION_PHARMOS_v1.2.15.md` | 222 234 octets | 1 799 | `a53e4f8de8651ef4a94544ba6e45b6a87b140abdd2c24e76d5a08ee9ca7bb084` |
| `docs/CONCEPTION_PHARMOS_v1.2.16.md` | 222 926 octets | 1 800 | `0649386a0481bfbb5dc4d23660fe03a155f464214f5a629288b8b011d1cdb2d9` |

La copie GitHub actuellement publiée est `01_CONCEPTION/CONCEPTION_PHARMOS_v1.2.1.md` (blob Git : `ebed00edabf2fcabd07da3cce3e4af83c52c78f9`). La v1.2.16 n'existe pas comme fichier autonome dans le dépôt au moment du contrôle.

## 2. Ce que signifie réellement la v1.2.16

La note de version du 23/11/2026 (v1.2.16, lignes 4–5) indique explicitement que cette édition corrige uniquement l'identification documentaire de la v1.2.15 : le titre interne et le pied de page portaient par erreur « v1.2.3 » ; ils sont corrigés en v1.2.16. Elle déclare qu'aucune règle métier, décision, exigence réglementaire, aucun statut ou chapitre n'est modifié à cette étape.

La comparaison exacte v1.2.15 → v1.2.16 confirme ce périmètre : **4 lignes ajoutées et 3 supprimées**, correspondant au titre, à la ligne de version, à la note de version et au pied de page. Le corps hérité de la v1.2.15 n'est pas réécrit dans cette dernière correction.

**Mais la v1.2.15 n'est pas équivalente à la v1.2.1.** Elle accumule les harmonisations documentaires des versions v1.2.5 à v1.2.15. La comparaison v1.2.1 → v1.2.16 donne 419 lignes ajoutées et 12 supprimées (différence de structure et blocs d'annotations ajoutés ; ce comptage n'est pas une mesure de décisions nouvelles).

## 3. Évolutions substantielles héritées de v1.2.5 à v1.2.15

Les blocs présents dans la v1.2.16 et absents de la v1.2.1 comprennent notamment :

- **§6.10 — gouvernance des autorisations :** annotations PO sur les permissions du préparateur, la définition des autorisations par l'ADMIN de l'officine, l'exécution directe ou déléguée et l'absence de seconde validation humaine lorsqu'une autorisation valable existe. Le texte distingue expressément ces règles des doubles contrôles séparés de D72 (suppression des données et récupération du Super Admin). Les matrices sources ne sont pas déclarées automatiquement alignées.
- **§9.3 — ventes hors stock :** compléments DSP-15.1 à DSP-15.5 (Q1–Q5), commande fournisseur, correspondance exacte du produit, transmission WhatsApp, traçabilité, remboursement au moyen d'origine dans le scénario de rupture et affectation explicite du stock reçu. Les quantités payées mais non remises restent réservées ; elles ne sont pas rendues vendables automatiquement.
- **§9.3 — réservation avec avance :** blocs DSP-16.15 et DSP-16.21 à DSP-16.24 ; suivi des avances, règlements partiels, solde, quantités disponibles/en attente/remises, durée configurable, prolongation et alertes ; aucune déduction de stock avant remise physique ; pas d'annulation, confiscation ou remboursement automatiques. Les articulations encore ouvertes sont explicitement listées.
- **§8.3, §9.5 et §9.6 — finance et comptabilité :** harmonisations QPF-11 à QPF-24, dont clôture de journée comptable, dépôts, dates, vocabulaire, permissions bancaires, corrections et réouverture. Elles restent des décisions métier et ne constituent pas une validation comptable, fiscale ou juridique externe.
- **§18 — D40 :** la v1.2.13 indique que D40 passe de PROPOSÉE à ARBITRÉE, portant le total à **17 arbitrées / 62 proposées / 5 à réexaminer / 2 caduques**. La réservation sans avance est distinguée de la réservation avec avance.

Les lignes 6–16 de l'en-tête tracent ces ajouts successifs : v1.2.5, v1.2.6, v1.2.7, v1.2.8, v1.2.10 à v1.2.14 et correction terminologique A2 en v1.2.15. La v1.2.16 les conserve.

## 4. Anomalies et limites de la source v1.2.16

1. **Compteurs contradictoires dans §18 :** le tableau conserve les nombres historiques « 16 arbitrées / 63 proposées », puis ajoute dans la même ligne et dans la note v1.2.13 le total actualisé « 17 / 62 ». Le texte de conséquence conserve aussi « 70 décisions non arbitrées », alors que la note v1.2.13 indique 69. C'est une anomalie éditoriale interne ; le statut courant doit être lu dans la matrice PO v1.3.5, non déduit du tableau ancien.
2. **Références de livrables anciennes :** l'en-tête renvoie toujours à des pièces v1.2.1 (matrice D1–D86, audit, déploiement, registre) et conserve un nom de dossier « CONCEPTION_PHARMOS_v1.2.3.md » dans le tableau des livrables. Ces noms ne décrivent pas correctement le fichier v1.2.16.
3. **Statut global :** le dossier demeure explicitement « soumis à validation humaine — non validé dans son ensemble ». Les annotations métier PO n'équivalent pas à une validation juridique, réglementaire, fiscale ou comptable.
4. **Références historiques :** des identifiants DSP/QPF/HAR/ARB et des renvois vers les fichiers `docs/...` doivent être confrontés aux registres, addenda et décisions postérieurs. Leur présence dans ce dossier ne ferme aucun point ouvert par elle-même.

## 5. Éléments postérieurs qui prévalent déjà dans le dépôt

La v1.2.16 est datée du 23/11/2026 et ne peut pas intégrer les clarifications ultérieures présentes dans le dépôt au 30/11. La lecture courante doit notamment appliquer :

- la matrice PO D1–D86 v1.3.5 et les décisions PO postérieures ;
- la décision PO du 20/11 sur l'ADMIN-PHARMACIEN TITULAIRE et les limites des pouvoirs du remplaçant ;
- la clarification TVA du 27/11 (champ par produit, préremplissage opérationnel à 7 %, modification par le titulaire, 0 % admis, historisation et taux figé sur chaque vente ; R44 demeure ouvert) ;
- l'option B tiers payant du 27/11 : CNAM/mutuelles hors V1, sans conclure à l'abrogation juridique des conventions ;
- les décisions et réserves stock P83–P91, les addenda EXT03–EXT06 et les rapports documentaires du 28–30/11.

En conséquence, la v1.2.16 ne peut pas être promue telle quelle en tant que dossier maître courant. Elle est une **source intermédiaire à réconcilier**, antérieure à plusieurs arbitrages et clarifications PO déjà intégrés dans le dépôt.

## 6. Décision documentaire prise dans le cadre de l'audit

- La v1.2.1 publiée est conservée sans modification.
- La source v1.2.16 reste identifiée par son chemin d'archive et son SHA-256 ci-dessus ; aucun fichier maître n'est remplacé.
- Aucun statut D, R, PD, ARB, PT, QPF, HAR ou VEF n'est fermé ou modifié par ce rapport.
- Aucun test, build, migration, déploiement ou validation technique n'a été exécuté.
- La prochaine étape documentaire est une **réconciliation ciblée des blocs v1.2.5–v1.2.15 avec la matrice PO v1.3.5, les décisions PO datées et les addenda du 27–30/11**, puis la préparation éventuelle d'une nouvelle édition consolidée. Elle devra préserver les formulations historiques et séparer clairement décisions PO, propositions, points ouverts et validation externe.

**Conclusion :** la découverte de v1.2.16 corrige une lacune de provenance importante, mais ne justifie pas un remplacement automatique. La base active doit être établie par réconciliation avec les décisions postérieures, et non par le numéro de version le plus élevé.
