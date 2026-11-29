# Audit documentaire global PHARM'OS — v0.64

**Date :** 29/11/2026  
**Périmètre :** rapprochement du rapport préparatoire P91 (25/11/2026) avec la décision PO de réconciliation du 28/11/2026 et les trois pièces canoniques P92 (plan v2, addendum technique, matrice RES-1/RES-2).  
**Nature :** audit documentaire en lecture seule des sources ; publication du présent rapport et mise à jour des index uniquement. Aucun fichier système, code, test, build, migration, DEMO ou service modifié.

## 1. Sources exactes

| Pièce | Chemin | SHA Git blob |
|---|---|---|
| Source P91 archivée | `07_SOURCES_ORIGINALES/EXPORT_SOURCES_AUDIT_PHARMOS_20261127/4_DECISIONS_STOCK_P82_P91/P91_RAPPORT_PREPARATION_OPTION_B.md` | `9b8a96f888811b5a70c1b8c3b83e8059f9583605` |
| Décision PO de réconciliation (28/11) | `04_DECISIONS_PO/DECISION_PO_RECONCILIATION_P84_P86_P87_P88_P92_20261128.md` | `0ad763a739bc0f658d9822713ab5b2acc9b01372` |
| P92 — plan unique, révision v2 | `04_DECISIONS_PO/P92_PLAN_UNIQUE_REALISATION_STOCK_REVISION_v2.md` | consulté dans le dépôt courant |
| P92 — addendum de réconciliation | `04_DECISIONS_PO/P92_ADDENDUM_RECONCILIATION_TECHNIQUE_STOCK.md` | consulté dans le dépôt courant |
| P92 — matrice RES-1/RES-2 | `04_DECISIONS_PO/P92_MATRICE_TRACABILITE_RES1_RES2_STOCK.md` | `b36bca58895c1feb444844a076dfd4e1735b369a` |

Le manifeste de l'export original confirme que P91 fait partie des 42 sources archivées. L'archive est un miroir de provenance ; elle ne confère pas aux rapports préparatoires une autorité supérieure aux décisions PO postérieures.

## 2. Ce que P91 établissait réellement

P91 est explicitement une mission préparatoire autorisée le 25/11/2026. Son rapport indique :
- aucun palier de libération mémoire exécuté ;
- aucun fichier de `/tmp` supprimé, déplacé ou modifié ;
- `codes.json` ni ouvert, ni haché, ni déplacé ;
- le gros fichier `/tmp/backup/webapp_backup_ir3ywwou.tar.gz` était tronqué, d'origine non documentée et sans copie durable vérifiée ;
- les éléments P76/P77/P78 étaient à préserver ;
- le palier 3, seul palier alors estimé à un gain significatif, nécessitait une dérogation PO ; le palier 4 nécessitait une identification préalable.

Les mesures et volumes de P91 sont des observations datées du 25/11. Ils ne constituent pas un état actuel de `/tmp`, du disque ou de la mémoire au 29/11 et ne doivent pas être réutilisés comme tels.

## 3. Décision PO postérieure : portée exacte de l'autorisation A2

La décision PO du 28/11 (§2) confirme une exception A2 ponctuelle, limitée à :
1. trois fichiers C1-a précisément nommés ;
2. `work/p12_old` (1 418 fichiers / 150 répertoires), avec suppression du lien symbolique `node_modules` lui-même, sans suivre ni toucher sa cible.

Le rapport d'exécution associé constate 553 136 Ko récupérés. La décision précise expressément qu'A2 :
- ne modifie ni n'abroge P86 §8.2 / PRQ-8 / S-6 ;
- ne vaut pas autorisation générale de nettoyage ;
- n'autorise aucun autre nettoyage, suppression, déplacement ou réparation.

**Conséquence :** la proposition P91 de palier 3 n'a pas été autorisée de manière générale par A2. A2 ne doit pas être interprétée comme une dérogation ouverte sur les autres éléments de `/tmp`, ni comme une autorisation de poursuivre les paliers 1, 2, 3 ou 4. Toute intervention supplémentaire exigerait une nouvelle décision PO explicite et bornée.

## 4. Réconciliation avec P92 : périmètre STOCK distinct

P92 traite la réalisation fonctionnelle STOCK, pas la libération mémoire. Il fixe notamment :
- la séquence documentaire : `R0 → R1 → R2 → R3 → R3b → R4a → R4b → R4c → R4d → R4e → R7a → R5 → PC-1 → R6 → G6`, G6 relevant d'une décision PO distincte ;
- R3b avant R4a, avec contrôles d'interface distincts des preuves serveur attendues en R4b/R4e ;
- les précautions RES-1 (PERTE refusée côté API tant que le parcours complet n'est pas disponible ; confirmation explicite ; contrôles serveur ; aucune sortie depuis PERTE) et RES-2 (suivi par lot obligatoire, refus corrigeable et intelligible, sans conversion automatique des existants) ;
- l'obligation de ne pas présenter des tests spécifiés ou simulés comme exécutés/PASS.

P92 ne remplace pas P91 et ne transforme pas les propositions de nettoyage de P91 en autorisations. Réciproquement, P91 ne constitue pas un prérequis technique autorisant les lots P92.

## 5. Garde-fous et statuts à conserver

| Sujet | Statut documentaire après rapprochement |
|---|---|
| P91 — diagnostic du 25/11 | Historique préparatoire ; mesures non réputées actuelles |
| P91 — paliers de libération mémoire | Aucun palier exécuté par P91 ; aucune autorisation générale ultérieure identifiée |
| A2 du 28/11 | Exception ponctuelle clôturée sur les seuls objets nommés |
| Nettoyage / suppression / déplacement supplémentaire | NON AUTORISÉ par la décision A2 |
| Réparation EXT4 / intervention système | NON AUTORISÉE |
| P92 — plan et preuves STOCK | Documents de préparation ; ne valent pas ordre de réalisation |
| Migration 0022 | Non créée / non autorisée |
| DEMO, PM2, services, base réelle | Hors autorisation |
| Phase 2 / PC-1 | Suspendue / non exécutée |
| G6 / G7 | Non autorisés ; G6 exige une décision PO distincte |
| PR-0 STOCK | NON VALIDÉ |

La décision PO maintient également les points ouverts O-5/O-6/O-9/O-10, V-3 NON APPROUVÉ et C7b non vérifié. Aucun résultat PASS ne peut être déduit du présent rapprochement.

## 6. Conclusion et action documentaire

P91 reste une source utile pour comprendre l'état observé le 25/11 et les risques des candidats de nettoyage. Il ne constitue ni une autorisation permanente ni un inventaire actuel. La décision A2 du 28/11 est une exception strictement circonscrite et ne permet pas de généraliser les opérations de nettoyage.

P92 constitue le référentiel documentaire courant pour la préparation STOCK, sous réserve de ses propres portes et d'une autorisation technique distincte. La présente réconciliation ne modifie aucun arbitrage métier, aucun statut de test et aucune autorisation.

**Aucune action système n'est demandée ou entreprise.** Le prochain contrôle utile est documentaire : vérifier que les prompts, rapports et index qui renvoient à P91/P92 reprennent la portée exacte de A2 et la séquence P92, sans annoncer de palier de nettoyage disponible ni de GO technique.

---
**Fin de l'audit v0.64.**
