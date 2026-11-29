# RAPPORT P43.2 — TVA par produit, prix de vente, correction V1, constat PM2/DEMO — v1.0

Données fictives uniquement. Aucun secret, mot de passe ou PIN dans ce rapport.
Statut de la mission : **PARTIELLE**. Le serveur (TVA, prix, droits, migration) et la correction responsive V1 sont réalisés et testés. L'affichage du taux et de l'origine du prix dans les interfaces V1/V3 n'est **pas** réalisé (voir « Limites restantes »).

## 1. Fonctionnalités réellement implémentées

### 1.1 TVA par produit (décision PO) — serveur
- [ÉTABLI] Taux enregistré individuellement par produit (table `product_vat_rates`, en points de base, 0 à 10 000).
- [ÉTABLI] 7 % par défaut (`DEFAUT_PO`) pour les fiches de type `MEDICAMENT` et `PARAPHARMACIE`, à la création de la fiche et au changement de type. Un taux existant n'est jamais écrasé.
- [ÉTABLI] Produits existants : la migration pose 7 % uniquement pour ces deux types, sans taux déjà renseigné. Aucune règle automatique pour les autres familles : leur vente est refusée (`sales.vat_missing`) tant que l'ADMIN n'a pas saisi un taux.
- [ÉTABLI] Seul l'ADMIN-PHARMACIEN titulaire consulte et modifie le taux. Droit de gouvernance `sale.vat.manage`, non délégable. Un collaborateur reçoit `rights.governance_required` (HTTP 403), même avec `sale.price.manage`, `tax.manage` ou `sale.correct`.
- [ÉTABLI] Contrôle à trois niveaux : service, route HTTP (`GET` et `PUT /sales/vat/:pid`) et base de données. Un taux MANUEL posé par un non-administrateur est refusé par un déclencheur SQL (`sales.vat_admin_only`).
- [ÉTABLI] Historique immuable (`product_vat_history`) : valeur précédente, nouvelle valeur, origine, date, acteur. Audit chaîné `sales.vat_changed`. Concurrence optimiste (`expectedVersion`), confirmation obligatoire.
- [ÉTABLI] Le taux est figé dans la ligne de vente (`sale_lines`). Calcul serveur au millime (demi-supérieur). Un déclencheur impose que le taux de la ligne soit celui de la fiche au moment de la vente.
- [ÉTABLI] Le taux n'est exposé (recherche, chiffrage) qu'à l'ADMIN. Le code de catégorie technique `TVA_PRODUIT` n'est jamais exposé.
- [ÉTABLI] Aucun autre taux n'est inventé. 7 % est la seule valeur par défaut. Le taux 0 ou 19 % n'existe que s'il est saisi par l'ADMIN.

### 1.2 Prix (arbitrage Q-V3) — serveur
- [ÉTABLI] Priorité appliquée par la recherche, le chiffrage, la vente : 1) prix public enregistré, 2) prix de référence (catalogue de référence adopté, prix public TTC contrôlé `OK`), 3) saisie manuelle.
- [ÉTABLI] Saisie manuelle : droit `sale.price.manage` vérifié côté serveur, y compris en appel direct. Refusée si un prix de rang supérieur existe (`sales.manual_price_not_applicable`). Refusée pour les réservations.
- [ÉTABLI] Traçabilité : chaque vente au prix de référence ou manuel crée un instantané dans `sales_prices` (colonne `origin` PUBLIC / REFERENCE / MANUAL, acteur, note explicite).
- [ÉTABLI] La recherche indique l'origine du prix (`priceOrigin`) et si la saisie manuelle est permise (`manualPriceAllowed`).

### 1.3 Responsive V1 — barre supérieure
- [ÉTABLI] Cause mesurée (Chromium, avant correction) : de 761 à 800 px, la barre supérieure débordait (largeur de page 805 px pour une fenêtre de 761 à 800 px ; menu profil de 587 à 802 px, hors fenêtre) car les commandes (`.top-actions`) ne rétrécissaient pas et la recherche gardait sa largeur.
- [ÉTABLI] Correction CSS (`ui/public/on-premise/css/layout.css`) : la recherche rétrécit (`min-width: 0`), `.top-actions` ne se comprime plus, et de 761 à 900 px le raccourci « Ctrl K » est masqué. Langue, thème et lecture confortable restent accessibles dans le menu du profil (mêmes commandes, aucune fonction retirée).
- [ÉTABLI] Mesures après correction (largeur de page = largeur de fenêtre, aucun élément débordant, menu profil entièrement visible) : 320, 375, 414, 600, 720, 759, 760, 761, 767, **768**, **800**, 900, 1024, 1180, 1181, 1366 px.

## 2. Fichiers et migrations

Migration additive créée : `pharmos/migrations/pharmacy/0017_tva_par_produit.sql`.
- Crée `product_vat_rates`, `product_vat_history`, leurs déclencheurs, et la catégorie technique inactive `TVA_PRODUIT`.
- Ajoute la colonne `sales_prices.origin` (défaut `PUBLIC`) et l'index `sales_prices_current_idx`.
- Remplace le déclencheur `sale_lines_tax_validated` par `sale_lines_vat_product`. Les ventes existantes ne sont pas touchées (déclencheurs d'INSERT uniquement).
- Aucune « down » (cohérent avec le dépôt).

Code modifié :
- `src/governance/catalog.ts` : droit `sale.vat.manage`.
- `src/sales/plan.ts` et `src/sales/service.ts` : priorité de prix, taux par produit, `getVat` / `setVat`, droits, instantanés.
- `src/entry/salesRoutes.ts` : routes `GET` / `PUT /vat/:pid`.
- `src/entry/demoMigrate.ts` : déclaration de la colonne `sales_prices.origin` (garde-fou P32-T3).
- `ui/public/on-premise/css/layout.css` : correction responsive.
- `ui/saas-src/src/lib/collabStrings.js` et `ui/public/on-premise/js/collab-i18n.js` (régénéré) : libellé du droit `sale.vat.manage`.

Tests créés ou adaptés :
- Créé : `tests/p43/tva_p432.test.ts` (15 tests).
- Adaptés : `tests/p43/ventes_p43.test.ts`, `ventes_http.test.ts`, `tests/ui5/collab_http.test.ts` (37 droits).
- Adaptés pour 0017 (nombre de migrations et listes de tables) : `tests/unit/platform.test.ts`, `tests/lot1b/schema_parite.test.ts`, `tests/demo/migration_0007.test.ts`, `tests/p33/*` (inventory, migrate, interrupt, hotjournal, diag_rd1), `tests/p33b/*` (concurrency, gate_unit, interrupt, orchestrator, startup), `tests/p34/release_unverified.test.ts`.

Interprétation à signaler : le terme « paramédical » n'existe pas dans le dépôt. Il est interprété comme le type `PARAPHARMACIE`. [DÉCISION PO à confirmer si un autre périmètre est visé.]

## 3. Tests et résultats

| Lot | Résultat |
|---|---|
| `tests/p43/*.test.ts` (Ventes, avant ajout du nouveau fichier) | 27 / 27 |
| `tests/p43/tva_p432.test.ts` (nouveau) | 15 / 15 (mémoire et fichier) |
| Migrations, flotte, démarrage, schéma, DEMO jetable (`lot1b`, `p33`, `p33b`, `p34/release_unverified`, `demo/migration_0007`) | 84 / 84 |
| Suite complète (avant 3 corrections) | 975 / 968 / 7 échecs (4 connus + 3 nouveaux corrigés) — voir §3.2 |
| Revérification ciblée après corrections (`p32`, `ui5`) | 11 / 11 et 19 / 19 |

### 3.1 Couvert par `tva_p432.test.ts`
- Défaut 7 % pour médicament et parapharmacie ; aucun taux pour un accessoire.
- Droits : collaborateur refusé en lecture et en écriture, même avec `sale.price.manage`, `tax.manage`, `sale.correct`, `catalog.product.update`. Le collaborateur ne voit jamais le taux. Appels SQL directs refusés (insertion et modification manuelles par un non-administrateur, suppression, modification de l'historique).
- Modification par l'ADMIN : version, historique (précédent, nouveau, date, acteur), refus des doublons, des conflits de version et des valeurs invalides, audit.
- Taux figé : une modification de fiche ne change ni les anciennes ventes ni leurs montants ; la nouvelle vente utilise le nouveau taux.
- Parcours de vente à 7 % : chiffrage serveur au millime, stock, code technique non exposé.
- Prix Q-V3 : référence, puis public, puis manuel ; refus du manuel si un prix existe ; droit vérifié en appel direct ; instantanés tracés ; réservation sans prix manuel.
- Isolation entre pharmacies.
- Migration 0017 sur base jetable à 0016 : intégrité OK, 0 violation de clé étrangère. Seul `sale_lines_tax_validated` est supprimé et seule `sales_prices` est modifiée (colonne additive). 7 % uniquement pour médicament et parapharmacie, 2 lignes d'historique, rejouable, sans doublon ni écrasement.

### 3.2 Suite complète
Référence P43.1 : 960 tests, 956 réussis, 4 échecs préexistants (V-10 n°48, 1-B.3 n°287, `[d1-local] 19`, `[d1-local] 20`).

Exécution P43.2 (log hors dépôt `/home/user/work/p432/full3.txt`) : **975 tests, 968 réussis, 7 échecs, 0 annulé, 0 ignoré** (durée 2 543 s).
- 4 échecs **connus et préexistants**, inchangés : V-10 n°48, 1-B.3 n°287, `[d1-local] 19` n°804, `[d1-local] 20` n°805.
- 3 échecs **nouveaux, causés par P43.2**, corrigés après cette exécution :
  - n°559 `P32-T3 C1` : la colonne ajoutée `sales_prices.origin` n'était pas déclarée dans `ADDED_COLUMNS` (`src/entry/demoMigrate.ts`). Déclarée (`sales_prices: { origin: '0017' }`).
  - n°926 `UI5 cat. 14` : libellé collaborateur manquant pour `sale.vat.manage`. Ajouté (FR/EN/AR) dans `ui/saas-src/src/lib/collabStrings.js` ; fichier V1 `collab-i18n.js` régénéré par `tools/gen_collab_i18n.cjs` (3 lignes ajoutées).
  - n°918 `UI5 liste enrichie` : le nombre de droits passe de 36 à 37 (nouveau droit `sale.vat.manage`). Attente du test actualisée.
- Revérification **ciblée** après correction : `tests/p32/*` 11/11 ; `tests/ui5/*` 19/19.
- **La suite complète n'a pas été relancée après ces trois corrections.** Résultat attendu : 4 échecs connus seulement. C'est une déduction, pas une mesure. À confirmer par une relance complète (environ 42 minutes).

## 4. Limites restantes (non réalisé)
- [ÉCART] **Interface V1 et V3 : le taux n'est pas encore affiché dans la fiche produit ni dans les informations utiles du comptoir.** L'exigence PO « taux affiché clairement » est donc couverte côté API (`getVat`, `taxRateBp` pour l'ADMIN) mais pas côté écran. Il reste à faire : bloc « TVA » dans la fiche produit (ADMIN seul, avec historique et modification) ; taux et origine du prix au comptoir ; saisie manuelle ; libellés FR/AR/EN des nouveaux codes d'erreur (`sales.vat_missing`, `sales.manual_price_not_applicable`, `sales.vat_version_conflict`, `sales.vat_unchanged`, `sales.vat_admin_only`).
- [ÉCART] Les écrans actuels référencent encore `taxCategoryCode` (désormais `null`) : le détail et le justificatif affichent un champ vide pour la catégorie. Aucun calcul n'est affecté.
- [CORRIGÉ en P43.2-B] Le bundle V3 a été reconstruit (`index-DqfxLXMn.js` / `index-DyrpiWg0.css`, ancien `index-C2mDF-Dv.js` remplacé). Voir §P43.2-B.
- [ÉCART] Responsive V3 non examiné dans cette mission. Seul V1 a été corrigé et mesuré.
- [ÉCART] Tests navigateur V1/V3 de la TVA et de la vente à 7 % non faits. Seul le responsive V1 a été mesuré en navigateur. Les largeurs 767, 768, 800 px et mobiles (320, 375, 414) sont mesurées sur la barre supérieure ; les autres pages n'ont pas été remesurées après correction.
- [ÉCART] Typecheck non fait (`tsc` indisponible) ; contrôle de syntaxe `node --check` et exécution TypeScript native uniquement.
- La migration 0017 n'a été appliquée qu'à des bases jetables. Elle n'a été appliquée ni à la DEMO ni à une base réelle. Son application reste à décider et à planifier.

## 5. Constat PM2 / DEMO (lecture seule)
- [ÉTABLI] Le démon PM2 (PID 4493 relevé en P43.1) n'est plus présent. Aucun auto-démarrage n'est configuré.
- [HYPOTHÈSE] Cause probable : redémarrage de la machine le 20/11 à 21:35. Non vérifiée davantage.
- [ÉTABLI] Les fichiers de la DEMO sont intacts : contrôle de statut (chemin et taille des 6 fichiers) identique au relevé de P43.2 (contrôle de statut, pas de contenu).
- Aucune commande PM2 lancée, aucun service DEMO démarré, arrêté ou redémarré, aucune modification de la DEMO. **Une intervention humaine est nécessaire pour rétablir la DEMO (relance du service) ; elle n'a pas été tentée.**

## 6. Préservation
- `lot0a` : aucune différence. 0 tag. Sauvegardes : 7 dans `/home/user/.pharmos-private/backups` et 2 copies P34, inchangées.
- Aucun déploiement, aucune migration DEMO ou réelle, aucun commit, push ou tag manuel.
- Serveur jetable (mémoire, comptes fictifs) arrêté par PID : 0 processus résiduel.

## 7. Dernier auto-backup Genspark
Dernier auto-backup constaté : `17147f9 genspark auto-backup` (antérieur à une partie des modifications de P43.2). Les modifications de P43.2 sont **non commitées** jusqu'au prochain auto-backup ; en cas d'interruption, elles ne sont pas encore sauvegardées dans l'historique git.


## P43.2-B — Finalisation des interfaces TVA et prix V1/V3 (continuation)

### Réalisé (code)
- **Fiche produit V1 et V3** : bloc TVA pour MEDICAMENT et PARAPHARMACIE uniquement. ADMIN-PHARMACIEN : taux, origine (défaut 7 % / manuel), version, historique, modification avec confirmation. Collaborateur : mention neutre « réservé », aucun bouton d'édition, aucun taux. Le serveur reste décideur (`sale.vat.manage`).
- **Comptoir V1 et V3** : pastille d'origine du prix (public / référence / manuel), taux affiché seulement si le serveur le fournit, champ de prix manuel seulement si `manualPriceAllowed`, pastille « saisie manuelle ».
- **Serveur** : seul ajout, en lecture, de `priceOrigin` dans `getSale`. Aucune règle métier modifiée.
- **i18n FR/EN/AR** : les 5 codes `sales.vat_missing`, `sales.manual_price_not_applicable`, `sales.vat_version_conflict`, `sales.vat_unchanged`, `sales.vat_admin_only` + libellés nouveaux (203 clés V1 régénérées).
- **Catégorie de taxe nulle** : libellé neutre, plus de « null », aucune catégorie ni taux inventé, aucune donnée modifiée (panier, historique, justificatif, fiche vente V1 et V3).
- **Bundle V3 reconstruit** : `index-DqfxLXMn.js` (775,86 kB), `index-DyrpiWg0.css` (133,93 kB) ; anciens fichiers supprimés ; `vite build` réussi.
- **Fichiers** : `src/sales/service.ts` ; V1 `sales.js`, `catalogue.js`, `sales-i18n.js`, `sales.css` ; V3 `salesStrings.js`, `salesApi.js`, `catalogApi.js`, `salesReceipt.js`, `CatalogForms.jsx`, `Medicaments.jsx`, `SalesPos.jsx`, `SalesHistory.jsx`, `styles/sales.css`, `public/saas/index.html` + bundle.

### Tests mesurés
- `node --check` OK sur `sales.js`, `catalogue.js`, `sales-i18n.js`.
- Ciblés `tests/p43/*`, `tests/ui5/*`, `tests/p32/*` : 72 réussis, 0 échec.
- Pas de `tsc` : pas de contrôle de types TypeScript.

### Tests navigateur P43.2-B (Playwright + Chromium, serveur jetable en mémoire, données fictives)
Jeu de test : 2 produits PARAPHARMACIE (un avec prix public 5,350, un sans prix), 2 médicaments adoptés depuis la référence synthétique (un avec prix public 10,700, un au prix de référence 1,605). Aucun taux saisi à l'amorçage : le 7 % est la valeur par défaut serveur. Comptes : ADMIN titulaire, `sami.collab` (droit `sale.create`), `lina.collab` (`sale.create` + `sale.price.manage`).

**Résultats mesurés : V1 = 37 contrôles OK / 0 KO ; V3 = 42 contrôles OK / 0 KO** (sorties `/home/user/work/p432b/v1_resultats.txt` et `v3_resultats.txt`, captures `v1_*.png` / `v3_*.png`).
- **Fiches produit V1 et V3** : ADMIN voit le bloc TVA (7,00 %, « taux par défaut enregistré », version, historique) sur un produit PARAPHARMACIE et sur un MEDICAMENT ; bouton de modification présent ; formulaire inactif sans confirmation et si le taux est inchangé ; modification 7 → 19 % puis retour à 7 % ; historique à 3 lignes (défaut + 2 modifications). Collaborateur : bloc « réservé à l'ADMIN-PHARMACIEN titulaire », aucun bouton, aucun taux dans le DOM.
- **Comptoir, vente à 7 %** (V1 et V3) : panier de 3 lignes, taux 700 pb affiché pour l'ADMIN, totaux TTC 17,655 / HT 16,500 / TVA 1,155 (prix TTC non majorés), vente validée, justificatif avec « 7,00 % » et sans « null ».
- **Origine du prix, 3 cas** : PUBLIC, REFERENCE et MANUAL constatés dans le panier (V1 et V3). Saisie manuelle (4,280 TTC) possible avec `lina.collab` seulement ; vente manuelle validée, taux serveur 7 % appliqué à la ligne.
- **Droits** : `sami.collab` (sans `sale.price.manage`) ne voit ni « saisie manuelle possible » ni champ de prix, et l'ajout du produit sans prix est bloqué. Collaborateurs : aucun taux chiffré dans les résultats ni le panier ; libellé neutre « Taux de la fiche produit ».
- **Colonne catégorie fiscale** : jamais « null » (panier, justificatif, fiche de vente, V1 et V3).
- **i18n FR/EN/AR** : les 5 codes `sales.vat_missing`, `sales.manual_price_not_applicable`, `sales.vat_version_conflict`, `sales.vat_unchanged`, `sales.vat_admin_only` ont une traduction FR, EN et AR (contrôle par script) et sont branchés en V1 et V3. Aucune clé brute affichée en FR, EN, AR ; pastille d'origine traduite (« Prix public » / « Public price » / « السعر العمومي »).
- **RTL arabe** : `dir="rtl"` constaté en V1 et V3 ; bloc TVA de la fiche produit en direction RTL (V3, 375 px).
- **Responsive** : aucun débordement horizontal aux 16 largeurs (320, 375, 414, 600, 720, 759, 760, 761, 767, 768, 800, 900, 1024, 1180, 1181, 1366), pour le comptoir (FR et AR) et la fiche produit (FR et AR) en V1 et V3.
- **Défaut trouvé et corrigé** : en V1 arabe, l'écran Ventes dépassait de 3 px à 320 et 375 px (champ de recherche). Correctif CSS minimal ajouté à `on-premise/css/sales.css` (`#sv-search-card .field, .input { min-width:0; max-width:100% }`) ; re-test OK.
- **Limites** : la fiche produit d'un type hors MEDICAMENT/PARAPHARMACIE (absence de bloc) n'a pas été testée en navigateur (aucun produit de ce type dans le jeu) ; les erreurs `sales.vat_version_conflict` et `sales.vat_admin_only` n'ont pas été provoquées en navigateur (vérifiées seulement côté traduction et câblage) ; capture d'écran non relue visuellement une à une.
- **Adaptation de test** : les scripts d'amorçage ont dû accorder `sale.read` et `catalog.read` aux collaborateurs (sans ces droits, l'écran Ventes ou la fiche produit est refusé par le serveur, comportement attendu).

### Suite complète et clôture P43.2-B
- **Suite complète** (`tests/**/*.test.ts`, concurrence 1, lancée après toutes les modifications, y compris le correctif CSS) : **975 tests, 971 réussis, 4 échecs, 0 annulé, 0 ignoré**, durée 2 586 s (≈ 43 min). Sortie : `/home/user/work/p432b/full.txt`.
- **Les 4 échecs sont ceux déjà connus, par leur intitulé** : V-10, 1-B.3, `[d1-local] 19`, `[d1-local] 20`. Aucun nouvel échec. Les 3 échecs corrigés auparavant restent réussis. **Ces 4 échecs ne sont pas déclarés résolus** : aucune preuve nouvelle sur leur cause n'a été produite, ils sont seulement inchangés.
- **Ciblés rejoués après le dernier changement** `tests/p43/*`, `tests/ui5/*`, `tests/p32/*` : 72 réussis, 0 échec.
- **Contrôles statiques** : `node --check` OK sur tous les `ui/public/on-premise/js/*.js` ; `vite build` V3 réussi ; pas de `tsc` (types TypeScript non vérifiés) ; ESLint V3 non lancé.
- **Bundle V3 livré** : `index-DqfxLXMn.js` / `index-DyrpiWg0.css`. Les tests navigateur V3 ont été faits sur ce bundle.
- **Préservation constatée** : 0 migration 0017 touchée sur DEMO ou base réelle (la migration `0017_tva_par_produit.sql` existe dans le dépôt depuis P43.2, appliquée seulement aux bases jetables de test), 0 tag, `lot0a` inchangé, 7 sauvegardes et 2 copies présentes, DEMO : statut identique à la référence de clôture (contrôle de statut, pas de contenu), aucune commande PM2, aucun déploiement, serveur jetable arrêté par PID (aucun processus résiduel, port 8799 fermé). Dernier commit : sauvegarde automatique Genspark `82ef778` (pas de commit manuel).
