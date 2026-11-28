# PHARM'OS — Audit documentaire global v0.39

**Date :** 28/11/2026  
**Périmètre :** contrôle de cohérence postérieur à la décision PO de réconciliation P84/P86/P87/P88/P92, avec vérification des références TMPDIR.  
**Nature :** audit documentaire en lecture seule des sources ; correction de cohérence et de renvoi documentaire ; aucun contrôle technique exécuté.

## 1. Sources contrôlées

- `04_DECISIONS_PO/DECISION_PO_RECONCILIATION_P84_P86_P87_P88_P92_20261128.md`
- `07_SOURCES_ORIGINALES/EXPORT_SOURCES_AUDIT_PHARMOS_20261127/4_DECISIONS_STOCK_P82_P91/P88_RAPPORT_EXECUTION.md`
- `03_RAPPORTS_AUDIT/R0_COMPLEMENT_RESTAURATION_GIT_20261128.md`
- P86 §8.2 / PRQ-2, déjà cité dans la décision PO.

## 2. Constat TMPDIR — distinction des seuils

Le recoupement confirme trois éléments documentaires distincts :

1. **P86 §8.2 / PRQ-2 :** plafond de référence de 300 000 Ko.
2. **P88 §3 :** relevé du TMPDIR dédié avec plafond opérationnel de 150 000 Ko.
3. **P90-4, intégré au rapport d'exécution P88 :** watchdog configuré pour arrêter la séquence si TMPDIR dépasse 150 000 Ko.

Le complément R0 du 28/11, §7.2–7.3, rapporte ensuite une politique de préparation Genspark fondée sur 300 000 Ko. Ce relevé est conservé comme photographie historique de la politique alors appliquée ; il ne doit pas être confondu avec la limite opérationnelle plus stricte constatée dans P88/P90.

## 3. Correction de la décision PO

Deux incohérences rédactionnelles ont été corrigées dans `04_DECISIONS_PO/DECISION_PO_RECONCILIATION_P84_P86_P87_P88_P92_20261128.md` :

- §10 : le renvoi erroné à « P88 §6 » a été remplacé par « P90-4 (dans le rapport P88) », qui est la section portant effectivement le seuil watchdog de 150 000 Ko.
- §12, CD-15 : la mention « vérification source P88 encore requise » a été remplacée par la clôture du recoupement documentaire des sources, tout en maintenant explicitement la conformité du TMPDIR réel au statut NON VALIDÉE.

La décision PO de fond n'a pas été modifiée : P86 conserve 300 000 Ko comme plafond de référence documentaire ; 150 000 Ko est le plafond opérationnel conservateur à appliquer jusqu'à décision PO contraire. Aucun TMPDIR réel n'est validé par cette clarification.

## 4. État de validation et limites

- Recoupement documentaire des références P86/P88/P90 : **FAIT**.
- Correction rédactionnelle §10 et CD-15 : **PUBLIÉE**.
- TMPDIR réel (emplacement, permissions, persistance, espace disponible) : **NON VALIDÉ**.
- PR-0 : **NON VALIDÉE** ; aucune porte n'est franchie par cet audit.
- Baseline STOCK : **NON EXÉCUTÉE**.
- Phase 2 / PC-1 : **SUSPENDUE / NON EXÉCUTÉ**.
- Migration 0022 : **NON CRÉÉE**.
- Aucun code, test, build, base, DEMO, service, PM2/systemd, configuration ou fichier système modifié.

## 5. Conclusion

L'ambiguïté documentaire TMPDIR est maintenant levée sans réécriture des rapports historiques et sans modification des seuils de référence P86. Les rapports R0 et P88/P90 conservent leur date et leur contexte ; les futures préparations doivent appliquer la décision PO du 28/11 et retenir 150 000 Ko comme plafond opérationnel conservateur. La conformité effective de l'environnement reste à démontrer séparément.

---
**Fin de l'audit v0.39.**
