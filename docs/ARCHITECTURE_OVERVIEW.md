# IT-CLUB EMSP — Vue d’architecture

> Vue logique de présentation à confronter aux modules réellement activés dans le dépôt.

```mermaid
flowchart TB
  VIS["Visiteur"] --> FRONT["Frontend React"]
  MEM["Membre"] --> FRONT
  RESP["Responsable / administrateur"] --> FRONT
  FRONT --> API["API Django"]
  API --> AUTH["Authentification et permissions"]
  API --> CONTENT["Actualités, événements et ressources"]
  API --> MEMBERS["Membres et cellules"]
  API --> DB[("Base de données")]
  CONTENT --> DB
  MEMBERS --> DB
  AUTH --> DB
```

## Responsabilités

- **Frontend React :** navigation, présentation des contenus et interactions utilisateur.
- **Backend Django :** règles métier, API, authentification et contrôle d’accès.
- **Base de données :** stockage des comptes, contenus, événements et informations de club.
- **Administration :** gestion des contenus et des espaces selon les permissions.

## Parcours de démonstration

1. Présenter la page d’accueil et la mission du club.
2. Parcourir les actualités ou événements disponibles.
3. Montrer les ressources accessibles publiquement.
4. Présenter un espace membre uniquement si son accès est réellement fonctionnel.
5. Montrer l’administration avec un compte de démonstration à privilèges limités.

## Vérifications avant publication

- Vérifier que chaque fonctionnalité présentée est disponible sur l’environnement ciblé.
- Retirer les données fictives des écrans présentés comme réels.
- Tester les permissions directement sur l’API.
- Ne pas exposer les comptes, adresses e-mail ou données personnelles des membres.
- Ajouter des captures d’écran issues d’une version réellement exécutée.
