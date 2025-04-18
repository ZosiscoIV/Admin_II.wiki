# 1) Schéma réseau :

![image](https://github.com/user-attachments/assets/902a5942-9638-4fce-979c-29daee4a164d)


# 2) Identifier les biens à protéger
 
Tout d'abord il faut protéger l'accès au `fichier de configuration` qui peuvent contenir des informations sensibles et/ou privés. Il faut aussi faire attention au `ficher de log` et fichier qui contiennent des clés ssh privées. Vu que nous avons un site web avec une base de données nous devons aussi limiter l'accès à `la base de donnée` et au `Docker`. Il faut aussi protéger l'accès au `serveur mail` pour qu'on ne puisse pas récupérer les informations des différentes adresses mails. Le `DNS` doit absolument être protégé car il peut crée une multitude de faille.

# 3) Lister les vulnérabilités et menaces pesant sur ces biens

### 1. Exposition directe à Internet  
**Risques :**  
- Attaques par force brute (SMTP, IMAP, SSH, etc.).  
- Scans de ports automatisés par des bots.  
- Exploitations de failles connues (ex : WordPress, PHPMyAdmin, Postfix non à jour, etc.).  
- Accès au DNS pouvant être tenté pour empoisonnement de cache ou analyse d’infrastructure.  

### 2. Tous les services sur un seul VPS  
**Risques :**  
- Aucune isolation : si un service (ex: le site PHP) est compromis, l'attaquant pourrait atteindre la base de données, le mail, ou le DNS.  
- Partage de ressources (CPU/RAM) : surcharge possible si un service est mal configuré ou attaqué (ex: DoS sur le serveur mail => site web ralenti).  
- Une faille sur un container ou un service peut compromettre tout le VPS.  

### 3. Serveur mail exposé (SMTP/IMAP)  
**Risques :**  
- Serveur utilisé comme relais de spam (open relay) si mal configuré.  
- Vol de données si IMAP/SMTP sans chiffrement ou mal sécurisé.  
- Bruteforce sur les comptes mail si aucune protection (fail2ban, rate limit).  

### 4. Serveur DNS maison  
**Risques :**  
- Erreurs de configuration = DNS qui sert mal les zones, provoque une indisponibilité des mails ou du site.  
- Pas de redondance : un seul DNS = single point of failure.  
- Attaques DDoS via amplification si serveur mal protégé.  
- Zone Transfer autorisé par erreur = fuite d'infos sur l’architecture (zone enumeration).  

### 5. Chiffrement TLS/SSL  
**Risques :**  
- Si pas de HTTPS ou TLS, les mots de passe et données peuvent être interceptés (MITM).  
- Si tu utilises des certificats auto-signés, attention aux avertissements dans les navigateurs/clients mail.  
- Si certificats expirés ou mal renouvelés, les services deviennent inaccessibles ou non fiables.  

### 6. Base de données accessible en réseau  
**Risques :**  
- Si pas de chiffrement des connexions SQL, risques de sniffing.  

### 7. Maintenance et mises à jour  
**Risques :**  
- Si on ne met pas à jour les services régulièrement (Postfix, Dovecot, Bind, Apache/Nginx, PHP...), on risque :  
  - Des exploits publics.  
  - Des vulnérabilités non corrigées.

# 4) Évaluer les risques

# 5) Choisir et mettre en œuvre des contre-mesures pour contrer les risques

Premièrement nous avons crées des utilisateurs sans les droits de super user. Nous avons aussi installés et configuré un firewall. Un fail2ban qui va éviter les connexions des bots et les bannir. Nous nous connectons à l'aide de clé ssh propre à chacune de nos machines. Nous mettons régulièrement à jour notre vps et les différents services que nous utilisons.

# 6) Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)

# 7) Évaluer et maintenir les contre-mesures
