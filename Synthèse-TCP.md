Plan de la Synthèse
1. Introduction
Présentation de TCP et de son importance dans la couche transport.
Objectifs de la synthèse : TRANSP-1 et/ou TRANSP-2, avec une éventuelle validation de TRANSP-3.
2. Fiabilité de la Transmission (TRANSP-1)
2.1. Mécanismes pour la fiabilité :
Numérotation des segments.
Accusés de réception (ACK).
Retransmission des segments perdus.
Fenêtre glissante (Sliding Window).
2.2. Mise en pratique dans TCP :
Explications basées sur des exemples.
Références aux RFC pertinentes (RFC 793, RFC 1122).
3. Contrôle de Congestion (TRANSP-2)
3.1. Problématique de la congestion :
Définition et impacts.
Exemple de scénarios problématiques.
3.2. Mécanismes de TCP :
Algorithmes : Slow Start, Congestion Avoidance, Fast Retransmit, Fast Recovery.
Explication des concepts de fenêtre de congestion (Congestion Window, cwnd) et de seuil (ssthresh).
Évolution historique : Reno, NewReno, Cubic.
3.3. Liens avec les traces Wireshark (si applicable).
4. Analyse de Traces Wireshark (TRANSP-3)
4.1. Présentation des captures :
Méthodologie pour capturer et analyser des traces TCP.
4.2. Analyse des mécanismes :
Identifications des retransmissions.
Événements liés au contrôle de congestion.
Exemples illustrés avec des annotations.
5. Conclusion
Résumé des points clés.
Importance de la maîtrise des mécanismes TCP.
6. Bibliographie
Liste des RFC (ex. RFC 793, RFC 5681, RFC 6298).
Articles ou manuels pertinents.
Références aux captures Wireshark (si applicable).
Annexe
Utilisation de ChatGPT : prompts, réponses, ajustements.
Explications des modifications apportées au texte généré.