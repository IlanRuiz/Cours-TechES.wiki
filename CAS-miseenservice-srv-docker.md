# Environnement laboratoire

Le laboratoire à été réalisé sous vmware workstation pro 17.

Deux réseau virtuels sont utilisé, l'un faisant office de WAN et l'autre de LAN

# Serveur docker

Installation d'une machine debian 12 basique selon les procédures habituelles

root:Pa$$w0rd

deb:Pa$$w0rd

## Ajout d'une IP static au serveur

```
allow-hotplug ens33
iface ens33 inet static
        address 10.10.10.15/24
        gateway 10.10.10.2
        dns-nameservers 10.10.10.2
```

### validation

input:

```
ping google.ch
```

output

```
root@cas-srv-docker:~# ping google.ch
PING google.ch (142.250.203.99) 56(84) bytes of data.
64 bytes from zrh04s16-in-f3.1e100.net (142.250.203.99): icmp_seq=1 ttl=128 time=11.0 ms
64 bytes from zrh04s16-in-f3.1e100.net (142.250.203.99): icmp_seq=2 ttl=128 time=9.61 ms
^C
--- google.ch ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 9.611/10.299/10.988/0.688 ms
root@cas-srv-docker:~#
```

## Installation de docker

```
sudo apt update
sudo apt install ca-certificates curl gnupg
```

```
sudo install -m 0755 -d /etc/apt/keyrings
```

```
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

```
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

```
echo   "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" |   sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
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
deb@cas-srv-docker:~$  sudo docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
c1ec31eb5944: Pull complete
Digest: sha256:4bd78111b6914a99dbc560e6a20eab57ff6655aea4a80c50b0c5491968cbc2e6
Status: Downloaded newer image for hello-world:latest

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
deb@cas-srv-docker:~$ docker compose version
Docker Compose version v2.24.1
```

# Squid proxy

https://cloudinfrastructureservices.co.uk/how-to-setup-squid-proxy-docker-container-image/

# Wordpress 

https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose

# Moodle

https://moodledev.io/general/app/development/setup/docker-images

# OpenLDAP

https://medium.com/rahasak/deploy-ldap-directory-service-with-openldap-docker-8d9f438f1216
