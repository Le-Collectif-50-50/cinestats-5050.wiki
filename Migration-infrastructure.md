# Migration et stabilisation de l’infrastructure

**Owner:** Joel Teixeira
**Dernière révision:** 2026-11-24
**Status:** actif

Ce chantier rassemble la migration vers l’organisation Collectif 50/50 et les travaux de stabilisation : déploiement, accès, sécurité, supervision et reprise.

## Suivre le travail

- [Project infrastructure](https://github.com/orgs/Le-Collectif-50-50/projects/2) : Pilotage, À valider et blocages, PR à relire, Livraisons et Historique.
- [Issues et PR d’infrastructure dans cinestats-5050](https://github.com/Le-Collectif-50-50/cinestats-5050/issues?q=label%3A%22projet%3A%20infrastructure%22).
- [Historique des PR cinestats-infra](https://github.com/Le-Collectif-50-50/cinestats-infra/pulls?q=is%3Apr%20is%3Aclosed).
- [Milestones cinestats-5050](https://github.com/Le-Collectif-50-50/cinestats-5050/milestones) et [cinestats-infra](https://github.com/Le-Collectif-50-50/cinestats-infra/milestones).

Les livrables sont Migration et déploiement, Accès et sécurité, Supervision et reprise. Leur présence dans l’historique ne certifie pas à elle seule une mise en production. Aucune échéance n’est imposée par cette organisation du suivi.

## Consulter les sources techniques

- [Déploiement applicatif](https://github.com/Le-Collectif-50-50/cinestats-5050/blob/main/docs/DEPLOYMENT.md).
- [Promotion preview vers production](https://github.com/Le-Collectif-50-50/cinestats-5050/blob/main/docs/runbooks/deploiement-promotion-preview-production.md).
- [Stack data et reprise](https://github.com/Le-Collectif-50-50/cinestats-5050/blob/main/docs/runbooks/stack-data.md).
- [Services partagés et supervision](https://github.com/Le-Collectif-50-50/cinestats-infra).
- [Limitation de débit — PR #36](https://github.com/Le-Collectif-50-50/cinestats-5050/pull/36).

Les responsabilités restent distribuées entre les deux dépôts. Vérifier le code et la configuration : le README de `cinestats-infra` décrit aussi une architecture cible, qui ne constitue pas un inventaire garanti de production.

[Contribuer au suivi](Contribuer-au-suivi) · [Accueil](Home)

## Historique du document

| # | Date | Auteur | Observations |
| --- | --- | --- | --- |
| 1 | 2026-11-24 | Joel Teixeira | Navigation du chantier migration et stabilisation. |
