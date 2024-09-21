# 7. Méthodologie

## A. Bonnes pratiques décidées

- **Pratique 1 : Utilisation des branches pour chaque fonctionnalité ou correction**
  - Chaque nouvelle fonctionnalité ou correction de bug doit être développée dans une branche séparée. Cela permet une meilleure gestion du code et évite les conflits.
  - Les branches suivent une convention claire :
    - `feature/nom-fonctionnalité` pour les nouvelles fonctionnalités.
    - `bugfix/nom-bug` pour les corrections de bugs.

- **Pratique 2 : Revue de code obligatoire**
  - Avant de fusionner une branche dans `develop` ou `main`, une **Pull Request** doit être créée et un membre de l'équipe doit effectuer une revue de code.
  - Ceci permet d'assurer la qualité du code et d'identifier d'éventuels problèmes ou améliorations.

- **Pratique 3 : Utilisation de tests automatisés**
  - Les tests unitaires doivent être écrits pour chaque fonctionnalité. Les tests sont automatisés via GitHub Actions pour garantir que chaque commit et PR soit testé avant d'être fusionné.

---

## B. Organisation du code

- **Structure du code** :
  - Le code est organisé par modules fonctionnels. Chaque module a ses propres fichiers pour une gestion claire et évolutive.


- **Linter utilisé** :

---

## C. Utilisation de Git

- **Règles de contribution** :
  - Tous les changements de code doivent être soumis via des **Pull Requests (PR)**. Aucune modification directe ne doit être faite sur les branches `main` ou `develop`.
  - Chaque PR doit inclure une description claire des changements effectués, ainsi que des tests validant ces changements.

- **Branches** :
  - Les branches suivent cette convention :
    - `main` : Code stable, version en production.
    - `develop` : Branche principale pour les nouvelles fonctionnalités et le développement continu.
    - `feature/nom-fonctionnalité` : Pour le développement d'une fonctionnalité spécifique.
    - `bugfix/nom-bug` : Pour la correction d'un bug.

- **Pull Requests** :
  - Chaque PR doit être revue par au moins un autre développeur.
  - Les tests doivent être validés avant d'autoriser la fusion de la PR dans `develop` ou `main`.

---

## D. Fréquence des réunions

- **Périodicité des réunions d'équipe** :
  - **Daily Scrum** : 15 minutes chaque jours, si possible, pour synchroniser l'équipe sur les tâches en cours et identifier les obstacles.
  - **Sprint Planning** : Avant le début de chaque sprint, pour définir les objectifs du sprint et répartir les tâches.
  - **Sprint Review** : À la fin de chaque sprint, pour faire le point sur les tâches complétées et obtenir les retours du client.
  - **Sprint Retrospective** : Après chaque sprint, pour discuter des points d'amélioration dans la gestion de l'équipe et du projet.

- **Méthodes de communication** :
  - **Discord** est utilisé pour la communication asynchrone, les échanges rapides, et les notifications d'équipe.
  - **GitHub Projects** est utilisé pour la gestion des tâches (via Kanban) et le suivi des PR.
  - Les réunions en ligne se tiennent via Discord selon la disponibilité de l'équipe.
- **Méthode de suivi** : 
  - Clockify est utilisé pour avoir une idée du temps de travail de chaque membre de l'équipe.
