# Addendum — incohérence résiduelle ARB-03 dans le contrôle de la matrice PO v1.3.5

**Date : 30/11/2026**  
**Périmètre :** matrice D1–D86 v1.3.5, §8 quaterdecies et §9 ; arbitrage PO INC-06 du 27/11 ; tableau de pilotage courant du 30/11.

## 1. Constat vérifié

La matrice PO v1.3.5 contient deux formulations qui ne sont pas alignées :

- **§8 quaterdecies, ligne 642 :** « INC-06 est clos côté arbitrage du périmètre » ; les vérifications réglementaires et conventionnelles R23–R33 restent à instruire.
- **§9, ligne 660 :** « ARB-01 (moteur), ARB-03 à ARB-14 : ouverts ».

Or le tableau de pilotage du 30/11 précise déjà qu'**ARB-03 est historique et supersédé par INC-06 / D6-D37-D44 option B**, et qu'il ne doit plus être compté comme arbitrage restant à prendre.

La ligne 660 est donc une **incohérence de contrôle interne** : elle conserve ARB-03 dans la liste des arbitrages ouverts alors que la décision du 27/11 clôt le périmètre correspondant. Le fait que R23–R33 restent ouverts ne justifie pas de maintenir ARB-03 comme arbitrage PO non rendu : les vérifications réglementaires sont des dépendances distinctes.

## 2. Lecture courante à retenir

- ARB-03 : **supersédé / clos pour le périmètre d'arbitrage** par INC-06 et l'option B du 27/11.
- D6, D37, D44 : arbitrées ; ne pas rouvrir.
- INC-06 : clos côté arbitrage de périmètre, pas côté vérification juridique/conventionnelle.
- R23–R33 : restent ouverts, sans fermeture réglementaire présumée.
- ARB-01 et ARB-04 à ARB-14 : à suivre selon leurs statuts propres et les décisions postérieures ; ne pas les fermer globalement par analogie.

## 3. Correction recommandée pour une future version contrôlée

Dans la prochaine version de la matrice :
1. conserver l'historique de la ligne §9.1 ;
2. remplacer la liste « ARB-03 à ARB-14 : ouverts » par une formulation qui exclut explicitement ARB-03, par exemple : « ARB-01 et ARB-04 à ARB-14 : ouverts ou à instruire selon leur statut courant ; ARB-03 supersédé par INC-06 / option B » ;
3. conserver R23–R33 comme vérifications réglementaires et conventionnelles ouvertes ;
4. vérifier que les compteurs d'arbitrages ne comptent pas ARB-03 comme décision PO encore attendue.

Cette correction est éditoriale et de traçabilité ; elle ne crée aucune décision D, ne ferme aucun point R et ne modifie aucun périmètre produit.

## 4. Limites

Aucune modification de la matrice v1.3.5 n'a été effectuée. Aucun statut D1–D86, R23–R33, ARB, PT, QPF, HAR ou VEF n'est modifié par ce rapport. Aucun test, prototype, build, migration, déploiement ou flux CNAM n'a été exécuté ou autorisé.

**Conclusion :** la matrice v1.3.5 est cohérente sur le fond de l'arbitrage option B, mais son contrôle §9.1 contient un reliquat textuel sur ARB-03 à corriger lors d'une révision versionnée.
