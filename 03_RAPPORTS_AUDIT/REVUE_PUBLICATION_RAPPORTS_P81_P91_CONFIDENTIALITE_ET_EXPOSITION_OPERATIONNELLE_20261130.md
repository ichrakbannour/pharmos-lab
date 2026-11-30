# PHARM'OS — Revue de publication P81–P91 : confidentialité et exposition opérationnelle

**Date :** 30/11/2026  
**Périmètre :** registre P81, rapports P82–P88, diagnostic P89 et préparation P91 présents dans le dépôt.  
**Méthode :** lecture des fichiers source versionnés, recherche ciblée de secrets et revue manuelle des passages exposant l'environnement.  
**Nature :** audit documentaire en lecture seule. Aucun accès à l'hôte PHARM'OS, aucun fichier de codes ou secret ouvert, aucune action sur un résidu.

## 1. Conclusion exécutive

- **Aucun mot de passe, jeton d'accès, clé privée, cookie d'authentification ou valeur d'identifiant secret n'a été trouvé dans les rapports P82–P89/P91 consultés.** Cette conclusion est limitée aux textes effectivement relus ; elle ne certifie pas le contenu des fichiers que les rapports disent eux-mêmes ne pas avoir ouverts.
- Les documents ne sont toutefois **pas adaptés à une publication brute dans un dépôt public** : P88–P91 exposent des chemins locaux, des noms de fichiers temporaires, des métriques détaillées de l'hôte, des PID/services, des empreintes partielles ou complètes et des éléments d'inventaire de sauvegardes.
- Le résidu P90 contenant `codes.json` demeure un sujet distinct : son contenu n'a pas été lu dans P88/P91 et n'a pas été inspecté dans cette mission. Il est impossible d'affirmer qu'il contient ou ne contient pas un secret.
- **Aucune fuite de secret avérée n'est établie par cette revue.** Le risque confirmé est l'exposition d'informations opérationnelles et de chemins privés, non la compromission d'identifiants.

## 2. Classification par document

| Document | Résultat de lecture | Exposition observée | Classe de publication |
|---|---|---|---|
| P81 registre PO STOCK | Décisions métier et limites d'autorisation ; pas de secret repéré | Peu d'éléments d'environnement ; contenu métier détaillé | **Modérée** — publier seulement si le PO assume la visibilité des décisions métier |
| P82 rapport d'exécution | Mission documentaire, pas de test/migration/DEMO ; recherche de secrets déclarée négative | Chemins de travail, noms de fichiers et inventaire de contrôles internes | **Modérée** — version expurgée recommandée |
| P83 rapport d'exécution | Enregistrement documentaire des décisions ; aucune lecture de fichier de codes/secrets déclarée | Chemins locaux et détails de contrôles internes | **Modérée** — version expurgée recommandée |
| P84 rapport d'exécution | Étude documentaire ; 167 scénarios de tests spécifiés, non exécutés | Noms de répertoires privés, chemins et références à des fichiers non ouverts | **Modérée** — version expurgée recommandée |
| P85 rapport d'exécution | Mission documentaire arrêtée ; aucun code/test/migration | Chemins de travail et inventaires de fichiers de preuve | **Modérée** — version expurgée recommandée |
| P86 rapport d'exécution | Mission documentaire ; contrôles en lecture seule décrits | Chemins locaux, commandes et détails de l'environnement / processus | **Élevée** — expurger avant toute publication brute |
| P87 rapport d'exécution | Enregistrement des arbitrages PO ; aucune action technique | Chemins locaux et état de l'environnement, moins détaillé que P88/P89 | **Modérée** — expurger les éléments locaux |
| P88/P90 rapport consolidé | Préflight bloqué ; 1 test commencé, 0 terminé, aucun verdict ; aucune migration 0022 ; G6 non proposée | Chemins exacts sous `/home/user/work`, TMPDIR et nom du résidu, PID DEMO et PM2, seuils et mesures mémoire/disque, nom du premier fichier de test, état Git et détails de sauvegarde | **Très élevée** — ne pas publier brut |
| P89 diagnostic mémoire | Lecture seule ; aucune action corrective ; cause des variations non identifiée | Noyau, CPU/RAM, absence de swap, PID, processus, OOM score, chemins et tailles des archives, arborescence tmpfs, noms d'archives, empreintes et état de sauvegardes | **Très élevée** — ne pas publier brut |
| P91 préparation Option B | Aucun palier exécuté ; aucun fichier supprimé/déplacé ; `codes.json` non lu, non haché et non déplacé | Chemins exacts du résidu, inventaire de 21 fichiers/17 dossiers, noms et tailles d'archives, empreintes, état des copies de sauvegarde, chemins privés, détails de stockage externe | **Très élevée** — ne pas publier brut |

## 3. Expositions concrètes à réduire

### 3.1 Chemins et noms de fichiers internes
Les rapports P82–P91 contiennent des chemins absolus de l'environnement de travail, des noms de répertoires temporaires, des noms de scripts de surveillance et des noms de fichiers d'archives. P88/P90 et P91 donnent notamment le chemin du résidu temporaire et le nom `codes.json`. Ces informations facilitent la cartographie de l'environnement et ne sont pas nécessaires à une synthèse publique.

### 3.2 Empreintes et inventaires de sauvegardes
P89/P91 publient des empreintes de packs/archives, des tailles exactes, des dates, des emplacements de copies et des conclusions sur les copies durables. Une empreinte SHA-256 n'est pas un secret d'authentification en soi, mais son association à des noms, emplacements et états de sauvegarde expose la topologie de conservation et peut faciliter le ciblage d'archives.

### 3.3 Ressources, processus et disponibilité
P88/P89/P91 détaillent la mémoire disponible, la taille et l'occupation du tmpfs, l'espace disque, les PID de processus, les noms de services, l'OOM score et les seuils de surveillance. Ces données sont historiques (25/11/2026) et ne décrivent pas l'état actuel ; elles restent néanmoins des renseignements opérationnels à ne pas diffuser en détail.

### 3.4 Codes et secrets non inspectés
Les rapports précisent explicitement que certains fichiers de codes n'ont pas été ouverts. Cette revue respecte cette limite : aucun fichier de codes n'a été récupéré, ouvert, copié, haché ou déplacé. La présence d'un nom `codes.json` n'établit pas son contenu. Le résidu n'est ni un secret confirmé, ni un fichier déclaré sain.

## 4. Recommandations de publication

1. **Conserver les originaux dans un espace privé contrôlé** pour préserver la chaîne de preuve, les empreintes et la traçabilité.
2. Pour le dépôt public, publier uniquement des **copies expurgées**, avec une nouvelle désignation explicite `PUBLIC-REDACTED`, sans chemins absolus, PID, noms de résidus, identifiants de sauvegarde, empreintes complètes, noms d'archives internes ni détails précis de l'hôte.
3. Préserver les faits nécessaires à la gouvernance : statut exact de P88/P90, nombre de tests commencés/terminés, absence de verdict, migration 0022 non créée, G6 non proposée/non promue, paliers P91 non exécutés, résidu non inspecté et aucune intervention sur DEMO.
4. Ajouter aux copies publiques une mention « synthèse expurgée — l'original probant est conservé hors dépôt public », sans exposer l'emplacement privé de cet original.
5. Avant toute suppression ou réécriture des originaux déjà présents dans le dépôt public, faire valider par le PO une opération de retrait contrôlée et vérifier la politique de conservation/historique Git. La simple suppression d'un fichier dans un commit ne retire pas nécessairement son contenu de l'historique public.
6. Si un secret réel est ultérieurement découvert, le traiter comme un incident distinct : révocation/rotation par le propriétaire du secret, puis assainissement de l'historique selon procédure autorisée. Aucun secret réel n'a été identifié ici ; aucune rotation n'est recommandée sur la seule base de ce rapport.

## 5. Limites et non-actions

- Revue textuelle des rapports P81–P88, P89 et P91 versionnés dans le dépôt ; pas d'inspection des archives binaires ou fichiers locaux décrits dans ces rapports.
- Aucun accès au serveur, à la DEMO, au dossier privé, au contenu de `codes.json` ou aux archives P76/P77/P78.
- Aucun nettoyage, déplacement, suppression, copie, hachage ou modification d'un résidu.
- Aucun changement de code, test, build, migration, service, PM2, systemd ou déploiement.
- Aucun incident de fuite de secret, aucune compromission et aucun statut PO/R/GO ne sont déclarés ou modifiés.

## 6. Décision documentaire proposée au PO

**Proposition :** maintenir les originaux comme pièces de preuve sous conservation privée et remplacer leur exposition publique par des copies expurgées, après accord PO sur le retrait contrôlé des fichiers déjà présents dans l'historique public. Cette revue ne réalise pas ce retrait et ne présume pas l'autorisation de modifier l'historique du dépôt.

**Conclusion :** la revue n'a pas trouvé de secret d'authentification dans les textes consultés, mais confirme une exposition opérationnelle trop détaillée dans P88–P91 pour une publication brute. La priorité est la réduction de cette exposition sans détruire la chaîne de preuve.
