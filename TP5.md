# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 

# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec : 
- la configuration de base pour le premier site <br>
C'est la réalisation du Dockerfile et de la configuration de nginx.<br>
![image](https://github.com/user-attachments/assets/fa48a000-f639-4a3c-8d51-882418c7f368)
![image](https://github.com/user-attachments/assets/3ed8b806-1b26-4502-870f-4478df1cf149)
![image](https://github.com/user-attachments/assets/6a2f094e-d3ed-4def-81af-543ebf47ea89)


- le Virtual Hosting<br>
L'ajout de la page blog dans le Dockerfile et nginx.conf<br>
![image](https://github.com/user-attachments/assets/f9c42ea9-9ff5-412d-b09a-f1e4b3d8e006)
![image](https://github.com/user-attachments/assets/0a38f01c-4271-49cc-9ff0-4ba241b1ea74)
![image](https://github.com/user-attachments/assets/84c784be-e73d-4867-8c8d-8ae82cab6a34)


- la configuration des logs.<br>
![image](https://github.com/user-attachments/assets/17bb28f0-7b54-4fa5-9f29-80cd61d4025d)<br>
Avec cette commande docker logs -f mon-serveur-nginx, on obtient:<br>
![image](https://github.com/user-attachments/assets/8eba0c66-7aa9-44f5-8d58-853973087f7c)


# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  



