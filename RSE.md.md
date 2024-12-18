# 14. RSE

## Profils Ciblés

### **1. Utilisateurs principaux :**

#### **Enseignants :**
- **Rôle : Gestion quotidienne des présences et des groupes d'élèves.**
- Accès à une interface permettant de :
  - **Consulter en temps réel** les présences des élèves pour chaque session.
  - Modifier ou valider manuellement les présences détectées automatiquement (exemple : justification d'absences).
  - **Créer et gérer des groupes** d'élèves (classes fixes ou groupes dynamiques pour des activités spécifiques).
  - **Tirer un élève au hasard dans la liste** de présent ou dans toute la liste.
  - **Générer et exporter des rapports** de présences et des statistiques pour analyse ou partage.

#### **Administrateurs (Représentant l’établissement scolaire) :**
- **Rôle : Gestion et supervision globale du système.**
- Représentent l'école ou l'institution qui possède et gère le produit.
- Responsabilités principales :
  - Gestion des **comptes utilisateurs** (enseignants et élèves) : création, suppression, et définition des rôles.
  - Configuration des **paramètres du système** (exemple : paramètres de reconnaissance faciale, gestion des horaires).
  - Accès à des **données globales** de l’établissement, comme les statistiques consolidées sur les présences ou les retards.
  - Supervision du bon fonctionnement de l'application (technique et opérationnel).

### **2. Utilisateurs secondaires :**

#### **Élèves :**
- **Rôle : Utilisateurs passifs mais consultatifs.**
- Leur présence est automatiquement enregistrée via le système de reconnaissance faciale.
- Ils peuvent accéder à une interface pour :
  - **Consulter leurs présences et absences** dans un tableau personnel.
  - Voir des **justifications d'absence** ajoutées par les enseignants ou administrateurs.
  - Recevoir des notifications sur leur **statut d’assiduité**.

### **3. Établissement éducatif (niveau institutionnel) :**
- **Rôle : Bénéficiaire collectif des données et de l’automatisation.**
- Utilise les données pour :
  - **Suivi administratif global** des présences.
  - Production de **rapports statistiques** (par classe, par élève, par enseignant, etc.) pour optimiser les ressources pédagogiques.
  - Assurer la **conformité réglementaire** concernant la gestion des données personnelles.


## **Besoins du client pour le projet FaceX :**
### **1. Besoins fonctionnels :**
**Automatisation des présences :**
- Capturer les présences des élèves de manière automatique via un système de reconnaissance faciale, sans intervention manuelle répétée. (Attention l'intervention manuelle doit toujours être possible.)
- Identifier avec précision les élèves grâce à leur photo et leur nom affichés pour vérification visuelle.
- Offrir aux enseignants la possibilité de corriger ou valider manuellement les présences détectées.

**Gestion des groupes et interactions sociales :**
- Permettre la création et la gestion de **groupes d’élèves** :
  - Classes fixes.
  - Groupes temporaires ou spécifiques pour des activités collaboratives ou des projets.
- Fonctionnalité de **tirage aléatoire d’élèves** pour encourager les interactions sociales dans un cadre pédagogique (exemple : séparer des élèves en équipes de manière équitable).
- Afficher une **liste des élèves avec leurs photos et noms** pour faciliter l’identification et renforcer l’aspect humain dans l’enseignement.

**Tableau de bord pour le suivi des présences :**
- Interface permettant aux enseignants de :
  - **Consulter les présences en temps réel**.
  - Visualiser et exporter des **rapports détaillés** (absences, retards, justifications).
- Interface dédiée pour les élèves permettant de :
  - **Accéder à leur statut d’assiduité** (présences/absences) de manière privée.
  - Consulter les éventuelles **justifications** ajoutées par les enseignants.

### **2. Besoins techniques :**
**Fiabilité et rapidité :**
- Le système de reconnaissance faciale doit être précis, rapide et fonctionnel, même dans des conditions difficiles :
  - Différents niveaux de luminosité.
  - Angles variés de la caméra.

**Conformité aux réglementations :**
- Respect strict du **RGPD (GDPR)** pour garantir la confidentialité des données biométriques et personnelles des élèves.
- Gestion des **droits des utilisateurs** (droit à l’oubli, suppression des données).

**Simplicité d’intégration et d’utilisation :**
- Une **interface intuitive** pour les enseignants, administrateurs et élèves.
- Compatibilité avec les systèmes informatiques existants de l’école.

### **3. Besoins sociaux :**
**Renforcement des interactions sociales :**
- Créer des **groupes d’élèves dynamiques** pour promouvoir les échanges sociaux entre eux.
- Outils pour **mélanger les élèves** ou organiser des activités de groupe de manière équitable (tirage au sort aléatoire ou basé sur des critères).
- Favoriser une gestion humaine des présences en affichant des **photos et noms des élèves**, renforçant la connexion entre enseignants et étudiants.

### **4. Besoins organisationnels :**
**Gain de temps :**
- Automatiser les tâches répétitives (prise de présence, création de groupes) pour permettre aux enseignants de se concentrer sur l’enseignement.
  
**Suivi en temps réel et transparence :**
- Permettre un suivi en temps réel des retards et absences, accessible aussi bien aux enseignants qu’aux élèves.
- Assurer une communication claire des informations d’assiduité entre toutes les parties (enseignants, élèves, administration).
