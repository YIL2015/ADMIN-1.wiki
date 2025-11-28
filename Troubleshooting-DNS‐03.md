Auteur : Ngassam Tchoupo Paule Félicité
Date : 24/11/2025
# 1. Rapport de bug 

Dans un entreprise, le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise. les machines utilisées ont toutes un OS linux et sont disposer comme suit : 

<img width="722" height="565" alt="Capture d&#39;écran 2025-11-26 215406" src="https://github.com/user-attachments/assets/f01c2c29-de6b-41d4-a916-d7d3e5ab34d9" />

Analysons le problème et trouvons une solution. 

# 2.Collecte des symptômes 

## Lancement des différents composants 
* lancement du serveur dhcp : dhcpd -d
* lancement du DNS en arrière plan : named &
* lancement du PC directeur 
* lancement du SOA : named &
## Verification de la connectivité 
<img width="765" height="400" alt="Capture d&#39;écran 2025-11-26 221707" src="https://github.com/user-attachments/assets/a70fee1c-fbf0-4d23-adcd-08bd425eeeef" />

Sur cette capture, on peut constater que les pings vers Internet ou vers la machine [www.google.com](http://www.google.com/)
 fonctionnent à merveille, sauf le ping vers [www.woodytoys.lab](http://www.woodytoys.lab/)
, qui retourne un “Name or service not known”.
S’agit-il d’un problème avec le résolveur ? Ou d’une mauvaise configuration de notre SOA ?
Vérifions cela.
## verfication du fonctionnement du resolveur et du SOA
<img width="792" height="508" alt="Capture d&#39;écran 2025-11-26 222729" src="https://github.com/user-attachments/assets/a84b6021-6241-4b1c-8247-ef928ef766ef" />

Ceci est le résultat obtenu lorsque l’on tape la commande ping @192.168.0.2 www.woodytoys.lab.
On constate que le résolveur ne se réfère pas au SOA comme il le devrait normalement, mais au serveur racine, ce qui est problématique.
S’agirait-il d’un problème de zone non configurée ou mal configurée ?

<img width="816" height="501" alt="Capture d&#39;écran 2025-11-26 222839" src="https://github.com/user-attachments/assets/98dc13f9-ba74-4b51-b339-68614bca7c0a" />

Du côté du SOA, tout est normal lorsqu'on tape la commande dig @192.168.0.3 www.woodytoys.lab : il retrouve bien l’information demandée.

## Analyse des traces wireshark

<img width="883" height="837" alt="Capture d&#39;écran 2025-11-26 224145" src="https://github.com/user-attachments/assets/2ed4804b-0d45-4ba9-85f7-371d2a7a93aa" />

L’image ci-dessus montre la trace de notre requête dig avec le résolveur.
On peut y voir la requête, mais pas la réponse à celle-ci, ainsi qu’un RRs égal à 0, ce qui indique qu’aucun enregistrement n’a été retourné.

<img width="874" height="842" alt="Capture d&#39;écran 2025-11-26 224532" src="https://github.com/user-attachments/assets/cf312af9-5990-427e-aacb-c3693a12e4b5" />

En ce qui concerne la trace de notre SOA, on constate que la réponse reçue est correcte.

**Conclusion** : Le problème se trouve au niveau de la configuration du résolveur DNS. 

## Outils utilisés : 
* ping : pour verifier la connectivité 
* dig : 
* wireshark 


# Idenfification et description du problème

Afin d'identifier le réel problème regardons le fichier de configuration du résolveur.

<img width="819" height="575" alt="Capture d&#39;écran 2025-11-26 225824" src="https://github.com/user-attachments/assets/cfdfc45d-7393-46f4-bd13-10cf2575312c" />


On peut observer que la configuration de la zone woodytoys n'a pas été faite. Ce qui cause le Bug. 

# Proposition de solution 

Pour résoudre ce problème il suffit juste de configurer la zone woodytoys comme suit : 

<img width="789" height="109" alt="Capture d&#39;écran 2025-11-26 230241" src="https://github.com/user-attachments/assets/1665e9ac-eb6e-4865-b336-8b77448b7af6" />

<img width="884" height="134" alt="image" src="https://github.com/user-attachments/assets/27adee98-b71a-4675-add3-ad472cfb9778" />


Dès lors lorsqu'on fait un nouveau ping on a : 

<img width="768" height="287" alt="image" src="https://github.com/user-attachments/assets/505463d9-7e80-496b-b592-c2a982327c8d" />



