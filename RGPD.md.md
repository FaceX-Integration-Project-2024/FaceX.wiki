# 13. RGPD

Afin de garantir la conformité de notre projet avec le RGPD, la réglementation européenne sur la protection des données, plusieurs points doivent être pris en compte lors de sa mise en place.

**1. Collecte des données**

Dans le cadre de notre projet, nous avons fait en sorte de limiter au maximum la quantité d'informations personnelles collectées. Ainsi, une seule photo de l'étudiant est nécessaire affin de faire de la reconnaissance faciale, et celle-ci peut être issue de la carte d'étudiant, déjà en possession de l'EPHEC. Cela nous évite de devoir recueillir des informations supplémentaires. Dans notre projet nous ne collection à aucun moment le flux vidéo, nous traitons juste de la reconnaissance faciale en temps réelle sur le rasberry pi affin de retourner l'email de étudiants présent

**2. Traitement des données**

Pour traiter les images des étudiants et leurs informations personnelles (e-mail, horaires, etc.), nous devons obtenir leur accord. Nous proposons d’ajouter une clause spécifique dans les conditions générales de l’EPHEC. Cette clause expliquera clairement les finalités pour lesquelles les données sont utilisées et précisera que leur usage sera strictement limité au nécessaire.

Plus concrètement, dans le projet, les données seront traitées comme suit : nous récupérons les images des étudiants dans Supabase. Celles-ci sont transférées vers le Raspberry Pi, qui les traite et transforme l'image en face_data, une suite de nombres permettant de reconnaître l'étudiant. L'image dans le Raspberry Pi est ensuite supprimée, et la face_data est sauvegardée dans Supabase. Ensuite, seule la suite de nombres face_data sera transférée sur le réseau et utilisée pour éviter une fuite de l'image de l'étudiant. Au niveau du site, nous récupérons uniquement les données nécessaires du client (e-mail, photo, nom, présence, etc.) côté client. Le tout est, bien sûr, chiffré avec TLS.


**3. Droits des étudiants**

Conformément au RGPD, les étudiants et les professeurs ont le droit :

D’accéder à leurs données personnelles : Nous avons prévu dans notre programme une interface dédiée où les étudiants pourront se connecter pour consulter leurs données, modifier leur photo et visualiser toutes les informations associées à leur profil.
Au droit à l’oubli : Ce droit sera respecté lorsque l’étudiant quittera l’EPHEC, car les données doivent être conservées tant que la personne est active dans l’institution.

**4. Sécurisation des données**

Pour éviter toute fuite de données, toutes les communications contenant des informations sensibles seront chiffrées à l’aide de TLS (Transport Layer Security).

**5. Sous-traitance**

En vertu de l’article 28 du RGPD, nous devons respecter des normes strictes concernant les sous-traitants que nous utilisons, notamment Supabase.
Selon l'article 28.3, un contrat doit être établi pour :

Définir les responsabilités concernant la sauvegarde des données (images, noms, etc.).
Préciser l’objet et la durée de la conservation des données, ainsi que la nature et la finalité du traitement.
Nous devrons également vérifier que Supabase ne fait pas appel à d’autres sous-traitants pour le traitement des données sans notre accord explicite.