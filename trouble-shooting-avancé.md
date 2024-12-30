## Information
**Nom :** Diallo  
**Prénom :** Alhssanesanée  
**Date :** 28/12/2024  
**Classe :** 1TL1  

## Contexte

Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL raccourcie "http://www" dans son navigateur.  Depuis peu, cela ne fonctionne plus.  

Récemment, le stagiaire a été renvoyé suite à une accumulation d'erreurs.  Il semblerait qu'il soit parti fâché, en laissant quelques "surprises" dans les configurations.  

Pourrez-vous faire en sorte que le directeur puisse à nouveau accéder à l'intranet selon ses habitudes?  

### Initialisation du labo

- Création des répertoire sites-enabled et mods-enabled :

![serveur webcreation repertoires](https://github.com/user-attachments/assets/4369d2e0-74a4-475e-9874-d12f5cfd591f)

- Activation des modules :

![serveur web activation des modules](https://github.com/user-attachments/assets/018e6681-648a-4c9b-b9b9-fcaad976bc13)



- Activation du virtual host pour www.woodytoys.lab :

![serveur web activation vhost www](https://github.com/user-attachments/assets/1506b4a0-9b55-4ae9-aa5f-1077f66cdd20)


## Identification du problème

### Démarrage du service apache

- Erreur au démarrage, chemins introuvables: 
 
![serveur web www missing path index and log](https://github.com/user-attachments/assets/f3553ee4-3a23-4128-b638-ef76d24062b4)

### Post créations des chemins:

- Tentative d'accès à la page http://www depuis le directory error:

![directory host not found error www](https://github.com/user-attachments/assets/3fda53d6-0c9e-44c7-9947-8727012b16ea)

## Collecte des symptômes
- Résolution dns pour l'adresse ip de www.google.com et www.woodytoys.lab via ping :

![directory ping google success while ping woody failed](https://github.com/user-attachments/assets/1b83a839-11b8-407d-82a2-d549da753885)

- Résolution dns pour l'adresse ip de www.woodytoys.lab via dig:

![directory dig woody to ip  7](https://github.com/user-attachments/assets/f7c2d5fd-d0f7-4091-96d4-f148ab6c5f9f)

- Résolution dns pour l'adresse ip de www.woodytoys.lab via nslookup:

![directory nslookup woody success to  7 ](https://github.com/user-attachments/assets/34ecd4c3-9c43-4229-ac77-81a1c8ee9947)

- Checkconf et checkzone soa :

![soa check conf and zone correct](https://github.com/user-attachments/assets/d39b394d-aee4-4083-8ff4-7c88c0041ca1)

- Check config apache sur le serveur web:
 
![serveur web config no global servname](https://github.com/user-attachments/assets/d50ba272-80c3-4909-88cd-d61bf000d25b)


## Description du problème 
### Missing paths
La première erreur apparait au démarrage du service, montrant clairement l'absence des chemins pour les logs et les pages du sites pour le site www.woodytoys.lab.

### Bad DHCP completion
En tentant d'accéder à l'adresse de www.woodytoys.lab via `links http://www`, on voit afficher l'erreur `host not found`, "hote non trouvé". Indiquant qu'il n'a pas su trouvé la page correspondant à cette adresse. Je propose qu'on aille voire en détails la trace wireshark correspondant:
 
![wireshark links www woodytab no such name](https://github.com/user-attachments/assets/7336ce2a-f9d1-4da4-8e6e-e2f135446e74)

cette image correspond à la réponse à la requête envoyé par le directeur pour `links http://wwww`. On voit ici que la requetes pour www à été traduite en www.woodytoys.tab et la réponse à la requetes est "no such name". effectivement il ne peut renvoyé l'adresse ip pour l'adresse www.woodytoys.tab car celle ci n'éxiste pas et est une erreur. Ce comportement provient du service dhcp qui s'occupe de compléter les nom court par son nom de domaine.

Nottons également que le serveur DNS a trouvé des informations sur le domaine de niveau supérieur (tab), probablement via une délégation DNS.
Il a renvoyé un enregistrement SOA pour tab, indiquant que le domaine tab est géré par le serveur a.nic.tab.

### Wrong Server IP
On voit également que parmi les symptômes, le dig et le nslookup semble fonctionner correctement le service dns et renvoie bien l'adresse ip correspondant sans afficher d'erreur, également confirmé par le checkconf et le checkzone effectué sur les serveur qui ne renvoie rien. Sauf que, cette ip, `192.168.0.7` semble n'être affecter à aucune machine, quand on regarde le ping vers www.woodytoys.lab, on voit afficher l'erreur `host unreacheable` qui semble dire qu'il n'arrive pas à accéder à l'hôte à l'adresse 192.168.0.7. Celle ci à été renvoyé en tentant de résoudre l'adresse www.woodytoys.lab, ce qui correspond normalement à l'adresse pour le web car www correspond à l'adresse du web et qui à normalement l'adresse ip 192.168.0.4

### server not listening 
Après avoir initialisé le serveur web, il était normal de vérifier la config su serveur et il était intéressant de constater que le vhost était en écoute sur le port 80 mais plus précisément sur l'adresse de boucle local 127.0.0.1, ce qui pourrait empêché le directeur d'accéder à la page www.woodytoys.lab, l'accès lui étant refusé.

Ce qui me pousse à voire sur qu'elle adresse le serveur est globalement en écoute. En lançant la commande Netstat -nltp sur le serveur web voilà ce qu'on peut voire:

![serveur web netstat boucle local](https://github.com/user-attachments/assets/980d90fe-0536-4e9f-b3b7-700673487e8d)

Effectivement on peut voire que le problème s'applique à tout le serveur apache, ici avec le serveur en écoute sur l'adresse de boucle local seulement.

## Proposition de solution
### Path missing

Créer les chemins pour le serveur du domaine woodytoys.lab:
- Création du chemin pour la page à l'emplacmeent correspondant au chemin indiqué dans la configuration du site `/var/www/html/www` et création de la page:

![serveur web www creating www path and site](https://github.com/user-attachments/assets/209ccbc3-d456-412d-bb68-6f7c25d1471b)

- Création du chemins des journeaux pour le site à l'emplacement suivant `/var/log/apache2/www`, comme ceci:

![serveur web creating www log path ](https://github.com/user-attachments/assets/ea8ce316-6f4f-474e-b493-ba2d49874e21)

### DHCP
- Dans la configuration du serveur DHCP, le fichier dhcp.conf, changer la valeur pour le paramètre option domain-name par woodytoys.lab au lieu de woodytoys.tab.

![serveur dhcp wrong domain-name](https://github.com/user-attachments/assets/fc04a325-b6ec-4b89-befe-0ae417e85dcd)

Cela aura pour effet de résoudre l'adresse court par le bon nom de domaine et pour conséquence l'erreur rencontré `host not found` (voire première tentative d'accès à www) mais plutôt ceci:

![directory links to www error, no route](https://github.com/user-attachments/assets/142a51ab-1ec9-4315-92d9-2b538671ad49)


### DNS

L'erreur vu dans la section précédente après avoir résout le problème du dhcp est du à la configuration dns, plus précisément au fichier de zone pour woodytoys.lab dans le serveur soa, qui redirige vers une adresse ip qui n'existe pas, ici `19.168.0.7`. Celle ci doit etre remplacé par `192.168.0.4 ` étant l'adresse ip du serveur web.

![image](https://github.com/user-attachments/assets/3b595778-3867-4f2b-b2db-04693452ee57)

Maintenant si on tente d'accéder au site web de la manière dont ont veut qu'elle soit accéssible on a ceci, l'erreur suivante:

![image](https://github.com/user-attachments/assets/f0226e26-5595-47cb-bb6a-a3ccd79cc63c)

### WEB

Pour le dernier problème on a déjà vu que le serveur n'écoutait que sur l'adresse de boucle local, Raison pour laquelle la connexion à été refusé par le serveur effectivement c'est l'erreur qu'on voit, du particulièrement au problème cité plus tôt concernant la configuration du serveur web et plus précisément à propose des adresses sur lesquelles le serveur est en écoute.

![wireshark refused connexion ](https://github.com/user-attachments/assets/1d755367-e8a0-4737-9292-3e05d55e3765)
![wireshark refused connexion details](https://github.com/user-attachments/assets/20664cc6-e305-4ef6-99bb-65d1c7ba4963)

On peut voire ici notemment les 3 tentatives de connexions qui ont visiblement échoué étant donné le refus du coté serveur (192.168.0.4), les connexions ayant visiblement subit une interruption pour empéché la connexion avec celle-ci 

-fichier pots.conf:

![image](https://github.com/user-attachments/assets/40845908-cc90-47c7-85cc-e6c7fb802c6f)

Remplacer la valeur du parametre `Listen` par 80 pour qu'elle écoute seulement sur le port 80

- fichier de configuration du site www.woodytoys.lab:

![image](https://github.com/user-attachments/assets/429ebf25-c407-4850-86a3-16b61c0d2c09)

Remplacer la valeur pour les virtualhost non plus par `127.0.0.1:80` mais plutot par `*:80` pour qu'elle puisse écouter toutes les connexions

Enfin on doit tomber sur le résultat escompter, du moins pour ma part, le directeur peut à nouveau accéder au site de woodytoys.lab via `http://www`:

- `links http://www` depuis le directeur:

![image](https://github.com/user-attachments/assets/9d8a1bb9-f2c0-49c3-ad01-c553d05d874a)

- fichier acces.log correspondant au serveur woodytoys.lab:

![image](https://github.com/user-attachments/assets/2ebea00d-b926-4e33-a0c2-2766e135816d)

Ces lignes montrent que le client avec l'IP 192.168.0.10 (adresse IP du directeur) a accédé à la page d'accueil (/ à la racine du site) à plusieurs reprises,(À 23:34:39, 23:35:21, 23:35:37, etc). Le client utilise le navigateur Links en mode texte sur un système Linux. Les réponses du serveur étaient toutes de statut 200, indiquant que la réponse à aboutit sans erreur,  avec une taille de 294 octets.

- fichier error.log correspondant au serveur woodytoys.lab:

![serveur web error log level warn debug](https://github.com/user-attachments/assets/940d70ed-613f-4cab-b715-f569318574a7)

Ces lignes indiquent que le module mod_authz_core a vérifié les règles d'autorisation configurées pour le site, et que l'accès a été accordé au client 192.168.0.10. En baissant le niveau des log à debug je peux recevoir ce type de retour qui augmentent la verbosité des messages de logs reçues.