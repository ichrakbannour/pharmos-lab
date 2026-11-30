# PHARM'OS — Dossiers de questions pour validations externes VEF-01 à VEF-13

**Date :** 30/11/2026  
**Version :** candidate v1.0  
**Statut :** préparation documentaire uniquement — non transmis  
**Source des définitions :** [Matrice de provenance VEF-01 à VEF-13](MATRICE_PROVENANCE_VEF_01_13_20261130.md), candidate v1.1, fondée sur les trois enregistrements FINANCE originaux du 10/11/2026.  
**Périmètre :** transformer chaque définition canonique en questions fermées et pièces probantes attendues. Ce document ne désigne pas définitivement les autorités/interlocuteurs, ne constitue pas un avis juridique et ne vaut aucune validation.

## 1. Règles communes de saisine

Chaque dossier à soumettre doit être adapté à l'autorité réellement compétente et préciser :
1. le contexte opérationnel PHARM'OS et le mode de déploiement concerné (SaaS ou On-Prem) ;
2. les rôles concernés (titulaire, ADMIN-PHARMACIEN, collaborateur autorisé, comptable externe) ;
3. les écrans, champs, journaux, exports et scénarios exacts à examiner, sur pièces et captures expurgées ;
4. les textes applicables et leur version/date d'effet ;
5. les hypothèses, exclusions et limites de l'avis ;
6. la date de réponse, l'identité/qualité du signataire et les éventuelles réserves.

Une réponse générale, orale, non signée ou portant sur un autre système/pays ne clôture pas la VEF. Les questions doivent être adressées séparément aux acteurs concernés : une banque ne valide pas les obligations fiscales ; un expert-comptable ne délivre pas une autorisation INPDP ; une réponse syndicale ne remplace pas un acte administratif.

## 2. Dossiers individuels

### VEF-01 — Comptabilité tunisienne : règlements, frais, transferts et TVA
**Objet canonique :** constatation des règlements carte/chèque, frais bancaires, transfert caisse → banque, TVA.  
**Pistes à confirmer :** expert-comptable/OECT pour traitement comptable ; DGI ou conseil fiscal compétent pour questions fiscales.

Questions à faire trancher :
- À quel moment et sur quelle pièce comptabiliser un règlement par carte (autorisation, télécollecte, crédit effectif du compte) ?
- Comment comptabiliser les commissions, frais fixes, rétrocessions, impayés et remboursements monétiques ?
- Quel traitement pour un chèque remis, encaissé, rejeté puis représenté ?
- Comment tracer un transfert de caisse vers banque sans créer une recette ou dépense artificielle ?
- Comment traiter les écarts entre date de vente, date d'encaissement, date de valeur et date de relevé ?
- Comment appliquer et documenter le taux de TVA applicable par produit/opération, les corrections et les périodes fiscales ?

**Pièces PHARM'OS :** journal des ventes, journal de caisse, bordereau de remise, relevé bancaire, rapprochement, journal TVA, exemples de remboursements et écritures d'écart.  
**Livrable attendu :** note signée avec schémas d'écritures, dates de rattachement, pièces justificatives, règles TVA et cas d'exception.

### VEF-02 — Qualification des états et mentions de comptabilité réglementaire
**Pistes à confirmer :** expert-comptable/OECT ; DGI uniquement pour les conséquences fiscales ou déclaratives relevant de sa compétence.

Questions :
- Les états/exports PHARM'OS examinés peuvent-ils être qualifiés de livres, journaux ou états comptables réglementaires ?
- Si non, quelles mentions obligatoires doivent préciser qu'ils sont des états de gestion/pré-comptables ?
- Quels formats, signatures, numérotations, inaltérabilité, clôtures ou procédures externes sont requis avant toute qualification réglementaire ?
- Quelles limites doivent apparaître sur les PDF/exports pour éviter de présenter PHARM'OS comme logiciel de comptabilité certifié ou agréé si cette qualification n'est pas établie ?

**Pièces :** maquettes et exemples réels expurgés des états, métadonnées, mécanismes de correction, clôture, audit trail.  
**Livrable :** avis explicite par type d'état et formulation des mentions autorisées/interdites.

### VEF-03 — Données de carte et titulaire (INPDP)
**Pistes à confirmer :** INPDP pour formalités et protection des données ; banque/acquéreur pour données de paiement et PCI/contrat.

Questions :
- Quels champs de carte et du titulaire PHARM'OS peut-il collecter, afficher, transmettre ou conserver ?
- PHARM'OS peut-il stocker un PAN complet, un cryptogramme, un token, les quatre derniers chiffres, un identifiant transaction ou le nom du porteur ? Préciser chaque champ séparément.
- Quelles formalités préalables, déclarations, autorisations, analyses ou mesures sont applicables selon SaaS/On-Prem, hébergement, sous-traitance et transferts transfrontaliers ?
- Quelles durées, finalités, droits d'accès, chiffrement, journalisation, suppression et notifications sont exigés ?
- Quelle répartition des rôles entre pharmacie responsable de traitement, APEX éditeur/sous-traitant, hébergeur et acquéreur ?

**Pièces :** cartographie des données et flux, registre de traitement, contrats, localisation hébergement, sous-traitants, politiques d'accès et rétention.  
**Livrable :** réponse INPDP/formalités applicables + exigences acquéreur distinctes ; aucun PAN/CVV ne doit être introduit sur la seule base d'un avis informel.

### VEF-04 — Conservation des justificatifs financiers
**Pistes :** DGI, expert-comptable/OECT, INPDP pour les données personnelles contenues dans les pièces.

Questions :
- Quelle durée légale s'applique à chaque catégorie : facture, ticket, bordereau, chèque, relevé, justificatif de frais, preuve carte, avoir, remboursement, journal de caisse ?
- Quel événement déclenche le délai : émission, clôture exercice, déclaration, fin de relation ou dernier mouvement ?
- Quelles règles de conservation originale, copie, numérisation, valeur probante et intégrité s'appliquent ?
- Quelles suspensions/interruptions en cas de contrôle, litige ou contentieux ?
- Comment concilier conservation légale, minimisation et effacement des données personnelles ?

**Pièces :** inventaire des pièces PHARM'OS, modes de stockage, politique sauvegarde/export, accès et suppression.  
**Livrable :** matrice par catégorie avec texte, durée, point de départ, support et exception.

### VEF-05 — Chèques : rejet, représentation et recouvrement
**Pistes :** banque tirée/remettante, juriste, expert-comptable.

Questions :
- Quels statuts et preuves bancaires établissent remise, rejet, motif, représentation, paiement ou impayé ?
- Quelles procédures/délais et mentions sont applicables à la représentation et au recouvrement ?
- Comment distinguer dette client, incident bancaire, frais et encaissement définitif ?
- Quelle procédure d'annulation/correction sans effacer l'historique initial ?
- Quelles données peuvent être communiquées au client et quels justificatifs conserver ?

**Pièces :** convention bancaire, bordereaux, avis de rejet, avis de frais, scénarios de représentation.  
**Livrable :** procédure validée et tableau des statuts/événements/preuves ; aucune règle de délai ne doit être codée sans source datée.

### VEF-06 — Remboursement par carte
**Piste principale :** banque acquéreur/prestataire monétique ; expert-comptable pour le traitement des écritures.

Questions :
- Le remboursement doit-il être lié à la transaction d'origine ? Dans quelles limites de montant et de délai ?
- Quels statuts distinguent demande, acceptation, exécution, rejet et crédit effectif ?
- Quels frais restent dus ou sont restitués ?
- Comment traiter remboursement partiel, carte expirée, carte remplacée, transaction contestée et double remboursement ?
- Quelle preuve fait foi : ticket TPE, portail acquéreur, relevé bancaire ou autre ?

**Pièces :** contrat commerçant, guide monétique, API/terminal, tickets et relevés expurgés.  
**Livrable :** procédure acquéreur versionnée, cas limites et preuves à conserver.

### VEF-07 — Clôture journalière et rattachement des opérations
**Pistes :** expert-comptable/OECT ; DGI pour obligations déclaratives.

Questions :
- Quelle date comptable rattacher à une vente, un encaissement différé, un remboursement et une opération après minuit ?
- Une clôture opérationnelle par poste/caisse peut-elle différer de la journée comptable ?
- Quelles opérations restent possibles après clôture et comment les tracer ?
- Comment traiter les ventes hors connexion et leur synchronisation ultérieure ?
- Quels journaux doivent être figés, signés, exportés ou rapprochés ?

**Pièces :** spécification des journées, fuseau horaire, clôtures, opérations hors ligne, corrections et journaux.  
**Livrable :** règles de date et de clôture par type d'événement, avec exemples datés.

### VEF-08 — Responsabilité du titulaire, délégations et accès comptable
**Pistes :** CNOPT/autorité professionnelle, ministère compétent, juriste ; OECT pour périmètre d'accès du comptable.

Questions :
- Quelles responsabilités restent personnellement attachées au pharmacien titulaire ?
- Quelles opérations financières peuvent être déléguées, à quelles personnes et sous quelles limites ?
- Un comptable externe peut-il consulter/exporter les données sans pouvoir modifier les opérations métier ?
- Quelles obligations de contrôle, validation, traçabilité, révocation et séparation des tâches ?
- Quelles responsabilités et obligations s'appliquent à l'éditeur et à l'hébergeur ?

**Pièces :** matrice des rôles/droits, délégations, journaux d'accès, contrat de sous-traitance et procédures de révocation.  
**Livrable :** avis par tâche et rôle ; ne pas assimiler rôle logiciel et habilitation légale.

### VEF-09 — Limites éventuelles sur espèces, retraits et dépôts
**Pistes à identifier selon l'opération :** DGI, banque, autorités compétentes en matière de paiements/espèces.

Questions :
- Existe-t-il des plafonds légaux/réglementaires applicables aux paiements en espèces, dépôts ou retraits pour une officine ?
- Les seuils diffèrent-ils selon personne physique/morale, nature de l'opération, montant cumulé, période ou provenance des fonds ?
- Quelles obligations de justificatifs, déclaration ou vigilance s'appliquent ?
- Quelles règles sont légales et lesquelles relèvent uniquement de la politique bancaire ?
- Si aucune limite spécifique n'existe, l'autorité peut-elle confirmer le périmètre de sa réponse et les textes examinés ?

**Pièces :** scénarios d'opérations, banque(s), statut juridique de l'officine, textes applicables.  
**Livrable :** réponse écrite sourcée ou constat explicite de non-compétence ; ne jamais inventer un plafond ni coder une limite non sourcée.

### VEF-10 — Écarts de caisse et droit du travail
**Pistes :** ministère des Affaires sociales/Inspection du travail, juriste en droit du travail, expert-comptable.

Questions :
- Quelles obligations en cas d'écart de caisse positif/négatif ?
- Quelles étapes contradictoires, délais, preuves, signatures et possibilités d'observations du salarié ?
- Une retenue sur salaire ou imputation automatique est-elle permise ? Dans quelles conditions et limites ?
- Qui peut constater, valider, contester ou clôturer l'incident ?
- Quelle durée de conservation des pièces et quelle protection des données du salarié ?

**Pièces :** procédure caisse, convention collective applicable, contrat de travail type expurgé, rapports d'écart et journaux.  
**Livrable :** procédure conforme et distinction entre constat comptable, responsabilité disciplinaire et retenue financière.

### VEF-11 — Obligations bancaires et justificatifs
**Pistes :** banque teneur de compte, expert-comptable/OECT ; DGI selon le traitement fiscal.

Questions :
- Quels justificatifs sont exigés pour dépôts, virements, retraits, commissions et autres frais ?
- Quelle valeur donner à une opération enregistrée « déclarée » dans PHARM'OS tant qu'elle n'est pas rapprochée d'un relevé ?
- Quels champs d'un relevé bancaire peuvent être importés et quelles règles de preuve/intégrité s'appliquent ?
- Quelle procédure pour doublons, lignes manquantes, date de valeur, opérations rejetées et rapprochements manuels ?
- Un relevé importé ou un rapprochement interne peut-il être considéré comme pièce comptable originale ou seulement comme aide au contrôle ?

**Pièces :** conventions bancaires, relevés, justificatifs, écrans d'import et rapprochement, états « déclaré/confirmé ».  
**Livrable :** liste des justificatifs, statut probatoire de chaque objet, règles d'import et de rapprochement.

### VEF-12 — Journée comptable interne, clôture et conservation financière
**Pistes :** expert-comptable/OECT ; DGI pour règles fiscales ; INPDP pour conservation et sécurité des données personnelles.

Questions :
- Une journée comptable interne choisie par l'ADMIN, non nécessairement égale au jour civil, est-elle admissible ? Sous quelles limites ?
- Comment séparer journée de caisse, journée opérationnelle et période comptable réglementaire ?
- Quelles règles s'appliquent aux opérations après minuit, aux fuseaux horaires et aux pharmacies en On-Prem ?
- Quelle durée et quelles garanties d'intégrité/traçabilité pour les dates comptables, clôtures et corrections ?
- Comment protéger les historiques et rendre les corrections auditables sans effacer les événements initiaux ?

**Pièces :** spécification temporelle, journaux immuables, stratégie sauvegarde, accès, export et suppression.  
**Livrable :** avis distinct sur calendrier interne, obligations comptables et conservation des données.

### VEF-13 — Avances, crédit et réservations avec avance
**Pistes :** expert-comptable/OECT, DGI, juriste ; INPDP pour les données/justificatifs conservés.

Questions :
- Quel traitement comptable et fiscal pour une avance reçue avant délivrance/remise du produit ?
- Quels documents remettre au client et quelles mentions distinguer entre acompte, avance, arrhes, dépôt ou crédit ?
- Quel traitement du solde restant dû et à quel événement reconnaître la vente/le chiffre d'affaires ?
- Quel sort de l'avance en cas d'annulation, de non-retrait, de rupture de stock ou de remboursement ?
- Quelles règles de TVA et de facturation selon la nature du produit et la date d'exigibilité ?
- Comment corriger une opération clôturée sans suppression de l'écriture d'origine ?
- Quelles durées de conservation et quelles preuves du consentement/engagement client ?

**Pièces :** parcours réservation, reçus, facture/ticket, avoir, remboursement, échéancier et journal de correction.  
**Livrable :** note par scénario, traitement comptable/fiscal, documents client et écritures correctives.

## 3. Registre de suivi à renseigner à réception

| VEF | Responsable de saisine (à désigner) | Destinataire confirmé | Date envoi | Preuve réception | Réponse signée / référence | Portée couverte | Réserves | Statut |
|---|---|---|---|---|---|---|---|---|
| VEF-01 | PO à désigner | À confirmer | — | — | — | — | — | NON OBTENUE |
| VEF-02 | PO à désigner | À confirmer | — | — | — | — | — | NON OBTENUE |
| VEF-03 | PO à désigner | INPDP / acquéreur à confirmer | — | — | — | — | — | NON OBTENUE |
| VEF-04 | PO à désigner | À confirmer | — | — | — | — | — | NON OBTENUE |
| VEF-05 | PO à désigner | Banque / juriste à confirmer | — | — | — | — | — | NON OBTENUE |
| VEF-06 | PO à désigner | Acquéreur à confirmer | — | — | — | — | — | NON OBTENUE |
| VEF-07 | PO à désigner | Expert-comptable à confirmer | — | — | — | — | — | NON OBTENUE |
| VEF-08 | PO à désigner | Autorité professionnelle / juriste à confirmer | — | — | — | — | — | NON OBTENUE |
| VEF-09 | PO à désigner | Autorité compétente à identifier | — | — | — | — | — | NON OBTENUE |
| VEF-10 | PO à désigner | Affaires sociales / Inspection du travail à confirmer | — | — | — | — | — | NON OBTENUE |
| VEF-11 | PO à désigner | Banque / expert-comptable à confirmer | — | — | — | — | — | NON OBTENUE |
| VEF-12 | PO à désigner | Expert-comptable / DGI / INPDP à confirmer | — | — | — | — | — | NON OBTENUE |
| VEF-13 | PO à désigner | Expert-comptable / DGI / juriste à confirmer | — | — | — | — | — | NON OBTENUE |

## 4. Critère de clôture et contrôles qualité

Une VEF ne peut être marquée « OBTENUE » que si :
- la pièce est reçue et archivée dans sa version originale ;
- l'émetteur, sa compétence, la date, la signature et l'intégrité sont vérifiés ;
- la réponse traite les scénarios exacts du dossier ;
- les textes cités sont identifiés, dans leur version et période d'application ;
- les réserves et sujets hors périmètre sont explicitement recensés ;
- un contrôle de cohérence est effectué avec les autres VEF et points R associés ;
- le PO valide explicitement le changement de statut, sans que cela soit confondu avec un GO technique.

**Aucune transmission externe, commande d'avis, dépense ou prise de contact n'est autorisée par le présent document.** Les destinataires, responsables, budget et ordre de saisine restent à arbitrer par le PO.

## 5. État au 30/11/2026

- Dossiers de questions préparés : 13/13.
- Validations externes obtenues : 0/13.
- Envois effectués : 0.
- Responsables de saisine désignés : 0.
- Points R fermés : 0.
- GO réglementaire/comptable/fiscal/technique : aucun.
