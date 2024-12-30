
## Information  
**Nom :** nom  
**Prénom :** prenom  
**Date :** 28/12/2024  
**Classe :** 1TL1  

## Contexte  

Le directeur accède habituellement au site web interne de l'entreprise en tapant l'URL raccourcie "http://www/" dans son navigateur. Cependant, cette méthode ne fonctionne plus récemment.  

Le stagiaire a été renvoyé en raison de multiples erreurs. Il semble qu'il soit parti fâché et ait laissé quelques "surprises" dans les configurations.  

Pouvez-vous résoudre ce problème afin que le directeur puisse de nouveau accéder à l'intranet comme d'habitude ?  

### Initialisation du labo  

- Création des répertoires `sites-enabled` et `mods-enabled` :  
![serveur web création répertoires](https://github.com/user-attachments/assets/4369d2e0-74a4-475e-9874-d12f5cfd591f)

- Activation des modules :  
![serveur web activation des modules](https://github.com/user-attachments/assets/018e6681-648a-4c9b-b9b9-fcaad976bc13)

- Activation du virtual host pour `www.woodytoys.lab` :  
![serveur web activation vhost www](https://github.com/user-attachments/assets/1506b4a0-9b55-4ae9-aa5f-1077f66cdd20)

## Identification du problème  

### Démarrage du service Apache  

- Erreur au démarrage, chemins introuvables :  
![serveur web www missing path index and log](https://github.com/user-attachments/assets/f3553ee4-3a23-4128-b638-ef76d24062b4)

### Après la création des chemins :  

- Tentative d'accès à la page `http://www` depuis le client `directory` :  
![directory host not found error www](https://github.com/user-attachments/assets/3fda53d6-0c9e-44c7-9947-8727012b16ea)

## Collecte des symptômes  

- Résolution DNS pour l'adresse IP de `www.google.com` et `www.woodytoys.lab` via `ping` :  
![directory ping google success while ping woody failed](https://github.com/user-attachments/assets/1b83a839-11b8-407d-82a2-d549da753885)

- Résolution DNS pour l'adresse IP de `www.woodytoys.lab` via `dig` :  
![directory dig woody to ip 7](https://github.com/user-attachments/assets/f7c2d5fd-d0f7-4091-96d4-f148ab6c5f9f)

- Résolution DNS pour l'adresse IP de `www.woodytoys.lab` via `nslookup` :  
![directory nslookup woody success to 7](https://github.com/user-attachments/assets/34ecd4c3-9c43-4229-ac77-81a1c8ee9947)

- Vérification de la configuration et de la zone SOA :  
![soa check conf and zone correct](https://github.com/user-attachments/assets/d39b394d-aee4-4083-8ff4-7c88c0041ca1)

- Vérification de la configuration Apache sur le serveur web :  
![serveur web config no global servname](https://github.com/user-attachments/assets/d50ba272-80c3-4909-88cd-d61bf000d25b)

## Description du problème  

### Chemins manquants  
La première erreur apparaît au démarrage du service, montrant clairement l'absence des chemins pour les logs et les pages du site `www.woodytoys.lab`.  

### Mauvaise complétion DHCP  
En tentant d'accéder à l'adresse de `www.woodytoys.lab` via `links http://www`, une erreur `host not found` s'affiche, indiquant que la page correspondant à cette adresse n'a pas pu être trouvée. Je propose de consulter en détail la trace Wireshark associée :  

![wireshark links www woodytab no such name](https://github.com/user-attachments/assets/7336ce2a-f9d1-4da4-8e6e-e2f135446e74)  

Cette image montre la réponse à la requête envoyée par le directeur pour `links http://www`. On peut observer que la requête pour `www` a été traduite en `www.woodytoys.tab`, et la réponse à la requête est "no such name". En effet, il ne peut pas renvoyer l'adresse IP pour `www.woodytoys.tab`, car elle n'existe pas et constitue une erreur. Ce comportement provient du service DHCP, qui complète les noms courts par leur nom de domaine.  

Il est également intéressant de noter que le serveur DNS a trouvé des informations sur le domaine de niveau supérieur (`tab`), probablement via une délégation DNS. Il a renvoyé un enregistrement SOA pour `tab`, indiquant que ce domaine est géré par le serveur `a.nic.tab`.  

### Mauvaise adresse IP du serveur  
Un autre symptôme observé est que, bien que `dig` et `nslookup` semblent fonctionner correctement et renvoient l'adresse IP attendue sans erreur, l'adresse IP `192.168.0.7` renvoyée n'est associée à aucune machine. En pingant `www.woodytoys.lab`, l'erreur `host unreachable` s'affiche, indiquant que l'hôte à l'adresse `192.168.0.7` est injoignable. Cette adresse IP a été renvoyée en tentant de résoudre l'adresse `www.woodytoys.lab`, mais elle devrait correspondre à l'adresse `192.168.0.4`, l'adresse correcte du serveur web.  

### Serveur non à l'écoute  
Après avoir initialisé le serveur web, il était important de vérifier sa configuration. Il a été constaté que le virtual host était en écoute sur le port 80, mais uniquement sur l'adresse de boucle locale `127.0.0.1`, ce qui empêche le directeur d'accéder à la page `www.woodytoys.lab`. L'accès lui est refusé.  

Cela m'a poussé à vérifier sur quelle adresse le serveur est globalement en écoute. En lançant la commande `netstat -nltp` sur le serveur web, voici ce que l'on observe :  

![serveur web netstat boucle locale](https://github.com/user-attachments/assets/980d90fe-0536-4e9f-b3b7-700673487e8d)  

Il est évident que le problème concerne l'ensemble du serveur Apache, qui est en écoute uniquement sur l'adresse de boucle locale.  

## Proposition de solution  

### Chemins manquants  

Créer les chemins pour le serveur du domaine `woodytoys.lab` :  
- Créer le chemin pour la page à l'emplacement correspondant à la configuration du site `/var/www/html/www` et y ajouter la page :  
![serveur web création chemin www et site](https://github.com/user-attachments/assets/209ccbc3-d456-412d-bb68-6f7c25d1471b)  

- Créer le chemin pour les journaux à l'emplacement suivant `/var/log/apache2/www` :  
![serveur web création chemin log www](https://github.com/user-attachments/assets/ea8ce316-6f4f-474e-b493-ba2d49874e21)

### DHCP  
Dans la configuration du serveur DHCP, modifier le fichier `dhcp.conf` pour changer la valeur du paramètre `option domain-name` de `woodytoys.tab` à `woodytoys.lab`.  

![serveur dhcp mauvais domain-name](https://github.com/user-attachments/assets/fc04a325-b6ec-4b89-befe-0ae417e85dcd)  

Cela permettra de résoudre le nom court avec le bon nom de domaine, et l'erreur `host not found` (mentionnée lors de la première tentative d'accès à `www`) sera résolue. Le résultat attendu sera plutôt celui-ci :  

![directory links to www error, no route](https://github.com/user-attachments/assets/142a51ab-1ec9-4315-92d9-2b538671ad49)

### DNS  
L'erreur observée dans la section précédente, après avoir résolu le problème DHCP, est liée à la configuration DNS, plus précisément au fichier de zone pour `woodytoys.lab` dans le serveur SOA. Ce fichier redirige vers une adresse IP inexistante, `192.168.0.7`. Cette adresse doit être remplacée par `192.168.0.4`, l'adresse IP correcte du serveur web.  

![image](https://github.com/user-attachments/assets/3b595778-3867-4f2b-b2db-04693452ee57)  

En tentant d'accéder au site web avec la configuration correcte, on obtient le résultat suivant :  

![image](https://github.com/user-attachments/assets/f0226e26-5595-47cb-bb6a-a3ccd79cc63c)

### Web  
Pour le dernier problème, nous avons déjà vu que le serveur n'écoutait que sur l'adresse de boucle locale, ce qui explique le refus de connexion par le serveur. Cela est dû à la configuration du serveur web, plus précisément à la manière dont les adresses d'écoute sont définies.  

![wireshark refused connexion](https://github.com/user-attachments/assets/1d755367-e8a0-4737-9292-3e05d55e3765)  
![wireshark refused connexion details](https://github.com/user-attachments/assets/20664cc6-e305-4ef6-99bb-65d1c7ba4963)  

On peut observer ici les trois tentatives de connexion échouées, probablement en raison du refus du serveur (192.168.0.4). Les connexions ont été interrompues pour empêcher l'accès(flag RST activé).  

- Fichier `ports.conf` :  
![image](https://github.com/user-attachments/assets/40845908-cc90-47c7-85cc-e6c7fb802c6f)  

Remplacer la valeur du paramètre `Listen` par `80` pour que le serveur écoute uniquement sur le port 80.  

- Fichier de configuration du site `www.woodytoys.lab` :  
![image](https://github.com/user-attachments/assets/429ebf25-c407-4850-86a3-16b61c0d2c09)  

Remplacer la valeur pour le `VirtualHost` de `127.0.0.1:80` par `*:80` pour que le serveur écoute toutes les connexions.  

Enfin, après avoir appliqué ces modifications, le directeur peut à nouveau accéder au site `woodytoys.lab` via `http://www` :  

- `links http://www` depuis le directeur :  
![image](https://github.com/user-attachments/assets/9d8a1bb9-f2c0-49c3-ad01-c553d05d874a)

- Fichier `access.log` correspondant au serveur `woodytoys.lab` :  
![image](https://github.com/user-attachments/assets/2ebea00d-b926-4e33-a0c2-2766e135816d)

Ces lignes montrent que le client avec l'IP `192.168.0.10` (adresse IP du directeur) a accédé à la page d'accueil à plusieurs reprises, avec un statut 200, indiquant que la réponse a abouti sans erreur.  

- Fichier `error.log` correspondant au serveur `woodytoys.lab` :  
![serveur web error log level warn debug](https://github.com/user-attachments/assets/940d70ed-613f-4cab-b715-f569318574a7)

Ces lignes indiquent que le module `mod_authz_core` a vérifié les règles d'autorisation et que l'accès a été accordé au client `192.168.0.10`. La baisse du niveau des logs à `debug` permet d'obtenir des messages plus détaillés sur les autorisations.  

