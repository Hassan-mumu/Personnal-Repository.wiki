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

- Check config apache sur le serveur web:
 
![serveur web config no global servname](https://github.com/user-attachments/assets/d50ba272-80c3-4909-88cd-d61bf000d25b)


## Description du problème 
### Bad DHCP completion
En tentant d'accéder à l'adresse de www.woodytoys.lab via `links http://www`, on voit afficher l'erreur `host not found`, "hote non trouvé". Indiquant qu'il n'a pas su trouvé la page correspondant à cette adresse. Je propose qu'on aille voire en détails la trace wireshark correspondant:
 
![wireshark links www woodytab no such name](https://github.com/user-attachments/assets/7336ce2a-f9d1-4da4-8e6e-e2f135446e74)

cette image correspond à la réponse à la requête envoyé par le directeur pour `links http://wwww`. On voit ici que la requetes pour www à été traduite en www.woodytoys.tab et la réponse à la requetes est "no such name". effectivement il ne peut renvoyé l'adresse ip pour l'adresse www.woodytoys.tab car celle ci n'éxiste pas et est une erreur. Ce comportement provient du service dhcp qui s'occupe de compléter les nom court par son nom de domaine.

### Wrong Server IP
On voit également que parmis les symptomes, le dig et le nslookup semble fonctionner correctement le service dns et renvoie bien l'adresse ip correspondant sans afficher d'erreur. Sauf que, cette ip, `192.168.0.7` semble n'être affecter à aucune machine, quand on regarde le ping vers www.woodytoys.lab, on voit afficher l'erreur `host unreacheable` qui semble dire qu'il n'arrive pas à accéder à l'hote à l'adresse 192.168.0.7. Celle ci à été renvoyé en tentant de résoudre l'adresse www.woodytoys.lab, ce qui correspond normalement à l'adresse pour le web car www correspond à l'adresse du web et qui à normalment l'adresse ip 192.168.0.4

### Port not listening 
Après avoir initialisé le serveur web, il était normal de vérifier la config su serveur et il était intéressant de constater que le vhost était en écoute sur le port 80 mais plus précisément sur l'adresse de boucle local 127.0.0.1, ce qui pourrait empêché le directeur d'accéder à la page www.woodytoys.lab, l'accès lui étant refusé.

Ce qui me pousse à voire sur qu'elle adresse le serveur est globalement en écoute. En lançant la commande Netstat -nltp sur le serveur web voilà ce qu'on peut voire:

![serveur web netstat boucle local](https://github.com/user-attachments/assets/980d90fe-0536-4e9f-b3b7-700673487e8d)

Effectivement on peut voire que le problème s'applique à tout le serveur apache, ici avec le serveur en écoute sur l'adresse de boucle local seulement.