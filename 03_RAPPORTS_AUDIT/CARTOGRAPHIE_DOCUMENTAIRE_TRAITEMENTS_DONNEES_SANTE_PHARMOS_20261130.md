# Cartographie documentaire des traitements de données personnelles et de santé PHARM’OS

**Date du contrôle :** 30/11/2026  
**Dépôt :** `ichrakbannour/pharmos-lab`  
**Branche :** `audit/remediation-documentaire-20261130`  
**Sources fonctionnelles principales :** dossier de conception consolidé v1.2.1 (source retrouvée dans la bibliothèque de travail), EXT03 — Ordonnances et prescripteurs (copie de consultation du dépôt), EXT04 — CNAM/conventions/assurances (copie de consultation du dépôt), addenda INPDP du 30/11/2026.  
**Nature :** cartographie documentaire de spécifications ; ne décrit pas l'état d'une application déployée et ne constitue ni audit de code, ni audit d'infrastructure, ni avis juridique, ni validation de conformité.

## 1. Objet et méthode

Cette cartographie identifie les catégories de données personnelles et de santé que la conception PHARM’OS prévoit de traiter, les finalités fonctionnelles, les modules concernés, les destinataires envisagés, les protections décrites et les lacunes de preuve relatives à la localisation, aux durées, aux accès distants et aux transferts.

Règle de lecture :
- **Documenté dans la conception** : le champ, le flux ou le contrôle apparaît dans un document fonctionnel.
- **Arbitré PO** : le périmètre est confirmé par une décision PO connue.
- **Proposé / à valider** : la conception d'extension décrit une solution, mais elle ne doit pas être assimilée à une règle active.
- **Non documenté** : aucune preuve de configuration réelle, de déploiement ou d'exécution n'a été fournie.

La conception v1.2.1 est explicitement soumise à validation humaine et non validée dans son ensemble. EXT03 demeure une proposition technique, avec quelques décisions ponctuelles arbitrées. EXT04 demeure une proposition dont le périmètre a été réduit par l'Option B. Aucun schéma de base, endpoint, code, paramétrage ou environnement n'a été inspecté dans ce contrôle.

## 2. Vue synthétique des catégories de données

| Catégorie | Données décrites | Modules / sources | Sensibilité documentaire | État du périmètre |
|---|---|---|---|---|
| Identité client | Nom, prénom, téléphone, code client, coordonnées | M07 Clients ; `customers` | Personnelle, commerciale | Source unique client décrite |
| Profil patient | Date/année de naissance, sexe facultatif, identifiant assuré chiffré facultatif, organisme facultatif, observations de dispensation chiffrées | M07 ; `patient_profiles` (EXT03) | Données de santé / identification renforcée | Proposition EXT03 |
| Ordonnances | Numéro interne/externe, date, type, statut, patient, prescripteur, renouvellements | M17 ; `prescriptions` | Données de santé | Proposition EXT03 |
| Lignes prescrites | Produit/DCI/libellé, dosage, forme, quantités, posologie facultative, durée, substitution, statut | M17 ; `prescription_lines` | Données de santé | Proposition EXT03 ; D38 posologie facultative |
| Délivrances | Produit délivré, lot, quantités, montant, dispensateur, pharmacien validateur, date | M17/M02/M05/M09 ; `prescription_dispensations` | Données de santé + données transactionnelles | Proposition EXT03 ; exigences réglementaires à valider |
| Documents attachés | Scan recto/verso, ordonnance, accord prescripteur, empreinte SHA-256, taille, type, date de conservation | M17 ; `prescription_documents` | Données de santé et pièces justificatives | Proposition EXT03 ; stockage R2 mentionné, localisation non établie |
| Prescripteurs | Identité, identifiant professionnel, spécialité, téléphone, e-mail, cabinet, adresse, ville, historique | M17 ; `prescribers` et historiques | Données personnelles professionnelles | Proposition EXT03 |
| Couvertures / assurances | Organisme, numéro d'affiliation chiffré et HMAC, qualité assuré/ayant droit, justificatifs, autorisations, périodes de validité | M18 ; `patient_coverages`, EXT04 | Données personnelles et potentiellement données de santé | Modèle Option B ; conventions privées selon périmètre, aucune convention active par défaut |
| Créances et justificatifs payeurs | Références de vente/ordonnance, pièces, montants, rejets, bordereaux et règlements | M08/M18 ; `claims`, `claim_documents` | Données financières liées à un patient | Le tiers payant CNAM/mutuelles est exclu de la V1 |
| Services officinaux | Type d'opération, nom du client, date | M04/M07 selon conception ; `service_acts` | Peut révéler une donnée de santé selon le service | D78 arbitrée ; classification sensible recommandée dans la conception |
| Statistiques prescriptions | Date, prescripteur résolu, spécialité, produits/DCI, quantités, montants, type de dispensation, pseudonyme patient HMAC pour compter les patients distincts | M12/M17 ; `rx_facts`, `rx_metrics_monthly` | Données analytiques pseudonymisées ; pas nécessairement anonymes | Proposition EXT03 ; agrégation et seuils encore à valider |
| Journaux d'accès sensibles | Employé, utilisateur, appareil, ressource consultée, action, motif, nombre d'enregistrements, horodatage, IP, chaîne d'intégrité | M00/M17 ; `sensitive_access_log` | Données personnelles de traçabilité, peuvent révéler l'activité de santé | Proposition EXT03 ; D36 arbitrage de principe |
| Exports nominatifs | Rapport, filtres, niveau de données, motif, demandeur, approbateur, fichier, filigrane, expiration, téléchargements | M12/M17 ; `export_requests` | Données personnelles / santé selon contenu | Workflow proposé, à confirmer dans matrice PO et droits effectifs |
| RH collaborateurs | Données personnelles, évaluation, paie importée, données médicales RH selon EXT02 | M15 / EXT02 | Données personnelles sensibles RH, à séparer des patients | Périmètre distinct, pas traité en détail dans ce lot |

## 3. Cartographie fonctionnelle et des finalités

### 3.1 Clients et patients — M07

- `customers` constitue la source unique de l'identité client.
- `patient_profiles` est décrit comme une facette 1–1 cloisonnée, séparée des données commerciales et financières.
- La fiche patient peut être associée à des ordonnances et à des délivrances.
- L'accès nominatif doit être restreint et journalisé.
- La possibilité de traiter une ordonnance sans patient identifié dépend d'un profil de conformité et de règles qui ne sont pas globalement arbitrées.

**Point de contrôle :** la séparation logique prévue dans le modèle ne démontre ni séparation effective des tables/colonnes, ni chiffrement effectif, ni application des permissions.

### 3.2 Ordonnances et dispensation — M17, M02, M05, M09

Finalités décrites :
- enregistrer la prescription et son prescripteur ;
- suivre les quantités prescrites, délivrées et restant à délivrer ;
- tracer les délivrances partielles, reliquats, renouvellements et substitutions ;
- relier la délivrance à la vente, aux lignes de vente et aux lots ;
- conserver des pièces attachées lorsque le profil réglementaire l'exige ou le permet ;
- alimenter les rapports de prescription.

Données sensibles explicitement envisagées : identité patient, date de naissance ou année, identifiant assuré, observations de dispensation, produits, dosage, forme, posologie facultative, durée, historique de délivrance, documents scannés.

**Limites :** la conception mentionne des profils de conformité multi-pays, mais les règles tunisiennes effectives (identification, contenu ordonnance, conservation, scan, réglementés) restent soumises aux validations R et aux arbitrages D correspondants. La présence d'un champ ou d'une table ne signifie pas que le champ est effectivement collecté.

### 3.3 Prescripteurs — M17

Le répertoire contient des données d'identification et de contact professionnelles, spécialités, historique et rapprochement de doublons. Les rapports peuvent présenter des statistiques par prescripteur et spécialité.

La conception prévoit des instantanés du nom et de la spécialité au moment de l'ordonnance, afin de préserver l'historique. Elle prévoit également une pseudonymisation des prescripteurs dans certains flux IA.

**Point de contrôle :** les statistiques nominatives de prescripteurs ne sont pas des données anonymes ; leur accès et leur export doivent rester distincts des rapports agrégés.

### 3.4 Couvertures, assurances et organismes — M18

Le modèle EXT04 prévoit des affiliations, ayants droit, justificatifs, numéros d'affiliation chiffrés/HMAC, autorisations de prise en charge et pièces justificatives.

**Décision PO applicable :** Option B. En V1, le modèle fonctionnel est limité au remboursement par l'assuré et aux conventions privées ; aucune convention n'est active par défaut ; le tiers payant CNAM/mutuelles est hors V1. Toute activation CNAM future requiert vérification officielle/conventionnelle et décision PO distincte.

Les passages historiques d'EXT04 décrivant un workflow complet de tiers payant, des exports d'organismes ou des suspensions CNAM doivent donc être lus comme modèle documentaire et historique, non comme autorisation de mise en service.

**Réserve :** même le remboursement par l'assuré et une convention privée peuvent entraîner la remise de justificatifs contenant des données personnelles ou de santé. Les pièces réellement remises, destinataires et fondements doivent être cartographiés séparément. Option B ne vaut pas autorisation générale de communication.

### 3.5 Statistiques, métriques et IA — M12/M13

La conception prévoit :
- une couche analytique séparée des tables nominatives ;
- des faits de dispensation comportant un identifiant patient pseudonymisé HMAC pour le décompte de patients distincts ;
- des agrégats mensuels par prescripteur, spécialité, produit/DCI et combinaisons ;
- des seuils de petits effectifs et des contrôles anti-croisement proposés ;
- un assistant IA qui reçoit des agrégats et des champs sur liste blanche, sans donnée nominative de patient ni données de santé individuelles vers un LLM externe.

**Point de vigilance :** HMAC et pseudonymisation ne signifient pas anonymisation. Un agrégat peut rester ré-identifiant si les groupes sont petits, les dimensions croisées ou les sorties répétées. Le seuil et les mécanismes anti-croisement restent à valider ; aucune transmission réelle à un LLM n'a été vérifiée.

## 4. Destinataires et accès envisagés

| Destinataire / rôle | Données envisagées | Garde-fou documentaire | État de preuve |
|---|---|---|---|
| Personnel officinal autorisé | Identité client/patient, ordonnance, délivrance selon contexte et droits | Permissions, contexte de vente, journal d'accès sensible | Conception seulement ; matrice effective non vérifiée |
| Pharmacien / titulaire | Validation des actes sensibles, accès et exports patients nominatifs | Contrôle distinct du demandeur, validation, journal | Conception ; décisions et permissions précises à confronter à la matrice PO |
| Prescripteur | Aucune transmission externe systématique définie dans le périmètre actuel | Accord prescripteur éventuellement référencé dans la pièce | Flux réel non documenté |
| Patient / assuré | Ses justificatifs, factures et documents requis pour remboursement | Information et procédure applicables à déterminer | Pas de preuve de documents effectivement remis |
| Organisme privé conventionné | Pièces strictement exigées par la convention, si convention privée autorisée | Minimisation et traçabilité prévues dans EXT04 | Convention et base juridique propres à chaque flux à établir |
| CNAM / mutuelle | Modèle EXT04 prévoit des transmissions et créances | Option B exclut le tiers payant CNAM/mutuelles de V1 | Aucun flux V1 autorisé |
| Expert-comptable | Exports financiers et comptables ; données patients non nécessaires en principe | Exports de finance séparés | Contenu réel des exports non vérifié |
| APEX / Super Admin | Gouvernance et accès de plateforme ; pas de lecture métier sans ouverture temporaire par l'officine selon conception | Isolation par pharmacie, ouverture temporaire tracée | Principe de conception ; implémentation non vérifiée |
| Fournisseur IA externe | Agrégats / champs sur liste blanche uniquement selon conception | Exclusion des données individuelles de santé et de paie | Connecteur, pays, fournisseur et journaux réels non vérifiés |
| Hébergeur / sauvegarde / support | Accès technique potentiel aux données ou métadonnées selon l'architecture réelle | Accès limité, contrat, agrément, localisation et journalisation à établir | Aucun fournisseur, contrat ou accès réel documenté |

## 5. Emplacements, stockage et flux : état de preuve

| Élément | Ce que prévoit la conception | Ce qui est établi | Lacune à lever |
|---|---|---|---|
| Base métier de chaque pharmacie | Base physiquement distincte par pharmacie (D3) | Décision PO D3 confirmée ; conception l'intègre | Moteur de base non tranché ; aucune vérification d'infrastructure |
| Mode SaaS | Base d'instance + base distincte par pharmacie, stockage objet et services distants | Architecture cible conceptuelle uniquement | Région/pays du fournisseur, localisation des bases, stockage objet et journaux inconnus |
| Mode On-Prem | Base locale distincte par pharmacie ; données de santé sur le matériel de l'officine selon conception | Principe cible documentaire | Réalité du matériel, sauvegardes externes, accès support et sous-traitants inconnus |
| Scans d'ordonnances | `prescription_documents.fichier_key` mentionne R2, fichier chiffré | Référence de conception uniquement | R2 est un nom de technologie/service, pas une preuve de localisation tunisienne ; région, réplication, journaux et clés inconnus |
| Sauvegardes / restauration | Service Backup ; sauvegarde de chaque base avant migration ; restauration croisée entre modes dans la cible | Exigences de conception | Pays, copies, chiffrement, rétention, accès opérateurs et tests réels non vérifiés |
| Journaux d'accès et d'audit | Journal sensible séparé, immuable et chaîné ; journaux plateforme | Schéma et exigences proposés | Base, réplication, exports, SIEM, durée et accès distants inconnus |
| Exports / téléchargements | Fichiers filigranés, liens temporaires, expiration 24 h proposée | Workflow décrit dans EXT03 | Emplacement du fichier temporaire, CDN, cache, sauvegarde et purge inconnus |
| OCR / IA | OCR APEX optionnel ; LLM externe optionnel, liste blanche/agrégats | Principes de conception | Fournisseur, région, rétention, sous-traitants, logs et trafic réels inconnus |
| Support / administration | Accès temporaire à ouvrir par l'officine selon le principe de conception | Principe de séparation indiqué | Pays d'accès, privilèges, durée, approbation, enregistrement de session et sous-traitants inconnus |
| Télémétrie / analytics tiers | Non établie de façon exhaustive | Aucun inventaire réel | Aucun SDK, outil, endpoint ou transfert externe vérifié |

**Conclusion stockage :** aucune localisation réelle de donnée PHARM’OS ne peut être affirmée à partir de ces spécifications. La mention « R2 » ne permet pas de présumer une région, un pays ou un agrément. La séparation physique des bases par pharmacie (D3) ne résout pas la question de l'hébergement légal des données de santé.

## 6. Conservation et effacement

EXT03 prévoit une table `retention_policies` avec des catégories :
- ordonnances ;
- scans ;
- ordonnances réglementées ;
- patients inactifs ;
- journaux d'accès ;
- exports.

Les actions à échéance envisagées sont archivage, anonymisation ou purge. Toutefois, les durées sont explicitement « à valider ». Le profil de conformité tunisien ne fournit pas, dans les documents examinés, des durées légales validées par catégorie.

La décision INPDP n°4/2018, article 10 (texte arabe, pages imprimées 52–60 du recueil), prévoit une durée raisonnable définie par le responsable selon la nature et la finalité du traitement, l'information des personnes et la notification à l'INPDP ; le responsable peut demander l'approbation de cette durée dans le dossier d'autorisation. Le traitement ne doit pas excéder la durée nécessaire, sous réserve des exceptions prévues par le texte. La formulation de durée maximale fixée par domaine apparaît dans le projet de loi reproduit séparément dans le recueil et ne doit pas être attribuée à l'article 10 de la décision. Les durées propres aux obligations pharmaceutiques et les éventuelles décisions complémentaires restent à établir.

Aucune durée ne doit donc être inventée, activée ou présentée comme une règle tunisienne confirmée. Il faut distinguer :
1. durée légale de conservation de la pièce pharmaceutique ;
2. durée du dossier patient ;
3. durée du document numérisé ;
4. durée des journaux de sécurité et d'accès ;
5. durée des sauvegardes et archives ;
6. gel légal / contentieux ;
7. délai de conservation des exports et liens temporaires.

## 7. Contradictions, risques et points à instruire

| ID | Constat documentaire | Risque / conséquence | Action requise |
|---|---|---|---|
| MAP-01 | EXT03 prévoit `fichier_key (R2)` pour les scans ; décision INPDP n°4/2018 reproduite interdit l'hébergement de données de santé hors Tunisie | Risque d'incompatibilité si stockage ou réplication hors territoire ; localisation inconnue | Identifier région primaire, réplications, sauvegardes, cache, opérateurs et pays d'accès ; ne pas présumer R2 conforme |
| MAP-02 | Architecture SaaS prévoit stockage objet, sauvegarde centrale et services distants sans région précisée | Localisation des données et sous-traitants inconnue | Exiger architecture de localisation complète par type de donnée et par copie |
| MAP-03 | D3 impose une base physique distincte par pharmacie | Isolation inter-pharmacies nécessaire mais ne répond pas à l'agrément hébergeur ni à l'accès transfrontalier | Conserver D3 ; compléter par preuve d'hébergement et de contrôle d'accès |
| MAP-04 | HMAC patient et pseudonymisation décrits dans les faits analytiques | Pseudonymisation non équivalente à anonymisation | Documenter clés, séparation, accès, ré-identification, petits effectifs et croisements |
| MAP-05 | Exports patients nominaux prévus avec approbation, filigrane et expiration | Copies exportées, téléchargées, mises en cache ou conservées par destinataires | Décrire stockage temporaire, expiration, révocation, téléchargement, destinataire et suppression |
| MAP-06 | EXT04 prévoit des données patient et justificatifs destinés aux organismes | Option B exclut CNAM/mutuelles V1 ; conventions privées restent soumises à fondement et minimisation | Cartographier chaque convention privée et pièce remise ; aucun flux CNAM/mutuelle à activer |
| MAP-07 | Durées `retention_policies` explicitement à valider | Risque de conservation excessive ou suppression prématurée | Obtenir les durées INPDP et textes pharmaceutiques applicables par catégorie |
| MAP-08 | Accès support et sous-traitants non cartographiés | Accès depuis l'étranger pouvant soulever un transfert ; privilèges techniques non établis | Cartographier pays, identité, rôle, durée, motif, approbation et journaux ; demander position INPDP sur accès distants officinaux |
| MAP-09 | Services et statistiques peuvent révéler une donnée de santé indirecte | Classification ou réutilisation commerciale inadaptée | Appliquer une classification sensible par contenu, minimiser, limiter accès et réutilisations |
| MAP-10 | La conception et les extensions sont des spécifications, non une preuve d'implémentation | Fausse assurance de conformité si le document est lu comme description du système réel | Maintenir l'étiquette « conception / non vérifié techniquement » dans tout document ultérieur |

## 8. Dossier de preuve à obtenir avant toute conclusion sur SaaS / On-Prem

### 8.1 Dossier hébergeur et sous-traitants
- identité juridique de chaque hébergeur, opérateur, prestataire de sauvegarde, stockage objet, support, supervision, OCR et IA ;
- preuve d'agrément/qualification applicable aux données de santé tunisiennes ;
- référentiel d'hébergement et décision conjointe INPDP/ANSI/Instance nationale d'évaluation et d'accréditation en santé, si adoptée ;
- contrat d'hébergement et éventuelle approbation INPDP ;
- liste complète des sous-traitants et sous-traitants ultérieurs, pays, accès et fonctions.

### 8.2 Dossier de localisation
Pour chaque catégorie (base, documents, sauvegardes, réplica, logs, exports, cache, télémétrie) :
- pays et région primaire ;
- pays et région de réplication ;
- lieux de sauvegarde et reprise après sinistre ;
- lieux de traitement et support ;
- flux entrants/sortants et accès à distance ;
- clés de chiffrement, détenteurs et pays d'administration.

### 8.3 Dossier de gouvernance des traitements
- responsable de traitement par pharmacie et rôles des sous-traitants ;
- finalité et base légale de chaque traitement ;
- catégories de personnes et données ;
- destinataires et communications ;
- information patient et droits ;
- durées de conservation approuvées ;
- autorisations / déclarations INPDP et preuve de dépôt/décision ;
- règles de pseudonymisation/anonymisation et contrôle de ré-identification.

## 9. Questions de validation externe ciblées

À adresser à l'INPDP et, selon les questions, au CNOPT, à un conseil compétent et aux prestataires concernés. **Dossier de questions uniquement : aucune saisine envoyée.**

1. Pour une pharmacie, la décision n°4/2018 s'applique-t-elle aux traitements de gestion officinale décrits dans la fiche professionnelle attribuée à l'INPDP et dans les modules M07/M17 ?
2. Quel est le référentiel d'hébergement actuellement applicable et quelle autorité délivre l'agrément ?
3. La qualification conjointe INPDP/ANSI/Instance d'évaluation et d'accréditation en santé citée dans le guide 2021 a-t-elle fait l'objet d'une décision publiée ?
4. Le contrat d'hébergement doit-il être approuvé pour chaque pharmacie ou selon un régime de traitement/hébergeur ?
5. L'accès distant depuis l'étranger à une base située en Tunisie est-il considéré comme transfert pour la gestion officinale, indépendamment de la recherche scientifique ?
6. Quelles durées maximales par domaine sont fixées pour ordonnances, délivrances, scans, dossiers patients, pièces d'assurance et journaux d'accès ?
7. Quelles formalités distinctes s'appliquent au traitement de données de santé, à la communication à des organismes privés, au transfert international et à l'hébergement local ?
8. Quelles exigences de minimisation, pseudonymisation ou anonymisation s'appliquent aux statistiques de prescriptions et à l'usage de l'IA ?

## 10. Actions documentaires et statut

| Réf. | Action | Priorité | État |
|---|---|---|---|
| MAP-A01 | Ajouter au registre de preuve la localisation de chaque stockage et copie, avec pièces fournisseur | P0 avant conclusion SaaS | À obtenir |
| MAP-A02 | Obtenir référentiel INPDP, décision conjointe et liste/registre d'hébergeurs agréés | P0 | Non obtenu |
| MAP-A03 | Vérifier le traitement des accès support transfrontaliers en pharmacie | P0 | Position écrite requise |
| MAP-A04 | Cartographier les destinataires et pièces effectivement remises pour les conventions privées | P1 | À faire |
| MAP-A05 | Obtenir les durées officielles de conservation par domaine | P0 | Non obtenu |
| MAP-A06 | Vérifier le workflow de purge/archivage des exports et sauvegardes | P1 | Non vérifié techniquement |
| MAP-A07 | Distinguer pseudonymisation, anonymisation et agrégation dans les rapports/IA | P1 | Spécification à compléter |
| MAP-A08 | Établir le registre des sous-traitants et sous-traitants ultérieurs | P0 | Non documenté |
| MAP-A09 | Confronter les champs de M07/M17/M18 à la fiche INPDP attribuée aux pharmaciens et confirmer son statut | P1 | Rapprochement documentaire initial |
| MAP-A10 | Mettre à jour la matrice de traitements après réception des preuves et arbitrage PO | P1 | Non commencé |

## 11. Garde-fous et limites

- La cartographie porte sur la **conception documentaire**, non sur des données réellement collectées ou stockées par un système en service.
- Aucun audit de code, schéma exécuté, infrastructure, configuration, fournisseur, région cloud, sauvegarde, journal ou accès support n'a été réalisé.
- Aucune conclusion de conformité ou non-conformité PHARM’OS n'est formulée.
- Aucun hébergeur, sous-traitant, pays, transfert ou contrat n'est déclaré autorisé.
- Aucun flux CNAM/mutuelle n'est activé ; Option B reste inchangée.
- Aucun statut D1–D86, R1–R55, VEF, ARB ou A-PRO n'est modifié.
- Aucun choix d'architecture SaaS/On-Prem, moteur, stockage ou fournisseur n'est arrêté.
- Aucun contact, courrier, formulaire, demande d'autorisation ou dépense externe n'a été engagé.
- Aucun code, test, build, prototype, migration, déploiement, service ou environnement DEMO n'a été touché.

**Conclusion :** la conception PHARM’OS identifie déjà plusieurs catégories de données sensibles et propose des garde-fous significatifs (cloisonnement patient, chiffrement, journaux d'accès, exports contrôlés, agrégats IA). Mais les éléments déterminants pour une conclusion réglementaire et opérationnelle — localisation des bases et fichiers, agréments, contrats, sous-traitants, accès distants, durées et autorisations — ne sont pas prouvés. Le point de vigilance prioritaire est le stockage des scans d'ordonnances et des sauvegardes dans le modèle SaaS, car le simple libellé R2 ne fournit aucune preuve de localisation tunisienne ni d'agrément.

## 12. Complément décisif — lecture directe de la décision INPDP n°4/2018 (30/11/2026)

La relecture du texte arabe de la décision n°4/2018 dans le recueil institutionnel corrige et précise la cartographie précédente. La décision commence page imprimée 52 et se termine page 60. Son article 2 vise explicitement les pharmaciens et les pharmacies parmi les acteurs traitant des données de santé. Le régime général de la décision s'applique donc au périmètre officinal ; seules les dispositions des articles 28–32 sont spécifiquement consacrées à la recherche en santé.

### 12.1 Exigences directement pertinentes pour PHARM’OS

| Article | Exigence de la décision n°4/2018 | Incidence documentaire PHARM’OS |
|---|---|---|
| 2 et 6 | Champ incluant pharmaciens et pharmacies ; finalités incluant vente de médicaments, services de santé et couverture santé/sociale | M07/M17 et traitements officinaux explicitement concernés ; chaque finalité doit être identifiée |
| 7 | Transparence, licéité, finalités déterminées, proportionnalité, exactitude, sécurité dès la conception, respect des droits, étude d'impact et capacité à démontrer les mesures | Les contrôles EXT03 (cloisonnement, journalisation, chiffrement, minimisation) sont des propositions à vérifier, pas des preuves d'exécution |
| 8 | Autorisation préalable INPDP pour tout traitement de données personnelles de santé | Formalité à vérifier pour chaque responsable/traitement ; aucun dossier PHARM’OS ou pharmacie n'a été retrouvé |
| 10 | Durée raisonnable fixée par le responsable selon nature/finalité, information des personnes et notification à l'INPDP ; approbation possible dans le dossier d'autorisation | Les durées EXT03 « à valider » ne sont pas encore renseignées ; ne pas inventer de durée légale |
| 13 | Sécurité, sauvegardes sécurisées, traçabilité et contrôle des accès et modifications | Les sauvegardes, journaux et mesures d'accès sont des exigences de conception, aucun système n'a été audité |
| 14 | Audit de sécurité informatique et rapport à joindre à la demande ; cahier des charges de protection fixé par décision conjointe INPDP/ANSI/Instance nationale d'accréditation en santé | Le cahier des charges conjoint et les preuves d'audit applicables restent à obtenir ; aucun audit technique effectué |
| 15 | Désignation d'un chargé de protection des données, information INPDP et publication ; registre, demandes d'accès, programme et rapport annuel | Le rôle organisationnel n'est pas attribué dans les spécifications consultées ; désignation et application à chaque pharmacie/éditeur à confirmer |
| 16 | Hébergement de données de santé uniquement en Tunisie ; hébergeur qualifié et agréé par décision conjointe ; consentement ; contrat approuvé par INPDP ; accès restreint ; usage limité à l'hébergement ; restitution sans copie en fin d'activité ; médecin inscrit à l'Ordre responsable de confidentialité et des accès | Point bloquant documentaire pour SaaS : localisation R2, bases, sauvegardes, réplications, accès support, agrément, contrat approuvé et rôle du médecin hébergeur non établis |
| 17–20 | Communication à un tiers soumise en principe au consentement traçable, sous exceptions/autorisation ; finalité limitée, garanties, information, opposition et retrait | Les flux de pièces de remboursement et conventions privées doivent être cartographiés ; Option B n'autorise aucun flux CNAM/mutuelle |
| 21 | Transfert à l'étranger : consentement + autorisation préalable INPDP ; destination sur la liste des pays adéquats et nécessité du transfert | Aucun transfert ou accès distant hors Tunisie ne doit être présumé autorisé |
| 23–27 | Information sur responsable, finalités/base, durée, destinataires, droits et technologies ; consentement éclairé ; droits d'accès, mise à jour, effacement, opposition et portabilité | Information patient et parcours de droits doivent être vérifiés dans la conception et, ultérieurement, dans le produit |

### 12.2 Distinction juridique importante sur la conservation

La formulation « durée maximale fixée par l'INPDP pour chaque domaine » provient du projet de loi organique reproduit dans une autre partie du recueil (à partir de la page imprimée 109), et non de l'article 10 de la décision n°4/2018. La règle de la décision n°4 est celle décrite dans le tableau ci-dessus. La distinction est explicitée pour éviter qu'un projet de loi soit utilisé comme droit positif.

### 12.3 Portée des accès distants

La décision définit la communication comme la possibilité donnée à un tiers d'accéder aux données ou de les stocker, et le transfert comme une communication de données hors Tunisie. Un accès distant depuis l'étranger soulève donc directement une question de communication/transfert au regard de la décision. Le guide de recherche santé explicite en outre l'accès distant comme transfert dans son contexte. La qualification d'un accès support ou sous-traitant étranger en gestion officinale doit être confirmée auprès de l'INPDP ; aucun accès distant de ce type n'est réputé autorisé.

### 12.4 Source et réserve

Source : recueil institutionnel INPDP, décision n°4/2018, texte arabe, pages imprimées 52–60 (en particulier 52–58). https://www.inpdp.tn/Receuil_INPDP.pdf

Le texte arabe est présent dans le recueil institutionnel. L'original signé autonome, une éventuelle publication JORT autonome, le cahier des charges conjoint prévu à l'article 14 et les décisions d'agrément des hébergeurs restent à obtenir. Aucune conclusion de conformité PHARM’OS n'est formulée.


## 13. Renvoi à la matrice article par article — 30/11/2026

La correspondance des exigences identifiées de la décision n°4/2018 avec les spécifications PHARM’OS est détaillée dans [la cartographie de conformité documentaire article par article](CARTOGRAPHIE_CONFORMITE_DOCUMENTAIRE_DECISION_INPDP_N4_2018_PHARMOS_20261130.md). Les articles 1, 3–5, 9, 11–12, 22 et 25–27 restent à extraire et contrôler séparément ; aucune exhaustivité article 1–35 n'est revendiquée à ce stade. Cette matrice distingue intentions de conception, pièces absentes et points à confirmer par l'INPDP. Elle ne constitue pas un audit technique ou une validation de conformité.
