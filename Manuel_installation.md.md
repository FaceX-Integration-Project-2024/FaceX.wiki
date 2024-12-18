# 16. Manuel d'installation

## Guide d'installation de la partie reconnaissance faciale en Python

### Installation du projet sur votre ordinateur

1. **Cloner le projet**  
   Ouvrez une invite de commande dans le dossier de votre choix et exécutez :  
   ```bash
   git clone https://github.com/FaceX-Integration-Project-2024/FaceX-FaceRecognition
   ```  
   Cela créera un dossier contenant tous les fichiers du projet Python.

2. **Créer un environnement virtuel**  
   Assurez-vous que `venv` est installé sur votre machine. Ensuite, dans le dossier créé précédemment, exécutez :  
   ```bash
   python -m venv env
   ```  
   Cela crée un environnement virtuel appelé `env`.

3. **Activer l'environnement virtuel**  
   Pour entrer dans l’environnement virtuel, utilisez la commande suivante :  
   ```bash
   .\env\Scripts\activate
   ```  

4. **Installer les dépendances**  
   Installez les dépendances nécessaires au projet :  
   ```bash
   pip install -r requirements.txt
   ```  

5. **Lancer le programme**  
   Une fois l’installation terminée, vous pouvez lancer le programme de reconnaissance faciale pour le local de test L217 avec la commande suivante :  
   ```bash
   python main.py
   ```  
   Assurez-vous d’exécuter cette commande depuis une invite de commande où l’environnement virtuel est activé.

### Pourquoi utiliser un environnement virtuel ?  
L’utilisation d’un environnement virtuel permet de :  
- Éviter de surcharger la racine de votre ordinateur avec les dépendances du projet.  
- Réduire les risques de conflits entre les bibliothèques utilisées par différents projets.  


## Guide d'installation de la partie web


### Prérequis

1. **Node.js** (Version 18 ou supérieure recommandée)
2. **PNPM** (Gestionnaire de paquets performant)
3. Accès à un terminal ou une invite de commande
4. URL et clé API de Supabase (nécessaires pour le fichier `.env`)

---

### Étapes d'installation

### 1. **Cloner le projet**

Choisissez un dossier où vous souhaitez télécharger le projet. Ouvrez une invite de commande à cet emplacement et exécutez la commande suivante :

```bash
https://github.com/FaceX-Integration-Project-2024/FaceX.git
```

Cela téléchargera le dépôt GitHub dans un sous-dossier nommé `FaceX`.

---

### 2. **Configurer le fichier `.env`**

Créez un fichier `.env` à la racine du projet pour y stocker les informations sensibles. Ce fichier doit contenir les paramètres suivants :

```env
VITE_SUPABASE_URL=<votre_url_supabase>
VITE_SUPABASE_KEY=<votre_clé_supabase>
```

Remplacez `<votre_url_supabase>` et `<votre_clé_supabase>` par les valeurs fournies par votre projet Supabase.

---

### 3. **Installer Node.js et PNPM**

#### Windows
1. Téléchargez et installez [Node.js](https://nodejs.org/) (choisissez la version LTS).
2. Ouvrez PowerShell ou une invite de commande en tant qu'administrateur.
3. Installez PNPM avec la commande suivante : 
```bash
npm install -g pnpm
```
#### Linux
1. Installez Volta ou un autre gestionnaire de paquet Linux :
```
curl https://get.volta.sh/ | bash
```
2. Installez Node.js via Volta : 
```
volta install node
```
3. Installez PNPM via Volta : 
```
volta install pnpm
```
#### macOS
1. Installez Node.js avec [Homebrew](https://brew.sh/) :
```
brew install node
```
2. Installez PNPM avec la commande suivante :
```
npm install -g pnpm
```

### 4. **Installer les dépendances du projet**
1. Naviguez à la racine du projet cloné :
```bash
cd FaceX
```
2. Installez les dépendances avec PNPM :
Cette commande installera toutes les dépendances listées dans le fichier `package.json`.
```bash
pnpm install
```
---

### 4. **Lancer le programme**

Une fois les dépendances installées, lancez le projet en mode développement avec la commande suivante :

```bash
pnpm run dev
```

Cela démarrera le serveur de développement. Vous pourrez accéder à l'application via l'URL indiquée dans le terminal (généralement [http://localhost:3000/](http://localhost:3000)).

---

### Notes supplémentaires

- **Problèmes courants :** Si vous rencontrez des erreurs lors de l'installation, vérifiez que vous avez les bonnes versions de Node.js et PNPM.
- **Documentation :** Consultez la documentation officielle de [PNPM](https://pnpm.io/) et de [Node.js](https://nodejs.org/) pour plus d'informations.
- **Support :** En cas de problème, n'hésitez pas à ouvrir une issue sur le dépôt GitHub du projet.






