# TP3 : Sécurisation des VPS

Noms des auteurs :  BONTEMS Antoine, SCHOONYANS Ann-Lore, LAMAND Cyril

Date de réalisation : 21/02/2025


## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation.

Nous devons d'abord nous connecter sur notre le user `Debian` de notre `vps` en connexion `ssh`.
 
![image](https://github.com/user-attachments/assets/d17f5643-7079-4fc1-8491-6d60dd80a3c5)

### Mettre à jour le système d'exploitation

![image](https://github.com/user-attachments/assets/a7e462e0-d92e-47df-af48-ba56814d0afc)

La commande `sudo apt update && sudo apt upgrade` permet d'installer les mise à jour et de les appliquer.
Le `sudo` permet lui d'effectuer les commandes en Super User et accéder à des commandes dont l'user actuel n'a pas forcement droit.

### Modifier le port d'écoute SSH par défaut.

![image](https://github.com/user-attachments/assets/b7594ad8-a30b-44bc-b445-968b6a6698b4)

Il faut modifier le fichier `sshd_config` et modifier la ligne qui contient `Ports` et y ajouter le numéro de port voulu (dans notre cas nous utilisons le port 49169). Il faut aussi enlever le `#` devant le `Ports` pour plus qu'il soit en commentaire

Il faut ensuite relancer le service ssh pour appliquer les modification du fichier `sshd_config`.

### Créer un utilisateur avec des droits restreints

![image](https://github.com/user-attachments/assets/07a98158-e356-4564-9f23-73e7521438fb)

![image](https://github.com/user-attachments/assets/4b6365c6-baac-47de-b609-1bd89ffd0b80)

Après la création du user nous l'avons rajouter au groupe docker. À l'aide de la commande `groups` nous pouvons voir la liste des groupes dont fait partie un user. Cette commande nous a permis de vérifier l'ajout au groupe.

![image](https://github.com/user-attachments/assets/fc6a894c-49dc-47d3-a2f5-71a0bd689dbf)

Nous nous sommes ensuite connecter en `ssh` sur le nouveau user.

### Désactiver l'accès SSH de l'utilisateur ```root```

![image](https://github.com/user-attachments/assets/58bf8358-9987-4021-a166-6ea79ad31509)

![image](https://github.com/user-attachments/assets/b1748734-fc71-4e5f-affa-c6290c1866c0)

Toujours dans le fichier `sshd_config`, il faut modifier la ligne `PermitRootLogin` et y mettre un `no` juste après.

### Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

Il y avait plusieurs moyen d'installer le pare-feu. Certain du groupe ont utiliser `iptables` et d'autres `ufw`.

Il faut d'abord installer iptables avec la commande `sudo apt-get install iptables`. 

### Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

![image](https://github.com/user-attachments/assets/2ccd5113-e457-4e7a-b1df-eb9a463fb707)

Dans un premier temps il faut l'installer avec la commande `sudo apt install fail2ban`. Cela va nous permettre d'éviter que quelqu'un test plusieurs mot de passe pour essayer d'accéder à notre `vps` en y mettant une limite essai avec un temps défini toute le 3 tentatives.

Voilà les configs que nous utilisons. Ces configurations se trouvent dans le fichier `/etc/fail2ban/jail.local`.

![image](https://github.com/user-attachments/assets/27d469e2-3810-433c-b20e-716e90e30096)


## 2. Mise en place de l'authentification SSH par clé

Tout d'abord il faut récupérer les clés des différents utilisateur (une clé par machine utilisée). Pour cela nous devons chercher la clé dans un fichier où en crée une aléatoirement. Cette clé est une clé publique cela veut dire qu'elle est visible par tout le monde. Cette clé se trouve dans le répertoire `.ssh` et dans le fichier `id_rsa.pub`. .pub vient de "public". Le rsa lui est une méthode de génération de clé. Il exite aussi une clé dans le fichier `id_rsa` mais cette clé est privé. Toute les clés publics des machines des utilisateurs sont ensuite rajouter dans le fichier `authorized_keys` qui se trouve dans le répertoire `.ssh` du `vps`.

Indiquez si cette étape est mise en place, et documentez vos commandes.
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 

