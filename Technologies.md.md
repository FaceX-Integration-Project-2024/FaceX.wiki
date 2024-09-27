# 6. Technologies

### **Reconnaissance Faciale et Capture d'Image**
Outils capables de capturer des images à partir des caméras et de les traiter pour la reconnaissance faciale.

- **Langage :**
  - **Python** : pour la partie reconnaissance faciale, en raison de ses bibliothèques robustes dans le traitement d'images.
  
- **Bibliothèques :**
  - **OpenCV** : pour la capture d'image et le traitement vidéo en temps réel.
  - **Dlib** ou **Face_recognition** : pour la reconnaissance faciale (algorithmes de détection et de comparaison des visages).

- **Matériel :**
  - **Caméra** reliée au Raspberry Pi pour la capture d'images en temps réel.
  - **Raspberry Pi** : Contiendra tout ce qui concerne le Machine Learning et la reconnaissance faciale en Python.

### **Backend et Gestion des Données**
Le backend gérera l'application métier : l’enregistrement des présences, la gestion des utilisateurs et la sécurité des données.

- **Langage :**
  - **Python** : pour développer les APIs RESTful qui traiteront les présences, les utilisateurs et la gestion des calendriers.

- **API et Base de Données :**
  - **Supabase** : API et base de données (PostgreSQL) hébergée pour gérer toutes les données des présences, utilisateurs et images.

- **Technologie de Conteneurisation :**
  - **Docker** : pour isoler et faciliter le déploiement du backend et des services associés (Supabase, Machine Learning).

### **Interface Utilisateur (Frontend)**
L’interface utilisateur permettra aux enseignants et administrateurs d’accéder aux présences, aux statistiques et à la gestion des profils.

- **Framework :**
  - **Solid JS** : pour le développement de l'interface utilisateur côté client.
  
- **Déploiement :**
  - **Vercel** : pour le déploiement du frontend, assurant une interface rapide et optimisée.

### **Sécurité et Authentification**
Pour sécuriser les données personnelles et garantir la conformité au RGPD, plusieurs technologies de sécurité seront implémentées.

- **Authentification et Autorisation :**
  - **OAuth2** et **JWT** : pour la gestion sécurisée des sessions utilisateurs.

- **Chiffrement des données** : 
  - Chiffrement des données sensibles dans la base de données (AES/RSA).
  
- **Contrôles d'accès :**
  - Mise en place de rôles utilisateurs avec des droits différenciés (enseignants, administrateurs).

### **Déploiement et Infrastructure**
Le déploiement de l’application nécessitera des technologies capables de gérer le serveur, l’API et l’infrastructure réseau.

- **Serveur de Déploiement :**
  - **Raspberry Pi** : pour le développement local du système embarqué.
  - **Vercel** : pour l'hébergement de l'interface frontend.
  - **Supabase** : pour le backend (API et base de données).

- **Orchestration de Conteneurs :**
  - **Docker Compose** : pour orchestrer les services backend et machine learning sur le Raspberry Pi.

### **Automatisation et CI/CD**
Pour garantir une intégration et un déploiement continu :

- **Outils :**
  - **GitHub Actions** : Pour les tests automatisés, l’intégration continue, et le déploiement des services.
  - **Jenkins** : Pour le pipeline CI/CD plus avancé sur le Raspberry Pi ou le serveur de déploiement.

### **Rapports et Statistiques**
Le système de reporting et de visualisation des statistiques des présences utilisera des outils permettant de générer des rapports et d’exporter les données.

- **Librairies de visualisation** :
  - **Chart.js** ou **D3.js** : pour visualiser les données sous forme de graphiques et de tableaux dans l'interface utilisateur.

- **Export de Données :**
  - **Pandas** (Python) : pour générer des rapports CSV ou Excel à partir des données de présences.

---

### **Résumé des Technologies**

| **Partie**                          | **Technologies**                                                                                         |
|-------------------------------------|---------------------------------------------------------------------------------------------------------|
| **Reconnaissance faciale**          | Python, OpenCV, Dlib/Face_recognition, Raspberry Pi, Caméras                                             |
| **Backend et gestion des données**  | Python (Flask), Supabase (API et base de données PostgreSQL), Docker                                     |
| **Frontend**                        | Solid JS, Vercel                                                                                        |
| **Sécurité**                        | OAuth2/JWT, SSL/TLS, AES/RSA                                                                             |
| **Déploiement et infrastructure**   | Docker, Docker Compose, Raspberry Pi, Vercel, GitHub Actions, Jenkins                                    |
| **Rapports et statistiques**        | Chart.js/D3.js, Pandas, Export CSV/Excel                                                                 |
