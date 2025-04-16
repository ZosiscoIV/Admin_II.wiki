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
- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  

### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

Documentez et commentez le résultat MXToolbox de cette étape.  
### 2.2.2. SPF

- Documentez et commentez le résultat MXToolbox de cette étape.  
- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

### 2.2.3. DKIM

- Documentez brièvement les étapes de mise en place du DKIM. 
- Validez cette configuration en montrant un en-tête de mail
- Montrez et commentez le résultat de l'analyse DKIM Validator. 

### 2.2.4. DMARC


- Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.  
- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  
- Validez son fonctionnement via la réception d'un email valide
- Validez son fonctionnement via la réception d'un email suspect

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  