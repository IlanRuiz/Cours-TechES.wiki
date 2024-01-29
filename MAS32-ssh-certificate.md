Sur la machine cliente
```
sudo ssh-keygen -b 4096
```
ne pas appliquer de passphrase

Envoyer la clef sur le serveur

```
ssh-copy-id deb@192.168.32.10 
```

Sur la machine serveur

Modifier le fichier de configuration de ssh

```
PasswordAuthentication no
```

https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-debian-11