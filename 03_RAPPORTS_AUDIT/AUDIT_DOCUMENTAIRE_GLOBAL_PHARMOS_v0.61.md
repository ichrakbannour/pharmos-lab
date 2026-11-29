# Audit documentaire global PHARM'OS — v0.61

**Date : 29/11/2026**  
**Périmètre :** rapprochement des copies publiées EXT03 (ordonnances/prescripteurs) et EXT04 (organismes/conventions) avec la matrice PO D1–D86 v1.3.5 et l'arbitrage INC-06 du 27/11/2026.  
**Nature :** audit documentaire en lecture/écriture limitée aux rapports et index du dépôt. Aucun code, schéma, test, build, migration, service ou environnement DEMO modifié.

## 1. Références contrôlées

- [EXT03 — Ordonnances et prescripteurs](../02_EXTENSIONS/EXT03_ORDONNANCES_PRESCRIPTEURS.md), blob Git `fcb1743918ccd6230436f59d084915b1a94c8b07`, version affichée 1.0.
- [EXT04 — CNAM, conventions et assurances](../02_EXTENSIONS/EXT04_CNAM_CONVENTIONS_ASSURANCES.md), blob Git `07fa87bd0a35d53411b4aff3300740bbe7fc8a53`, version affichée 1.0.
- [Matrice PO D1–D86 v1.3.5](../04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.5.md), blob Git `bd37f7aad422e27cdd20aa82a7d1733f3456994f`, notamment §4 (D27–D58) et §8 quaterdecies (INC-06).
- [Arbitrage INC-06 — option B](../04_DECISIONS_PO/MATRICE_DECISIONS_D1_D86_v1.3.5.md#8-quaterdecies-inc-06--arbitrage-po-de-loption-b-27112026).

La matrice v1.3.5 et les décisions PO datées prévalent sur les propositions des extensions. La mention « proposition technique — aucun code » reste applicable aux deux extensions.

## 2. EXT03 — écarts précis avec la matrice PO

L'introduction d'EXT03 a bien propagé D37 (option B) et D40 (réservation sans avance, deux jours comptables). Ces deux points sont cohérents avec la matrice. En revanche, plusieurs formulations de D27–D36 sont encore celles de la proposition initiale et ne correspondent plus à la matrice courante :

| Décision | Formulation de la copie EXT03 | Référence PO v1.3.5 | Conclusion |
|---|---|---|---|
| D28 — patient non identifié | §13.1 recommande l'autorisation pour ordonnance simple et l'interdiction pour réglementée | Autorisation seulement si le profil pays le permet ; jamais pour réglementée **ou renouvelable** | Écart : le cas renouvelable et la condition du profil pays manquent |
| D29 — ordonnance incomplète | §2.2/§13.1 permet `A_COMPLETER`, sauf réglementée | Seuls les éléments classés A sont différables ; les éléments M/R ne le sont pas | Écart matériel : la classification A/M/R n'est pas répercutée |
| D33 — scan | §13.1 rend le scan obligatoire pour les réglementées | Obligatoire seulement si le profil pays l'exige ; le scan ne remplace pas l'original | Écart : le déclencheur réglementaire est trop général et la réserve sur l'original manque |
| D34 — petits effectifs | §13.1 indique k = 3 | k = 5 et contrôles anti-croisement | Écart matériel de confidentialité ; k = 3 ne doit plus être utilisé |
| D36 — journal sensible | La proposition prévoit une table dédiée | Table dédiée, immuable et chaînée | Précision de sécurité à reporter explicitement dans le texte fonctionnel |

D27, D28–D36 et D38–D39 restent des décisions **PROPOSÉES** dans la matrice, même lorsque la proposition EXT03 contient une recommandation détaillée. L'audit ne transforme aucune recommandation en décision PO. D35 (pseudonymisation du prescripteur transmis au LLM), D38 (posologie facultative, chiffrée, hors IA/rapports), D30–D32 et D31 (instantané de spécialité) sont globalement compatibles au niveau de principe, sous réserve de conserver leur statut proposé.

### Action documentaire EXT03

Corriger une copie de travail contrôlée ou publier un addendum de réconciliation, sans écraser l'historique :
1. remplacer k=3 par k=5 et ajouter les contrôles anti-croisement ;
2. aligner D28 sur le profil pays et l'exclusion des ordonnances réglementées **et renouvelables** ;
3. aligner D29 sur la classification A/M/R, seuls les éléments A pouvant être différés ;
4. conditionner le scan à l'exigence du profil pays et préciser qu'il ne remplace pas l'original ;
5. expliciter le caractère immuable et chaîné du journal sensible ;
6. conserver D27–D36 et D38–D39 au statut proposé jusqu'à arbitrage PO.

Aucune modification de la copie EXT03 n'est faite dans cette tranche : une correction éditoriale ne doit pas masquer les versions sources et les écarts encore ouverts.

## 3. EXT04 — portée réelle de l'option B et points à verrouiller

L'introduction d'EXT04 et sa section D44 ont correctement propagé l'arbitrage du 27/11 :
- modèle complet des organismes, conventions versionnées/suspendables et règles sourcées préparé ;
- v1 limitée au remboursement par l'assuré et aux conventions privées ;
- aucune convention ni aucun organisme payeur actif par défaut ;
- tiers payant CNAM **et mutuelles** exclu de la v1 ;
- toute activation CNAM ultérieure exige cumulativement la vérification des documents officiels effectivement applicables et une validation PO explicite et distincte ;
- l'arbitrage ne vaut ni autorisation de développement, ni migration, ni déploiement, ni mise en service.

La matrice (§8 quaterdecies) confirme que D6, D37 et D44 sont arbitrées, que D45–D58 restent proposées et que R23–R33 restent à instruire.

### Réserves de cohérence éditoriale

1. **Modèle complet ≠ fonctionnalités actives en v1.** EXT04 conserve des écrans, modes, workflows, permissions et tests détaillés de tiers payant (notamment tiers payant partagé, calcul des parts organismes, créances, bordereaux, décomptes, règlements et suspension). Ils peuvent rester comme cible de compatibilité future, mais doivent être explicitement étiquetés « modèle futur / non activé en v1 ». Leur présence dans le document ne doit pas être interprétée comme autorisation de les rendre disponibles.
2. **D45–D58 ne sont pas approuvées.** Les propositions telles que vérification `VERIFIEE`, saisie manuelle conditionnelle, source des référentiels, absence de diagnostic, refacturation, télétransmission, seuil de perte, naissance de créance, lettrage, mode de repli, rôle spécialisé et IA agrégée ne deviennent pas des règles approuvées du seul fait de leur présence dans les workflows ou matrices de tests.
3. **Le mode remboursement par l'assuré est dans le périmètre v1**, mais ses pièces, durées de conservation, facturation et données transmises restent subordonnées aux vérifications R23–R33 et aux décisions détaillées non arbitrées.
4. **Conventions privées :** elles sont dans le périmètre B, mais aucune ne doit être active à l'installation. Une activation réelle doit dépendre d'une source contractuelle/documentaire applicable et d'une validation autorisée ; ne pas assimiler le catalogue d'organismes à une convention activée.
5. **Tests :** TP-22 (justificatifs de remboursement par l'assuré) est directement pertinent pour le périmètre v1. Les scénarios TP-20/21 et TP-42 décrivent des garanties de compatibilité/suspension ou de refus hors ligne ; ils ne prouvent pas qu'un flux CNAM/mutuelle est autorisé en v1. Les scénarios de tiers payant ne doivent être exécutés que dans un futur périmètre distinctement autorisé.
6. **Prérequis réglementaires :** R23–R33 demeurent ouverts. Aucune conclusion juridique ou réglementaire n'est acquise par cet audit.

### Action documentaire EXT04

Ajouter une signalétique uniforme dans les sections écrans, workflows, permissions, comptabilité, tests et plan de lots :
- **V1 autorisé au niveau du périmètre métier :** remboursement par l'assuré et conventions privées, sans convention active par défaut ;
- **hors v1 / désactivé :** tiers payant CNAM et mutuelles, y compris les écrans et opérations permettant de l'activer ;
- **futur conditionnel :** toute activation CNAM après vérification officielle et validation PO distincte ;
- **non arbitré :** D45–D58 et R23–R33.

Ne pas supprimer les schémas de compatibilité future et ne pas convertir D45–D58 en décisions.

## 4. Provenance et versions

Le README des extensions indique qu'une copie EXT03 v1.1 existe dans l'archive source `PHARMOS_SOURCE_EXPORT_20261127(1).zip`, dans `docs/archives/AUDIT_EXT03_v1.1/`, et qu'EXT04 v1.0 de l'archive est antérieure à l'option B. Le présent contrôle porte sur les copies effectivement publiées dans `02_EXTENSIONS/` et la matrice PO v1.3.5. Il ne prétend pas avoir comparé octet par octet la source EXT03 v1.1 de l'archive à la copie publiée ; cette comparaison de provenance reste à reprendre à partir de la source archivée disponible. Aucun fichier historique n'est promu ou écrasé.

## 5. État de clôture de cette tranche

| Sujet | État |
|---|---|
| Propagation D37 / D40 dans l'introduction EXT03 | Cohérente |
| D28 / D29 / D33 / D34 / D36 dans EXT03 | Réconciliation éditoriale requise |
| Portée option B / D44 dans EXT04 | Cohérente dans l'introduction et le tableau D44 |
| Signalétique tiers payant hors v1 dans l'ensemble EXT04 | À renforcer |
| D45–D58 | Toujours proposées |
| R23–R33 | Toujours ouverts |
| Comparaison de provenance EXT03 v1.1 d'archive | Non effectuée dans cette tranche |
| Code, tests, migration, DEMO, services | Aucun changement |

## 6. Suite de mission

Poursuivre la réconciliation documentaire des sources de conception et des décisions PO, puis traiter la comparaison de provenance EXT03 v1.1 si l'archive source est de nouveau accessible dans l'environnement de travail. Ensuite, établir une table de traçabilité consolidée des écarts encore ouverts, sans créer de nouvelle décision D et sans lancer de réalisation technique.

**Conclusion :** EXT03 n'est pas entièrement alignée sur la matrice PO v1.3.5 ; les écarts D28/D29/D33/D34/D36 sont identifiés et doivent être corrigés avant de considérer sa proposition comme réconciliée. EXT04 propage correctement l'option B au niveau de son introduction et de D44, mais son contenu opérationnel détaillé doit mieux distinguer la cible complète de compatibilité future du périmètre v1 effectivement retenu. Aucun GO technique n'en découle. PR-0 STOCK reste **NON VALIDÉ**.
