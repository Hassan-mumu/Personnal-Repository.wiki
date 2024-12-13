## Informations

### Participant 1 : 
**Nom :** Diallo  
**Prénom :** Alhssanesanée  
### Participant 2 :
**Nom :** Bouziani  
**Prénom :** Rajae

---
**Date :** 13/12/2024  
**Classe :** 1TL1  

---

## Initialisation
- création des répertoire
- activation des modules
- activation des sites blog et www

![modules et sites](https://github.com/user-attachments/assets/b341af0b-7fb0-4214-b1c0-9470d01d42fb)
![sites-activation](https://github.com/user-attachments/assets/6408758a-e2a6-465f-abe5-587bb873fa43)


## Identification du problème

**Depuis les machines directeur et atelier**

links 404 ERROR http://www.woodytoys.lab :

![links www 404](https://github.com/user-attachments/assets/9f398254-fd1c-42bc-b63f-3d86409c6800)

links http://www.woodytoys.lab/index.html :

![links 3w  index html](https://github.com/user-attachments/assets/01fc7bfd-f4ef-4362-af84-ee9cf5e96baf)

links http://blog.woodytoys.lab et links http://blog.woodytoys.lab/index.html :

![links blog index html ](https://github.com/user-attachments/assets/7fe430a9-54cb-46ea-8d62-54543aac1268)


## Collecte des symptômes

### Après activation des modules et des sites virtuels :

trace wireshark de la page www.woodytoys.lab :

![wireshark response links 3w woody 404](https://github.com/user-attachments/assets/5d2c3402-2d90-43e7-ba1d-6b8e2d07f60c)

trace wireshark de la page www.woodytoys.lab en lui précisant la page index.html
![wireshark links response 3w index 200](https://github.com/user-attachments/assets/109f1fbc-f02f-4b76-8165-c2a726472add)

## Description du problème 
### ERROR 404

On observe qu'étrangement on arrive à accéder à la page de www qu'en lui précisant la page index.html quand on ne lui précise pas il ne trouve pas la page d'où l'erreur 404 NOT FOUND, visible sur la trace wireshark en réponse à la requête de la page. Ceci indique potentiellement que dans la configuration de base de la page www, celui-ci ne cherche pas au bon endroit ou alors qu'il ne trouve pas ce qu'il cherche. Ceci étant dit on a bien vu que la page existe donc reste la seul hypothèse que par défaut il ne trouve pas ce qu'il cherche car il cherche une page qui n'existe potentiellement pas, car quand on lui précise la page index.html celle-ci existe bel et bien.

![conf www directory index false](https://github.com/user-attachments/assets/714af526-b178-4539-916f-2ad1443ca50a)

Effectivement on peut voire que dans la configuration du site www.woodytoys.lab, il y a la directive DirectoryIndex qui indique la page home.html .
Celle-ci précise que quand aucun fichier n'est spécifié dans l'URL, le serveur renvoie par défaut la page home.html . L'erreur 404 NOT FOUND indique de ce fait que celle-ci n'existe pas.

![missing home html ](https://github.com/user-attachments/assets/4868d686-003a-475d-ad0b-6308467d8dc9)


## Proposition de solution 

Il suffit de remplacer la valeur DirectoryIndex par "index.html" au lieu de "home.html" :

![conf www directoryIndex correction](https://github.com/user-attachments/assets/4315ea9c-5874-4563-aff6-36b0a8809d52)

links http://www.woodytoys.lab et links http://blog.woodytoys.lab :

![links 3w woody success](https://github.com/user-attachments/assets/9f9e96be-9512-4b1c-861a-17189fb271d4)

![links blog woody sucess](https://github.com/user-attachments/assets/e9e7d8ee-ff42-4f96-9904-ba5cc638b977)
