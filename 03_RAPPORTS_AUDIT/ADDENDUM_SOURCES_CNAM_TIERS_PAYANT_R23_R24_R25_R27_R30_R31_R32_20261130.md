# PHARM'OS — Addendum de sources CNAM / tiers payant (R23–R33)

**Date de vérification :** 30/11/2026  
**Dépôt :** `ichrakbannour/pharmos-lab`, branche candidate `audit/remediation-documentaire-20261130`  
**Portée :** complément de preuve à la traçabilité EXT04 ; aucune activation CNAM, aucun changement de statut R et aucune modification de l'option B.

## 1. Sources consultées

1. **Journal officiel de la République tunisienne n° 34 du 26 avril 2019**, arrêté du ministre des Affaires sociales du 17 avril 2019 approuvant la convention sectorielle des pharmaciens d'officine de détail CNAM–SPOT conclue le 14 février 2019. Source JORT officielle :
   https://lake.jort.tn/journal-officiel/fr/2019/034.pdf
   - Articles 17–20 : ordonnance originale, règles d'accès, délai de dispensation de dix jours après prescription pour la couverture CNAM et vérification de l'authenticité/conformité.
   - Articles 25–32 : médicaments couverts, vérification des droits/support, prescripteur conventionné, APCI et accord préalable.
   - Articles 33–34 : échange électronique prévu ; conditions d'exploitation et obligations à fixer par avenant.
   - Articles 35–38 : distinction paiement direct par l'assuré avec remboursement ultérieur et tiers payant payé directement à la pharmacie conventionnée.
   - Articles 43–53 : mentions sur ordonnance, justificatifs, facturation informatisée/non informatisée, vignettes, bulletin de soins, décompte et délais.
   - Articles 52–54 : décompte de tiers payant, pièces originales, délai de dépôt de 60 jours et reçu mécanisé.
   - Article 89 : disposition transitoire de tiers payant (30 % perçu du bénéficiaire et solde réclamé à la CNAM), dans l'attente du système d'information prévu à l'article 33.

**Réserve de langue et de force probante :** le PDF JORT consulté porte explicitement la mention « traduction française pour information ». Il permet de repérer les articles et d'établir la publication de l'arrêté, mais toute interprétation juridique définitive doit être contrôlée sur le texte arabe officiel publié au JORT. La copie française ne doit pas être présentée comme une version authentique opposable si le texte arabe diffère.
2. **Agence Tunis Afrique Presse (TAP), 30 octobre 2026, 18:22**, « Le Syndicat des pharmaciens d'Officine de Tunisie suspend le système du tiers payant avec la CNAM » :
   https://www.tap.info.tn/fr/Portail-Titres-de-l-actualit%C3%A9/20749684-le-syndicat-des
   - TAP rapporte que le SPOT a annoncé le 30 octobre 2026 la suspension du tiers payant à compter du 1er novembre 2026.
   - La source rapporte une annonce syndicale. Elle ne constitue pas, à elle seule, une décision réglementaire de résiliation/abrogation de la convention ni une notification officielle CNAM.
3. **La Presse de Tunisie, 28 octobre 2025**, rappel de la poursuite exceptionnelle du tiers payant et des mesures temporaires de remboursement annoncées par la CNAM après la crise de 2025 :
   https://www.lapresse.tn/2025/10/28/bonne-nouvelle-la-cnam-maintient-le-systeme-du-tiers-payant-avec-les-pharmacies/
   - Source historique de contexte uniquement ; ne prouve pas une procédure applicable en novembre 2026.
4. **Tunisie Numérique, 1er novembre 2026**, analyse des conséquences et mention que les modalités de remboursement propres à la nouvelle suspension n'étaient pas encore détaillées à cette date :
   https://www.tunisienumerique.com/cnam-pharmacies-suspension-tiers-payant-1er-novembre-2026-assures/
   - Source secondaire de contexte, non substitutive aux instructions CNAM écrites.

## 2. Ce que la convention JORT de 2019 établit

| Articles | Éléments traçables | Lecture correcte pour PHARM'OS |
|---|---|---|
| 17–20 | Ordonnance originale, délai de 10 jours après prescription pour la couverture CNAM, vérification des documents | Règles conventionnelles du périmètre CNAM ; ne pas les généraliser à la vente ordinaire ou aux conventions privées. |
| 25–32 | Conditions de couverture, identité/support d'accès, prescripteur conventionné, APCI et accord préalable | Toute future intégration exige des référentiels et preuves de droits datés ; une saisie locale ne vaut pas vérification CNAM. |
| 33–34 | Échange électronique annoncé ; conditions d'exploitation et obligations à fixer par avenant | L'article 33 n'est pas une spécification API complète. L'avenant d'application et la documentation technique actuelle manquent. |
| 35–38 | Deux modalités : paiement direct par l'assuré avec remboursement ultérieur (art. 37), ou tiers payant direct à la pharmacie conventionnée (art. 38) | Confirme la distinction conceptuelle entre remboursement assuré et tiers payant. L'article 37 ne suffit pas à définir le dossier de remboursement applicable en novembre 2026. |
| 40–42 | Paiement de la pharmacie et traitement des factures dans le circuit tiers payant | Délais et garanties conventionnels historiques ; ne pas présumer leur exécution effective à la date actuelle sans avenants et preuve de situation. |
| 43–51 | Exactitude, lisibilité, usage des formulaires, mentions sur ordonnance, code pharmacien, détails de facturation, vignettes et bulletin de soins | Références utiles pour comprendre les pièces et données de l'ancien dispositif conventionnel. Elles ne deviennent pas automatiquement les exigences du remboursement assuré V1. |
| 52–54 | Décompte CNAM, pièces originales, délai de 60 jours, période maximale de 60 jours et reçu de dépôt | Hors V1 avec le tiers payant ; à ne pas implémenter comme flux actif. |
| 89 | Disposition transitoire liée à l'attente du système d'information, 30 % payé par le bénéficiaire et solde réclamé à la caisse | Ne pas traiter ce mécanisme comme une règle actuelle : il est expressément transitoire et dépend de l'attente du système visé à l'article 33. |

## 3. Situation opérationnelle rapportée au 30 novembre 2026

La TAP rapporte une annonce du SPOT du 30 octobre 2026, avec suspension annoncée à compter du 1er novembre 2026. Cette information est importante pour le risque métier, mais la preuve collectée ne contient pas :
- une décision CNAM publiée ou une notification formelle adressée à chaque pharmacie ;
- un avenant signé de suspension, de résiliation ou de renouvellement de la convention ;
- une procédure officielle CNAM de remboursement assuré spécifiquement applicable depuis le 1er novembre 2026 ;
- une confirmation officielle que tous les profils d'assurés et toutes les pharmacies sont soumis au même traitement ;
- les conditions de reprise, d'exception, d'APCI ou de traitement des dossiers en cours.

**Qualification à retenir :** « suspension opérationnelle annoncée par le SPOT au 1er novembre 2026 », et non « convention légalement abrogée » ou « tiers payant supprimé par décision réglementaire ». Il faut obtenir la position écrite CNAM et les éventuels actes conventionnels pour trancher la situation juridique exacte.

## 4. Conséquences et garde-fous par point R

- **R23 — OUVERT, futur / hors V1.** La convention officielle 2019 est identifiée ; l'annonce de suspension du 01/11/2026 est rapportée par TAP. La validité, les avenants, la notification CNAM et la situation contractuelle actuelle ne sont pas établis. La règle option B demeure : aucune activation CNAM en V1.
- **R24 — OUVERT.** Les articles 43–53 montrent que les pièces varient selon remboursement et tiers payant. Il faut la procédure 2026 de remboursement assuré, les formulaires en vigueur et les règles par catégorie de dossier ; ne pas réutiliser automatiquement la checklist de tiers payant.
- **R25 — OUVERT.** La convention 2019 impose des pièces et des décomptes dans son propre circuit, mais ne résout pas la durée de conservation de chaque pièce dans PHARM'OS. Croiser convention, règles comptables/fiscales et loi données personnelles ; aucune durée unique déduite.
- **R27 — OUVERT.** Les articles 16, 26 et 27 supposent des supports et vérifications dans le cadre conventionnel. Aucun service/API actuel de vérification des droits n'est prouvé par ces sources.
- **R30 — OUVERT.** L'article 37 confirme le principe du paiement intégral par l'assuré puis remboursement ultérieur par la caisse. Il ne détaille pas, à lui seul, le formulaire, les pièces, les délais ou le canal applicables à la situation née le 01/11/2026. Obtenir une instruction CNAM datée avant toute checklist produit.
- **R31 — OUVERT.** Les articles 23, 36 et 39 mentionnent le médicament le moins cher disponible, les prix publics, le référentiel de prise en charge, les catégories VEIC et les prix de référence. Obtenir les fichiers officiels et leurs versions/dates d'effet ; ne pas assimiler le répertoire PCT des prix à la liste CNAM des médicaments pris en charge.
- **R32 — OUVERT.** Les règles de paiement et de décompte de la convention 2019 ne constituent pas un schéma comptable validé pour PHARM'OS. Pas de compte auxiliaire, créance, provision ou écriture activée par cette source.
- **R29 — OUVERT.** Les articles 43 et 52 impliquent la communication de données à la CNAM dans le cadre conventionnel, mais ne remplacent pas la qualification INPDP, la minimisation, les rôles responsable/sous-traitant et les garanties de transfert.

## 5. Questions écrites à adresser à la CNAM et au SPOT

1. Confirmer le statut juridique et opérationnel exact de la convention du 14/02/2019 au 30/11/2026, les avenants applicables et l'effet précis de l'annonce du 30/10/2026.
2. Confirmer le périmètre de la suspension annoncée au 01/11/2026 : toutes pharmacies conventionnées ou cas particuliers, filières, APCI, ordonnances en cours et dossiers antérieurs.
3. Fournir la procédure officielle actuelle de remboursement assuré (formulaire, facture, ordonnance, vignettes, pièces, destinataire, délai, dépôt papier/numérique, accusé de réception et recours).
4. Fournir l'avenant visé par les articles 33–34, le cahier des charges et les spécifications d'échange de données encore applicables.
5. Fournir le référentiel CNAM à jour (médicaments pris en charge, catégories VEIC, prix de référence, accords préalables, date d'effet et historique).
6. Confirmer la validité actuelle des délais conventionnels de dix jours, 14 jours ouvrables, 60 jours et les dispositions transitoires de l'article 89, ou fournir les textes qui les ont modifiés.

## 6. Décision produit préservée

L'option B de l'addendum EXT04 reste inchangée :
- remboursement par l'assuré : dans le périmètre de conception V1, sans créance organisme ;
- conventions privées : support conceptuel seulement, aucune convention active par défaut ;
- tiers payant CNAM et mutuelles : hors V1 et désactivé ;
- toute réintégration future : preuves officielles à jour, clôture des points réglementaires pertinents, arbitrage PO explicite puis autorisation technique distincte.

**Aucun point R23–R33 n'est fermé. Aucun parcours CNAM n'est activé. Aucun formulaire de remboursement 2026 n'est présumé.**

## 7. Complément critique — échéance contractuelle de la convention du 14/02/2019

Le contrôle direct du JORT n°34 du 26 avril 2019 apporte une précision déterminante :

- L'arrêté d'approbation et la convention sectorielle des pharmaciens d'officine figurent aux pages 1281 et suivantes du JORT.
- **L'article 92** indique que la convention entre en application à compter de son approbation par le ministre chargé de la sécurité sociale et « prend fin le 31 janvier 2020 ». Il prévoit que sa reconduction s'effectue par un avenant entre les deux parties signataires, au moins un mois avant l'expiration.
- **L'article 93** prévoit des concertations en vue d'élaborer un avenant permettant sa reconduction avant le 31/12/2019.
- L'article 98 indique que cette convention abroge et remplace celle du 26 avril 2007 et ses avenants 1 et 2.

**Rectification importante du 30/11/2026 :** la recherche complémentaire a retrouvé les références d'approbation des avenants n°1 à n°4 postérieurs à 2019. La phrase « aucun avenant de reconduction couvrant la période postérieure au 31/01/2020 n'a été retrouvé » est annulée. Les avenants repérés sont : n°1 (arrêté 22/05/2020, JORT n°48), n°2 (arrêté 12/02/2021, JORT n°17), n°3 (arrêté 17/01/2022, JORT n°9), n°4 (arrêté 12/09/2023, JORT n°107). Les références de publication sont identifiées, mais l'intégralité des textes arabes officiels, annexes signées, dates d'effet et éventuelles clauses de durée n'est pas encore vérifiée/archivée.

**Formulation de suivi corrigée :** « Convention sectorielle de base approuvée en 2019 ; avenants 1 à 4 repérés pour 2020–2023 ; consolidation des dispositions applicables et statut contractuel/opérationnel au 30/11/2026 non établis. »

Cette constatation ne permet pas, à elle seule, de conclure à l'absence de tout accord ultérieur, à la nullité d'un avenant non retrouvé, ni à la situation individuelle de chaque officine. Il faut obtenir de la CNAM et/ou du ministère chargé de la sécurité sociale :
1. les textes arabes JORT intégraux et annexes signées des avenants 1 à 4, leurs dates d'effet, puis tout avenant ultérieur ou acte de remplacement ;
2. la confirmation écrite de la convention sectorielle applicable au 30/11/2026 ;
3. les actes ou notifications qui encadrent la suspension opérationnelle annoncée au 01/11/2026 ;
4. la procédure officielle de remboursement assuré éventuellement applicable depuis cette date.

**Statut :** R23 reste **OUVERT**. R24, R25, R27, R29, R30, R31 et R32 restent **OUVERTS**. Option B reste inchangée : aucun tiers payant CNAM/mutuelles activé ou autorisé pour V1. La présente correction documentaire n'est pas un avis juridique.

**Source primaire contrôlée :** JORT n°34 du 26 avril 2019, arrêté d'approbation et convention sectorielle des pharmaciens d'officine, notamment articles 92, 93 et 98, pages 1281–1298. Le PDF français porte la mention « traduction française pour information » ; le texte arabe officiel demeure à contrôler pour toute interprétation juridique définitive.


## 8. Rectification documentaire — avenants 1 à 4 retrouvés (30/11/2026)

La recherche complémentaire invalide le constat antérieur d'absence d'avenants postérieurs à 2019. Les références suivantes sont maintenant repérées :

| Avenant | Signature / arrêté d'approbation | Publication JORT repérée | Niveau de vérification actuel | Action restante |
|---|---|---|---|---|
| n°1 | conclu le 06/04/2020 ; arrêté du 22/05/2020 | n°48 du 28/05/2020 | arrêté repéré via transcription/notice du JORT ; texte intégral arabe à archiver | obtenir PDF officiel arabe, avenant annexé, date d'effet et clauses modifiées |
| n°2 | conclu le 24/12/2020 ; arrêté du 12/02/2021 | n°17 du 16/02/2021 | copie PDF JORT retrouvée via miroir documentaire, pas encore archivée depuis portail officiel | récupérer PDF JORT officiel, contrôler texte arabe et annexe |
| n°3 | avenant signé le 27/12/2021 ; arrêté du 17/01/2022 | n°9 du 21/01/2022 | notice de publication retrouvée ; texte arabe primaire à archiver | récupérer JORT n°9, arrêté et avenant complet |
| n°4 | arrêté du 12/09/2023 | n°107 du 19/09/2023 | notice informative retrouvée ; texte arabe primaire à archiver | récupérer JORT n°107, arrêté et avenant complet |


**Réserve d'interprétation :** l'existence d'un acte intitulé « avenant » ou son approbation ministérielle ne démontre pas à elle seule une reconduction de durée au sens de l'article 92. Tant que le texte intégral de chaque avenant et ses clauses d'effet/durée ne sont pas contrôlés, ces références attestent seulement l'existence d'actes modificatifs approuvés ; elles ne suffisent pas à établir la continuité du conventionnement, son échéance ou son statut en 2026.

Ces quatre références ne permettent pas, à elles seules, de déclarer la convention consolidée en vigueur au 30/11/2026. Il faut reconstituer les dispositions modifiées, les dates d'effet, les clauses de durée/reconduction, les éventuelles suspensions/renonciations individuelles et la situation opérationnelle communiquée par la CNAM. L'annonce syndicale de suspension au 01/11/2026 demeure distincte d'un acte CNAM ou d'une modification conventionnelle formelle.

**Règle produit inchangée :** option B ; CNAM/mutuelles hors V1 ; aucun flux tiers payant activé. R23–R33 restent ouverts.


## 9. Avenant n°7 signé le 15/01/2026 — prorogation et actualisation de la situation 2026

Une pièce contractuelle supplémentaire, déterminante, a été retrouvée sur le site officiel du SPOT : [Avenant n°7 — PDF signé du 15/01/2026](https://spot.tn/media/articles/Avenant%20N7-15-01-2026.pdf), présenté sur [la page SPOT publiée le 16/01/2026](https://spot.tn/?id=1288&mayor=articles).

Le PDF de deux pages porte le titre « Convention sectorielle des pharmaciens d'officine — Avenant n°7 ». La page 1 identifie les deux parties (CNAM et SPOT). La page 2 comporte les signatures/cachets des deux parties et trois dispositions :
- **Article 1 :** principe de règlement des factures « premier déposé – premier payé », avec dérogation exceptionnelle accordée par le représentant des pharmaciens signataire.
- **Article 2 :** engagement de la CNAM d'harmoniser les délais de traitement et d'instruction des factures des demandes d'accord préalable, APCI et maladies ordinaires, sans distinction de délai ou de traitement.
- **Article 3 :** prorogation de la convention sectorielle du 14/02/2019 pour une durée d'une année à compter du 15/01/2026.

**Niveau de preuve :** copie contractuelle signée publiée par l'organisation professionnelle signataire ; pièce beaucoup plus probante qu'une annonce médiatique. Aucune publication JORT ni arrêté ministériel d'approbation de cet avenant n'a été identifiée dans les sources consultées. L'authenticité du fichier et le pouvoir des signataires doivent être confirmés directement par CNAM/SPOT. Les avenants n°5 et n°6 ne sont pas retrouvés dans les pièces examinées ; leur absence du dépôt ne prouve pas leur inexistence.

**Conséquence juridique à ne pas surinterpréter :** l'article 3 est une prorogation explicite d'un an à compter du 15/01/2026. La date d'échéance exacte, la continuité sur la période du 01 au 14/01/2026, l'articulation avec les avenants n°5 et n°6, les éventuels actes d'approbation et le statut individuel des pharmacies restent à confirmer. Ne pas traiter la seule copie SPOT comme une consolidation juridique complète.

### Événements opérationnels postérieurs

- La TAP rapporte l'annonce du SPOT du 30/10/2026 de suspendre le tiers payant à compter du 01/11/2026 : [TAP, 30/10/2026](https://www.tap.info.tn/fr/Portail-Titres-de-l-actualit%C3%A9/20749684-le-syndicat-des).
- Webdo rapporte le 05/11/2026 une déclaration du ministre des Affaires sociales devant une commission parlementaire, annonçant la suspension des versements aux pharmacies jusqu'à la reprise du tiers payant : [Webdo, 05/11/2026](https://www.webdo.tn/fr/actualite/national/tiers-payant-le-gouvernement-bloque-a-son-tour-les-paiements-aux-pharmacies-privees/406688/).
- Le 06/11/2026, le SPOT a rappelé ses prétentions contractuelles et le délai de paiement de 14 jours, tandis que le CNOPT a demandé confirmation des propos ministériels rapportés : [Mosaïque FM](https://www.mosaiquefm.net/fr/national-tunisie/1535971/spot-la-cnam-tenue-de-payer-les-pharmaciens-sous-14-jours) ; [Business News](https://businessnews.com.tn/2026/11/05/pharmaciens-la-menace-dun-gel-des-paiements-par-la-cnam-accentue-les-tensions/1427431/).

Ces informations de presse décrivent un conflit opérationnel et des déclarations attribuées ; elles ne remplacent pas la notification officielle CNAM/Ministère. Il faut distinguer : (a) durée contractuelle prorogée par avenant n°7 ; (b) suspension du tiers payant annoncée par le SPOT ; (c) gel des paiements rapporté comme instruction ministérielle. Aucun de ces éléments ne suffit seul à qualifier la résiliation de la convention ou les modalités de remboursement des assurés.

### Demandes de pièces complémentaires

1. Avenants n°5 et n°6, originaux signés, arrêtés d'approbation et publications JORT éventuelles.
2. Confirmation écrite CNAM/SPOT de l'authenticité et de la date d'effet de l'avenant n°7, qualité des signataires, approbation requise et date d'échéance.
3. Version consolidée de la convention 2019 avec avenants 1 à 7 et éventuels actes intermédiaires/postérieurs.
4. Décision/notification écrite de suspension du tiers payant au 01/11/2026 et conditions de reprise.
5. Décision écrite de suspension des versements annoncée le 05/11/2026, auteur, base juridique, champ, recours et traitement des créances antérieures.
6. Procédure officielle de remboursement assuré actuellement applicable, avec formulaires, pièces, délais, canal, accusé de dépôt et recours.

**Statut et garde-fou produit :** R23–R33 restent ouverts. Option B inchangée : CNAM/mutuelles hors V1 ; aucun flux tiers payant activé. Cet avenant ne constitue ni une autorisation d'intégration ni un GO technique.


## 8. Rectification — avenants n°5-2024 et n°6-2025 repérés dans le catalogue SPOT

Une recherche complémentaire dans les pages d'actualités du Syndicat des pharmaciens d'officine de Tunisie (SPOT) a retrouvé :
- l'entrée « Avenant N 5-2024 », datée du 28/12/2023, sur https://spot.tn/index.php?cat=14&mayor=articles&page=6 ; la même page référence aussi un communiqué CNAM associé du 28/12/2023 ;
- l'entrée « Avenant N 6-2025 », datée du 03/01/2025, sur https://spot.tn/index.php?cat=14&mayor=articles&page=4.

**Rectification du constat précédent :** il est inexact de dire que les avenants n°5 et n°6 n'ont pas été retrouvés. Leur existence comme entrées publiées par le SPOT est établie. En revanche, les fichiers intégraux correspondants, leurs signatures, leurs annexes, leurs arrêtés d'approbation, leurs références JORT, leurs dates d'effet et leur articulation juridique avec les autres avenants ne sont pas encore vérifiés ici.

Ne pas confondre :
- l'avenant n°6-2025 référencé par le SPOT pour la chaîne CNAM–pharmaciens ;
- l'avenant n°6 à la convention sectorielle des médecins libéraux publié au JORT n°9 du 24/01/2025 ;
- les avenants de la convention collective sectorielle de travail des pharmacies.

La chaîne de pièces CNAM–SPOT doit désormais être instruite en récupérant les PDF associés aux deux entrées SPOT et les arrêtés/JORT correspondants. Cela ne permet pas de conclure à la validité consolidée de la convention au 30/11/2026 ni de modifier les statuts R23–R33.

**Décision produit inchangée :** Option B ; tiers payant CNAM/mutuelles hors V1 et désactivé ; aucun flux activé.


## 10. Rectification probatoire impérative — avenant n°7 et fichiers SPOT (30/11/2026)

Le contrôle de provenance de cette passe montre que le PDF direct SPOT de l'avenant n°7 a été repéré par son URL, mais n'a pas été téléchargé ni extrait/lu dans cette session. En conséquence, les descriptions détaillées précédemment consignées en section 9 (signatures/cachets, contenu des articles 1 à 3, règle « premier déposé – premier payé », harmonisation des délais et prorogation d'un an) ne sont pas corroborées par une lecture primaire effectuée dans cette passe. Elles sont **suspendues et ne doivent pas être utilisées comme faits établis** tant que le PDF original n'a pas été récupéré, contrôlé et archivé avec empreinte.

La présente rectification remplace, pour le niveau de preuve courant, les formulations de la section 9 qui qualifient le document de « signé », affirment avoir lu ses articles ou présentent la prorogation d'un an comme vérifiée. Le seul constat conservé est :
- une entrée SPOT intitulée « Avenant N 7-15-01-2026 », affichée le 16/01/2026 ;
- une URL PDF directe repérée : https://spot.tn/media/articles/Avenant%20N7-15-01-2026.pdf ;
- contenu, nombre de pages, signatures, clauses, date d'effet et approbation non contrôlés par extraction du fichier dans cette passe.

Même réserve pour les avenants n°5 et n°6 : les pages SPOT indexées confirment les titres et dates des entrées (n°5 : 28/12/2023 ; n°6 : 03/01/2025), mais les fichiers joints ne sont pas récupérés/contrôlés. Les publications SPOT ne suffisent pas à établir l'approbation ministérielle ou la portée juridique.

Les affiches « suspension CNAM FR/AR » et le « Manuel de procédure pour le tiers payant et Ap », tous affichés sur le site SPOT au 02/11/2026, sont également repérés par leurs titres et dates uniquement ; leurs fichiers et contenus ne sont pas extraits.

### Statut probatoire rectifié

| Élément | Ce qui est établi dans cette passe | Ce qui n'est pas établi |
|---|---|---|
| Avenant n°5 | Entrée SPOT et date affichée 28/12/2023 | Texte, signatures, annexes, clauses, approbation, JORT, effet |
| Avenant n°6 | Entrée SPOT et date affichée 03/01/2025 | Texte, signatures, annexes, clauses, approbation, JORT, effet |
| Avenant n°7 | Entrée SPOT datée 16/01/2026 et URL PDF repérée | Lecture du PDF, signatures, clauses, prorogation, approbation, effet |
| Affiches FR/AR et manuel | Titres SPOT et date 02/11/2026 | Fichiers, contenu, version, portée et autorité |
| Suspension CNAM | Annonce SPOT rapportée par TAP et presse | Acte/notification CNAM authentifié et procédure applicable |

**Conséquence :** ne pas citer la section 9 antérieure comme preuve du contenu de l'avenant n°7. Obtenir les originaux depuis SPOT/CNAM/ministère, calculer leurs empreintes, vérifier signatures et annexes, puis rechercher les arrêtés d'approbation/JORT. R23–R33 restent ouverts ; option B inchangée ; aucun flux CNAM/mutuelle activé ou autorisé V1.


## 11. Rectification de la réserve de lecture du PDF n°7 — contrôle visuel effectué (30/11/2026)

La réserve de la section 10 (« PDF non extrait/lu ») est désormais dépassée. Le PDF SPOT de deux pages a été ouvert et ses deux pages inspectées visuellement :
- Page 1 : titre « Convention sectorielle des pharmaciens d'officine — Avenant n°7 » ; parties identifiées : CNAM représentée par son PDG et SPOT représenté par son président.
- Page 2 : article 1 (« premier déposé – premier payé », sauf dérogation exceptionnelle du représentant des pharmaciens signataire) ; article 2 (harmonisation par la CNAM des délais de traitement des demandes d'accord préalable, APCI et maladies ordinaires, sans distinction) ; article 3 (prorogation de la convention du 14/02/2019 pour une année à compter du 15/01/2026). Les signatures/cachets des deux parties sont visuellement présents ; date portée : 15 JAN. 2026.

Sources consultées : [article SPOT du 16/01/2026](https://spot.tn/?id=1288&mayor=articles), [PDF SPOT de l'avenant n°7](https://spot.tn/media/articles/Avenant%20N7-15-01-2026.pdf), [compte rendu La Presse du 16/01/2026 sur la signature](https://www.lapresse.tn/2026/01/16/signature-de-lavenant-n7-a-la-convention-entre-les-pharmacies-privees-et-la-cnam/).

La lecture visuelle établit le contenu apparent du PDF publié et la présence de signatures/cachets ; elle ne vaut pas authentification indépendante des signatures ni preuve d'une éventuelle approbation administrative/JORT. L'échéance exacte, l'articulation avec les avenants n°5 et n°6, les effets de la période antérieure au 15/01/2026 et la situation individuelle des officines doivent être confirmés par CNAM/ministère.

**Rectification expresse :** les lignes de la section 10 qui indiquent que le PDF n°7 n'a pas été lu, que ses signatures et clauses ne sont pas contrôlées ou qu'il faut encore le récupérer pour en lire le contenu sont dépassées par la présente section 11. La section 10 reste une trace historique de la passe précédente, non l'état probatoire courant.

### Contexte de la chronologie

La TAP rapporte que le SPOT avait décidé le 25/10/2025 de ne pas renouveler la convention pour 2026 dans sa forme alors existante. La Presse rapporte la signature de l'avenant n°7 le 15/01/2026 et la reprise annoncée du tiers payant à la suite d'une réunion à Carthage. En octobre/novembre 2026, de nouvelles annonces de suspension et de gel des paiements sont rapportées par les médias. Ces événements sont distincts et ne peuvent être fusionnés en une seule conclusion de résiliation ou de continuité sans actes écrits officiels.

R23–R33 restent ouverts ; option B inchangée ; aucun tiers payant CNAM/mutuelle activé ou autorisé V1.



## 12. Clauses JORT 2019 sur durée, renonciation individuelle et règlements antérieurs (30/11/2026)

Le PDF français du JORT n°34 du 26/04/2019 a été ouvert et les articles 92 et 95 à 97 localisés dans la convention sectorielle CNAM–pharmaciens (pages 1296–1297). Le document porte la mention « traduction française pour information » ; le texte arabe publié au JORT fait foi et doit être contrôlé avant toute interprétation juridique définitive.

Constats textuels dans la traduction française informative :
- **Article 92 :** convention applicable à compter de son approbation par le ministre des Affaires sociales ; échéance initiale au 31/01/2020 ; reconduction par avenant entre les deux parties signataires au moins un mois avant expiration.
- **Article 95 :** un pharmacien peut renoncer à son conventionnement par lettre recommandée avec accusé de réception adressée à la CNAM ; la décision prend effet le 31e jour après réception.
- **Article 96 :** après cessation de son adhésion, le pharmacien reste responsable de ses manquements antérieurs ; les dispositions conventionnelles de contentieux restent applicables à son activité antérieure ; symétriquement, la CNAM demeure tenue de respecter ses obligations de règlement pour les sommes dues au titre de l'activité conventionnelle antérieure à la cessation effective.
- **Article 97 :** la réadhésion après renonciation est conditionnée au règlement des litiges et à l'exécution des sanctions éventuelles ; elle ne peut intervenir qu'après au moins un an à compter de la date d'effet de la renonciation, selon les règles de l'adhésion initiale.

Source primaire de publication : [JORT n°34 du 26/04/2019 — PDF français informatif](https://lake.jort.tn/journal-officiel/fr/2019/034.pdf), notamment lignes/pages 2822–2838 du texte extrait ; copie SPOT de la convention : https://spot.tn/media/articles/SPOT-CNAM-Convention-14-Fev-2019-.pdf. Le JORT précise que la version française est une traduction pour information ; vérifier l'arabe officiel.

### Conséquence d'analyse pour le dossier R23–R33

La convention initiale prévoit un mécanisme de renonciation **par pharmacien**, avec forme, date d'effet et conséquences sur les créances antérieures. Il faut donc distinguer strictement : (a) annonce syndicale de suspension collective du tiers payant ; (b) éventuelle décision CNAM/acte administratif ; (c) renonciations individuelles de pharmacies et dates de réception ; (d) maintien des obligations de règlement des créances nées avant cessation effective de l'adhésion ; (e) éventuelles dispositions spéciales ou avenants postérieurs qui modifient ces articles.

Cette lecture ne permet pas de conclure que chaque officine a renoncé à son conventionnement ni que toutes les créances seront effectivement payées sans examen des avenants, des faits et du droit applicable. Elle identifie une pièce et des questions précises à instruire auprès de la CNAM : accusés de réception individuels, date effective de cessation, état des créances antérieures, règles de liquidation et éventuelles dérogations postérieures.

Aucune règle de gestion CNAM n'est créée dans PHARM'OS sur cette seule base. R23–R33 restent ouverts ; option B inchangée ; aucun flux CNAM/mutuelle activé ou autorisé V1.



## 13. Contradiction à résoudre sur les délais de paiement : 14 jours ouvrables vs 60 jours (30/11/2026)

Le contrôle du JORT n°34/2019 a permis de lire l'article 40 dans la traduction française informative : la CNAM règle intégralement le pharmacien dans un délai de **14 jours ouvrables** à compter de la réception du décompte. Le même article prévoyait exceptionnellement, à titre transitoire et jusqu'au 31/12/2019, une prolongation possible jusqu'à 80 jours. L'article 53 est différent : il impose au pharmacien un délai maximal de **60 jours pour transmettre son décompte** après la dernière dispensation (avec règle spécifique pour décembre) ; ce n'est pas le délai de paiement de la CNAM.

Sources : [JORT n°34/2019, art. 40–41, pages 1289–1290](https://lake.jort.tn/journal-officiel/fr/2019/034.pdf) ; repérage textuel des articles : https://spot.tn/media/articles/SPOT-CNAM-Convention-14-Fev-2019-.pdf. La traduction française est informative ; le texte arabe officiel doit être contrôlé.

**Nouveau signal secondaire sur l'avenant n°5 :** La Presse du 25/12/2024 rapporte que la vice-présidente du SPOT présentait l'« avenant n°5/2024 » comme prolongeant le délai maximum de paiement à **60 jours**. Mosaïque FM du 11/12/2024 rapporte également la position du SPOT selon laquelle l'annexe/avenant n°5 fixe un délai de 60 jours, alors que le délai de la convention initiale était de 14 jours. Ces articles sont des sources secondaires et ne remplacent pas le texte de l'avenant :
- https://www.lapresse.tn/2024/12/25/convention-sectorielle-entre-la-cnam-et-le-syndicat-des-pharmaciens-les-pharmaciens-se-rebiffent-contre-la-cnam/
- https://www.mosaiquefm.net/mobile/fr/national-tunisie/1354393/pharmacies-privees-cnam-negociations-tendues

Un autre article rapporte qu'un accord de prolongation de la convention a été signé le 27/12/2024 avec prise d'effet au 01/01/2025 ; l'entrée SPOT « Avenant N 6-2025 » est publiée le 03/01/2025. Le rapprochement chronologique est cohérent, mais l'identité exacte des documents, leurs clauses et leur numérotation doivent être confirmées sur les originaux :
- https://www.webdo.tn/fr/actualite/national/tunisie-la-convention-cnam-pharmaciens-renouvelee/218667/
- https://www.tunisienumerique.com/prolongation-de-laccord-entre-la-cnam-et-les-pharmaciens-a-partir-du-1er-janvier-2025/
- https://spot.tn/index.php?cat=14&mayor=articles&page=4

**Point de contradiction à ne pas masquer :** le 06/11/2026, le SPOT a rappelé publiquement un délai de 14 jours ; les articles de décembre 2024 attribuaient à l'avenant n°5 une extension à 60 jours. L'avenant n°7, lu dans cette passe, ne fixe pas explicitement un nombre de jours de paiement : il institue le principe premier déposé–premier payé et harmonise les délais de traitement. Sans lecture de l'avenant n°5, de l'avenant n°6 et de leurs éventuelles approbations, il est impossible de conclure si le délai contractuel applicable en 2026 est 14 jours ouvrables, 60 jours, ou s'il existe une autre articulation.

**Conséquence produit et preuve :** ne pas encoder 14 ou 60 jours comme règle CNAM courante dans PHARM'OS. Obtenir les originaux n°5 et n°6, l'arrêté/JORT éventuel, la version arabe et une confirmation CNAM écrite du délai applicable aux créances selon date de dépôt, régime (ordinaire/APCI/accord préalable), et catégorie de dossier. R23–R33 restent ouverts ; aucun flux activé ; option B inchangée.


## 11. Nouvelle passe de recherche SPOT — publications du 02/11/2026 et limites d'accès (30/11/2026)

Une nouvelle recherche web ciblée confirme, sur les pages publiques indexées du SPOT, les trois publications suivantes, toutes datées du **02/11/2026** :

| Publication SPOT | Page publique de repérage | Ce qui est établi | Ce qui ne l'est pas |
|---|---|---|---|
| Affiche suspension CNAM FR | https://spot.tn/index.php?cat=14&mayor=articles | Le titre exact et la date 02/11/2026 apparaissent dans la liste publique indexée | Le fichier joint, son contenu, son auteur, son champ d'application et l'acte CNAM sous-jacent |
| Affiche suspension CNAM AR | https://spot.tn/index.php?cat=14&mayor=articles | Le titre exact et la date 02/11/2026 apparaissent dans la liste publique indexée | Le fichier arabe original, sa traduction contrôlée, son contenu et l'acte CNAM sous-jacent |
| Manuel de procédure pour le tiers payant et Ap | https://spot.tn/index.php?cat=14&mayor=articles | Le titre exact et la date 02/11/2026 apparaissent dans la liste publique indexée | Le manuel intégral, sa version, ses auteurs, son périmètre et son statut d'approbation |

La page d'accueil SPOT indexée confirme également ces trois titres parmi les actualités mises en avant : https://spot.tn/

Les pages d'archives SPOT qui listent les avenants n°5 et n°6 ont également été retrouvées dans les résultats indexés :
- n°5 : https://spot.tn/index.php?cat=14&mayor=articles&page=6 — entrée « Avenant N 5-2024 », datée du 28/12/2023, ainsi qu'une entrée distincte « communique CNAM -28-12-2023 -Avenant N 5 » ;
- n°6 : https://spot.tn/index.php?cat=14&mayor=articles&page=4 — entrée « Avenant N 6-2025 », datée du 03/01/2025.

**Limite technique de cette passe :** l'ouverture directe des pages d'archives SPOT a échoué avec une erreur de cache du navigateur de recherche. Les recherches ciblées sur le domaine SPOT n'ont pas exposé les URL des fichiers joints. Aucun PDF n°5, n°6, aucune affiche et aucun manuel n'a donc été téléchargé ou lu dans cette passe. Il serait incorrect de fabriquer une URL de fichier ou de présenter les publications comme des textes intégralement contrôlés.

### Conséquence pour le dossier probatoire

1. Les métadonnées publiques des trois publications du 02/11/2026 sont maintenant corroborées par la page d'accueil et la page d'actualités SPOT.
2. Elles ne constituent pas une décision CNAM, une notification individuelle, une modification conventionnelle ou une preuve de remboursement.
3. Les avenants n°5 et n°6 demeurent repérés par titre/date, mais leurs clauses, signatures, annexes et éventuelles approbations restent non vérifiées.
4. Le conflit relatif au délai de paiement (14 jours ouvrables dans l'article 40 de la convention initiale ; allégation médiatique d'un délai de 60 jours attribué à l'avenant n°5 ; position SPOT réaffirmant 14 jours en novembre 2026) demeure non résolu. Aucun délai ne doit être encodé dans PHARM'OS sur cette base.
5. Les demandes de pièces originales à CNAM/SPOT/ministère restent à préparer ; aucun courrier n'est envoyé et aucun contact externe n'est engagé.

**Statut inchangé :** R23–R33 restent ouverts ; Option B inchangée ; aucun flux CNAM/mutuelle activé ou autorisé V1 ; aucun GO, changement de statut, développement ou opération technique n'est déclenché par cette recherche.


## 14. Recherche complémentaire du 30/11/2026 — contrôle des indexations publiques et absence persistante des pièces jointes

Une nouvelle passe de recherche web ciblée a confirmé les pages SPOT d'archives et la page d'actualités principale, sans permettre de récupérer les pièces jointes.

### 14.1 Entrées SPOT confirmées

- La page d'archive SPOT `page=6` affiche « Avenant N 5-2024 » daté du 28/12/2023 et une entrée distincte « communique CNAM -28-12-2023 -Avenant N 5 ». La page d'archive est accessible comme résultat public indexé : https://spot.tn/index.php?cat=14&mayor=articles&page=6.
- La page d'archive SPOT `page=4` affiche « Avenant N 6-2025 » daté du 03/01/2025 : https://spot.tn/index.php?cat=14&mayor=articles&page=4.
- La page d'actualités SPOT affiche trois publications datées du 02/11/2026 : « Affiche suspension CNAM FR », « Affiche suspension CNAM AR » et « Manuel de procédure pour le tiers payant et Ap » : https://spot.tn/index.php?cat=14&mayor=articles.
- La page d'accueil SPOT affiche également ces trois titres parmi les publications mises en avant : https://spot.tn/.

### 14.2 Vérifications négatives et limites

Les recherches ciblées sur le domaine SPOT et les titres exacts n'ont pas fait remonter les fichiers joints sous forme d'URL PDF exploitable. L'ouverture directe des pages d'archives a échoué avec une erreur de cache. Le dépôt GitHub ne contient pas de copie des pièces sous les titres recherchés. Aucune URL de fichier n'est donc inférée et aucun document joint n'est déclaré lu.

| Pièce | Métadonnées vérifiées | Fichier joint | Contenu / clauses / portée |
|---|---|---|---|
| Avenant n°5 | Entrée SPOT 28/12/2023 et communiqué associé | Non récupéré | Non vérifié |
| Avenant n°6 | Entrée SPOT 03/01/2025 | Non récupéré | Non vérifié |
| Affiche suspension FR | Titre et date SPOT 02/11/2026 | Non récupérée | Non vérifié |
| Affiche suspension AR | Titre et date SPOT 02/11/2026 | Non récupérée | Non vérifié |
| Manuel tiers payant/AP | Titre et date SPOT 02/11/2026 | Non récupéré | Non vérifié |

### 14.3 Conséquences de gouvernance

1. Les entrées SPOT prouvent que ces publications ont été référencées publiquement par l'organisation professionnelle ; elles ne prouvent pas à elles seules la signature, l'approbation administrative, la force obligatoire ou le contenu des pièces.
2. Le conflit 14 jours ouvrables / 60 jours reste non résolu. L'allégation de 60 jours attribuée à l'avenant n°5 ne peut pas être traitée comme clause vérifiée.
3. Le manuel du 02/11/2026 ne peut pas devenir une spécification PHARM'OS tant que son texte, sa version, ses auteurs, son périmètre et son statut ne sont pas contrôlés.
4. Les affiches FR/AR ne prouvent pas une notification individuelle de la CNAM ou une décision réglementaire de suspension.
5. Il faut obtenir les fichiers directement auprès du SPOT/CNAM ou de leurs détenteurs autorisés, puis contrôler PDF, métadonnées, signatures, langue, annexes, empreinte SHA-256 et éventuels arrêtés/JORT. Aucune demande n'a été envoyée dans cette mission.

**Statut inchangé :** R23–R33 ouverts ; Option B inchangée ; aucun flux CNAM/mutuelle activé ou autorisé V1 ; aucun délai de paiement encodé ; aucun courrier, contact ou GO.


## 15. Source institutionnelle complémentaire — confirmation ministérielle de l'avenant n°4 et durée annoncée (30/11/2026)

Une page du **Ministère tunisien des Affaires sociales**, intitulée « Renouvellement de la convention sectorielle entre la caisse nationale d'assurance maladie et les pharmacies privées », a été retrouvée :
https://www.social.gov.tn/fr/renouvellement-de-la-convention-sectorielle-entre-la-caisse-nationale-dassurance-maladie-et-les

Le texte indexé indique que la CNAM a annoncé le renouvellement de la convention sectorielle par la signature de l'avenant n°4, « pour une durée d'une année à compter du 31 décembre courant ». Il rappelle également un accord signé le 28 décembre 2021 prolongeant la convention d'une année à compter du 31 décembre 2021, jusqu'au 31 décembre 2022.

**Portée probatoire :**
- Cette source institutionnelle corrobore l'existence de l'avenant n°4 et l'annonce officielle d'une prorogation annuelle dans le contexte de sa publication.
- Le texte indexé ne livre pas à lui seul l'intégralité de l'avenant n°4, ses clauses, sa version arabe, ni l'historique complet des renouvellements ultérieurs.
- La page n'a pas pu être ouverte lors de cette passe (erreur serveur 502) ; le constat repose sur son contenu indexé, à archiver en copie officielle dès que l'accès est rétabli.
- Elle ne permet pas de déduire le statut de la convention en 2026 ni de résoudre les avenants n°5/n°6 ou la portée de l'avenant n°7.

**Nouvelle action de preuve :** récupérer la copie officielle de cette page et l'arrêté/JORT n°107/2023 relatif à l'avenant n°4, puis les rapprocher du texte arabe signé. Ne pas traiter la durée « une année à compter du 31 décembre courant » comme preuve d'une prorogation au-delà de la période expressément annoncée.

### Distinction additionnelle — publication SPOT n°7

La page SPOT individualisée « Avenant N 7-15-01-2026 » est maintenant retrouvée sous l'URL https://spot.tn/?id=1288&mayor=articles. Elle expose le titre et la date de modification du 16/01/2026 ; le lecteur intégré est référencé comme iframe, mais l'ouverture de la page HTML ne livre pas le contenu du document. La lecture visuelle du PDF direct consignée en §11 demeure la base de l'analyse de son contenu ; la page HTML seule n'ajoute aucune preuve sur l'approbation administrative ou la consolidation de la convention.


## 16. Contrôle du manuel de procédures au regard de l'article 91 et désambiguïsation des avenants (30/11/2026)

### 16.1 Article 91 de la convention sectorielle CNAM–pharmaciens

Le texte publié au JORT n°34/2019, dans sa traduction française informative, comporte un **article 91** qui prévoit que les parties mettent à jour le manuel de procédures détaillant les modalités pratiques :
- de vérification ;
- de dispensation ;
- de traitement ;
- des moyens d'échange ;
- du dépôt des décomptes.

Le même article prévoit que le manuel est mis à disposition de tous les pharmaciens, responsables des centres et agents chargés de leur accueil.

Source : JORT n°34 du 26/04/2019, PDF officiel français informatif : https://lake.jort.tn/journal-officiel/fr/2019/034.pdf.

**Portée :** le « Manuel de procédure pour le tiers payant et Ap » affiché par le SPOT le 02/11/2026 peut relever du sujet visé par l'article 91, mais le seul titre ne démontre ni qu'il s'agit de la version mise à jour convenue par les deux parties, ni qu'il a été validé par la CNAM, ni qu'il est actuellement applicable. Il faut comparer le document intégral à l'article 91, identifier son auteur/version/date, ses visas ou signatures, les parties qui l'ont adopté et son mode de diffusion.

### 16.2 Confirmation institutionnelle de l'avenant n°4 — distinction avec la convention collective de travail

La page du Ministère des Affaires sociales déjà repérée confirme l'annonce du renouvellement par avenant n°4 et une durée annoncée d'une année à compter du 31 décembre courant. Une notice Diwan identifie précisément l'arrêté ministériel du 12/09/2023 portant approbation de l'avenant n°4 à la convention sectorielle CNAM–SPOT :
https://www.diwan.tn/fr/document/card/73095a13-b25e-41dc-9ad5-afdc576d6b32

Cette notice est un index documentaire, non la publication primaire. Elle confirme le titre, la nature d'arrêté ministériel, la date et les parties concernées ; la copie officielle JORT et l'annexe intégrale restent à archiver et vérifier.

**Alerte anti-confusion :** ne pas confondre les avenants n°5/n°6/n°7 de la convention sectorielle CNAM–SPOT (références SPOT 2023–2026) avec les avenants numérotés de la **convention collective sectorielle de travail des pharmacies d'officine**, qui est un instrument juridique différent entre employeurs et travailleurs. Les résultats JORT de 2025 sur l'avenant n°17 à la convention collective de travail ne prouvent rien sur l'avenant n°6 CNAM–SPOT.

### 16.3 État documentaire actualisé

- Article 91 : obligation conventionnelle de mise à jour et de diffusion d'un manuel ; le manuel SPOT du 02/11/2026 reste non récupéré/non authentifié.
- Avenant n°4 : arrêté du 12/09/2023 confirmé par notice documentaire et page institutionnelle ministérielle ; publication JORT/annexe complète à archiver.
- Avenants n°5 et n°6 : entrées SPOT confirmées, clauses et approbations non contrôlées.
- Avenant n°7 : PDF direct SPOT déjà lu visuellement selon §11 ; approbation administrative et consolidation juridique non établies.
- Délais de paiement : contradiction 14/60 non résolue.
- R23–R33 ouverts ; Option B inchangée ; aucun flux CNAM/mutuelle actif ou autorisé V1.



## 16. Avenant n°5 récupéré et lu intégralement — correction du constat antérieur (30/11/2026)

La page d'archive SPOT relative à l'entrée « Avenant N 5-2024 » (28/12/2023) conduit à une page article individualisée, puis à un PDF directement embarqué. Le fichier est maintenant accessible publiquement et a été ouvert sur ses trois pages, contrôlées visuellement :

- Page article SPOT : https://spot.tn/index.php?id=1133&mayor=articles
- PDF direct : https://spot.tn/media/articles/Avenant%20N5-2024.pdf
- Page d'archive : https://spot.tn/index.php?cat=14&mayor=articles&page=6

### 16.1 Contenu vérifié sur le PDF (3 pages)

Le document porte le titre « Convention sectorielle des pharmaciens d'officine — Avenant n°5 ». Il identifie la CNAM et le Syndicat des Pharmaciens d'Officine de Tunisie comme parties. La date manuscrite/portée est « Fait à Tunis, le 27 DEC 2023 » ; les signatures et cachets des deux parties sont visibles sur la page 3.

- **Article 1 — continuité d'activité en cas de décès ou de cession :** organise le maintien temporaire du code conventionnel du pharmacien décédé, dans la limite de 30 jours et sous conditions de désignation/autorisation d'un pharmacien responsable ; en cas de cession, le code reste valable jusqu'à la passation définitive et le pharmacien acquéreur doit déposer sa demande d'adhésion dans un délai maximal de 10 jours après passation.
- **Article 2 — commissions paritaires régionales :** crée une deuxième commission au Grand Tunis et répartit les compétences territoriales entre Tunis/Ben Arous et Ariana/Manouba.
- **Article 3 — modification de l'article 40 de la convention :** paiement intégral du pharmacien dans un délai de **14 jours ouvrables** à compter de la réception du décompte. À titre exceptionnel et transitoire, **pour l'année 2024 seulement**, le délai pouvait être prolongé jusqu'à un maximum de **60 jours** à compter de la réception du décompte.
- **Article 4 :** engagement de la caisse à payer les rejets non conventionnels consécutifs aux changements des codes PCT avant le 31/12/2023.
- **Article 5 :** engagement de simplification et modernisation des échanges ; les modalités et procédures techniques du système d'échange électronique devaient faire l'objet d'un avenant entre les parties dans un délai maximal d'un mois après la signature.
- **Article 6 :** reconduction de la convention sectorielle pour une année à compter du **1er janvier 2024**.

### 16.2 Portée probatoire et réserves

Cette pièce est une copie contractuelle publiée par le site de l'organisation professionnelle signataire, comportant les signatures/cachets apparents des deux parties. La lecture visuelle confirme le texte reproduit ci-dessus. Elle n'établit toutefois pas, à elle seule :
- l'authenticité indépendante des signatures ou le pouvoir des signataires ;
- l'existence et le contenu d'un arrêté ministériel d'approbation ou d'une publication JORT propre à l'avenant n°5 ;
- l'application de chacune des clauses à une pharmacie déterminée ;
- l'état consolidé de la convention après les avenants n°6 et n°7.

Le PDF SPOT est une source contractuelle de première main publiée par l'organisation signataire, mais ne doit pas être qualifié d'original administratif/JORT sans preuve supplémentaire.

### 16.3 Rectifications des constats antérieurs

Les sections 13, 14 et 15 précédentes indiquaient que le PDF n°5 n'avait pas été récupéré et que la clause alléguée de 60 jours ne pouvait pas être contrôlée. Ces formulations sont désormais **historiques et dépassées** pour l'avenant n°5.

La contradiction historique est clarifiée : l'avenant n°5 fixe bien le principe de 14 jours ouvrables et une dérogation exceptionnelle plafonnée à 60 jours, expressément limitée à l'année 2024. Les sources médiatiques de décembre 2024 ne suffisaient pas à le démontrer ; le PDF signé publié sur SPOT apporte maintenant le texte primaire contractuel correspondant.

L'avenant n°6 reste, lui, non lu : sa page article SPOT individualisée indique explicitement que l'utilisateur doit se connecter pour visualiser l'article et invite à contacter le secrétariat pour récupérer des identifiants. Aucun contournement de l'accès adhérent n'a été tenté. La page publique de repérage demeure : https://spot.tn/index.php?id=1207&mayor=articles. Le PDF, ses clauses, ses signatures et son éventuelle approbation restent à obtenir par voie autorisée.

### 16.4 Conséquence pour PHARM'OS

- Le délai de 60 jours de l'avenant n°5 n'est **pas** un délai courant démontré pour 2025 ou 2026 : il était explicitement transitoire pour 2024.
- L'article 6 proroge la convention à compter du 01/01/2024 pour un an ; il ne suffit pas à lui seul à établir la situation de 2025–2026.
- L'avenant n°7 signé le 15/01/2026 prévoit une prorogation d'un an à compter de cette date, mais l'articulation juridique complète avec l'avenant n°6 et la période du 01 au 14/01/2026 reste à vérifier.
- L'avenant n°5 ne suffit donc pas à fixer le délai de paiement applicable en novembre 2026. L'avenant n°6, les actes d'approbation pertinents, le texte arabe officiel et une confirmation écrite de la CNAM restent nécessaires.
- Aucun délai de paiement n'est encodé dans PHARM'OS ; aucun flux CNAM/mutuelle n'est activé ; option B inchangée ; R23–R33 restent ouverts.

**Contrôle effectué :** lecture visuelle des 3 pages du PDF SPOT n°5. Aucune lettre envoyée, aucun contact externe, aucun accès adhérent tenté, aucune action technique ou activation produit.



## 17. Nouvelle vérification anti-confusion de l'avenant n°6 et du corpus JORT (30/11/2026)

### 17.1 Entrée SPOT n°6 : existence de la publication, contenu non accessible

La page d'archives publique SPOT confirme l'entrée « Avenant N 6-2025 », datée du 03/01/2025 :
- Archive SPOT : https://spot.tn/index.php?cat=14&mayor=articles&page=4
- Résultat de liste complémentaire : https://spot.tn/?mayor=articles&page=3&type=art
- Page article individualisée précédemment repérée : https://spot.tn/index.php?id=1207&mayor=articles

La recherche publique ne livre pas le PDF ni le texte de l'avenant. La page individualisée a précédemment indiqué une restriction d'accès adhérent pour visualiser l'article et une invitation à demander les identifiants au secrétariat. La page d'archive est donc une preuve de métadonnées éditoriales (titre/date), pas une preuve de clauses, de signature, d'approbation ou d'entrée en vigueur. Aucun accès adhérent n'a été sollicité ni contourné.

### 17.2 Contrôle négatif des résultats JORT : éviter le faux avenant n°6

Les recherches ciblées dans les résultats JORT 2025 ont fait remonter un arrêté du 23 janvier 2025 approuvant un « avenant n°6 » à une convention sectorielle, mais le texte indique explicitement qu'il concerne les **médecins libéraux** et le Syndicat tunisien des médecins libéraux, non les pharmaciens. Il ne doit pas être rattaché à la convention CNAM–SPOT :
- JORT n°9 du 24/01/2025, PDF : https://lake.jort.tn/journal-officiel/fr/2025/009.pdf
- Résultat documentaire : https://www.juridoc.tn/document/loi-n--2004-71-du-2-aout-2004-portant-institution-d-un-regime-d-assurance-maladie/3266

Autre risque de confusion : le JORT n°46 du 17/04/2025 contient un avenant n°17 à la **convention collective sectorielle des pharmacies d'officines** (relations employeurs/salariés), et non un avenant à la convention CNAM–SPOT de tiers payant. Ce document est hors objet du présent dossier :
- JORT n°46/2025 : https://lake.jort.tn/journal-officiel/fr/2025/046.pdf
- Index JORT : https://www.jort.tn/view/journal-officiel/fr/2025/046/

### 17.3 État des preuves consolidé

| Pièce | Source actuellement contrôlée | État probatoire |
|---|---|---|
| Convention CNAM–SPOT 2019 | JORT n°34/2019, arrêté d'approbation et convention | Publication officielle contrôlée ; PDF français signalé comme traduction informative |
| Avenants n°1 à n°4 | Références d'approbation repérées, n°4 arrêté du 12/09/2023 / JORT n°107 | Références administratives identifiées ; conserver le contrôle pièce par pièce |
| Avenant n°5 | PDF SPOT trois pages, lu visuellement | Texte et signatures/cachets apparents contrôlés ; approbation JORT propre non établie |
| Avenant n°6 | Entrée SPOT du 03/01/2025 seulement | Texte intégral, annexes, signatures et approbation non contrôlés |
| Avenant n°7 | PDF SPOT deux pages, lu visuellement | Articles 1–3 et signatures/cachets apparents contrôlés ; approbation administrative/JORT non établie |
| Affiches suspension FR/AR du 02/11/2026 | Titres indexés SPOT | Fichiers et portée non contrôlés |
| Manuel tiers payant/AP du 02/11/2026 | Titre indexé SPOT | Texte, version et approbation non contrôlés |

La référence JORT officielle de l'avenant n°4 est l'arrêté du 12/09/2023 publié au JORT n°107 du 19/09/2023 : https://www.lois.tn/doc/62524. Cette référence ne permet pas de déduire le statut administratif des avenants n°5, n°6 ou n°7.

### 17.4 Conséquence de gouvernance

1. Ne pas traiter le résultat JORT « avenant n°6 » médecins comme une pièce pharmaciens.
2. Ne pas traiter l'avenant n°17 de la convention collective des pharmacies comme un avenant CNAM.
3. Ne pas supposer que la publication SPOT n°6 équivaut à une approbation JORT.
4. Le délai contractuel courant applicable après 2024 reste non établi tant que l'avenant n°6 authentifié, ses éventuelles annexes/approbations et la consolidation CNAM ne sont pas obtenus.
5. Le délai de 14 jours mentionné par le SPOT en novembre 2026 est une position publique syndicale ; il ne remplace pas la vérification consolidée des textes applicables et des éventuelles notifications individuelles.
6. R23–R33 restent ouverts ; Option B inchangée ; aucun flux CNAM/mutuelle activé ou autorisé V1 ; aucun délai encodé ; aucun courrier ni contact externe.

**Contrôle effectué :** recherches ciblées SPOT/JORT et lecture des métadonnées des résultats. Aucun PDF n°6 récupéré, aucune approbation n°6 attribuée aux pharmaciens, aucune conclusion d'absence d'approbation tirée de l'absence de résultat.


## 18. Recoupement des annonces de suspension du 1er novembre et du différend sur les paiements (30/11/2026)

### 18.1 Suspension du tiers payant annoncée par le SPOT

La page publique SPOT confirme l'existence de trois publications datées du 02/11/2026 : « Affiche suspension CNAM FR », « Affiche suspension CNAM AR » et « Manuel de procédure pour le tiers payant et Ap… ». Les titres et dates sont visibles dans l'archive publique, mais les fichiers joints n'ont pas été récupérés ni lus dans cette passe.

Des sources de presse indépendantes rapportent que le SPOT a annoncé le 30/10/2026 la suspension du tiers payant en pharmacie privée à compter du 01/11/2026. L'agence TAP rapporte cette annonce le 30/10 ; La Presse du même jour indique que le syndicat avait averti la CNAM le 19/10 et qu'il devait communiquer ultérieurement les informations officielles reçues sur le traitement des dossiers assurés.

- SPOT, archive des publications : https://spot.tn/index.php?cat=14&mayor=articles
- TAP, 30/10/2026 : https://www.tap.info.tn/fr/Portail-Titres-de-l-actualit%C3%A9/20749684-le-syndicat-des
- La Presse, 30/10/2026 : https://www.lapresse.tn/2026/10/30/pharmacies-privees-suspension-du-tiers-payant-a-partir-du-1er-novembre/
- Tunisia Numérique, 31/10/2026 : https://www.tunisienumerique.com/syndicat-des-pharmaciens-prives-suspension-du-tiers-payant-pour-les-assures-de-la-cnam-a-partir-du-dimanche-1er-novembre/

Ces éléments corroborent l'annonce professionnelle et sa date d'effet annoncée ; ils ne constituent pas une décision administrative de la CNAM et ne précisent pas, à eux seuls, les droits individuels ou les procédures de remboursement applicables.

### 18.2 Distinction avec la suspension des paiements dus aux pharmacies

Un article de Business News daté du 06/11/2026 rapporte que le ministre des Affaires sociales aurait déclaré, devant la commission parlementaire de la santé réunissant les deux chambres, avoir ordonné la suspension du versement des sommes dues aux pharmacies privées jusqu'à la reprise du tiers payant. Le même article rapporte que le CNOPT a demandé des clarifications, en présentant les propos attribués au ministre comme restant à confirmer.

Gnet rapporte également, le 06/11/2026, la réaction du CNOPT et le caractère conditionnel des déclarations attribuées au ministre. Ces publications sont des comptes rendus de presse : aucun procès-verbal parlementaire, arrêté, décision CNAM, instruction comptable ou notification écrite signée n'a été récupéré dans cette passe.

- Business News, 06/11/2026 : https://businessnews.com.tn/2026/11/06/cnam-pharmaciens-le-spot-denonce-les-promesses-non-tenues-et-rappelle-letat-a-ses-obligations/1427580/
- Gnet, 06/11/2026 : https://news.gnet.tn/tiers-payant-le-bras-de-fer-entre-pharmaciens-et-cnam-tourne-a-limpasse/

**Deux objets ne doivent donc pas être confondus :**
1. la suspension du tiers payant annoncée par le SPOT, qui concerne le mode de prise en charge au comptoir ;
2. la suspension alléguée du versement des créances dues aux pharmacies, rapportée comme une déclaration ministérielle du 05/11, dont l'acte et la portée administrative ne sont pas établis ici.

### 18.3 Conséquences de gouvernance PHARM'OS

- Ne pas coder une suspension générale de droits CNAM des assurés sur la seule base de l'annonce du SPOT.
- Ne pas assimiler l'arrêt du tiers payant à l'extinction des droits de remboursement des assurés.
- Ne pas enregistrer comme décision administrative opposable l'ordre de suspension des paiements rapporté par la presse sans obtenir l'acte, la notification ou une confirmation écrite de l'autorité compétente.
- Ne pas réutiliser automatiquement la procédure exceptionnelle de remboursement de décembre 2025 pour novembre 2026.
- Les affiches FR/AR, le manuel du 02/11/2026, le communiqué SPOT du 30/10, la correspondance SPOT du 19/10, toute réponse CNAM et toute instruction ministérielle restent à obtenir et à qualifier séparément.

**État probatoire :** annonce SPOT du 30/10 et date de suspension rapportées par plusieurs médias, dont TAP ; publications SPOT FR/AR et manuel confirmés par titres/date seulement ; suspension des paiements rapportée par la presse comme propos ministériel, acte primaire non obtenu. Aucune conclusion juridique sur les effets individuels ou la validité conventionnelle n'est tirée.

**Garde-fous inchangés :** Option B ; R23–R33 ouverts ; aucun flux CNAM/mutuelle activé ou autorisé V1 ; aucun délai de paiement 2025–2026 encodé ; aucun courrier, contact externe ou action technique.
