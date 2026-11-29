# PHARM'OS — Concordance des ARB-04 à ARB-14 avec les décisions PO postérieures

**Date :** 30/11/2026  
**Sources contrôlées :** registre R1–R55 v1.2.13 (historique), matrice D1–D86 v1.3.5, décision PO gouvernance ADMIN-PHARMACIEN TITULAIRE du 20/11, addendum EXT06 source v1.1.6 / matrice v1.3.5, synthèse transversale EXT02–EXT06.  
**Statut :** analyse de correspondance uniquement. Aucun ARB n'est fermé ou renuméroté ici.

## 1. Résultat

La revue montre que plusieurs ARB historiques recoupent des décisions PO postérieures, mais **un recoupement thématique ne suffit pas à fermer l'ARB**. Il faut vérifier que la question précise posée par l'ARB est entièrement couverte, sans confondre gouvernance globale, accès aux données, sécurité locale et validation à distance.

| ARB historique | Sujet du registre | Décision/référence postérieure | Concordance | Conclusion de suivi |
|---|---|---|---|---|
| ARB-04 | Récupération du compte Super Admin | D72 et cadre SUPERADMIN APEX | Partielle : D72 porte la gouvernance du SUPERADMIN global ; le mécanisme de récupération et ses modalités opérationnelles ne sont pas démontrés comme intégralement tranchés par les pièces contrôlées | **À maintenir en suivi** ; distinguer récupération d'identité, facteurs MFA et accès aux données officines |
| ARB-05 | Super Admin dans une installation On-Prem | Gouvernance SUPERADMIN APEX ; autonomie On-Prem ; R55 | Partielle : l'autorité globale et l'autonomie de l'installation sont des principes, mais l'option précise d'intervention locale/distante et ses limites ne sont pas complètement arbitrées | **OUVERT** ; ne pas assimiler supervision globale à connexion permanente ou accès libre |
| ARB-06 | Fin d'abonnement/licence/module | Gouvernance licences ; R5, R25, R52–R55 ; propositions historiques du registre | Non démontrée comme tranchée : aucune règle complète et actuelle de lecture seule, export, réactivation et suppression n'a été retrouvée dans les décisions PO contrôlées | **OUVERT** ; exige un arbitrage ou une décision contractuelle explicite |
| ARB-07 | Validation à distance D73 en mode B | D73 arbitrée ; workflow W4-D rétabli dans l'addendum EXT06 | Partielle et à ne pas confondre : D73 encadre la validation distante d'une opération par l'administrateur (MFA, motif, empreinte, autorisation unique/expirante, journalisation, réglementés exclus). Cela ne tranche pas à lui seul l'architecture d'accès distant à l'installation On-Prem | **OUVERT** pour le choix d'accès distant de l'installation ; D73 reste applicable à son propre périmètre |
| ARB-08 | Matériel et OS minimaux On-Prem | PT-07, ARB-01/PT-13, architecture On-Prem | Non tranchée par les décisions métier contrôlées ; la configuration de référence reste un prérequis technique | **OUVERT** ; à traiter après cadrage technique autorisé |
| ARB-09 | Accès de l'éditeur aux données métier | D72, gouvernance SUPERADMIN, R52/R53, principes d'accès temporaire et journalisé | Partielle : la gouvernance des comptes/licences ne donne pas un accès libre aux données ; l'accès aux données reste soumis à autorisation, périmètre, durée, motif, MFA et journalisation. Les conditions légales/contractuelles et le parcours opérationnel restent à préciser | **OUVERT** ; R52/R53 non clos |
| ARB-10 | Portée de « second collaborateur » pour D74 | D74 arbitrée ; droit dédié accordé explicitement par l'ADMIN, aucun droit par défaut lié au rôle | Partielle : l'identité du décideur et l'octroi explicite sont précisés ; la question « différent de l'exécutant » vs « différent du demandeur et de l'exécutant » doit être relue dans la formulation intégrale de D74 avant conclusion | **À maintenir en suivi**, sans inventer une règle supplémentaire |
| ARB-11 | Titulaire et ADMIN : même personne ou distincts | Décision PO du 20/11 sur l'autorité de l'ADMIN-PHARMACIEN TITULAIRE et les remplaçants | Partielle : le titulaire est l'autorité locale et le remplaçant reste un collaborateur sans héritage de droits ; cela ne tranche pas automatiquement toutes les conditions légales permettant au titulaire et à l'administrateur de personnes distinctes | **OUVERT** avec R48 ; aucune identité distincte n'est présumée |
| ARB-12 | Code d'accès initial D72 | D72 et contrôles d'authentification/SUPERADMIN | Partielle : le cadre d'identité et de sécurité est précisé, mais le canal initial et la durée de validité ne sont pas établis comme arbitrés par les pièces consultées | **À maintenir en suivi** ; ne pas réutiliser les anciennes options comme décisions |
| ARB-13 | « Nom du client » dans le registre des services D78 | D78 et W8/SV1–SV9 : registre minimal type d'opération + nom du client + date ; aucun dossier clinique ni mesure structurée | **Couverture fonctionnelle forte** : le contenu minimal est précisé. La forme de saisie (texte simple ou fiche) ne doit pas être réintroduite comme exigence clinique ou dossier patient | **À marquer comme couvert par D78 dans la vue de suivi**, mais ne pas déclarer R47/R54 clos |
| ARB-14 | Ordre de validation/intégration des extensions | PD-01, addenda EXT02–EXT06 et séquence de réconciliation documentaire | Partielle : la réconciliation documentaire est engagée ; aucune décision formelle de validation globale des extensions ni autorisation d'intégration technique n'est démontrée | **OUVERT** ; ne pas confondre audit documentaire et validation des extensions |

## 2. Conclusions qui accélèrent réellement le suivi

1. **Ne pas remonter au PO les sujets déjà couverts** par une décision précise, en particulier le contenu minimal du registre de services D78 et les garanties propres à D73/D74.
2. **Ne pas fermer abusivement** ARB-04, ARB-05, ARB-07, ARB-09, ARB-10, ARB-11 ou ARB-12 : les décisions postérieures ne répondent qu'à une partie de leur question historique.
3. **ARB-06 et ARB-08** restent de vrais sujets distincts : fin de licence/abonnement d'une part, configuration matérielle/OS On-Prem d'autre part.
4. **ARB-14** ne peut pas être fermé par le seul fait que les extensions ont été auditées : la validation formelle des extensions et l'autorisation technique restent séparées.

## 3. Garde-fous

- ARB-02 reste fermé par D3 ; ARB-03 est supersédé par INC-06 / D6-D37-D44 option B.
- ARB-01 reste ouvert ; moteur de base non choisi ; PT-13 requis avant arbitrage.
- Aucun D87 ou identifiant nouveau n'est créé.
- R1–R55 et VEF-01 à VEF-13 ne sont pas clos par cette concordance.
- Aucun code, schéma, test, build, migration, déploiement ou intervention système n'a été réalisé.

**Conclusion :** cette concordance réduit les demandes d'arbitrage redondantes. Elle identifie les recoupements réellement couverts et préserve les questions qui ne sont pas entièrement tranchées.
