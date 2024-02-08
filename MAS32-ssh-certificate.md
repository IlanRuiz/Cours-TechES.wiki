depuis la machine librenms avec l'user librenms
```
ssh-keygen -b 4096
```
```
ssh-copy-id root@10.10.10.134
```

Crée le script bash pour redémarrer le service

```
#! /usr/bin/bash
ssh root@10.10.10.134 systemctl restart ntp
```

appliquer les droits d'exec

```
chmod u+x restart-ntp.sh
```

crée dans html la page restart-ntp.php

ajouter le code

appliquer l'api

https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-debian-11