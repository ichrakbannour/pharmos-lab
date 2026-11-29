# PHARM'OS — Dossier de sources : TVA, fiscalité des médicaments et prix réglementés (R44/R51)

**Date :** 30/11/2026  
**Points concernés :** R44 (TVA) et R51 (prix réglementés), avec dépendances R42/R43.  
**Portée :** collecte initiale de sources officielles et signalement d'une contradiction avec une décision produit du PO. Ce dossier ne constitue ni avis fiscal, ni validation d'un taux pour chaque référence, ni modification de la décision PO.

## 1. Sources officielles repérées

1. **Ministère des Finances — FAQ fiscale, question « Quel est le taux de la TVA applicable aux médicaments et aux produits pharmaceutiques pour un pharmacien ? »**  
   https://www.finances.gov.tn/fr/faq?page=7  
   La réponse publiée indique un taux de **6 % depuis le 1er janvier 2016** pour les médicaments et produits pharmaceutiques (paragraphe I, point 4, tableau B nouveau annexé au code de la TVA), avec une exception de suspension de TVA pour les médicaments sans similaires fabriqués localement relevant des positions tarifaires 30.03 et 30.04.
2. **Loi n° 2025-17 du 12 décembre 2025 portant loi de finances pour 2026**, JORT n° 148 du 12 décembre 2025, p. 3343 et suivantes :  
   https://jort.tn/view/journal-officiel/fr/2025/148/loi-2025-17/  
   - Art. 16 : suspension de TVA sur les acquisitions locales de réactifs, solutions, fournitures, appareils et équipements destinés au contrôle des médicaments par l'ANMPS, sur attestation ponctuelle.
   - Art. 18 : financement de l'acquisition de médicaments spécialisés non inclus dans le régime de base de l'assurance maladie.
   - L'examen des dispositions de cette loi relatives aux médicaments n'a pas fait apparaître de modification générale du taux de TVA applicable aux ventes de médicaments en officine. L'article 110 fixe l'entrée en vigueur générale au 1er janvier 2026, sous réserve des exceptions prévues.
3. **Ministère des Finances — Système fiscal tunisien** :  
   https://www.finances.gov.tn/fr/apercu-general-sur-la-fiscalite  
   La page rappelle les taux généraux du système (18 %, 12 %, 6 %) et les règles d'assiette ; pour les médicaments, la FAQ spécifique ci-dessus est plus directement pertinente.
4. **DPM — Réglementation du médicament / prix des médicaments** :  
   https://dpm.tn/accueil/reglementation/28-banner/173-reglementation-du-medicament  
   La page répertorie le cadre du prix réglementé : lois n° 91-64, 95-42 et 99-41 ; décrets n° 91-1996 et 95-1142 ; arrêtés des 21 mai 1982, 14 mars 1988 et 29 février 1996 ; circulaires 137/92 et 60/92. Ce répertoire donne le cadre, mais pas à lui seul la grille de prix courante.
5. **PCT — Circulaire officielle n° 2026/30, juillet 2026**, référencée dans le jeu de données public Idaraty :  
   https://www.idaraty.tn/public/index.php/fr/datasets/phct-prix-medicaments-07-2026  
   Le jeu de données attribue la publication à la Pharmacie Centrale de Tunisie et annonce 306 références de prix de gros TTC, prix pharmacie TTC et prix public TTC. Il s'agit d'une mise à jour de prix (circulaire 2026/30), pas d'une preuve que les 306 lignes constituent l'intégralité du catalogue national.
6. **DPM — Liste des AMM en vigueur des médicaments à usage humain**, mise à jour au 07/10/2026 :  
   https://dpm.tn/medicament/humain/liste-des-medicaments  
   La page distingue listes par DCI, laboratoire, spécialité, classe thérapeutique, AMM supprimées et AMM suspendues. Ce référentiel AMM est distinct de la liste de prix PCT.
7. **DPM — Réglementation de la pharmacie privée** (cadre général des textes prix/produits) :  
   https://dpm.tn/accueil/reglementation/28-banner/168-reglementation-de-la-pharmacie-privee

## 2. Constat critique — taux TVA PO de 7 % vs source Ministère des Finances de 6 %

La décision produit du PO actuellement consignée prévoit un champ TVA par produit, un taux prérempli à **7 % en Tunisie**, modifiable par le pharmacien titulaire selon la nature fiscale du médicament ou une évolution de la loi de finances, avec historisation du taux appliqué à la vente.

La FAQ officielle du Ministère des Finances indique au contraire **6 % pour les médicaments et produits pharmaceutiques depuis le 1er janvier 2016**, avec suspension de TVA pour certaines spécialités sans similaires fabriquées localement relevant des positions tarifaires 30.03 et 30.04.

La loi de finances 2026 consultée ne semble pas modifier ce taux général pour les ventes en officine ; ses dispositions santé repérées portent notamment sur des acquisitions de l'ANMPS et des équipements médicaux.

**Conclusion documentaire :** le taux de 7 % ne peut pas être présenté comme le taux légal tunisien par défaut applicable à tous les médicaments sur la base des sources officielles trouvées. Il existe une contradiction entre le paramétrage métier PO de 7 % et la source officielle fiscale de 6 %.

**Arbitrage PO requis avant de transformer cette règle en valeur par défaut légale :**
- soit maintenir 7 % comme valeur provisoire de configuration, clairement non certifiée et modifiable par le titulaire ;
- soit remplacer le préremplissage des médicaments par 6 %, en conservant une gestion par produit des régimes de suspension/exonération et autres cas fiscaux ;
- soit fournir une source fiscale officielle plus récente ou une analyse écrite de l'expert-comptable/DGI justifiant le 7 % pour le périmètre précis des médicaments concernés.

Aucune modification de la décision PO ou du logiciel n'est effectuée par ce dossier.

## 3. Conséquences de conception à instruire pour R44

1. Distinguer **taux**, **régime fiscal** et **preuve d'application** : un produit peut relever du taux de 6 %, d'une suspension conditionnelle, d'une exonération ou d'un autre régime. Une suspension de TVA ne doit pas être automatiquement représentée comme un taux zéro sans avis fiscal.
2. Conserver par référence : code tarifaire/position, catégorie, taux ou régime, source légale, date d'effet, date de fin, justificatif et historique.
3. Laisser au titulaire le pouvoir d'actualiser les paramètres dans les limites définies par le PO, mais journaliser l'acteur, la date, la justification et l'effet sur les ventes futures.
4. Historiser la règle appliquée sur chaque vente ; ne jamais recalculer rétroactivement les ventes déjà clôturées sur la base d'un nouveau taux.
5. Faire valider le traitement fiscal des produits non médicamenteux vendus en officine (parapharmacie, dispositifs, accessoires, services) séparément de celui des médicaments.

## 4. Conséquences de conception à instruire pour R51

1. Distinguer le référentiel DPM/ANMPS des AMM en vigueur, supprimées ou suspendues du référentiel PCT des prix de vente.
2. Le cadre DPM répertorie les textes de prix réglementés ; les circulaires PCT publient les changements effectifs. Un prix catalogue historique ne doit jamais être considéré comme prix public actuel.
3. La circulaire PCT 2026/30 est une mise à jour datée (juillet 2026) et le jeu public repéré présente 306 lignes. Avant import, obtenir le fichier complet officiel et son périmètre (toutes spécialités ou seules références modifiées).
4. Chaque prix doit porter : source/circulaire, code PCT, prix grossiste, prix pharmacien, prix public, date d'effet, catégorie/tableau éventuel et statut (nouveau, modifié, retiré, suspendu).
5. Les prix homologués ne doivent pas être librement modifiables par l'officine ; seules les opérations expressément autorisées par les textes peuvent les modifier.

## 5. Questions à adresser à la DGI / expert-comptable / PCT / DPM

- Confirmer par écrit le taux applicable à chaque catégorie de médicaments en officine à la date d'effet actuelle, l'exception de suspension pour les positions 30.03/30.04 et la portée exacte de la FAQ 6 %.
- Confirmer si le 7 % PO peut correspondre à un sous-ensemble précis de produits ou à un ancien régime, et identifier le texte qui le fonde.
- Fournir la version intégrale et officielle de la circulaire PCT 2026/30 et confirmer si elle ne contient que les 306 lignes modifiées ou un catalogue complet.
- Confirmer le processus officiel de mise à jour des prix, l'autorité qui valide, la date d'effet et la manière de traiter un produit dont l'AMM est suspendue ou supprimée.
- Obtenir les textes et référentiels à jour des prix et régimes fiscaux pour les produits non médicamenteux vendus en officine.

## 6. Conclusion et statut

**Source fiscale officielle identifiée ; contradiction matérielle avec la règle métier PO de 7 % ; source de prix PCT récente identifiée mais périmètre du fichier à confirmer.**

R44 reste **OUVERT** et nécessite un arbitrage PO ainsi qu'une validation fiscale externe. R51 reste **OUVERT** jusqu'à réception du fichier PCT complet et à jour, et confirmation du processus officiel de mise à jour. R42/R43 restent ouverts pour la qualification des catégories et le statut AMM.

Aucun taux n'est modifié dans le produit ; aucun prix réglementé n'est importé ou déclaré validé par ce dossier.
