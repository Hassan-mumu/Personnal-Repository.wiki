## 1. Introduction

Le protocole Transmission Control Protocol (TCP) constitue une pierre angulaire de la couche transport du modèle Internet. Conçu pour fournir une communication fiable et ordonnée entre des applications réparties sur un réseau, TCP joue un rôle essentiel dans le fonctionnement d'Internet. En assurant la fiabilité des transmissions et en gérant la congestion réseau, TCP garantit une expérience de communication stable et efficace, même dans des environnements réseau complexes et dynamiques.

Cette synthèse vise à explorer les mécanismes avancés de TCP sous deux aspects principaux :

1. **La fiabilité de la transmission** : Nous analyserons comment TCP met en œuvre des mécanismes tels que la numérotation des segments, les accusés de réception et les retransmissions pour garantir une transmission intègre et ordonnée des données.

2. **Le contrôle de congestion** : Nous étudierons les stratégies adoptées par TCP pour réguler le flux de données en fonction de la capacité du réseau, prévenant ainsi les engorgements qui pourraient dégrader les performances globales.

Pour aller plus loin, une analyse de traces réseau capturées avec Wireshark sera réalisée afin d’illustrer concrètement ces mécanismes. Les captures d’écran et les explications associées mettront en évidence des éléments clés tels que les retransmissions ou les ajustements de fenêtre de congestion.

En suivant une approche rigoureuse et appuyée par des références issues des documents normatifs (RFC) et d’autres sources pertinentes, cette synthèse vise à fournir une compréhension claire et approfondie des notions avancées de TCP.


## 2. Fiabilité de la Transmission
### 2.1 Mécanisme pour la fiabilité : 

La fiabilité de la transmission est un des piliers fondamentaux de TCP. Pour garantir que les données envoyées arrivent à destination sans erreur et dans le bon ordre, TCP met en œuvre plusieurs mécanismes clés :

1. Numérotation des segments

Chaque segment TCP est identifié par un numéro de séquence unique. Ce numéro permet au récepteur de réassembler les données dans le bon ordre, même si les segments arrivent de manière non séquentielle. En cas de perte ou de duplication de segments, le numéro de séquence facilite la détection des erreurs.

2. Accusés de réception (ACK)

Le récepteur envoie un accusé de réception pour informer l’émetteur que les données ont été reçues correctement. TCP utilise un système d’accusés cumulés, où chaque ACK indique le prochain numéro de séquence attendu. Cela permet de confirmer implicitement la réception de tous les segments précédents.

3. Retransmission des segments perdus

Lorsque l’émetteur ne reçoit pas d’ACK pour un segment dans un délai prédéfini (Timeout), il retransmet ce segment. Ce mécanisme garantit que les données perdues ou corrompues sont renvoyées.

4. Fenêtre glissante (Sliding Window)

TCP utilise une fenêtre glissante pour contrôler le flux de données entre l’émetteur et le récepteur. La taille de cette fenêtre détermine combien de données peuvent être envoyées avant de recevoir un ACK. Ce mécanisme optimise l’utilisation de la bande passante tout en assurant une gestion adaptative des transmissions.

Ces mécanismes, combinés, permettent à TCP de fournir une communication fiable, essentielle pour les applications critiques comme le transfert de fichiers ou les transactions bancaires

### 2.2. Mise en pratique dans TCP :
Exemples Pratiques
- Numérotation des segments :

Scénario : Lorsqu'un fichier volumineux est téléchargé depuis un serveur, il est divisé en plusieurs segments. Chaque segment reçoit un numéro de séquence unique. Si un segment (par exemple, le segment 3) est perdu pendant le transfert, le client peut demander au serveur de retransmettre uniquement ce segment grâce à son numéro de séquence.
Application concrète : Ce mécanisme est utilisé par les navigateurs web pour assurer l'intégrité des téléchargements.
- Accusés de réception (ACK) :

Scénario : Un client envoie un ACK avec le numéro 501, indiquant qu'il a reçu tous les octets jusqu'au 500 inclus. Si le serveur ne reçoit pas cet ACK, il sait que les données n'ont pas été reçues correctement et peut retransmettre les segments concernés.
Application concrète : Les services de messagerie électronique (SMTP) utilisent cette fonctionnalité pour s'assurer que les e-mails sont transmis correctement.
- Retransmission des segments perdus :

Scénario : Pendant une vidéoconférence, un segment perdu contenant des données audio ou vidéo est retransmis immédiatement pour éviter toute interruption notable dans la communication.
Application concrète : Les protocoles comme HTTP/2 et les téléchargements FTP reposent sur cette fiabilité.

- Fenêtre glissante :

Scénario : Un serveur envoie des segments en continu jusqu'à ce que la fenêtre soit pleine. Si le client traite rapidement les données, il peut élargir la fenêtre pour accélérer le transfert.
Application concrète : Ce mécanisme est particulièrement utile pour le streaming vidéo.

Références aux RFC pertinentes (RFC 793, RFC 1122).

## 3. Contrôle de Congestion

Le contrôle de congestion est une fonctionnalité essentielle de TCP, visant à éviter la surcharge des réseaux tout en maximisant leur efficacité. Sans mécanismes de contrôle de congestion, un afflux de données incontrôlé pourrait provoquer des engorgements, entraînant des pertes de paquets et une dégradation significative des performances réseau. TCP adopte plusieurs stratégies pour détecter et prévenir la congestion.

1. Détection de la congestion
TCP utilise des signaux implicites pour détecter la congestion, tels que :  
- **Perte de segments :** Si un accusé de réception (ACK) n'est pas reçu dans un délai raisonnable, cela peut indiquer une congestion.  
- **ACKs dupliqués :** La réception de plusieurs ACKs identiques suggère qu’un segment intermédiaire a été perdu.

2. Algorithmes de contrôle de congestion
TCP implémente plusieurs algorithmes pour gérer la congestion, notamment :  

- **Slow Start (Démarrage lent) :**  
  Lorsqu’une connexion TCP est établie, l’émetteur commence par envoyer une petite quantité de données (taille de fenêtre initiale) et double cette taille à chaque ACK reçu. Ce processus continue jusqu’à ce qu’un seuil (appelé **seuil de congestion**) soit atteint ou qu’une congestion soit détectée.

- **Congestion Avoidance (Évitement de congestion) :**  
  Après avoir atteint le seuil de congestion, TCP augmente la taille de la fenêtre de manière plus progressive, généralement d’un segment par cycle RTT (Round Trip Time). Cela permet de stabiliser le débit sans surcharger le réseau.

- **Fast Retransmit et Fast Recovery :**  
  Lorsqu’un émetteur reçoit trois ACKs dupliqués consécutifs, il retransmet immédiatement le segment manquant (Fast Retransmit) sans attendre l’expiration du délai. Ensuite, TCP réduit la fenêtre de congestion de moitié et entre dans la phase de récupération rapide (Fast Recovery), augmentant la fenêtre progressivement.

3. Concepts de Fenêtre de Congestion (cwnd) et de Seuil (ssthresh)

La fenêtre de congestion (Congestion Window, cwnd) et le seuil de congestion (Slow Start Threshold, ssthresh) sont deux paramètres dynamiques utilisés par TCP pour gérer le débit des données envoyées.

**1. Fenêtre de Congestion (cwnd) :**

- Représente la quantité maximale de données (en octets) qu’un émetteur peut envoyer sans attendre un accusé de réception (ACK).
- La taille de cwnd évolue en fonction de l’état du réseau. Elle augmente rapidement en phase de Slow Start et plus lentement en phase d’Évitement de Congestion.
- En cas de congestion détectée (ex. : perte de segments), cwnd est réduite pour limiter le trafic envoyé.

**2. Seuil de Congestion (ssthresh) :**

- Ce paramètre fixe la limite entre les phases de Slow Start et d’Évitement de Congestion.
- Initialement, ssthresh est souvent défini à une valeur élevée. En cas de congestion, il est ajusté à la moitié de la taille de cwnd au moment de la détection.

**3. fonctionnement :**

- Au démarrage, cwnd augmente de manière exponentielle (Slow Start) jusqu’à atteindre ssthresh.
- Une fois ssthresh atteint, cwnd augmente linéairement (Congestion Avoidance).
- Si une perte est détectée, cwnd est réduite, et ssthresh est ajusté pour refléter la capacité réelle du réseau.

**4. Exemples concrets :**
- **Streaming vidéo :** Lorsqu’un utilisateur regarde une vidéo en ligne, TCP ajuste automatiquement le débit en fonction de la capacité du réseau, évitant les interruptions.
- **Téléchargements :** Les gestionnaires de téléchargement s’appuient sur ces mécanismes pour optimiser les transferts sur des réseaux surchargés.

2. Évolution Historique des Algorithmes de Contrôle de Congestion

Au fil du temps, plusieurs algorithmes ont été développés pour améliorer les performances et la résilience de TCP dans des environnements variés.

**1. TCP Reno (1990) :**

- Introduit les mécanismes de **Fast Retransmit** et **Fast Recovery**.
- Limité par sa gestion des pertes multiples dans une même fenêtre.

**2. TCP NewReno (1999) :**

- Améliore Reno en gérant les pertes multiples sans nécessiter de temporisation complète.
- Utilisé dans de nombreux systèmes modernes.

**3. TCP Cubic (2006) :**

- Conçu pour les réseaux à haut débit et longue latence.
- Utilise une fonction cubique pour ajuster cwnd, permettant une récupération plus rapide après la congestion.
- Par défaut dans Linux et utilisé dans des applications comme YouTube.
---

## 4. Analyse de Traces Wireshark
### 4.1. Présentation des captures :

**4.1.1 Retransmission :**

- Graphique de flux :
  ![Capture d'écran 2024-12-19 121451](https://github.com/user-attachments/assets/313bf746-f528-47f5-8f9e-0c814e5ceb21)

- Details :
   ![Capture d'écran 2024-12-19 121635](https://github.com/user-attachments/assets/7c7348ca-2b6a-47b0-8070-15ece862e049)

- Graphique de flux :
   ![graphique de flux, seq number missing](https://github.com/user-attachments/assets/d43a59a0-6671-4db3-9e32-a75402281920)

**4.1.2: Duplication ACK :**
- Détails duplication :
 ![dup_details](https://github.com/user-attachments/assets/d87c2094-9293-431d-b840-f57252d0c4bc)

**4.1.3: Fast_retransmission:**
 - Détails duplications :
 ![fast_retransmit détails](https://github.com/user-attachments/assets/778f8243-5f62-4c7c-ac8e-662207613a21)


### 4.2. Analyse des mécanismes :

- Lors de l'analyse des traces Wireshark, des retransmissions ont été identifiées dans les trames 2 à 6. Ces retransmissions ont été déclenchées par l'absence d'accusés de réception pour les segments correspondant aux numéros de séquence 1.

- Des ACKs dupliqués ont été observés dans les trames 2, 4, et 6, indiquant que le segment attendu (numéro de séquence 1369) n'avait pas été reçu. TCP a alors activé le mécanisme de retransmission rapide (Fast Retransmit), suivi d'un ajustement de la fenêtre de congestion (cwnd), réduite de moitié pour éviter une aggravation de la congestion.

## 5. Conclusion
Le protocole TCP se distingue par sa capacité à fournir une communication fiable et efficace dans des environnements réseau variés. À travers cette synthèse, nous avons mis en lumière les mécanismes avancés qui assurent :

### La fiabilité de la transmission :

La numérotation des segments, les accusés de réception, et les retransmissions garantissent l'intégrité des données.
Les exemples pratiques et les captures Wireshark ont illustré ces concepts en action, renforçant leur compréhension.
### Le contrôle de congestion :

Les algorithmes tels que Slow Start, Congestion Avoidance, et Fast Recovery adaptent dynamiquement le débit en fonction des conditions du réseau.
Les captures ont montré des ajustements de la fenêtre de congestion (cwnd) et des seuils (ssthresh) après des pertes.
### Analyse des traces Wireshark :

Les retransmissions et les Duplicate ACKs observés dans les captures ont permis d'expliquer concrètement le fonctionnement des mécanismes de TCP.
Ces exemples pratiques renforcent l’importance de TCP dans la gestion des communications réseau.
Perspectives
Avec l'évolution des réseaux modernes (5G, IoT), TCP continue de s'adapter grâce à des algorithmes avancés comme Cubic et BBR. Ces innovations garantissent une meilleure gestion des débits élevés et des latences importantes, maintenant ainsi TCP comme une technologie incontournable.

Voici une proposition pour la section **6. Bibliographie** et **Annexe** :  

---

## 6. Bibliographie  

### Liste des RFC  
- **RFC 793** : Transmission Control Protocol - Spécification originale de TCP.  
- **RFC 1122** : Requirements for Internet Hosts - Clarifications et mises à jour des spécifications TCP.  
- **RFC 2581** : TCP Congestion Control - Introduction des algorithmes Slow Start, Congestion Avoidance, Fast Retransmit et Fast Recovery.  
- **RFC 5681** : TCP Congestion Control - Mise à jour des algorithmes de contrôle de congestion.  
- **RFC 6298** : Computing TCP's Retransmission Timer - Calcul du délai d’attente pour les retransmissions.  

### Articles ou manuels pertinents  
- *TCP/IP Illustrated, Volume 1: The Protocols* (W. Richard Stevens) : Une référence classique pour comprendre les bases et les mécanismes avancés de TCP.  
- Documentation officielle de Wireshark : Analyse des traces réseau et explications des mécanismes TCP visibles dans les captures.  

### Références aux captures Wireshark  
- Captures Wireshark fournies par l'utilisateur : Analyse des retransmissions, Duplicate ACKs et mécanismes de contrôle de congestion (Fast Retransmit, Fast Recovery).  

---

## Annexe  

### Utilisation de ChatGPT  
- **Prompts initiaux** : Introduction des concepts de TCP, explication des mécanismes de fiabilité et de contrôle de congestion, et analyse des algorithmes historiques (Reno, NewReno, Cubic).  
- **Réponses générées** : Explications détaillées des mécanismes, exemples pratiques, et liens avec les traces Wireshark.  
- **Ajustements** :  
  - Intégration des captures Wireshark fournies par l'utilisateur pour illustrer les mécanismes théoriques.  
  - Révision des sections pour s'assurer de la cohérence et de la clarté.  
  - Ajout d'exemples concrets pour contextualiser les concepts (streaming vidéo, téléchargements, etc.).  

### Explications des modifications apportées au texte généré  
- **Structuration** : Les réponses initiales ont été reformulées pour s'adapter à une structure académique, avec des sous-sections et des exemples concrets.  
- **Précision** : Les informations générées ont été vérifiées pour s'assurer qu'elles respectent les normes des RFC et les concepts TCP.  
- **Personnalisation** : Les réponses ont été adaptées aux besoins spécifiques de l'utilisateur, notamment l'intégration des captures Wireshark et l'explication détaillée des trames identifiées.  

---