# 10. Sécurité

### Analyse des risques
Décrire les risques de sécurité identifiés et les contre-mesures mises en place.

### Résultats des analyses
- Résultat des tests de sécurité avec des outils adaptés.


***


La sécurité de notre site web repose sur plusieurs mécanismes robustes pour garantir la confidentialité, l’intégrité et la disponibilité des données.

### 1. Authentification via un compte Microsoft

Pour la gestion de l’authentification, nous nous appuyons sur les services sécurisés de Microsoft. Les utilisateurs accèdent au site en utilisant leur compte Microsoft, ce qui signifie que l’authentification bénéficie de toutes les protections intégrées au système Microsoft. Ces protections incluent notamment :

Authentification multifacteur (MFA) : Les utilisateurs peuvent sécuriser leur compte avec des couches supplémentaires, comme des applications de vérification ou des codes SMS.

Détection des menaces : Microsoft surveille et détecte les activités suspectes en temps réel.

Conformité et sécurité : Les services Microsoft respectent les standards de sécurité internationaux tels que ISO 27001, SOC 2, et RGPD. En utilisant ce système, nous déléguons les responsabilités de gestion des identifiants et de la sécurité associée à une solution robuste et largement adoptée.

### 2. Sécurité et gestion des données via Supabase

Pour garantir que chaque utilisateur accède uniquement aux informations qui le concernent, nous utilisons la sécurité intégrée de Supabase. Supabase fournit des mécanismes avancés pour filtrer et afficher les données selon l'identité de l'utilisateur connecté.

Contrôles basés sur l'utilisateur : La plateforme associe automatiquement chaque session utilisateur à un identifiant unique, permettant de restreindre l’accès aux données pertinentes.

Sécurisation des API : Les communications entre notre application et la base de données sont sécurisées grâce à des tokens d’authentification qui vérifient l’identité et les permissions de l'utilisateur à chaque requête.

Audit et surveillance : Supabase offre des journaux d’audit pour suivre les activités sur les données, garantissant une traçabilité complète des accès et modifications.

### 3. Row-Level Security (RLS) pour les tables et les buckets

Pour renforcer la sécurité des données stockées, nous avons mis en place des politiques de sécurité au niveau des lignes (Row-Level Security ou RLS) sur toutes les tables de notre base de données ainsi que sur les buckets de stockage. Ces politiques permettent de contrôler l'accès aux données avec une précision granulaire :

RLS sur les tables : Chaque table dispose de règles strictes qui définissent quelles lignes un utilisateur peut lire, modifier ou supprimer, en fonction de son identifiant unique. Par exemple, un utilisateur ne peut consulter que ses propres enregistrements sans jamais avoir accès aux données des autres utilisateurs.

RLS sur les buckets : Les fichiers stockés dans les buckets de Supabase sont protégés par des règles similaires. Seul l’utilisateur authentifié et autorisé peut accéder à ses fichiers. Toute tentative d'accès non autorisé est automatiquement bloquée.

Gestion centralisée des politiques : Les règles RLS sont maintenues directement dans la base de données, ce qui garantit leur cohérence et leur application systématique à toutes les requêtes, quel que soit le client utilisé pour accéder aux données.

### Conclusion

En combinant les services de sécurité avancés de Microsoft pour l’authentification, les capacités de gestion des accès et de sécurité des données offertes par Supabase, ainsi que l'application rigoureuse des règles RLS, nous assurons une sécurité optimale pour notre site web. Ces mécanismes minimisent les risques de fuite ou d’accès non autorisé, tout en garantissant une expérience utilisateur fluide et conforme aux standards de sécurité modernes.

