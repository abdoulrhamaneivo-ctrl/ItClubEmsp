# IT-CLUB EMSP

**Plateforme numérique du Club Informatique de l’École Multinationale Supérieure des Postes.**

Ce projet vise à structurer la présence numérique du club, faciliter l’accès aux informations et ressources, soutenir les activités, et proposer des espaces adaptés aux membres et aux responsables.

## Objectifs

- Présenter le club, son organisation et ses cellules.
- Diffuser les actualités, activités et événements.
- Centraliser les ressources et supports d’apprentissage.
- Faciliter les interactions et les inscriptions des membres.
- Fournir des espaces authentifiés selon les rôles.

## Architecture

Le dépôt est organisé autour de deux applications :

| Composant | Dossier | Rôle |
| --- | --- | --- |
| Backend | `backend/` | API Django et logique métier |
| Frontend | `frontend/` | Interface web React |
| Documentation | `docs/` | Documentation et décisions du projet |
| Outils | `tools/` | Scripts et utilitaires |

Le dépôt contient également un cahier des charges, un audit technique et un livre d’apprentissage qui accompagne la compréhension de l’architecture.

## Fonctionnalités décrites dans le projet

- Site vitrine et présentation du club.
- Espaces membres et contenus protégés.
- Gestion des cellules, actualités, événements et ressources.
- Notifications et fonctionnalités communautaires.
- Interface d’administration.

La disponibilité réelle de chaque fonctionnalité dépend de l’état du code et de la configuration de déploiement.

## Développement local

Consulter les instructions et scripts du dépôt avant le lancement. Le projet contient notamment un script `dev.sh` et des configurations de déploiement pour le frontend et le backend.

À titre indicatif, l’organisation est la suivante :

```
backend/       API et services serveur
frontend/      Application web
docs/          Documentation du projet
tools/         Outils de développement
dev.sh         Script de lancement local
```

## Qualité et sécurité

Un audit technique est disponible dans [AUDIT_FINDINGS.md](AUDIT_FINDINGS.md). Il répertorie des améliorations à prioriser, notamment la gestion des états de chargement et l’utilisation de données réelles plutôt que de valeurs de démonstration.

Avant une mise en production :
- vérifier les permissions côté serveur ;
- supprimer les données de démonstration des parcours réels ;
- protéger les secrets et les données des membres ;
- exécuter les tests backend et frontend ;
- vérifier les variables d’environnement et les domaines autorisés.

## Auteur et contribution

Projet réalisé dans le contexte de l’EMSP. Les contributions doivent respecter les conventions du dépôt et documenter les changements fonctionnels.

**Dépôt :** [abdoulrhamaneivo-ctrl/ItClubEmsp](https://github.com/abdoulrhamaneivo-ctrl/ItClubEmsp)


## Architecture et démonstration

- [Vue d’architecture et guide de démonstration](docs/ARCHITECTURE_OVERVIEW.md)
