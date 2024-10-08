# 2. Description des besoins du Projet

## Contexte
Il n'est pas toujours évident pour les professeurs de prendre les présences en raison de plusieurs obstacles tels que :
- **Problèmes techniques** (outils défaillants, panne de matériel).
- **Manque de temps** lors des sessions chargées.
- **Oubli** ou mauvaise manipulation des outils de présence manuelle.
- **Retards** des élèves ou des professeurs.

Ces difficultés rendent la gestion des présences fastidieuse et peu fiable.

---

## Maquettes

![image](https://github.com/user-attachments/assets/66df67bc-1e5f-4f34-8b2b-d5f6d60130b7)
![image](https://github.com/user-attachments/assets/ee68b1a2-a5b9-48c4-8562-804ca8364022)
![image](https://github.com/user-attachments/assets/6183602d-a5bd-4025-94e1-bdb01ea4f75f)


---
## Description du besoin
Le besoin est de créer un système automatisé qui puisse :
- **Capturer les présences** des étudiants de manière fiable et rapide, sans intervention manuelle répétée.
- **Réduire les erreurs** liées aux oublis, aux retards ou aux mauvaises manipulations.
- **Optimiser le temps des enseignants** en automatisant la gestion des présences, leur permettant ainsi de se concentrer sur l'enseignement.
- **Assurer la confidentialité et la sécurité des données** conformément aux réglementations en vigueur (GDPR).

---

## Idée du projet
Le projet consiste à développer un système de **caméra de reconnaissance faciale** qui enregistre automatiquement la présence des étudiants lorsqu'ils entrent dans la salle de classe. Le système compare les visages capturés avec une base de données préexistante des étudiants inscrits pour valider leur présence ou leur absence.

**Fonctionnalités principales** :
1. **Capture d’image** via une(plusieurs) caméra(s).
2. **Reconnaissance faciale** pour identifier les étudiants présents.
3. **Enregistrement des présences** dans un tableau de bord accessible par les enseignants et administrateurs.
4. **Rapports de présences** avec options d’exportation pour une analyse plus poussée.
5. **Gestion des utilisateurs** pour ajouter ou modifier les profils des étudiants dans le système.
6. **Pouvoir créer des groupes d'élèves** toujours différent pour privilégier les rencontres.

---

## Objectif / valeur ajoutée du projet pour le client
L'objectif du projet est de **simplifier** et **fiabiliser** la gestion des présences grâce à une solution moderne et automatisée.

**Valeur ajoutée** :
- **Gains de temps** pour les enseignants, qui n'auront plus besoin de prendre les présences manuellement.
- **Réduction des erreurs humaines** liées à l'enregistrement manuel.
- **Suivi en temps réel** des présences et retards.
- **Système sécurisé et conforme aux réglementations**, garantissant la confidentialité des données personnelles (GDPR).

---

## Contraintes
Le projet doit répondre à certaines contraintes :
- **Techniques** :
  - La caméra et le système de reconnaissance faciale doivent être **précis** et **rapides** pour éviter tout retard dans le processus de validation.
  - Le système doit pouvoir fonctionner dans des environnements avec **différents niveaux de luminosité** ou **angles de caméra**.
  
- **Technologiques** :
  - Utilisation d'algorithmes de reconnaissance faciale **fiables** et respectueux des normes éthiques.
  - Intégration à une base de données sécurisée pour stocker les informations sensibles (données biométriques, présences,...).

- **Financières** :
  - Le coût du matériel (caméra, serveur) et du développement logiciel doit être **raisonnable** et adapté au budget disponible.
  
- **Réglementaires** :
  - Conformité avec les régulations de **protection des données (GDPR)**, incluant la gestion des droits des utilisateurs (droit à l'oubli, suppression des données).
  
- **Utilisateurs** :
  - Le système doit être **simple d'utilisation** pour les enseignants et administrateurs, avec une interface intuitive.
  - Le respect de la **vie privée** des étudiants doit être garanti, en assurant la transparence sur l’utilisation de leurs données.
