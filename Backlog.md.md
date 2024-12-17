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
- Le professeur à toujours accès à une interface qui permet de voir les statistiques en fonction de son cours. Ce qui nécessite une gestion des locaux, des comptes prof. Il pourrait également avoir sa liste d'élève afin de modifier manuellement en cas de problème. 
- On pourrais créer des groupes entre élèves présent en fonction des demandes du professeur, et faire en sorte que les élèves ne soient jamais dans le même groupe. 
- Pouvoir prendre les présences en auditoire serait un vrai plus pour une haute école ou la présence est obligatoire.

**Réaliste :** 
Le projet réalisable avec un Raspberry Pi comme serveur et une seule caméra consisterait à développer un système de **reconnaissance faciale basique** capable d'identifier les élèves lorsqu'ils passent devant la caméra, puis d'enregistrer automatiquement leur présence dans une base de données hébergée sur le Raspberry Pi. L'interface Web permettrait aux enseignants de consulter les présences en temps réel et d'accéder à des statistiques simples, comme les jours de présence ou d'absence d'un élève. Le système fonctionnerait principalement avec une seule caméra, sans automatisation complexe par horaire, mais offrirait la possibilité d'améliorer ces fonctionnalités dans le futur (comme l'automatisation des présences par horaires de cours et la gestion de plusieurs caméras).

**N.B. :** `Ne Pas Hésiter à penser plus loin que le projet : Si nous devions créer un produit avec toutes les fonctionnalités rêvées. Toutes Les US doivent être répertoriées. Voir au dessus.`

## D. Liste ordonnée des User Stories
`**Format à Respecter :**`
**US-[numéro d'Epic].[numéro d'US]** : Titre de la User Story
   - **Description** : 
   - **Critères d'acceptation** : 
   - **Priorité** : (TH, H, M, F)
   - **Dépendances** : (si applicable)
---
### **EPIC 1 : Capture et Reconnaissance Faciale**

#### **US-1.1 : Capturer les images des étudiants via des caméras**

- **Description :**  En tant qu'école, je souhaite installer des caméras aux entrées des salles de classe pour capturer automatiquement les images des étudiants lorsqu'ils entrent, afin de faciliter la gestion des présences.

- **Critères d'acceptation :**
   - Les caméras capturent des images nettes et claires des visages des étudiants à leur arrivée.
   - Les images sont envoyées au système de reconnaissance faciale pour identification.
   - Les caméras fonctionnent de manière stable pendant les horaires de cours.

- **Priorité :** TH (Très Haute)

- **Dépendances :** Aucune


#### **US-1.2 : Reconnaissance multiple des visages des étudiants à l'entrée**

- Description : En tant qu'école, je souhaite que la caméra positionnée à l'entrée de la salle puisse reconnaître simultanément plusieurs visages afin d'enregistrer efficacement les présences, même en cas d'arrivée groupée des étudiants.

- Critères d'acceptation :
        - L'algorithme de reconnaissance faciale est capable de détecter et d'identifier simultanément jusqu'à 10 visages dans un champ de vision.
        - Les étudiants reconnus sont marqués présents automatiquement dans la base de données.
        - En cas de détection de visage non identifié, le système envoie une notification à l'administrateur pour intervention manuelle.

- Priorité : M

- Dépendances : US-1.1 (Capture des images des étudiants à l'entrée de la salle via des caméras).

#### **US-1.3 : Reconnaissance des visages en temps réel**

- **Description :**  
En tant qu'enseignant, je souhaite que le système de reconnaissance faciale identifie les étudiants en temps réel lorsqu'ils passent devant la caméra à l'entrée de la salle, afin que leur présence soit enregistrée automatiquement et sans délai notable.

- **Critères d'acceptation :**
   1. Le système reconnaît un étudiant et enregistre sa présence en moins de 5 secondes après son passage devant la caméra.  
   2. L'enseignant peut visualiser immédiatement sur une interface les étudiants identifiés comme présents au fur et à mesure de leur arrivée.  
   3. Si un étudiant n'est pas reconnu, le système affiche un statut indiquant "non identifié" pour que l'enseignant puisse intervenir.  
   4. Le système gère les cas de passage simultané de plusieurs étudiants sans retard significatif (moins de 5 secondes par étudiant).  
   5. La reconnaissance fonctionne dans des conditions d'éclairage normales pour une salle de classe standard.  

- **Priorité :** TH (Très Haute)


#### **US-1.4 : Prendre en compte l’environnement (lumière, angles) pour la reconnaissance faciale**

- **Description :**  En tant qu'enseignant, je veux que la reconnaissance faciale fonctionne correctement, quelles que soient les conditions de lumière et d'angle de prise de vue, afin de garantir une identification précise.

- **Critères d'acceptation :**
   - L'algorithme reste efficace même en cas de faible éclairage ou de variations de luminosité.
   - Le taux de reconnaissance reste supérieur à 90%, même en conditions difficiles.

- **Priorité :** H (Haute)

- **Dépendances :** US-1.1 (Capturer les images des étudiants via des caméras)


---

### EPIC 2 : Gestion des Présences

#### US-2.1 : Enregistrement automatique des présences

**Description** :  
En tant qu'enseignant, je veux que la présence des étudiants dans mon local soit enregistrée automatiquement dès qu'ils sont identifiés par le système de reconnaissance faciale, afin de simplifier le suivi des présences en classe.

- **Critères d'acceptation** :
  - Lorsqu'un étudiant est identifié par le système de reconnaissance faciale, sa présence est automatiquement enregistrée.
  - L'heure d'arrivée est notée avec précision.
  - La caméra ne peux que mettre présent aux élèves du cours qui se déroule dans la classe ou se trouve la caméra
  - La caméra doit donc de manière autonome détecter si le cours dans sa classe à changer affin d'avoir la bonne liste des étudiants qu'il doit valider.

- **Priorité** : TH 
- **Dépendances** : us 1.1

#### US-2.2 : Suivi des absences

**Description** :  
En tant qu'enseignant, je veux avoir accès à un rapport des étudiants absents pour chaque séance, afin de pouvoir suivre ceux qui ne se présentent pas en classe.

- **Critères d'acceptation** :
  - Une absence est automatiquement enregistrée si un étudiant n'est pas identifié par le système pendant la session.
  - Un rapport quotidien des absences est généré et accessible.
  - Les enseignants peuvent marquer manuellement un étudiant comme absent, en cas d'erreur du système.

- **Priorité** : H  
- **Dépendances** : EPIC 1

#### US-2.3 : Suivi des retards

**Description** :  
En tant qu'enseignant, je veux que les retards des étudiants soient enregistrés automatiquement dès qu'un étudiant arrive après l'heure de début, afin de pouvoir suivre les retards avec précision.

- **Critères d'acceptation** :
  - Un retard est enregistré automatiquement si un étudiant est identifié après une heure prédéfinie de début de la classe.
  - Le nombre de minutes de retard est indiqué.
  - Un seuil de tolérance de retard peut être défini par l'enseignant.

- **Priorité** : M  
- **Dépendances** : EPIC 1

#### US-2.4 : Gestion des seuils d'absences et de retards

**Description** :  
En tant qu'enseignant, je veux pouvoir définir des seuils d'absences et de retards pour chaque étudiant, afin d'être alerté lorsqu'un étudiant dépasse ces limites.

- **Critères d'acceptation** :
  - L'enseignant peut définir un nombre maximum d'absences et de retards acceptables.
  - Lorsqu'un étudiant dépasse le seuil défini, une alerte est envoyée à l'enseignant.
  - Un rapport des dépassements est généré automatiquement et peut être consulté par l'enseignant.

- **Priorité** : M  
- **Dépendances** : Système de suivi des absences et retards.

#### US-2.5 : Mise à jour automatique de la feuille de présence quotidienne

**Description** :  
En tant qu'enseignant, je veux que la feuille de présence quotidienne soit automatiquement mise à jour après chaque session, afin de garder un enregistrement précis et à jour.

- **Critères d'acceptation** :
  - La feuille de présence est mise à jour en temps réel à chaque nouvelle identification d'étudiant.
  - L'enseignant peut consulter la feuille de présence de chaque jour, avec les étudiants présents, absents, et en retard.
  - La feuille de présence peut être exportée sous différents formats (PDF, Excel, etc.).

- **Priorité** : TH  
- **Dépendances** : Système d'enregistrement des présences.

**US-2.6 : Enregistrement manuel de la présence d'un étudiant**

- Description : En tant qu'enseignant, je souhaite pouvoir enregistrer manuellement la présence ou l'absence d'un étudiant si le système de reconnaissance faciale n'a pas correctement détecté l'étudiant, afin d'assurer l'exactitude de la feuille de présence.

- Critères d'acceptation :
      - L'enseignant peut sélectionner un étudiant dans la liste et changer son statut de présence (présent, absent, retard) manuellement.
      - Un commentaire peut être ajouté par l'enseignant pour justifier la modification manuelle.
      - Les modifications manuelles sont enregistrées dans un journal pour permettre un audit ultérieur.

- Priorité : Haute (H)
- Dépendances : EPIC 3

---
### EPIC 3
**US-3.1** : Création d'une interface Web pour consulter les présences
   - **Description** : "En tant qu'enseignant, je souhaite pouvoir consulter les présences afin de vérifier une erreur de détection." Création d'une page web hébergée sur un serveur privé permettant de visualiser la présence des élèves. Dans un premier temps, affichage du prénom de l'élève en vert lorsqu'il est présent. Une API (GET) est nécessaire pour la récupération des informations dans la base de données.

   - **Critères d'acceptation** : Vérification de la vraisemblance des données avec la base de données

   - **Priorité** : H

   **TT-3.1** : création de la base de donnée
   
   **US-3.2** : Visualisation des présences en temps réel
   - **Description** : "En tant qu'enseignant, je souhaite pouvoir consulter l'historique des présences d'un élève afin de me faire une idée de la régularité de l'étudiant." Création d'une page relatant la totalité des présences de l'étudiant. Une API (GET) est nécessaire pour récupérer les données de présence (ainsi que les dates) de l'étudiant.

   - **Critères d'acceptation** : lorsque l'on clique sur l'étudiant, nous sommes redirigés sur la page des présences de l'étudiant. Cette page doit contenir les données correctes de l'étudiant.

   - **Priorité** : M

**TT-3.2** :  Rendre l'actualisation du site automatique lorsqu'une personne passe devant la caméra, afin de rendre le site plus intuitif.

---
### EPIC 4 : Gestion des Utilisateurs

#### US-4.1 : Ajout, modification et suppression des profils étudiants

**Description** :  
En tant qu'administrateur, je veux pouvoir ajouter, modifier et supprimer les profils des étudiants, y compris leurs photos et informations personnelles, afin de maintenir à jour les données des utilisateurs.

- **Critères d'acceptation** :
  - L'administrateur peut ajouter un nouveau profil étudiant avec des informations personnelles (nom, prénom, date de naissance, etc.) et une photo.
  - L'administrateur peut modifier les informations personnelles et la photo d'un étudiant existant.
  - L'administrateur peut supprimer un profil étudiant.
  - Un système de validation doit confirmer chaque ajout, modification ou suppression.
  
- **Priorité** : H  
- **Dépendances** : Base de données des utilisateurs.

#### US-4.2 : Gestion des rôles utilisateurs

**Description** :  
En tant qu'administrateur, je veux pouvoir gérer les rôles des utilisateurs (enseignants, administrateurs, étudiants) afin d'assurer que chaque utilisateur dispose des accès adaptés à ses fonctions.

- **Critères d'acceptation** :
  - L'administrateur peut assigner les rôles « enseignant », « administrateur » ou « étudiant » à un utilisateur.
  - Les rôles déterminent les droits d'accès et les actions possibles dans le système.
  - Un utilisateur ne peut avoir qu'un seul rôle à la fois, mais son rôle peut être modifié par l'administrateur.
  
- **Priorité** : TH  
- **Dépendances** : Système d'authentification et gestion des droits.

#### US-4.3 : Gestion des droits d'accès aux informations

**Description** :  
En tant qu'administrateur, je veux pouvoir définir et gérer les droits d'accès des utilisateurs aux informations du système, afin de garantir que seules les personnes autorisées puissent accéder aux données sensibles.

- **Critères d'acceptation** :
  - L'administrateur peut définir des règles de droits d'accès basées sur les rôles utilisateurs (enseignants, administrateurs, étudiants).
  - Les enseignants ne peuvent voir que les informations pertinentes concernant les étudiants de leurs classes.
  - Les étudiants ne peuvent accéder qu'à leurs propres informations personnelles et résultats.
  - Les administrateurs ont un accès complet à toutes les données.
  
- **Priorité** : TH  
- **Dépendances** : Gestion des rôles utilisateurs, système de protection des données.
---

### **EPIC 5** **: Rapports et Statistiques**

#### **US-5.1** : *Une page statistique.*

- **Description :**  
En tant que prof, je voudrait avoir accès à une page statistique sur l'onglet de mon site. Sur cet onglet, je pourrait voir une liste des étudiants avec un bref résumé de leur présence à côte. En cliquant sur un étudiant j'aurais accès à des information plus précises sur sa présence en cours. Sur cette page, je trouverais aussi les boutons de téléchargent des rapports généré automatiquement pour soit tous les élèves, soit chaque élevé individuellement. L'ordre du tableau des étudiants peut être trier sur le nombre de présences (croisant/non croisant) ou le nom.

- **Critères d'acceptation :**
  - Une page sobre avec une tableau des étudiants et un bref résume global au desssus de la page (tableau de présences par séances + % moyen de présence) 
  - Un tri peut être effectuer sur les étudiants
  - Des boutons d'importation sont présent pour récupérer les rapports des étudiants/classe

- **Priorité :** M (Moyen)

- **Dépendances :** Une base de données avec les présences et la page du site des statistiques doit déjà être déjà effectuer 

#### **US-5.2** : *Génération de rapports de présences (quotidiens, hebdomadaires, mensuels).*

- **Description :**  
  En tant que prof je souhaite pouvoir facilement récupérer des rapports précis et compréhensible en une vision rapide . Ces rapports doivent pouvoir se télécharger par un seul click sur une icone téléchargent. Nous devons pouvoir choisir entre le téléchargent des du rapport d'un seul élevé où bien de la classe tout entière. Le choix de la période demandée doit etre modifiable (quotidiens, hebdomadaires, mensuels). 

- **Critères d'acceptation :**
  - Ce rapport télécharger à des tableaux et graphique clair et facile à comprendre
  - Une résumé en haut du rapport de l'élevé/classe doit être effectuer
  - Le choix de la période doit être facilement accessible
  - Le document télécharger est un PDF 

- **Priorité :** F (Faible)

- **Dépendances :** Une base de données avec les présences et la page du site des statistiques doit déjà être déjà effectuer 

---
### EPIC 6 : Sécurité et Conformité GDPR
   **US-6.1** : Hachage des données pour augmenter la confidentialité des données clients
   - **Description** : "En tant qu'étudiant, je souhaite que les données me concernant dans la base de données soient chiffrées afin de protéger mes données personnelles sensibles". Hachage des données sensibles dans la base de données (mot de passe).
   - **Critères d'acceptation** : visualisation des données hachés dans la db
   - **Priorité** : F

   **US-6.2** : Accès restreint pour les étudiants
   - **Description** : "En tant qu'enseignant, je souhaite que les élèves ne puissent pas accéder à certaines pages afin d'empêcher toutes sortes de fraudes." Rendre accessibles certaines pages en fonction du rôle de l'utilisateur, créer un statut utilisateur dans la base de données. Une API de login sera nécessaire à la réalisation de cette User Story.
   - **Critère d'acceptation** : accès restreint pour les étudiants. Un étudiant ne doit pas être capable de mofifier les présences
   - **Priorité** : M

   **US-6.3** : Droit à l'oublie de l'utilisateur
   - **Description** : "En tant qu'utilisateur, je souhaite que les données me concernant soient effacées lorsque je n'utilise plus le site web afin de protéger mes données personnelles." Donner la possibilité à l'utilisateur de supprimer ses données personnelles dans la base de données. Une API DELETE sera nécessaire. Attention à tester cette fonctionnalité dans une base de données temporaire pour éviter une perte de données.
   - **Critère d'acceptation** : lorsque l'utilisateur souhaite effacer ses données, la DB est vidé de toutes données le concernant.
   - **Priorité** : F 

---
### EPIC 7 : Déploiement et Infrastructure

**US-7.1** : Déploiement de l'application
- **Description** :  En tant que développeur, je souhaite déployer l'application via des méthodes Ci/CD

- **Critères d'acceptation** : 
   - L'application est conteneurisée avec Docker et fonctionne.
   - Les services nécessaires (reconnaissance faciale, API, base de données) sont déployés de manière distincts.
   - L'application est accessible via une URL ou une adresse IP.
   - Tout es documenté.

- **Priorité** : H

**US-7.2** : Gestion de la base de données et des services associés.
- **Description** : “En tant que développeur, je souhaite gérer la base de données et les services associés afin de garantir la persistance et l’accessibilité des données.” Cela inclut la gestion des conteneurs, des services Web, du cache, et d’autres composants essentiels pour assurer une disponibilité continue et une performance optimale des données.

- **Critères d'acceptation** : La base de données et les services associés doivent être configurés, sécurisés, optimisés, documentés et accessibles via des API.

- **Priorité** : H

**US-7.3** : Configuration des services de gestion des caméras.

- **Description** : “En tant que développeur, je souhaite configurer l’infrastructure pour prendre en charge des fonctionnalités avancées afin de permettre une surveillance et une gestion efficaces des différents sites.” Cette infrastructure devra être capable d’accueillir un système qui prend en charge plusieurs caméras et localisations dans le futur.

- **Critères d'acceptation** : La préparation de l'infrastructure doit permettre le déploiement futur de l'application sur un Raspberry Pi ou un serveur local via Docker, avec les conteneurs et services prêts à être utilisés.

- **Priorité** : M

**US-7.4 : Mise en place d'un pipeline CI/CD pour l'application**:

- Description : En tant que développeur, je souhaite mettre en place un pipeline d'intégration et de déploiement continus (CI/CD) afin de faciliter les mises à jour de l'application et garantir une livraison rapide et fiable des nouvelles fonctionnalités.

- Critères d'acceptation :
   - Un pipeline CI/CD (par exemple, GitHub Actions, Jenkins) est configuré pour exécuter des tests, construire les images Docker et déployer l'application automatiquement.
   - Les tests incluent des vérifications d'intégrité du code, des tests unitaires, et des tests d'intégration.
   - Les mises à jour sont déployées sans interruption des services critiques (reconnaissance faciale, API, base de données).
   - Le pipeline est documenté et les logs sont accessibles pour le suivi des déploiements.

- Priorité : Haute (H)
---
### **EPIC 8 : Notifications et Alertes**

#### **US-8.1 : Alerter les enseignants en cas d'élèves absents ou en retard**

- **Description :**  
  En tant qu'enseignant, je dois recevoir une alerte lorsque des élèves sont absents ou en retard afin que je puisse gérer rapidement les présences en classe.

- **Critères d'acceptation :**
  - Une alerte est envoyée dans les 5 minutes après la détection d'une absence ou d'un retard.
  - L'alerte doit inclure le nom de l’élève et l’heure à laquelle il aurait dû être en classe.
  - L'enseignant reçoit les alertes via une application dédiée ou par email.

- **Priorité :** H (Haute)

- **Dépendances :** US-1.2 (Reconnaissance des visages des étudiants pour l'identification)

---

#### **US-8.2 : Informer les étudiants en cas d'absences répétées**

- **Description :**  
  En tant qu'étudiant, je dois recevoir une notification après plusieurs absences consécutives afin d’être informé de ma situation et incité à venir en classe régulièrement.

- **Critères d'acceptation :**
  - Une notification est envoyée à l'étudiant après un nombre défini d'absences (par exemple, 3 absences consécutives).
  - La notification doit rappeler à l'étudiant le nombre d'absences et l’importance de la régularité.
  - L'étudiant reçoit la notification sur son compte étudiant ou par email.

- **Priorité :** M (Moyenne)

- **Dépendances :** US-8.1 (Alerter les enseignants en cas d'élèves absents ou en retard)

---

#### **US-8.3 : Envoyer un rappel aux enseignants sur les présences des élèves**

- **Description :**  
  En tant qu'enseignant, je souhaite recevoir un rapport hebdomadaire sur l'état des présences et absences des élèves pour avoir une vue d'ensemble de la participation en classe.

- **Critères d'acceptation :**
  - L’enseignant reçoit un rapport chaque semaine avec la liste des élèves présents, absents ou en retard.
  - Le rapport est consultable via une application ou envoyé par email.
  - Le rapport doit être mis à jour en temps réel en fonction des événements de la semaine.

- **Priorité :** M (Moyenne)

- **Dépendances :** Aucune
---
### **EPIC 9 : Optimisation des Performances**

#### **US-9.1** : *Amélioration de la vitesse de traitement de la reconnaissance faciale*

- **Description :**  
En tant que développeur, je voudrait améliorer la vitesse de l'algorithme de reconnaissance faciale afin de réduire le temps entre la capture de l'image et l'identification de l'étudiant. Affin de rendre se traitement instantané.

- **Critères d'acceptation :**
  - Une détection instantané sur le flux vidéo le nom de la personnes.

- **Priorité :** F (Faible)

- **Dépendances :** Un algorithme de reconnaissance faciale lent

#### **US-9.2** : *Réduction de la latence entre la capture des images et l'enregistrement des présences*

- **Description :**  
En tant qu'enseignant, je veux que l'enregistrement des présences se fasse en temps réel, sans décalage perceptible, afin d'assurer une mise à jour instantanée des présences après la reconnaissance faciale. Le programme ne doit pas attendre la fin du flux vidéo affin de commencer la reconnaissance faciale

- **Critères d'acceptation :**
  - La latence entre la capture de l'image et l'enregistrement des présences ne doit pas dépasser 5 secondes.

- **Priorité :** F (Faible)

- **Dépendances :** 9.1 Amélioration de la vitesse de traitement de la reconnaissance faciale et un mvp complet de toutes les fonctionnalité des présence effectué

#### **US-9.3** : *Optimisation pour des configurations matérielles limitées*

- **Description :**  
En tant qu'Haute Ecole Ephec, je veux que l'application soit optimisée pour fonctionner efficacement sur des configurations matérielles limitées (comme un Raspberry Pi) afin de garantir la viabilité du projet sur des appareils à faible puissance et de donc réduire les coups d'installation dans chaque classe.

- **Critères d'acceptation :**
  - L'application doit fonction de manière stable (en dessous des 70% d'utilisation du CPU) sur un Raspberry pi

- **Priorité :** F (Faible)

- **Dépendances :** V1 du projet fini 

#### **US-9.4** : *Instalation du projet sur les serveurs ephec*

- **Description :**  
En tant qu'Haute Ecole Ephec, je veux que chaque classe soit équipé d'une caméra donc le flux vidéo est transmis par un LAN privé au serveur de l'EPHEC qui traite le tout et met à jours la base de donnée de présences 

- **Critères d'acceptation :**
  - Le LAN utilisé pour transférer le flux vidéo doit être prive et sécurité.
  - Il doit y avoir une caméra connecté dans chaque classe.
  - Le programme doit être optimisé affin de ne pas surcharger les serveurs.

- **Priorité :** F (Faible)

- **Dépendances :** V1 du projet fini

---
### **EPIC 10 : Gestion des Calendriers et des Horaires**

#### **US-10.1 : Intégration avec le calendrier des cours**
- **Description** : En tant qu’administrateur, je veux que le système soit intégré au calendrier des cours de l’école afin de synchroniser automatiquement les horaires de début et de fin des cours avec le système de gestion des présences.

- **Critères d'acceptation** :
  1. Le système est intégré avec le calendrier des cours via une API ou un fichier d'import (par ex. CSV ou Google Calendar).
  2. Les horaires de début et de fin des cours sont automatiquement importés et synchronisés.
  3. Le système active les caméras en fonction des horaires définis pour chaque classe.
  4. Les enseignants peuvent consulter les horaires synchronisés via l’interface.

- **Priorité** : F

#### **US-10.2 : Activation automatique des caméras à l’heure de début des cours**
- **Description** : En tant qu’administrateur, je veux que les caméras soient automatiquement activées et désactivées en fonction de l’horaire des cours pour optimiser les ressources et automatiser la prise de présence.

- **Critères d'acceptation** :
  1. Les caméras se déclenchent automatiquement 5 minutes avant le début du cours.
  2. Les caméras s'arrêtent automatiquement 10 minutes après la fin du cours.
  3. Les enseignants peuvent manuellement activer ou désactiver les caméras via l’interface s’ils le souhaitent.
  
- **Priorité** : F

#### **US-10.3 : Gestion des retards des élèves en fonction des horaires**
- **Description** : En tant qu'enseignant, je veux que le système puisse détecter les retards des élèves en fonction des horaires de début de cours afin de consigner ces informations dans la feuille de présence.

- **Critères d'acceptation** :
  1. Les élèves arrivant après l'heure de début du cours sont marqués comme « en retard ».
  2. Un seuil de tolérance pour les retards peut être défini par l’enseignant (par exemple 5 minutes).
  3. Les informations sur les retards sont visibles dans la feuille de présence et dans les rapports de statistiques.
  
- **Priorité** : F


#### **US-10.4 : Gestion des jours fériés et des annulations de cours**
- **Description** : En tant qu’administrateur, je veux pouvoir gérer les jours fériés, vacances et annulations de cours dans le calendrier afin que les caméras ne se déclenchent pas lors de ces jours non ouvrés.

- **Critères d'acceptation** :
  1. Les jours fériés et vacances peuvent être ajoutés ou importés dans le système (via fichier ou manuel).
  2. Les enseignants et administrateurs peuvent annuler des cours individuellement ou en série.
  3. Les caméras et les services de gestion des présences ne se déclenchent pas pendant les jours non ouvrés.

- **Priorité** : F


#### **US-10.5 : Suivi des présences par plage horaire**
- **Description** : En tant qu’administrateur, je veux pouvoir suivre les présences des élèves par plage horaire afin d’analyser la fréquentation des cours sur différentes périodes de la journée.

- **Critères d'acceptation** :
  1. Les rapports de présence incluent un filtrage par plage horaire (matin, après-midi, soir).
  2. Les administrateurs peuvent générer des statistiques basées sur les présences par tranche horaire.
  3. Les données peuvent être exportées pour analyse ultérieure.

- **Priorité** : F
