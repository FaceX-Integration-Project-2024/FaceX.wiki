# 12. DevOps - CI/CD - Outils

### Automatisation

#### Explication des automations mises en place
Le projet utilise plusieurs outils et workflows pour garantir la qualité du code, l'intégrité des types et l'efficacité des déploiements. Ces automatisations sont mises en œuvre à travers **Netlify** et **GitHub Actions**.

1. **Netlify**  
   - À chaque commit ou merge sur la branche principale, Netlify déclenche un **déploiement automatisé**.  
   - Lorsqu'une pull request est créée, Netlify génère automatiquement une **preview** du site pour tester les changements dans un environnement isolé.  

2. **Workflows GitHub Actions**
   Deux workflows spécifiques sont configurés pour gérer la qualité du code et la vérification des types avant l'intégration ou le déploiement :

   #### Workflow 1 : **Format & Lint Files**
   - **Nom :** Format & Lint Files  
   - **Objectif :** Ce workflow vérifie automatiquement la mise en forme et la qualité du code source (JavaScript, TypeScript, JSON, etc.) en utilisant **Biome**, un outil moderne pour le linting, le formatting et l'analyse statique.  
   - **Déclencheurs :**
     - Sur chaque **pull request** vers les branches `main` ou `develop`.  
     - Sur chaque **push** vers la branche `main`.  
   - **Étapes :**
     1. Récupération du dépôt (`actions/checkout`).  
     2. Installation et configuration de **Biome** (version 1.8.1).  
     3. Exécution de la commande `biome ci .` pour analyser les fichiers concernés.  

   #### Workflow 2 : **Typecheck**
   - **Nom :** Typecheck  
   - **Objectif :** Ce workflow vérifie l'intégrité des types dans le projet, en s'assurant que le code TypeScript est conforme et sans erreurs avant l'intégration ou le déploiement.  
   - **Déclencheurs :**
     - Sur chaque **pull request** vers les branches `main` ou `develop`.  
     - Sur chaque **push** vers la branche `main`.  
   - **Étapes :**
     1. Récupération du dépôt (`actions/checkout`).  
     2. Configuration de **Node.js** (version 21.6.1) et de **pnpm** comme gestionnaire de paquets.  
     3. Installation des dépendances via `pnpm install`.  
     4. Exécution de la commande `pnpm typecheck` pour vérifier les types dans tout le projet.  

3. **Possibilités d'amélioration**  
   - Un **workflow supplémentaire** pourrait être mis en place pour exécuter les tests unitaires avec **Jest**. Cela permettrait de vérifier automatiquement que tous les tests s'exécutent correctement avant chaque intégration ou déploiement.  
   - Bien que cette étape ne soit pas encore implémentée, elle constituerait une amélioration significative pour garantir la robustesse du projet en détectant les régressions ou anomalies avant qu'elles n'impactent la production.

#### Résumé
- **Linting et formatage :** Assuré par le workflow **Format & Lint Files** avec **Biome**, permettant de maintenir un code propre et standardisé.  
- **Vérification des types :** Réalisée par le workflow **Typecheck**, garantissant l'intégrité des types TypeScript.  
- **Déploiement :** Géré par Netlify avec des déploiements automatiques et des previews pour chaque pull request.  
- **Améliorations envisagées :** Ajouter un workflow Jest pour exécuter les tests automatiquement.  

Ces automations permettent de minimiser les erreurs, de standardiser les pratiques de développement et de garantir une intégration fluide et fiable du code, tout en laissant place à des améliorations futures.


### Outils de gestion de projet
La liste et description des outils utilisés pour gérer le projet se trouve dans la partie [Méthodologie](https://github.com/FaceX-Integration-Project-2024/FaceX/wiki/Methodologie.md)
