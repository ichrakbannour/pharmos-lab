# PHARM'OS — Audit documentaire global v0.42

**Date :** 28/11/2026  
**Périmètre :** réconciliation des sources d'architecture SaaS / On-Premises et formalisation des statuts décidés, proposés et ouverts.  
**Nature :** synthèse documentaire sourcée ; aucune validation d'architecture technique ni intervention applicative.

## 1. Sources contrôlées

- Conception v1.2.1 : §5.1, §7.2, §12 et §13.1–13.4.
- Matrice PO D1–D86 v1.3.5 : D2, D3, D15 et D72.
- EXT06 v1.1 : §1.4 et §10.10, conservée comme source historique soumise à revue.
- Inventaire récursif de l'arborescence GitHub `pharmos-lab/main`.

## 2. Conclusions documentaires

- **D3 est arbitrée :** une base de données physiquement distincte par pharmacie, en SaaS comme en installation locale ; aucun serveur dédié par pharmacie n'est requis.
- **Le moteur de base reste ouvert (ARB-01).** La recommandation Node.js + SQLite n'est pas une décision PO ; PT-13 reste nécessaire.
- **D2 reste à réexaminer** et D15 conserve une précision à valider.
- La conception décrit une base d'instance, une base métier par pharmacie et des référentiels versionnés ; les modalités techniques de cette composition ne sont pas toutes validées.
- Le schéma d'architecture §13.2 est explicitement marqué **[TECH, à valider]**. La conception v1.2.1 reste non validée dans son ensemble.
- La matrice de déploiement SaaS/On-Premises citée par la conception n'a pas été retrouvée dans le dépôt contrôlé.

## 3. Livrable créé

`05_ARCHITECTURE/ETAT_ARCHITECTURE_DOCUMENTAIRE_20261128.md` a été créé comme synthèse de traçabilité, avec séparation explicite entre décision PO, proposition technique, point ouvert et preuve non disponible. Il est indexé dans `05_ARCHITECTURE/README.md`.

Ce document n'est pas une architecture technique approuvée et ne ferme aucun point ouvert.

## 4. Limites

- Aucun moteur de base choisi.
- Aucun contrat technique de routage, d'isolation, de migration, de sauvegarde ou de restauration déclaré implémenté.
- Aucune preuve applicative ou test produite par cet audit.
- Aucun code, test, build, base, migration, DEMO, service, PM2/systemd ou système modifié.

## 5. Conclusion

Le socle d'architecture documentaire est maintenant lisible sans confondre l'arbitrage D3 avec le choix technique du moteur ou avec une architecture réalisée. Les points ouverts et preuves manquantes sont explicitement maintenus.

---
**Fin de l'audit v0.42.**
