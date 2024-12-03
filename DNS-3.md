# Analyse des problèmes de résolution DNS  

**Nom :** Diallo  
**Prénom :** Alhssanesanée  
**Date :** 03/12/2024  
**Classe :** 1TL1  

---

## Identification du problème  

### 1. Échec du ping vers le serveur DNS  
Un **ping** depuis le client directory vers le serveur DNS de **www.woodytoys.lab** n’a pas abouti :  
![ping woody fail](https://github.com/user-attachments/assets/b95c8718-46c8-468d-9c72-2c5eee6b01e7)  

### 2. Erreur de résolution de la zone inverse  
Le test **dig** pour la zone inverse a échoué avec une erreur **NXDOMAIN** :  
![dig reverse fail nxdomain](https://github.com/user-attachments/assets/071dcc4e-2be4-4c56-b4aa-aee041f5ee03)  

---

## Collecte des symptômes  

### 1. Résolution DNS échouée avec *nslookup*  
Une requête **nslookup** vers **www.woodytoys.lab** indique que l’adresse est inconnue :  
![nslookup woody  nxdomain fail](https://github.com/user-attachments/assets/0558d6b7-95ce-49bf-9406-644572ddd8eb)  

### 2. Résultats divergents pour les tests *dig*  
- Un **dig** depuis le serveur du résolveur vers **www.woodytoys.lab** retourne une erreur **NXDOMAIN** :  
  ![dig reverse fail nxdomain](https://github.com/user-attachments/assets/b7e6b4c6-5345-4013-b05c-8196925728db)  
- Cependant, un **dig** depuis le serveur SOA vers la même adresse aboutit correctement :  
  ![dig request soa to woody sucess](https://github.com/user-attachments/assets/764d1dcf-b140-4af4-90b1-16201557d869)  

---

## Description du problème  

### 1. Zones manquantes  
Le résolveur DNS ne redirige pas correctement les requêtes vers le serveur DNS correspondant.  
- La commande **named-checkconf** ne signale aucun problème.  
- Une capture Wireshark réalisée lors d’un **dig** montre que le résolveur répond avec un message **"no such name"**. Cette réponse provient des serveurs DNS racines (par exemple **a.root-servers.net**), ce qui est le comportement par défaut d’un résolveur sans configuration spécifique :  
  ![wireshark no such name in root](https://github.com/user-attachments/assets/d06d09a4-6dfc-423d-918c-ccc9ef5876ea)  

### 2. Configuration incomplète  
La configuration du résolveur ne contient pas de zones autoritaires ou de redirections vers le serveur SOA pour **www.woodytoys.lab** ni pour la zone inverse :  
![resolv zone conf missing zones](https://github.com/user-attachments/assets/44d1b44c-8290-4da4-b088-972b402faabc)  

---

## Proposition de solution  

### 1. Ajouter les zones manquantes  
Ajoutez les zones de type `forward` dans la configuration du résolveur pour rediriger les requêtes vers le serveur SOA correspondant :  
![resolv conf correction](https://github.com/user-attachments/assets/23028ace-f002-473e-961f-946606be9450)  

---

## Résultats après correction  

### 1. Ping réussi  
Un **ping** vers **www.woodytoys.lab** aboutit correctement :  
![ping woody sucess](https://github.com/user-attachments/assets/bcad7e7e-68e8-4195-8fd4-9f7cf9af042d)  

### 2. Résolution DNS réussie  
- Le test **dig** pour **www.woodytoys.lab** réussit désormais :  
  ![dig res woody sucess](https://github.com/user-attachments/assets/f6cfc84e-e920-469d-97bb-ade626be2d0e)  
- La résolution de la zone inverse fonctionne également correctement :  
  ![dig reverse sucess](https://github.com/user-attachments/assets/6aa9a130-d088-4c63-90a2-4b80c42916b5)  

---

## Conclusion  

La correction a permis au résolveur DNS de rediriger correctement les requêtes grâce à l’ajout des zones manquantes dans la configuration.  

---

## Commandes utiles  
- `named-checkconf` : Valide la configuration BIND.  
- `dig` et `nslookup` : Testent la résolution DNS.  
- Wireshark : Permet d’analyser les réponses réseau en profondeur.  
