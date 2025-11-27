# Rapport de debug

Dans une entreprise, le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise. les machines utilisées ont toutes un OS linux et sont disposées dans un réseau d'adresse 192.168.0.0 comme suit :

<img width="722" height="565" alt="Capture d&#39;écran 2025-11-26 215406" src="https://github.com/user-attachments/assets/afc3cc20-32cd-4e7a-8a8d-398c78880ff3" />

# Collecte des symptômes
## lancement des differents composants : 
* lancement du serveur dhcp : dhcpd -d
* lancement du DNS en arrière plan : nommé &
* lancement du PC directeur
* lancement du SOA : nommé & 
## Verification de la connectivité 

<img width="802" height="566" alt="Capture d&#39;écran 2025-11-27 141813" src="https://github.com/user-attachments/assets/3dfa349c-2714-48d1-b3e7-4444961d5f33" />


<img width="825" height="108" alt="Capture d&#39;écran 2025-11-27 141927" src="https://github.com/user-attachments/assets/80da0270-d088-4f41-b1bc-0569f1578d33" />

<img width="814" height="89" alt="Capture d&#39;écran 2025-11-27 142308" src="https://github.com/user-attachments/assets/6d749006-edd9-4c1b-9482-aef6f6dfe8b3" />

<img width="822" height="192" alt="image" src="https://github.com/user-attachments/assets/4a6dfaa6-2f67-4d12-8810-8fd3e840570b" />

on constate que lorsqu'on fait des pings vers des des adresses IPs le système marche bien   mais lorsque se sont des noms de domaines on obtient le message "Temporairy failure in name resolution" ce qui veux dire en français Échec temporaire de la résolution de noms. 
