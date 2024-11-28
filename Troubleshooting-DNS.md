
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
Vu que je n'arrive pas à ping www.woodytoys.lab j'essaie de faire une analyse wireshark entre le switch et le resolver. Je remarque que le port qu'il cherche n'est pas accessible. Je fais ducoup un netstat -putln sur le SOA et je remarque que qu'il écoute sur 127.0.0.1  

![Screen 6](https://github.com/user-attachments/assets/1b88f17e-fe7a-4522-a958-e8c2416579c8)
![Screen 7](https://github.com/user-attachments/assets/cad38171-12bd-48f0-a129-e4f68ba78c3e)

## Description du problème
Le problème ici c'est que dans le fichier configuration il listen-on que sur 127.0.0.1. (Il écoute sur l'adresse loopback)

![Screen 8](https://github.com/user-attachments/assets/14a230af-10e6-4425-a9dc-e18405e91338)

## Proposition de solution 
On doit simplement remplacer l'adresse du loopback par any; pour qu'il puisse écouter partout.
Après la modification le problème est résolu.

![Screen 9](https://github.com/user-attachments/assets/be35a8da-3c1c-43a3-bc02-fe6950f78307)
![Screen 10](https://github.com/user-attachments/assets/4131e7c4-47aa-436b-a4c9-a49f7453f9a6)


# Situation 3
## Identification du problème
## Collecte des symptômes
## Description du problème
## Proposition de solution 