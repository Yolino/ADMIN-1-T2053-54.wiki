
# Situation 1
## Identification du problème
Tout d'abord j'initialise GNS3 en lancant les serveurs DNS et DHCP, ensuite j'essaie de ping www.google.com ainsi que www.woodytoys.lab sur un des clients.
Je remarque que je n'arrive pas à ping les 2. J'essaie aussi de dig www.google.com et de dig -x 192.168.0.3, dans les 2 cas je ne reçoit pas de réponse.

![Screen 1](https://github.com/user-attachments/assets/fe6afbb1-2b42-4190-8e11-d031e0dffeea)

## Collecte des symptômes
Tout d'abord je fais un named-checkconf et un named-checkzone sur le soa et sur le resolver. Je remarque une erreur sur le resolver quand je fais un named-checkconf. 

![Screen 2](https://github.com/user-attachments/assets/a912f62a-6810-4d74-adcd-4cc571d1da98)

## Description du problème 
L'adresse ip n'est pas la bonne dans le fichier named.conf du resolver. En effet comme on peut voir sur le screenshot ci-dessous la mauvaise adresse ip a été encodé si qui engendre un problème de connexion au réseau initialement souhaité.
il manque aussi le forward only dans les zones du resolver.

![Screen 3](https://github.com/user-attachments/assets/efd7cb86-9350-4db8-ac9a-2a517c32b63b)

## Proposition de solution 
Il faut juste rectifier l'adresse ip et rajouter le forward only dans les zones du resolver. Suite à ce changement je peux ping www.google.com ainsi que www.woodytoys.lab

![Screen 4](https://github.com/user-attachments/assets/729f25cc-4918-4ca8-82fc-b5b8705d7771)


# Situation 2
## Identification du problème
Tout d'abord j'initialise GNS3 en lancant les serveurs DNS et DHCP, ensuite j'essaie de ping www.google.com ainsi que www.woodytoys.lab sur un des clients.
Je remarque que je n'arrive pas à ping woodytoys

![Screen 5](https://github.com/user-attachments/assets/cf6a1353-8404-413f-bedc-ba5090fdde60)

## Collecte des symptômes
Vu que je n'arrive pas à ping www.woodytoys.lab j'essaie de faire une analyse wireshark entre le switch et le resolver 

![Screen 6](https://github.com/user-attachments/assets/326da9e7-503f-46ba-bd55-c51d08faff18)

## Description du problème


## Proposition de solution 