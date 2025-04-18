# TP7 : Sécurisation du service mail

Noms des auteurs :  BONTEMS Antoine, SCHOONYANS Ann-Lore, LAMAND Cyril

Date de réalisation : 03/04/2025

# Introduction

# Environnement de travail et organisation

Documentez brièvement la répartition de vos services sur les différents VPS, et notamment le service mail.  
 
# 1.  Mise en place du service mail

- Documentez brièvement les étapes principales de la configuration, afin de pouvoir la reproduire en cas de problème.
Mettre dans le docker-compose le bon volume : 
  - /etc/letsencrypt:/etc/letsencrypt:ro

Mettre dans le fichier mailserver.env letsencrypt :

![image](https://github.com/user-attachments/assets/949fd152-7f84-49eb-8b2f-51e255088c96)

Après créer les différents utilisateurs :

![image](https://github.com/user-attachments/assets/2c46e857-9c4f-4e02-85d0-6e07eccc56c0)

Accepter les ports au firewall :

![image](https://github.com/user-attachments/assets/6e4c2215-5949-4d67-b0d9-be7efbc0a56d)

- Indiquez les tests effectués pour vérifier le bon fonctionnement du service mail, sous forme d'une procédure de validation. 

En créant Thurderbird, on peut vérifier que les mails sont bien reçu :

![image](https://github.com/user-attachments/assets/c5413647-7e0e-4d54-a710-cba604f1b1e6)

![image](https://github.com/user-attachments/assets/08804cb1-fd70-4df6-879f-eb48b0e8402e)

![image](https://github.com/user-attachments/assets/c306409f-caba-4520-880f-8f123ad80e7a)

- Montrez le résultat de cette première évaluation du service mail avec MXToolbox. 

![image](https://github.com/user-attachments/assets/4a4a6efc-6e8b-4cdf-a821-aad188710ca8)


### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 

Les différents utilisateurs sont dans un fichier dans le docker :

![image](https://github.com/user-attachments/assets/5db20500-4d39-4de2-8de1-5f6010f28d21)

2. Quel est le format de mailbox utilisé?  
Le format est MalDir :

![image](https://github.com/user-attachments/assets/959635e0-ff42-498c-8854-571d37dd6f35)


# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- Indiquez et analyser les ports ouverts pour le chiffrement du mail

Les ports qui sont ouverts sont le 465 pour SMTP et le 993 pour IMAP

- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception. 
Les ports utilisés sont le 465 et 993 et donc c'est du TLS implicite :

![image](https://github.com/user-attachments/assets/59b67808-bb5c-4b5d-97ff-6536bc1eb286)

![image](https://github.com/user-attachments/assets/7f867439-93e7-4b40-b413-15a6f871c831)


### Bonus
On a précisé à Docker de n'utiliser que du TLS implicite ce qui permet d'être chiffrer dès le début de la connexion :

![image](https://github.com/user-attachments/assets/2107fb0e-48bd-4e4b-ac13-c76241a12b45)

Ensuite, pour nos deux utilisateurs, on a mis en place le chiffrement de bout en bout via PGP :

![image](https://github.com/user-attachments/assets/61bc9c58-c9ce-4431-acc4-75eae73202f4)

![image](https://github.com/user-attachments/assets/42363cc2-8c44-4423-8145-78988ee268fa)

![image](https://github.com/user-attachments/assets/7d4640fc-6f92-4e66-9f16-a7a812ea9df8)

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

Documentez et commentez le résultat MXToolbox de cette étape.

On voit que pour le premier DMARC n'est pas reconnu vu qu'il n'a pas été mis place pour le moment. Aussi non le DNS sait correctement retrouver l'adresse IP qui lui est associée et inversement.

![image](https://github.com/user-attachments/assets/721b77e7-a6b1-4ac9-beda-b67fd678f588)

![image](https://github.com/user-attachments/assets/0b06fd3e-0f8b-43bf-90dd-19699c40442d)

![image](https://github.com/user-attachments/assets/ceddf432-00f4-47ec-9148-49d90403d7ae)

### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape.

![image](https://github.com/user-attachments/assets/88befdb4-b939-4a17-b97f-6e16205f87b5)

Cela montre que SPF est bien pris en compte et donc que seul le record MX peut envoyer des mails et les autres sont rejeter.

![image](https://github.com/user-attachments/assets/69b4f3d8-2030-421a-b4ac-37840fd36ede)

- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.

Cela signifie que SPF fonctionne et que l'iIP de mon domaine est bien reconnu pour envoyer des mails.

![image](https://github.com/user-attachments/assets/c629fcb6-430e-4f80-999b-2f78aaad13f1)


### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 

On a généré des clés :

![image](https://github.com/user-attachments/assets/d7c160b3-8ce1-4d38-81de-49f4a8702e33)

Après on a mis le RR se trouvant dans le fichier mail.txt au niveau de docker dans la config DNS et relancer le docker-compose.

![image](https://github.com/user-attachments/assets/c1c9e569-b609-4077-a596-7c75a5ec23e9)

On peut voir que cela est bien reconnu :

![image](https://github.com/user-attachments/assets/5cbaafaa-027b-4a4a-87d2-ce5c911f79d5)

- Validez cette configuration en montrant un en-tête de mail

Le mail a bien été signé avec DKIM et la signature est valide.

![image](https://github.com/user-attachments/assets/b7d6c2e7-ff68-4807-aae6-e109ccd490b8)

- Montrez et commentez le résultat de l'analyse DKIM Validator.

L'adresse IP du serveur est bien autorisée à envoyer des mails pour ton domaine (SPF), le mail a bien été signé avec DKIM, et la signature est correcte.

![image](https://github.com/user-attachments/assets/f4fad47b-7c67-4eb0-a50b-a9619a94d4d7)

![image](https://github.com/user-attachments/assets/ed439c92-d957-4ce3-ba64-071a4b0bcc39)

### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.

En suivant les instructions du lien, on a obtenu le record DMARC et on peut voir qu'il a été correctement ajouté pour le sous-domaine.

L’outil MxToolbox Domain Health signale une absence de DMARC car il teste par défaut le domaine racine ephec-ti.be. Pour un résultat 100% vert, on peut aussi ajouter un enregistrement _dmarc.ephec-ti.be.

![image](https://github.com/user-attachments/assets/aaaf4d50-2576-429e-82cc-160974c111ed)

![image](https://github.com/user-attachments/assets/ca45c9a3-144b-4227-8aec-c7102e5e4087)

![image](https://github.com/user-attachments/assets/52d6bc80-7f7a-4901-b78d-578930b67d4d)

- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

On a obtenu un score de 0.207 avec l’outil SpamAssassin, ce qui est très bas, donc ça veut dire que mon mail n’est pas considéré comme du spam. Le test a bien vu que le mail était signé avec DKIM, mais il dit que la signature n’est pas complètement valide.

![image](https://github.com/user-attachments/assets/0bf92d7f-473f-4ae4-811b-a9e6f4a11831)

![image](https://github.com/user-attachments/assets/68abe7d7-1886-4a81-b223-65c01a9c00c5)
## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.

On a mis la variable d’environnement à 1 et relancer le docker.

![image](https://github.com/user-attachments/assets/c3e5100c-af48-48b4-b6cb-42d21c3e0706)

- Validez son fonctionnement via la réception d'un email valide

![image](https://github.com/user-attachments/assets/4858b595-e159-4a08-a96b-82c114a10106)

- Validez son fonctionnement via la réception d'un email suspect

Le mail apparait dans les spams.

![image](https://github.com/user-attachments/assets/86c4c99a-c0e1-48ca-90b5-05450732ddf1)


# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  