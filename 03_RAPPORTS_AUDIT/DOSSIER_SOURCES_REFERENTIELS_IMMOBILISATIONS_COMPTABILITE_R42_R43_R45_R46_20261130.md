# PHARM'OS — Dossier de sources : référentiels, immobilisations et comptabilité (R42/R43/R45/R46)

**Date de recherche :** 30/11/2026  
**Points :** R42, R43, R45 et R46 — EXT06.  
**Portée :** collecte de sources officielles et normes comptables identifiées. Ce document n'est ni un avis juridique/fiscal/comptable, ni une validation des données actuellement importées, ni une autorisation de mise en production. Aucun statut R n'est fermé.

## 1. R42 — Catégories de produits et obligations distinctes

### Sources retrouvées

1. **Arrêté du ministre de la Santé du 20 novembre 2024** fixant la liste détaillée des produits relevant du domaine de compétence de l'ANMPS. La notice Diwan identifie l'arrêté, sa date, son origine ministérielle et son objet : https://www.diwan.tn/fr/document/card/86064016-6a0e-4de8-9438-9206d3693560
2. **ANMPS/DPM — Guide d'élaboration d'un dossier technique de dispositifs médicaux**, ID T-OP2-006-FR, révision 000, daté du 16/05/2025 : https://dpm.tn/images/pdf/procedure/t-op2-006-fr-000-guide-elaboration-dossier-technique-dm.pdf
   - Le contrôle des dispositifs médicaux importés s'effectue dans les cadres « avis technique » ou « analyse ».
   - Le dossier peut requérir la facture détaillée, le certificat de vente libre, la déclaration de conformité du fabricant, l'identifiant unique du dispositif (IUD-ID), le code produit, le lot ou toute référence unique assurant la traçabilité.
3. **ANMPS — note d'information du 05/06/2025**, nouvelle procédure de contrôle à l'importation des dispositifs médicaux, cosmétiques, compléments alimentaires et objets de puériculture : https://dpm.tn/images/pdf/procedure/fmg1002-2025-002.pdf
4. **ANMPS — formulaire d'engagement au contrôle technique à l'importation**, daté du 05/06/2025 : https://dpm.tn/images/pdf/procedure/f-op2-001-fr-000-engagement-pour-pour-soumission-au-cti.pdf. Il distingue les statuts « dispositif médical », « complément alimentaire », « produit cosmétique » et « objet de puériculture », et prévoit des classes I, IIa, IIb et III pour les dispositifs médicaux.
5. **DPM — enregistrement des dispositifs médicaux** : https://dpm.tn/controle-technique/enregistrement-des-dispositifs-medicaux. La page répertorie notamment des annexes relatives aux dispositifs médicaux implantables.

### Constat et limite

Ces pièces établissent que les catégories ne doivent pas être fondues dans un type générique unique : les dispositifs médicaux ont des classes et identifiants/traçabilités spécifiques ; les produits cosmétiques, compléments alimentaires et objets de puériculture relèvent aussi de procédures propres dans le périmètre d'importation et de contrôle technique décrit.

Elles ne constituent pas une nomenclature exhaustive de toutes les catégories vendues en officine, ni une matrice complète des obligations de vente au détail, de vigilance, de conservation, de lot/série ou de rappel pour chaque famille. Les règles de matériovigilance/cosmétovigilance et leur applicabilité exacte à l'officine restent à établir à partir des textes sectoriels en vigueur et de réponses DPM/ANMPS.

### Conséquence PHARM'OS

- Conserver une catégorie métier interne distincte du statut réglementaire officiel.
- Ne pas considérer la liste des types logiciels comme nomenclature légale exhaustive.
- Pour les dispositifs médicaux, prévoir la possibilité de porter classe, fabricant, référence/code, UDI-ID et lot/série lorsque la source et le périmètre du produit l'exigent.
- Ne pas appliquer automatiquement les règles médicament (AMM, lot, prix) à tous les accessoires, cosmétiques, compléments ou dispositifs médicaux.

**R42 reste OUVERT.** Il manque une matrice officielle consolidée des catégories et obligations de commercialisation/traçabilité applicables à une officine tunisienne, y compris les règles de vigilance et les cas d'usage.

## 2. R43 — Classes thérapeutiques, AMM et génériques

### Sources retrouvées

1. **DPM — liste des AMM en vigueur des médicaments à usage humain**, mise à jour au 07/10/2026 : https://dpm.tn/medicament/humain/liste-des-medicaments
   - La page annonce des vues par DCI, laboratoire, spécialité, classe thérapeutique et AMM par spécialité/laboratoire.
   - Elle répertorie également les listes d'AMM supprimées et suspendues, ainsi qu'un fichier Excel complet.
2. **ANMPS/DPM — Répertoire des médicaments génériques**, version janvier 2024 : https://dpm.tn/images/pdf/liste_groupes_generiques-09-07-2024.pdf
   - Le préambule indique que le répertoire regroupe les spécialités génériques enregistrées en Tunisie jusqu'au 31/12/2023 et qu'une révision annuelle est prévue.
   - Il distingue spécialité de référence (R), génériques (G), groupes sans spécialité de référence et excipients à effet notoire.
3. **OMS — système ATC/DDD** : https://www.who.int/standards/classifications/other-classifications/the-anatomical-therapeutic-chemical-classification-system-with-defined-daily-doses
   - L'OMS décrit l'ATC comme une classification des médicaments par organe/système, propriétés thérapeutiques, pharmacologiques et chimiques, conçue comme outil d'étude de l'utilisation des médicaments.
   - Le Centre collaborateur OMS de méthodologie des statistiques pharmaceutiques est chargé de maintenir et réviser la classification : https://www.who.int/tools/atc-ddd-toolkit/methodology
4. **OMS — politique de copyright et d'autorisations** : https://www.who.int/about/policies/publishing/copyright et https://www.who.int/about/policies/publishing/permissions
   - La politique distingue les publications sous licence ouverte des matériaux nécessitant une autorisation ; elle précise notamment que l'utilisation commerciale de certains contenus OMS nécessite une permission.
   - Cela ne suffit pas à établir les conditions exactes de licence de la base ATC/DDD elle-même. Il faut demander au Centre collaborateur les conditions applicables à l'intégration et à la redistribution dans un logiciel commercial.

### Constat et limite

La liste DPM des AMM au 07/10/2026 constitue une source datée de statut d'autorisation, avec listes séparées des AMM en vigueur, supprimées et suspendues. Le répertoire génériques de janvier 2024 est un autre objet, dont le périmètre s'arrête explicitement aux enregistrements jusqu'au 31/12/2023. Ces deux sources ne doivent pas être confondues ni fusionnées en un seul champ « classe thérapeutique ».

La présence d'une vue DPM par classe thérapeutique ne démontre pas que la classification est ATC, ni que sa réutilisation commerciale est libre. L'ATC est un référentiel international distinct, maintenu par le Centre collaborateur OMS. Les droits précis d'utilisation, de stockage, de transformation et de redistribution des codes/données ATC dans PHARM'OS n'ont pas été obtenus.

### Conséquence PHARM'OS

- Conserver distinctement : classification interne (D84), classe thérapeutique publiée par la DPM, statut AMM daté, statut générique/référence issu du répertoire ANMPS, et éventuel code ATC sous réserve de licence.
- Versionner chaque source avec date de publication, date d'effet, date d'extraction et historique des suppressions/suspensions.
- Ne pas extrapoler le répertoire génériques 2024 à novembre 2026.
- Ne pas annoncer un champ ATC comme référentiel officiel PHARM'OS tant que la source et les droits d'usage n'ont pas été confirmés.

**R43 reste OUVERT.** Il manque une version actualisée du répertoire génériques, la confirmation du périmètre/licence des classes DPM et une réponse écrite du Centre collaborateur OMS sur l'utilisation commerciale des données ATC/DDD.

## 3. R45 — Immobilisations, seuils et amortissements

### Sources retrouvées

1. **Norme comptable tunisienne NC 05 — Immobilisations corporelles**, texte diffusé par l'Ordre des experts-comptables de Tunisie : https://oect.org.tn/wp-content/uploads/2023/01/NC_05.pdf
   - §6 : définition des immobilisations corporelles et de l'amortissement.
   - §7 : inscription à l'actif si avantages économiques futurs probables et coût mesurable de manière fiable.
   - §10 : pour certains éléments de faible valeur, il est opportun de regrouper les éléments et d'appliquer les critères à leur valeur globale.
   - §11 : composants ayant des flux d'avantages ou durées d'utilisation spécifiques à comptabiliser séparément.
   - §26–39 : répartition systématique du montant amortissable sur la durée d'utilisation ; durée estimée selon l'usage, l'usure, l'obsolescence et les limites juridiques ; méthode cohérente avec la consommation des avantages et réexaminée périodiquement.
2. **Code IRPP/IS, article 12 bis**, version consultée : https://lois.tn/code/irpp-is
   - L'amortissement fiscalement déductible suit les règles comptables dans la limite des annuités linéaires calculées selon les taux maximum.
   - Les actifs immobilisés de faible valeur ne dépassant pas 500 TND peuvent être totalement déduits au titre de l'exercice de mise en service.
3. **Loi de finances n° 2018-56 du 27 décembre 2018 pour 2019, article 25**, commentée par la **Note commune DGI n° 2/2019** : https://jibaya.tn/wp-content/uploads/2024/02/Note-Commune-N%C2%B002-2.pdf
   - La note officielle confirme le relèvement du seuil d'amortissement fiscal intégral de 200 à 500 TND.
   - Elle précise l'application aux amortissements déductibles au titre de l'année 2018 et des années ultérieures.
4. **Décret n° 2008-492 du 25 février 2008** : notice Diwan https://www.diwan.tn/fr/document/card/5a5f3e69-a6f2-446a-8624-8fc3bed1d199
   - Il fixe les taux maximum d'amortissement linéaire, les durées minimales de certains actifs exploités en leasing et, dans sa version initiale, un seuil de faible valeur de 200 TND.
   - La note commune 2/2019 confirme le seuil de 200 TND prévu initialement et son relèvement ultérieur à 500 TND par la loi de finances 2019.

### Constat déterminant

**Le seuil fiscal de 500 TND n'est pas une règle générale de comptabilisation permettant de passer automatiquement tout achat inférieur ou égal à 500 TND en charge.** Il concerne la déduction fiscale intégrale des actifs immobilisés de faible valeur. La NC 05 impose une analyse comptable distincte, et son §10 avertit que certains éléments de faible valeur doivent être appréciés en groupe.

La durée d'amortissement comptable est liée à la durée d'utilisation estimée et aux avantages économiques attendus ; elle ne se déduit pas mécaniquement des seuls taux maximum fiscaux. Les règles de déduction fiscale, les taux maximum, les durées de leasing et la comptabilisation financière doivent donc rester des paramètres séparés.

### Conséquence PHARM'OS

- Distinguer la décision comptable « immobiliser/charge » de la déductibilité fiscale.
- Prévoir une fiche d'actif avec coût, date de mise en service, composants éventuels, durée utile estimée, méthode, valeur résiduelle, révisions et pièces justificatives.
- Paramétrer séparément les plafonds fiscaux et seuils, avec date d'effet et source.
- Ne pas figer les taux fiscaux ni le seuil dans le moteur comptable sans validation par l'expert-comptable et vérification de la version consolidée des textes.

**R45 reste OUVERT.** La NC 05 et le seuil fiscal de 500 TND sont documentés, mais la matrice complète des taux maximum actuels, leur actualité, les cas leasing et les règles sectorielles doivent être confirmés par l'expert-comptable/DGI.

## 4. R46 — Plan de comptes, journaux informatisés et pré-comptabilité

### Sources retrouvées

1. **Loi n° 96-112 du 30 décembre 1996 relative au système comptable des entreprises**, JORT n° 105 du 31/12/1996 : https://jort.tn/view/journal-officiel/fr/1996/105/loi-96-112/
   - Art. 2 : comptabilité appuyée sur pièces justificatives, livres comptables et états financiers.
   - Art. 7–10 : système composé du cadre conceptuel et de normes générales, techniques et sectorielles.
   - Art. 11 : journal général, grand livre, livre d'inventaire et balance ; journal général et livre d'inventaire cotés/paraphés ; livres sans blanc ni altération.
   - Art. 12–13 : enregistrement chronologique, opération par opération et jour par jour, avec origine, contenu, imputation et références des pièces ; report au grand livre.
   - Art. 14–15 : journaux auxiliaires informatisés identifiés, numérotés et datés dès leur élaboration, avec garanties de preuve ; centralisation au moins mensuelle ; document décrivant l'organisation comptable et les liens aux pièces justificatives.
   - Art. 25 : conservation pendant au moins dix ans des états financiers, documents, livres, balances et pièces justificatives visés.
2. **Arrêté du ministre des Finances du 31 décembre 1996 approuvant les normes comptables**, JORT n°105, p.2699 : https://jort.tn/view/journal-officiel/fr/1996/105/arrete-1996-12-31-approbation-normes-comptables/
   - Il approuve notamment NC 01 (norme générale) et NC 05 (immobilisations corporelles).
3. **NC 01 — Norme comptable générale**, texte diffusé par l'OECT : https://oect.org.tn/wp-content/uploads/2023/01/NC_01.pdf
   - §21–26 : organisation comptable, chemin de révision, plan de comptes et livres.
   - §23–25 : le plan de comptes est propre à l'entreprise, suffisamment détaillé, adapté au statut et à l'activité ; la nomenclature générale peut être subdivisée ou regroupée sous conditions.
   - §48–50 : pour les documents informatiques, identification par numérotation des pages, date système non modifiable et programme empêchant l'annulation ou modification des opérations validées ; documentation du système accessible au contrôle.
   - §51–60 : documentation des procédures, chemin de révision, pièces justificatives fiables, enregistrements définitifs, validation au plus tard à la fin de chaque mois, clôture garantissant chronologie et intangibilité ; les totaux des journaux auxiliaires informatisés sont transcrits sur le journal général coté et paraphé.
   - §63 : le manuel comptable décrit l'organisation, les méthodes de saisie/traitement, politiques, plan de comptes, procédures de collecte/contrôle, classement/archivage, livres obligatoires et liens aux pièces.
4. **Ministère des Finances — Conseil national de la comptabilité** : https://www.finances.gov.tn/fr/conseil-national-de-la-comptabilite-cnc
   - La page officielle rappelle le cadre légal du système comptable : loi 96-112, décret 96-2459 sur le cadre conceptuel et arrêtés approuvant les normes comptables.

### Constat déterminant pour le produit

Le plan de comptes standard est un point de départ, pas un plan légal identique et immuable pour toutes les officines : NC 01 permet à chaque entreprise d'adapter la nomenclature à son statut et à ses activités, sous réserve de conserver une organisation suffisante pour l'enregistrement, les états financiers et le contrôle. Cela concorde avec D83 (plan standard indicatif et modifiable) sans pour autant valider le schéma comptable PHARM'OS.

La loi et NC 01 imposent des exigences plus précises que la seule génération d'un export CSV/PDF : chemin de révision, identification, datation, numérotation, pièces probantes, validation des enregistrements, clôture, intangibilité, documentation du traitement et centralisation des journaux auxiliaires vers le journal général coté/paraphé.

**Un export de pré-comptabilité PHARM'OS n'est donc pas automatiquement un journal légal ni une comptabilité complète.** Il faut faire examiner le schéma d'export et la frontière entre journal auxiliaire, outil préparatoire et livres comptables officiels par un expert-comptable tunisien. Il faut également documenter qui tient et valide les livres, comment l'export se raccorde aux pièces, comment les écritures sont reprises et centralisées, et quelles opérations restent dans le logiciel comptable du cabinet.

### Conséquence PHARM'OS

- Maintenir le caractère indicatif de la pré-comptabilité et du plan de comptes (D80/D83).
- Produire un mapping explicite des opérations PHARM'OS vers les comptes et journaux, sans présumer du plan propre à chaque officine.
- Pour tout export, préserver l'identifiant source, l'origine, la date d'opération et de pièce, l'imputation, le justificatif, la séquence, le statut de validation et le lien de correction.
- Documenter le chemin de révision, la périodicité de validation/clôture, les règles de reprise et la centralisation mensuelle.
- Ne pas présenter l'export comme un journal général conforme avant validation écrite par l'expert-comptable et analyse des exigences de cotation/paraphe.

**R46 reste OUVERT.** Les textes de base sont identifiés, mais l'acceptabilité du schéma PHARM'OS, de ses exports et de leur intégration aux livres officiels n'est pas validée.

## 5. Questions à faire trancher par les interlocuteurs compétents

### DPM / ANMPS — R42/R43
- Fournir la nomenclature actuelle des familles de produits et obligations applicables à la vente en officine, et préciser les catégories soumises à contrôle technique, enregistrement, traçabilité lot/série/UDI et vigilance.
- Confirmer les dernières versions des listes AMM et génériques et leur périodicité de publication.
- Identifier la classification thérapeutique officielle publiée par DPM, son schéma, son historique et ses conditions de réutilisation.

### Centre collaborateur OMS — R43
- Confirmer les conditions d'utilisation commerciale des codes/données ATC, de stockage, d'adaptation, de mise à jour et de redistribution dans un logiciel SaaS et On-Prem.

### Expert-comptable / DGI — R45/R46
- Confirmer les taux maximum d'amortissement actuellement applicables et le texte consolidé qui les porte.
- Distinguer seuil fiscal de 500 TND, seuils de matérialité comptable et traitement groupé d'éléments de faible valeur.
- Valider les méthodes/durées, composants, dates de mise en service et cas de leasing.
- Examiner le mapping comptable, les exports, la validation/clôture, la centralisation et la reprise dans les livres officiels.

## 6. Statuts et garde-fous

| Point | État après recherche | Motif |
|---|---|---|
| R42 | **OUVERT** | Sources ANMPS identifiées, mais matrice exhaustive officine/vigilance non obtenue |
| R43 | **OUVERT** | AMM datées et génériques 2024 repérés ; actualité du répertoire et licence ATC non confirmées |
| R45 | **OUVERT** | NC 05 et seuil fiscal 500 TND documentés ; taux maximum actuels et cas pratiques à confirmer |
| R46 | **OUVERT** | Loi 96-112 et NC 01 précisent les exigences ; conformité du schéma/export PHARM'OS non démontrée |

Aucun point R n'est fermé. Aucun seuil, taux, plan de comptes ou classe thérapeutique n'est codé/validé par le présent dossier. Aucun test, migration, changement de schéma, déploiement ou intervention DEMO n'a été effectué.
