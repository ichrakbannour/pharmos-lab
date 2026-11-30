# Réconciliation du registre d'actions v1.3.11 — archive vs dépôt

**Date du contrôle : 30/11/2026**  
**Périmètre :** registre d'actions PHARM'OS, source archive du 27/11 et copie suivie dans le dépôt canonique.  
**Verdict :** écart documentaire réel, sans preuve d'une modification des statuts d'actions dans les annotations v1.3.3–v1.3.11. La source v1.3.11 doit être conservée comme historique enrichi, mais ne doit pas être promue seule comme registre courant.

## 1. Provenance et empreintes

Archive : `PHARMOS_SOURCE_EXPORT_20261127(1).zip`  
SHA-256 de l'archive : `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`

| Source | Taille | Lignes | SHA-256 |
|---|---:|---:|---|
| `docs/REGISTRE_ACTIONS_PHARMOS_v1.3.2.md` | 79 874 octets | 496 | `8fa049dfbb12c16cc78ed822923b653bbabf5348fe484335a28573b54fc87b01` |
| `docs/REGISTRE_ACTIONS_PHARMOS_v1.3.11.md` | 99 152 octets | 627 | `3496fe348c205c6ccc652002e7236f6e71c9d9ad2049e65a41c8dfbc8ca10fbc` |

Copie suivie dans GitHub : `03_RAPPORTS_AUDIT/REGISTRE_ACTIONS_PHARMOS_v1.3.2.md`, blob Git `8a25ebe391962147f5f79dd63a4241762a0bbb3f`, 496 lignes. La v1.3.11 n'existe pas comme fichier autonome dans le dépôt au moment du contrôle.

## 2. Nature exacte des ajouts v1.3.3 à v1.3.11

La v1.3.11 conserve le registre proposé v1.3.2 et y ajoute des notes d'harmonisation/annotations ainsi que des corrections de métadonnées. Le diff entre les deux sources de l'archive montre :
- un nouvel en-tête v1.3.11 et un historique de corrections ;
- des annotations ajoutées en fin de document concernant la gouvernance P0, les rôles PO/SUPERADMIN et Genspark, les extensions, la vente hors stock (`DSP-13` à `DSP-15`), la finance (`DSP-16.1` à `DSP-16.24`), les points résiduels, et le module « PHARM'OS CONTROL & AUDIT » ;
- une harmonisation terminologique A2 du 11/11/2026 : « PO » remplace l'ancienne appellation lorsque celle-ci désigne le Product Owner, occurrence par occurrence ; les noms de fichiers historiques et les intitulés cités sont préservés.

Les notes répétées déclarent explicitement que les statuts sont conservés, qu'aucune case n'est cochée et qu'aucune action nouvelle n'est créée. La ligne de clôture confirme que le registre v1.3.11 reprend la v1.3.2 avec les annotations v1.3.3 à v1.3.10 et le correctif terminologique v1.3.11 ; aucune action n'est réalisée à la date du document.

## 3. Informations utiles retrouvées

- A-PRO-01 reste ouverte : aucune autorisation de P0, Lot 0 ou développement n'est donnée par ces annotations.
- A-PRO-17 reste ouverte : les compléments PT-14 à PT-17 ne sont ni acceptés ni refusés par la clarification générale de portée.
- A-PRO-20 rappelle que le PO exerce les fonctions de PO et de SUPERADMIN et que Genspark intervient comme exécutant technique ; l'annotation ne désigne aucune personne pour les fonctions opérationnelles 2 à 5 et ne modifie pas C-04.
- A-DOC-10 reste bloquée ; les décisions DSP sont des éléments à prendre en compte lors du futur schéma documentaire, pas des tables/colonnes déjà conçues.
- A-JUR-05, A-JUR-07 et A-JUR-11 restent ouvertes dans les annotations ; les règles métier ne remplacent pas les validations externes VEF ni ne ferment les R associés.
- Les QPF-11 à QPF-24 et les VEF-01 à VEF-13 sont expressément conservés comme points à traiter/obtenir dans les annotations concernées.

## 4. Pourquoi la v1.3.11 n'est pas le registre courant

La v1.3.11 est datée du 11/11/2026. Elle ne peut pas intégrer les décisions PO postérieures des 20/11 (gouvernance titulaire/remplaçant), 27/11 (TVA et option B tiers payant) et 28/11 (réconciliation stock P84–P92). Elle n'est pas une mise à jour des statuts du registre d'actions : son propre texte indique le contraire.

Le tableau de pilotage documentaire courant daté du 30/11 est donc la vue de suivi à utiliser pour les familles R, PD, ARB, PT, HAR, QPF et VEF, sans fusionner leurs identifiants ni attribuer de statuts par simple reprise du registre ancien.

## 5. Décision documentaire prise

1. Conserver `REGISTRE_ACTIONS_PHARMOS_v1.3.2.md` dans son emplacement actuel comme base historique publiée ; ne pas le remplacer par v1.3.11.
2. Conserver la provenance de v1.3.11 par le chemin d'archive et le SHA-256 indiqués ici ; ne pas prétendre qu'elle est absente de l'archive ni qu'elle a été intégrée au dépôt.
3. Ne pas recopier automatiquement les annotations dans le registre courant : certaines sont historiques, et la hiérarchie des décisions PO postérieures doit rester explicite.
4. Utiliser le tableau de pilotage du 30/11 comme vue courante ; aucun statut A/R/PD/ARB/PT/HAR/QPF/VEF n'est modifié par ce rapport.
5. Aucun test, build, migration, déploiement, action DEMO ou autorisation technique n'a été exécuté ou accordé.

**Conclusion :** la v1.3.11 apporte une traçabilité utile (notamment A2, DSP/QPF et limites des validations externes), mais elle ne change pas les statuts d'actions et précède plusieurs décisions PO postérieures. Son contenu doit être exploité comme historique de contexte, non substitué au tableau de pilotage courant.
