## Identification du problème
- ping www.woodytoys.lab affiche une erreur :

![ping woody error](https://github.com/user-attachments/assets/04d90be8-5f79-45a9-b012-875ad7a7790f)
 
## Collecte des symptômes

- dig de la zone inverse sur le client affiche une erreur : 

![dig reverse fail](https://github.com/user-attachments/assets/29a1c66b-b103-43e3-8508-08d890bcc6f7)

- checkconf du resolveur affiche une erreur, indiquant qu'il manque "forwarder only" :
![checkconf resolv fail](https://github.com/user-attachments/assets/ec2db633-fcc5-4198-a703-f0626c802134)

- nslookup depuis le client vers l'adresse www.woodytoys.lab affiche l'erreur comme quoi elle n'existe pas (NXDOMAIN):

![nslookup woody fail](https://github.com/user-attachments/assets/cd40298f-fe86-4b9b-83ae-94ca0e227209)

### Après ajout du forward only :
- dig dans la config du resolveur :

![dig resolv_woody fail](https://github.com/user-attachments/assets/68347247-82b7-4e82-adef-692be1fff298)

- nslookup vers woodytoys.lab :

![nslookup  fo woody fail](https://github.com/user-attachments/assets/f9c76e85-956a-4bc6-92a5-7246da22c362)

## Description du problème :

### Forward only :

En faisant un "named-checkconf" dans le serveur du resolveur on observe qu'il manquait la ligne forward only sans quoi les zones de type forward sont géré en mode forward first qui redirige les requetes vers les serveur dns racine pour savoir si la machine rechercher est dans leur zone sans trouver de réponses, d'où l'erreur NXDOMAIN.

### Mauvaise configuration SOA
Après avoir rajouter la ligne "forward only" aux zone du resolveur, cela ne resout pas le problème car il affiche l'erreure SERVFAIL. A partir de là on peut en déduire que serveur du résolveur parvient à redirigé la requetes vers le serveur SOA, le problème vient alors de la configuration du SOA. On y observe alors que celui ci n'écoute que l'interface de boucle local (localhost), bien qu'on autorise les requetes de tout le sous réseau dans allow query.

![conf soa ](https://github.com/user-attachments/assets/acc78e79-27d2-4aed-b98c-278e81734d1f)

## Proposition de solution 

- Ajouter la ligne forward only pour permettre les requetes d'etre redirigé vers le bon serveur

![resolv conf correction](https://github.com/user-attachments/assets/757638af-beb9-41b9-822a-6df4e446ddce)

- Permettre au serveur authoritaire d'écouter les requetes venant des interfaces du réseau en permettant au serveur d'ecouter toutes les interfaces.

![soa conf correction ](https://github.com/user-attachments/assets/50ca7382-2abf-4c01-8554-8729c754e374)

### Resultat :

![ping woody sucess](https://github.com/user-attachments/assets/608f660f-b6f0-4bda-8903-b2f5f5ce3d5a)

![dig res woody sucess](https://github.com/user-attachments/assets/467cb1e8-7236-475c-9875-9fc636442759)

![dig reverse sucess](https://github.com/user-attachments/assets/50083645-c2af-4e81-88fd-c77edc0560e3)


