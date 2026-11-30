# PHARM'OS — Manifeste des rapports d'exécution de l'archive et revue de confidentialité

**Date :** 30/11/2026  
**Archive source :** `PHARMOS_SOURCE_EXPORT_20261127(1).zip`  
**SHA-256 archive :** `9efbd14b4449d11a08b8ddd87efb170496c3275800763a96b6959b6cdea4c3ef`  
**Périmètre :** rapports P66 à P88 présents dans l'archive (liste non continue), P81-DOC et dossier de support P78.

## 1. Objet

Inventorier les rapports retrouvés dans l'archive et prévenir leur publication brute dans un dépôt public avant revue. Les rapports d'exécution contiennent des informations opérationnelles potentiellement sensibles : chemins locaux, adresses IP, références à des mots de passe ou mécanismes d'accès, détails d'exploitation DEMO, variables d'environnement et empreintes de jetons.

Le contrôle ci-dessous est un **triage automatisé de confidentialité**, pas une preuve qu'un secret actif est présent ni qu'une fuite s'est produite. Les correspondances peuvent être des noms de variables, des exemples, des valeurs masquées ou des descriptions de procédures. Chaque fichier doit être relu manuellement avant toute publication.

## 2. Inventaire et empreintes des fichiers originaux

Empreintes calculées sur les octets originaux extraits de l'archive. Les dates correspondent aux horodatages internes ZIP.

| Fichier | Date archive | Taille (octets) | SHA-256 |
|---|---|---:|---|
| `P66_RAPPORT_EXECUTION.md` | 23/11/2026 | 6 435 | `4d093cae54baa3ab1674fb960ee9099918e51adf163bb66d912fd785c256f9c5` |
| `P69_RAPPORT_EXECUTION.md` | 24/11/2026 | 9 069 | `de572c44864a81bed8fe5f7fa0b8009b1c90a9aa5c4a723a7e6277bc30f4215b` |
| `P70_RAPPORT_EXECUTION.md` | 24/11/2026 | 11 286 | `7f4df8e4f6cbe49ad772c78198e113b5bf8951fcf6aecf3661fd799f13c2890d` |
| `P71_RAPPORT_EXECUTION.md` | 24/11/2026 | 10 672 | `c9db79d5f8621d4c40e790f09426c8335539606dc41d6b739de3669fd5860e44` |
| `P72_RAPPORT_EXECUTION.md` | 24/11/2026 | 41 782 | `80889e0ab619a359398de2d4b33fea245e34d91ecc1feafdc176546615f356a0` |
| `P73_RAPPORT_EXECUTION.md` | 24/11/2026 | 30 202 | `5588ee445b2b81e43b1db13cb7f7a4b74cd541f8a65369942f218efdfce5dcba` |
| `P74_RAPPORT_EXECUTION.md` | 24/11/2026 | 43 588 | `78f4b36e690ed85f72bf0534348bf17226c238d53682fdda00def13667c40467` |
| `P75_RAPPORT_EXECUTION.md` | 24/11/2026 | 60 015 | `911cf6925d71d273b399d7f824767cb0d7f8e8fd7a74e4d8cbb334a1a31b1716` |
| `P76_RAPPORT_EXECUTION.md` | 24/11/2026 | 49 862 | `6f3c7d6ddba364ba1bcda7dd4a7204399cca29b41228074e9c90ca94b3a528ab` |
| `P77_RAPPORT_EXECUTION.md` | 24/11/2026 | 33 689 | `b642f6b8f9144b2ae55f386457cb34e4446682966f69bbede654e8907698ad9f` |
| `P78_RAPPORT_EXECUTION.md` | 24/11/2026 | 23 535 | `3ed592e000f6f33ebdc809a7d9851a6a5ee0fdd3f29b2a511a02bbb34efc49a7` |
| `P79_RAPPORT_EXECUTION.md` | 24/11/2026 | 27 770 | `089a0d707be334587b1ed7435fa0f7463470434f8acde0432b394c37c3b26bf0` |
| `P80_RAPPORT_EXECUTION.md` | 25/11/2026 | 9 839 | `442d57de1059920cf9ac9831b90dabd9293c0c2cef8d8c694c576f2438c9a2c2` |
| `P81-DOC_RAPPORT_EXECUTION.md` | 25/11/2026 | 7 495 | `d67cdfdf350a0a7661729dbe0adad0c927e18a628e36dfa5d92372d3ed7c9701` |
| `P81_RAPPORT_EXECUTION.md` | 25/11/2026 | 13 232 | `224f3c761f45b9c6de0960cf39601de3ae7eb54c23fd00b2ad001f7af188da91` |
| `P82_RAPPORT_EXECUTION.md` | 25/11/2026 | 9 317 | `039ba5e7bc0d0f45517216dbf9e4111139849f2c9c296e55999552d7f5e77ad5` |
| `P83_RAPPORT_EXECUTION.md` | 25/11/2026 | 7 382 | `497e2faaf587fe1f7c440357b9cbe320d57f3610cdba4581c62590d5e192878b` |
| `P84_RAPPORT_EXECUTION.md` | 25/11/2026 | 9 999 | `21340e9d194c9e6635d0ee941fb2c6246448a25d0e7b324de3b4b3ac1ac89c17` |
| `P85_RAPPORT_EXECUTION.md` | 25/11/2026 | 5 503 | `ed4f2eeeeb857c49e0f385b477a725a78add967503b08160521a549b8da61b14` |
| `P86_RAPPORT_EXECUTION.md` | 25/11/2026 | 10 265 | `a8a16642d2494a24ec0c957daf0e08c4266c22544dba8b9277dbdbea1d0a4dcd` |
| `P87_RAPPORT_EXECUTION.md` | 25/11/2026 | 8 500 | `3837a616f5c95ce6c28757642f2d1a0d7dce7994317344efe444fbc654607171` |
| `P88_RAPPORT_EXECUTION.md` | 25/11/2026 | 18 358 | `72d2ff22d956a1fd6267ea8e95e0447af4ba4e37e2587599e20e709f3e1f6508` |
| `P78_DOSSIER_SUPPORT_GENSPARK.md` | 24/11/2026 | 13 090 | `4f691bc19ec9f49a7ca74fbef9ad1fe330f663c714058327ed94c762cc481fbe` |

## 3. Triage de confidentialité

Le contrôle automatisé a recherché des références à des mots de passe/secrets, jetons et variables d'environnement, adresses IP, chemins locaux `/home` ou `/root`, et adresses électroniques. Une correspondance signifie « revue manuelle nécessaire », pas « secret divulgué ».

| Groupe | Fichiers | Motif de revue |
|---|---|---|
| P66 | P66 | Chemin local |
| P69–P75 | P69, P70, P71, P72, P73, P74, P75 | Mentions liées à mots de passe / accès ; chemins locaux ; IP pour P71–P75 |
| P76 | P76 | Chemins locaux, IP, mots de passe ; détail spécifique d'empreinte courte d'un jeton et lecture comparative d'une variable d'environnement |
| P77–P78 | P77, P78, P78_DOSSIER_SUPPORT_GENSPARK | Références à identité Genspark, jetons ou variables d'environnement, mots de passe et procédures d'accès |
| P79–P88 | P79, P80, P81-DOC, P81, P82, P83, P84, P85, P86, P87, P88 | Mentions liées à mots de passe / accès ; chemins locaux sur certains rapports |

**P76 — quarantaine renforcée :** le rapport décrit le calcul et l'affichage d'empreintes courtes (6 caractères d'un SHA-256) d'un jeton de shell, d'un processus d'arrière-plan et d'une valeur lue dans un fichier d'environnement, ainsi que la lecture de cette valeur pour comparaison. Même si le rapport indique que le jeton brut n'a pas été affiché, ces détails opérationnels ne doivent pas être recopiés dans un dépôt public sans revue et expurgation.

**P77 / P78 — revue renforcée :** les titres et sujets concernent l'identité Genspark, les accès au dépôt, les jetons et la sauvegarde externe. Ne pas publier les versions brutes avant vérification ligne par ligne des secrets, identifiants, noms de variables, chemins, empreintes et URLs d'accès.

Les autres rapports doivent aussi être relus ; le résultat automatisé ne constitue pas un feu vert de publication.

## 4. Politique de publication proposée

1. Conserver les originaux dans l'archive source et ne jamais réécrire celle-ci.
2. Effectuer une revue manuelle de chaque rapport avant copie dans le dépôt public.
3. Si nécessaire, produire une copie expurgée portant explicitement la mention « copie expurgée », avec lien vers le SHA-256 de la source originale et journal des catégories de suppressions.
4. Ne jamais publier un mot de passe, jeton, secret, empreinte d'authentification, chemin d'accès sensible ou détail permettant de reconstituer un accès.
5. Conserver séparément les faits métier, décisions PO, résultats réellement exécutés et actions encore autorisées à date.
6. Ne pas transformer un rapport historique en autorisation de rejouer une mission, test, migration, build, déploiement ou opération DEMO.

## 5. État de publication

- Rapports originaux P66–P88 : retrouvés dans l'archive ; non centralisés individuellement dans `06_PROMPTS_GENSPARK`.
- Dossier support P78 : retrouvé ; non centralisé.
- P76, P77, P78 et dossier support P78 : revue renforcée obligatoire avant toute publication.
- Tous les autres rapports : revue manuelle obligatoire ; aucun n'est déclaré publiable sur la seule base du scan.
- Prompts Genspark originaux : non identifiés dans l'inventaire ciblé ; aucun prompt ne sera reconstitué de mémoire.

## 6. Conclusion

L'archive permet désormais un inventaire nominatif et une vérification d'intégrité des rapports P66–P88. Le choix responsable n'est pas de les pousser immédiatement en bloc dans un dépôt public : plusieurs rapports contiennent des détails d'exploitation et d'accès qui doivent être revus et, si nécessaire, expurgés. La traçabilité est conservée par les empreintes SHA-256 sans exposer les détails opérationnels.

Cette note ne modifie aucun statut D/R/ARB/PT, ne valide aucun rapport d'exécution, et n'autorise aucune opération technique.
