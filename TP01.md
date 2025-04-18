
Noms des auteurs :  BONTEMS Antoine, SCHOONYANS Ann-Lore, LAMAND Cyril

Date de réalisation : 13/02/2025


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

Le client Docker recherche en local si l'image ```hello-world``` existe, comme ce n'est pas le cas, il demande au daemon d'aller la lui chercher et puis l'exécute, ce qui produit le message en console "Hello from Docker! <br>
This message shows that your installation appears to be working correctly."


### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? <br> b445e112c798
2. Quel est son nom ? <br> laughing_borg
3. Quel est son état ? <br> Exited (0) 15 minutes ago
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait? <br> hello-world | L'image vient du Docker Hub, dans ```library/hello-world```
5. Quelle commande le container a-t-il exécuté? <br> "/hello"
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? <br> /

### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? <br> La liste des images présentes en local
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique. <br> /
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! <br> 
![image](https://github.com/user-attachments/assets/2eaee567-7e37-4db9-9f19-8c20a6b15d9c)


## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? <br> ```i``` pour pouvoir interagir avec le container et ```t``` pour faire du terminal un shell
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? <br> bash
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? <br> 
![image](https://github.com/user-attachments/assets/a480fdb3-82af-4331-88de-8efd1bd63dc5)

4. Avec quel utilisateur êtes-vous loggé? <br> root
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? <br> 
![image](https://github.com/user-attachments/assets/00ae43e2-8bec-4e60-8d58-adfcc46c39d8)


### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? <br> 
![image](https://github.com/user-attachments/assets/bad1f8fc-c3b8-46e0-92dc-f8c93f89ad4c)

2.  Votre container a-t'il des **ports** ouverts?  <br> non : <br>
![image](https://github.com/user-attachments/assets/b8a146fe-31b9-4a83-b168-66650d4b08ab)



### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. <br> Le container est ouvert sur le port 80, comme illustré ci-dessous : <br> ![image](https://github.com/user-attachments/assets/d9f4a4bb-4c8f-49d1-837a-bc7285c22cc2)
![image](https://github.com/user-attachments/assets/deb43cd5-4f14-4ccb-a2fc-c3d0101d4245) <br>
la commande ```docker run -p 80:80 --name mon-serveur-web nginx``` permet de mapper le port 80 de la machine hôte (<b>80</b>:80) au port 80 du container (80:<b>80</b>). <br>
Une fois cela fait, le serveur web est accessible depuis l'extérieur du container : <br>
![image](https://github.com/user-attachments/assets/b8eca472-f0bf-451b-9866-cc5433c0a2e1)




## 3. Construire des images
![image](https://github.com/user-attachments/assets/84b41222-89e0-4335-afe6-55035db83316)


### 3.1. Figer un container 


### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache
![image](https://github.com/user-attachments/assets/8bff4abc-4a99-4160-8b22-9d9dee41f3c6)


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? <br> le port 53 du container est redirigé vers un port libre de l'hôte, le port 53 et 5353 étant déjà occupé, il est ici sur le port 5354
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. <br> La requête part bien vers le resolveur spécifié dans la config du container. <br>
![image](https://github.com/user-attachments/assets/e07f1c41-2c18-494b-a3b4-0011785b2df6)


### 4.3. Container avec script Python <br>
![image](https://github.com/user-attachments/assets/33afb3da-a7ed-4e84-936d-f5b9d7a61f61)
