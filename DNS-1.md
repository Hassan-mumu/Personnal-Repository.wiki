# Analyse DNS d’un sous-réseau  

**Nom :** Diallo  
**Prénom :** Alhssanesanée  
**Date :** 03/12/2024  
**Classe :** 1TL1  

---

## Identification du problème  

### 1. Échec de communication vers Internet  
Un **ping** depuis le client **directory** vers l’adresse **www.google.com** génère une erreur :  
![Analyse client (ip + internet)](https://github.com/user-attachments/assets/6ccf3b01-b410-41b6-ba70-1427448ca404)  

### 2. Échec de communication vers un domaine local  
Un **ping** depuis le client **directory** vers l’adresse **www.woodytoys.lab** échoue également :  
![ping woody failed](https://github.com/user-attachments/assets/166f4328-1d48-4932-bd84-a7d2ddb90818)  

---

## Collecte des symptômes  

### 1. Erreur de configuration détectée avec *named-checkconf*  
L’exécution de la commande **named-checkconf** sur le résolveur révèle une absence de la directive `forward only` pour la zone inverse :  
![checkconf_error](https://github.com/user-attachments/assets/b37852c2-f2d7-44b0-9675-6bed19539cbd)  

### 2. Refus des requêtes inverses (dig)  
Une requête inverse exécutée avec **dig** est refusée (status REFUSED) :  
![dig client](https://github.com/user-attachments/assets/bef2bc5f-1f27-465f-8341-2de39dd62a0e)  

### 3. Échec de résolution avec *nslookup*  
Une requête **nslookup** vers Google échoue également, avec une erreur indiquant que la récursion n’est pas disponible pour cette adresse :  
![nslookup googoo](https://github.com/user-attachments/assets/8d2644dd-b9df-4d11-86c4-76e5f63031a7)  

---

## Description du problème  

### 1. Erreur liée à `forward only`  
Le résolveur tente de résoudre les requêtes localement avant de les transmettre aux serveurs DNS autoritaires associés. Cela bloque certaines requêtes :  
![zones woody et rev resolv](https://github.com/user-attachments/assets/35d36060-a792-46ea-bb47-fd4e82d7d25c)  

### 2. Problème de récursion (Recursion Not Allowed)  
Pour chaque requête DNS refusée (dig ou nslookup), il est indiqué que la récursion est désactivée pour l’adresse du client.  

#### Analyse Wireshark :  
- La capture montre que le client demande une résolution récursive (**flag RD = 1**) au serveur résolveur :  
![wireshark flag client server demande recursive](https://github.com/user-attachments/assets/47f62131-7639-48b9-a347-f8204adbbae2)  

- En réponse, le serveur refuse la requête et désactive la récursion (**flag RA = 0**) :  
![wireshark flag reponse server client recursion indisponible](https://github.com/user-attachments/assets/62504af7-5c29-40f5-b661-7a226c95378e)  

#### Cause :  
Après examen de la configuration du résolveur, il est constaté que les requêtes récursives sont autorisées uniquement pour le sous-réseau **192.168.1.0**, ce qui bloque les requêtes provenant du client situé dans le sous-réseau **192.168.0.0** :  
![named conf resolv dns1](https://github.com/user-attachments/assets/03a29e0e-f095-4433-8b5a-62f7f38a1848)  

---

## Proposition de solution  

### 1. Autoriser les requêtes récursives sur le bon sous-réseau  
Dans la configuration du résolveur, remplacez le sous-réseau **192.168.1.0** par **192.168.0.0** pour autoriser les requêtes provenant des bonnes adresses IP :  
![good recursion](https://github.com/user-attachments/assets/cbeb9570-ebbe-46cd-9c5f-16116f88d4ab)

Une fois cette correction effectuée, le **ping** vers **www.woodytoys.lab** réussit :  
![ping woody success](https://github.com/user-attachments/assets/778750d5-d5cc-43ec-ac7f-68716ad346e3)  

### 2. Ajout de la directive `forward only`  
Ajoutez la directive `forward only` aux zones **woodytoys.lab** et **0.168.192.in-addr.arpa** dans la configuration du résolveur. Cela permet au résolveur de transmettre les requêtes directement aux serveurs autoritaires sans tenter de les résoudre lui-même.  

Exemple de configuration corrigée :  
![forwarder correction](https://github.com/user-attachments/assets/651b5579-4e14-48b4-ab3f-5b1f6c56a3de)  

Résultat : une requête inverse avec **dig** aboutit avec succès :  
![dig reverse success](https://github.com/user-attachments/assets/5f7d0219-2b09-4ff1-ae5d-b9392cee560f)  

---

## Conclusion  
Avec ces corrections, le résolveur DNS fonctionne correctement pour toutes les requêtes provenant du sous-réseau **192.168.0.0** et relaie les requêtes de manière appropriée en utilisant les serveurs autoritaires configurés.  

---

## Astuces supplémentaires  
- **Analyse Wireshark** : Surveillez les drapeaux RD (Recursion Desired) et RA (Recursion Available) pour diagnostiquer les problèmes de récursion.  
- **Commandes utiles** :  
  - `named-checkconf` : Vérifie la validité des fichiers de configuration BIND.  
  - `named-checkzone` : Valide les fichiers de zone.  
  - `dig` et `nslookup` : Outils de diagnostic DNS pour tester les résolutions de noms.  
