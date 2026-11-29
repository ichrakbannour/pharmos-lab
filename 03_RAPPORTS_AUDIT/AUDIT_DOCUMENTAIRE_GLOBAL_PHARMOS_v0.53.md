# PHARM'OS — Audit documentaire global v0.53

**Date :** 29/11/2026  
**Périmètre :** récupération et mise en référence des décisions PO de gouvernance des 17 et 20/11/2026, contrôle de leur ordre d'autorité et de leurs points non tranchés.  
**Statut :** audit documentaire ; aucune validation indépendante de réalisation, aucun changement de décision, aucune autorisation technique.

## 1. Découverte et publication de trois pièces manquantes

Le contrôle de l'archive source `PHARMOS_SOURCE_EXPORT_20261127(1).zip` a retrouvé trois documents de gouvernance qui n'étaient pas présents dans le dossier `04_DECISIONS_PO` de `pharmos-lab/main`. La recherche GitHub sur leurs noms exacts n'a retourné aucun fichier avant leur publication.

Les trois pièces ont maintenant été copiées individuellement dans le dossier canonique `04_DECISIONS_PO/`, sans réécriture du contenu :

| Pièce publiée | Source archive | Taille source | SHA-256 source |
|---|---|---:|---|
| [Décision PO — rôle double ADMIN–PHARMACIEN du 17/11](../04_DECISIONS_PO/DECISION_PO_ADMIN_PHARMACIEN_TITULAIRE_ROLE_DOUBLE_20261117.md) | `DECISION_PO_ADMIN_PHARMACIEN_TITULAIRE_ROLE_DOUBLE_2026-11-17.md` | 2 683 octets | `200d5515ab1e648df111d0e219e2e0a8a5e32e972287153c6ca1b3e405bb4d43` |
| [Décision PO — gouvernance, autorité du titulaire et collaborateurs du 20/11](../04_DECISIONS_PO/DECISION_PO_GOUVERNANCE_ADMIN_PHARMACIEN_TITULAIRE_20261120.md) | `DECISION_PO_GOUVERNANCE_ADMIN_PHARMACIEN_TITULAIRE_SUPERSESSION_2026-11-20.md` | 11 282 octets | `8914c486825706c2b0fb61c397027e05f4aa4149f2b44a70fee79c6d3685215c` |
| [Note préliminaire — délégation des fonctions ADMIN–PHARMACIEN](../04_DECISIONS_PO/NOTE_PRELIMINAIRE_DELEGATION_ADMIN_PHARMACIEN_20261117.md) | `NOTE_CONCEPTION_PRELIMINAIRE_DELEGATION_ADMIN_PHARMACIEN_2026-11-17.md` | 3 276 octets | `4062a36003b6a1cb735c54467fc9ebdc66794578d4ce653cb1f64cf00702eb00` |

Les contenus publiés ont été relus après création ; leurs caractères, lignes et fins de fichier correspondent aux textes extraits de l'archive. Les empreintes SHA-256 ci-dessus sont celles des fichiers sources extraits. Les documents ne sont pas déclarés relus indépendamment sur le fond.

## 2. Hiérarchie des décisions — 17/11 puis 20/11

### 2.1 Décision PO du 17/11 — rôle double

La décision du 17/11 établit que l'ADMIN est le pharmacien titulaire de sa pharmacie : un rôle double ADMIN–PHARMACIEN, et non deux comptes ou deux rôles séparés. Les prérogatives correspondantes sont limitées par les contrôles réglementaires et de sécurité ; aucun accès aux autres pharmacies ni privilège APEX n'en découle.

Le document décrit une solution de moteur d'autorisation fondée sur une habilitation virtuelle `pharmacien` pour l'ADMIN actif, sans créer de ligne persistante dans `employee_habilitations` ou `employee_qualifications`. Il indique aussi les exclusions (session PIN, permissions de gouvernance, ADMIN suspendu, licence, périmètre, plafonds, audit, interdiction d'auto-délégation et droits non délégables).

**Limite de preuve :** ce document est un enregistrement de décision et une description de mise en œuvre ; il porte la mention « non relu indépendamment ». Sa publication dans le dépôt ne vérifie ni le code actuellement présent, ni les migrations, ni les tests, ni le comportement DEMO. Aucun statut fonctionnel n'est déclaré PASS par le présent audit.

### 2.2 Décision PO du 20/11 — complément et supersession partielle

La décision du 20/11 prévaut sur les formulations incompatibles des documents du 17/11, sans réécrire les originaux. Elle établit notamment :

- **ADMIN-PHARMACIEN TITULAIRE :** autorité suprême dans sa pharmacie ; il peut modifier ou annuler ses propres opérations sans approbation d'un autre utilisateur ; il définit les droits et délégations des collaborateurs.
- **Collaborateurs :** droits attribués préalablement par l'ADMIN ; un collaborateur autorisé exécute immédiatement les opérations couvertes par ses droits ; aucune approbation transactionnelle systématique n'est imposée.
- **Remplaçant temporaire :** il reste un collaborateur et ne reçoit jamais automatiquement les pouvoirs de l'ADMIN ; seuls les droits explicitement attribués, le périmètre et la durée de délégation déterminent ses capacités.
- **Correction/annulation par un collaborateur :** il peut corriger ou annuler une opération qu'il a lui-même exécutée uniquement si l'ADMIN lui a accordé au préalable la permission correspondante ; cette permission est distincte du droit d'exécuter ; une fois autorisé, il agit sans approbation transactionnelle supplémentaire ; les opérations restent tracées.
- **AN3 au-delà du jour calendaire :** formalisée comme décision PO ; pour l'opération propre de l'ADMIN, aucun second approbateur ; pour un collaborateur, l'autorisation de l'ADMIN constitue une limite métier, non une validation systématique de chaque opération.

La phrase du document du 17/11 « le droit d'exécuter une opération n'est pas un droit d'approuver sa propre opération » est explicitement supersédée pour exprimer ces règles. La séparation pertinente est celle des permissions accordées à l'avance, pas une approbation transactionnelle systématique.

### 2.3 Contrôles conservés

La décision du 20/11 ne supprime pas :
- l'isolation entre pharmacies ;
- le refus d'une session de plateforme APEX dans ce contexte ;
- l'absence d'élargissement de la session PIN ;
- la perte immédiate des droits en cas de suspension de l'ADMIN ;
- les contrôles de module, licence, statut, périmètre, plafonds et audit chaîné ;
- l'interdiction d'auto-délégation ;
- la non-délégabilité de `catalog.substitution.validate` et des permissions `governance.*` ;
- les limites réglementaires des actes du pharmacien ;
- le refus et l'audit de tout retrait ciblant l'ADMIN.

## 3. Identifiants : ne pas créer D87

La décision du 20/11 précise expressément :
- aucun numéro D n'est attribué à AN3 ;
- aucun D87 ou identifiant D supérieur n'est créé ;
- `RDP-GOV-CORR-20261120` est une référence documentaire provisoire propre à la décision, pas un numéro D officiel ;
- cette référence peut être conservée, remplacée ou abandonnée par décision PO ultérieure.

Les décisions D1–D86 et la matrice v1.3.5 ne sont donc pas renumérotées par cet audit.

## 4. Points non tranchés à préserver

La décision du 20/11 maintient explicitement les questions suivantes :

1. Portée résiduelle de la séparation des responsabilités pour le bénéficiaire d'une délégation temporaire de fonctions de l'ADMIN.
2. Numérotation éventuelle d'AN3.
3. Mandat technique éventuel pour aligner les commentaires de `authorize.ts` et `catalog.ts`, et vérifier si le moteur applique un contrôle d'auto-approbation.
4. Compatibilité des permissions existantes `sale.void.request`, `sale.void.execute` et `sale.void.approve` avec l'exécution immédiate sans approbation transactionnelle systématique.
5. Pour la correction/annulation de sa propre opération : découpage et noms des permissions ; portée « ses propres opérations » ou autres opérations ; durée et limites ; nature de la correction par rapport à l'annulation.
6. Maintien ou remplacement de la référence provisoire `RDP-GOV-CORR-20261120`.

La note préliminaire du 17/11 reste utile comme proposition de délégation sélective, mais elle n'est pas une décision technique. Ses questions 1 à 4 restent ouvertes dans la mesure où la décision du 20/11 ne les tranche pas. Aucune liste blanche de permissions, durée maximale, migration ou interface n'est approuvée par la seule présence de cette note.

## 5. Conséquences pour les extensions et le dossier maître

- EXT02–EXT06 et la conception v1.2.16 doivent être relus à la lumière des décisions PO du 17 et du 20/11 ; les versions d'extension de l'archive ne doivent pas prévaloir automatiquement sur ces décisions.
- EXT05 et EXT06 contiennent des mécanismes de correction/annulation et des permissions existantes. Leur compatibilité précise avec la décision du 20/11 reste à contrôler, notamment pour `sale.void.request/execute/approve`.
- D74 (droit individuel explicite `stock.return.decide`) ne doit pas être confondu avec la question plus large des permissions de correction et d'annulation d'une opération propre.
- Les décisions du 20/11 ne doivent pas être interprétées comme une autorisation de code ou de migration. La décision elle-même réserve l'alignement technique à un mandat distinct.
- La matrice D1–D86 v1.3.5 reste inchangée ; aucun D87 n'est créé.

## 6. État de clôture

- Trois pièces de gouvernance retrouvées dans l'archive et publiées dans `04_DECISIONS_PO/`.
- La décision du 20/11 est identifiée comme complément et supersession partielle de celle du 17/11.
- Les contrôles conservés et les six points non tranchés sont explicitement recensés.
- Les documents sources restent non relus indépendamment ; publication ne vaut pas vérification du code ni preuve d'implémentation.
- Aucun code, test, build, migration, configuration, DEMO/service, nettoyage ou réparation système n'a été modifié ou exécuté.
- PR-0 STOCK reste NON VALIDÉ ; phase 2 SUSPENDUE ; migration 0022 NON CRÉÉE.

---
**Fin de l'audit documentaire global v0.53.**
