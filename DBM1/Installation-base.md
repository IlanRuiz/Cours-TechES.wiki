# SEM1 installation de base

## Prérequis

| Prérequis                |             |
| ------------------------ | ----------- |
| Système de fichier       | 2go         |
| RAM                      | XFS ou EXT4 |
| Stockage disque          | 6go         |
| Vitesse processeur       | 2Ghz        |
| Nombre coeurs processeur | 2           |
| Type processeur          | x64         |

https://learn.microsoft.com/fr-fr/sql/linux/sql-server-linux-setup?view=sql-server-2017#system

## Configuration de base

Les machines ont été installées sur la version 17 pro de Vmware workstation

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

```
curl https://packages.microsoft.com/keys/microsoft.asc | sudo tee /etc/apt/trusted.gpg.d/microsoft.asc
```

```
curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | sudo gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg
```

```
curl -fsSL https://packages.microsoft.com/config/ubuntu/22.04/mssql-server-2022.list | sudo tee /etc/apt/sources.list.d/mssql-server-2022.list
```

Mettre à jour les dépots

```
apt-get update
```

Installer SQL server

```
apt-get install -y mssql-server
```

### Configuration de base

Lancer la configuration de base du service

```
/opt/mssql/bin/mssql-conf setup
```

Choisir la version developer 

Attribution d'un mdp: Motd3Pa$$e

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

### Sources

https://learn.microsoft.com/fr-fr/sql/linux/sql-server-linux-release-notes-2022?view=sql-server-2017

https://learn.microsoft.com/fr-fr/sql/linux/sql-server-linux-setup?view=sql-server-2017#system

https://learn.microsoft.com/fr-fr/sql/linux/quickstart-install-connect-ubuntu?view=sql-server-linux-ver16&preserve-view=true&tabs=ubuntu2204#install