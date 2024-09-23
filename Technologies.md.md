# 6. Technologies

### Reconnaissance Faciale et Capture d'Image**
Outils capables de capturer des images à partir des caméras et de les traiter pour la reconnaissance faciale.

- **Langage :**
  - **Python** : pour la partie reconnaissance faciale, en raison de ses bibliothèques robustes dans le traitement d'images.
  
- **Bibliothèques :**
  - **OpenCV** : pour la capture d'image et le traitement vidéo en temps réel.
  - **Dlib** ou **Face_recognition** : pour la reconnaissance faciale (algorithmes de détection et de comparaison des visages).
  
- **Matériel :**
  - **Caméras compatibles avec Raspberry Pi** ou des caméras IP standard.
  - **Raspberry Pi** : pour un système embarqué léger (ou serveur local).

### Backend et Gestion des Données**
Le backend gérera l'application métier : l’enregistrement des présences, la gestion des utilisateurs, et la sécurité des données.

- **Langage :**
  - **Python** (via Flask ou Django) : pour développer des APIs RESTful qui traiteront les présences, les utilisateurs et la gestion des calendriers.

- **Base de données :**
  - **PostgreSQL** : pour stocker les données des présences, des utilisateurs, et des images (indexation des visages).
  - **SQLite** : peut être une option pour un système plus léger, localisé sur Raspberry Pi.

- **Technologie de Conteneurisation** :
  - **Docker** : pour isoler et faciliter le déploiement du backend et des services associés (base de données, APIs).

### Interface Utilisateur (Frontend)**
L’interface utilisateur permettra aux enseignants et administrateurs d’accéder aux présences, aux statistiques et à la gestion des profils.


### Sécurité et Authentification**
Pour sécuriser les données personnelles et garantir la conformité au RGPD, plusieurs technologies de sécurité sont nécessaires.

- **Authentification et Autorisation**
  
- **Chiffrement des données**

- **Contrôles d'accès :**
  - Mise en place de rôles utilisateurs avec des droits différenciés (enseignants, administrateurs).

### Déploiement et Infrastructure**
Le déploiement de l’application nécessite des technologies capables de gérer le serveur et l’infrastructure réseau.

- **Serveur de Déploiement :**
  - **Raspberry Pi** : pour un serveur embarqué local, peu coûteux et léger.
  - **Serveur Cloud (AWS, Google Cloud, Azure)** : pour un déploiement à plus grande échelle et plus robuste.

- **Orchestration de Conteneurs :**
  - **Docker Compose** : pour orchestrer les services backend et base de données sur le Raspberry Pi.
  
- **Serveur Web :**

- **Automatisation et CI/CD :**
  - **GitHub Actions** : pour automatiser le déploiement continu et les tests.

### Rapports et Statistiques**
Le système de reporting et de visualisation des statistiques des présences nécessitera des outils pour générer des rapports et exporter les données.

- **Librarie de visualisation** :
  - **Chart.js** ou **D3.js** : pour visualiser les données sous forme de graphiques et de tableaux dans l'interface utilisateur.
  
- **Export de Données :**
  - **Pandas** (Python) pour générer des rapports CSV ou Excel à partir des données de présences.

---

### **Résumé des Technologies**

| **Partie**                      | **Technologies**                                                                                          |
|----------------------------------|------------------------------------------------------------------------------------------------------------|
| **Reconnaissance faciale**       | Python, OpenCV, Dlib/Face_recognition, Raspberry Pi, Caméras                                                |
| **Backend et gestion des données**| Python (Flask/Django), PostgreSQL/MySQL, Docker, Cloud Storage (ou local)                                  |
| **Frontend**                     | React.js/Vue.js, Bootstrap/Material UI, Axios/Fetch API                                                     |
| **Sécurité**                     | OAuth2/JWT, SSL/TLS, AES/RSA                                                                               |
| **Déploiement et infrastructure**| Docker, Nginx/Apache, Raspberry Pi, Serveur Cloud (AWS, GCP, Azure), GitHub Actions/Jenkins                 |
| **Rapports et statistiques**     | Chart.js/D3.js, Pandas, CSV/Excel export                                                                   |
