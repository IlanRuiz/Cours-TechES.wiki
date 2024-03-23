# Mise en service

## Schéma d'infrastructure

<img src="./assets/BCK-infra-v2.png" alt="BCK-infra-v2" style="zoom:67%;" />

## Configuration initiale

L'intégralité des machines présent dans le LAN ont suivi la configuration suivante:

- Mise à jours du système
- Nommage du serveur
- Attribution IP statique
- Règle de firewall pour ICMPv4

Le détails des configuration spécifique à chaque machine se trouve dans les chapitre suivants

## Serveur bck-ad

bck-ad est le contrôleur de domain de l'infrastructure. C'est une machine virtuelle VMWare sous windows server 2022 standard desktop.

### hardware

<img src="./assets/image-20240229112214464.png" alt="image-20240229112214464" style="zoom:67%;" />

### Active directory et DNS

Création de la forêt iris.local et promotion du serveur en contrôleur de domain. Ajout d'un dns conditionnel pour que les machines du domaine puisse accéder à internet. Cette configuration est requise à cause de la configuration de mon environnement laboratoire. Les machines ayant besoin du DNS du serveur AD, le seul moyen de leur permettre accéder à internet et d'ajouter un DNS conditionnel.

## Serveur bck-file

bck-file est le serveur de fichiers du domain iris.local. C'est une machine virtuelle VMWare sous windows server 2022 standard desktop

### hardware

<img src="./assets/image-20240229112214464.png" alt="image-20240229112214464" style="zoom:67%;" />

### Service de fichier

Ce serveur va contenir les différents données utilisateurs et organisationnel des différents département. 



## Serveur bck-bck

bck-bck est le serveur de sauvegarde local. C'est une machine virtuelle VMWare sous windows server 2022 standard desktop.

### hardware

<img src="./assets/image-20240229112214464.png" alt="image-20240229112214464" style="zoom:67%;" />

### Server management Acronis

Ce serveur est utilisé comme serveur de management Acronis. C'est sur celui-ci que les sauvegarde vont être stocké en local. Il nous permet de faire le lien entre le cloud et l'infrastructure.





## bck-bck

serveur de sauvegarde local

Ajout d'un nouveau disque de 60gb pour stocker les sauvegarde 

Installation du manager acronis

![image-20240229093020080](./assets/image-20240229093020080.png)

![image-20240229092851394](./assets/image-20240229092851394.png)

Quand installation terminée, accèder url localhost:9877

Se connecter avec IRIS\Administrator

S'enregistrer avec le compte acronis

<img src="./assets/image-20240229100206626.png" alt="image-20240229100206626" style="zoom:67%;" />

<img src="./assets/image-20240229100307333.png" alt="image-20240229100307333" style="zoom:67%;" />

### ajout client

recup fichier local sur srv management

![image-20240229102852070](./assets/image-20240229102852070.png)

## save

![image-20240229104016912](./assets/image-20240229104016912.png)

![image-20240229105045527](./assets/image-20240229105045527.png)



![image-20240307100818203](./assets/image-20240307100818203.png)

![image-20240307100906795](./assets/image-20240307100906795.png)

![image-20240307100939928](./assets/image-20240307100939928.png)

![image-20240307101219350](./assets/image-20240307101219350.png)

