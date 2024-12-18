# 8. Architecture / Schémas

### A. Schémas de fonctionnement
![image](https://github.com/user-attachments/assets/db0232ce-28e5-4966-b038-622bd31e9223)

### B. Conception de la DB
![image](https://github.com/user-attachments/assets/feedb3c7-9712-46b6-aff3-5691a8a4855e)

**Tables explication :**

- **Attendence :** liste des présence de chaque étudiant avec le cours, l'heure, status, mode
- **Class_block :** liste des déroulé classe avec le début du cours, la fin du cours, le id du cours et le local. Tout cela donne sur un block ID unique qui permet de mètre les étudiants présent pour cette classe.
- **Course_instuctors :** liste des profs qui donne le cours x
- **Courses :** liset des cours et de leur ID
- **Local :** liste de locaux
- **Students_courses :** connecte les étudiants et les cours auquel ils participent
- **Users :** Liste des users (étudiants/profs), avec leur nom, prénom, rôle, matricule, email et face_data
- **Shedule :** Horaire des cours affin de créer les  class_block

### C. API Documentation
Notre documentions se fait dans supabase qui à une interface qui nous aide à gérer cela 
https://supabase.com/dashboard/project/onhcyopzqgihsonkdwcb/api