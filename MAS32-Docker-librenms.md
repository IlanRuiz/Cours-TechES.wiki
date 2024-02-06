# Docker librenms 

## Installation de docker

```
sudo apt update
sudo apt install ca-certificates curl gnupg
```

```
sudo install -m 0755 -d /etc/apt/keyrings
```

```
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
```

```
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

```
sudo apt update
```

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### validation

input:

```
sudo docker run hello-world
```

output:

```
deb@deb:~$ sudo docker run hello-world

Hello from Docker!
This message shows that your installation appears to be working correctly.

...
```

https://docs.docker.com/engine/install/debian/

## Installation docker compose

```
sudo apt install docker-compose-plugin
```

### validation

input

```
docker compose version
```

output

```
deb@deb:~$ docker compose version
Docker Compose version v2.24.2
```

## Installation librenms

```
sudo wget https://github.com/librenms/docker/archive/refs/heads/master.zip
```

```
sudo unzip master.zip
```

```
cd docker-master/examples/compose/
```

```
sudo docker compose -f compose.yml up -d
```

## Configuration

Par défaut l'accès au site se fait en http via l'IP de la machine hôte avec le port 8000

Les paramètres sont a modifier dans les fichers `.env`

## Nameserver

Le nom s'applique via l'url par laquelle on atteint le serveur

Ajouter un enregistrement dns ou une entrée dans le fichier hosts

Exemple avec le fichier hosts

```
...
# localhost name resolution is handled within DNS itself.
#	127.0.0.1       localhost
#	::1             localhost
	10.10.10.168	librenms.mas32.local
```

Ensuite se rendre sous Global settings > System > Server

Appliquer le nom

![image-20240131175648928](./assets/image-20240131175648928.png)

## Ajout clients

### Debian

```
sudo apt install snmpd snmp libsnmp-dev
```

```
sudo nano /etc/snmp/snmpd.conf
```

Ajouter

```
agentAddress udp:127.0.0.1:161,udp:<IP-CLIENT>:161
rocommunity <COMMUNITY> <IP-SERVER-LIBRENMS>
```

```
sudo sytemctl restart snmpd
```

### Windows 10 pro

```
Add-WindowsCapability -Online -Name "SNMP.Client~~~~0.0.1.0"
Add-WindowsCapability -Online -Name "WMI-SNMP-Provider.Client~~~~0.0.1.0"
```

verification

```
Get-Service -Name snmp*
```

Aller dans les services et trouver service snmp

sous onglet security 

<img src="./assets/image-20240131194933857.png" alt="image-20240131194933857" style="zoom:67%;" />

Autoriser les ports 161 et 162 dans le par-feu

```
netsh advfirewall firewall add rule name="SNMP UDP Port 161 In" dir=in action=allow protocol=UDP localport=161

netsh advfirewall firewall add rule name="SNMP UDP Port 161 Out" dir=out action=allow protocol=UDP localport=161

netsh advfirewall firewall add rule name="SNMPTRAP UDP Port 162 In" dir=in action=allow protocol=UDP localport=162

netsh advfirewall firewall add rule name=" SNMPTRAP UDP Port 162 Out" dir=out action=allow protocol=UDP localport=162
```

Verifier également que l'ICMP est ouvert dans le par-feu

### Ajout du device

Sous l'onglet Add device, ajouter les informations requise

### Ecoute NTP

Sur la machine debian, il faut juste que le service soit présent

sur la windows, ajouter le MK agent

Autoriser le port 6556 dans le parfeu

```
netsh advfirewall firewall add rule name="Allow MK agent communications" dir=out action=allow protocol=TCP localport=6556
```

Il faut modifier le conteneur docker en conséquence pour qu'il puisse écouter le port 6556.

Il faudra également ajouter un port ssh différents pour qu'ils puisse executer le tout
