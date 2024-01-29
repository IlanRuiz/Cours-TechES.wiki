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