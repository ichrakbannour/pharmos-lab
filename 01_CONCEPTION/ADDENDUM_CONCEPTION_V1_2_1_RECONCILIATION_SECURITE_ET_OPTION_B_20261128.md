# PHARM'OS — Addendum de réconciliation v1.2.1 : option B et contrats de sécurité

**Date :** 28/11/2026  
**Base :** `CONCEPTION_PHARMOS_v1.2.1.md` (conservée sans réécriture).  
**Références PO :** matrice D1–D86 v1.3.5 et arbitrage INC-06 option B du 27/11/2026.  
**Statut :** addendum documentaire de clarification ; ne vaut ni validation intégrale de la conception, ni autorisation de développement.

## 1. Objet

Le contrôle croisé du 28/11/2026 a relevé une ligne de la conception v1.2.1 qui n'a pas été actualisée après l'arbitrage PO INC-06. Le présent addendum corrige la lecture courante sans modifier le document source historique.

## 2. Correction de la ligne tiers payant du §9.3

La ligne actuelle du tableau §9.3 :

> Tiers payant : modèle complet livré, aucune convention active par défaut ; remboursement par l'assuré pendant une suspension | EXT04 D44, D56 | CD | [PROPOSÉ] ; conflit avec D6 / D37 (INC-06) ; [JURIDIQUE R23, R31]

est **historique et obsolète** sur le statut du conflit et le périmètre v1.

**Lecture courante obligatoire au 28/11/2026 :**

- D6, D37 et D44 sont **ARBITRÉES** conformément à la matrice PO v1.3.5 et à INC-06 option B.
- Le modèle complet est prévu, mais le périmètre v1 est limité au remboursement par l'assuré et aux conventions privées.
- Aucune convention ni aucun organisme payeur n'est actif par défaut.
- Le tiers payant CNAM et mutuelles est exclu de la v1 et reste désactivé.
- Toute activation CNAM ultérieure exige cumulativement la vérification des textes, conventions, avenants et modalités officielles applicables, puis une validation explicite et distincte du PO.
- D45–D58 restent proposées ; R23–R33 restent à instruire. L'arbitrage de périmètre ne vaut ni validation réglementaire, ni mise en service.

Les exemples comptables et scénarios de tiers payant conservés dans EXT04 sont des modèles documentaires/futurs et ne constituent pas une autorisation de parcours actif en v1.

## 3. Contrats transverses de sécurité : statut de conception

Les exigences ci-dessous sont présentes dans la conception v1.2.1. Elles doivent être traitées comme **exigences de réalisation à prouver**, et non comme fonctionnalités déjà validées.

### 3.1 Identité et gouvernance

- Super Admin APEX : compte plateforme distinct, pouvoirs limités à la gestion des accès et de l'instance ; aucune lecture ou modification des données métier d'une pharmacie par défaut.
- Administrateur de pharmacie : gouvernance locale de sa seule pharmacie.
- Identifiants d'administration propres à chaque pharmacie ; une identité ne peut agir dans plusieurs pharmacies sans désignation explicite dans chacune.
- Blocage, suppression ou expiration d'une licence ne supprime jamais automatiquement les données métier.

### 3.2 Autorisation

- Évaluation des droits côté serveur à chaque requête, à partir de la session authentifiée et du contexte pharmacie.
- Droits effectifs : rôle, réglages individuels, délégations actives, retraits, habilitations/qualifications, statut, périmètre, plafonds et éventuelle dérogation.
- Permissions de gouvernance évaluées depuis l'affectation explicite de gouvernance, jamais déduites d'un simple rôle.
- Les contrôles d'interface ne remplacent jamais les contrôles API ; les refus doivent être testés par appels directs.

### 3.3 Cloisonnement et routage

- Une base métier physiquement distincte par pharmacie (D3 arbitrée), en SaaS comme en On-Premises.
- Routage décidé côté serveur depuis la pharmacie de la session authentifiée ; jamais depuis un identifiant tenant librement fourni par le client.
- Refus si la pharmacie est inconnue, suspendue ou non autorisée.
- `tenant_id` conservé en défense en profondeur ; aucune requête métier ne doit traverser plusieurs bases de pharmacies.

### 3.4 Sauvegarde, restauration et mises à jour

- Sauvegarde indépendante par base, planifiée et manuelle, avec traçabilité.
- Restauration d'une pharmacie sans effet sur les autres bases ; intégrité et chaîne de hachage vérifiées.
- Migrations séparées par base, version suivie, sauvegarde préalable, reprise idempotente ; une base en échec reste fermée en écriture jusqu'à résolution.
- Mode On-Premises : sauvegardes locales, mises à jour contrôlées, fonctionnement sans dépendance permanente à APEX ; les connecteurs distants sont optionnels.

### 3.5 Sécurité d'exploitation

MFA TOTP pour les comptes d'administration, gestion des secrets hors frontend et journaux, protections CSRF/CSP, limitation de débit, journaux sensibles chaînés et contrôles d'immutabilité sont des exigences à vérifier. Les mécanismes précis et preuves techniques restent à produire.

## 4. Preuves exigées avant toute déclaration de conformité

| Domaine | Preuve minimale attendue | État actuel documentaire |
|---|---|---|
| Droits effectifs | Matrice permissions/acteurs + tests API directs positifs et négatifs | Exigence décrite ; preuve d'exécution non établie |
| Cloisonnement | Tests multi-pharmacies, tentatives de substitution tenant, accès croisés et isolation des fichiers | Exigence décrite ; preuve d'exécution non établie |
| Super Admin | Tests démontrant limites d'accès aux données métier et traçabilité des actions | Exigence décrite ; preuve d'exécution non établie |
| Sauvegarde/restauration | Sauvegarde réelle, restauration isolée, vérification intégrité, preuve de non-impact sur autre pharmacie | Exigence décrite ; preuve d'exécution non établie |
| Migrations | Essais multi-bases, reprise après échec, fermeture en écriture, sauvegarde préalable | Exigence décrite ; preuve d'exécution non établie |
| On-Premises | Installation autonome sans Internet, licences, sauvegarde locale, mise à jour et reprise | Mode exigé ; architecture technique et preuve non validées |
| MFA / secrets / journaux | Tests de récupération, rotation, stockage, non-exposition et immutabilité | Exigence décrite ; preuve d'exécution non établie |

## 5. Points non arbitrés / non autorisés

- ARB-01 (moteur de base) reste ouvert ; aucun choix SQLite/PostgreSQL n'est acté.
- D2 et D15 restent à réexaminer selon la matrice v1.3.5.
- Les modalités techniques des contrats ci-dessus restent soumises aux prototypes, tests et validations techniques identifiés dans la conception.
- Cet addendum n'autorise aucun développement, prototype, test, migration, build, déploiement, changement DEMO, intervention PM2/systemd ou réparation système.
- PR-0 STOCK reste NON VALIDÉ et la phase 2 SUSPENDUE.

## 6. Hiérarchie documentaire

En cas d'écart sur l'état courant :
1. décisions PO et matrice PO v1.3.5 pour les statuts/arbitrages ;
2. addenda PO datés pour les clarifications postérieures ;
3. présent addendum pour la lecture corrigée de la conception v1.2.1 ;
4. conception v1.2.1 et extensions pour le détail de conception, sous réserve de leurs statuts propres ;
5. rapports d'audit pour les constats et preuves, sans pouvoir modifier une décision PO.

Les documents sources et historiques restent conservés sans réécriture.

---
**Fin de l'addendum.**
