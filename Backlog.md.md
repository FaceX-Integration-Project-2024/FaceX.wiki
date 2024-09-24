# 3. Backlog

> **Outil choisi pour le backlog :** GitHub Projects

## A. Liste des types d'utilisateurs
1. Utilisateur 1 : Professeurs, regarder les présences
2. Utilisateur 2 : description

## B. Liste des Epic : 



### **EPIC 1 : Capture et Reconnaissance Faciale**
- Intégration des caméras pour capturer les images des étudiants.
- Implémentation de l'algorithme de reconnaissance faciale.
- Optimisation des conditions d'éclairage et des angles de vue.
- Gestion de plusieurs caméras (future extension).

### **EPIC 2 : Gestion des Présences**
- Enregistrement automatique des présences une fois les étudiants identifiés.
- Suivi des absences, retards, et gestion des seuils définis par les enseignants.
- Mise à jour automatique de la feuille de présence quotidienne.

### **EPIC 3 : Interface Utilisateur**
- Création d'une interface Web pour que les enseignants puissent consulter les présences.
- Accès aux statistiques de présence/absence par étudiant.
- Visualisation en temps réel et historique des présences.

### **EPIC 4 : Gestion des Utilisateurs**
- Ajout, modification et suppression des profils étudiants (photos, informations personnelles).
- Gestion des rôles utilisateurs (enseignants, administrateurs, étudiants).
- Gestion des droits d'accès aux informations.

### **EPIC 5 : Rapports et Statistiques**
- Génération de rapports de présences (quotidiens, hebdomadaires, mensuels).
- Exportation des données de présences pour une analyse plus poussée.
- Affichage des statistiques (présences, absences, retards) par classe et par étudiant.

### **EPIC 6 : Sécurité et Conformité GDPR**
- Implémentation de mesures de sécurité pour protéger les données personnelles (chiffrement des données, accès restreint).
- Conformité avec le RGPD (droit à l'oubli, suppression des données, gestion des consentements).
- Audit de l’utilisation des données biométriques.

### **EPIC 7 : Déploiement et Infrastructure**
- Déploiement de l'application sur un Raspberry Pi ou serveur local via Docker.
- Gestion de la base de données et des services associés.
- Configuration de l'infrastructure pour prendre en charge plusieurs caméras et localisations (futur).

### **EPIC 8 : Notifications et Alertes**
- Envoi d’alertes aux enseignants pour les élèves absents ou en retard.
- Notifications automatiques pour les étudiants en cas d'absence répétée.
- Système de rappel pour les enseignants sur l’état des présences.

### **EPIC 9 : Optimisation des Performances**
- Amélioration de la vitesse de traitement de la reconnaissance faciale.
- Réduction de la latence entre la capture des images et l'enregistrement des présences.
- Optimisation pour fonctionner avec des configurations matérielles limitées (Raspberry Pi).

### **EPIC 10 : Gestion des Calendriers et des Horaires**
- Intégration avec le calendrier des cours pour activer automatiquement la caméra à l'heure de début des cours.
- Gestion des horaires pour chaque classe et ajustement automatique des fenêtres de capture.
- Suivi des retards en fonction des horaires de cours.



## C. Définition du projet : 

**Plan d'action pour le LOW MVP**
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

**Réaliste :** 
Le projet réalisable avec un Raspberry Pi comme serveur et une seule caméra consisterait à développer un système de **reconnaissance faciale basique** capable d'identifier les élèves lorsqu'ils passent devant la caméra, puis d'enregistrer automatiquement leur présence dans une base de données hébergée sur le Raspberry Pi. L'interface Web permettrait aux enseignants de consulter les présences en temps réel et d'accéder à des statistiques simples, comme les jours de présence ou d'absence d'un élève. Le système fonctionnerait principalement avec une seule caméra, sans automatisation complexe par horaire, mais offrirait la possibilité d'améliorer ces fonctionnalités dans le futur (comme l'automatisation des présences par horaires de cours et la gestion de plusieurs caméras).

**N.B. :** `Ne Pas Hésiter à penser plus loin que le projet : Si nous devions créer un produit avec toutes les fonctionnalités rêvées. Toutes Les US doivent être répertoriées. Voir au dessus.`

## D. Liste ordonnée des User Stories
`**Format à Respecter :**`
**US-[numéro d'Epic].[numéro d'US]** : Titre de la User Story
   - **Description** : 
   - **Critères d'acceptation** : 
   - **Priorité** : (TH, H, M, F)
   - **Définition of Done** : 
   - **Dépendances** : (si applicable)

### EPIC 1 

### EPIC 2

### EPIC 3 

### EPIC 4 

### EPIC 5 

### EPIC 6 

### EPIC 7

