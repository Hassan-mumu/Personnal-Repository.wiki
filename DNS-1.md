## Identification du problème
- ping depuis le client directory vers l'adresse www.google.com génère une erreur :
![Analyse client (ip + internet)](https://github.com/user-attachments/assets/6ccf3b01-b410-41b6-ba70-1427448ca404)

Expliquez, du point de vue de l'utilisateur, ce qui ne marche pas dans l'infrastructure.  Utilisez pour cela les outils utilisateurs (ping, links, mutt, ...) et montrez les outputs obtenus.  

## Collecte des symptômes

- named-checkconf depuis le resolveur affiche une erreur
![chechkconf_error](https://github.com/user-attachments/assets/b37852c2-f2d7-44b0-9675-6bed19539cbd)

- dig pour faire une requete inverse :
![dig client](https://github.com/user-attachments/assets/bef2bc5f-1f27-465f-8341-2de39dd62a0e)

- nslookup vers google affiche une erreur : 
![nslookup googoo](https://github.com/user-attachments/assets/8d2644dd-b9df-4d11-86c4-76e5f63031a7)

Quels outils d'investigation sont intéressants
 dans cette situation ? Pour chacun d'eux : 

Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
Donnez un screenshot de l'output obtenu 
Indiquez ce que vous déduisez de cet output
Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ... 

## Description du problème 

- le résolveur accepte les requêtes récursive depuis le mauvais sous réseau(192.168.1.0)
![named conf resolv dns1 ](https://github.com/user-attachments/assets/03a29e0e-f095-4433-8b5a-62f7f38a1848)


Où se trouve l'erreur?   
Quel est le lien entre les symptômes et cette erreur? 

## Proposition de solution 
Que faire pour régler le problème? 
Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 
