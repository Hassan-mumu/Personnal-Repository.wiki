## Identification du problème
- ping depuis le client directory vers l'adresse www.google.com génère une erreur :
![Analyse client (ip + internet)](https://github.com/user-attachments/assets/6ccf3b01-b410-41b6-ba70-1427448ca404)

- ping depuis le client directory vers l'addresse www.woodytoys.lab à échouer :
 
![ping woody failed](https://github.com/user-attachments/assets/166f4328-1d48-4932-bd84-a7d2ddb90818)

## Collecte des symptômes

- named-checkconf depuis le résolveur affiche ici clairement qu'il manque forward only au fichier de zone pour la zone inverse.  
![chechkconf_error](https://github.com/user-attachments/assets/b37852c2-f2d7-44b0-9675-6bed19539cbd)

- dig pour faire une requête inverse de façon récursive qui lui à été refusé:
![dig client](https://github.com/user-attachments/assets/bef2bc5f-1f27-465f-8341-2de39dd62a0e)

- nslookup vers google affiche une erreur, qui comme pour dig , indique que la récursion n'est pas disponible pour cette adresse :
 
![nslookup googoo](https://github.com/user-attachments/assets/8d2644dd-b9df-4d11-86c4-76e5f63031a7)

## Description du problème 

- le résolveur accepte les requêtes récursive depuis le mauvais sous réseau(192.168.1.0), ce qui empêche les requêtes depuis le client: 

![named conf resolv dns1 ](https://github.com/user-attachments/assets/03a29e0e-f095-4433-8b5a-62f7f38a1848)

- le résolveur tente de résoudre les requêtes localement avant de les relayer aux serveur autoritaires correspondant.

![zones woody et rev resolv](https://github.com/user-attachments/assets/35d36060-a792-46ea-bb47-fd4e82d7d25c)

## Proposition de solution 

### Autorisé les requête récursive sur le bon réseau
Dans la configuration du résolveur, on va remplacer le sous-réseau 192.168.1.0 par 192.168.0.0 pour autorisé les requêtes récursive venant du bon réseau

![good recursion](https://github.com/user-attachments/assets/a5bb271a-cafd-4e28-b752-f3b071fb8d8d)

![ping woody success](https://github.com/user-attachments/assets/778750d5-d5cc-43ec-ac7f-68716ad346e3)

### forward only
Ajouté la ligne "forward only" aux zone woodytoys.lab et à la zone "0.168.192.in-adrr.arpa", cela permet d'empêcher le résolveur de résoudre lui même les requêtes en les envoyant à ses serveur dns racine et donc il n'a d'autre choix que de relayer la requête à son serveur attitré.

![forwarder correction](https://github.com/user-attachments/assets/651b5579-4e14-48b4-ab3f-5b1f6c56a3de)

![dig reverse sucess](https://github.com/user-attachments/assets/5f7d0219-2b09-4ff1-ae5d-b9392cee560f)
