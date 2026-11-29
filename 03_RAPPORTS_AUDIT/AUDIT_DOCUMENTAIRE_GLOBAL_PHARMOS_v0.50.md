# PHARM'OS — Audit documentaire global v0.50

**Date :** 29/11/2026  
**Périmètre :** approfondissement du contrôle des livrables retrouvés dans l'archive source ; versions successives du registre des points ouverts ; correction du manifeste de récupération.  
**Statut :** audit documentaire en lecture seule ; aucune validation technique, réglementaire ou fonctionnelle.

## 1. Conclusion exécutive

Le contrôle de l'archive utilisateur `PHARMOS_SOURCE_EXPORT_20261127(1).zip` confirme son intégrité et révèle une pièce supplémentaire importante : le registre des points ouverts existe aussi en version **v1.2.13 du 11/11/2026**, en plus de la version v1.2.1 initialement recherchée.

La v1.2.13 est une version ultérieure du même registre. Son en-tête indique que le correctif v1.2.13 est terminologique et qu'il ne modifie **aucune règle, décision, statut ni identifiant**. Elle conserve donc les compteurs historiques de 90 points, 89 ouverts et 1 fermé, et maintient ARB-03 ouvert.

Cette mention ARB-03 est désormais obsolète au regard de l'arbitrage PO du 27/11/2026 : D6, D37 et D44 ont été arbitrées selon l'option B, qui clôt l'arbitrage de périmètre INC-06. Le constat v0.48 est donc confirmé et renforcé par l'existence de la v1.2.13. Il faut conserver l'original historique sans le réécrire et maintenir l'écart visible jusqu'à une mise à jour documentaire contrôlée.

Le manifeste de récupération contenait également une faute de frappe dans le SHA-256 de l'archive. L'empreinte a été recalculée sur le fichier ZIP présent et la valeur exacte est rétablie dans le manifeste.

## 2. Contrôle de l'archive et des empreintes

Contrôles recalculés sur `PHARMOS_SOURCE_EXPORT_20261127(1).zip` :

| Contrôle | Résultat |
|---|---:|
| Taille | 47 582 269 octets |
| Entrées ZIP | 1 917 |
| Test ZIP | OK, aucune entrée corrompue |
| SHA-256 exact | `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef` |

Les cinq livrables v1.2.1 déjà recensés au manifeste ont été recalculés sur les octets extraits ; leurs tailles et empreintes individuelles correspondent aux valeurs consignées. La correction porte uniquement sur l'empreinte de l'archive dans le manifeste, pas sur les cinq empreintes de fichiers.

### 2.1 Version ultérieure du registre retrouvée

| Pièce | Taille | SHA-256 |
|---|---:|---|
| `REGISTRE_POINTS_OUVERTS_PHARMOS_v1.2.13.md` | 72 086 octets | `5bd149551ce4d4ba7cfa1bb485d74f0cf8e0257b414b81025d557b29d7e65313` |

La v1.2.13 indique explicitement :
- correction terminologique du 11/11/2026 ;
- aucun changement de règle, décision, statut ou identifiant ;
- totaux inchangés : 90 points, 89 ouverts, 1 fermé ;
- seul ARB-02 est indiqué fermé dans le registre historique ; les autres ARB restent ouverts dans cette version.

La v1.2.13 est donc une pièce historique plus récente que la v1.2.1, mais elle ne constitue pas un registre courant après les arbitrages PO des 27–28/11.

## 3. Écart ARB-03 / INC-06 confirmé

Le registre v1.2.13 maintient ARB-03 ouvert. La matrice PO D1–D86 v1.3.5 du 27/11 établit pourtant :
- D6, D37 et D44 : ARBITRÉES ;
- option B retenue ;
- périmètre v1 limité au remboursement par l'assuré et aux conventions privées ;
- aucune convention active par défaut ;
- tiers payant CNAM/mutuelles exclu de la v1 ;
- activation CNAM ultérieure conditionnée à une vérification officielle et à une validation PO distincte.

L'addendum INC-06 / option B et l'addendum de réconciliation PO v1.3.5 confirment la clôture de l'arbitrage du périmètre. La persistance d'ARB-03 comme « OUVERT » dans la v1.2.13 est donc une **obsolescence de statut dans une source historique**, non une décision PO concurrente.

**Traitement retenu :**
1. préserver la v1.2.13 sans modification ;
2. utiliser la matrice v1.3.5 et l'addendum PO du 27/11 pour l'état courant D6/D37/D44 ;
3. conserver le signalement ARB-03/INC-06 jusqu'à une révision documentaire formelle du registre ou de son successeur ;
4. ne pas fermer par déduction les autres ARB, R, PD ou PT : chaque point reste soumis à sa preuve ou à son arbitrage propre.

## 4. Hiérarchie et portée des sources

Pour les statuts courants, appliquer la hiérarchie déjà établie :
1. décisions PO et matrice D1–D86 v1.3.5 ;
2. addenda PO datés des 27–28/11/2026, dans leur périmètre explicite ;
3. documents P84/P86/P87/P88/P92 pour STOCK ;
4. conception et registres historiques v1.2.1 à v1.2.13, à titre de détail et de traçabilité historique ;
5. rapports d'audit, qui signalent les écarts sans créer ni modifier une décision PO.

La présence de la v1.2.13 ne rend pas les cinq fichiers v1.2.1 erronés ; elle montre qu'une version ultérieure du registre a été conservée dans la même archive. Elle ne prouve pas que toutes les pièces du dossier v1.2.1 disposent d'une version ultérieure équivalente.

## 5. Manifeste et publication

Le manifeste `01_CONCEPTION/MANIFESTE_RECUPERATION_LIVRABLES_V1_2_1_20261128.md` a été corrigé :
- SHA-256 de l'archive : faute de frappe supprimée ;
- ajout d'une note identifiant la v1.2.13 du registre, sa taille, son empreinte et son statut historique ;
- aucune empreinte individuelle des cinq livrables v1.2.1 n'a été modifiée.

**Publication individuelle :** les cinq livrables v1.2.1 et le registre v1.2.13 ne sont toujours pas déclarés copiés individuellement dans GitHub. Le présent audit et le manifeste n'en tiennent pas lieu. Toute publication ultérieure devra être vérifiée octet par octet contre les SHA-256 sources.

## 6. État de clôture

- Archive : intégrité ZIP et SHA-256 vérifiés.
- Cinq livrables v1.2.1 : tailles et SHA-256 individuels confirmés.
- Registre v1.2.13 : retrouvé, lu et empreinte confirmée.
- ARB-03 / INC-06 : écart historique confirmé ; état courant D6/D37/D44 arbitré par PO le 27/11.
- Autres points ARB/R/PD/PT : aucun statut fermé par inférence.
- Publication individuelle des sources : toujours en attente.
- PR-0 STOCK : NON VALIDÉ ; aucune modification technique, aucun test, build, migration, intervention DEMO/service, nettoyage ou réparation système.

---
**Fin de l'audit documentaire global v0.50.**
