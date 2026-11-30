# PHARM'OS — Référentiel Architecture

Ce dossier rassemble les analyses et recommandations d'architecture. Il ne constitue pas, à lui seul, une architecture technique validée ni un choix de moteur de base de données.

## Sources d'architecture publiées

- **[État documentaire de l'architecture cible](ETAT_ARCHITECTURE_DOCUMENTAIRE_20261128.md)** — synthèse non validée comme architecture technique de réalisation ; D3 arbitrée pour une base physiquement distincte par pharmacie ; moteur non choisi ; ARB-01 ouvert.
- **[Clarification architecturale D3 v1.0](CLARIFICATION_ARCHITECTURALE_D3_PHARMOS_v1.0.md)** — analyse du 23/11/2026 ; explicite les lectures L1–L4 de « base physiquement distincte » ; ne tranche pas D3 et ne résout pas ARB-01.
- **[Recommandation technique d'architecture cible v1.0](ARCHITECTURE_CIBLE_PHARMOS_RECOMMANDATION_v1.0.md)** — recommandation de l'équipe technique du 23/11/2026 : O4 (ports/adaptateurs) avec O1 (Node + SQLite fichier) comme socle de travail. **Ce n'est pas un arbitrage PO ni un choix de moteur approuvé.** PT-13 est explicitement non exécuté ; les mesures P61 citées sont historiques et non revalidées par le présent dépôt.
- **[Audit documentaire global v0.54](../03_RAPPORTS_AUDIT/AUDIT_DOCUMENTAIRE_GLOBAL_PHARMOS_v0.54.md)** — provenance, portée et limites des deux sources d'architecture récupérées.

## Règles d'autorité

1. **D3 est arbitrée** : une base de données physiquement distincte par pharmacie, en SaaS comme en On-Premises ; serveur partagé possible ; aucun serveur physique dédié obligatoire.
2. **D3 ne choisit pas le moteur.** L'interprétation « fichier SQLite par pharmacie » est une lecture technique/recommandation, pas l'arbitrage du moteur.
3. **ARB-01 reste OUVERT.** SQLite, PostgreSQL, D1 et l'hybride O4 ne sont pas déclarés choisis par le PO.
4. **PT-13 reste NON EXÉCUTÉ** dans les sources examinées. Aucune comparaison technique ne peut être présentée comme une preuve de décision.
5. **A-JUR-01 reste à instruire.** Les questions d'hébergement, localisation, données de santé et accès de l'éditeur nécessitent un avis juridique ; aucune conclusion juridique n'est présumée.
6. Les résultats P61 cités dans les documents du 23/11 (tests V-7, 6 officines entrelacées, mesures de sauvegarde/restauration sur une officine de 11 Mo) sont des constats historiques de ces rapports ; ils ne valent pas validation actuelle de PR-0, PT-13, ni preuve multi-officines en production.

## Pièces source retrouvées dans l'archive et rapprochement publié

L'archive source contient également :
- `ETUDE_ARCHITECTURE_ARB01_PHARMOS_v1.0.md` — étude comparative ARB-01, 23/11/2026 ; ARB-01 reste officiellement ouvert ; PT-13 et A-JUR-01 non réalisés/obtenus selon cette étude.
- `A-JUR-01_QUESTIONS_JURIDIQUES_PHARMOS_v1.0.md` — dossier préparatoire de questions pour juriste ; ce n'est pas un avis juridique.

Les deux originaux n'ont pas encore été copiés individuellement dans GitHub. Leur provenance, leur contenu et leur portée ont toutefois été contrôlés et synthétisés dans le [rapprochement ARB-01 / A-JUR-01 / PT-13 avec les décisions PO courantes](RAPPROCHEMENT_ARB01_AJUR01_PT13_ET_DECISIONS_PO_20261130.md). Les tailles et SHA-256 des originaux y sont consignées. La synthèse ne remplace pas les originaux.

---
Aucune recommandation technique, étude ou synthèse d'architecture ne vaut décision PO, validation réglementaire ou autorisation de développement.
