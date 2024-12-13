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

## Identification du problème

- links http://www.woodytoys.lab/index.html refusé :

![links woody index error](https://github.com/user-attachments/assets/45aa10bc-3fa4-46b5-9de4-6bf95b3f2022)

- links http://www.woodytoys.lab refusé :

![links woody www refused](https://github.com/user-attachments/assets/22d6f42e-0e52-4ad9-927c-fbe0fdc16d01)

- links http://blog.woodytoys.lab refusé :

![links woody blog refused](https://github.com/user-attachments/assets/429abb4b-0e2e-47d7-983c-3c8ad3da54e8) 

## Collecte des symptômes

- Premier check du service web :

![mods not available](https://github.com/user-attachments/assets/0528b13d-04d2-416e-8e37-5b397ae3e936)

- Tentative de démarrage du service :

![start failed](https://github.com/user-attachments/assets/e69bed46-418a-4223-a05d-9f1c8292a463)

- check de la configuration apache :

![no mpm loaded](https://github.com/user-attachments/assets/067cda17-3861-4534-92bc-36741f2ec0d8)

### Post mods-enabled et activation des modules pour apaches

- a2ensite echec activation pour le site blog et www

![a2ensite echec](https://github.com/user-attachments/assets/b957ff1c-e21d-4276-ad4b-0b4d4c2fbb85)

## Description du problème 
### No mpm loaded
On observe qu'au démarrage du serveur apache celui-ci génère déjà plusieurs erreur comme quoi il ne trouve pas les fichier contenue dans mods-enabled.
Tentant alors de démarrer le service web, il indique alors l'erreur no_mpm_loaded signifiant que les modules pour la connexion d'apache n'ont pas été chargé au démarrage, et effectivement il manque le répertoire "mods-enabled" à la configuration servant aux modules "activé" pour le serveur apache.

![mods-enabled missing](https://github.com/user-attachments/assets/0f063699-1b95-42ea-bbb3-198feb5b201f)

le répertoire mods-available seule ne permet pas le bon fonctionnement du service web celui doit etre accompagné du mods-enabled qui lui va charger les modules et les activé pour le serveur.

### sites-enabled 

Tout comme pour mods-enabled, il existe pour les sites un répertoire dans lequel seront chargé les configuration des sites activé par le services web se trouvant dans sites-available et qui s'appelle "sites-enabled". Quand je tente d'activé les hôtes virtuels, c'est par sites-enabled que le programme tente d'accédé au sites. l'erreur indique "no such file or directory" et effectivement encore une fois on peut voire que celui ci ne s'y trouve pas. Donc pas de dites à chargé.

## Proposition de solution 
### Recréer le répertoire mods-enabled et sites-enabled
![create dir mods-enabled](https://github.com/user-attachments/assets/3a0234a6-fa35-4c2d-8389-a945570e6f7b)

![creation sites-enabled](https://github.com/user-attachments/assets/88b2180b-8110-4708-9a18-7de5f56c496e)

### réactivé les modules pour qu'au démarrage ceux-ci puisse faire fonctionné le service appache
![modules activation succeded](https://github.com/user-attachments/assets/dfd5f809-edcd-46b3-b56b-9c9bcfa611d8)

### Ne pas oublier d'activé les virtual host pour blog et pour www 
En rallumant le service et en regardant la config on voit effectivement que tout est fonctionnel sauf qu'il manque ici les hôtes virtuel.

![config apache sans virtual host](https://github.com/user-attachments/assets/2ba88693-1a4a-4d77-be50-87f3601203ce)

Pour les activer il suffit alors de lancer les commandes a2ensite, suivi du fichier de configuration du site:

![a2ensite www blog sucess](https://github.com/user-attachments/assets/767eaeee-38cf-46c1-b2fe-e4baa6dd4ee5)

![config apache all in order](https://github.com/user-attachments/assets/7f87ad46-d9a4-4c64-bd36-ce4c4a19f62b)

à noter qu'ici on peut voire que le virtual host du site blog est en écoute sur le port 8000. Je noterais alors deux options:

1) laisser le port tel quel et ouvrir la page en prenant en compte le fait que blog est sur le port 8000 et faire comme-ci : "links http://blog.woodytoys.Lab:8000"

2) changer le numéro de port de la page pour la passer à 80, étant le port par défaut à modifier ici :

![config blog port 8000](https://github.com/user-attachments/assets/dd28e5b4-a231-4f7f-bc2c-cd0ee1cab83b)

ce qui dans les deux cas nous mène au résultat escompté:

![sites blog working](https://github.com/user-attachments/assets/5bcfff47-ab45-4a73-99ad-88ce4886aa89)

![sites www working](https://github.com/user-attachments/assets/2eae1939-6c63-40e9-a1af-cfaafe5b56a4)

