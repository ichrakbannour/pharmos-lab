# PHARM'OS — Architecture cible de cloisonnement des officines : recommandation technique (v1.0)

Date : 23/11/2026. Rédigé par l'équipe technique sous délégation du PO (P61). Données fictives. Aucun secret.
Étiquettes : [ÉTABLI] fait du dépôt ou d'un document antérieur · [TESTÉ] mesuré en P61 · [DÉCISION TECHNIQUE] prise par l'équipe, révisable · [RÉGLEMENTAIRE] à confirmer par un juriste · [HYPOTHÈSE] · [NT] non testé.

> Ce document ne modifie aucun document historique (ARB-01, CLARIF-D3, PROPOSITIONS P60 restent en l'état). PT-13 n'est pas exécuté.

## 1. Architecture de référence [DÉCISION TECHNIQUE]

**Une base par officine = un fichier SQLite par officine** (lecture « L1 » de D3), derrière le port `Database` (le noyau ne dépend pas du moteur). Même noyau en **On-Prem** (un poste) et en **SaaS** (plusieurs officines sur le même hôte, chacune dans son fichier). Un plan de contrôle séparé (`control.db`) ne contient que le registre des officines et leur état, jamais de données métier. Cela correspond à l'option ARB-01 **O4** (hybride par ports) avec **O1** (Node + SQLite fichier) comme socle ; D1 (O2) et PostgreSQL (O3) restent des adaptateurs possibles derrière le même port, **non retenus** pour la référence.

**Pourquoi** : un fichier par officine est la séparation la plus difficile à contourner par erreur — aucune requête ne « voit » deux officines à la fois. Elle fonctionne hors ligne, sans serveur de base à installer, et elle existe déjà et est testée. Une base partagée filtrée par identifiant est exclue par D3. Plusieurs bases dans un même serveur de base (L3) affaiblissent la frontière (droits du moteur) pour un gain d'exploitation **non mesuré**. Aucun serveur physique dédié n'est requis : plusieurs fichiers cohabitent sur un hôte.

## 2. Mécanismes par exigence

| Exigence | Mécanisme | Statut |
|---|---|---|
| Base distincte par officine | `<racine>/dbs/<ULID>.db`, chemin **dérivé** par le code, jamais fourni par l'appelant ; `assertRef` n'accepte qu'un ULID | [ÉTABLI] code + test V-7 (identifiant/chemin client refusé) |
| Aucune lecture croisée | `ATTACH` refusé ; une connexion = un fichier | [ÉTABLI] test V-7 (ATTACH) |
| Identité vérifiée | `meta.pharmacy_id` immuable, contrôlé à l'ouverture ; fichier échangé → ouverture refusée | [ÉTABLI] tests V-7 |
| Accès indépendants | routage par registre ; officine non active → ouverture refusée | [ÉTABLI] statut/ouverture ; **jeton par officine côté API en multi-officines réelles : [NT]** |
| Provisionnement sûr | provisionnement interrompu → « provisioning », non ouvrable, aucune base partielle exposée | [ÉTABLI] test V-7 |
| Sauvegarde indépendante | API de sauvegarde SQLite (cohérente à chaud), manifeste SHA-256, `verify-backup` | [TESTÉ] une officine (§4) |
| Restauration indépendante | cible absente/vide, vérification d'empreintes ; ne touche pas les autres fichiers (par construction) | [TESTÉ] une officine ; **à N officines : [NT]** |
| Hébergement partagé sans partage de données | un processus ouvre plusieurs fichiers ; aucune ressource de données commune | [ÉTABLI] test « 6 officines entrelacées » |
| On-Prem sans serveur dédié | moteur embarqué `node:sqlite`, 0 service de base | [ÉTABLI] |

## 3. Extensions décidées pour le SaaS (non construites)

1. **Cellule** [DÉCISION TECHNIQUE] : un nœud + un volume hébergent N officines (N plafonné par mesure future, CA-11) ; le plan de contrôle mémorise « officine → cellule ». On monte en charge en ajoutant des cellules.
2. **Chiffrement** : volume chiffré (hébergeur) + sauvegardes chiffrées par clé propre à l'officine [DÉCISION TECHNIQUE]. `node:sqlite` n'a pas de chiffrement de fichier natif : pas de promesse de chiffrement du fichier vivant [NT]. Gestion/séquestre des clés : [RÉGLEMENTAIRE].
3. **Cadence de sauvegarde** : ≈ 0,7 s pour 11 Mo (§4) rend une cadence de 15 min plausible pour des fichiers de cette taille [HYPOTHÈSE d'extrapolation, non mesurée pour d'autres tailles ni sous charge].
4. **Support éditeur** : aucun accès aux données par défaut ; accès tracé et temporaire [DÉCISION TECHNIQUE, sous réserve de l'avis juridique].
5. **Risque** : `node:sqlite` est expérimental (R-A d'ARB-01) ; mitigation = port `Database` + suite de conformité (93 tests) rejouée à chaque montée de version Node [ÉTABLI].

## 4. Mesure réelle (P61, `rt_timing.log`) [TESTÉ — une officine, 11 Mo, copie DEMO, hôte 2 Go / 2 cœurs]

6 répétitions sur copies jetables : restauration 0,68–0,80 s ; vérification de l'environnement 0,48–0,59 s ; sauvegarde 0,55–0,89 s ; vérification de la sauvegarde 0,49–0,72 s ; seconde restauration 0,60–0,71 s ; empreintes des `.db` **identiques** après restauration (6/6). Tailles : environnement 11 044 Ko, sauvegarde 11 048 Ko. **Ne se généralise pas** à d'autres volumes, au multi-officines ni à la charge.

## 5. Questions Q-D3-1 à 5, ARB-01, PT-13

| Point | Recommandation technique | Reste hors équipe technique |
|---|---|---|
| **Q-D3-1** (L3 admissible ?) | **Non retenu comme référence** ; référence = L1. L3 étudié seulement si une mesure (CA-11) montre que L1 n'est pas exploitable à l'échelle visée. | L1 est la lecture la plus stricte et satisfait toutes les lectures : rien à attendre pour avancer. |
| **Q-D3-2** (instance partagée ?) | **Sans objet pour la référence** : pas de processus de base partagé ; un processus applicatif ouvre plusieurs fichiers. | Confirmer formellement que « un processus applicatif, plusieurs fichiers » n'est pas une « instance partagée » au sens de D3 [DÉCISION PO]. |
| **Q-D3-3** (L4 dédié) | L4 = **mode On-Prem** (déjà supporté). Pas d'offre SaaS dédiée maintenant. | Offre commerciale dédiée, sur demande client. |
| **Q-D3-4** (A-JUR-01 avant ?) | Ne bloque ni L1/cellules ni les corrections UI ; bloque le **choix du pays/hébergeur SaaS** et du régime des clés. | Avis juridique (§6). |
| **Q-D3-5** (RTO/RPO) | Valeurs candidates : matrice CA-7. Mesure : RTO d'un fichier de 11 Mo ≈ 1–2 s ; la contrainte est organisationnelle (détection, procédure), pas moteur. | Perte maximale tolérée par les officines [DÉCISION PO] ; l'architecture permet 15 min comme 24 h. |
| **ARB-01** | **Recommandation : O4 avec O1 comme socle.** Registre non modifié (documents historiques) ; recommandation prête à consigner. | Consignation par le PO. |
| **PT-13** | **Non exécuté.** Utile pour mesurer l'échelle de L1/cellules (CA-6, CA-11) ; périmètre à réduire en conséquence [PROPOSITION]. | Autorisation distincte. |

## 6. Dossier A-JUR-01 — points précis à faire confirmer par un juriste

Le dossier de questions existe (`A-JUR-01_QUESTIONS_JURIDIQUES_PHARMOS_v1.0.md`). **Aucun juriste désigné, aucun avis** [ÉTABLI]. Points liés à l'architecture ci-dessus [RÉGLEMENTAIRE] :
1. Les données de vente/ordonnance sont-elles des « données de santé » ? Régime (autorisation/déclaration), autorité compétente.
2. Rôles : l'éditeur est-il sous-traitant en SaaS ? Quel rôle en On-Prem (support à distance) ?
3. Obligation de localisation en Tunisie des données **et des sauvegardes** ; conditions des transferts hors du pays → conditionne hébergeur et région.
4. Durées de conservation des registres et conciliation avec l'effacement (les sauvegardes contiennent des données à effacer).
5. Accès de l'éditeur aux données ; séquestre/gestion des clés par officine.
6. Notification d'incident (délai, destinataire) ; clauses de responsabilité.
7. Données réelles dans des copies de restauration/recette (règle actuelle : fictives uniquement).

Pièces à joindre : A-JUR-01, la présente recommandation (§1–§4), ARB-01, CLARIF-D3, un descriptif sans donnée de la politique de sauvegarde. Qui commande l'avis, budget, calendrier : [DÉCISION PO].

## 7. Ce qui peut avancer sans l'avis juridique

**Peut avancer** : corrections UI (livrées en copie) ; test local de restauration indépendante à N ≥ 10 officines fictives ; outil « sauvegarder/restaurer une officine parmi plusieurs » ; routage par cellule ; documentation d'installation On-Prem ; mesures de performance de L1.
**Doit attendre** : pays/hébergeur SaaS, politique de clés/séquestre, durées de conservation, offre dédiée.

*Fin du document — recommandation technique ; aucun avis juridique ; aucun test PT-13.*
