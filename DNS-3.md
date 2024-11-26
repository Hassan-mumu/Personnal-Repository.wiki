## Identification du problème
- ping depuis le client directory vers ns de www.woodytoys.lab n'a pas aboutit :

![ping woody fail](https://github.com/user-attachments/assets/b95c8718-46c8-468d-9c72-2c5eee6b01e7)

- erreur dans la résolution de la zone inverse n'a pas aboutit : 
![dig reverse fail nxdomain](https://github.com/user-attachments/assets/071dcc4e-2be4-4c56-b4aa-aee041f5ee03)


## Collecte des symptômes

- nslookup vers l'adresse woodytoys est inconnu :

![nslookup woody  nxdomain fail](https://github.com/user-attachments/assets/0558d6b7-95ce-49bf-9406-644572ddd8eb)

- dig depuis le serveur du resolveur vers l'adresse de woodytoys n'a pas aboutit, affichant une erreur NXDOMAIN tandis que dig depuis le serveur soa vers l'adresse de woodytoys à aboutit :

![dig reverse fail nxdomain](https://github.com/user-attachments/assets/b7e6b4c6-5345-4013-b05c-8196925728db)

![dig request soa to woody sucess](https://github.com/user-attachments/assets/764d1dcf-b140-4af4-90b1-16201557d869)


## Description du problème 
### Zones Manquantes:
On voit ici que le résolveur n'arrive pas à rediriger la requetes vers le serveur dns correspondant. En faisant en un checkconf, celui ci ne semble indiquer aucun problème.

On peut voir en faisant une capture wireshark lors du dig depuis le résolveur vers l'adresse woodytoys.lab, qu'il répond avec un "no such name", sauf qu'il cherche depuis ses serveurs dns racines (ici a.root-servers.net) qui est le comportement par défaut d'un résolveur.

![wireshark no such name in root](https://github.com/user-attachments/assets/d06d09a4-6dfc-423d-918c-ccc9ef5876ea)

Effectivement, on voit là dans le fichier de conf du résolveur qu'il ne possède pas de zones autoritaires pour woodytoys.lab à rediriger vers le soa, ni pour la zone inverse:

![resolv zone conf missing zones](https://github.com/user-attachments/assets/44d1b44c-8290-4da4-b088-972b402faabc)

## Proposition de solution 
Ajouter les zones de type forward vers le serveur soa :

![resolv conf correction](https://github.com/user-attachments/assets/23028ace-f002-473e-961f-946606be9450)

resultats :

![ping woody sucess](https://github.com/user-attachments/assets/bcad7e7e-68e8-4195-8fd4-9f7cf9af042d)
![dig res woody sucess](https://github.com/user-attachments/assets/f6cfc84e-e920-469d-97bb-ade626be2d0e)
![dig reverse sucess](https://github.com/user-attachments/assets/6aa9a130-d088-4c63-90a2-4b80c42916b5)
