# 9. Testing

### A. Tests unitaires
**Description des tests unitaires effectués :**  
Nous avons implémenté des tests unitaires pour vérifier le bon fonctionnement des fonctions principales liées à la reconnaissance faciale. Voici un résumé des tests effectués :

1. **`studentsImgToFaceData` :**
   - Vérification que la fonction retourne un tableau valide de données faciales pour un email existant.
   - Vérification que la longueur des données faciales est correcte (128 dimensions).
   - Vérification que les données sont de type numérique.
   - Vérification que la fonction retourne `None` pour un email invalide.

2. **`recognize_faces` :**
   - Vérification que la fonction identifie correctement un visage dans une image.
   - Vérification que la fonction détecte les visages déjà enregistrés dans une liste d'assiduité existante.
   - Vérification que la fonction retourne `False` lorsqu'un visage inconnu est présenté.

3. **`checkFaceDataValidity` :**
   - Vérification que les données faciales sont valides et respectent les dimensions requises.
   - Vérification que la fonction retourne `False` pour des données faciales incorrectes ou des utilisateurs inexistants.

### B. Tests d'intégration
**Description des tests d'intégration :**  
Un tests d'intégration à été réalisés pour vérifier la cohérence entre les différents modules, notamment :
- **checkFaceDataValidity**
  - Validation que les images fournies sont correctement converties en données exploitables par les modèles de reconnaissance faciale lors de la récupération des images des étudiants du cours qui à lieu actuellement.

### C. Tests End-to-End
**Démarches à suivre pour faire des test End-to-End de connectivité:**  
1. Voir sur le site web à l'aide d'une connexion prof le cours actuel avec tous les étudiants mis en non présent.
2. lancer le rasberry pi sur le bon local auquel le cours se passe
3. Passer en tant qu'élevé devant la caméra pour quelle détecte sa présence.
4. Analyser sur le site web si la présence de l'étudiant à été mis à jours

### D. Tests physiques
**Démarche à suivre pour faire les test physique :**
1. Lancer le rasberry py (petite lumières rouge affin de montrer que le Raspberry tourne bel et bien)
2. Vérifier la connection de la caméra avec une petite lumiere bleu qui devrait s'allumer
3. Quand un étudiant passe devant la caméra pour quelle détecte sa présence, un petit message de bienvenue doit s'afficher sur l'écran LCD connecté.

