# 11. Hébergement - Déploiement

## Coté Web

### Hébergement

#### Description de l'infrastructure d'hébergement
Le site web est développé avec **SolidJS**, un framework performant basé sur **Vanilla JavaScript** qui permet de créer des interfaces utilisateur réactives et efficaces. Pour structurer l'application, le projet utilise **SolidStart**, un meta-framework officiel de SolidJS (détails disponibles sur [start.solidjs.com](https://start.solidjs.com/)). SolidStart facilite la gestion du routage, du rendu côté serveur (SSR) et de l'intégration avec des API modernes.

Le site est hébergé sur **Netlify**, une plateforme serverless offrant des performances optimales grâce à son réseau mondial de CDN (Content Delivery Network) et sa simplicité d’intégration avec les workflows de développement modernes.

#### Configuration
- **Infrastructure :** Architecture serverless avec distribution des fichiers statiques et des actifs via un CDN global.
- **Base de données :** Le site utilise **Supabase**, une plateforme backend-as-a-service, pour la gestion des données en temps réel, des authentifications et des APIs RESTful.  
- **Variables d'environnement :** Pour connecter SolidStart à Supabase, deux variables sont définies dans Netlify :
  - `VITE_SUPABASE_URL=projecturl.supabase.co`
  - `VITE_SUPABASE_ANON_KEY=randomkey`
- **Domaines personnalisés :** Gestion simple des domaines personnalisés via Netlify, avec HTTPS automatisé grâce à Let's Encrypt.

---

### Déploiement

#### Description du processus de déploiement
- **Automatisation :** Le dépôt Git (par exemple, sur GitHub) est connecté à Netlify. Chaque commit ou merge dans la branche principale déclenche automatiquement un nouveau déploiement.  
- **Build process :** Netlify utilise la commande `vinxi build` (fournie par SolidStart) pour générer les fichiers statiques nécessaires.  
- **Variables d'environnement :** Les variables `VITE_SUPABASE_URL` et `VITE_SUPABASE_ANON_KEY` sont injectées dans l'environnement de build pour configurer correctement l'accès à Supabase.
- **Scripts CI/CD :** Netlify intègre un pipeline CI/CD intégré pour automatiser le processus de build et de déploiement sans scripts supplémentaires. Des hooks personnalisés peuvent être ajoutés si des étapes spécifiques sont nécessaires (par exemple, nettoyage, tests automatisés, etc.).
- **Previews automatiques :** Lorsqu'une pull request est créée sur le dépôt Git, Netlify déploie automatiquement une **version de prévisualisation** (preview) du site. Cela permet de tester les changements dans un environnement isolé avant de les fusionner dans la branche principale.
- **Rollback facile :** En cas de problème, Netlify propose un système de versions permettant de revenir instantanément à un déploiement précédent.

Cette configuration garantit un déploiement rapide, performant et entièrement automatisé, tout en exploitant au maximum les fonctionnalités modernes de SolidStart et Supabase.


## Côté Python

### Hébergement
Le code Python est hébergé localement sur un Raspberry Pi 4, équipé d’un écran LCD et d’une caméra Full HD. L’environnement d’exécution, contenant le script, est configuré directement sur le Raspberry et fonctionne en arrière-plan. Un fichier d’output est utilisé pour capturer les erreurs et les messages imprimés, jouant ainsi le rôle de journal des logs.

### Déploiement
Le Raspberry Pi étant connecté à mon réseau local (lui-même relié à Internet) et ne fonctionnant pas en continu, la mise en place d’un pipeline CI/CD classique s’avère complexe, notamment en raison de l’absence d’une adresse IP publique. Pour contourner cette limitation, des essais ont été réalisés avec AWS. Lors de l’allumage du Raspberry, celui-ci établit une connexion SSH vers un VPS. Grâce à cette connexion, le VPS effectue un reverse SSH vers le Raspberry. Ensuite, à chaque mise à jour sur la branche *main*, la pipeline déclenche le déploiement en passant par le VPS, qui se connecte ensuite au Raspberry via SSH. 