Installation de docker sur srv

lancement conteneur

```
docker run --name mariadbtest -e MYSQL_ROOT_PASSWORD=mypass -p 3306:3306 -d mariadb:latest
```

sur le client, installer mariadb-client

connexion à la db depuis le client

```
mysql -h 10.10.10.179 -P 3306 --protocol=TCP -u root -p
```

Exporter la db de librenms 

```
sudo mysqldump -u librenms -p librenms > librenms-export.sql
```

créer une nouvelle db du même nom sur le conteneur

importer la db sur le conteneur

```
mysql -h 10.10.10.179 -u root -p librenms < librenms-export.sql
```

Indiquer à librenms d'utiliser la nouvelle db

se coo avec user libre nms

modifier fichier .env à la racine opt/librenms

https://runebook.dev/fr/docs/mariadb/installing-and-using-mariadb-via-docker/index

https://www.malekal.com/installer-mysql-mariadb-debian/

https://docs.librenms.org/Support/Configuration/#directories