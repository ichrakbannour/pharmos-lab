# PHARM'OS — Addendum de sources EXT05 : retours de médicaments, supervision et délégation (R34, R35, R37)

**Date :** 30/11/2026  
**Dépôt de référence :** `ichrakbannour/pharmos-lab`, branche `main`  
**Nature :** complément de traçabilité documentaire, pas un avis juridique ni une validation réglementaire. Aucun code, test, schéma ou workflow n'est validé par ce document.

## 1. Résultat essentiel

Le contrôle des sources tunisiennes accessibles fait ressortir trois éléments utilisables, mais aucun ne suffit à autoriser la remise en vente d'un médicament rapporté par un patient ni à établir une liste exhaustive des actes délégables :

1. La loi n° 73-55 du 3 août 1973, notamment son article 13, réserve la préparation ou la délivrance d'un médicament à un pharmacien ou à une exécution sous sa surveillance directe. Le même article traite de l'assistance par des préparateurs diplômés et prévoit des conditions réglementaires pour leur assistance.
2. L'article 12 du code de déontologie pharmaceutique (décret n° 75-835 du 14 novembre 1975) définit l'exercice personnel comme la préparation/délivrance par le pharmacien lui-même ou la surveillance attentive des actes pharmaceutiques qu'il n'accomplit pas lui-même.
3. L'article 8 de la loi n° 92-117 du 7 décembre 1992 prévoit une mesure administrative de suspension/retrait/reprise/échange/remboursement en cas de danger grave ou imminent, sur décision du ministre compétent. Il ne constitue pas une règle générale de retour volontaire d'un médicament par un patient au comptoir.

**Conséquence :** R34 et R35 restent ouverts faute de règle officielle explicite trouvée sur le retour ordinaire au comptoir, la réintégration ou la destruction des produits rapportés. R37 reste ouvert : les textes confirment un principe de supervision, pas la liste précise des actes pouvant être délégués selon les qualifications.

## 2. Sources et portée

### 2.1 Loi n° 73-55 du 3 août 1973 — professions pharmaceutiques

- Source de consultation : [Loi n° 73-55, texte et référence JORT](https://lois.tn/doc/49495), JORT n° 30 du 10 août 1973 ; la page reproduit le texte et précise que la publication JORT fait foi.
- L'article 1 définit notamment la délivrance au public de médicaments comme activité pharmaceutique réservée.
- L'article 13 prévoit que les médicaments sont préparés ou délivrés par un pharmacien ou sous sa surveillance directe. Il prévoit également le recours à des préparateurs diplômés et renvoie à un arrêté ministériel pour les conditions dans lesquelles les pharmaciens peuvent être assistés par des pharmaciens ou étudiants en pharmacie.
- La version consolidée et les modifications ultérieures doivent être contrôlées avant toute conclusion juridique définitive.

**Limite :** cet article ne décrit pas à lui seul le traitement d'un retour patient, la réintégration en stock, ni toutes les habilitations numériques ou administratives.

### 2.2 Décret n° 75-835 du 14 novembre 1975 — code de déontologie

- Source professionnelle : [CNOPT — Code de déontologie pharmaceutique (PDF)](https://cnopt.tn/wp-content/uploads/2023/07/code-de-deontologie.pdf).
- L'article 12 pose le principe d'exercice personnel et de surveillance attentive des actes pharmaceutiques accomplis par autrui.
- L'article 10 impose le secret professionnel aux pharmaciens.
- La DPM répertorie ce décret dans sa page [Réglementation de la pharmacie privée](https://dpm.tn/accueil/reglementation/28-banner/168-reglementation-de-la-pharmacie-privee).

**Limite :** le principe de surveillance ne détermine pas, isolément, les actes pouvant être confiés à chaque catégorie de collaborateur, ni les conditions de délégation d'une annulation, d'une rectification de registre ou d'une décision de stock. Une position écrite du CNOPT/DPM reste nécessaire pour R37.

### 2.3 Loi n° 92-117 du 7 décembre 1992 — protection du consommateur

- Source : [JORT n° 83 du 15 décembre 1992 — loi n° 92-117](https://jort.tn/view/journal-officiel/fr/1992/083/loi-92-117/).
- L'article 1 couvre notamment la sécurité des produits et la loyauté des transactions.
- Les articles 3 à 5 portent sur la sécurité et la conformité des produits.
- L'article 8 permet au ministre, en cas de danger grave ou imminent, de suspendre la mise sur le marché, d'ordonner le retrait et, selon le cas, la reprise pour échange/modification/remboursement ou la destruction si nécessaire.

**Limite décisive :** cette disposition est une mesure administrative de sécurité déclenchée par l'autorité compétente. Elle ne prouve ni un droit général du consommateur à retourner tout médicament délivré, ni le droit de l'officine de remettre en vente un médicament spontanément rapporté. La traduction française du JORT est publiée « pour information » ; le texte arabe officiel fait foi.

### 2.4 Décret gouvernemental n° 2019-1013 du 11 novembre 2019 — exploitation des officines de détail

- Source : [JORT n° 91 du 12 novembre 2019, décret n° 2019-1013](https://jort.tn/view/journal-officiel/fr/2019/091/decret-gouvernemental-2019-1013/), pages 3770 et suivantes.
- Le texte organise les licences d'exploitation et la répartition des officines de détail.
- Son article 21 abroge expressément les dispositions antérieures contraires, et notamment le décret n° 92-1206 du 22 juin 1992 relatif à l'exploitation des officines de détail.

**Correction de veille :** le décret 92-1206 ne doit donc pas être cité comme texte actuel autonome sur l'exploitation des officines. Cette abrogation ne règle toutefois pas R34/R35 : le décret 2019-1013 porte principalement sur les licences, catégories, répartition et horaires des officines, pas sur les retours de médicaments rapportés par les patients. La traduction française est indiquée comme « pour information » ; seul le texte arabe fait foi.

## 3. Incidences sur les exigences EXT05

| Point | Ce que les sources établissent | Ce qui manque | Statut |
|---|---|---|---|
| R34 — médicament rapporté par un patient | Principes généraux de sécurité et obligations pharmaceutiques ; aucun texte identifié ici n'autorise une remise en vente ordinaire après retour patient | Position officielle DPM/CNOPT sur retour, chaîne de conservation, intégrité, emballage, froid, lot, péremption, fractionnement et catégories exclues | **OUVERT** |
| R35 — retour d'un médicament réglementé | Cadre général des professions pharmaceutiques ; les textes spécifiques aux substances réglementées sont recensés dans le dossier prescription/dispensation | Procédure actuelle par substance : registre, rectification, quarantaine, retour fournisseur, destruction, témoins et procès-verbal | **OUVERT** |
| R37 — délégation/supervision | Loi 73-55 art. 13 et code de déontologie art. 12 : délivrance par pharmacien ou sous surveillance directe/attentive ; préparateurs diplômés mentionnés | Liste des actes délégables par qualification ; distinction acte pharmaceutique / opération administrative / décision de stock ; portée de la délégation PO R-4 | **OUVERT** |

### Garde-fous produit maintenus

- Aucun produit rapporté par un patient ne revient automatiquement dans le stock vendable.
- Le passage en `EN_CONTROLE` reste une précaution de conception, pas une prétendue citation littérale d'un article de loi.
- Aucune réintégration, remise en vente, destruction ou rectification d'un registre de médicament réglementé ne doit être déclarée légalement autorisée sur la seule base des textes généraux ci-dessus.
- La décision PO R-4 demeure la règle fonctionnelle attendue pour PHARM'OS ; elle ne remplace pas l'avis réglementaire requis et ne ferme pas R37.
- Les textes spécifiques aux substances vénéneuses/réglementées doivent être examinés substance par substance ; le présent addendum ne les remplace pas.
- La loi 92-117, art. 8, ne doit pas être utilisée comme fondement d'une politique générale de retour commercial.

## 4. Questions externes à adresser

**À la DPM / Ministère de la Santé**
1. Existe-t-il une instruction, circulaire ou position officielle interdisant ou encadrant le retour au comptoir d'un médicament délivré à un patient ?
2. Un médicament rapporté par un patient peut-il, dans un cas quelconque, être réintégré et remis en vente ? Quelles conditions de preuve de conservation, emballage, scellé, température, lot et péremption s'appliquent ?
3. Quelles règles spécifiques s'appliquent aux substances réglementées en cas de retour physique, d'erreur de délivrance ou d'erreur d'inscription au registre ?
4. Quelle procédure et quelles pièces sont exigées pour retour fournisseur, quarantaine, destruction et rectification du registre ?

**Au CNOPT**
5. Quelle interprétation professionnelle doit être donnée aux articles 13 de la loi 73-55 et 12 du code de déontologie pour les actes de retour, de contrôle, de réintégration, d'annulation et de rectification ?
6. Quels actes peuvent être confiés à un préparateur diplômé, à un pharmacien assistant ou à un autre collaborateur, et sous quelle présence/surveillance ?

Les réponses doivent être datées, signées ou publiées sur un canal officiel, avec les textes et catégories auxquels elles s'appliquent.

## 5. Conclusion et statut

- **R34 : OUVERT.** Pas de preuve officielle suffisante autorisant une remise en vente générale après retour patient.
- **R35 : OUVERT.** Procédure spécifique aux substances réglementées non confirmée.
- **R37 : OUVERT.** Principe de supervision établi ; périmètre des actes délégables non établi.
- Aucun autre R n'est modifié par cet addendum.
- Aucun arbitrage PO, statut D, permission, test ou GO technique n'est créé ou modifié.
- Aucune validation juridique externe n'est acquise.

**Références croisées :** [Traçabilité réglementaire R34–R41 / EXT05](TRA%C3%87ABILITE_REGLEMENTAIRE_R34_R41_EXT05_20261130.md) ; [Dossier de sources prescription/dispensation](DOSSIER_SOURCES_PRESCRIPTION_DISPENSATION_R2_R7_R17_R19_R34_R37_20261130.md) ; [Tableau de pilotage documentaire courant](TABLEAU_PILOTAGE_DOCUMENTAIRE_COURANT_PHARMOS_20261130.md).


## 6. Complément R35 — substances vénéneuses et stupéfiants (30/11/2026)

Le contrôle du corpus officiel de la DPM confirme que le cadre des substances réglementées ne se limite pas à la loi 69-54 :

- La [DPM — réglementation du contrôle et du suivi des stupéfiants et psychotropes](https://dpm.tn/accueil/reglementation/28-banner/172-reglementation-du-controle-et-du-suivi-des-stupefiants-et-psychotropes) recense notamment la loi n° 69-54 du 26 juillet 1969, la loi n° 92-52 du 18 mai 1992 relative aux stupéfiants, ses textes modificatifs, ainsi que plusieurs arrêtés de mise à jour des tableaux et circulaires.
- La [loi n° 69-54, JORT n° 29 du 5 août 1969](https://lois.tn/doc/48801?lang=fr&pdf=fr) classe les substances en tableaux A, B et C et soumet les substances et préparations à des régimes distincts.
- Les articles 79 à 81 du texte reproduit traitent notamment de l'inscription de certaines prescriptions de tableau B dans le registre d'ordonnances, de la mention du numéro et de la date d'exécution sur l'ordonnance, et de la conservation pendant trois ans des prescriptions non renouvelables concernées.

**Limites :** la conservation de trois ans mentionnée à l'article 81 concerne les prescriptions visées par cet article ; elle ne peut être extrapolée à tous les registres de substances, aux opérations correctives, aux pièces comptables ou aux données de santé. Le catalogue DPM identifie les textes à consulter, mais les éléments récupérés ne fournissent pas de procédure générale complète de retour patient, de reprise fournisseur, de destruction avec témoins ou de rectification d'un registre après sortie.

**Conséquence R35 :** le périmètre réglementaire est mieux identifié, mais la procédure opérationnelle applicable doit être vérifiée par substance/tableau et par texte en vigueur, y compris les arrêtés de mise à jour. R35 reste **OUVERT**. Aucun workflow de retour/destruction ni règle de conservation n'est déclaré conforme sur cette seule base.
