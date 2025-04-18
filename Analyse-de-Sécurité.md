# 1) Identifier les biens à protéger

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
- Problèmes de réputation IP : les VPS sont souvent dans des ranges blacklistés par défaut.  
- Bruteforce sur les comptes mail si aucune protection (fail2ban, rate limit).  

### 4. Serveur DNS maison  
**Risques :**  
- Erreurs de configuration = DNS qui sert mal les zones, provoque une indisponibilité des mails ou du site.  
- Pas de redondance : un seul DNS = single point of failure.  
- Attaques DDoS via amplification si serveur mal protégé.  
- Zone Transfer autorisé par erreur = fuite d'infos sur l’architecture (zone enumeration).  

### 5. Pas de pare-feu visible (dans le schéma)  
**Risques :**  
- Tous les services semblent exposés directement.  
- Pas de filtrage IP, ni limitation d'accès sur des ports sensibles (MySQL 3306, DNS 53 en TCP/UDP).  
- Absence d’isolation réseau entre services.  

### 6. Chiffrement TLS/SSL ?  
**Risques :**  
- Si pas de HTTPS ou TLS, les mots de passe et données peuvent être interceptés (MITM).  
- Si tu utilises des certificats auto-signés, attention aux avertissements dans les navigateurs/clients mail.  
- Si certificats expirés ou mal renouvelés, les services deviennent inaccessibles ou non fiables.  

### 7. Base de données accessible en réseau  
**Risques :**  
- MySQL sur 3306 accessible même localement peut être dangereux si :  
  - Un autre service est compromis.  
  - Il n’y a pas de filtrage IP ou de restriction de droits utilisateurs.  
- Si pas de chiffrement des connexions SQL, risques de sniffing.  

### 8. Maintenance et mises à jour  
**Risques :**  
- Si tu ne mets pas à jour les services régulièrement (Postfix, Dovecot, Bind, Apache/Nginx, PHP...), tu risques :  
  - Des exploits publics.  
  - Des vulnérabilités non corrigées.  


# 2) Lister les vulnérabilités et menaces pesant sur ces biens

# 3) Evaluer les risques

# 4) Choisir et mettre en oeuvre des contre-mesures pour contrer les risques

# 5) Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)

# 6) Evaluer et maintenir les contre-mesures
