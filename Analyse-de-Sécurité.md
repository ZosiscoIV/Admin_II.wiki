# 1) Schéma réseau :

![image](https://github.com/user-attachments/assets/902a5942-9638-4fce-979c-29daee4a164d)

Le schéma ci-dessus représente l'infrastructure réseau déployée sur notre VPS, nous avons un pare-feu qui protège les entrées et sorties vers Internet avec certains ports ouverts tels que le 80 et 443(https) pour le service web, le 53 pour le service DNS et 465(SMTP) et 993(IMAP) pour le mail. Notre infrastructure est séparée en trois parties isolées: 

- **DNS :** qui permet de lancer le serveur DNS sur le réseau par défaut avec comme adresse IP : 192.168.240.2

- **WEB :** qui permet de lancer le serveur WEB (nginx)  et le backend PHP sur le réseau dmz_net ce qui isole cette zone exposée d'Internet. PHP communique avec une base de donnée via le réseau db_net.

- **MAIL :** qui permet de lancer le serveur Mail sur le réseau par défaut avec comme adresse IP : 192.168.128.2

# 2) Identifier les biens à protéger

Dans notre infrastructure, certains biens critiques doivent être protégé.

Tout d'abord, il est essentiel de protéger le VPS. Il héberge l’ensemble des conteneurs Docker et contient des fichiers essentiels. Par exemple les fichiers de configuration système qui peuvent contenir des informations sensibles et/ou privées. On a aussi le fichier qui contient les clés SSH privées qui permettent l'accès distant au serveur. Il faut aussi faire attention au fichier de log qui peut contenir des informations sur la structure du système ou des failles non résolues.

Ensuite, il y a différents conteneurs Docker déployés pour assurer les services de l’infrastructure. 

Le service DNS gérant les zones DNS, celles-ci doivent être correctement restreintes afin d'éviter des redirections malveillantes comme les attaques DNS spoofing.

Le service web est aussi très important étant donné qu'il est directement exposé à Internet via HTTP et HTTPS. Il contient aussi différents fichiers de configurations tels que les certificats TLS ne doivent pas venir à être divulgués. Comme il est connecté à Internet, on doit faire attention aux différentes attaques potentielles sur HTTP/HTTPS.

Le conteneur PHP communiquant avec la base de données doit éviter que les injections SQL soient possibles ou qu'on ait accès à des données sensibles.
Les données présentes dans la base de données doivent être sécurisées pour éviter toute perte de données ou copie. Les fichiers de configuration contenant les mots de passe ne doivent jamais être accessibles.

Enfin, le service mail ne doit pas donner accès aux clés privées des signatures DKIM ainsi que pour le chiffrement TLS. Il faut aussi veiller à ce qu'on ne puisse pas récupérer les informations des différentes adresses mails et donc usurper l'identité de quelqu'un d'autre.


# 3) Lister les vulnérabilités et menaces pesant sur ces biens

### 1. Exposition directe à Internet   
**Risques :**  
- Attaques par force brute (SMTP, IMAP, SSH, etc.).  
- Scans de ports automatisés par des bots.  
- Exploitations de failles connues (ex : WordPress, PHPMyAdmin, Postfix non à jour, etc.).  
- Empoisonnement de cache DNS ou reconnaissance d'infrastructure via le service DNS.

### 2. Tous les services sur un seul VPS  
**Risques :**  
- Aucune isolation : si un service (ex: le site PHP) est compromis, l'attaquant pourrait atteindre la base de données, le mail, ou le DNS.  
- Partage de ressources (CPU/RAM) : surcharge possible si un service est mal configuré ou attaqué (ex: DoS sur le serveur mail => VPS ralenti).  
- Une faille sur un container ou un service peut compromettre tout le VPS.
- si les journaux ne sont pas surveillés, il sera difficile de détecter une attaque.

### 3. Serveur mail exposé (SMTP/IMAP)  
**Risques :**  
- Serveur utilisé comme relais de spam (open relay) si mal configuré.  
- Vol de données si IMAP/SMTP sans chiffrement ou mal sécurisé.  
- Bruteforce sur les comptes mail si aucune protection (fail2ban, rate limit).
- Accès non autorisé aux clés privées DKIM et TLS si les permissions ne sont pas strictes.
- Mauvaise séparation entre TLS implicite et explicite = incompatibilités avec les clients.

### 4. Serveur DNS maison  
**Risques :**  
- Erreurs de configuration = DNS qui sert mal les zones, provoque une indisponibilité des mails ou du site.  
- Pas de redondance : un seul DNS = single point of failure.  
- Attaques DDoS via amplification si serveur mal protégé.  
- Zone Transfer autorisé par erreur = fuite d'infos sur l’architecture (zone enumeration).
- DNSSEC non activé = vulnérable au spoofing DNS ou à l'empoisonnement de cache.

### 5. Chiffrement TLS/SSL  
**Risques :**  
- Si pas de HTTPS ou TLS, les mots de passe et données peuvent être interceptés (MITM).  
- Si tu utilises des certificats auto-signés, attention aux avertissements dans les navigateurs/clients mail.  
- Si certificats expirés ou mal renouvelés, les services deviennent inaccessibles ou non fiables.  

### 6. Base de données accessible en réseau  
**Risques :**  
- Si pas de chiffrement des connexions SQL, risques de sniffing. 
- Manque de restriction des droits utilisateurs dans MySQL
- Fichier .env contenant des identifiants en clair.
- Port de la DB laissé ouvert à toutes les IPs.

### 7. Maintenance et mises à jour  
**Risques :**  
- Si on ne met pas à jour les services régulièrement (Postfix, Dovecot, Bind, Apache/Nginx, PHP...), on risque :  
  - Des exploits publics.  
  - Des vulnérabilités non corrigées.
- si conteneur non mis à jours, on utilises des images de versions obsolètes.
### 8. Vulnérabilité OS
**Risques :**
- Risque si le système d'exploitation du VPS n'est pas à jour.
- Si pas d'utilisation de clé SSH, l'accès root est mal protégé.
- Absence de pare-feu (UFW, iptables)
- Logs du système non surveillés, impossible de détecter les intrusions.

# 4) Évaluer les risques

| #  | Menace                              | Probabilité | Impact  | Estimation du risque | Contre-mesure                                                                 |
|----|--------------------------------------|-------------|---------|----------------------|--------------------------------------------------------------------------------|
| 1  | Exposition directe à Internet        | Forte       | Forte   | Élevée               | Installer un pare-feu(UFW), restreindre les ports ouverts, utiliser `fail2ban`     |
| 2  | Tous les services sur un seul VPS    | Moyenne     | Forte   |  Élevée             | Séparer les services sur différents VPS, monitoring sauvegarder les fichiers ailleurs  |
| 3  | Serveur mail exposé (SMTP/IMAP)      | Forte       | Moyenne | Élevée              | Mettre en place PGP ou S/MIME pour le chiffrement des mails, utiliser TLS (implicite/explicite), analyser des logs, désactiver open relay     |
| 4  | Serveur DNS maison                   | Élevée      | Forte   | Élevée               | Mettre en place un second serveur DNS, activer DNSSEC, restreindre les IPs autorisées                                         |
| 5  | Chiffrement TLS/SSL insuffisant      | Moyenne     | Moyenne | Moyenne              | Mettre en place TLS et HTTPS, renouveler automatiquement les certificats (Certbot), vérifier les dates d'expiration |
| 6  | Base de données accessible en réseau | Faible      | Moyenne | Moyenne              | Chiffrer les connexions, restreindre l’accès (IP et privilèges), identifiants dans .env chiffré                                |
| 7  | Maintenance et mises à jour          | Élevée      | Élevée  | Élevée               | Automatiser les mises à jour pour l'OS, des services et conteneurs, vérification régulière des mise à jour                                                |
| 8  | Journaux non surveillé         | Moyenne      | Moyenne  | Moyenne               | Mise en place d'un système de log et alertes(Fail2ban)                                                  |
# 5) Choisir et mettre en œuvre des contre-mesures pour contrer les risques

Afin de réduire les risques identifiés, nous avons appliqué plusieurs mesures de sécurité.

Chaque membre du groupe se connecte à partir d'une clé SSH personnelle sans utiliser de mot de passe. De plus, le port SSH qui est par défaut a été modifier et on a restrient le VPS par un pare-feu pour éviter las attaques par force brute. Au niveau du pare-feu seulement les ports essentiels sont ouverts (HTTP/HTTPS, DNS, SMTP/IMAP). En cas de tentative d’accès répétée ou suspecte, l’adresse IP est automatiquement bannie pour une durée déterminée par le service fail2ban.
Les utilisateurs crées pour l'administration ne disposent pas des droits de super user. Nous mettons régulièrement à jour notre VPS et les différents services que nous utilisons afin de corriger les éventuelles vulnérabilités connues. Tous les services exposés utilisent TLS, HTTPS pour le web, SMTPS/IMAPS pour les mails. On a mis en place des certificats gérés et renouveler automatiquement avec Cerbot pour éviter les expirations. Les journaux systèmes sont surveillés afin de détecter toute anomalie ou tentative d'intrusion.


# 6) Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)

Les risques résiduels sont les menaces que nous n'avons pas identifiées ou pour lesquelles nous n'avons pas mis en place de contre-mesure, comme par exemple les failles zero-day qui sont les vulnérabilités inconnues ou non corrigée, ou  les erreurs humaines qui peuvent venir dû à une mauvaise manipulation ou configuration. Dans le pire des cas, on peut aussi avoir une panne du VPS.

**Détection :**  
Afin de détecter certaines failles non couvertes, on peut examiner régulièrement les logs des différents services. Cela permettra de surveiller le trafic et d’éviter une intrusion complète dans un service. Nous utilisons donc le fail2ban pour repérer tout comportement suspect, comme les successions de tentatives de connexion en bannissant pendant un moment ces IPs. En complément, on peut vérifier les logs des différents conteneurs.

**Réaction :**  
Lorsqu’une faille de sécurité est découverte, il faut faire une analyse complète et isoler le service touché le plus rapidement possible pour limiter les dégâts. Si nécessaire, le conteneur concerné est arrêté, les ports sont bloqués ou un redéploiement est envisagé.

**Récupération :**  
Afin de rétablir correctement la situation, on utilise les différentes sauvegardes effectuées. Pour la base de données, une backup est générée avec mysqldump. D'autres fichiers critiques sont enregistrés ailleurs que dans le VPS à l'aide de git. On prend le temps de documenter toutes les étapes nécessaires pour restaurer l'état fonctionnel des différents services, ce qui permettra de relancer rapidement une partie de notre infrastructure. Si nécessaire, on redirige les services sur un autre VPS en attendant que celui-ci soit à nouveau opérationnel.

Nous définissons également deux objectifs pour la gestion de crise :
- **RPO** (Recovery Point Objective) : 4h. Cela représente la perte de données maximale tolérée et ce seuil est cohérent avec la fréquence des sauvegarde.
- **RTO** (Recovery Time Objective) : 8h. C'est temps maximal pour restaurer un service complètement.

Ces objectifs ont été choisis en fonction de nos capacités techniques actuelles et du temps que nous pouvons y consacrer. Grâce à l’utilisation de Docker et à la centralisation des fichiers de configuration, nous pouvons remettre un service en place rapidement si une défaillance devait survenir.

# 7) Évaluer et maintenir les contre-mesures

Les contre-mesures doivent être revues régulièrement pour rester efficaces.  
Pour cela, il est essentiel de :
- surveiller les services en continu en consultant les journaux système. Cela permet de détecter rapidement les problèmes et de s'assurer que les protections réagissent comme prévu.
- sauvegarder les données fréquemment et vérifier que les sauvegardes soit utilisables c'est-à-dire qu’une restauration fonctionne correctement et que les données n'ont pas été corrompues.
- effectuer les mises à jour de sécurité. On vérifie que les services redémarrent correctement après les mises à jour, afin d’éviter une interruption involontaire.
- assurer une maintenance régulière. Par exemple, vérifier que Fail2ban bloque bien une IP après plusieurs tentatives, ou s’assurer que les certificats TLS sont bien renouvelés automatiquement.