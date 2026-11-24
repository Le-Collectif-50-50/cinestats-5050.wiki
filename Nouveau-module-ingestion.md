# Nouveau module ingestion

**Owner:** Joel Teixeira
**Dernière révision:** 2026-11-24
**Status:** actif

Ce chantier couvre Airbyte, dbt, les scrapers, Prefect, la qualification des données et les opérations Metabase associées.

## Suivre le travail

- [Project ingestion](https://github.com/orgs/Le-Collectif-50-50/projects/1) : Pilotage, À valider et blocages, PR à relire, Livraisons et Historique.
- [Issues d’ingestion](https://github.com/Le-Collectif-50-50/cinestats-5050/issues?q=is%3Aissue%20label%3A%22projet%3A%20ingestion%22).
- [Milestones](https://github.com/Le-Collectif-50-50/cinestats-5050/milestones) : Collecte et orchestration opérationnelles, Publication dbt fiabilisée, Qualification des données.

Les éléments clos restent dans Historique. Les livrables d’infrastructure utiles à l’ingestion peuvent appartenir aux deux Projects. Un milestone reste attaché au dépôt et au livrable principal de l’élément.

## Consulter les sources techniques

- [Guide ingestion et état actuel](https://github.com/Le-Collectif-50-50/cinestats-5050/blob/main/ingestion/README.md).
- [Exploitation de la stack data](https://github.com/Le-Collectif-50-50/cinestats-5050/blob/main/docs/runbooks/stack-data.md).
- [Finalisation dbt](https://github.com/Le-Collectif-50-50/cinestats-5050/tree/main/ingestion/dbt).
- [Spécification preview avant production — PR #35](https://github.com/Le-Collectif-50-50/cinestats-5050/pull/35).

Une spécification ouverte ne prouve pas son implémentation. Le backend utilise encore les tables `ric_*` : vérifier le code avant de conclure à une bascule vers les tables dbt. Les comptes, secrets et adresses privées restent hors du wiki.

[Contribuer au suivi](Contribuer-au-suivi) · [Accueil](Home)

## Historique du document

| # | Date | Auteur | Observations |
| --- | --- | --- | --- |
| 1 | 2026-11-24 | Joel Teixeira | Navigation du chantier ingestion et liens vers les sources techniques. |
