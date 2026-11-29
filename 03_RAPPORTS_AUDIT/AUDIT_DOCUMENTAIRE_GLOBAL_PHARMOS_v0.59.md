# PHARM'OS — Audit documentaire global v0.59

**Date :** 29/11/2026  
**Périmètre :** comparaison ciblée EXT02 v1.0.6 d'archive avec EXT02 v1.0 publiée, la matrice PO v1.3.5 et la décision PO gouvernance du 20/11.  
**Statut :** analyse documentaire ; aucune promotion automatique de version, aucune décision PO nouvelle, aucune validation réglementaire ou technique.

## 1. Conclusion exécutive

EXT02 v1.0.6 (10/11/2026) contient des compléments métier substantiels absents du fichier EXT02 v1.0 publié dans GitHub. Ces compléments reprennent plusieurs arbitrages PO FINANCE QPF du 10/11 sur la journée comptable et les sessions de caisse nominatives. Ils ne constituent toutefois pas une extension prête à remplacer la copie GitHub sans réconciliation : plusieurs questions de modélisation et de permissions restent explicitement ouvertes, les identifiants DSP/QPF/HAR sont provisoires, et D17–D26 demeurent proposés dans la matrice PO v1.3.5.

La décision PO du 20/11 sur l'ADMIN-PHARMACIEN titulaire et les collaborateurs s'applique en complément. Elle ne doit pas être confondue avec les règles de contrôle de clôture d'une session de caisse : l'autorité d'approbation d'un écart de caisse et la permission de corriger/annuler une opération de vente sont deux domaines différents.

## 2. Versions comparées

| Élément | Dépôt GitHub | Archive source |
|---|---|---|
| Fichier | `02_EXTENSIONS/EXT02_RH_TEAM_MANAGEMENT.md` | `docs/EXT02_RH_TEAM_MANAGEMENT_v1.0.6.md` |
| Version affichée | v1.0 (03/11) | v1.0.6 (10/11) |
| Lignes | 805 | 947 |
| Taille archive | — | 94 301 octets |
| SHA-256 archive | — | `f25e7e5a4af283b5e5ed89cc8dd24586ae3bb415124fb553487526adca0603c0` |

La v1.0.6 n'est pas un simple changement d'en-tête. Elle ajoute plusieurs annotations PO du 10/11 autour du §7.1 et du §7.2, ainsi que des précisions de clôture comptable et de caisse.

## 3. Compléments PO QPF de la v1.0.6

### 3.1 Journée comptable distincte des sessions de caisse

La v1.0.6 consigne notamment :
- une journée comptable est distincte des sessions de caisse ;
- plusieurs sessions de collaborateurs différents peuvent être rattachées à une journée ;
- chaque collaborateur ouvre et clôture sa propre session ;
- la clôture d'une session ne clôture pas automatiquement la journée ;
- un ADMIN autorisé clôture la journée après vérification des sessions concernées ;
- les opérations hors session doivent être rattachées explicitement à la journée comptable ;
- le jour comptable ouvert est proposé par défaut ; un autre jour ouvert peut être choisi avec traçabilité ; s'il n'existe aucun jour ouvert, l'ADMIN en ouvre un.

### 3.2 Conditions de clôture définitive

La v1.0.6 précise que la journée ne peut pas être définitivement clôturée tant qu'une session concernée est :
- ouverte, suspendue ou en comptage ;
- en statut `A_VALIDER` ou `CONTESTEE` ;
- ou porte un écart `A_REGULARISER`.

L'application doit identifier la session bloquante, le collaborateur responsable et le motif. Aucun forçage ou contournement silencieux n'est prévu. La clôture devient possible après examen, contrôle ou régularisation avec traçabilité.

La v1.0.6 distingue correctement `A_REGULARISER` comme valeur de `cash_sessions.ecart_statut`, et non de `cash_sessions.statut`. Elle précise aussi que le sort de certaines valeurs de statut et les conditions de clôture doivent être lus avec les décisions complémentaires du 10/11.

### 3.3 Limites explicites de la source

La v1.0.6 indique qu'aucun nom de table ou de colonne n'a été fourni par la décision PO pour l'entité « journée comptable » ; elle n'en crée donc pas. Le lien entre cette journée comptable et `accounting_periods` n'est pas défini. La permission nommée permettant à l'ADMIN de clôturer la journée n'est pas définie non plus. Le point résiduel QPF-19 demeure ouvert.

Les identifiants `DSP-16.x`, `HAR-xx`, `QPF-xx` restent des repères documentaires provisoires. La v1.0.6 précise qu'aucun D87 ou identifiant D supérieur n'est créé. La matrice PO v1.3.5 ne transforme pas ces repères en nouvelles décisions D numérotées.

## 4. Rapprochement avec les décisions PO postérieures

### 4.1 Décision PO du 20/11 — ADMIN titulaire et collaborateurs

La décision du 20/11 :
- confirme l'autorité de l'ADMIN-PHARMACIEN titulaire sur sa pharmacie ;
- établit que le remplaçant temporaire reste un collaborateur et ne reçoit aucun pouvoir ADMIN implicite ;
- autorise un collaborateur à corriger ou annuler sa propre opération uniquement si la permission correspondante lui a été attribuée préalablement et explicitement ;
- précise que cette distinction de permissions ne crée pas une approbation transactionnelle systématique ;
- laisse ouverts les noms/découpages des permissions, leur portée et leur durée.

**Distinction importante :** ces règles portent sur l'autorité de correction/annulation des opérations métier. Elles ne suppriment pas automatiquement les contrôles de session de caisse, la séparation entre titulaire d'une session et responsable habilité qui examine un écart, ni les conditions de clôture de la journée comptable. Il ne faut pas fusionner ces workflows.

### 4.2 Matrice D1–D86 v1.3.5

La matrice PO v1.3.5 maintient D17–D26 en statut **PROPOSÉ** ; D26 est explicitement ouverte. La présence des règles QPF du 10/11 dans EXT02 v1.0.6 ne doit donc pas être présentée comme une approbation globale de D17–D26. Les règles de droit du travail, durées de conservation, modes de pointage et autres points RH restent soumis à leurs propres validations et arbitrages.

### 4.3 Réserves réglementaires

La v1.0.6 maintient les réserves comptables, fiscales et réglementaires, notamment R49 et les validations externes non obtenues. Les règles de journée comptable et de clôture sont des décisions métier enregistrées, pas une validation comptable ou fiscale externe.

## 5. Conséquences pour la documentation courante

1. EXT02 v1.0.6 doit être conservée comme source d'harmonisation PO du 10/11, sans remplacer ni écraser EXT02 v1.0.
2. Le contenu QPF utile doit être réconcilié avec la décision PO du 20/11 et le référentiel des permissions, en gardant les distinctions de domaines.
3. Il faut maintenir QPF-19 ouvert : permission de clôture de journée et modélisation de l'entité journée comptable non spécifiées dans la source.
4. Ne pas inventer de table ou de colonnes pour la journée comptable ; le texte PO ne les fournit pas.
5. Ne pas créer D87 ; les identifiants DSP/QPF/HAR restent provisoires.
6. D17–D26 demeurent proposés ; ne pas promouvoir les décisions RH par simple présence de leur texte dans l'extension.
7. Ne pas publier v1.0.6 comme extension courante tant que l'ensemble des dépendances et contradictions n'a pas été vérifié.

## 6. État de clôture

- EXT02 v1.0.6 : compléments QPF du 10/11 retrouvés, empreinte vérifiée, non publiée individuellement dans le dossier `02_EXTENSIONS`.
- EXT02 v1.0 : conservée sans modification.
- Journée comptable distincte des sessions : décision métier consignée ; modèle de données et permission de clôture restent non spécifiés.
- QPF-19 : ouvert.
- D17–D26 : proposés selon la matrice PO v1.3.5.
- Décision PO du 20/11 : appliquée en complément, sans confusion avec les règles de clôture de caisse.
- R49 et validations externes : non closes.
- Aucun code, test, build, migration, DEMO/service, nettoyage ou réparation système touché.

---
**Fin de l'audit documentaire global v0.59.**
