Auteur : Ngassam Tchoupo Paule Félicité
Date : 21/12/2025

# 1. Bug Report 
Dans une entreprise, les employés savent consulter leurs e-mails via mutt, mais n’arrivent pas à en envoyer.
Les machines utilisées disposent toutes d’un système d’exploitation Linux et sont connectées à un réseau d’adresses 192.168.0.0, comme suit :

<img width="722" height="565" alt="Capture d&#39;écran 2025-11-26 215406" src="https://github.com/user-attachments/assets/43e09ef0-7876-4c3a-a4e0-41a6c8d8265d" />

# 2. Collecte des symptômes
## Lancement des différents composants 
* lancement du serveur dhcp : dhcpd -d
* lancement du DNS en arrière plan : named &
* lancement du PC directeur
* lancement du SOA : named &
* lancement du logiciel postfix (pour le transfert de mail) : postfix start 
* lancement du logiciel dovecot (pour la consultation de mail): dovecot

## Envoie de mail 

* On commence par s'identifier en tant que toto sur la machine directeur 

<img width="358" height="20" alt="Capture d&#39;écran 2025-12-20 164303" src="https://github.com/user-attachments/assets/1032bc35-1917-4115-98df-1fd0cd2a1ff5" />

* On lance mutt 

<img width="326" height="29" alt="Capture d&#39;écran 2025-12-20 164352" src="https://github.com/user-attachments/assets/6f7f98b5-1018-40ad-9a34-d5dd9b7dbfe6" />

<img width="812" height="573" alt="Capture d&#39;écran 2025-12-20 163616" src="https://github.com/user-attachments/assets/fc01a47f-1282-4962-b0b4-674dbd533d4a" />


Au lancement de mutt comme le montre la capture ci-dessus , Nous pouvons lire le message de tutu qui dit "hello toto" et le message de toto "hello TUtu" qui n'as pas été envoyé.
Lorsqu'on essaie de renvoyer le message, on obtient le message d'erreur suivant : 

<img width="803" height="60" alt="Capture d&#39;écran 2025-12-20 164026" src="https://github.com/user-attachments/assets/38203c1d-23dd-4b44-be55-87df713b0b37" />

* Verification des ports d'écoute des services : 

<img width="950" height="361" alt="Capture d&#39;écran 2025-12-21 041649" src="https://github.com/user-attachments/assets/73ccc499-9eb4-439e-b4f6-868e232e4c7b" />

postfix écoute bien sur le bon port est sur toutes les interfaces. 

* Analysons la trace wireshark

<img width="1134" height="262" alt="image" src="https://github.com/user-attachments/assets/21ff0bba-d5a3-45b0-ae37-67d597d951ef" />

La trace wireshark affiche un message allant dans le même sens que celui de mutt. 
  
* Verifions les logs

<img width="1855" height="224" alt="image" src="https://github.com/user-attachments/assets/5088e52a-6337-44fa-8bef-a30543cc0a8c" />

Au vu des résultats de la trace et des logs on constate que l'adresse du destinataire a été rejeté.
Pourquoi avons nous ce message ? Peut-être parce que notre destinataire ne fait partir des domaines dont postfix accepte les courriers ?  ou peut-être que notre destinataire ne fait pas partir des réseaux autorisés a utiliser notre serveur comme relais.

### outils utilisés
* netstat 
* wirshark
* les logs

# Idenfification et description du problème

Afin d'identifier le réel problème regardons le fichier de configuration du résolveur

<img width="822" height="472" alt="image" src="https://github.com/user-attachments/assets/a76ceb49-033c-4a53-9d8d-5242016e8a8d" />

On constante que postfix autorise le réseau 182.168.0.0 or tutu est dans le réseau 192.168.0.0. C'est peut-être une erreur de frappe, corrigeons ça.

# Proposition de solution

Lorsque dans le fichier de configuration on modifie le réseau autorisé, et que on réessaie d'envoyer un message via toto on obtient : 

<img width="814" height="66" alt="image" src="https://github.com/user-attachments/assets/646f0640-4ae0-4c7b-b067-d6a4a62c55bc" />

Le message a bien été envoyé

Allons vérifier chez tutu s'il a bien reçu les mails de toto 

<img width="812" height="160" alt="image" src="https://github.com/user-attachments/assets/4a877ba2-4f13-40a9-8cda-161641c7cf5a" />

On constate que les mails que envoyés sont bien arrivés, la preuve la date de réception est la date a laquelle je rédige ce rapport. 

<img width="811" height="240" alt="image" src="https://github.com/user-attachments/assets/5b961aec-8149-4d60-9771-7addb3484f10" />










