# PHARM'OS — Traçabilité réglementaire R23 à R33 (EXT04)

**Date :** 30/11/2026. **Périmètre :** registre v1.2.13, points EXT04.  
**Nature :** cartographie des preuves et dépendances ; ni avis juridique, ni validation de convention, ni autorisation d'activer le tiers payant.

## Règles de lecture

- Une déclaration syndicale, un article de presse, une pratique rapportée ou une copie non datée ne prouve pas l'état juridique d'une convention ou d'une procédure.
- Les conventions signées, avenants, cahiers des charges, listes et procédures doivent être officiels, datés et applicables à la période visée.
- L'arbitrage PO INC-06 / D6-D37-D44, option B, prévaut pour la V1 : tiers payant CNAM et mutuelles exclus ; remboursement par l'assuré et modèle de conventions privées dans le périmètre décidé, sans convention privée active par défaut. Cela ne ferme aucun R23–R33 et n'autorise pas à extrapoler les flux.
- Aucun taux, plafond, taux de couverture, liste remboursable ou droit d'assuré ne doit être inventé ou préchargé sans source officielle.

## Matrice de traçabilité

| ID | Résultat attendu / preuve officielle à obtenir | Interlocuteur | Dépendances et garde-fou PHARM'OS | État |
|---|---|---|---|---|
| **R23** | Statut réel et daté de la convention CNAM–pharmaciens : suspension, expiration, renouvellement, reprise, avenants et télétransmission. Obtenir convention signée, avenants, décision CNAM datée et cahier des charges officiel. | CNAM ; SPOT/CNOPT comme interlocuteurs professionnels complémentaires, non substitutifs à la preuve officielle. | D37 / option B : CNAM hors V1. Aucune activation sur la base de l'affirmation syndicale historique. Toute reprise future exige preuve et arbitrage PO distinct. | **OUVERT — futur / hors V1.** |
| **R24** | Pièces justificatives obligatoires par organisme et type de dossier, format, original à conserver/transmettre, traitement des dossiers incomplets. Obtenir conventions/annexes et nomenclatures officielles des pièces, y compris APCI si applicable. | CNAM, mutuelles, assureurs concernés ; juriste. | Checklists, statut de pièce, preuve de réception, archivage. Les flux CNAM/mutuelles restent hors V1 ; aucune liste universelle présumée. | **OUVERT — par organisme.** |
| **R25** | Durées de conservation des pièces, bordereaux, décomptes et justificatifs, en distinguant finalités conventionnelle, comptable, fiscale et données personnelles. Obtenir textes officiels et clauses conventionnelles, avec point de départ de chaque durée. | Juriste ; expert-comptable ; CNAM/organisme payeur ; INPDP si données personnelles. | Rétention par type, gel contentieux, export et destruction ; rapprocher R5/R20/R29/R53. Ne pas imposer une durée unique. | **OUVERT — à qualifier par catégorie.** |
| **R26** | Mentions de facture aux organismes, TVA/timbre, numérotation et éventuelle facture électronique. Obtenir textes fiscaux en vigueur, doctrine officielle et spécifications TTN/El Fatoora avec champ d'application et date d'effet. | Administration fiscale ; expert-comptable ; TTN pour spécifications techniques officielles. | Modèles facture/avoir, numérotation, TVA, timbre, transmission et archivage. La règle TVA PO (champ par produit, 7 % prérempli et modifiable par titulaire) ne tranche pas la facturation aux organismes. | **OUVERT — aucune obligation/exemption présumée.** |
| **R27** | Existence d'un service officiel de vérification des droits, conditions d'accès, fraîcheur, preuve et responsabilité en cas d'indisponibilité/erreur. Obtenir documentation API/portail, convention d'accès et habilitation écrite. | CNAM ; assureurs concernés ; opérateur officiellement désigné. | Connecteur, authentification, date de vérification, mode dégradé et journal. Ne pas afficher « vérifié » sur saisie locale ou document ancien. | **OUVERT — service non démontré.** |
| **R28** | Licéité de la refacturation à l'assuré d'une part rejetée, cas, information préalable, délai et recours. Obtenir texte applicable, clause conventionnelle et procédure officielle de rejet/recours. | Juriste ; CNAM/organisme concerné ; autorité compétente selon motif. | Motif du rejet, notification, preuve d'information, délai et contestation. D50 (désactivé par défaut) est une prudence, pas une conclusion juridique ; activation soumise à preuve et arbitrage PO. | **OUVERT — désactivé par défaut.** |
| **R29** | Base légale et formalités pour transmettre des données de santé aux assureurs/mutuelles ; rôles, finalités, destinataires et sous-traitants. Obtenir textes INPDP, position/formalité applicable, convention limitant les données et contrat/garanties. | INPDP ; juriste ; assureur/mutuelle destinataire. | Minimisation, liste blanche, base légale, chiffrement, habilitations, journalisation, rétention et transferts. Option B n'autorise pas à elle seule une transmission de données de santé. | **OUVERT — aucune transmission activée par défaut.** |
| **R30** | Procédure exceptionnelle applicable lorsque l'assuré règle lui-même puis demande remboursement : formulaire, pièces, mentions, délais et destinataire. Obtenir procédure CNAM officielle datée et formulaires/instructions en vigueur. | CNAM ; juriste pharmaceutique ; Ordre si nécessaire. | Parcours remboursement assuré, justificatifs et suivi. Distinguer strictement de la télétransmission/du tiers payant, exclu de la V1. | **OUVERT — vérifier avant mise en service.** |
| **R31** | Référentiel vérifié des taux, plafonds, listes remboursables, prix de référence et règles génériques, avec dates d'effet et mises à jour. Obtenir nomenclatures, listes, tarifs et décisions officiellement publiés, versionnés et datés. | CNAM ; ministère de la Santé/DPM ; détenteur officiel de chaque référentiel, à confirmer. | Import versionné/signé, intégrité, provenance par ligne, date d'effet et validation humaine. Aucun taux/plafond par défaut ; activation interdite sans preuve. | **OUVERT — aucune valeur fournie.** |
| **R32** | Traitement comptable des créances organismes, pertes, retenues, rejets, provisions et rapprochements. Obtenir textes comptables/fiscaux officiels et avis écrit de l'expert-comptable sur les schémas proposés. | Expert-comptable ; administration fiscale pour interprétation fiscale ; Ordre des experts-comptables selon compétence. | Comptes auxiliaires, provisions, retenues, rapprochements, corrections immuables et export. Cohérence EXT02/EXT06, D80/D83 et mention « Comptabilité à titre indicatif ». | **OUVERT — schéma non validé.** |
| **R33** | Règles de tiers payant et organismes payeurs pour chaque pays cible. Obtenir textes, conventions, nomenclatures, formats et procédures officielles du pays, plus avis juridique local et analyse des transferts depuis la Tunisie. | Juristes locaux ; autorités de santé et organismes payeurs du pays ; INPDP si transfert concerné. | Profils pays versionnés, moteurs de règles séparés, pièces, facturation, données et connecteurs. Aucun pays annoncé comme supporté sans dossier pays validé. | **FUTUR — point ouvert.** |

## Dépendances transversales

1. **R23 + R31** sont les verrous majeurs de toute activation CNAM : preuve de convention/procédure en vigueur et référentiels officiels datés. L'un ne remplace pas l'autre.
2. **R24 + R25 + R29** doivent être rapprochés : les pièces déterminent les données transmises et conservées, mais chaque finalité doit être justifiée.
3. **R26 + R32** concernent facturation et comptabilité, mais les validations fiscales et comptables sont distinctes.
4. **R27** n'est pas satisfait par une saisie manuelle, une attestation ancienne ou un simple statut local.
5. **R28** reste désactivé par défaut ; aucun transfert automatique d'un rejet à la charge du patient.
6. **R30** est un remboursement par l'assuré, distinct du tiers payant.
7. **R33** ne vaut pas couverture multi-pays générique.

## Paquet minimal de preuve

Pour proposer une évolution de statut, conserver : titre exact, numéro, article/annexe, version, date d'effet, source institutionnelle vérifiable, date de consultation, champ d'application, exceptions, réponse écrite si interprétation nécessaire et conséquence fonctionnelle validée séparément par le PO.

**Conclusion : R23 à R33 restent OUVERTS.** L'option B et l'exclusion du tiers payant CNAM/mutuelles de la V1 sont préservées. Aucun accord CNAM, taux, référentiel, service de vérification, avis fiscal/comptable ou GO d'activation n'est acquis par cette cartographie.


## Complément de source — transmission de données aux organismes (30/11/2026)

Voir le [Dossier sources protection des données](DOSSIER_SOURCES_PROTECTION_DONNEES_R1_R10_R16_R20_R22_R52_R53_R55_20261130.md), notamment loi organique 2004-63, art. 20, 47 et 51–52 : sous-traitance contractuelle, communication à des tiers et transfert à l'étranger. L'application aux dossiers assureurs/mutuelles et aux flux transfrontières doit être confirmée pour chaque finalité. Option B (CNAM/mutuelles hors V1) inchangée ; R29 reste ouvert.

## Complément de sources — convention CNAM 2019 et situation rapportée au 30/11/2026

Voir l'[addendum de sources CNAM / tiers payant R23–R33](ADDENDUM_SOURCES_CNAM_TIERS_PAYANT_R23_R24_R25_R27_R30_R31_R32_20261130.md).

Le JORT n°34 du 26/04/2019 publie l'arrêté du 17/04/2019 approuvant la convention sectorielle CNAM–SPOT conclue le 14/02/2019. Ses articles 35–38 distinguent paiement direct par l'assuré avec remboursement ultérieur et tiers payant payé à la pharmacie conventionnée ; les articles 43–53 décrivent des pièces et formalités propres au cadre conventionnel. L'article 37 ne suffit pas à définir le circuit de remboursement applicable à la situation de novembre 2026.

La TAP rapporte que le SPOT a annoncé le 30/10/2026 la suspension du tiers payant à compter du 01/11/2026. Cette annonce syndicale établit une alerte opérationnelle, pas à elle seule une abrogation ou résiliation juridique de la convention. La notification CNAM, les avenants et les instructions de remboursement 2026 restent à obtenir.

**Conséquence :** R23/R24/R25/R27/R29/R30/R31/R32 restent ouverts. Option B inchangée : CNAM/mutuelles hors V1 ; aucun flux, connecteur ou créance CNAM ne doit être activé sur la base de cette collecte.
