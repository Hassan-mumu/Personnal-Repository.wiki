# Analyse DNS d’un sous-réseau  

**Nom :** Diallo  
**Prénom :** Alhssanesanée  
**Date :** 03/12/2024  
**Classe :** 1TL1  

---

## Identification du problème  

### 1. Échec de communication vers Internet  
Un **ping** vers **www.google.com** affiche une erreur :  
![ping goo fail](https://github.com/user-attachments/assets/4b1085d8-bb7a-4c65-af54-9834d57bbba7)  

### 2. Échec de communication vers un domaine local  
Un **ping** vers **www.woodytoys.lab** affiche également une erreur :  
![ping woody error](https://github.com/user-attachments/assets/04d90be8-5f79-45a9-b012-875ad7a7790f)  

---

## Collecte des symptômes  

### 1. Échec des requêtes inverses (dig)  
L’exécution de **dig** sur la zone inverse depuis le client retourne une erreur :  
![dig reverse fail](https://github.com/user-attachments/assets/29a1c66b-b103-43e3-8508-08d890bcc6f7)  

### 2. Erreur détectée avec *named-checkconf*  
La commande **named-checkconf** sur le résolveur indique qu’il manque la directive `forward only` :  
![checkconf resolv fail](https://github.com/user-attachments/assets/ec2db633-fcc5-4198-a703-f0626c802134)  

### 3. Résolution DNS échouée avec *nslookup*  
Une requête **nslookup** depuis le client vers **www.woodytoys.lab** retourne une erreur **NXDOMAIN**, indiquant que le domaine n’existe pas :  
![nslookup woody fail](https://github.com/user-attachments/assets/cd40298f-fe86-4b9b-83ae-94ca0e227209)  

---

## Description du problème  

### 1. Problème lié à `forward only`  
Le manque de la directive `forward only` dans la configuration du résolveur force celui-ci à utiliser le mode par défaut **forward first**, qui tente d'interroger les serveurs racine DNS. Si aucune réponse n’est trouvée, une erreur **NXDOMAIN** est retournée.  

### 2. Mauvaise configuration du SOA (Start of Authority)  
#### Symptômes observés :  
- Les requêtes DNS envoyées depuis le client vers **www.woodytoys.lab** ou **www.google.com** provoquent une erreur **connection refused**, indiquant qu’aucun serveur n’a pu être atteint.  
- L’analyse Wireshark montre que les requêtes DNS entraînent une réponse ICMP indiquant que le port ou la destination est inatteignable :  
  ![wireshark trame icmp](https://github.com/user-attachments/assets/e5553ed0-8168-4bf8-8148-50d5ca137b37)  
  ![wireshark nslookup res to goo icmp unreachable](https://github.com/user-attachments/assets/146940d6-ec84-45ad-8659-a0c8dca61a5f)  

#### Cause probable :  
L'exécution de la commande **netstat -nltpu** montre que le serveur DNS écoute uniquement sur l’interface **127.0.0.1** (loopback). Aucune autre adresse, telle que celle du sous-réseau, n’est configurée pour être écoutée. Par conséquent, les requêtes provenant du sous-réseau ne sont pas traitées :  
![netstat res only loopback](https://github.com/user-attachments/assets/2e70c79f-0611-4a24-8dc6-39efd7afcbe6)  

#### Vérification avec **dig** :  
Un test **dig** vers **www.google.com** en passant par l’interface loopback du résolveur montre que celui-ci traite correctement les requêtes, confirmant que le problème est lié aux interfaces réseau configurées :  
![dig loopback goo sucess](https://github.com/user-attachments/assets/6a22d757-8b0c-4a00-9b97-31367a989eaa)  

#### Configuration fautive :  
La configuration du résolveur montre que celui-ci est limité à l’écoute sur l’interface loopback (127.0.0.1) via le paramètre `listen-on` :  
![conf soa](https://github.com/user-attachments/assets/acc78e79-27d2-4aed-b98c-278e81734d1f)  

---

## Proposition de solution  

### 1. Ajout de la directive `forward only`  
Ajoutez la ligne `forward only` pour permettre au résolveur de rediriger correctement les requêtes vers les serveurs DNS autoritaires configurés :  
![resolv conf correction](https://github.com/user-attachments/assets/757638af-beb9-41b9-822a-6df4e446ddce)  

### 2. Permettre au résolveur d’écouter toutes les interfaces réseau  
Modifiez la configuration du résolveur pour permettre l’écoute sur toutes les interfaces réseau (0.0.0.0) au lieu de la restreindre à l’interface loopback :  
![soa conf correction](https://github.com/user-attachments/assets/50ca7382-2abf-4c01-8554-8729c754e374)  

---

## Résultats  

- Un **ping** vers **www.woodytoys.lab** réussit désormais :  
  ![ping woody sucess](https://github.com/user-attachments/assets/608f660f-b6f0-4bda-8903-b2f5f5ce3d5a)  

- Les requêtes **dig** vers **www.woodytoys.lab** et la zone inverse aboutissent correctement :  
  ![dig res woody sucess](https://github.com/user-attachments/assets/467cb1e8-7236-475c-9875-9fc636442759)  
  ![dig reverse sucess](https://github.com/user-attachments/assets/50083645-c2af-4e81-88fd-c77edc0560e3)  

---

## Conclusion  

Avec ces corrections, le serveur DNS accepte désormais les requêtes provenant de toutes les interfaces réseau et traite correctement les requêtes redirigées grâce à la configuration `forward only`.  

---

## Commandes utiles  
- `netstat -nltpu` : Vérifie les ports et adresses IP en écoute.  
- `named-checkconf` : Valide la configuration BIND.  
- `dig` et `nslookup` : Testent les requêtes DNS.  
