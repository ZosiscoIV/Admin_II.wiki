# TP5 : Configuration du service web public

Noms des auteurs : BONTEMS Antoine, SCHOONYANS Ann-Lore, LAMAND Cyril 

Date de réalisation : 23/03/2025

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 

# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec : 
- la configuration de base pour le premier site 

C'est la réalisation du Dockerfile et de la configuration de nginx.

![image](https://github.com/user-attachments/assets/fa48a000-f639-4a3c-8d51-882418c7f368)

![image](https://github.com/user-attachments/assets/3ed8b806-1b26-4502-870f-4478df1cf149)

![image](https://github.com/user-attachments/assets/6a2f094e-d3ed-4def-81af-543ebf47ea89)


- le Virtual Hosting

L'ajout de la page blog dans le Dockerfile et nginx.conf

![image](https://github.com/user-attachments/assets/f9c42ea9-9ff5-412d-b09a-f1e4b3d8e006)

![image](https://github.com/user-attachments/assets/0a38f01c-4271-49cc-9ff0-4ba241b1ea74)

![image](https://github.com/user-attachments/assets/84c784be-e73d-4867-8c8d-8ae82cab6a34)


- la configuration des logs.

![image](https://github.com/user-attachments/assets/17bb28f0-7b54-4fa5-9f29-80cd61d4025d)

Avec cette commande docker logs -f mon-serveur-nginx, on obtient:<br>

![image](https://github.com/user-attachments/assets/8eba0c66-7aa9-44f5-8d58-853973087f7c)


# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.

C'est la recherche de l'ip de la base de donnée: 

![image](https://github.com/user-attachments/assets/23fe9fde-ae2e-4321-8834-0735a1606ba4)

La connexion la base de donnée et l'affichage des données:

![image](https://github.com/user-attachments/assets/c31548ac-e822-4745-b144-211405314e00)

![image](https://github.com/user-attachments/assets/5d5cfcb5-32c6-419a-8174-8810c1171497)

Les différentes commandes pour monter les conteners php et nginx sont :

docker build -t mon-php .

docker run -d --name php --mount type=bind,source=/home/coco/tp5/www,target=/var/www/html/www mon-php

docker build -t mon-nginx .

docker run -p80:80 --name web --rm --mount type=bind,source=/home/coco/tp5/,target=/var/www/html/ -d mon-nginx

Voici le résultat: 

![image](https://github.com/user-attachments/assets/887ec2ed-ce60-415a-a545-2c18153b773b)

- Rédigez une procédure de validation et les scenarii qu'elle comporte.

Pour s'assurer que la base de donnée tourne bien, on peut le vérifier avec comme commande docker ps et docker logs mariadbtest. On peut aussi réaliser des tests qui voit si la connexion fonctionne correctement.
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 

On observe que les containers tournent bien: 

![image](https://github.com/user-attachments/assets/c39f7087-4d9a-4b81-b417-b99c7a74f394)

Dans les logs, on ne rencontre pas d'erreurs:

![image](https://github.com/user-attachments/assets/3f39ecf3-1fb9-4681-b484-af06e7c07cad)

Et on peut voir que les tests ne renvoient pas d'erreurs:

![image](https://github.com/user-attachments/assets/8d674091-6269-43c1-87a5-eaad41999cf6)

![image](https://github.com/user-attachments/assets/6362a00b-cae5-4a76-95c5-21056ce982bf)

On obtient donc bien la bonne page:

![image](https://github.com/user-attachments/assets/44c613ac-be03-4689-ab9e-32e49c5f7d03)

- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  

Voici la config du docker-compose :

![image](https://github.com/user-attachments/assets/951012b5-5898-4a4f-83e7-7b9df88dbb4c)

![image](https://github.com/user-attachments/assets/b1b3d084-952f-4272-a7a1-e735827b25e7)

Les différentes IP ont été changée pour que cela puisse se faire automatiquement (nginx.cong, test_db.php,product.php):

![image](https://github.com/user-attachments/assets/6f289abe-e9f9-4e0a-bd23-252438d0578a)

![image](https://github.com/user-attachments/assets/6f1d09f0-d2fb-4121-aedc-665666b42b32)

![image](https://github.com/user-attachments/assets/86bdf1b7-fb8c-44a1-85b6-6dad0eec97ed)

On voit que tout fonctionne correctement par les différents moyens pour tester:

![image](https://github.com/user-attachments/assets/e70cabf2-cb56-4310-a09b-5bce9520cadf)


![image](https://github.com/user-attachments/assets/442bca7a-f3ba-40dc-b1ce-833b03406dd8)

![image](https://github.com/user-attachments/assets/55621b3d-6a59-433e-937d-d4bec961fd7a)
