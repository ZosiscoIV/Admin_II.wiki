# TP6 : Sécurisation du service web public

Noms des auteurs : BONTEMS Antoine, SCHOONYANS Ann-Lore, LAMAND Cyril 

Date de réalisation : 27/03/2025-30/03/2025

# 2. Sécurisation serveur

La sécurisation à bien été réalisée.

# 3. Sécurisation des données

## 3.1. Isolation de la base de données

- Documentez ici les modifications effectuées sur votre infrastructure pour isoler la base de données.  
- Etablissez une procédure de validation de l'isolation de la base de données.

On a mis en place les variables d'environnement ainsi que séparer le réseau en deux parties distinctes dans le docker-compose :

![image](https://github.com/user-attachments/assets/4b0c443e-ec6b-4cdb-86c8-c6786c8cef17)

![image](https://github.com/user-attachments/assets/c518c294-d6ef-4a46-975f-dc0edf61a836)

On peut voir que le web peut faire un ping vers php mais pas vers la db :

![image](https://github.com/user-attachments/assets/0e401225-a07d-48d9-b0bd-9d21fe2d7ea5)

Et le php sait pinguer la db :

![image](https://github.com/user-attachments/assets/89a8280e-57c5-4d21-a0f5-597282f33c8e)



## 3.2. Configuration d'un utilisateur non privilégié

- Documentez les modifications effectuées
- Proposez une procédure de validation du fait que le serveur web ne peut pas effectuer d'opération dangereuse sur la DB. 

On a ajouté dans woodytoys.sql le nouvel utilisateur :

![image](https://github.com/user-attachments/assets/b21b7fa8-8273-4187-8783-42f662988c26)

Ainsi que rajouter le fichier my-resolv.cnf :

![image](https://github.com/user-attachments/assets/3616fa2a-a918-4036-ad75-47a875ce1ba5)

Afin de s'assurer que les privilèges soient corrects on peut réaliser des tests.

## 3.3.  Backup de la DB

- Documentez la procédure de backup de votre base de données. 
On a réalisé cette commande :

docker exec tp6_db_1 mariadb-dump --all-databases -uroot -p"mypass"> /home/moiwesh/tp6/all-databases.sql

Cela permet de faire une sauvegarde de toutes les bases de données qu'on redirige vers /home/moiwesh/tp6 et ce fichier s'appellera all-databases.sql.

![image](https://github.com/user-attachments/assets/e9109c63-5747-45d1-a4b7-b507a08f3425)

- Si vous avez réalisé le bonus proposé, documentez-le et prouvez son fonctionnement.  

  

## 3.4. Logs de la DB

Pour accéder aux logs de la db, on fait : docker logs tp6_db_1 :

![image](https://github.com/user-attachments/assets/e6dc8575-fa3c-49d7-af0c-c423a3895b6c)

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

![image](https://github.com/user-attachments/assets/c4888a7c-ad3a-4c7f-b42c-e20da9c8c807)

{: .question }
>Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence.  

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

Dans le fichier nginx.cnf on a fait en sorte qu'il écoute sur le port 443 et que si on essaye d'accéder à partir du port 80, il était redirigé vers le port sécurisé.

![image](https://github.com/user-attachments/assets/506a7df8-5293-4ca3-843a-b6c1ae17abc6)

Dans le docker-compose, on a fait en sorte qu'il prenne le certificat en compte.

![image](https://github.com/user-attachments/assets/52a62c2e-03e8-4750-a54b-f9d7a445ac61)

On peux voir que le navigateur interprète cela comme une connexion pas privée mais que cela peut quand même fonctionner.

![image](https://github.com/user-attachments/assets/03a0d098-3ce0-4c6a-afa3-f14a1d58f499)

![image](https://github.com/user-attachments/assets/23ba7e39-143f-44c4-9f9b-c24f152b5e37)

## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.  

1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 

![image](https://github.com/user-attachments/assets/be682527-71c0-4cc8-b163-6a763c7fedf4)

	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge

![image](https://github.com/user-attachments/assets/60b06f6c-80e0-4fda-8f71-8a028c5a2a89)
![image](https://github.com/user-attachments/assets/50476b6d-b6ce-4850-a47f-dc1e1462959b)


	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 

![image](https://github.com/user-attachments/assets/1d09ac03-98f5-4d8e-b996-85f193db5b33)

	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 
Il y a 3 parties: 

![image](https://github.com/user-attachments/assets/70bdc8cd-5a75-4f13-aab3-dcf770b83773)

	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?

Ils sont stockés dans etc/letsencrypt/live/www.l2-7.ephec-ti.be

>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 
![image](https://github.com/user-attachments/assets/2b33bdc1-42a3-44e2-bb4f-a39bb76ab98f)

>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur

![image](https://github.com/user-attachments/assets/8dac0c11-30d8-4000-a240-b2c688a6f78e)

>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 

![image](https://github.com/user-attachments/assets/892ccb87-9dfb-4167-bc7b-df8a40e5ea57)

>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ? 

On voit que on départ le blog est défini comme non sécurisé.

![image](https://github.com/user-attachments/assets/13c54a99-7ea0-4ec5-b680-379a22ac4381)

Pour cela, on doit lui créer aussi un certificat : 

![image](https://github.com/user-attachments/assets/f6fe3c42-e485-42d6-9a94-89f45c09497f)

![image](https://github.com/user-attachments/assets/5bb72b33-cb05-481f-ac2f-e8fd94c0fcc0)

On peut voir que cela fonctionne :

![image](https://github.com/user-attachments/assets/afc2592a-dbec-415f-97cd-fca331faa105)

## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 