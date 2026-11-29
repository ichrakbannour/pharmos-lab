# Addendum de réconciliation — PT-16, PO-01 et HAR-36

**Date :** 30/11/2026  
**Périmètre :** réexamen des références signalées comme non définies dans le contrôle d'intégrité du 29/11/2026, à partir du dépôt GitHub et de l'archive source complète PHARM'OS.  
**Nature :** contrôle documentaire uniquement ; aucune décision du PO, aucun statut de registre, aucun prototype et aucune autorisation technique ne sont modifiés.

## 1. Résultat exécutif

Le constat du contrôle du 29/11/2026 doit être précisé : les trois identifiants ne sont pas de même nature et ne sont pas dépourvus de définition.

| Référence | Définition retrouvée | État correct |
|---|---|---|
| **PT-16** | Plan directeur v1.3.2 §8.4 et registre d'actions v1.3.2 : complément de prototype facultatif sur la concurrence de plusieurs postes vendant le dernier lot FEFO | Défini ; facultatif ; acceptation PO A-PRO-17 ouverte ; aucun test exécuté |
| **PO-01** | L3 §PO-01, C1 §5 et C7 v1 : liste exacte des décisions réservées au PO ; proposition avec cases vides | Défini comme question de gouvernance ; décision non prise ; reste ouvert |
| **HAR-36** | Enregistrement DSP-15 du 10/11/2026 §2.5 et §3, corroboré par le registre v1.2.13 §3.5 | Défini comme reliquat de conception ; ouvert ; aucun arbitrage PO requis a priori |

Le total historique R1–R55 n'est pas modifié : PT-16, PO-01 et HAR-36 restent des références distinctes des 55 points R et ne doivent pas être ajoutés artificiellement à leur décompte.

## 2. Provenance de l'archive

Archive relue : `PHARMOS_SOURCE_EXPORT_20261127(1).zip`, 47 582 269 octets, 1 917 entrées, SHA-256 :

`9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`

L'empreinte a été recalculée sur les octets matérialisés et concorde avec le relevé historique. Les sources utiles sont recensées avec leurs tailles, nombres de lignes et empreintes dans [le manifeste des compléments de l'archive](../07_SOURCES_ORIGINALES/MANIFESTE_COMPLEMENTS_ARCHIVE_SOURCE_EXPORT_20261127.md).

## 3. PT-16 — complément de prototype facultatif, pas un test déjà exigible

### Sources retrouvées dans le dépôt canonique

- `03_RAPPORTS_AUDIT/PLAN_DIRECTEUR_FINALISATION_PHARMOS_v1.3.2.md`, §8.4.
- `03_RAPPORTS_AUDIT/REGISTRE_ACTIONS_PHARMOS_v1.3.2.md`, notamment A-PRO-17, A-TEC-16 et A-TEC-13.
- `01_CONCEPTION/REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md`, note historique HAR-06.

### Définition exacte et statut

PT-16 vise la **concurrence sur le stock** : plusieurs postes tentent de vendre le dernier lot FEFO. Le risque couvert est RG7 ; le critère de réussite est l'absence de stock négatif non autorisé, la cohérence des décisions et des résultats identiques entre moteurs.

Le plan directeur précise :
- PT-14 à PT-17 sont des compléments proposés et facultatifs ;
- leur ajout nécessite l'accord du propriétaire par A-PRO-17, complément par complément ;
- si PT-16 est accepté, un protocole approuvé, une exécution et un rapport sont requis ; le résultat est intégré au critère « écritures concurrentes » de PT-13 avant sa clôture, sauf décision contraire dans A-PRO-17 ;
- si PT-16 est refusé, il ne bloque ni PT-13 ni la validation de l'architecture ; le scénario stock d'A-TEC-01 dans PT-13 reste la mesure de référence, complété par les tests ST des Lots 3 et 5.

Le registre d'actions confirme que A-TEC-16 est conditionnelle à l'acceptation A-PRO-17. **Aucune acceptation A-PRO-17 et aucune exécution PT-16 ne sont établies.**

### Correction de la lecture antérieure

La note historique associe HAR-06 à PT-16 et au risque de stock négatif non autorisé. Il ne faut pas décrire PT-16 comme un prototype obligatoire ni comme un test isolé de toute la gestion du stock négatif : son scénario précis est la concurrence sur le dernier lot FEFO. HAR-06 demeure ouvert tant que le risque n'est pas démontré maîtrisé ; l'option d'exécuter PT-16 reste soumise à A-PRO-17.

## 4. PO-01 — question de gouvernance définie, arbitrage toujours absent

### Sources retrouvées dans l'archive

- `docs/CONSOLIDATION_GLOBALE_PHARMOS_2026-11-10_L3_ARBITRAGES_PO.md`, fiche PO-01.
- `docs/COMPLEMENT_POSTAUDIT_PHARMOS_2026-11-10_C1_PROPOSITION_ARBITRAGE_PO-01.md`, §1 à §5.
- `docs/COMPLEMENT_POSTAUDIT_PHARMOS_2026-11-10_C7_QUESTIONS_AU_PO.md`, C7 v1, §1 et §5.

Les tailles, lignes, empreintes et chemins d'origine sont dans le manifeste source associé.

### Ce que PO-01 demande réellement

PO-01 porte sur la **liste exacte des décisions que le PO se réserve expressément**, et sur la frontière avec les décisions techniques déléguées à ChatGPT. L3 cite notamment ARB-01, C-01, la validation de l'architecture et la révocation/destruction de K-SIG-APEX. C1 ajoute, parmi les éléments transversaux à considérer, l'exécution d'un prototype.

C1 propose quatre options pour la liste (liste minimale, liste par catégories CRP-1 à CRP-8, liste rédigée par le PO, ou ne pas fixer maintenant) et plusieurs options pour la règle en cas d'absence du PO. **Toutes les cases de C1 §5 sont vides ; aucune option n'est recommandée ni choisie.** C7 v1 confirme expressément que PO-01 reste ouvert et qu'aucune réponse n'est présumée.

### Statut retenu

PO-01 n'est donc pas une référence sans définition : c'est une question de gouvernance précisément identifiée, mais dont la décision n'a pas été prise. Les cinq éléments ou les huit catégories figurant dans C1 sont des propositions/constats, pas une liste non délégable approuvée. Aucun pouvoir de ChatGPT ou de Genspark n'est étendu par C1.

**Limite de provenance :** C1 cite aussi des pièces S2/S3/S4 (notamment `ENREGISTREMENT_Q-14_ET_PRESENTATION_Q-15.md`, `10_MATRICE_RESPONSABILITES_A-PRO-20_PROJET.md` et `RECTIFICATION_Q-14_MODELE_SUPERADMIN.md)) qui n'ont pas été retrouvées dans l'archive vérifiée. Leurs affirmations ne sont pas présentées ici comme vérifiées indépendamment.

## 5. HAR-36 — reliquat de conception créé par DSP-15.5 et D76

### Source primaire retrouvée dans l'archive

`docs/ENREGISTREMENT_ARBITRAGES_Q1_Q5_VENTE_HORS_STOCK_2026-11-10.md`, §2.5 et §3, fichier de 40 159 octets / 294 lignes, SHA-256 :

`800433f9d26d8ac16b96420488c58bcb0b4069d5a2d8b1d802254209fbfecb90`

### Décision PO DSP-15.5

DSP-15.5 est une décision PO : une quantité reçue physiquement mais non encore affectée n'est pas vendable ; après réception et affectation, la part destinée aux ventes payées non remises reste réservée à ces clients ; seul le reliquat explicitement affecté au stock général devient disponible à la vente ; une vente annulée et remboursée ne redevient jamais automatiquement une destination d'affectation. L'affectation doit être explicite et traçable.

### Objet exact de HAR-36

D76 a supprimé le compartiment physique `RESERVE` et conserve une réservation logique. La formule de conception indique « disponible vendable = DISPONIBLE − réservations actives ». Le document DSP-15 constate que la réception crée une entrée `RECEIPT`, mais que le mécanisme excluant la quantité reçue non affectée du vendable n'est pas décrit.

HAR-36 est donc un **point de conception** : comment exclure cette quantité sans recréer un bucket physique `RESERVE`. L'enregistrement DSP-15 précise qu'aucun arbitrage PO n'est demandé a priori ; le sujet relève de la conception détaillée Stocks/Achats.

### Statut retenu

HAR-36 est défini et sourcé ; il reste ouvert jusqu'à description et validation du mécanisme de conception. DSP-15.5 reste la règle métier applicable ; HAR-36 n'autorise pas à l'affaiblir ni à rendre vendable le stock non affecté. Il ne faut pas reclasser HAR-36 comme une nouvelle décision PO.

## 6. Révision du contrôle d'intégrité du 29/11/2026

La formulation du §2.1 du rapport `CONTROLE_INTEGRITE_REGISTRE_R1_R55_ET_REFERENCES_20261129.md` (« références historiques non résolues, sans fiche de définition ») est **précisée** par le présent addendum :

- PT-16 : définition retrouvée dans le plan directeur et le registre d'actions ; conditionnel à A-PRO-17.
- PO-01 : définition et proposition retrouvées dans L3/C1/C7 ; choix du PO absent ; ouvert.
- HAR-36 : définition et source DSP-15.5 retrouvées dans l'enregistrement Q1–Q5 ; reliquat de conception ; ouvert.

Le constat selon lequel ces références ne figurent pas dans le décompte R1–R55 reste valide. La recherche de provenance n'a créé ni point, ni action, ni décision.

## 7. Actions et limites

| Référence | Prochaine preuve nécessaire | Responsable / autorité | Ce qui ne doit pas être fait |
|---|---|---|---|
| PT-16 | Décision écrite A-PRO-17 d'acceptation ou refus ; si accepté, protocole et preuves PT-16 | PO pour l'acceptation ; équipe technique après autorisation | Ne pas exécuter PT-16 avant acceptation et autorisation P0 ; ne pas le rendre obligatoire |
| PO-01 | Décision écrite du PO sur la liste non délégable et la règle d'absence | PO exclusivement | Ne pas convertir les options C1 en décisions ni inventer une délégation |
| HAR-36 | Description vérifiable du mécanisme d'affectation et de non-vendabilité dans le lot Stocks/Achats | Conception technique ; PO seulement si un arbitrage métier devient nécessaire | Ne pas vendre la quantité non affectée ; ne pas réintroduire un bucket RESERVE sans arbitrage |

Aucun prototype, test, build, migration, code ou déploiement n'a été exécuté ou autorisé par ce contrôle. PR-0 STOCK reste NON VALIDÉ ; phase 2 reste SUSPENDUE.

**Verdict : références réconciliées sur leur définition et leur provenance ; leurs statuts demeurent ouverts/conditionnels comme indiqué.**
