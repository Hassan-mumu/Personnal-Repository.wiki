## Identification du problème

-ping www.google.com affiche une erreur :

![ping goo fail](https://github.com/user-attachments/assets/4b1085d8-bb7a-4c65-af54-9834d57bbba7)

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

- dig resolveur vers www.woodytoys.lab et l'adresse www.google.com ne sont pas parvenenu à établir de connexion, celle-ci à été refusé :

![dig woody goo cannot reach](https://github.com/user-attachments/assets/52f8e475-a4bd-4f60-a0da-0872fe6b07de)

- nslookup vers l'adresse www.google.com renvoie la même erreur que pour le dig vers cette même adresse depuis le résolveur :

![nslookup connection refused](https://github.com/user-attachments/assets/7970f6de-308d-49a2-bfd8-490b4fc5012f)

- netstat -nltpu depuis le resolveur nous montre quelque chose d'interessant (ne pas faire attention au doublons) :

![netstat res only loopback](https://github.com/user-attachments/assets/2e70c79f-0611-4a24-8dc6-39efd7afcbe6)

## Description du problème :

### Forward only :

En faisant un "named-checkconf" dans le serveur du resolveur on observe qu'il manquait la ligne forward only sans quoi les zones de type forward sont géré en mode forward first qui redirige les requetes vers les serveur dns racine pour savoir si la machine rechercher est dans leur zone sans trouver de réponses, d'où l'erreur NXDOMAIN.

### Mauvaise configuration SOA
tout d'abord, on constate que les requetés DNS émise par le client du résolveurs vers woodytoys ou bien google, provoquent une erreur comme quoi aucun servers n'a pu être atteint avec une erreur de connexion refusé. On peut observer en détail les trames de celle ci

On peut voir en analysant cette trame que les requêtes DNS du client on provoqué une réponse ICMP du serveur avec comme message port et destination inatteignable. Donc une requete est bien envoyé au serveur DNS sauf que celui ci refuse de les traiter.
![wireshark trame icmp](https://github.com/user-attachments/assets/e5553ed0-8168-4bf8-8148-50d5ca137b37)
![wireshark nslookup res to goo icmp unreachable](https://github.com/user-attachments/assets/146940d6-ec84-45ad-8659-a0c8dca61a5f)

Maintenant qu'on a bien compris que quelque chose n'allait pas dans la configuration du résolveur, notamment sur le traitement des requêtes, on peut voir en faisant un netstat (fournit des information sur les adresses IP, ports ouvert des processus associés) que le serveur DNS écoute uniquement sur 127.0.0.1, l'interface de loopback et marque l'absence d'autre adresses tel que l'adresses du sous-réseau actuel qui est censé s'y trouvé montrant que les requêtes venant des interfaces du sous réseaux sont également accepté et traité. On peut testé un dig depuis la machine du resolver sur l'adresse de loopback vers google pour montré que celui traite bel et bien les requêtes:

![dig loopback goo sucess](https://github.com/user-attachments/assets/6a22d757-8b0c-4a00-9b97-31367a989eaa)

effectivement quand on regarde de plus près dans la configuration du résolveur on peut voir que le serveur n'écoute que les interface sur l'adresse 127.0.0.1, à savoir l'interface de loopback, dans le paramatre listen-on. :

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


