# PHARM'OS — Matrice de provenance canonique VEF-01 à VEF-13

**Date de récupération :** 30/11/2026  
**Version :** candidate v1.1 — source originale retrouvée  
**Dépôt :** `ichrakbannour/pharmos-lab`  
**Branche :** `audit/remediation-documentaire-20261130`  
**Portée :** récupération et transcription des définitions depuis l'archive source PHARM'OS ; aucune validation externe obtenue, aucun statut R fermé.

## 1. Provenance des sources originales

L'archive complète `PHARMOS_SOURCE_EXPORT_20261127(1).zip`, fournie dans la bibliothèque de fichiers, a été matérialisée en lecture pour inspection. Son SHA-256 est :

`9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`

Fichiers sources extraits de l'archive et empreintes SHA-256 recalculées sur leur contenu :
- `docs/ENREGISTREMENT_ARBITRAGES_FINANCE_QPF_2026-11-10.md` — `9d64e7caa0ecc8cea6e67da11b21b362bf67a381cd27da522bf9729ec34d626c`
- `docs/ENREGISTREMENT_ARBITRAGES_FINANCE_QPF_11_17_2026-11-10.md` — `90f7cb9e44f2bd13792f87480975c1514a70671c5c87564ff52f6501e5df92d2`
- `docs/ENREGISTREMENT_ARBITRAGES_FINANCE_QPF_18_24_2026-11-10.md` — `af596f64b2882dfb2c0e972ec480b12e6c335d7ccbc354f1c0a0a979e03f2c1d`

Les trois fichiers sont datés du 10/11/2026 dans l'archive. Les définitions initiales VEF-01 à VEF-12 figurent dans le premier enregistrement ; VEF-13 est ajoutée dans l'enregistrement QPF-11 à QPF-17 ; l'enregistrement QPF-18 à QPF-24 confirme les rattachements ultérieurs. Le texte des définitions ci-dessous est transcrit au plus près des tableaux sources, avec seulement une mise en forme de tableau.

## 2. Définitions canoniques retrouvées

| ID | Définition source | Renvoi / rattachement source | Statut source |
|---|---|---|---|
| **VEF-01** | Comptabilité tunisienne : constatation des règlements carte/chèque, frais bancaires, transfert caisse → banque, TVA. | R44, R46 ; DSP-16.3, DSP-16.6, DSP-16.10 ; puis DSP-16.12, DSP-16.15 ; QPF-20, QPF-21. | **NON OBTENUE** |
| **VEF-02** | Conditions de présentation des états comme comptabilité réglementaire ; mentions. | R46, D80, D83 ; DSP-16.8. | **NON OBTENUE** |
| **VEF-03** | Données de carte, titulaire. | INPDP. | **NON OBTENUE** |
| **VEF-04** | Conservation des justificatifs financiers. | R41, R46. | **NON OBTENUE** |
| **VEF-05** | Chèques : rejet, représentation, recouvrement. | Dossier v1 §4.8 ; DSP-16.4 / DSP-16.13 ; QPF-23. | **NON OBTENUE** |
| **VEF-06** | Remboursement par carte. | R40. | **NON OBTENUE** |
| **VEF-07** | Clôture journalière, rattachement des opérations. | R49 ; DSP-16.11, DSP-16.16 ; QPF-19, QPF-22. | **NON OBTENUE** |
| **VEF-08** | Responsabilité du pharmacien ADMIN dans les délégations ; accès d'un comptable. | R48, R37, A-JUR-05 ; DSP-16.7, DSP-16.14 ; QPF-24. | **NON OBTENUE** |
| **VEF-09** | Limites éventuelles sur espèces, retraits, dépôts. Aucune règle connue ni affirmée dans l'enregistrement source. | Aucun renvoi individualisé. | **NON OBTENUE** |
| **VEF-10** | Écarts de caisse et droit du travail. | EXT02 §7.5, R50. | **NON OBTENUE** |
| **VEF-11** | **Obligations bancaires et justificatifs** : nature des justificatifs exigibles pour les dépôts, virements, retraits et frais enregistrés dans PHARM'OS ; valeur d'un enregistrement « déclaré » ; conditions d'importation de relevés (DSP-16.5). | DSP-16.2, DSP-16.5 ; puis DSP-16.12, DSP-16.14 ; QPF-20, QPF-24. | **NON OBTENUE** |
| **VEF-12** | **Clôture de caisse et journée comptable** au regard de la comptabilité tunisienne : une « journée comptable » interne, choisie par l'ADMIN, sans journée par jour civil, est-elle compatible avec les obligations de tenue ? Distinction entre clôture de caisse et clôture comptable réglementaire. **Conservation et protection des données financières** (journal de traçabilité, historique des dates comptables). | DSP-16.1, DSP-16.7 ; puis DSP-16.11, DSP-16.16, DSP-16.17 ; QPF-19, QPF-22, QPF-24. | **NON OBTENUE** |
| **VEF-13** | **Avances, crédit et réservation avec avance** : traitement comptable, fiscal et juridique d'une avance reçue avant remise, d'un solde restant dû, du sort de l'avance en cas d'annulation ou de non-retrait ; mentions éventuelles sur les documents remis au client ; correction des opérations clôturées (DSP-16.17) au regard des obligations de conservation. | DSP-16.15, DSP-16.17 ; QPF-21 (avance reçue avant remise, solde dû, sort de l'avance), QPF-24 (corrections et conservation). | **NON OBTENUE** |

## 3. Historique de création et de maintien

- L'enregistrement initial du 10/11/2026 établit VEF-01 à VEF-10 et les rattachements de base ; il précise que les validations ne sont pas obtenues et que les décisions métier du PO ne les remplacent pas.
- Le même enregistrement ajoute VEF-11 et VEF-12 comme validations externes de travail complémentaires.
- L'enregistrement du 10/11/2026 portant sur DSP-16.11 à DSP-16.17 ajoute VEF-13 comme validation externe de travail supplémentaire.
- L'enregistrement QPF-18 à QPF-24 conserve les VEF-01, 05, 07, 08, 11, 12 et 13 dans les rattachements des questions financières ultérieures. Les autres validations VEF-02 à VEF-04, VEF-06, VEF-09 et VEF-10 restent maintenues sans nouveau rattachement dans ce tableau.

Les sources déclarent explicitement : **treize validations externes de travail, toutes NON OBTENUES**. Aucun interlocuteur n'est désigné dans ces enregistrements ; la désignation relève du PO. Aucune fermeture de point R ni création de nouveau point R n'est produite par ces enregistrements.

## 4. Cartographie opérationnelle de collecte — sans préjuger de l'autorité compétente

| ID | Dossier de collecte à préparer | Parties/autorités candidates à confirmer | Preuve minimale attendue |
|---|---|---|---|
| VEF-01 | Note comptable/fiscale couvrant modes carte/chèque, frais, transferts caisse-banque et TVA officinale. | Expert-comptable/OECT ; DGI selon les questions fiscales. | Avis écrit signé, scénarios examinés, textes applicables et dates d'effet. |
| VEF-02 | Avis sur la qualification et la présentation des états, exports et mentions comptables. | Expert-comptable/OECT ; DGI si déclaration/fiscalité. | Avis écrit sur ce que PHARM'OS peut afficher/exporter et les limites de la mention indicative. |
| VEF-03 | Qualification et formalités des données de carte bancaire et de l'identité du titulaire. | INPDP ; banque/acquéreur pour données de paiement. | Avis/formalités INPDP applicables, cartographie des champs, finalités, durées et destinataires ; règles contractuelles acquéreur. |
| VEF-04 | Conservation des justificatifs financiers par type de pièce et finalité. | DGI ; expert-comptable/OECT ; INPDP selon données personnelles. | Matrice de conservation sourcée, point de départ, exceptions, gel contentieux et destruction. |
| VEF-05 | Traitement des chèques rejetés, représentation, recouvrement et preuve de créance. | Banque ; juriste ; expert-comptable/OECT. | Avis écrit et procédures bancaires/recouvrement, cas de rejet et justificatifs attendus. |
| VEF-06 | Remboursement/annulation d'un paiement par carte. | Banque acquéreur / prestataire monétique. | Contrat commerçant, guide officiel, délais, frais, statuts et preuves d'exécution. |
| VEF-07 | Clôture journalière et rattachement des opérations au regard des obligations comptables/fiscales. | Expert-comptable/OECT ; DGI selon portée fiscale. | Avis écrit sur la journée interne, dates, opérations après minuit et corrections. |
| VEF-08 | Responsabilité du pharmacien ADMIN, délégations financières et accès d'un comptable. | CNOPT ; ministère Santé/DPM ; juriste ; OECT pour le rôle comptable. | Avis écrit par qualification, tâche, délégation, contrôle et responsabilité. |
| VEF-09 | Existence ou absence de plafonds/limites légales sur espèces, retraits et dépôts applicables à l'officine. | DGI ; banque ; autorités compétentes à identifier selon le type d'opération. | Textes applicables ou réponse écrite explicite confirmant le champ et les limites. Ne pas inventer de plafond. |
| VEF-10 | Écarts de caisse, retenues éventuelles et droit du travail. | Ministère Affaires sociales / Inspection du travail ; expert-comptable. | Avis écrit sur responsabilités, retenues, procédure contradictoire et pièces. |
| VEF-11 | Justificatifs bancaires requis pour dépôts, virements, retraits, frais, enregistrements déclarés et imports de relevés. | Banque ; expert-comptable/OECT ; DGI selon l'opération. | Liste des justificatifs, règles d'archivage, valeur d'un état déclaré et conditions d'import/rapprochement. |
| VEF-12 | Compatibilité juridique/comptable d'une journée interne choisie par l'ADMIN ; clôture caisse vs clôture comptable ; conservation de l'historique financier. | Expert-comptable/OECT ; DGI ; INPDP pour protection/durée des données. | Avis écrit séparant les trois objets : journée interne, clôture réglementaire, conservation/traçabilité. |
| VEF-13 | Traitement comptable/fiscal/juridique des avances, crédits, réservations avec avance, annulation/non-retrait, mentions client et corrections d'opérations clôturées. | Expert-comptable/OECT ; DGI ; juriste ; INPDP pour les pièces et données conservées. | Note écrite couvrant chaque scénario, pièces, dates, remboursement, conservation et corrections. |

Ces interlocuteurs sont des pistes de collecte, pas des désignations du PO ni des affirmations de compétence exclusive. Le responsable de saisine doit être confirmé avant toute sollicitation. Aucun courrier n'est envoyé par cette matrice.

## 5. Règle de clôture

Une VEF ne peut passer à « obtenue » qu'après réception et authentification d'une réponse/document couvrant précisément son objet, sa juridiction, sa période, ses scénarios et les obligations PHARM'OS. Une loi générale ou un texte retrouvé n'est pas automatiquement une validation spécifique. Un arbitrage PO, une conception logicielle, une annonce syndicale ou un avis informel ne remplace pas une validation externe.

## 6. État de contrôle

- Définitions canoniques retrouvées : **13/13**.
- Provenance source contrôlée : 3 enregistrements originaux du 10/11/2026 dans l'archive PHARMOS_SOURCE_EXPORT_20261127(1).zip.
- VEF obtenues : **0/13**.
- VEF à solliciter / compléter : 13/13.
- Points R modifiés/fermés par cette récupération : **0**.
- Arbitrages PO créés : **0**.
- GO réglementaire, comptable, fiscal ou technique : **aucun**.

**Conclusion :** la lacune de définition est résolue documentairement : les treize objets canoniques sont récupérés. La lacune de validation externe reste entière : aucune des treize validations n'est obtenue.
