# Schéma d'infrastructure

![BCK-infra-v1](./assets/BCK-infra-v1-1707916153423-1.png)

# Configuration

## Serveur web

Installation de apache2 avec une simple page de test 

```
<h1> IRS BACKUP TEST PAGE </h1>
```

## Nomade

Aucune installation spécifique. Le poste est un windows 10 pro join au domain irs.bck

## Serveur fichiers

Création de la forêt irs.bck et promotion du serveur en contrôleur de domaine

Ajout d'un dns conditionnel pour le dns vmnet permettant d'aller sur internet

Le DNS est utilisé par tous les clients

Ajout d'un nouveau disque dur de 60gb pour les partages réseaux

Création de deux groupes: RH et IT

Création de deux utilisateurs: John et Jane Doe

## Acronis infomaniak

J'ai utiliser mon compte privé pour utiliser les 90 jours d'essaie de swiss backup.

Après avoir entré les informations requises, l'on peut accéder au dashboard.

<img src="./assets/image-20240222084005305.png" alt="image-20240222084005305" style="zoom:67%;" />

L'on peut ensuite accéder à la console acronis avec le nom d'utilisateur fourni et son mot de passe

## Ajout d'une machine windows 10

Sur la console Acronis, sous Terminaux > Tous les terminaux, cliquer sur +Ajouter

![image-20240222084721759](./assets/image-20240222084721759.png)

Choisir la version de l'agent adapté notre cible

<img src="./assets/image-20240222084807382.png" alt="image-20240222084807382" style="zoom:67%;" />

Une fois l'exe télécharger, lancer l'exécutable de l'agent sur la machine cible

<img src="./assets/image-20240222085201408.png" alt="image-20240222085201408" style="zoom:67%;" />

Une étape supplémentaire sera demandé pour le contrôleur de domaine, qui est notre serveur de fichier.

Suivre les instructions à l'écran

![image-20240222085254714](./assets/image-20240222085254714.png)

Un chargement se s'effectuera. Une fois conclue, l'on peut afficher les informations suivantes pour enregistrer notre nouvelle machine.

![image-20240222085918292](./assets/image-20240222085918292.png)

Lancer le lien sur un navigateur web et entrer le code d'inscription

![image-20240222085957771](./assets/image-20240222085957771.png)

Une fois terminé, les deux messages s'afficherons sur l'interface Acronis et sur la machine cible

![image-20240222090005956](./assets/image-20240222090005956.png)

![image-20240222090039221](./assets/image-20240222090039221.png)

Notre cible sera présente sur la liste des terminaux

![image-20240222090132263](./assets/image-20240222090132263.png)

## Ajout d'une machine linux

Même procédé, à la différence que l'on récupère un fichier .bin

Envoyer le fichier à la machine cible

```
PS C:\Users\Ilan\Downloads> scp -P 2226 CyberProtect_AgentForLinux_x86_64.bin deb@10.10.10.168:/home/deb/
deb@10.10.10.168's password:
CyberProtect_AgentForLinux_x86_64.bin 100%  833MB  10.6MB/s   01
```

```
deb@bck-web:~$ ls
CyberProtect_AgentForLinux_x86_64.bin
```

sudo 

![image-20240222091855958](./assets/image-20240222091855958.png)

![image-20240222091927825](./assets/image-20240222091927825.png)

![image-20240222092503087](./assets/image-20240222092503087.png)

![image-20240222092531768](./assets/image-20240222092531768.png)

![image-20240222092626699](./assets/image-20240222092626699.png)

**! Debian 12 n'est pas supporté pour les sauvegarde, d'où le message d'erreur ci-dessus !**

![image-20240222100424236](./assets/image-20240222100424236.png)

![image-20240222092641375](./assets/image-20240222092641375.png)

![image-20240222100502368](./assets/image-20240222100502368.png)

## Sauvegarde

![image-20240222102605576](./assets/image-20240222102605576.png)

Note: swiss backup ne permet pas de faire des sauvegarde vm dans le plan gratuit

Je vais donc utiliser la version test d'acronis de 30j

debut de l'implémentation semaine pro 29.02

