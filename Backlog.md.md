# 3. Backlog

> **Outil choisi pour le backlog :** GitHub Projects

### A. Liste des types d'utilisateurs
1. Utilisateur 1 : Professeurs, regarder les présences
2. Utilisateur 2 : description

### B. Liste des Epic : 

1. **EPIC 1 : Reconnaissance faciale basique**
   - Capturer des images via la caméra et identifier les élèves à partir des données existantes.

2. **EPIC 2 : Gestion des présences**
   - Enregistrer les présences des élèves dans une base de données après identification.

3. **EPIC 3 : Interface utilisateur**
   - Créer une interface Web simple pour consulter les présences et accéder aux statistiques de base.

4. **EPIC 4 : Déploiement sur Raspberry Pi**
   - Déployer l'application et la base de données sur le Raspberry Pi via Docker.

5. **EPIC 5 : Sécurité et authentification**
   - Mettre en place une authentification sécurisée pour les enseignants et administrateurs.



** Plan d'action pour le LOW MVP**
- Savoir identifier un élève via une image donnée au logiciel. 
- Inscrire cette identification comme une présence dans la base de donnée. 

**Plan d’action pour MVP :**
- Savoir identifier une élève via une vidéo surveillance quand il entre dans l'école. 
- Le mettre présent s'il est détecté, et chaque jours remettre le feuille des présences à jour. 
- Avoir l'interface, pouvoir accéder à quelques statistiques comme simplement les jours ou un élèves était présent ou non. 

**Ambition :**
- Plusieurs caméras sont réparties dans les classes, elles se déclenches en fonction de l'horaire des élèves et du local de cours. 
- Dès qu'un cours commence elles s'enclenchent et note les présences des élèves même des retardataires. (Fermer la porte ou changement manuel, si jamais le prof ne tolère pas les retards. ) 
- Le professeur à toujours accès à une interface qui permet de voir les statistiques en fonction de son cours. Ce qui nécessite une gestion des locaux, des comptes prof

** Réaliste :** 
Le projet réalisable avec un Raspberry Pi comme serveur et une seule caméra consisterait à développer un système de **reconnaissance faciale basique** capable d'identifier les élèves lorsqu'ils passent devant la caméra, puis d'enregistrer automatiquement leur présence dans une base de données hébergée sur le Raspberry Pi. L'interface Web permettrait aux enseignants de consulter les présences en temps réel et d'accéder à des statistiques simples, comme les jours de présence ou d'absence d'un élève. Le système fonctionnerait principalement avec une seule caméra, sans automatisation complexe par horaire, mais offrirait la possibilité d'améliorer ces fonctionnalités dans le futur (comme l'automatisation des présences par horaires de cours et la gestion de plusieurs caméras).

**N.B. :** `Ne Pas Hésiter à penser plus loin que le projet : Si nous devions créer un produit avec toutes les fonctionnalités rêvées. Toutes Les US doivent être répertoriées. Voir au dessus.`

### C. Liste ordonnée des User Stories
`**Format à Respecter :**`
1. **US-[numéro d'Epic].[numéro d'US]** : Titre de la User Story
   - **Description** : 
   - **Critères d'acceptation** : 
   - **Priorité** : (TH, H, M, F)
   - **Définition of Done** : 
   - **Dépendances** : (si applicable)

