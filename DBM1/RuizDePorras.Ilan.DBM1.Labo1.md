# DBM1 - Administrer un SGBD SQL Server

Ilan Ruiz de Porras

SI-T2b

## Questionnaire

- Quelle édition de SQL Server est disponible gratuitement ?

​	Developer et express

- Quelles propriétés doit posséder le compte d'utilisateur Windows utilisé pour les services SQL Server ?

​	Etre membre du groupe administrateurs du poste

​	tre un compte utilisateur local

- Si deux instances SQL Server sont installées sur le même poste,  combien d'instances du service SQL Server Agent vont être définies:

​	2

- Le service d'indexation de texte intégral est-il commun à toutes les instances installées sur le poste ?

​	oui

- Quelles éditions de SQL Server permettent d'être abonné à un service de réplication ?

​	Toutes les éditions le permettent

- Quel programme faut-il lancer pour installer une nouvelle instance de SQL Server?

​	Lancer l'executable sur le serveur sous windows ou utilisations de la commande apt sur linux

- Quel est le mode de sécurité défini par défaut lors de l'installation d'une instance de SQL Server ?

​	Mode de sécurité windows

- Quelle base d'exemple est installée de façon automatique sur toute nouvelle instance de SQL Server 2016 ?

​	Aucune base de donnéess n'est installé par défaut

## Laboratoire

## Configuration de base

Les machines ont été installées sur la version 17 pro de Vmware workstation. 

Un routeur mikrotik est en place pour le réseau virtuel.

## Schéma d'infrastructure

<img src="./assets/DBM1-infra.png" alt="DBM1-infra" style="zoom: 67%;" />

### Réseau

Attribution d'une adresse IP pour la carte nat

```
sudo nano /etc/netplan/00-installer-config.yaml
```

```
sudo netplan apply
```

#### Validation

input

```
ping 8.8.8.8
ping google.ch
```

output

```
ubu@dbm1-lin-sqlsrv:~$ ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=128 time=15.9 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=128 time=20.2 ms
^C
--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 15.909/18.053/20.197/2.144 ms
ubu@dbm1-lin-sqlsrv:~$ ping google.ch
PING google.ch (142.250.203.99) 56(84) bytes of data.
64 bytes from zrh04s16-in-f3.1e100.net (142.250.203.99): icmp_seq=1 ttl=128 time=15.7 ms
64 bytes from zrh04s16-in-f3.1e100.net (142.250.203.99): icmp_seq=2 ttl=128 time=11.7 ms
^C
--- google.ch ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 11.706/13.709/15.713/2.003 ms
```

### Changement timezone

Appliquer le fuseau horraire adapté

```
sudo timedatectl set-timezone Europe/Zurich
```

#### Validation

input

```
date
```

output

```
ubu@dbm1-lin-sqlsrv:~$ date
Mon Jan 22 01:16:20 PM CET 2024
```

## Installation SQL server

Se connecter avec un utilisateur ayant des droits admin (utilisation sudo ou SU)

Ajouter les clefs de dépôt

```
curl https://packages.microsoft.com/keys/microsoft.asc | sudo tee /etc/apt/trusted.gpg.d/microsoft.asc
```

```
curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | sudo gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg
```

```
curl -fsSL https://packages.microsoft.com/config/ubuntu/22.04/mssql-server-2022.list | sudo tee /etc/apt/sources.list.d/mssql-server-2022.list
```

Mettre à jour les dépôts

```
apt-get update
```

Installer SQL Server

```
apt-get install -y mssql-server
```

### Configuration de base

Lancer la configuration de base du service

```
/opt/mssql/bin/mssql-conf setup
```

Choisir la version **developer** 

Attribution d'un mdp du compte **sa**: **Motd3Pa$$e**

### Par-feu

Ouvrir le port par défaut utilisé par le service (1433)

```
ufw allow 1433
```

#### Validation

input:

```
systemctl status mssql-server --no-pager
```

output:

```
ubu@dbm1-lin-sqlsrv:~$ sudo systemctl status mssql-server --no-pager
[sudo] password for ubu:
● mssql-server.service - Microsoft SQL Server Database Engine
     Loaded: loaded (/lib/systemd/system/mssql-server.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2024-01-22 13:14:29 CET; 9min ago
       Docs: https://docs.microsoft.com/en-us/sql/linux
   Main PID: 872 (sqlservr)
      Tasks: 170
     Memory: 1.9G
        CPU: 20.203s
     CGroup: /system.slice/mssql-server.service
             ├─ 872 /opt/mssql/bin/sqlservr
             └─1103 /opt/mssql/bin/sqlservr

Jan 22 13:14:39 dbm1-lin-sqlsrv sqlservr[1103]: [66B blob data]
Jan 22 13:14:39 dbm1-lin-sqlsrv sqlservr[1103]: [75B blob data]
Jan 22 13:14:39 dbm1-lin-sqlsrv sqlservr[1103]: [96B blob data]
Jan 22 13:14:39 dbm1-lin-sqlsrv sqlservr[1103]: [100B blob data]
Jan 22 13:14:39 dbm1-lin-sqlsrv sqlservr[1103]: [71B blob data]
Jan 22 13:14:39 dbm1-lin-sqlsrv sqlservr[1103]: [124B blob data]
Jan 22 13:19:38 dbm1-lin-sqlsrv sqlservr[1103]: [75B blob data]
Jan 22 13:20:24 dbm1-lin-sqlsrv sqlservr[1103]: [156B blob data]
Jan 22 13:20:24 dbm1-lin-sqlsrv sqlservr[1103]: [195B blob data]
Jan 22 13:21:41 dbm1-lin-sqlsrv sqlservr[1103]: [71B blob data]
```

# Microsoft SQL Server Management Studio

## Installation

Récupérer l'exécutable sur le site de microsoft: https://aka.ms/ssmsfullsetup

Laisser le chemin d'installation par défaut

### validation

input

![image-20240125194119077](./assets/image-20240125194119077.png)

![image-20240125194446770](./assets/image-20240125194446770.png)

output

![image-20240125194516620](./assets/image-20240125194516620.png)

## Ajout BD Adventurework

### Serveur Linux sql

Téléchrager **sur le serveur sql** la base de donnéess test Adventureworks sur le site de microsoft: https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2022.bak

Utiliser la commande `wget`

Déplacer le fichier *.bak* sous `/var/opt/mssql/data/`

*Note: Passer en super user pour déplacer le fichier*

### Machine windows

Se connecter à la console sql 

Préparer une nouvelle requête

![image-20240125194232277](./assets/image-20240125194232277.png)

Exécuter la requête suivante pour importer la nouvelle base de données AdventureWorks

```
USE [master];
GO
RESTORE DATABASE [AdventureWorks2022]
FROM DISK = 'AdventureWorks2022.bak'
WITH
    MOVE 'AdventureWorks2022' TO '/var/opt/mssql/data/AdventureWorks2022.mdf',
    MOVE 'AdventureWorks2022_log' TO '/var/opt/mssql/data/AdventureWorks2022_log.ldf',
    FILE = 1,
    NOUNLOAD,
    STATS = 5;
GO
```

# Domain Active Directory

## Configuration du domain

Installation du service ADDS sur le serveur windows

Extrait du script d'installation en powershell

```
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "dbm.irs" `
-DomainNetbiosName "DBM" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```

Promouvoir le serveur en contrôleur de domain

Ajouter un redirecteur DNS pour que les clients du LAN ait accès à internet

![image-20240125195408690](./assets/image-20240125195408690.png)

### Validation

input

connexion au compte administrateur du domain sur le serveur

output 

```
C:\Users\Administrator>whoami
dbm\administrator
```

## Joindre serveur linux au domain

Installer les paquets requis

```
apt -y install realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit 
```

Ajouter le serveur DNS dans la configuration réseau du serveur

```
sudo nano /etc/netplan/00-installer-config.yaml
```

```
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - 192.168.6.40/24
      nameservers:
          addresses: [192.168.6.45]
      routes:
      - to: default
        via: 192.168.6.2
  version:
```

```
netplan apply
```

Verification de la résolution de nom pour joindre le domain

```
root@dbm1-lin-sqlsrv:~# realm discover DBM.IRS
dbm.irs
  type: kerberos
  realm-name: DBM.IRS
  domain-name: dbm.irs
  configured: no
  server-software: active-directory
  client-software: sssd
  required-package: sssd-tools
  required-package: sssd
  required-package: libnss-sss
  required-package: libpam-sss
  required-package: adcli
  required-package: samba-common-bin
root@dbm1-lin-sqlsrv:~#
```

joindre au domain

```
root@dbm1-lin-sqlsrv:~# realm join DBM.IRS
Password for Administrator:
```

```
root@dbm1-lin-sqlsrv:~# id Administrator@dbm.irs
uid=1218200500(administrator@dbm.irs) gid=1218200513(domain users@dbm.irs) groups=1218200513(domain users@dbm.irs),1218200520(group policy creator owners@dbm.irs),1218200518(schema admins@dbm.irs),1218200512(domain admins@dbm.irs),1218200572(denied rodc password replication group@dbm.irs),1218200519(enterprise admins@dbm.irs)
root@dbm1-lin-sqlsrv:~#
```

### Validation

Input

Test de connexion avec un utilisateur du domain

```
ubu@dbm1-lin-sqlsrv:~$ su john.doe@dbm.irs
Password:
```

output

```
john.doe@dbm.irs@dbm1-lin-sqlsrv:/home/ubu$
john.doe@dbm.irs@dbm1-lin-sqlsrv:/home/ubu$ sudo apt update
[sudo] password for john.doe@dbm.irs:
john.doe@dbm.irs is not in the sudoers file.  This incident will be reported.
john.doe@dbm.irs@dbm1-lin-sqlsrv:/home/ubu$
```

## Conclusion

Nous avons installé SQL server sur une machine ubuntu 22.04 et joint au domaine dbm.irs. Ce serveur va être géré depuis le contrôleur du domaine ou une machine client Windows membre du domaine.

## Sources

- https://learn.microsoft.com/fr-fr/sql/linux/sql-server-linux-release-notes-2022?view=sql-server-2017

- https://learn.microsoft.com/fr-fr/sql/linux/sql-server-linux-setup?view=sql-server-2017#system

- https://learn.microsoft.com/fr-fr/sql/linux/quickstart-install-connect-ubuntu?view=sql-server-linux-ver16&preserve-view=true&tabs=ubuntu2204#install

- https://learn.microsoft.com/fr-fr/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-2017

- https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15&tabs=ssms

- https://www.server-world.info/en/note?os=Ubuntu_22.04&p=realmd
