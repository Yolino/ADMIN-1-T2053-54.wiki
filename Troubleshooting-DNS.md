
# Situation 1
## Identification du problème
Tout d'abord j'initialise GNS3 en lancant les serveurs DNS et DHCP, ensuite j'essaie de ping www.google.com ainsi que www.woodytoys.lab sur une des machines clients. 

Je remarque que je n'arrive pas à ping les 2. 

![Screen 1](https://github.com/user-attachments/assets/fe6afbb1-2b42-4190-8e11-d031e0dffeea)

## Collecte des symptômes
J'essaie de dig www.google.com et de dig -x 192.168.0.3, je remarque un problème venant de la récursion. Je vais ducoup chercher d'autre information du coté du résolver.

![Screen 17](https://github.com/user-attachments/assets/a03eb19f-0c3f-4679-b5c3-acfcaa7fd005)

Je fais donc un named-checkconf sur le resolver. Je remarque une erreur. 

![Screen 2](https://github.com/user-attachments/assets/a912f62a-6810-4d74-adcd-4cc571d1da98)

## Description du problème 
L'adresse ip n'est pas la bonne dans le fichier named.conf du resolver. En effet comme on peut voir sur le screenshot ci-dessous la mauvaise adresse ip a été encodé ce qui engendre un problème de connexion au réseau initialement souhaité.
il manque aussi le forward only dans les zones.

![Screen 3](https://github.com/user-attachments/assets/efd7cb86-9350-4db8-ac9a-2a517c32b63b)

## Proposition de solution 
Il faut juste rectifier l'adresse ip et rajouter le forward only dans les zones. Suite à ce changement je peux ping www.google.com ainsi que www.woodytoys.lab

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
Tout d'abord j'initialise GNS3 en lancant les serveurs DNS et DHCP, ensuite j'essaie de ping www.google.com ainsi que www.woodytoys.lab sur un des clients.
Je remarque que je n'arrive pas à ping woodytoys

![Screen 11](https://github.com/user-attachments/assets/60e6a52d-1e99-4f73-be55-61bcb18fb031)

## Collecte des symptômes
Vu que je n'arrive pas à ping woodytoys, je fais un dig www.woodytoys.lab 
Je remarque qu'il le dig me renvoit un root et non l'adresse ip ducoup j'imagine que le name.conf du resolver n'est pas bon 

![Screen 12](https://github.com/user-attachments/assets/c8c70ec8-cd42-46f1-85f3-0c710d97fb74)

Je réalise une empreinte wireshark entre le switch et le résolveur et je remarque que le résolveur ne connais pas www.woodytoys.lab.

![Screen 16](https://github.com/user-attachments/assets/505c85e8-8050-4ec4-9be7-dc2d5e26a7e2)

## Description du problème
Grâce à l'information du dig je regarde le fichier de configuration pour constater le pourquoi il me renvoit un root et non l'adresse ip.
Je remarque alors que les zones ne sont pas initialisé.

![Screen 13](https://github.com/user-attachments/assets/7ccf058b-4526-469b-8fbe-bbc3f09e2752)

## Proposition de solution 
Je rajoute les zones dans le fichier config du resolver. Quand ceci est fait je ping www.woodytoys.lab et je vérifie que ça fonctionne bien.

![Screen 14](https://github.com/user-attachments/assets/ae3405c5-610e-4053-805e-b29657c7a118)

![Screen 15](https://github.com/user-attachments/assets/c76e2057-1a28-4ac6-a04e-7dcc6e00aadf)
