# 5. Sprints

## Gestion des sprints et des tâches

### Workflow des tâches en sprint

- Les tâches sont organisées selon un workflow Kanban dans GitHub :
  - **Backlog** : Tâches à faire.
  - **Ready** : Tâches prêtes à être prises en charge.
  - **In Progress** : Tâches en cours.
  - **In Review** : Tâches terminées en attente de validation.
  - **Done** : Tâches validées.

- **Tests et développement** :
  - Les tests unitaires sont réalisés pendant le développement de chaque fonctionnalité dans les branches `feature/`.
  - Une fois la tâche terminée, une Pull Request est soumise pour revue avec l'exécution des tests automatisés via GitHub Actions.



### Sprint 1 : 

- **Planning Meeting 0 (Brice)** : 23 septembre 2024
  - Définition du projet
  - Technologies
  - EPICs US Définition
  - Demande Client

- **Coaching** : 26 septembre
  - **Activités prévues** :
    - Sprint Planning 1
    - Présentation du squelette du wiki
    - Présentation du planning de projet
    - Validation des sujets définitifs
    - Lancement du Sprint Planning et lancement des tâches
    - Vérification des objectifs et mise à jour du wiki
  - **Objectifs à faire avant la séance**:
    - Trouver un client (ou quelqu'un d'extérieur qui joue ce rôle)
    - Bien définir le projet (+Epic)
    - Mettre en place les outils (tâches, code, temps)  
    - wiki/github project : backlog (début avec US les plus prioritaires, cf. cours de gestion de projet)
    - Définir les outils et la façon de travailler en équipe 
    - Se renseigner et commencer à avancer

- **Réunion client (Brice)** : 26/09/24 
   - Pouvoir voir les noms des élèves et leurs photo (comme l'ancien système) dans le but de pouvoir nouer des contact et de permettre de mieux se connaitre. 
   - Pouvoir former des duo (ou plus) entre les élèves présents, de manière aléatoire et qui retient les groupes précédent afin d'avoir toujours des groupes différents. (Par exemple une roue) 
   - Pouvoir prendre les présences en auditoire. 

- **Planning Meeting 1 (Brice)** : 26/09/24
   - Objectif : pour lundi 30/09/24 lors du weekly scrum (voir github project)
      - Review Backlog + Modification 
      - Maquette
      - Mise à jour wiki Client + Définition projet (besoins)
      - DoD
      - Wiki Technologie + Ressources 
      - Documentation Machine learning
      - Squelette frontend + Wiki Review
      - Linter + Wiki Linter
      - Documentation Solid JS
      - Supabase + DB Prise en main 
   - Objectif de fin de sprint : Pouvoir reconnaitre un visage à partir d'une image donnée. (Very Low MVP)
   - Définition des technologies

- **Daily Scrum Meeting (Loan)** : 30/09/24
   - Objectif : pour jeudi 03/10/24 avoir commencé à travailler et montrer qu’on est organisé + faire des recherches (voir github project)
      - Backlogs : US décrite avec description et tag
         - une fois passé dans ready => tag sprint
      - Personne qui s’assigne l’US doit assurer une date de start et end => comme ça 100% complet
         - car plusieurs US qui se ressemblent
      - La roadmap : se complète grâce à l’échéance entrée préalablement
      - A partir de maintenant on repart sur les bonnes pratiques => si pas respecter, groupe pas content
      - Partie client wiki : correct pour l’instant, à voir avec le client en guise de review

      - Lancement des US :
         - créer la DB
         - trouver une structure de travail afin d’organiser le travail au mieux en relation avec le Backlogeur
         - implémentation CI/CD
         - début du développement de la reconnaissance faciale, machine Learning sur la reconnaissance entre deux images
         - site web

- **Daily Scrum Meeting (gaetan):** 02/10/2024
  - Objectif : Pour la fin du sprint 1, avec un reconnaissance faciale améliorer, une base de données déployée, un début de site web, une maquette peaufiner après l’avis du client 
  - Déjà fait
    - On à 2 traitement image qui marche (brice marche bien mais photos) (maxime marche de pas tres loin, 1m)
    - On à aussi le figma
    - Le github et supaBase de groupa à été créer

  - À faire :
    - Alo (peaufiner maquette (bouton download,..) et créer les autres pages (connection/profile(vue étudiant/prof))) + excel (2024-intégration-présences-situation)
    - Maxime/brice : structure de workflow dans github (améliorer traitemement image) (rajouter sur github)
    - Gaetan : connecter base de donnéer avec python + fonction, Remplir Excel (gaetan) + changer algo reconaisance facial de brice pour faire vidéo
    - PL : base de données + fonction
    - Loan + PL : premiere visuel du site (harcodé ou avec base de donnée)
    - Loan + gaetan : excel (G01_Intégration-2024_Resume-activites_Retrospective)


- **Daily Scrum / Réunion client (gaetan)** : 03/10/24
  - Avis du client : Nous avons pu voir le client et lui présenter nos objectif pour la fin du sprint 1. Elle en à profiter pour voir la maquette et aussi nous proposer certaine de ces idées :
    - La roulette sert à sélectioner un étudiant au hasard, la création de groupe se fait par tableau 
    - La prof veut pouvoir cliquer sur les images de élees pour dire présent, pas présent
  - Commentaires sur la démo : pas de démo

- **Sprint Review S1 (Brice)** : 10/10/24
   - Le client est satisfait de l'avancée du projet, il a simplement ajouter qu'il faudrait pas oublier les images sur la page principale avec les élèves.
   - Nous avons présenter une v1 qui sais identifier plus ou moins efficacement un ou plusieurs visages dans une base de donnée temporaire et les affiches en console et sur le retour caméra. On a présenter une maquette et le squelette frontend. 

- **Sprint Rétrospective S1 (Brice)** : 10/10/24
   - Le travail de tout le monde était assez équivalent en terme d'heure et de travail fourni. Le contentement du groupe est général, nous sommes en bonne voie pour la suite. 
   - Point à améliorer : Utiliser clockify plus systématiquement et bien commiter petit à petit, bonnes pratiques à prendre.





Fin du sprint : 10 octobre 2024

### Sprint 2 : 
- **Planning Meeting S2 (Brice)** : 10/10/24
   - Objectifs : 
      - Atteindre un MVP qui permettrais d'utiliser la base de donnée mise en place, la reconnaissance faciale seraient déployer dans un raspberry pi 4 et on aurait un frontend ou on pourrait voir les élèves présents et détectés. 
   - Répartition des taches pour le prochain daily scrum. 
      - Création de l'interface web pour consulter les présences. 
      - TT Test du code python sur raspberry (déploiement) 
      - Lier la DB et le code. 

- **Daily Scrum Meeting (Brice)** : 14/10/24
   - Réunion pour règler des problèmes d'installation de dépendances sur le raspberry pi. 
      - Choix d'un nouvel OS
      - Installation des bonnes dépendances.

- **Daily Scrum Meeting (Aloïs)** : 17/10/24
   - Objectif : pour jeudi 24/10/24 terminer les us commencées au début du sprint 2
      - Frontend: navbar, login et carte étudiant terminée
      - Configuration du raspberry et CI/CD terminé
      - Envoie des infos dans la db + réflection en cours

      - Lancement des US :
         - Faire le css du site
         - Créer l'interface et la gestion des rôles
         - Récupérer les images de la caméras et envoyer les infos dans la DB
         - Review les us terminées
         - Mettre à jour develop et main
         - Enregistrement automatique des présences

- **Sprint Review (gaetan)** : 24/10/2024
  - Ce que nous avons remarqué :
    - Ajouter la section "présents" sur la page web (afficher tout le monde présent).
    - Enregistrer les retards dans la base de données.
    - Afficher des compteurs de personnes présentes.
  - Retour des professeurs :
    - Proposition d'effectuer un test agile dans une classe réelle.
    - Utiliser une roue pour répartir les étudiants.
    - Créer des variables pour que les professeurs définissent combien de temps après le début d’un cours un élève peut être considéré comme en retard.
    - Ajouter un petit écran LCD pour confirmer la présence des étudiants devant la caméra.
    - Tester avec des profils variés (femmes, personnes âgées, personnes de couleur, etc.).


- **Rétrospective (gaetan)** : 24/10/2024
  - Vélocité totale : 65 points (sur une estimation de 40).
  - GitHub fonctionne bien.
  - Clockify est apprécié pour le suivi du temps.
  - Nous oublions parfois de mettre à jour GitHub Project.
  - Niveau de travail : tout le monde est satisfait du rythme, ni trop ni trop peu.


Fin du sprint : 25 octobre 2024

28/10 -> 3/11 Semaine de Toussaint, pas de réunion.

### Sprint 3 


- **Sprint Planning Meeting (gaetan)** : 24/10/2024


  - Gaetan : Clarifier le code en créant des classes pour Supabase, organiser les fonctions et les nommer correctement.
  - Brice : Continuer le développement du hash. Gestion des retards via la caméra (envoi des informations à la DB en cas de retard).
  - Aloïs : Ajouter un écran LCD pour afficher la confirmation de présence lorsqu'un étudiant est détecté.
  - PL : Implémenter la gestion des retards et permettre aux professeurs de voir uniquement leurs cours du jour et de la veille.
  - Loan : Développer la roue de répartition des groupes.
  - Gaetan : Gérer les erreurs avec Python lorsque le visage d'un étudiant n'est pas reconnu.
  - Maxime : Finaliser la page de suivi pour les étudiants, ajout de leur point de vue sur le système de tracking.

- **Daily Scrum Meeting (Brice)** : 7/11/24
   - État d'avancement et distribution de nouvelles taches : 
      - Gestion de l'erreur de la face data erronée
      - Déploiement de la nouvelle version stable de la partie face recognition.  
      - Page étudiant / Roulette 
      - Gestion d'erreurs page de présence 


- **Sprint Review ()** : 14/11/2024
   - Présence d'un schéma d'architecture pour mieux illustrer le projet.
   - Pour une utilisation à grande échelle, un serveur pour exécuter le code Python et des caméras IP seront nécessaires.
      

- **Rétrospective (Maxime)** : 14/11/2024
   - perte de rythme de travail → autres projets
   - vélocité de 24
   - amélioration pour le sprint 4
   - faire les tests et sécurisation de la base de données
   - le GitHub projet n'a pas été bien respecté → à améliorer


FIN du sprint 14/11/24

### Sprint 4 

- **Sprint Planning Meeting (Maxime)** 14/11/2024
   - Prévu : 30 vélocité

       - Maxime : CSS, suivi des étudiants
       - Aloïs: Gestion des groupes
       - Loan : La roulette
       - PL : Gestion des erreurs avec affichage des messages d'alerte, ajout de la variable de retard par cours dans la base de données, page professeur
       - Brice : Tests Python
       - Gaetan : Gestion de la fonction de retards, fonctions SQL, tests Python

- **Sprint Review (Responsable : Pierre-Louis)** :  
  - **Avis du client** : Le client a apprécié les ajouts fonctionnels, notamment :  
    - Les absences non manuelles pour la vue étudiant.  
    - La fonction de tri pour simplifier la recherche d'un étudiant.  
    - L’ajout des heures pour les blocs de cours côté professeur.  
  - **Commentaires sur la démo** : Le client a mentionné l’importance d’ajouter un état de type "Je ne sais pas" (JSP) pour mieux refléter certaines situations.  

- **Sprint Retrospective (Responsable : Pierre-Louis)** :  
  - **Vélocité prévue vs réelle** : La vélocité réelle était de **21 points**, ce qui est nettement inférieur à la vélocité prévue de **30 points**.  
  - **Points à améliorer** :  
    - Le rythme a été négatif, probablement dû à une charge de travail générale élevée.  
    - Ajouter une réunion hebdomadaire le lundi pour un meilleur suivi de l'avancement des tâches.  
    - S'assurer que toutes les descriptions des User Stories (US) sont complètes avant le début du sprint.  


### Sprint 5 

- **Sprint Planning Meeting (Maxime)** 28/11/2024

   - Loan --> création roulette
   - Aloïs --> création de groupe
   - Gaetan --> finir les tests unitaires python
   - Brice --> modifier le mode de capture python
   - Maxime --> tracking_stat_student_view
   - PL --> affichage des absences et retards, vue prof

- **Sprint Review (Responsable : Loan)** 12/12/2024 
  - **Avis du client** : Le client a apprécié les ajouts fonctionnels, notamment :  
    - l'ajout des groupes
    - l'ajout de la roulette
  - **Commentaires sur la démo** : Le client nous à rappelé l'importance d'ajouter les filles de BAC1 dans la base de données, il s'attendait a voir un peu plus que ce qui a été présenté.


---------------------------------------------------
### Sprint démo : 
- **Planning Meeting (Responsable : Nom)** :
  - Liste des US choisies : 
  - Estimations de points/heures :
  
- **Daily Scrum Meeting (Responsable : Nom)** :
  - Outils utilisés : 
  - Méthodes de communication :

- **Sprint Review (Responsable : Nom)** :
  - Avis du client :
  - Commentaires sur la démo :

- **Sprint Retrospective (Responsable : Nom)** :
  - Vélocité prévue vs réelle :
  - Points à améliorer :




