# Contribuer au suivi

**Owner:** Joel Teixeira
**Dernière révision:** 2026-11-24
**Status:** actif

## Classer une issue ou une PR

1. Créer ou retrouver l’élément dans son dépôt responsable. Conserver les éléments existants et leurs URL.
2. Ajouter `projet: ingestion`, `projet: infrastructure`, ou les deux pour une dépendance partagée.
3. Affecter un responsable et un milestone lorsque le livrable est identifié. Les milestones sont propres aux dépôts ; ne pas dupliquer une issue pour la suivre dans deux Projects.
4. Relier une PR à son issue avec un lien natif. Utiliser `Fixes #numéro` uniquement lorsque la fusion doit fermer l’issue. Une simple mention ne crée pas un lien de résolution.

Le retrait d’un label de routage ne supprime pas la participation au Project. Les modifications techniques et leur documentation passent par une PR ; le wiki reste un point d’entrée.

## Lire les statuts

Pour les issues ouvertes, les labels `statut: à faire`, `statut: en cours`, `statut: à valider`, `statut: bloqué` pilotent le suivi. Le blocage est prioritaire. Une issue fermée comme terminée devient Terminé ; les autres clôtures deviennent Abandonné. Une PR ouverte est En cours, fusionnée Terminé, fermée sans fusion Abandonné.

Une fusion ne prouve ni le déploiement ni la validation métier. Les vues Historique conservent les éléments clos. Les compteurs de clôture mesurent des états GitHub, pas une validation de production.

## Automatisation

La synchronisation des labels de statut liés aux PR reste distincte de la réconciliation des Projects. Le workflow [Project sync](https://github.com/Le-Collectif-50-50/cinestats-5050/actions/workflows/project-sync.yml) utilise une GitHub App dédiée, installée sur les deux dépôts. Sa planification est activée toutes les quinze minutes, avec retards possibles côté GitHub. Le lancement manuel simule les changements par défaut ; désactiver **dry_run** pour appliquer la réconciliation. Consulter le dernier run pour vérifier le fonctionnement courant.

- [Règles actuelles des statuts d’issues](https://github.com/Le-Collectif-50-50/cinestats-5050/blob/main/docs/runbooks/github-statuts-issues.md).
- [Installation, statuts et reprise des Projects](https://github.com/Le-Collectif-50-50/cinestats-5050/blob/main/docs/runbooks/github-projects.md).
- [Actions du dépôt](https://github.com/Le-Collectif-50-50/cinestats-5050/actions).
- [Consignes de contribution](https://github.com/Le-Collectif-50-50/cinestats-5050/blob/main/AGENTS.md).

[Accueil](Home) · [Ingestion](Nouveau-module-ingestion) · [Infrastructure](Migration-infrastructure)

## Historique du document

| # | Date | Auteur | Observations |
| --- | --- | --- | --- |
| 1 | 2026-11-24 | Joel Teixeira | Règles de classement, lecture des statuts et activation vérifiée de l’automatisation. |
