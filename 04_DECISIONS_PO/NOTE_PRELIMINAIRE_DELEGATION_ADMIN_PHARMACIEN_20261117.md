# Note de conception préliminaire — Délégation des fonctions de l'ADMIN–PHARMACIEN

Statut : PRÉLIMINAIRE, non implémentée, non relue indépendamment. Chantier distinct de P17 : aucune table, aucune migration, aucune interface, aucune simulation. Référence : décision PO du 17/11/2026.

## Besoin

En cas d'absence forcée, l'ADMIN–PHARMACIEN doit pouvoir déléguer SÉLECTIVEMENT certaines de ses fonctions à un employé, pour une durée limitée.

Principe intangible : le bénéficiaire ne reçoit JAMAIS automatiquement tous les droits ADMIN. Il ne reçoit que la liste explicite des fonctions déléguées.

## Besoins fonctionnels à prévoir

1. Choix explicite, fonction par fonction, de ce qui est délégué (aucun « tout déléguer »).
2. Bénéficiaire désigné nominativement, actif, non suspendu ; pas d'auto-délégation.
3. Période obligatoire (début, fin), sans reconduction tacite ; révocation immédiate possible par l'ADMIN ou par la plateforme.
4. Motif d'absence consigné.
5. Information visible du bénéficiaire et de l'équipe ; fiche de délégation consultable.
6. Fin automatique à l'échéance ou au retour de l'ADMIN ; fin immédiate si l'ADMIN ou le bénéficiaire est suspendu.

## Contrôles réglementaires à prévoir

- Prérogatives personnelles du pharmacien titulaire (ex. `catalog.substitution.validate`) : non déléguables par défaut. Toute exception suppose que le bénéficiaire détienne lui-même l'habilitation et la qualification requises (diplôme valide) ; la délégation ne les crée jamais. Une décision réglementaire reste à obtenir sur les actes qui exigent la présence ou l'inscription du pharmacien.
- Fonctions de gouvernance (gestion des droits, transfert d'ADMIN, audit) : exclues de la délégation, comme aujourd'hui (`governance.*` non délégables).
- La délégation ne contourne ni la licence, ni `module_disabled`, ni la restriction des sessions PIN, ni les plafonds.
- Séparation des responsabilités : le bénéficiaire ne peut pas approuver ses propres opérations ; le délégant absent ne peut pas agir en parallèle sous la même délégation sans trace.
- Isolation : la délégation vaut pour une seule pharmacie ; aucune portée inter-pharmacies ni APEX.
- Audit chaîné : création, modification, révocation, et chaque acte exécuté sous délégation avec l'identité du délégant et du bénéficiaire (fondement `DELEGATION`).

## Architecture envisagée (à arbitrer)

S'appuyer sur le mécanisme existant de délégations du moteur gelé (fondement `DELEGATION`, permissions `delegable`), sans modifier `lot0a`. Il faudra arbitrer : liste blanche des permissions délégables à l'ADMIN–PHARMACIEN, traitement des prérogatives professionnelles, durée maximale, validation éventuelle par la plateforme. Une nouvelle migration sera probablement nécessaire ; elle relève d'un mandat distinct.

## Questions ouvertes pour le PO

1. Liste des fonctions délégables et durée maximale.
2. Actes réservés au pharmacien titulaire : délégation interdite, ou autorisée sous condition d'habilitation du bénéficiaire ?
3. Le délégant peut-il rester actif pendant la délégation ?
4. Rôle de la plateforme (information, validation, révocation d'office).
