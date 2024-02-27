## Changer hostname debian 11/12

1. Se connecter en root
2. Exécuter la commande `hostnamectl set-hostname <nom>`
3. Appliquer le nom dans le fichier hosts
4. Redémarrer la machine

## Partages vmware debian 11/12

Activer le partage sous les options de la vm

Ajouter un dossier pour le partage et donner lui un nom

<img src="./assets/image-20240218102844541.png" alt="image-20240218102844541" style="zoom: 80%;" />

Sur la vm, executer la commande suivante

```
sudo vmhgfs-fuse .host:/<nom-du-partage> <destination-dossier-local-vm> -o allow_other -o uid=1000
```

```
#lister les partages
vmware-hgfsclient
```

Ajouter dans /etc/fstab

```
.host:/<nom-du-partage>   <destination-dossier-local-vm>    fuse.vmhgfs-fuse        defaults,allow_other,uid=1000   0       0
```

## Envoyer fichier via ssh

```
scp <fichier> <user>@<IP>:<Destination>
```

```
scp -P <port> <fichier> <user>@<IP>:<Destination>
```

## Clear l'history	

```
history -c
```
