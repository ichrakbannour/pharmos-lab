# Addendum — compteur obsolète de l'action A-PRO-18

**Date : 30/11/2026**  
**Périmètre :** registre d'actions v1.3.2, matrice PO D1–D86 v1.3.5, historique des versions et tableau de pilotage courant.

## 1. Constat vérifié

La ligne A-PRO-18 du registre d'actions v1.3.2 demande d'« arbitrer les **70 décisions non arbitrées** par lot », avec mention de D61 et D66 « caduques ».

La matrice PO v1.3.5, à jour au 27/11, affiche les compteurs suivants :
- **20 décisions arbitrées** ;
- **61 proposées** ;
- **3 à réexaminer** : D2, D10 et D15 ;
- **2 caduques** : D61 et D66 ;
- total : 86.

Le chiffre 70 correspond à une photographie antérieure de la matrice (86 moins 16 décisions arbitrées, avant la prise en compte des arbitrages postérieurs). Il ne correspond plus au statut v1.3.5.

## 2. Décompte à utiliser pour le suivi courant

| Catégorie | Nombre | Traitement |
|---|---:|---|
| Arbitrées | 20 | Ne pas redemander d'arbitrage |
| Proposées | 61 | À examiner par lot avant son démarrage |
| À réexaminer | 3 | D2, D10, D15 ; réexamen selon les dépendances du lot |
| Caduques | 2 | D61, D66 ; ne pas les présenter comme arbitrages encore attendus |
| Total non arbitrées au sens large (proposées + à réexaminer + caduques) | 66 | Compteur descriptif, pas 66 décisions à arbitrer |
| Décisions encore actives à examiner (proposées + à réexaminer) | **64** | Base de suivi par lot ; certaines ne seront nécessaires qu'au lot concerné |

**Lecture :** 64 décisions actives sont proposées ou à réexaminer ; 2 décisions supplémentaires sont caduques et ne doivent pas être re-arbitrées. Les 64 ne sont pas un blocage global de P0 : elles sont à traiter selon les prérequis de chaque lot, comme l'indique le registre.

## 3. Correction recommandée

Dans une future version contrôlée du registre :
1. remplacer « 70 décisions non arbitrées » par une formulation sans compteur figé, ou par « décisions proposées / à réexaminer selon le lot » ;
2. préciser que D61 et D66 sont déjà marquées caduques dans la matrice v1.3.5 et ne nécessitent pas une confirmation globale additionnelle, sauf arbitrage PO nouveau ;
3. renvoyer à la matrice PO v1.3.5 pour le compteur courant (20 / 61 / 3 / 2) ;
4. conserver le principe d'arbitrage par lot, sans transformer les 64 décisions actives en prérequis d'ouverture P0.

## 4. Limites

Le registre v1.3.2 n'a pas été modifié. Aucun statut D1–D86 n'a été changé. Le présent contrôle ne décide aucune des 61 propositions ni des trois décisions à réexaminer ; il ne crée pas de numéro D, n'ouvre aucun lot et n'accorde aucun GO.

**Conclusion :** A-PRO-18 contient un compteur historique dépassé. La correction est documentaire ; le principe de traitement des décisions par lot reste valable.
