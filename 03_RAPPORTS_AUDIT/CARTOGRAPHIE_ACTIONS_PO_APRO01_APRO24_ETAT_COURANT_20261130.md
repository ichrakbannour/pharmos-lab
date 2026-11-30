# Cartographie des actions PO A-PRO-01 à A-PRO-24 — état courant

**Date : 30/11/2026**  
**Sources :** registre d'actions PHARM'OS v1.3.2 publié, matrice PO D1–D86 v1.3.5, tableau de pilotage courant du 30/11 et addenda de concordance ARB-04 à ARB-14 / INC-06.

## 1. Synthèse

Le registre d'actions v1.3.2 contient 23 actions A-PRO actives (A-PRO-19 ayant été retirée en v1.3.1). Leur état doit être lu à la lumière des décisions PO postérieures. La liste ci-dessous distingue les décisions encore nécessaires, les couvertures partielles et les reliquats documentaires.

**Point important :** « ouverte » dans le registre historique ne signifie pas toujours qu'un nouvel arbitrage PO est encore nécessaire. A-PRO-12 / ARB-03 est le cas confirmé : l'arbitrage du périmètre est intervenu via INC-06 le 27/11, mais la ligne du registre ancien n'a pas été réconciliée.

## 2. Cartographie

| Action | Objet du registre | État courant au 30/11 | Prochaine dépendance / traitement |
|---|---|---|---|
| A-PRO-01 | Autoriser/refuser P0 et fixer son périmètre | **Ouverte — bloquante** | Décision écrite du PO (C-01), prototypes explicitement listés, données fictives, périmètre isolé |
| A-PRO-02 | Choisir S1/S2/S3 | **Ouverte — bloquante** | Décision écrite du PO (C-02) ; A-DOC-01 s'aligne ensuite |
| A-PRO-03 | ARB-14, ordre de validation des extensions | **Partiellement couvert** | Reprendre uniquement les questions résiduelles d'ordre/intégration/validation ; pas de clôture globale présumée |
| A-PRO-04 | ARB-09, accès éditeur aux données métier | **Partiellement couvert / ouvert** | Décision de périmètre et avis R52/R53/R55 à obtenir ; aucune autorisation générale d'accès |
| A-PRO-05 | Liste des moteurs candidats ARB-01 | **Ouverte** | Décision du PO ; conditionne G2/G3/PT-13 et devient prérequis d'ouverture sous S1 |
| A-PRO-06 | ARB-08, configuration matérielle et système mode B | **Ouverte** | Arbitrage de référence ; bloque PT-07 et la mesure du critère local, pas la clôture documentaire de PT-13 |
| A-PRO-07 | ARB-05, Super Admin en installation locale | **Partiellement couvert / ouvert** | D72 fixe le SUPERADMIN APEX global ; le résiduel On-Prem/local doit être instruit sans confondre rôle global et autorité locale |
| A-PRO-08 | ARB-06, fin d'abonnement/licence/module | **Ouverte** | Décision sur les effets de fin de licence ; aucune fermeture établie |
| A-PRO-09 | ARB-04, récupération du compte Super Admin | **Partiellement couvert / ouvert** | Les principes de récupération sont documentés, mais la procédure complète et les preuves restent à arrêter |
| A-PRO-10 | ARB-07, validation à distance en mode B | **Partiellement couvert / ouvert** | D73 couvre la validation à distance sur smartphone ; distinguer cette fonction de l'installation distante et préciser le mode B |
| A-PRO-11 | ARB-11 titulaire/administrateur et ARB-12 code initial | **Partiellement couvert / ouvert** | Décision du 20/11 précise les autorités et le remplaçant ; ARB-11 et ARB-12 conservent leurs questions résiduelles, R48 ouvert |
| A-PRO-12 | ARB-03, périmètre tiers payant v1 / INC-06 | **Arbitrage de périmètre réalisé ; ligne historique à réconcilier** | Option B du 27/11 : D6/D37/D44 arbitrées, CNAM/mutuelles hors v1 ; R23–R33 restent ouverts. Ne pas redemander l'arbitrage déjà rendu |
| A-PRO-13 | INC-01, renommage coverage rules | **Ouverte — P2** | Décision PO avant création des tables concernées ; rattachement Lot 0 non bloquant et seulement recommandé |
| A-PRO-14 | INC-27, paquets de référentiels signés | **Ouverte — P1** | Décision PO ; prérequis de validation d'architecture A-PRO-21 |
| A-PRO-15 | ARB-01, choix du moteur | **Bloquée** | PT-13 clos selon RÉF-4, avis R10/R1 (A-JUR-01) obtenu, liste des candidats A-PRO-05 ; décision écrite du PO |
| A-PRO-16 | ARB-10 second collaborateur et ARB-13 nom du client | **Partiellement couvert / ouvert** | Les principes RH et services ont été précisés ; les modalités détaillées restent à instruire par lot |
| A-PRO-17 | Accepter/refuser PT-14 à PT-17 | **Ouverte — facultative** | Décision écrite, complément par complément ; PT-16 reste conditionné à acceptation explicite |
| A-PRO-18 | Arbitrer les décisions restantes par lot | **Ouverte — P2** | Réviser le compteur historique (70 dans v1.3.2 ; 69 annoté en v1.3.11 après D40 ; 64 décisions actives à examiner dans la matrice v1.3.5), puis traiter selon les prérequis de chaque lot |
| A-PRO-19 | Décomposition de l'ancienne action | **Retirée en v1.3.1** | Identifiant non réutilisé ; ses sous-actions ont été distribuées à A-DOC-11/12/13, A-PRO-22 et A-PRO-23 |
| A-PRO-20 | Désigner nominativement les rôles nécessaires à P0 | **Ouverte — bloquante** | Désignation PO et séparation explicite rédaction / approbation / relecture / contrôle qualité ; condition C-04 |
| A-PRO-21 | Valider formellement l'architecture | **Bloquée** | A-PRO-15, A-PRO-14, A-TEC-17 et A-SEC-01 ; validation écrite du PO |
| A-PRO-22 | Confirmer l'inscription de PT-13 au programme P0 | **Ouverte — bloque PT-13 seulement** | Peut être inscrite directement dans la liste des prototypes autorisés par A-PRO-01 ; éviter une décision séparée si la même décision couvre explicitement PT-13 |
| A-PRO-23 | Trancher l'interprétation responsive | **Ouverte — P1** | Décision PO sur restriction d'usage vs dégradation ; ne bloque pas l'ouverture P0 |
| A-PRO-24 | Attribuer les autres rôles de gouvernance | **Ouverte — P2** | Dépend d'A-PRO-20 ; n'est pas un prérequis d'ouverture P0 |

## 3. Regroupement des véritables décisions PO encore attendues

### Bloquants de l'ouverture P0
- A-PRO-01 : autorisation écrite et périmètre des prototypes.
- A-PRO-02 : scénario de séquencement.
- A-PRO-20 : rôles P0 nommés, avec séparation claire des fonctions.
- A-TEC-02 : protocoles approuvés avant chaque exécution ; ne peut être achevée tant que les rôles requis ne sont pas désignés.

### Décisions conditionnelles selon le scénario / prototype
- A-PRO-05 : moteurs candidats ; sous S1, condition d'ouverture, sous S2/S3 conditionne G2/G3/PT-13.
- A-PRO-06 : ARB-08 ; requis pour PT-07 et le critère local, pas pour clôturer PT-13 avec réserve.
- A-PRO-22 : inscription de PT-13, qui peut être intégrée à A-PRO-01.
- A-PRO-17 : compléments PT-14 à PT-17 facultatifs, par décision distincte.

### Décisions préalables à l'architecture et aux lots
- A-PRO-14 / INC-27 et A-PRO-15 / ARB-01 ; A-PRO-15 attend PT-13 et l'avis R10.
- A-PRO-21 : validation d'architecture, après ses prérequis.
- A-PRO-13 / INC-01, A-PRO-23 et les actions A-PRO-03/04/07/08/09/10/11/16 : à traiter selon les lots et les couvertures partielles recensées ; ne pas les transformer en blocage général de P0 sans dépendance démontrée.
- A-PRO-18 : décisions restantes à traiter par lot, pas en bloc avant P0.

## 4. Points de vigilance à conserver

1. **A-PRO-12** : ne pas confondre l'arbitrage de périmètre INC-06 (clos) avec les vérifications réglementaires R23–R33 (ouvertes).
2. **A-PRO-18** : le compteur 70 est ancien ; la v1.3.11 ajoute une annotation à 69 après D40 ; la matrice v1.3.5 est désormais à 20/61/3/2. Les 64 décisions actives ne bloquent pas toutes P0.
3. **A-PRO-20** : le responsable qualité, l'approbateur, le relecteur et l'architecte ne doivent pas être confondus par défaut ; le PO désigne les personnes et les éventuels cumuls.
4. **A-PRO-22** : PT-13 ne peut pas être exécuté sans autorisation C-01 ; son inscription dans A-PRO-01 peut éviter une étape redondante.
5. **A-PRO-24** : rôles non-P0, P2 ; ne pas le remonter artificiellement en condition de démarrage.

## 5. Limites

Cette cartographie est un état documentaire consolidé, pas une mise à jour du registre d'actions. Les lignes A-PRO du registre v1.3.2 restent inchangées. Aucun arbitrage PO n'est présumé, aucun statut D/R/ARB/PT/QPF/HAR/VEF n'est modifié, aucun prototype ou test n'est exécuté.

**Conclusion :** la cartographie sépare les quatre actions réellement bloquantes pour l'ouverture de P0 des décisions conditionnelles et des arbitrages propres aux lots. Elle identifie les deux reliquats de registre les plus nets (A-PRO-12 et le compteur A-PRO-18) et évite de solliciter le PO pour les sujets déjà arbitrés.
