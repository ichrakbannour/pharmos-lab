# PHARM'OS — Reconstitution partielle de la matrice VEF-01 à VEF-13

**Date :** 30/11/2026  
**Source maître examinée :** `01_CONCEPTION/REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md`  
**Référence de définition citée par le registre :** `docs/ENREGISTREMENT_ARBITRAGES_FINANCE_QPF_18_24_2026-11-10.md` et enregistrements FINANCE antérieurs, absents de l'arborescence GitHub actuelle.  
**Statut :** reconstitution de correspondances thématiques, pas récupération des définitions canoniques ni validation externe. Aucun VEF obtenu, aucun point R fermé.

## 1. Constat de provenance

Le registre v1.2.13 confirme que VEF-01 à VEF-13 sont des validations externes de travail, distinctes des points R/PD/ARB/PT et exclues de leurs décomptes. Il renvoie leur état détaillé à plusieurs fichiers `docs/ENREGISTREMENT_ARBITRAGES_...` du 10/11/2026. Ces fichiers ne figurent pas dans l'arborescence du dépôt `pharmos-lab` consultée sur la branche candidate ; les chemins exacts renvoient 404. La source primaire de définition n'est donc pas récupérée.

Le registre v1.2.13 permet néanmoins de reconstituer des **rattachements thématiques explicitement cités** pour une partie des VEF. Ces rattachements ne doivent pas être transformés en intitulés canoniques sans le fichier source.

## 2. Matrice de correspondance provisoire vérifiable

| VEF | Ce que le registre v1.2.13 permet d'établir | Renvois internes repérés | Autorité / partie externe à confirmer | Définition canonique complète |
|---|---|---|---|---|
| VEF-01 | Validation externe du traitement fiscal des modes de règlement, avances et corrections ; le registre indique que les règles métier décidées ne fixent pas le traitement fiscal | R44 ; HAR-48 ; DSP-16.21 ; R41 en lien avec VEF-13 | DGI, expert-comptable/OECT ; éventuellement conseil fiscal | Non récupérée |
| VEF-02 | Validation externe de la portée comptable des exports et de la mention « Comptabilité à titre indicatif » | R46 ; D80 ; DSP-16.8 | OECT / expert-comptable, DGI selon le sujet | Non récupérée |
| VEF-03 | Aucune description exploitable retrouvée dans la version du registre examinée | Aucun rattachement individuel explicite | À déterminer après récupération de la source maître | Non récupérée |
| VEF-04 | Validation externe de la durée et des règles de conservation des justificatifs, notamment les preuves de rejet | R41 ; DSP-16.4 ; DSP-16.19/20/24 | DGI, INPDP, expert-comptable/OECT selon la nature du justificatif | Non récupérée |
| VEF-05 | Le registre rattache VEF-05 à HAR-41 : chèque ou crédit, identification du client et traitement des rejets ; l'intitulé exact de la validation reste inconnu | HAR-41 ; R40 indirectement, sans équivalence démontrée | Banque/acquéreur, DGI et expert-comptable selon le périmètre exact | Non récupérée |
| VEF-06 | Validation externe du remboursement/annulation des paiements par carte ; les règles sur les avances ne répondent pas à cette question | R40 ; DSP-16.21 | Banque acquéreur / prestataire monétique | Non récupérée |
| VEF-07 | Validation externe de la clôture de la journée comptable et de son articulation avec les corrections/annulations | R49 ; HAR-39 ; DSP-16.19 | Expert-comptable/OECT ; DGI si incidence fiscale | Non récupérée |
| VEF-08 | Validation externe de la responsabilité du pharmacien ADMIN lorsqu'il délègue des droits/actes bancaires ou financiers | R37, R48 ; HAR-40 ; DSP-16.7/14/24 | CNOPT, ministère Santé/DPM et conseil juridique | Non récupérée |
| VEF-09 | Aucune description exploitable retrouvée dans la version du registre examinée | Aucun rattachement individuel explicite | À déterminer après récupération de la source maître | Non récupérée |
| VEF-10 | Validation externe relative aux écarts de caisse et au droit du travail ; le registre la rattache explicitement à R50 | R50 | Inspection du travail / ministère Affaires sociales ; expert-comptable selon le volet financier | Non récupérée |
| VEF-11 | Aucune description exploitable retrouvée dans la version du registre examinée | Aucun rattachement individuel explicite | À déterminer après récupération de la source maître | Non récupérée |
| VEF-12 | Validation externe complémentaire à VEF-07 sur le jour comptable, les dates et les règles de clôture | R49 ; HAR-39 ; QPF-16/QPF-22 ; D75 ; MT1 ; AN9–AN13 ; DSP-16.19/22 | Expert-comptable/OECT ; DGI selon l'effet fiscal | Non récupérée |
| VEF-13 | Validation externe liée au traitement fiscal/comptable des avances et corrections, ainsi qu'aux durées de conservation des pièces associées | R41, R44 ; HAR-48 ; DSP-16.19/20/21/24 | DGI ; expert-comptable/OECT ; INPDP selon données conservées | Non récupérée |

## 3. Limites et interdictions de déduction

- Les correspondances ci-dessus sont des liens de travail explicitement visibles dans le registre ; elles ne reproduisent pas les définitions complètes du document d'origine.
- VEF-03, VEF-09 et VEF-11 ne peuvent pas être nommées ou affectées à une autorité à partir des seules pièces disponibles.
- VEF-05 ne peut pas être assimilée sans réserve à une validation bancaire globale : le seul rattachement disponible est HAR-41 (chèque/crédit/rejet/identification client).
- VEF-07 et VEF-12 sont liées au jour comptable, mais leur séparation exacte doit être reprise du document source.
- VEF-01 et VEF-13 ont des renvois qui se recoupent sur fiscalité/avances/conservation ; ne pas les fusionner.
- Aucune VEF n'est obtenue au sens du registre. Une source officielle générale ne clôt pas une VEF sans avis/validation couvrant le scénario PHARM'OS concerné.

## 4. Action de récupération nécessaire

Demander au PO ou au détenteur de l'archive source PHARM'OS les fichiers originaux suivants, sans reconstituer leur contenu de mémoire :
1. `docs/ENREGISTREMENT_ARBITRAGES_FINANCE_QPF_2026-11-10.md` (référence v2, si conservée) ;
2. `docs/ENREGISTREMENT_ARBITRAGES_FINANCE_QPF_11_17_2026-11-10.md` ;
3. `docs/ENREGISTREMENT_ARBITRAGES_FINANCE_QPF_18_24_2026-11-10.md` ;
4. `docs/ENREGISTREMENT_ARBITRAGES_CONTROL_AUDIT_2026-11-10.md` ;
5. `docs/ENREGISTREMENT_ARBITRAGES_COMPLEMENTAIRES_3_DECISIONS_2026-11-10.md` ;
6. `docs/ENREGISTREMENT_ARBITRAGES_FINANCE_POINTS_RESIDUELS_A_M_2026-11-10.md`.

À réception, comparer octet à octet ou par empreinte avec les sources d'origine, extraire les définitions VEF sans reformulation, puis mettre à jour cette matrice. Cette demande de fichier n'est pas une demande d'arbitrage métier.

## 5. État de contrôle

- VEF identifiées comme existantes : 13/13.
- Rattachements thématiques explicitement retrouvés : 10/13 (certains partiels).
- Définitions canoniques intégrales récupérées : 0/13.
- VEF obtenues/validées : 0/13.
- Points R modifiés/fermés : 0.
